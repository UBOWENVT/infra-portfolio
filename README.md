# Infrastructure & Systems Engineering Portfolio

A curated showcase of hands-on infrastructure work — containerized services, Linux administration, infrastructure-as-code, and observability — built around a single end-to-end application I designed and operate (VoicePolish).

Each section below is a self-contained case study with the *why* behind the design decisions, the *what* I actually built, the *how* it works in production, and the *lessons learned* from things that did not work the first time.

---

## About

I am Bowen Shen, a software engineer with a PhD in Computer Science from Virginia Tech (May 2025). My research focused on software merge conflicts and using LLMs for software engineering automation — three peer-reviewed publications (TOSEM 2023, JSS 2024, ASE 2022) and two international conference talks. Before the PhD I spent two years as a computer-vision and robotics SDE in industry.

This portfolio captures the operations side of my work: the servers, containers, pipelines, and monitoring that turn a research prototype or a personal project into something that runs reliably without me babysitting it.

**Contact:** [github.com/UBOWENVT](https://github.com/UBOWENVT)

---

## Skills Snapshot

| Area | Stack |
|------|-------|
| **Containers** | Docker, Docker Compose, multi-stage Dockerfiles, GHCR (GitHub Container Registry) |
| **Linux Administration** | Ubuntu, systemd unit files (with sandboxing), journalctl, ufw, cron, SSH hardening |
| **Infrastructure as Code** | Terraform (AWS provider), cloud-init, AWS IAM (least-privilege roles + instance profiles) |
| **Observability** | Loki, Promtail, Grafana, structured JSON logging (`python-json-logger`), LogQL, alerting |
| **CI/CD** | GitHub Actions (test + lint + image publish), `pytest`, `ruff` |
| **Cloud** | AWS (EC2, S3, IAM, VPC/SG basics), free-tier-conscious lab provisioning |
| **Languages** | Python (primary), Bash, HCL (Terraform), YAML |

---

## Case Studies

### [1 · Multi-Service Containerization](./01-multi-service-containerization/)
Took a single-process FastAPI app and split it into a multi-service deployment with Docker Compose: backend container behind an nginx reverse proxy, multi-stage Dockerfile to keep the runtime image lean, one-command local startup that mirrors production.
**Tech:** Docker · Docker Compose · multi-stage Dockerfile · nginx

### [2 · Linux Administration Lab](./02-linux-administration/)
Took an AWS EC2 instance from blank Ubuntu install to production-shaped server: systemd service with sandboxing, persistent journal for log inspection, layered firewall (Security Groups + ufw), scheduled jobs via cron, SSH hardened to modern key-only auth.
**Tech:** Ubuntu 26.04 · systemd · journalctl · ufw · cron · OpenSSH

### [3 · Infrastructure as Code](./03-infrastructure-as-code/)
Replaced the manual EC2 setup from section 2 with a reproducible Terraform blueprint: 12 AWS resources (S3 + IAM + Security Group + EC2) defined in HCL, cloud-init bootstrap that re-applies the entire Linux hardening configuration automatically on every fresh instance, IAM role with least-privilege S3 access (no long-lived keys on the machine).
**Tech:** Terraform · AWS (S3, IAM, EC2, SG) · cloud-init · HCL

### [4 · Centralized Observability](./04-centralized-observability/)
Added the missing visibility layer to the application: structured JSON logging in the backend (`event=ai_api.call` schema), a Loki + Promtail + Grafana stack deployed via Docker Compose, a four-panel dashboard tracking call volume / error rate / p50–p95 latency by provider, and an alert rule that fires when the AI-API error rate breaches 10% over a five-minute window.
**Tech:** Loki · Promtail · Grafana · LogQL · `python-json-logger`

---

## Repository Conventions

Each case study lives in its own directory with a consistent layout:

```
0X-section-name/
├── README.md          ← the case study (~1500 words)
└── images/            ← architecture diagrams, screenshots, terminal output
```

The case-study READMEs follow the same internal structure:
1. **What it is** — one-paragraph summary for the non-technical reader
2. **Why I built it** — the problem and the design constraints
3. **Architecture** — diagram + component-by-component walkthrough
4. **Implementation highlights** — key code or config, not a full tutorial
5. **What it looks like running** — screenshots, output, evidence
6. **Lessons learned** — three to five things that did not work the first time

Code snippets in the READMEs are intentionally short. The full source for the application most of these case studies are built around (VoicePolish) lives in a separate repository.

---

## A Note on Honesty

Two things this portfolio explicitly *does not* claim:
- These labs run at toy scale (one EC2 instance, one Compose stack, one application). They are designed to demonstrate that I understand the patterns, not to prove I have operated them at fleet scale.
- The "Lessons Learned" sections include real mistakes I made the first time through — wrong Ubuntu codename in a Terraform AMI filter, a `docker compose restart` that did not actually reload an env file, a multi-stage Dockerfile that dropped a CLI launcher. I left them in because the value of a portfolio is showing how you debug, not pretending you got it right on the first try.
