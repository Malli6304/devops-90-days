# Week 6 — AWS Storage/DB/LB + Terraform Intro (Days 36–42)

---

## Day 36 — S3

### Topics
- S3 is **object storage**, not a filesystem. Bucket → objects, keys, metadata. Buckets are globally unique names.
- Keys can have `/` in them but it's just a string — S3 fakes hierarchy. `aws s3 ls s3://bucket/prefix/` lists by prefix.
- **Storage classes** (matters for cost):
  - **Standard**: hot data, 99.99% availability, ~$0.023/GB/month
  - **Standard-IA** (Infrequent Access): retrieval fee, cheaper storage
  - **One Zone-IA**: single AZ, even cheaper
  - **Glacier Instant Retrieval**, **Glacier Flexible Retrieval**, **Glacier Deep Archive**: progressively cheaper, slower retrievals
  - **Intelligent-Tiering**: AWS auto-moves between classes based on access — set-and-forget
- **Versioning**: keep all versions of each object. Delete becomes a "delete marker" — recover by removing the marker. Best practice ON, costs more.
- **Lifecycle policies**: rules to transition (e.g., Standard → IA after 30 days, → Glacier after 90 days) and expire (delete after N days).
- **Access control**:
  - **Bucket policy** (JSON, attached to bucket — recommended for cross-account & public access decisions)
  - **IAM policy** (attached to user/role — recommended for "my own users")
  - **ACLs** (legacy — avoid; AWS now recommends "ACLs disabled" mode)
- **Public access**: by default ALL public access is blocked at account + bucket level. Unblocking requires explicit acknowledgement. Static site hosting requires explicit public read.
- **Presigned URLs**: temporary URL signed with your creds — grants time-limited access to a private object. Common for upload/download workflows.

### Practice
1. `aws s3 mb s3://your-bucket-name-12345` (must be globally unique)
2. Upload: `aws s3 cp localfile s3://your-bucket-name-12345/path/to/key`
3. List: `aws s3 ls s3://your-bucket-name-12345/` and `--recursive`
4. Enable versioning: Console → Bucket → Properties → Bucket Versioning → Enable
5. Upload the same file twice with different contents. Look at "Show versions" toggle.
6. Bucket policy that denies any non-TLS access (paste into Permissions → Bucket Policy):
   ```json
   {
     "Version": "2012-10-17",
     "Statement": [{
       "Sid": "DenyInsecureConnections",
       "Effect": "Deny",
       "Principal": "*",
       "Action": "s3:*",
       "Resource": ["arn:aws:s3:::your-bucket-name-12345", "arn:aws:s3:::your-bucket-name-12345/*"],
       "Condition": {"Bool": {"aws:SecureTransport": "false"}}
     }]
   }
   ```
7. Generate a presigned URL: `aws s3 presign s3://your-bucket/file.txt --expires-in 300` — copy the URL into a browser, downloads work. Wait 5 min, try again — expired.
8. Set up a lifecycle rule: transition to Standard-IA after 30 days, expire after 365.

### Real-time task
> **Scenario:** Your company stores customer-uploaded files in S3. Compliance requires: all uploads encrypted, no public access ever, all access logged, old files moved to Glacier after 1 year, deleted after 7 years.
> **Do:** Write `notes/day-36-s3-compliance.md` with the exact configuration: default encryption (SSE-S3 or SSE-KMS), Block Public Access ON, access logging to a separate bucket, lifecycle policy with transitions and expiration, MFA Delete optional, the bucket policy denying non-TLS + denying unencrypted uploads. Mention object lock for true immutability if regulators require it.

### Interview Q&A
**Q1: How do you make an S3 bucket private but allow a user to upload a file via the browser without giving them AWS credentials?**
A: **Presigned PUT URL**. Your backend generates a presigned URL for `s3:PutObject` on a specific key, valid for a short time (e.g., 5 minutes). The browser does a direct PUT to that URL — uploads bypass your backend. The bucket stays private; only this temporary URL has access. Pattern: client requests upload → backend returns presigned URL + the final S3 key → client PUTs directly → notifies backend. Saves bandwidth and avoids streaming uploads through your server.

**Q2: Bucket policy vs IAM policy — when use which?**
A: **IAM policy** is attached to the principal (user/role) — answer to "what can this user do?" Best when the user list is the natural unit of authorization. **Bucket policy** is attached to the bucket — answer to "who can access this bucket?" Best when you want one place to see all access (especially with mixed principals). **Cross-account access** requires a bucket policy because IAM policies in the other account can't grant access to your bucket. **Public access** must use a bucket policy. **Conditional access** (deny non-TLS, deny without encryption header) is usually cleaner in a bucket policy. Many real setups use both.

**Q3: What does "S3 eventual consistency" mean, and is it still a thing?**
A: Old S3 (pre-Dec 2020) had eventual consistency for overwrites and deletes — after `PUT` of an existing key, GET could briefly return old data. AWS removed this in Dec 2020 — S3 is now **strongly read-after-write consistent** for new objects AND overwrites. This was a long-standing point of pain (especially for data lakes) and a common interview question that's now mostly historical. Modern answer: S3 is strongly consistent for all operations. The list-after-write case used to lag too — also fixed.

---

## Day 37 — RDS, Route 53, CloudWatch

### Topics
**RDS:**
- Managed relational DB: MySQL, PostgreSQL, MariaDB, Oracle, SQL Server, Aurora (AWS-engineered Postgres/MySQL fork)
- **Multi-AZ**: synchronous standby in another AZ. **For high availability** (auto-failover). Standby is NOT read-accessible.
- **Read Replicas**: asynchronous replicas in same/different region. **For read scaling**. Can be promoted to primary in DR scenarios.
- These solve different problems. Multi-AZ ≠ Read Replica.
- Backups: daily automated snapshots (configurable retention 0-35 days) + transaction logs for point-in-time recovery
- Engine versions: prefer minor version auto-upgrade ON, major upgrade manual
- Connection limit varies by instance size — use a connection pooler (RDS Proxy) for serverless/spiky workloads

**Route 53:**
- DNS service + domain registrar
- Record types: A, AAAA, CNAME, MX, TXT, NS, SOA, SRV, **ALIAS** (Route-53-specific — like CNAME but works at zone apex and points to AWS resources without DNS lookup)
- **Routing policies**: Simple, Weighted (A/B testing, gradual cutover), Latency-based (route to lowest-latency region per user), Geolocation, Failover (primary/secondary with health check), Multi-value answer

**CloudWatch:**
- **Metrics**: time-series data. AWS services emit by default. Custom via `aws cloudwatch put-metric-data`.
- **Logs**: log groups → streams → events. Push from EC2/EKS via CloudWatch Agent or `awslogs` driver.
- **Alarms**: metric-based, three states (OK, ALARM, INSUFFICIENT_DATA). Can trigger SNS notifications, Auto Scaling actions, Lambda.
- **CloudWatch Logs Insights**: query language for logs (`fields @timestamp, @message | filter @message like /ERROR/ | sort @timestamp desc | limit 50`)

### Practice
1. Launch RDS db.t3.micro PostgreSQL in `learning-vpc` private subnets, Multi-AZ OFF (save cost), minimal storage. Create a DB Subnet Group covering both private subnets.
2. Add `db-sg` allowing port 5432 from `app-sg`. Place the RDS in this SG.
3. Connect from an EC2 in the public subnet: `psql -h <rds-endpoint> -U postgres -d postgres`
4. Take a manual snapshot. Modify the DB password. Restore from snapshot to a new instance — observe old password works.
5. **Delete RDS when done** — it's the most expensive thing on this list if forgotten.
6. Route 53: register a domain (or use an existing one). Create a hosted zone. Add a TXT record for ownership verification.
7. CloudWatch alarm: console → CloudWatch → Alarms → Create. Metric: `EC2 → Per-Instance Metrics → CPUUtilization`. Threshold > 70% for 2 datapoints in 5 min. Action: send to an SNS topic.

### Real-time task
> **Scenario:** Your team's RDS is reaching connection limit (Postgres `max_connections` exhausted) during traffic spikes. You can't grow the instance size for budget reasons. Fix.
> **Do:** Write `notes/day-37-rds-connection-pool.md` covering: AWS RDS Proxy (managed PgBouncer-like) as the standard solution, the client-side alternative (pgbouncer in your VPC), how to migrate without app code changes (Proxy provides a transparent endpoint), and the metric to monitor (`DatabaseConnections` from CloudWatch). Mention the cost tradeoff.

### Interview Q&A
**Q1: Multi-AZ vs Read Replica — when use which?**
A: **Multi-AZ** is for **high availability**: a synchronous standby in another AZ takes over within ~60s if the primary fails. The standby is NOT readable — you can't direct traffic to it for performance. Solves: "what if an AZ dies?" **Read Replica** is for **read scaling**: an asynchronous replica you point read-only queries at, freeing the primary for writes. Can be promoted to primary in disaster scenarios (manual). Solves: "my read traffic is killing the primary." Often combined: Multi-AZ primary + read replicas for scale.

**Q2: Alias record vs CNAME — when use the alias?**
A: **CNAMEs** can't exist at the zone apex (e.g., `example.com` itself). They also do an extra DNS lookup (CNAME → A) — costs a bit of latency. **ALIAS** (Route 53 only) is a synthetic record that resolves to AWS resources (ELB, CloudFront, S3 static site, API Gateway, another Route 53 record) directly, without an extra DNS hop. ALIAS works at the apex. ALIAS is FREE for queries against AWS resources (CNAME and A queries are billed). Use ALIAS whenever pointing at an AWS resource; use CNAME for external targets only.

**Q3: A CloudWatch alarm shows "INSUFFICIENT_DATA." What does that mean and how do you respond?**
A: The alarm hasn't received enough datapoints to evaluate — either the metric isn't being published (EC2 stopped reporting CPU? CloudWatch agent crashed?), or the time window is too short and the eval period hasn't filled. INSUFFICIENT_DATA is treated like "neither OK nor ALARM" — by default no action. Critical fix: configure `TreatMissingData` on the alarm to one of {missing, notBreaching, breaching, ignore} — for "instance might be dead" alarms, set `breaching` so missing data triggers the alarm. This is a classic interview gotcha.

---

## Day 38 — Load balancers + Auto Scaling

### Topics
- **ALB (Application Load Balancer)**: L7. Routes HTTP/HTTPS. Path/host/header/cookie-based rules. WebSocket, HTTP/2 native. Most common.
- **NLB (Network Load Balancer)**: L4. Ultra-low latency, millions of req/sec, TCP/UDP/TLS-passthrough. Use for non-HTTP or extreme throughput.
- **GLB (Gateway Load Balancer)**: for inline traffic inspection appliances (third-party firewalls, IDS). Niche.
- **CLB (Classic)**: legacy. Don't use for new work.
- **Target group**: backend pool. Health checks per target group. Multiple TGs per LB (path-based routing → TG-A or TG-B).
- **Listener**: port + protocol the LB accepts on (e.g., HTTPS:443). Has rules pointing to target groups.
- **Health checks**: protocol, path, threshold (consecutive successes/failures), interval, timeout. Critical to tune — too aggressive = flapping; too lax = stuck on dead instances.
- **Sticky sessions**: cookie-based or LB-generated. For stateful apps. Generally an anti-pattern — prefer stateless apps + external session store (Redis).
- **Auto Scaling Group (ASG)**: keeps N instances running. Launch template (configures the AMI/instance type/SG/IAM/user-data). Scaling policies: target tracking (e.g., keep avg CPU at 50%), step, scheduled.
- **Lifecycle hooks**: pause an instance launch/termination so you can run custom logic (e.g., warm cache before in-service, drain connections before terminating).

### Practice
1. Build a simple ALB+ASG in your `learning-vpc`:
   - Launch template with Ubuntu, user-data installs nginx + writes hostname to `/var/www/html/index.html`
   - ASG min=2, desired=2, max=4, across both public subnets (for simplicity — real apps put backends in private)
   - Target group HTTP:80, health check `/`, threshold 2/2, interval 30s
   - ALB listener HTTP:80 → target group
2. Browse to the ALB DNS — refresh and see different hostnames (different instances responding)
3. Set up target tracking scaling at CPUUtilization 50%
4. `stress` one instance to drive CPU up; observe ASG launching a new instance
5. Terminate an instance manually; observe ASG replacing it

### Real-time task
> **Scenario:** A new requirement: traffic to `app.example.com/api/*` goes to the new microservice (TG-api). Everything else continues to the monolith (TG-legacy). Don't disrupt existing users.
> **Do:** Document the ALB listener rule setup in `notes/day-38-alb-path-routing.md`. Rule priority order matters — `/api/*` rule must have a lower priority number than default. Include the AWS CLI commands (`aws elbv2 create-rule`) and the rollback (delete the rule = traffic back on monolith). Mention canary patterns: weighted target groups (90% legacy / 10% new, gradually shift).

### Interview Q&A
**Q1: ALB vs NLB — when use which?**
A: **ALB** for HTTP/HTTPS workloads — you need path/host routing, header inspection, WebSocket, OIDC integration, WAF. ALB terminates TLS (so it can read content). **NLB** for: non-HTTP (TCP, UDP, raw TLS passthrough), millions of req/sec or sub-millisecond latency requirements, preserving the client source IP (NLB does, ALB rewrites — use the proxy protocol or X-Forwarded-For), or when you need a static IP per AZ. Rule: if it's HTTP and standard, ALB. Anything else → NLB.

**Q2: How does ASG decide which instance to terminate when scaling in?**
A: Default termination policy: (1) longest pending Spot interruption notice, (2) prefer instances closest to the next billing hour (legacy from per-hour billing — now per-second so this matters less), (3) instance with the oldest launch configuration (encourages refresh), (4) random tie-break. You can override with custom policies: `OldestInstance`, `NewestInstance`, `OldestLaunchConfiguration/Template`, `ClosestToNextInstanceHour`. For graceful behavior: use lifecycle hooks to drain connections / deregister from service discovery before termination.

**Q3: Your ALB health checks are flapping — targets keep going in and out of "healthy." What do you investigate?**
A: (1) **Threshold too tight**: HealthyThresholdCount=2 + UnhealthyThresholdCount=2 with interval 10s = could flap with one transient blip. Loosen to 3+ for unhealthy. (2) **Path too heavy**: `/` does a full DB query. Use a cheap `/healthz` endpoint that returns 200 without external calls. (3) **App startup time**: targets registered before app is ready. Increase `HealthCheckGracePeriod` in ASG. (4) **TCP RSTs from app**: app pool maxed out, dropping connections. Check app metrics. (5) **SG blocks**: ALB → backend traffic blocked intermittently? Rare but possible. (6) **Backend CPU/mem pressure** causing timeouts. Look at CW metrics for the backend at flap timestamps.

---

## Day 39 — AWS CLI deep dive

### Topics
- Profile-based config: `~/.aws/config` (regions, output formats) + `~/.aws/credentials` (keys)
  ```
  [profile work]
  region = ap-south-1
  output = json
  ```
- Switching: `aws --profile work s3 ls` or `export AWS_PROFILE=work && aws s3 ls`
- SSO config: `aws configure sso` — modern way to use temporary creds from an Identity Center (formerly SSO)
- `--query` with JMESPath: extract specific fields. `--query 'Reservations[].Instances[].[InstanceId,State.Name,Tags[?Key==\`Name\`].Value|[0]]'`
- `--output`: `json` (default), `text` (tab-separated), `table` (human-readable), `yaml`
- Pagination: many list calls return paginated; `--max-items 50`, `--no-paginate`, or `aws ec2 describe-instances --no-cli-pager`
- Useful commands:
  - `aws sts get-caller-identity` (who am I)
  - `aws configure list` (current config)
  - `aws ec2 describe-instances` (with `--filters Name=tag:Env,Values=prod`)
  - `aws s3 sync` (rsync-like for buckets)
  - `aws logs tail /aws/lambda/myfunc --follow` (tail logs)
  - `aws ssm start-session --target i-xxx` (shell into EC2 without SSH)

### Practice
1. Create a second profile: `aws configure --profile sandbox` (use same keys for now — or create separate IAM user)
2. Practice: `aws --profile sandbox sts get-caller-identity`
3. Redo Week 5's VPC build via CLI:
   ```
   VPC_ID=$(aws ec2 create-vpc --cidr-block 10.99.0.0/16 --query 'Vpc.VpcId' --output text)
   aws ec2 create-tags --resources $VPC_ID --tags Key=Name,Value=cli-vpc
   SUBNET_ID=$(aws ec2 create-subnet --vpc-id $VPC_ID --cidr-block 10.99.0.0/24 --availability-zone ap-south-1a --query 'Subnet.SubnetId' --output text)
   IGW_ID=$(aws ec2 create-internet-gateway --query 'InternetGateway.InternetGatewayId' --output text)
   aws ec2 attach-internet-gateway --internet-gateway-id $IGW_ID --vpc-id $VPC_ID
   # ... etc
   ```
4. Query: "show all running instances with their Name tag":
   ```
   aws ec2 describe-instances \
     --filters "Name=instance-state-name,Values=running" \
     --query 'Reservations[].Instances[].[InstanceId,Tags[?Key==`Name`]|[0].Value,State.Name]' \
     --output table
   ```
5. Clean up: `aws ec2 delete-vpc --vpc-id $VPC_ID` (will fail if it has dependencies — clean those first)

### Real-time task
> **Scenario:** Your team's docs say "EC2 instances must be tagged with Owner, Env, and Project." A new audit shows 30% are untagged. Find them and report.
> **Do:** Write `notes/day-39-tag-audit.sh` — a bash script that lists all EC2 instances missing one or more of {Owner, Env, Project}, outputting CSV: `instance_id,region,name,missing_tags`. Use `aws ec2 describe-instances --query` + `jq` or pure JMESPath. This is exactly the kind of ad-hoc tooling DevOps engineers write all the time.

### Interview Q&A
**Q1: How do you query just the InstanceId and Name tag of all running EC2s?**
A: `aws ec2 describe-instances --filters "Name=instance-state-name,Values=running" --query 'Reservations[].Instances[].[InstanceId, Tags[?Key==\`Name\`]|[0].Value]' --output table`. The JMESPath `Tags[?Key=='Name']|[0].Value` filters the tags array to find the Name tag and takes its Value (the `|[0]` is needed because filtering returns an array even of one item). Output `table` is human-readable; `text` is for piping to other shell tools.

**Q2: How do you safely run AWS CLI as different identities from the same machine?**
A: Multiple profiles in `~/.aws/credentials`/`config`. Either set `AWS_PROFILE` env var (`export AWS_PROFILE=prod`) or use `--profile prod` on each command. For SSO-based orgs: `aws configure sso` per role/account, then `aws sso login --profile prod-admin`. To assume a role temporarily: `aws sts assume-role --role-arn ... --role-session-name ...` and export the temporary creds. Tools like `aws-vault` add an extra layer of credential safety (stores creds in OS keychain, not plaintext files).

**Q3: A teammate ran `aws s3 rm s3://bucket/folder --recursive` and it deleted everything. The bucket has versioning ON. How do you recover?**
A: Versioning saves you — the delete created delete-markers; the actual objects are still there as previous versions. Recovery: (1) `aws s3api list-object-versions --bucket BUCKET --prefix folder/` shows all versions including delete markers. (2) For each affected object, `aws s3api delete-object --bucket BUCKET --key KEY --version-id <DELETE-MARKER-VERSION-ID>` removes the delete marker, restoring the previous version as latest. (3) Script it for many objects, or use the AWS Console's "Show versions" toggle for small recoveries. Lesson: ALWAYS enable versioning on production buckets. Without versioning, those deletes were permanent.

---

## Day 40 — Terraform basics

### Topics
- IaC (Infrastructure as Code): declare desired state in files, tool reconciles. Versioned in Git, peer-reviewable, repeatable.
- Terraform vs CloudFormation vs Pulumi: Terraform is multi-cloud, HCL syntax. CFN is AWS-only, JSON/YAML. Pulumi uses real programming languages.
- Core verbs: `init` (downloads providers, sets up backend), `plan` (preview changes), `apply` (execute), `destroy` (tear down).
- **State**: Terraform's memory of what exists. Stored in `terraform.tfstate` locally by default — **never commit to Git** (contains secrets in plaintext for some providers). For teams: remote backend (S3 + DynamoDB lock).
- File structure: `.tf` files in a directory = a "module" (the root module is what you `apply`). Resources, data sources, variables, outputs, providers.
- Resource block:
  ```hcl
  resource "aws_s3_bucket" "my_bucket" {
    bucket = "my-bucket-name"
  }
  ```
  Address: `aws_s3_bucket.my_bucket` — use to reference, target, taint, etc.
- Idempotency: running `apply` twice produces no changes (assuming nothing drifted).

### Practice
1. Install Terraform (Windows: `winget install Hashicorp.Terraform`; Linux/Mac: see hashicorp.com/install)
2. `terraform -version` should show 1.6+
3. Create `D:\infra\terraform-learn\main.tf`:
   ```hcl
   terraform {
     required_providers {
       aws = { source = "hashicorp/aws", version = "~> 5.0" }
     }
   }

   provider "aws" {
     region = "ap-south-1"
   }

   resource "aws_s3_bucket" "demo" {
     bucket = "yourname-tf-demo-${formatdate("YYYYMMDDHHmm", timestamp())}"
   }

   output "bucket_name" {
     value = aws_s3_bucket.demo.id
   }
   ```
4. `terraform init`, `terraform plan` (review), `terraform apply` (type yes)
5. Check the bucket in AWS console. Run `terraform apply` again — "no changes" (idempotent).
6. `terraform destroy` — clean up.
7. Examine `terraform.tfstate` (gitignore it!). See the JSON structure tracking what TF thinks exists.

### Real-time task
> **Scenario:** Your team wants to use Terraform but is worried about state file mishaps (committing it, corrupting it, two people running apply concurrently).
> **Do:** Write `notes/day-40-tf-state-best-practices.md` covering: never commit state, use remote backend (S3 + DynamoDB lock), state lock prevents concurrent applies, what happens if state and reality diverge (`terraform refresh`, manual fix with `terraform state rm`/`import`), how to recover from state corruption (S3 versioning on the bucket holding state). The DynamoDB lock table is one of the most asked Terraform questions.

### Interview Q&A
**Q1: What's in the Terraform state file and why does it matter?**
A: The state is Terraform's record of every managed resource: its real-world ID (e.g., `vpc-abc123`), its attributes, dependencies, and which resource block in your code maps to it. Matters because: (1) Terraform compares state to your code to compute the diff for `plan`. (2) Sensitive data (RDS passwords, output values) lives in state in plaintext — never commit. (3) Two people running `apply` simultaneously without locking can corrupt the state. (4) If state is lost, Terraform doesn't know what it manages; you'd have to `import` everything back.

**Q2: How do you handle Terraform state for a team of 5?**
A: **Remote backend**, almost always S3 + DynamoDB:
```hcl
terraform {
  backend "s3" {
    bucket         = "company-tfstate"
    key            = "envs/prod/terraform.tfstate"
    region         = "us-east-1"
    dynamodb_table = "terraform-locks"
    encrypt        = true
  }
}
```
S3 stores the state (versioned bucket! enable). DynamoDB table provides a lock — `terraform plan/apply` acquires it; concurrent applies wait or fail fast. Encryption on the bucket protects at-rest. IAM controls who can read/write the state. Alternatives: Terraform Cloud, GitLab/GitHub's TF state backend (newer).

**Q3: Terraform vs CloudFormation — why pick Terraform?**
A: Reasons to pick Terraform: (1) **Multi-cloud** — same tool for AWS + GCP + Azure + Cloudflare + GitHub + Datadog (huge ecosystem of providers). (2) **Better DSL** (HCL is more pleasant than YAML/JSON for medium-large stacks). (3) **Plan output is excellent** — you see exactly what will change before applying. (4) **Modules** ecosystem (terraform registry has thousands). (5) Faster iteration cycles. CloudFormation wins on: AWS-native integration (drift detection, stack policies), no third-party state, change sets, and is "free." For multi-cloud or modern DevOps stacks, Terraform is the default. Some shops use both: CFN for tight AWS-internal stuff, TF for everything else.

---

## Day 41 — Terraform deeper

### Topics
- **Variables**: typed inputs.
  ```hcl
  variable "region" {
    type    = string
    default = "ap-south-1"
  }
  variable "instance_count" {
    type        = number
    default     = 2
    description = "How many app servers"
  }
  ```
  Values from: defaults, `terraform.tfvars`, `-var-file`, `-var`, env vars `TF_VAR_region`.
- **Outputs**: published values from a module
- **Locals**: derived values, computed once
- **Data sources**: read existing infra (find an AMI, the default VPC, etc.):
  ```hcl
  data "aws_ami" "ubuntu" {
    most_recent = true
    owners      = ["099720109477"]
    filter {
      name   = "name"
      values = ["ubuntu/images/hvm-ssd/ubuntu-jammy-22.04-amd64-server-*"]
    }
  }
  # Use as: data.aws_ami.ubuntu.id
  ```
- **Modules**: directories of `.tf` files used as reusable components. Call with:
  ```hcl
  module "vpc" {
    source  = "terraform-aws-modules/vpc/aws"
    version = "5.1.0"
    name    = "my-vpc"
    cidr    = "10.0.0.0/16"
    # ...
  }
  ```
- **Lifecycle meta-arguments**: `create_before_destroy`, `prevent_destroy`, `ignore_changes`, `replace_triggered_by`
- **Count vs for_each**: `count` for N identical resources; `for_each` for resources keyed by map/set (better — no off-by-one when removing middle items)

### Practice
1. Refactor Day 40's S3 bucket code to use variables:
   ```hcl
   variable "bucket_suffix" { type = string }
   variable "tags" {
     type    = map(string)
     default = { Owner = "you", Env = "dev" }
   }
   resource "aws_s3_bucket" "demo" {
     bucket = "yourname-${var.bucket_suffix}"
     tags   = var.tags
   }
   ```
2. Add `terraform.tfvars`:
   ```hcl
   bucket_suffix = "tfdemo-1"
   tags = { Owner = "alice", Env = "dev", Project = "learning" }
   ```
3. Output the bucket ARN
4. Add a remote backend (use a different bucket — chicken-and-egg, create that bucket once via CLI, then put state in it):
   ```hcl
   terraform {
     backend "s3" {
       bucket         = "yourname-tfstate-bucket"
       key            = "learn/demo.tfstate"
       region         = "ap-south-1"
       dynamodb_table = "terraform-locks"
       encrypt        = true
     }
   }
   ```
5. `terraform init -migrate-state` (moves local state to S3)
6. Use the public AWS VPC module to build a VPC (less code than writing your own):
   ```hcl
   module "vpc" {
     source  = "terraform-aws-modules/vpc/aws"
     version = "5.1.0"
     name    = "tf-learn-vpc"
     cidr    = "10.77.0.0/16"
     azs     = ["ap-south-1a", "ap-south-1b"]
     public_subnets  = ["10.77.0.0/24", "10.77.1.0/24"]
     private_subnets = ["10.77.16.0/20", "10.77.32.0/20"]
     enable_nat_gateway = false  # save money for now
   }
   ```

### Real-time task
> **Scenario:** Your team has Terraform code that creates a VPC. The naming is hardcoded (`name = "prod-vpc"`). They want to use the same code for dev/staging/prod without copy-paste.
> **Do:** Refactor into a module + workspaces in `notes/day-41-tf-multienv.md`. Show two approaches: (1) terraform workspaces (`terraform workspace new dev`) with name interpolation `name = "${terraform.workspace}-vpc"`, (2) directory-per-env with shared module. Discuss tradeoffs: workspaces share backend but separate state files; dir-per-env is more verbose but allows env-specific configs/providers. Most teams pick dir-per-env for production work.

### Interview Q&A
**Q1: count vs for_each — when use which?**
A: **count** creates N resources by integer index — `aws_instance.web[0]`, `[1]`, `[2]`. Problem: removing the middle item (changing list `[a, b, c]` to `[a, c]`) shifts indices — Terraform sees this as "destroy b's old slot, recreate at new index" — destroys b AND c. **for_each** keys resources by string/map key — `aws_instance.web["alpha"]`, `["beta"]`. Removing "beta" only affects beta. Use `for_each` for any non-trivial list. Use `count` only for "exactly N truly identical resources" or `count = var.enable_thing ? 1 : 0` conditional creation pattern.

**Q2: How do you handle secrets in Terraform?**
A: Never commit secrets to code or state. Options: (1) **Pass via env var**: `TF_VAR_db_password=$(...)`. Still ends up in state, but not in code. (2) **Pull from a secrets manager**: `data "aws_secretsmanager_secret_version" "db" { secret_id = "prod/db" }` — TF reads it at plan time, sensitive output suppression hides it from logs. (3) **Don't put secrets in TF at all**: TF creates the resource, the app fetches secrets at runtime from Secrets Manager/SSM Parameter Store. Preferred for production. (4) Encrypt state at rest (S3 backend with KMS), restrict who can read state.

**Q3: What's a Terraform module, and what's the difference between root module and child module?**
A: A **module** is just a directory of `.tf` files. The **root module** is the one you `terraform apply` in — your working directory. Any module called via a `module "x" { source = ... }` block is a **child module**. Child modules can be local (`source = "./modules/vpc"`), from the public registry (`source = "terraform-aws-modules/vpc/aws"`), from Git (`source = "git::..."`), etc. Modules expose interfaces via `variable` (inputs) and `output` (outputs). Good modules are like good functions: clear inputs, no side-effects beyond what's documented, versioned.

---

## Day 42 — Project 2: Terraform AWS infrastructure + Sunday mini-test

### Project goal
Build a real, reusable Terraform stack that creates a 2-AZ VPC + EC2 + ALB + Auto Scaling Group + S3 bucket. Modular structure. Variables. Remote backend. Outputs. README. **This is Project 2 on your resume.**

### Practice — Project 2 build
1. Create repo `terraform-aws-webstack` on GitHub
2. Structure:
   ```
   terraform-aws-webstack/
   ├── README.md
   ├── .gitignore  (includes *.tfstate, *.tfvars, .terraform/)
   ├── main.tf
   ├── variables.tf
   ├── outputs.tf
   ├── versions.tf
   ├── terraform.tfvars.example
   └── modules/
       ├── vpc/
       ├── alb/
       └── asg/
   ```
3. Implement:
   - **vpc module**: VPC + 2 public + 2 private subnets, IGW, 1 NAT GW (single-AZ to save cost — flagged in README), route tables
   - **alb module**: ALB in public subnets, target group, HTTP listener
   - **asg module**: launch template (Ubuntu, user-data installs nginx), ASG min=2 max=4
   - root: tie them together, remote backend (S3+DDB), outputs (ALB DNS, VPC ID)
4. Add `terraform.tfvars.example` with sample values. **`terraform.tfvars` itself in `.gitignore`.**
5. Write README with: architecture diagram, prerequisites (AWS account, TF installed, backend bucket created), how to deploy, how to destroy, what each variable does, cost estimate
6. Test: `terraform fmt -recursive`, `terraform validate`, `terraform plan` clean
7. `terraform apply` once → visit ALB → see nginx welcome page → `terraform destroy`
8. Add a GitHub Actions workflow that runs `terraform fmt -check` and `terraform validate` on every PR

### Sunday mini-test (15 min, end of session)

#### Quick questions (10 × 1 pt)
1. Where is Terraform state stored by default?
2. What happens if two people run `terraform apply` simultaneously without state locking?
3. Name 3 ways to set a Terraform variable's value (besides defaults).
4. What's the JMESPath for "the InstanceId of the first running instance"?
5. RDS Multi-AZ standby — is it readable?
6. What does ALB stand for, and what layer does it operate at?
7. How do you make an S3 bucket reject all non-TLS traffic?
8. What's an ALIAS record (Route 53)?
9. When would you use a NAT Gateway vs a VPC Endpoint?
10. What's the AWS CLI command to show your current identity?

#### Self-grading
Pass = 7/10. Below 7 → revisit the relevant day before Week 7.

---

## Week 6 / Project 2 Deliverable Checklist
- [ ] `notes/day-36-s3-compliance.md`
- [ ] `notes/day-37-rds-connection-pool.md`
- [ ] `notes/day-38-alb-path-routing.md`
- [ ] `notes/day-39-tag-audit.sh`
- [ ] `notes/day-40-tf-state-best-practices.md`
- [ ] `notes/day-41-tf-multienv.md`
- [ ] **Project 2 repo `terraform-aws-webstack` on GitHub** — green CI, README, architecture diagram
- [ ] Sunday mini-test ≥7/10
- [ ] AWS resources from Project 2 destroyed (no idle NAT GW)

---

## Answer key (Sunday mini-test)
1. `terraform.tfstate` in the local directory (never commit). Production: S3 backend.
2. Without locking, both compute plans against the same state, both write — last-writer-wins, the other's changes are lost or state corruption. DynamoDB lock prevents this.
3. (a) `terraform.tfvars` file, (b) `-var` CLI flag, (c) `-var-file` CLI flag, (d) `TF_VAR_<name>` env vars, (e) variable definition file like `dev.auto.tfvars`.
4. `Reservations[].Instances[?State.Name==\`running\`]|[0].InstanceId`
5. No — standby is for failover only. Use Read Replica for readable secondary.
6. Application Load Balancer, Layer 7 (HTTP/HTTPS).
7. Bucket policy with `Condition: {"Bool": {"aws:SecureTransport": "false"}}` and `Effect: Deny`.
8. Route-53-only synthetic record that resolves to AWS resources (ELB, CloudFront, S3 static site) directly, no extra DNS hop, works at zone apex (unlike CNAME), free for queries to AWS resources.
9. NAT Gateway: outbound to anywhere on the internet. VPC Endpoint: private access to a specific AWS service without going through the internet (e.g., S3 from a private subnet without NAT).
10. `aws sts get-caller-identity`
