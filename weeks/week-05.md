# Week 5 — AWS Fundamentals I (Days 29–35)

> **AWS cost warning:** Set billing alarms BEFORE anything else (Day 29). A forgotten NAT Gateway = ₹3000/month. A forgotten EKS = ₹6000/month. Always `terraform destroy` / delete after each lab.

---

## Day 29 — AWS account setup + billing safety

### Topics
- Root account vs IAM users — never use root for daily work
- AWS regions (`us-east-1`, `ap-south-1`, etc.) vs Availability Zones (AZs — independent datacenters within a region: `us-east-1a`, `1b`, `1c`)
- AWS free tier: 12 months free for some services (EC2 t2.micro 750hr/mo, S3 5GB, RDS db.t2.micro 750hr) + always-free tier (Lambda 1M requests, CloudWatch 10 metrics)
- Billing dashboard, Cost Explorer, AWS Budgets
- Pricing models: on-demand, reserved, spot, savings plans

### Practice
1. Create AWS account at aws.amazon.com (need a credit card — they won't charge if you stay in free tier and delete resources)
2. **Enable MFA on root user immediately.** Use Authy or Google Authenticator.
3. Set billing alert: Billing dashboard → Billing preferences → enable "Receive billing alerts." Then CloudWatch → Alarms → create alarm on `EstimatedCharges` ≥ $5 (and another at $20)
4. Create an IAM admin user for yourself: IAM → Users → Add user, attach `AdministratorAccess` managed policy, enable MFA on this user too
5. Sign out of root, sign in as your IAM user. **Use this from now on.**
6. Install AWS CLI v2: follow docs.aws.amazon.com/cli. Configure: `aws configure` (Access Key + Secret + default region — pick one close to you, e.g., `ap-south-1` Mumbai)
7. Verify: `aws sts get-caller-identity`

### Real-time task
> **Scenario:** A new engineer just got AWS access at your company. Your security policy mandates: no root usage, MFA on every IAM user, named IAM user (not shared), and CLI configured with named profiles (no default profile pollution).
> **Do:** Write `notes/day-29-aws-onboarding.md` as the onboarding checklist your team would actually use. Include: MFA setup, IAM user creation, CLI config with `aws configure --profile work-dev`, how to switch profiles (`AWS_PROFILE=work-dev`), and a "things that get you fired" list (root access keys, console password sharing, hardcoding keys in code).

### Interview Q&A
**Q1: Why shouldn't you use the AWS root account day-to-day?**
A: The root user has unrestricted access to everything in the account, can't have its permissions limited, and if its credentials are compromised, the attacker can do anything — change billing, delete everything, lock you out. Best practice: enable MFA on root, store the credentials securely offline, use it only for ~5 tasks that genuinely require root (closing the account, changing the account email, restoring permissions if all admins are locked out). Day-to-day work uses named IAM users with MFA, or even better, federated SSO.

**Q2: Difference between an AWS region and an Availability Zone?**
A: A **region** is a geographic area (e.g., us-east-1 = North Virginia, ap-south-1 = Mumbai) — large physical separation, used for compliance/latency/disaster recovery. An **Availability Zone** is one or more physically separate datacenters within a region, connected by low-latency links. AZs in the same region share network within ~1-2ms. Multi-AZ deployment = high availability within a region. Multi-region = disaster recovery + compliance. AZs in different regions are completely independent.

**Q3: What's the difference between an on-demand and a spot EC2 instance?**
A: **On-demand**: pay per-second/hour at the standard price, no commitment, can run forever. Predictable. **Spot**: unused EC2 capacity sold at up to 90% discount, but AWS can reclaim it with 2 minutes' notice when demand spikes. Use spot for: stateless batch jobs, CI workers, fault-tolerant workloads, Kubernetes worker nodes that can be replaced. Don't use spot for: databases, stateful services, anything where 2-minute eviction is painful. There's also **reserved** (1- or 3-year commitment, ~40-60% discount, billed even if idle) and **Savings Plans** (commit to $X/hour, more flexibility than reserved).

---

## Day 30 — IAM

### Topics
- IAM building blocks: **Users** (humans), **Groups** (collection of users), **Roles** (assumable identity, no permanent credentials), **Policies** (JSON documents granting permissions)
- Policy types: **AWS managed** (read-only, AWS owns), **Customer managed** (you create), **Inline** (attached to a single user/role/group — avoid except for one-offs)
- Policy structure: `Version`, `Statement[]` with `Effect: Allow/Deny`, `Action`, `Resource`, `Condition`
- Policy evaluation: explicit `Deny` beats everything. Otherwise: allow is OR'd across all attached policies. No `Allow` = implicit deny.
- Roles vs Users: **users** have long-lived access keys (risky). **Roles** are assumed temporarily (STS issues 15min–12h credentials). Anything that's not a human should use a role.
- Instance profile = role attached to EC2. App on EC2 calls AWS APIs using the role's temporary creds (auto-rotated). No keys baked into code.

### Practice
1. Create an IAM group `developers` with managed policy `ReadOnlyAccess`. Add a user to it.
2. Create an IAM role `EC2-S3-ReadOnly` with trust policy allowing EC2 to assume it, and permission policy `AmazonS3ReadOnlyAccess`
3. Create a custom policy that allows starting/stopping EC2 instances ONLY with a specific tag:
   ```json
   {
     "Version": "2012-10-17",
     "Statement": [{
       "Effect": "Allow",
       "Action": ["ec2:StartInstances", "ec2:StopInstances"],
       "Resource": "*",
       "Condition": {
         "StringEquals": {"aws:ResourceTag/Environment": "dev"}
       }
     }]
   }
   ```
4. `aws iam list-users`, `aws iam list-roles`, `aws iam list-policies --scope Local`
5. Test policy with the IAM policy simulator (console: IAM → Policies → Simulator)

### Real-time task
> **Scenario:** Your team's CI/CD pipeline (GitHub Actions) needs to deploy to AWS. The lazy option is hardcoded access keys in GitHub secrets. The correct option is OIDC federation.
> **Do:** Document the OIDC setup in `notes/day-30-github-oidc.md`: create an OIDC provider in IAM pointing at `token.actions.githubusercontent.com`, create a role with a trust policy restricting `repo:yourname/yourrepo:*`, the GitHub Actions workflow using `aws-actions/configure-aws-credentials@v4`. This is the **correct, modern, and interview-impressing answer**. Don't ship secrets to GitHub.

### Interview Q&A
**Q1: Difference between an IAM user and an IAM role?**
A: A **user** is a permanent identity with long-lived credentials (password for console, access keys for API). One user = one human (usually). A **role** is an assumable identity with no permanent credentials — anyone or anything authorized to assume it gets temporary STS credentials (15min–12h). Use roles for: anything that's not a human (EC2 apps, Lambda, GitHub Actions via OIDC, cross-account access). Roles are also how you do cross-account work — Account A's user assumes a role in Account B and gets temp creds for B.

**Q2: How does AWS policy evaluation work when there's both Allow and Deny?**
A: AWS evaluates all applicable policies (identity-based, resource-based, SCPs, permission boundaries). Logic: (1) by default, everything is implicitly denied. (2) An explicit `Allow` in any policy grants access. (3) An explicit `Deny` in any policy overrides everything — explicit deny wins. So if a user has policy A allowing S3:GetObject and policy B denying it, the deny wins. Use explicit deny to enforce guardrails (e.g., "deny S3 deletes outside of business hours").

**Q3: What's the difference between an instance profile and a role?**
A: An **IAM role** is the identity + permissions. An **instance profile** is a wrapper around a role that lets EC2 attach it (it's a different AWS API concept — historical, IAM roles weren't always EC2-attachable). When you attach a "role" to an EC2 in the console, AWS actually creates/uses an instance profile of the same name behind the scenes. Via Terraform you create both explicitly. App on EC2 calls the **IMDS** (Instance Metadata Service) endpoint `http://169.254.169.254/latest/meta-data/iam/security-credentials/<role>` to fetch auto-rotating temporary creds.

---

## Day 31 — EC2 basics

### Topics
- **AMI** (Amazon Machine Image): OS + pre-installed software, used as the boot disk template. Owned by AWS, marketplace, or your account. Find with `aws ec2 describe-images --filters "Name=name,Values=ubuntu/images/*22.04*amd64*"`
- **Instance types**: family + generation + size, e.g., `t3.medium`. Families:
  - `t` = burstable (cheap, CPU credits — for dev/low utilization)
  - `m` = general purpose (balanced)
  - `c` = compute optimized (CPU-heavy)
  - `r` = memory optimized (RAM-heavy, databases, caches)
  - `i` = storage optimized (high local NVMe)
  - `g`/`p` = GPU
- **Key pairs**: SSH keys. Generated in AWS or imported. Used at instance launch — can't add later (you'd need to copy via IMDS user data).
- **EBS root volume**: the boot disk. Persists by default in modern AMIs. `gp3` is the sane default volume type.
- **IMDSv2** (Instance Metadata Service v2): the secure way to fetch metadata from inside the instance — uses a session token to prevent SSRF abuse. Always require IMDSv2.
- **User data**: bash script that runs on first boot. Used for bootstrapping (install packages, fetch app code).

### Practice
1. Launch t2.micro Ubuntu 22.04 in your default VPC's public subnet, with a new key pair. Open port 22 to your IP only in the security group.
2. SSH in: `ssh -i ~/.ssh/yourkey.pem ubuntu@<public-ip>`
3. From inside the instance, fetch metadata using IMDSv2:
   ```
   TOKEN=$(curl -X PUT "http://169.254.169.254/latest/api/token" -H "X-aws-ec2-metadata-token-ttl-seconds: 60")
   curl -H "X-aws-ec2-metadata-token: $TOKEN" http://169.254.169.254/latest/meta-data/instance-id
   curl -H "X-aws-ec2-metadata-token: $TOKEN" http://169.254.169.254/latest/meta-data/iam/security-credentials/
   ```
4. Stop the instance, observe billing changes to EBS-only. Start again, note the public IP changed (use Elastic IP if you need stable IP).
5. **Terminate when done** — set a calendar reminder.

### Real-time task
> **Scenario:** Your team wants every EC2 launched in the company to come pre-installed with the company's monitoring agent, a hardened SSH config, and a specific log-shipping setup. Right now everyone does it manually after launch.
> **Do:** Write `notes/day-31-ec2-userdata-bootstrap.sh` — a user-data script that on first boot: updates packages, installs CloudWatch agent, applies SSH hardening (disable password auth, enable LogLevel VERBOSE), and writes a `/etc/cloud-init-done` marker file. Comment heavily. Document in `notes/day-31-userdata-vs-ami.md` the tradeoff: user-data (slow, repeated work) vs custom AMI built with Packer (fast launch, build pipeline overhead).

### Interview Q&A
**Q1: What's IMDSv2 and why is it more secure than v1?**
A: IMDS = Instance Metadata Service, the link-local `169.254.169.254` endpoint EC2 uses to expose instance metadata (including IAM role temp credentials). v1 was a simple GET — vulnerable to SSRF: if your app had any URL-fetching feature and didn't sanitize, an attacker could trick it into fetching the metadata URL and exfiltrate the role credentials. v2 requires a PUT request to get a session token first, then GETs with that token. The PUT requires `X-aws-ec2-metadata-token-ttl-seconds` header, which most SSRF vulnerabilities can't forge. Always require IMDSv2 (`MetadataOptions.HttpTokens=required` in Terraform/CLI).

**Q2: An EC2 instance's data is "lost" after stop/start. Why?**
A: It was using **instance store** for the data, not EBS. Instance store is ephemeral SSD/NVMe physically attached to the host — fast, free, but data is **wiped when the instance stops or moves to a new host**. EBS persists across stop/start because it's network-attached. Rule: instance store for caches/scratch/ephemeral compute; EBS for anything that must survive. The root volume in modern AMIs is EBS by default.

**Q3: You SSH'd into an EC2 yesterday. Today, same key, same instance, "Permission denied (publickey)." What's the issue?**
A: Common causes: (1) Instance was stopped and started — public IP changed (you're SSHing to the old IP, which now belongs to someone else). Use Elastic IP for stable. (2) The instance was reimaged from an AMI that doesn't have your key in `authorized_keys`. (3) `~/.ssh` perms on the instance got broken (must be 700 on dir, 600 on `authorized_keys`). (4) The default user changed (Ubuntu = `ubuntu`, Amazon Linux = `ec2-user`, RHEL = `ec2-user`). (5) SSH daemon's `PasswordAuthentication no` + missing keys = locked out. Recovery: stop the instance, detach root volume, attach to a working instance, fix, reattach.

---

## Day 32 — EBS, snapshots, AMIs

### Topics
- EBS volume types:
  - `gp3` (general purpose SSD, default — 3000 IOPS baseline, configurable, cheap)
  - `gp2` (legacy, IOPS tied to size — don't use new)
  - `io2` Block Express (provisioned IOPS, low-latency — for high-perf databases)
  - `st1` (throughput-optimized HDD — log processing, big sequential)
  - `sc1` (cold HDD — infrequent access)
- Encryption: enable at creation. Region-level "Encrypt new EBS by default" setting — turn ON.
- **Snapshots**: incremental, stored in S3 (you don't see them in S3 console — managed by EBS). Used for backup, AMI baking, cross-region/cross-account share.
- **AMI** = root volume snapshot + metadata. Custom AMIs: build with Packer or `aws ec2 create-image` from a running instance.
- Volume vs Snapshot: a volume is attached and live. A snapshot is a frozen, incremental backup. AMIs reference snapshots.

### Practice
1. Launch an EC2 (reuse yesterday's). Attach a new 5GB gp3 volume (Console: EC2 → Volumes → Create).
2. SSH in. `lsblk` to see the new volume. Format: `sudo mkfs.ext4 /dev/nvme1n1`. Mount: `sudo mkdir /data && sudo mount /dev/nvme1n1 /data`. Get the UUID with `blkid`, add to `/etc/fstab` (use `nofail` option so a missing volume doesn't block boot).
3. Write some data: `sudo dd if=/dev/zero of=/data/big.bin bs=1M count=100`.
4. Take a snapshot: Console → Volumes → Actions → Create snapshot. Tag it.
5. Detach volume, delete it. From the snapshot, restore: Snapshots → Actions → Create volume. Attach to instance. Mount — data is back.
6. Create AMI: select instance → Actions → Image and templates → Create image. (Don't fully build it if you're cost-conscious — just observe the flow.)

### Real-time task
> **Scenario:** Your team's RDS isn't an option (regulatory thing). You run PostgreSQL on EC2. Production data lives on a 100GB gp3 volume. Build a backup strategy.
> **Do:** Write `notes/day-32-backup-strategy.md` covering: snapshot lifecycle (Data Lifecycle Manager — DLM — for automatic daily snapshots with retention), how to restore (snapshot → volume → attach to a fresh instance), cross-region copy for DR, and the RTO/RPO tradeoff (snapshot is point-in-time, so RPO = snapshot interval, RTO = restore time which is fast for snapshots). Mention that for actual Postgres backup, you'd combine snapshots + WAL archiving for true point-in-time recovery.

### Interview Q&A
**Q1: Difference between EBS and instance store?**
A: **EBS** is network-attached block storage. Persists across stop/start. Can be detached and reattached to other instances (within same AZ). Snapshottable. Slightly slower than instance store but durable. **Instance store** is local NVMe/SSD on the host. Lightning fast (lower latency), **free** (cost included in instance price), but **ephemeral** — data is gone on stop, terminate, or host failure. Use instance store for: caches, scratch space, distributed-replicated data (e.g., Cassandra). EBS for: anything you can't afford to lose.

**Q2: How do AMIs and snapshots relate?**
A: An AMI is metadata pointing to one or more EBS snapshots (one snapshot per volume in the AMI). When you launch an instance from an AMI, EBS creates new volumes by lazy-restoring from those snapshots. The first reads of any block trigger a fetch from S3 → first reads are slower (called "warm-up"). To pre-warm: `dd if=/dev/nvme0n1 of=/dev/null bs=1M` on the new volume. AMIs can be shared across regions (copied — takes time) and accounts.

**Q3: Why use `gp3` over `gp2` for a new volume?**
A: `gp3` decouples IOPS from size. With `gp2`, you got 3 IOPS per GB, so a 100GB volume = 300 IOPS — you had to over-provision size to get throughput. With `gp3`, you get 3000 IOPS baseline and 125 MB/s throughput at any size, and you pay extra only if you need higher (up to 16K IOPS, 1000 MB/s). Cheaper for most workloads, more predictable, no surprise burst exhaustion. Always pick `gp3` for new general-purpose volumes.

---

## Day 33 — VPC fundamentals

### Topics
- VPC = your own isolated network in AWS. Choose a CIDR at creation (e.g., `10.0.0.0/16`) — cannot change later (you can add secondary CIDRs).
- **Subnets**: subsections of the VPC CIDR, tied to one AZ each. Cannot span AZs.
- **Public subnet** = subnet whose route table has a 0.0.0.0/0 route to an **Internet Gateway**. Resources here can have public IPs.
- **Private subnet** = subnet without IGW route. Outbound internet via **NAT Gateway** (in a public subnet) if needed.
- **Internet Gateway (IGW)**: VPC-level resource enabling internet access for public subnets.
- **NAT Gateway**: AWS-managed NAT, sits in a public subnet, allows private subnets to call out (e.g., for OS updates). NOT free — ~$0.045/hr + data charges.
- **Route tables**: per-subnet routing rules. `0.0.0.0/0` is the catch-all (default route).
- **VPC endpoints**: private connection from your VPC to AWS services without internet. Gateway endpoint (S3, DynamoDB — free), Interface endpoint (most other services, ENI in your VPC — paid).

### Practice
1. Build VPC manually (no wizard). VPC console → Create VPC (just VPC, not "with subnets"):
   - CIDR `10.0.0.0/16`, name `learning-vpc`
2. Create subnets:
   - `learning-public-a` `10.0.0.0/24` in AZ-a
   - `learning-public-b` `10.0.1.0/24` in AZ-b
   - `learning-private-a` `10.0.16.0/20` in AZ-a
   - `learning-private-b` `10.0.32.0/20` in AZ-b
3. Create Internet Gateway, attach to `learning-vpc`
4. Create route table `learning-public-rt`. Add route `0.0.0.0/0 → IGW`. Associate with public subnets.
5. The default `learning-vpc`'s main route table stays attached to private subnets — no IGW route, so they're private.
6. Launch EC2 in `learning-public-a` with auto-assign public IP, SSH from your laptop.
7. Launch EC2 in `learning-private-a` (no public IP). Try to SSH from your laptop — fails. SSH from the public EC2 to the private EC2's private IP — works (set up SG to allow).

### Real-time task
> **Scenario:** Your team's new app has 3 tiers: web (public-facing), app (internal API), db (RDS). Design the VPC and subnets. Decide what goes in public vs private. Explain why.
> **Do:** Write `notes/day-33-3tier-vpc.md` with: VPC CIDR, 6 subnets across 2 AZs (web-public, app-private, db-private × 2 AZs), what's in each (ALB in web-public, EC2 app servers in app-private, RDS Multi-AZ in db-private), the route table per subnet, and the security group flow (web → app → db, never the reverse). Draw the architecture in excalidraw/draw.io and attach the PNG.

### Interview Q&A
**Q1: How does a private subnet reach the internet?**
A: Via a NAT Gateway placed in a public subnet. The private subnet's route table has `0.0.0.0/0 → NAT Gateway`. The NAT Gateway has a public IP and lives in a subnet with an IGW route, so it can talk to the internet. It SNATs (source-NATs) outbound traffic so responses can find their way back to the originating private instance. Critical: NAT Gateway is one per AZ for HA — multi-AZ private subnets need one NAT per AZ, otherwise traffic crosses AZs (extra cost + single-AZ failure).

**Q2: What's the difference between an Internet Gateway and a NAT Gateway?**
A: **IGW** is a doorway: it enables bidirectional internet traffic for instances with public IPs. It does NOT translate addresses — instances need public IPs to use it. **NAT Gateway** is a one-way door for outbound: takes private-IP instances' outbound traffic, replaces the source with the NAT's public IP, and tracks the connection state so responses come back. It does NOT allow unsolicited inbound — there's no public IP on your private instances. Together: IGW for public-facing things, NAT Gateway for "private but needs outbound" things.

**Q3: When would you use a VPC endpoint?**
A: When you want a VPC to reach an AWS service privately (no traffic over the internet). Two types: **Gateway endpoints** for S3 and DynamoDB — free, configured as a route in your route table, traffic stays on the AWS backbone. **Interface endpoints** for nearly everything else (SSM, KMS, ECR, etc.) — an ENI in your subnet, paid (~$7-10/month each + data). Use cases: (1) compliance — keep traffic off the internet, (2) security — private subnets don't need NAT just to call AWS APIs, (3) cost — gateway endpoints to S3 avoid NAT data transfer charges, which add up fast for big workloads.

---

## Day 34 — Security groups vs NACLs

### Topics
- **Security Group**: virtual firewall on the **instance/ENI** level. **Stateful**: if you allow outbound, the response is implicitly allowed inbound. Allow-only (no deny rules). Can reference other security groups (e.g., "allow port 5432 from `app-sg`" — auto-tracks members).
- **Network ACL (NACL)**: firewall on the **subnet** level. **Stateless**: each packet evaluated independently. Has both ALLOW and DENY rules, numbered (lowest first wins). Default NACL is "allow all"; custom NACLs are "deny all" by default.
- Ephemeral ports: when an instance behind a NACL initiates outbound, the response comes back on a high-numbered ephemeral port. NACL must explicitly allow inbound `1024-65535` (or `32768-60999` for Linux clients) for return traffic. SGs handle this automatically.
- Default behavior: default VPC SG allows all outbound, denies all inbound. Default NACL allows all in both directions.
- Layered defense: SGs are the primary control. NACLs are usually left permissive but used for emergency blocks ("DDoS from this IP range → deny in NACL").

### Practice
1. In your `learning-vpc`, create SG `web-sg`: inbound 80/443 from `0.0.0.0/0`, outbound all.
2. SG `app-sg`: inbound port 8080 from `web-sg` (reference, not CIDR). Outbound all.
3. SG `db-sg`: inbound port 5432 from `app-sg`. Outbound all.
4. Launch instances or just create the SGs — observe how the references work
5. Create a custom NACL with: inbound rules `100 allow 80 from 0.0.0.0/0`, `110 allow 443`, `120 allow 22 from your IP`, `130 allow 1024-65535 from 0.0.0.0/0` (return traffic). Outbound: similar. Associate with a subnet.
6. Test: drop port 80 from NACL — site stops responding even if SG still allows it.

### Real-time task
> **Scenario:** Security team detects a DDoS coming from `203.0.113.0/24`. They want it blocked at the network layer (not at the app/LB). Implement.
> **Do:** Write `notes/day-34-emergency-block.md` covering: add a NACL DENY rule (e.g., rule number 50 — must be lower than any allow) for `203.0.113.0/24` on the subnets serving the affected app. Why NACL not SG (SGs are allow-only — you'd have to enumerate all allowed CIDRs). Mention the alternative: AWS WAF rule, or Shield Advanced if you have it. Include the "removal" procedure when the attack subsides.

### Interview Q&A
**Q1: List at least three differences between Security Groups and NACLs.**
A: (1) **State**: SGs are stateful, NACLs are stateless. SG return traffic is auto-allowed; NACLs need explicit ephemeral port rules. (2) **Scope**: SGs apply per instance/ENI, NACLs per subnet. (3) **Rules**: SGs allow-only; NACLs allow + deny. (4) **Order**: SG rules evaluated together (any allow = pass). NACL rules evaluated by number, first match wins. (5) **References**: SGs can reference other SGs by ID; NACLs only take CIDRs.

**Q2: An instance has an SG allowing port 443 inbound from anywhere. Connections still fail. What might be wrong?**
A: Several layers to check: (1) **NACL** — if a custom restrictive NACL on the subnet doesn't allow 443 inbound + ephemeral outbound. (2) **OS firewall** inside the instance (iptables/ufw) blocking. (3) **App not listening** on 443, or listening on `127.0.0.1` only (`ss -tulnp`). (4) **Cert issue** if HTTPS — TLS handshake failure looks like a connection drop to clients. (5) **Network ACL on the VPC peering / Transit Gateway** if traffic crosses VPCs. (6) **Wrong target IP** (public vs private). Methodical: telnet/nc from outside, from same VPC, from instance itself.

**Q3: You want to allow your application servers to talk to the database, but only from those specific app servers. How would you implement this in AWS?**
A: Create two SGs: `app-sg` attached to the app servers, `db-sg` attached to the RDS/EC2 database. On `db-sg`, add an inbound rule: `port 5432 from source: app-sg` (security group ID, not CIDR). This auto-includes any instance currently attached to `app-sg`, so when you add new app servers they immediately get DB access. When you remove them, access stops. No CIDR-based stale rules. This is the AWS pattern — always reference SGs, never IP ranges when both ends are in your VPC.

---

## Day 35 (Sunday) — Weekly Test + Hands-on Lab

> Format today: 30 min lab (build it) + 30 min test.

### Lab — Build a VPC from scratch (30 min)
Using only the AWS Console (not the wizard):
1. Create VPC `test-vpc-35` with CIDR `10.42.0.0/16`
2. Public subnet `10.42.0.0/24` in AZ-a
3. Private subnet `10.42.16.0/20` in AZ-a
4. IGW attached to the VPC
5. Public route table with `0.0.0.0/0 → IGW`, associated with the public subnet
6. NAT Gateway in the public subnet
7. Private route table with `0.0.0.0/0 → NAT GW`, associated with private subnet
8. Launch t2.micro Ubuntu in each subnet
9. SSH to public, then from public → private (using its private IP)
10. From private, `curl ifconfig.io` — should return the NAT GW's public IP (proves outbound works)
11. **DELETE EVERYTHING** when done — NAT GW alone is ~₹3000/month.

### Test (30 min)

#### Part A — Multiple Choice (10 × 1 pt)
1. Which IAM principle has no permanent credentials?
   a) User  b) Group  c) Role  d) Policy
2. The default Security Group on a new VPC:
   a) Allows all in, all out  b) Denies all in, allows all out  c) Denies all in, denies all out  d) Allows all in, denies all out
3. A subnet with a route `0.0.0.0/0 → IGW` is:
   a) Private  b) Public  c) Isolated  d) Hybrid
4. To allow a private subnet outbound to the internet:
   a) Attach IGW  b) Add public IPs to instances  c) Add a NAT Gateway in a public subnet  d) Open SG port 80
5. IMDSv2 protects against:
   a) DDoS  b) SSRF abuse of IMDS  c) Insider threats  d) DNS hijacking
6. EBS `gp3` differs from `gp2` mainly because:
   a) gp3 is HDD  b) gp3 IOPS is decoupled from volume size  c) gp3 is faster but pricier  d) gp3 is deprecated
7. Cross-account access in AWS is best done by:
   a) Sharing root credentials  b) Assuming a role in the target account  c) Copying IAM users  d) Using S3 bucket policies
8. NAT Gateway is required when:
   a) Public subnet instances need internet  b) Private subnet instances need outbound internet  c) Instances need a public IP  d) You want to encrypt traffic
9. A Security Group can reference:
   a) Only CIDR blocks  b) Only IP addresses  c) CIDR blocks and other Security Groups  d) Only NACLs
10. Explicit Deny in IAM:
    a) Can be overridden by Allow  b) Wins over Allow  c) Is ignored if any Allow exists  d) Only applies to root

#### Part B — Command Recall (10 × 1 pt)
1. Show your current AWS identity (account, user ARN)
2. List all EC2 instances in your default region
3. Create an S3 bucket called `learning-12345-test` (note: bucket names are global)
4. Describe one specific EC2 instance by ID
5. List all VPCs
6. List all subnets in a specific VPC ID
7. Get a list of all security groups
8. Get your AWS account ID via CLI
9. List your IAM users
10. Configure a new AWS CLI profile called `personal`

#### Part C — Scenario (3 × 5 pt)
1. **Onboarding the team to AWS.** Your company just opened a new AWS account. You're the lead. Walk through what you set up in the first hour: account security, IAM structure, billing safety, baseline networking.

2. **An EC2 in a private subnet can't reach the internet.** Walk through your diagnosis. Cover: route table, NAT GW, SG, NACL, and at least 2 less obvious causes (DNS, blackhole route, etc.).

3. **3-tier VPC.** Design a multi-AZ VPC for a web app with public ALB, private app tier, private DB tier. Give CIDRs, subnets, route tables, and SGs. Explain trust direction.

---

### Self-grading rubric
Pass = 25/35.

---

## Week 5 Mini-Deliverable Checklist
- [ ] AWS account with MFA on root + IAM admin user
- [ ] Billing alarms at $5 and $20
- [ ] AWS CLI configured + working
- [ ] `notes/day-29-aws-onboarding.md`
- [ ] `notes/day-30-github-oidc.md`
- [ ] `notes/day-31-userdata-vs-ami.md`
- [ ] `notes/day-32-backup-strategy.md`
- [ ] `notes/day-33-3tier-vpc.md` with architecture PNG
- [ ] `notes/day-34-emergency-block.md`
- [ ] Lab from Day 35 completed AND fully torn down
- [ ] Sunday test ≥70%

---

## Answer key

**Part A:** 1-c, 2-b, 3-b, 4-c, 5-b, 6-b, 7-b, 8-b, 9-c, 10-b

**Part B:**
1. `aws sts get-caller-identity`
2. `aws ec2 describe-instances`
3. `aws s3 mb s3://learning-12345-test`
4. `aws ec2 describe-instances --instance-ids i-xxxxxxxx`
5. `aws ec2 describe-vpcs`
6. `aws ec2 describe-subnets --filters "Name=vpc-id,Values=vpc-xxxxxxxx"`
7. `aws ec2 describe-security-groups`
8. `aws sts get-caller-identity --query Account --output text`
9. `aws iam list-users`
10. `aws configure --profile personal`

**Part C — model answers:**

*1. First-hour AWS account setup:*
(1) MFA on root, store creds in password manager + offline copy. (2) Create org admin IAM group + IAM users for each engineer, MFA-enforced. (3) Disable root access keys if any exist; from now root is for emergencies only. (4) Set billing alarms ($X / $5X / $20X thresholds). Cost Explorer enabled. Budgets if needed. (5) Set Region preferences (default region, allowed regions via SCP if Org). (6) Create separate accounts for prod/staging/dev via AWS Organizations + SCPs (single-account is a junior mistake). (7) Baseline networking: pre-built VPC per env with public/private/db subnets across 2-3 AZs. (8) IAM password policy: 14+ chars, rotation, no reuse. (9) Enable CloudTrail (org-wide) and GuardDuty.

*2. Private EC2 no internet:*
(1) Route table — does the private subnet have `0.0.0.0/0 → NAT Gateway`? Check association. (2) NAT GW — is it in a public subnet with IGW route? In "Available" state? (3) Public subnet of NAT GW — does ITS route table have IGW? (4) SG on the EC2 — outbound rules allow the destination port? (Default SG allows all out, so usually fine.) (5) NACL on private subnet — outbound + ephemeral inbound both allowed? (6) DNS — `resolv.conf` configured? (7) Less obvious: the EC2 has multiple ENIs and routing is broken; or VPC DNS is disabled (`enableDnsSupport`); or the AMI has a custom route that overrides default gateway; or the OS firewall (ufw) is on.

*3. 3-tier VPC `10.50.0.0/16`:*
| Subnet | CIDR | AZ | Type | Houses |
|---|---|---|---|---|
| pub-a | 10.50.0.0/24 | a | Public | ALB + NAT GW |
| pub-b | 10.50.1.0/24 | b | Public | ALB + NAT GW |
| app-a | 10.50.16.0/20 | a | Private | App EC2 / ECS |
| app-b | 10.50.32.0/20 | b | Private | App EC2 / ECS |
| db-a | 10.50.48.0/24 | a | Private | RDS primary |
| db-b | 10.50.49.0/24 | b | Private | RDS standby |
Route tables: 1 public RT (→ IGW) for both pub subnets; per-AZ private RT (→ AZ-local NAT GW) for app + db.
SGs: `alb-sg` inbound 80/443 from anywhere. `app-sg` inbound 8080 from `alb-sg`. `db-sg` inbound 5432 from `app-sg`. Trust direction strictly downhill: web → app → db.
