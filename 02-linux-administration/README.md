# 2 · Linux Administration Lab

> Took a blank Ubuntu EC2 instance and shaped it into a production-style server — systemd service with sandboxing, persistent journal for log inspection, layered firewall (Security Groups + ufw), scheduled jobs via cron, and SSH hardened to modern key-only authentication.

---

## What it is

This case study covers the work to go from a freshly-provisioned `t3.micro` running Ubuntu Server to a host that runs a small daemon under proper init management, persists structured logs, drops unsolicited inbound traffic at two independent layers, runs a scheduled task, and accepts SSH only over modern cryptography with key-based authentication.

Nothing here is exotic; this is the baseline an experienced Linux administrator would set up on day one before considering a host "ready to do real work." The point of the lab was to do every step by hand, with the actual configuration files committed and the `systemctl` / `journalctl` / `ufw` / `crontab` / `sshd` output captured, so that I could write [section 3](../03-infrastructure-as-code/) — which automates this same setup with Terraform and cloud-init — from a position of knowing what is being automated.

---

## Why I built it this way

Three constraints shaped the choices:

**Constraint 1 — Manual first, automated second.** It would have been faster to skip straight to Terraform, but I wanted to internalise what each line of cloud-init would later need to do. The lab is small enough that a human pass through every command was tractable, and the resulting concrete reference made [section 3](../03-infrastructure-as-code/) a translation exercise rather than a discovery one.

**Constraint 2 — Production-shaped, not production-scale.** A single t3.micro is not a fleet, but the *shape* of the configuration is the same as one. The systemd unit has the sandboxing flags a real service would have. The SSH config disables password authentication, restricts key exchange and cipher suites, and lowers the maximum authentication attempts. ufw runs default-deny inbound. None of these are "tutorial defaults" — they are the configuration I would commit on a real server.

**Constraint 3 — Free-tier discipline.** The whole lab runs on a `t3.micro` inside the AWS Free Tier window, with a billing alert at $5/month. Decisions like "use the AMI Canonical publishes rather than buying a Marketplace one" or "stick with the default 20 GB gp3 EBS volume" are shaped by keeping the bill at $0 while still touching real production tooling.

---

## Lab environment

| Component | Choice |
|---|---|
| Cloud | AWS, region `us-east-2` (Ohio) |
| Instance type | `t3.micro` (Free Tier eligible) |
| OS | Ubuntu Server 26.04 LTS, official Canonical AMI |
| Storage | 20 GB gp3 EBS, encrypted |
| Network exposure | Security Group: SSH from my IP only; HTTP/HTTPS public |
| SSH key | Local ed25519 keypair, public half registered with AWS |

The same instance is reused across all five sub-tasks below; the configuration accumulates.

---

## What I configured

The five pieces below are independent in implementation but cumulative in effect — by the end the host is running a managed daemon, capturing its output to a persistent journal, refusing unsolicited traffic at two layers, executing a scheduled job, and only accepting SSH that meets modern cryptographic standards.

### 1 · systemd unit with sandboxing

A small daemon (`/opt/labapp/server.py`) is run under systemd as a dedicated non-root system user (`labapp`). The unit file at `/etc/systemd/system/labapp.service`:

```ini
[Unit]
Description=Lab toy daemon (T1.2 reproduction)
After=network.target

[Service]
Type=simple
User=labapp
Group=labapp
ExecStart=/usr/bin/python3 /opt/labapp/server.py
Restart=on-failure
RestartSec=5s

# Sandboxing hardening
NoNewPrivileges=true
ProtectSystem=strict
ProtectHome=true
PrivateTmp=true
ReadWritePaths=/opt/labapp

[Install]
WantedBy=multi-user.target
```

The four sandboxing flags plus `ReadWritePaths` are the load-bearing part. `NoNewPrivileges` blocks the process and any of its children from ever gaining additional privileges (no `setuid` escalation, no capability acquisition). `ProtectSystem=strict` mounts `/usr`, `/boot`, and `/etc` read-only for the process. `ProtectHome=true` makes `/home` and `/root` look empty. `PrivateTmp=true` gives the process its own private `/tmp` so it cannot read or interfere with other processes' temp files. `ReadWritePaths=/opt/labapp` is the escape hatch that goes with `ProtectSystem=strict` — the strict mode locks down the whole filesystem, and this directive selectively unlocks the one directory the daemon legitimately needs to write to. None of these are required for the application to function; all of them limit what the process can do if it is ever compromised.

`systemctl enable --now labapp` arms the service for boot and starts it immediately. A subsequent EC2 reboot was used to verify the service comes back up on its own.

### 2 · Persistent journal + journalctl filtering

By default, `systemd-journald` stores logs in `/run/log/journal`, which lives on a tmpfs and disappears on reboot — useless for after-the-fact forensics. Creating `/var/log/journal` (and restarting `systemd-journald`) makes the journal persistent across reboots.

After that, six query modes get exercised against the running service:

| Query | What it does |
|---|---|
| `journalctl -u labapp` | All log lines for one unit |
| `journalctl -u labapp -f` | Tail-follow, like `tail -f` for systemd |
| `journalctl -u labapp --since "10 min ago"` | Time-bounded slice |
| `journalctl -u labapp -p err` | Filter by priority (here, errors and above) |
| `journalctl -u labapp -n 50` | Last N lines, useful for quick sanity checks |
| `journalctl -u labapp -b -1` | The *previous* boot's logs — only possible with persistent storage |

The last one is the punchline: cross-reboot log inspection is the reason persistent journal storage matters. Without it, every reboot starts the diagnostic clock from zero.

### 3 · Two-layer firewall (Security Group + ufw)

The cloud provider already has a network-layer firewall (AWS Security Group), and Linux has its own kernel-level firewall (`iptables`, fronted by the user-friendly `ufw`). I configured both:

```bash
# AWS SG, set via the console: SSH from my IP only, HTTP 80 and HTTPS 443 public,
# all other inbound denied. Outbound: all allowed.

# ufw, on the instance itself:
sudo ufw default deny incoming
sudo ufw default allow outgoing
sudo ufw allow 22/tcp     # SSH
sudo ufw allow 80/tcp     # HTTP
sudo ufw allow 443/tcp    # HTTPS
sudo ufw enable
```

The motivation for running both is in the Lessons section below.

### 4 · Scheduled task via cron

A small heartbeat script registered in the `labapp` user's crontab, scheduled to run hourly:

```bash
# /opt/labapp/heartbeat.sh
#!/usr/bin/env bash
echo "$(date -Iseconds) heartbeat from cron" >> /var/log/labapp-heartbeat.log
```

```cron
0 * * * * /opt/labapp/heartbeat.sh
```

Initially I ran it every minute to verify it fired at all (and watched `journalctl -u cron` to confirm cron itself was healthy), then dialled back to hourly to keep the log clean.

Two cron-specific traps that I made sure to design around:
- **cron does not inherit your interactive shell's `PATH`.** Scripts that work fine from a login shell silently fail under cron when they invoke commands by short name. Absolute paths in the script, or an explicit `PATH=` line at the top of the crontab, are required.
- **stdout and stderr from cron jobs go to mail by default.** Without an explicit `>> /path/to/log 2>&1` redirect, output disappears into a mail spool that no one reads. The heartbeat script writes its output to an explicit log file for exactly this reason.

### 5 · SSH hardening

The default OpenSSH configuration is permissive enough to be reasonable for first-boot, but not what should run on a host that is reachable from the internet. I added a drop-in file at `/etc/ssh/sshd_config.d/99-hardening.conf`:

```sshd
# Authentication
PasswordAuthentication no
PermitRootLogin no
MaxAuthTries 3

# Cryptography — restrict to modern algorithms only
KexAlgorithms curve25519-sha256,curve25519-sha256@libssh.org
Ciphers chacha20-poly1305@openssh.com,aes256-gcm@openssh.com,aes128-gcm@openssh.com
MACs hmac-sha2-256-etm@openssh.com,hmac-sha2-512-etm@openssh.com

# Audit
LogLevel VERBOSE
```

The six changes, in order:

1. **`PasswordAuthentication no`** — passwords are no longer accepted at all. Only SSH keys work.
2. **`PermitRootLogin no`** — even with a key, you cannot log in as root. Force a non-root login first, then `sudo`.
3. **`MaxAuthTries 3`** — drop the connection after three failed attempts within one session, instead of the default 6.
4. **`KexAlgorithms`** — restrict key exchange to Curve25519 only. No legacy DH or NIST curves.
5. **`Ciphers`** — only authenticated encryption (ChaCha20-Poly1305 and AES-GCM). No CBC-mode ciphers, no plain CTR.
6. **`MACs`** — only encrypt-then-MAC variants (`-etm`). EtM is provably stronger than the older MAC-then-encrypt construction against certain padding-oracle attacks.

After `sudo sshd -t` to syntax-check and `sudo systemctl reload ssh` to apply, I verified two things from a separate terminal: my existing key-based connection still worked, and an attempt to log in as `root` from a new connection was rejected. (Order matters here — verify on a *new* session before terminating the old one, in case the new config broke something.)

What I did **not** change: the SSH port stayed at 22. Moving SSH to a non-standard port is "security through obscurity" — it stops opportunistic mass scanners but adds approximately zero protection against any attacker who has bothered to portscan. The future SSM Session Manager setup (out of scope for this lab) is the better answer to "make SSH unreachable from the public internet."

---

## What it looks like running

`systemctl status labapp` confirms the service is `active (running)` and `enabled` (will restart on reboot). The lower half of the output shows the heartbeat journal entries the daemon prints every 30 seconds, captured by systemd and available through `journalctl`:

![systemctl status labapp output. The service is shown as 'active (running)' (green dot) under 'labapp.service - Lab toy daemon (T1.2 reproduction)'. Loaded line confirms the unit file at /etc/systemd/system/labapp.service is enabled with preset enabled. Resource usage is minimal: Memory 3.1M, CPU 38ms. The lower section shows journal output — ten consecutive 'labapp heartbeat at 2026-05-24T...' lines, one every 30 seconds, confirming the daemon is producing output and journald is capturing it.](images/systemctl-status.PNG)

`sudo sshd -T | grep -iE "..."` confirms the hardening drop-in is in effect:

![sshd -T runtime configuration grep. Highlighted matches confirm every hardening flag is applied: maxauthtries 3, permitrootlogin no, passwordauthentication no, ciphers restricted to chacha20-poly1305 and aes256-gcm/aes128-gcm only (no CBC, no plain CTR), and kexalgorithms restricted to curve25519-sha256 only (no legacy DH or NIST curves). A separate gssapikexalgorithms line shows the GSS-API key exchange algorithms, which are unrelated to the hardened set and are matched by grep only because the substring 'kexalgorithms' appears in their name.](images/sshd-config-verified.PNG)

---

## Lessons learned

**Two firewalls, two configurations to keep in sync.** Setting up ufw on the EC2 instance, I added a temporary `ufw allow 8080/tcp` rule for a test service and later removed it. The rule never actually mattered — the AWS Security Group did not allow 8080 inbound, so traffic was dropped at the cloud layer before it ever reached ufw. But it left the two firewall layers disagreeing about what the host's exposed surface should be. That disagreement is fine right up until someone changes the SG: the host then suddenly accepts traffic nobody intentionally authorized. The takeaway is that defense-in-depth (running two independent firewalls) only works if both layers are managed as one configuration surface, not treated as redundant copies of each other.

---

## What I would do differently at scale

This lab is one host configured by hand. To take the same setup to fleet scale I would change three things:

- **Replace manual configuration with Terraform + cloud-init** — exactly what [section 3](../03-infrastructure-as-code/) of this portfolio demonstrates.
- **Replace public SSH with AWS SSM Session Manager.** Once SSM is configured, port 22 can be closed in the Security Group entirely. SSH access then routes through AWS's identity-based session layer rather than over the public internet — no inbound port, full session logging in CloudTrail, and access controlled by IAM rather than by who holds an SSH key.
- **Move host-level concerns to a configuration management tool.** For one server, `bash` history plus a committed dotfile is fine. For ten or a hundred, the systemd unit, the ufw rules, the SSH config, and the cron entries all belong in Ansible / Chef / Puppet / Salt — or in cloud-init templates managed by Terraform — so that the same fleet-wide configuration drift is impossible by construction.

These are out of scope for the case study but flagged here to make the bridge from "one t3.micro" to "production fleet" explicit.
