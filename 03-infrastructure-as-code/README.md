# 3 · Infrastructure as Code with Terraform

> Replaced the hand-built EC2 setup from [section 2](../02-linux-administration/) with a reproducible Terraform blueprint — 12 AWS resources defined in HCL, a cloud-init bootstrap that re-applies the entire Linux hardening configuration on every fresh instance, and an IAM role that grants least-privilege S3 access with no long-lived keys on the machine.

---

## What it is

This case study automates everything from [section 2](../02-linux-administration/). Where section 2 was "SSH into a box and configure it by hand," Section 3 is "type `terraform apply` and a fully-configured, hardened, S3-integrated EC2 instance materialises in one pass."

The Terraform configuration is intentionally small — under 400 lines of HCL across five `.tf` files and one cloud-init script — but the resources it provisions cover the four most common building blocks of an AWS workload: storage (S3), identity (IAM), networking (Security Group), and compute (EC2). The instance bootstraps itself via cloud-init, re-applying the entire systemd / ufw / cron / SSH-hardening configuration from section 2 with no manual steps.

The point is reproducibility: a destroyed lab can be recreated identically in a single `terraform apply`, which makes the lab cheap to teardown nightly to stay free-tier-clean.

---

## Why I built it this way

Three constraints shaped the choices:

**Constraint 1 — Translation, not discovery.** Section 2 was deliberately done by hand so that I would know what every piece of configuration was for *before* writing the code that automates it. The Terraform here is best read as the section-2 commands transposed into HCL — every cloud-init line corresponds to a thing I had typed on the EC2 console at least once. No "I'll trust the tutorial" gaps.

**Constraint 2 — Least-privilege identity from the start.** The EC2 instance gets its S3 access via an IAM role attached to an instance profile, not by copying a long-lived access key onto the box. AWS's metadata service hands the running process short-lived credentials that the workload uses transparently. There is no `aws configure` step on the instance, no `~/.aws/credentials` file, nothing to leak.

**Constraint 3 — Production-shaped defaults with explicit lab escape hatches.** Most of the configuration is what I would commit on a production deployment: S3 versioning on, EBS encryption on, public access blocked by default, encryption-at-rest on the bucket. The few places where I deliberately diverge from production behaviour (notably `force_destroy = true` on the bucket so lab teardown works in one command) are flagged inline and discussed in Lessons.

---

## Architecture

The configuration provisions 12 resources across four AWS service areas:

```mermaid
graph TB
    subgraph S3["S3"]
        Bucket["aws_s3_bucket<br/>+ public_access_block<br/>+ versioning<br/>+ lifecycle_configuration<br/>+ random_id suffix"]
    end

    subgraph IAM["IAM"]
        Role["aws_iam_role<br/>trust: ec2.amazonaws.com"]
        Policy["aws_iam_policy<br/>least-privilege<br/>scoped to lab bucket"]
        Profile["aws_iam_instance_profile"]
        Role --> Policy
        Profile --> Role
    end

    subgraph Network["Network"]
        SG["aws_security_group<br/>SSH from my IP only<br/>HTTP/HTTPS public<br/>egress all"]
        Key["aws_key_pair<br/>local ed25519"]
    end

    subgraph Compute["Compute"]
        AMI[["data.aws_ami.ubuntu<br/>Canonical 26.04 'resolute'"]]
        EC2["aws_instance<br/>t3.micro<br/>gp3 EBS 20GB encrypted<br/>user_data: bootstrap.sh"]
        AMI -.lookup.-> EC2
        Profile --> EC2
        SG --> EC2
        Key --> EC2
    end

    EC2 -."short-lived creds via<br/>EC2 metadata service".-> Bucket

    style S3 fill:#2d5f3f,color:#fff
    style IAM fill:#3d4f7f,color:#fff
    style Network fill:#7f3d3d,color:#fff
    style Compute fill:#1a1a1a,color:#fff
```

The four key relationships, in order of how much they shape the design:

| Relationship | Why it matters |
|---|---|
| **IAM role → instance profile → EC2** | The instance gets all its AWS credentials through this chain. No long-lived keys exist on the box. Rotating the role is an AWS-side action; the workload sees the rotation transparently via the metadata service. |
| **Provider `default_tags` → every resource** | A single block in `providers.tf` tags every resource with `Project`, `Env`, and `Owner`. Without this, the same tags would have to be hand-copied onto each resource, with drift inevitable. |
| **`data.aws_ami.ubuntu` → EC2 `ami` argument** | AMI IDs are region-specific and rotate when Canonical publishes a new image. Looking up the AMI by owner + name filter at apply-time avoids hard-coding an ID that will be stale in a month. |
| **EC2 `user_data: bootstrap.sh` → cloud-init** | The instance bootstraps itself. From `terraform apply` to a fully-hardened, systemd-running, ufw-restricted host with no human in the loop. |

---

## Implementation highlights

### File layout

```
terraform/
├── versions.tf         # Terraform + AWS provider version constraints
├── providers.tf        # AWS provider config + default_tags
├── variables.tf        # Region, project name, my IP, key paths
├── main.tf             # All resource definitions (S3 + IAM + SG + EC2)
├── outputs.tf          # Instance public DNS, bucket name, IAM role ARN
├── .gitignore          # tfstate, .terraform/, .pem keys
└── user_data/
    └── bootstrap.sh    # cloud-init script: systemd + ufw + cron + sshd hardening
```

Five HCL files plus one shell script. Under 400 lines of code total.

### Provider configuration with default_tags (excerpt)

```hcl
provider "aws" {
  region = var.region

  default_tags {
    tags = {
      Project = var.project_name
      Env     = "lab"
      Owner   = "bowen"
      ManagedBy = "terraform"
    }
  }
}
```

The `default_tags` block is small but load-bearing: every resource created by this provider — explicit ones in `main.tf`, implicit ones AWS creates on the side — gets these four tags automatically. Cost-allocation reports, automated cleanup scripts, and audit queries all rely on consistent tagging; doing it at the provider level removes the question entirely.

### IAM: role + policy + instance profile (excerpt)

```hcl
resource "aws_iam_role" "ec2_lab_role" {
  name = "${var.project_name}-ec2-role"

  assume_role_policy = jsonencode({
    Version = "2012-10-17"
    Statement = [{
      Effect = "Allow"
      Principal = { Service = "ec2.amazonaws.com" }
      Action    = "sts:AssumeRole"
    }]
  })
}

resource "aws_iam_policy" "lab_bucket_rw" {
  name = "${var.project_name}-lab-bucket-rw"

  policy = jsonencode({
    Version = "2012-10-17"
    Statement = [{
      Effect = "Allow"
      Action = ["s3:GetObject", "s3:PutObject", "s3:ListBucket"]
      Resource = [
        aws_s3_bucket.lab.arn,
        "${aws_s3_bucket.lab.arn}/*",
      ]
    }]
  })
}

resource "aws_iam_role_policy_attachment" "lab_bucket_rw" {
  role       = aws_iam_role.ec2_lab_role.name
  policy_arn = aws_iam_policy.lab_bucket_rw.arn
}

resource "aws_iam_instance_profile" "ec2_lab_profile" {
  name = "${var.project_name}-ec2-profile"
  role = aws_iam_role.ec2_lab_role.name
}
```

Two things worth flagging:

- **Trust policy vs permission policy.** The `assume_role_policy` on the role decides *who* can assume it (here: the EC2 service, on behalf of any instance attached to this profile). The separate `aws_iam_policy` decides *what* an assumer can do once they have. Conflating the two is one of the most common IAM mistakes.
- **Permissions are scoped to one bucket.** `Resource = [bucket.arn, bucket.arn/*]` — not `"*"`. A compromised instance can only touch this one lab bucket; the rest of the account is invisible to it.

### EC2 instance with cloud-init bootstrap (excerpt)

```hcl
data "aws_ami" "ubuntu" {
  most_recent = true
  owners      = ["099720109477"]  # Canonical

  filter {
    name   = "name"
    values = ["ubuntu/images/hvm-ssd-gp3/ubuntu-resolute-26.04-amd64-server-*"]
  }
}

resource "aws_instance" "lab" {
  ami                    = data.aws_ami.ubuntu.id
  instance_type          = "t3.micro"
  key_name               = aws_key_pair.lab.key_name
  vpc_security_group_ids = [aws_security_group.lab.id]
  iam_instance_profile   = aws_iam_instance_profile.ec2_lab_profile.name

  root_block_device {
    volume_size = 20
    volume_type = "gp3"
    encrypted   = true
  }

  user_data = file("${path.module}/user_data/bootstrap.sh")

  tags = { Name = "${var.project_name}-lab-01" }
}
```

The `user_data` argument is the bridge between Terraform and the instance's first-boot configuration. The contents of `bootstrap.sh` are run by cloud-init on first launch; the script applies everything from section 2 — the `labapp` user, the systemd unit, the ufw rules, the cron entry, the SSH hardening drop-in — without any manual SSH session.

### Verifying it actually works

After `terraform apply`, four checks confirm the lab is real:

| Check | What it proves |
|---|---|
| `terraform plan` immediately after apply shows **No changes** | The configuration accurately describes the live state. No drift. |
| SSH in, then `systemctl status labapp` shows `active (running)` | cloud-init's bootstrap ran end to end. |
| SSH in, then `aws s3 cp testfile s3://lab-bucket-xxxx/` succeeds with no `aws configure` ever having been run | IAM role + instance profile + metadata service are wired correctly. The instance has credentials it never had to be given. |
| `terraform destroy` removes all 12 resources, then a second `terraform destroy` reports 0 destroyed | The configuration is idempotent on the way out as well as in. |

---

## What it looks like running

`terraform apply` reports the resource counts and exposes a small set of outputs that downstream verification commands feed off of:

![terraform apply final output. The header line shows 'Apply complete! Resources: 12 added, 0 changed, 0 destroyed.' — confirming all 12 AWS resources provisioned successfully on a clean apply. The Outputs block lists nine values surfaced by outputs.tf: ec2_instance_id, ec2_instance_profile_name, ec2_public_dns, ec2_public_ip, ec2_role_arn (with the account ID masked), s3_bucket_arn, s3_bucket_name, s3_bucket_region (us-east-2), and a ready-to-use ssh_command string. The instance and bucket shown here have since been destroyed; the IDs are surfaced only to demonstrate the outputs pattern.](images/terraform-apply.PNG)

The load-bearing verification of the IAM-role-via-instance-profile design is that the EC2 instance can write to S3 *without ever having been given an access key*:

![Terminal on the EC2 instance, running as user 'ubuntu'. Line 1 runs 'aws s3 cp /tmp/testfile s3://vt-library-se-lab-XXXXXXXX/test.txt' (random bucket suffix masked) and the next line confirms 'upload: ../../tmp/testfile to s3://...test.txt' — the upload succeeded. Line 3 runs 'ls ~/.aws/ 2>&1 || echo "no ~/.aws/ directory — credentials come from EC2 metadata service"', and both branches output: 'ls: cannot access /home/ubuntu/.aws/: No such file or directory', then the echo confirmation. The combined evidence: the instance can write to S3, and yet has no ~/.aws/credentials file and no AWS configuration files on disk. The credentials are vended at request time by the EC2 instance metadata service, scoped to the IAM role attached via the instance profile.](images/s3-no-key.PNG)

`terraform destroy` followed by a second `terraform plan` reports zero resources remain — the lab leaves nothing behind in the account.

---

## Lessons learned

**LLM-suggested Ubuntu codenames are stale by default.** My first AMI filter used `ubuntu-noble-26.04-amd64-server-*`. `terraform plan` returned "Your query returned no results." Cause: `noble` is the codename for Ubuntu 24.04. The codename for 26.04 is `resolute` (released April 2026). The trap is that "noble = latest LTS" is a strong association in a model trained on 2024–2025 data, but by 2026 the next LTS has shipped and the association is wrong. The lesson generalises: any time a Terraform / Dockerfile / SDK call depends on a "fast-moving fact" string — AMI codenames, Docker image tags, SDK version pins, API path versions — verify it with the publisher's current documentation before committing it to code. Pattern-matching against training-data priors is the failure mode.

**`force_destroy = true` on an S3 bucket is a lab choice, not a production one.** With versioning enabled on the bucket, every object that gets uploaded has a version chain that persists even when "the file" is deleted. By default, `terraform destroy` then refuses to remove the bucket because it still contains those non-current versions. To make lab teardown a single command, the configuration includes `force_destroy = true` on the bucket — which deletes every version unconditionally on destroy. That is exactly the wrong default for a bucket holding real data: a fat-fingered `terraform destroy` would silently wipe history that versioning was supposed to protect. The lesson is that production defaults and lab defaults pull in opposite directions for stateful resources, and the divergence has to be deliberate and flagged inline rather than left as an implicit assumption. The HCL has a comment block above `force_destroy = true` saying exactly this, so the next person reading the file knows it is intentional, not an oversight.

---

## What I would do differently at scale

This is a single-environment, single-region, lab-grade configuration. To take the same shape to production I would change four things:

- **Move state out of the local filesystem.** `terraform.tfstate` currently lives next to the `.tf` files, which is fine for one operator but fatal for a team — concurrent edits silently overwrite each other's state. An S3 backend with DynamoDB locking is the standard answer.
- **Split into reusable modules.** `main.tf` currently has every resource flat in one file. At scale, the S3 + IAM + SG + EC2 pattern would become a module that takes `project_name` and `environment` as inputs, and the root configuration would just instantiate the module per environment (lab / staging / prod) with different variables.
- **Replace the public SSH path with SSM Session Manager.** Same point as [section 2](../02-linux-administration/)'s closing notes: SSH from the public internet has no place in a production posture. SSM provides identity-based session access through AWS's control plane, with no inbound ports and full session logging.
- **Add a CI-driven `terraform plan` on every PR.** The configuration is small enough today that human-eyeballing the plan is reasonable, but at scale every change should go through a CI job that runs `terraform plan` and posts the diff as a PR comment, so reviewers see exactly what will change before they approve a merge.

These are out of scope for the case study but flagged here to make the bridge from "one lab, one operator" to "production fleet, team of operators" explicit.
