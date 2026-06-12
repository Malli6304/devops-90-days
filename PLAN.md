# 3-Month DevOps Learning Plan — Day-by-Day

**Started:** 2026-05-26
**Target completion:** 2026-08-25
**Time/day:** 1–2 hours
**Cloud focus:** AWS
**You:** DevOps Engineer (2 YOE) — re-learning from scratch to solidify fundamentals and crack stronger interviews

> Each day has: **Topics**, **Practice**, **Real-time task** (workplace scenario), and **Interview Q&A** (3+ questions with answers).
> Every **Day 7, 14, 21, 28…** is a **Sunday Test** — self-graded 60-min exam (MCQ + command recall + scenarios). Pass mark 70%; below that → redo the weakest day before moving on.
> Detailed day-by-day content lives in `weeks/week-XX.md` — open the file for your current week and follow the day's section.
> At session start, read `progress.md`, find last day done, open the right week file, pick up from the next day.

**Per-week files** (generated as we progress, or all upfront on request):
- `weeks/week-01.md` — Linux Internals & Filesystem (Days 1–7) ✅
- `weeks/week-02.md` — Linux Processes, Services, Shell Plumbing (Days 8–14)
- `weeks/week-03.md` — Networking for DevOps (Days 15–21)
- `weeks/week-04.md` — Git, GitHub, Bash (Days 22–28)
- `weeks/week-05.md` — AWS Fundamentals I (Days 29–35)
- `weeks/week-06.md` — AWS Storage/DB/LB + Terraform Intro (Days 36–42)
- `weeks/week-07.md` — Docker (Days 43–49)
- `weeks/week-08.md` — CI/CD (Days 50–56)
- `weeks/week-09.md` — Kubernetes Core (Days 57–63)
- `weeks/week-10.md` — K8s Advanced + Observability (Days 64–70)
- `weeks/week-11.md` — Capstone Project (Days 71–77)
- `weeks/week-12.md` — Interview Prep (Days 78–84)
- `weeks/week-13.md` — Mock + Apply (Days 85–90)

The short outline below (with Topics + Practice only) stays as the quick map — full daily detail is in the week files.

---

# MONTH 1 — FOUNDATIONS (Days 1–28)

## Week 1 — Linux Internals & Filesystem

### Day 1 — Linux landscape + environment setup
- **Topics:** Linux kernel vs distro, Ubuntu/RHEL/Amazon Linux differences, package managers per family, why Ubuntu LTS dominates cloud
- **Practice:** Install WSL2 + Ubuntu 22.04 on Windows 11, set up Windows Terminal, configure default user, install zsh + oh-my-zsh (optional)
- **Interview angle:** "What's the difference between Ubuntu and CentOS?" "Why did Red Hat kill CentOS?"

### Day 2 — Filesystem hierarchy + navigation
- **Topics:** FHS standard (`/`, `/etc`, `/var`, `/usr`, `/opt`, `/tmp`, `/proc`, `/sys`, `/dev`), absolute vs relative paths, hidden files, symlinks vs hardlinks
- **Practice:** `cd`, `ls -la`, `pwd`, `tree`, `ln -s`, `ln`, `stat`, `realpath`, explore `/proc/cpuinfo` and `/proc/meminfo`
- **Interview angle:** "Difference between hard link and soft link?" "What is `/proc`?"

### Day 3 — File operations + viewing
- **Topics:** Copy/move/remove semantics, globbing (`*`, `?`, `[abc]`), wildcards, viewing files (cat/less/more/head/tail), `tail -f` for logs
- **Practice:** `cp -r`, `mv`, `rm -rf` (carefully), `find` with `-name`, `-type`, `-mtime`, `-exec`; `tail -f /var/log/syslog`
- **Interview angle:** "How do you find files modified in the last 7 days?" "How do you find and delete `.tmp` files older than 30 days?"

### Day 4 — Text editors (vim survival)
- **Topics:** Modes (normal/insert/visual/command), motion (`hjkl`, `w`, `b`, `gg`, `G`), edit (`i`, `a`, `o`, `dd`, `yy`, `p`), search (`/`, `?`, `n`)
- **Practice:** Edit a config file with vim, exit (`:wq`, `:q!`), do `vimtutor` once
- **Interview angle:** Live troubleshooting always uses vim on remote servers — at minimum you must edit/save/quit confidently

### Day 5 — Permissions deep dive
- **Topics:** rwx for user/group/other, octal notation (755, 644, 600), `umask`, SUID/SGID/sticky bit, `chmod`, `chown`, `chgrp`, ACLs (`getfacl`/`setfacl`) overview
- **Practice:** Create a script, make it executable, change owner, set 755 vs 644, demonstrate SUID with `/usr/bin/passwd`
- **Interview angle:** "What does `chmod 755` mean?" "What's SUID and where is it used?" "Why can't I `cd` into a directory I own but lacks `x`?"

### Day 6 — Users, groups, sudo
- **Topics:** `/etc/passwd`, `/etc/shadow`, `/etc/group`, `useradd` vs `adduser`, `usermod`, password aging, `sudoers` file, `visudo`
- **Practice:** Create a user, add to a group, give sudo access for one specific command only via `/etc/sudoers.d/`
- **Interview angle:** "How do you give a user sudo access to only restart nginx?"

### Day 7 — Week 1 review + cheatsheet
- **Topics:** Consolidate week 1 in your own words
- **Practice:** Write `notes/linux-week1.md` with 30+ commands you actually ran. Push to GitHub.
- **Mini-deliverable:** Cheatsheet committed.

## Week 2 — Linux Processes, Services, Shell Plumbing

### Day 8 — Processes & signals
- **Topics:** Process tree (`ps -ef`, `ps auxf`, `pstree`), PID/PPID, foreground/background (`&`, `Ctrl+Z`, `bg`, `fg`, `jobs`), `nohup`, `disown`, signals (SIGTERM, SIGKILL, SIGHUP)
- **Practice:** Start a process, suspend it, background it, kill with different signals, observe behavior
- **Interview angle:** "Difference between `kill -9` and `kill -15`?" "What happens to child processes when parent dies?"

### Day 9 — Process monitoring & resource usage
- **Topics:** `top`/`htop`, load average (1/5/15 min — what they actually mean), `vmstat`, `iostat`, `free -h`, `uptime`
- **Practice:** Run stress test (`stress` or `yes > /dev/null`), watch `htop`, interpret load average vs CPU%
- **Interview angle:** "Server load average is 8.0 — is that bad?" (Answer: depends on core count.)

### Day 10 — systemd & service management
- **Topics:** systemd vs SysV init, unit files, `systemctl start/stop/restart/reload/enable/disable/status`, journalctl, custom service unit
- **Practice:** Write a custom `.service` file for a Python script, enable it, check logs with `journalctl -u`
- **Interview angle:** "How do you make a script run on boot?" "Difference between `restart` and `reload`?"

### Day 11 — Pipes, redirection, grep/awk/sed
- **Topics:** stdin/stdout/stderr, `|`, `>`, `>>`, `2>`, `2>&1`, `&>`, `/dev/null`, `tee`; grep regex basics; awk fields; sed substitution
- **Practice:** Parse `/var/log/auth.log` for failed SSH attempts, count unique IPs, extract usernames with awk
- **Interview angle:** "How would you find the top 10 IPs in an access log?" — this is a classic.

### Day 12 — Disk, filesystem, mounts
- **Topics:** `df`, `du`, `lsblk`, `mount`/`umount`, `/etc/fstab`, ext4 vs xfs, swap, LVM concept (PV/VG/LV)
- **Practice:** Attach a virtual disk in WSL or read `lsblk` output; understand `/etc/fstab` format
- **Interview angle:** "How do you add a new disk on a Linux server permanently?"

### Day 13 — Network from CLI
- **Topics:** `ip addr` / `ip route` (not the old `ifconfig`/`route`), `ss -tulnp` (replaces `netstat`), `ping`, `traceroute`/`mtr`, `dig`/`nslookup`, `curl -v`
- **Practice:** Find which process is listening on port 443, debug DNS with `dig +trace`, inspect HTTP headers with `curl -I`
- **Interview angle:** "Which command shows what process is listening on port 8080?" "How do you debug DNS resolution?"

### Day 14 — Week 2 mini-lab
- **Topics:** Consolidation
- **Practice:** Install nginx, write a systemd override to change its restart policy, serve a custom page, scrape its access log with grep/awk to count requests by status code
- **Mini-deliverable:** Lab notes in `notes/linux-week2-lab.md` with screenshots

## Week 3 — Networking for DevOps

### Day 15 — TCP/IP model & encapsulation
- **Topics:** OSI vs TCP/IP, layers L1–L7, encapsulation (Ethernet → IP → TCP → HTTP), MTU, fragmentation
- **Practice:** `tcpdump -i any -nn port 80` while doing `curl http://example.com`, observe the handshake
- **Interview angle:** "Walk through what layers a packet goes through."

### Day 16 — IPv4, subnets, CIDR
- **Topics:** IPv4 structure, public vs private ranges (10.x, 172.16–31.x, 192.168.x), CIDR notation, subnet math, broadcast/network address
- **Practice:** For `10.0.0.0/16` — how many IPs, what's the network/broadcast? For `/24`, `/27`? Use `ipcalc`.
- **Interview angle:** "How many IPs in a /24?" (256, ~251 usable in AWS). "How would you split a /16 VPC into 4 subnets?"

### Day 17 — DNS
- **Topics:** Record types (A, AAAA, CNAME, MX, NS, TXT, SOA, SRV), recursive vs authoritative resolvers, TTL, propagation, DNS over UDP/TCP
- **Practice:** `dig +trace google.com`, `dig MX gmail.com`, `dig TXT _dmarc.google.com`
- **Interview angle:** "What's the difference between A and CNAME?" "Can the apex domain be a CNAME?" (No, that's why ALIAS records exist.)

### Day 18 — HTTP/HTTPS
- **Topics:** Methods (GET/POST/PUT/PATCH/DELETE/HEAD/OPTIONS), status codes (2xx/3xx/4xx/5xx — especially 301 vs 302, 502 vs 504), headers, cookies, TLS handshake basics
- **Practice:** Use `curl -v -X POST -d` to send requests; inspect a real cert with `openssl s_client -connect google.com:443`
- **Interview angle:** "Difference between 502 and 504?" "What happens during a TLS handshake?"

### Day 19 — SSH deep dive
- **Topics:** Key types (RSA/ED25519), `~/.ssh/config`, ProxyJump, agent forwarding, port forwarding (`-L`, `-R`, `-D`), known_hosts, authorized_keys
- **Practice:** Set up SSH config with aliases, jump host via ProxyJump, local port forward to access a "private" service
- **Interview angle:** "Bastion host setup — explain it." "Difference between -L and -R port forwarding?"

### Day 20 — Firewalls, NAT, load balancing concepts
- **Topics:** Stateful vs stateless firewalls, iptables/nftables overview, SNAT vs DNAT, load balancing (L4 vs L7), reverse proxy concept
- **Practice:** Set up nginx as a reverse proxy in front of two backend ports, test with curl
- **Interview angle:** "What's the difference between L4 and L7 load balancing?" "When would you use each?"

### Day 21 — Week 3 deliverable
- **Practice:** Write `notes/networking-day21.md` answering: "What happens end-to-end when I type https://api.github.com in a browser?" — cover DNS, TCP, TLS, HTTP, response.
- **Mini-deliverable:** That doc, committed.

## Week 4 — Git, GitHub, Bash

### Day 22 — Git fundamentals
- **Topics:** Object model (blobs, trees, commits, refs), `init`, `add`, `commit`, `status`, `log --oneline --graph --all`, `diff`, `show`
- **Practice:** Initialize a repo, make 5 commits with meaningful messages, view history
- **Interview angle:** "What's the difference between `git diff` and `git diff --cached`?"

### Day 23 — Branches, merge, rebase
- **Topics:** Branch creation/switching, fast-forward vs three-way merge, conflict resolution, rebase vs merge (and when to use each), `git pull --rebase`
- **Practice:** Create a feature branch, make conflicting changes, resolve. Then redo with rebase.
- **Interview angle:** "Rebase vs merge — when do you use which?" "What does `git pull` actually do?"

### Day 24 — Remotes, GitHub, SSH keys
- **Topics:** `remote add`, `push`, `fetch` vs `pull`, tracking branches, SSH key setup for GitHub, `.gitignore`, tags
- **Practice:** Create a GitHub account if you haven't, set up SSH keys, push a repo
- **Interview angle:** "Fetch vs pull?" "What's a detached HEAD?"

### Day 25 — Advanced Git
- **Topics:** `git reset` (soft/mixed/hard), `git revert`, `git stash`, `git cherry-pick`, `git reflog` (your safety net), `git log` filtering
- **Practice:** "Accidentally" commit to wrong branch, recover with reflog. Cherry-pick a commit. Reset and recover.
- **Interview angle:** "Reset vs revert?" "How do you recover a deleted branch?" (reflog)

### Day 26 — Bash scripting I
- **Topics:** Shebang, variables, quoting (single vs double), command substitution `$(...)`, arithmetic `$(())`, `if/elif/else`, test operators (`[[ ]]`, `-f`, `-d`, `-z`, `-n`, `==`, `=~`)
- **Practice:** Write a script that checks if a service is running, restarts it if not, and logs the result
- **Interview angle:** "Difference between `[` and `[[`?" "Why double quote variables?"

### Day 27 — Bash scripting II
- **Topics:** Loops (`for`, `while`, `until`), functions, exit codes, `set -euo pipefail`, `trap`, positional args `$1 $@ $#`, `getopts`
- **Practice:** Write a script that takes a list of hostnames as args, pings each, outputs CSV of results
- **Interview angle:** "What does `set -euo pipefail` do, and why use it?"

### Day 28 — Project 1
- **Practice:** **Health-check + report bash script**
  - Takes a config file with hostnames
  - Pings each, checks if a port is open, hits an HTTP endpoint
  - Outputs a colored summary to terminal and a JSON report file
  - Has `--help`, proper exit codes, error handling
- **Mini-deliverable:** Public GitHub repo `devops-bash-scripts` with README. **Add to your portfolio.**

---

# MONTH 2 — CORE DEVOPS (Days 29–56)

## Week 5 — AWS Fundamentals I

### Day 29 — AWS account setup + billing safety
- **Topics:** Account vs root user, billing dashboard, free tier limits, **billing alarms (do this first)**, AWS regions vs AZs, support plans
- **Practice:** Create AWS account, enable MFA on root, create a billing alarm at $5 and $20, create a non-root IAM admin user, log in as that user from now on
- **Interview angle:** "Why shouldn't you use the root account day-to-day?"

### Day 30 — IAM
- **Topics:** Users, groups, roles, policies (managed vs inline vs custom), trust policy vs permission policy, `assume role`, instance profiles, policy evaluation logic
- **Practice:** Create an IAM user with `AmazonS3ReadOnlyAccess`, then create a role EC2 can assume to read S3
- **Interview angle:** "Difference between a user and a role?" "How does policy evaluation work when there's both an allow and a deny?"

### Day 31 — EC2 basics
- **Topics:** AMI, instance types (t/m/c/r families), key pairs, EBS root volume, instance metadata (IMDSv2), user data scripts
- **Practice:** Launch a t2.micro Ubuntu, SSH in, run a user-data script that installs nginx
- **Interview angle:** "What's IMDSv2 and why is it more secure than v1?" (SSRF attack prevention)

### Day 32 — EBS, snapshots, AMIs
- **Topics:** EBS volume types (gp3, io2, st1, sc1), encryption, snapshots, creating a custom AMI, EBS vs instance store
- **Practice:** Attach an extra EBS volume, format it, mount it, add to `/etc/fstab`. Take a snapshot.
- **Interview angle:** "Difference between EBS and instance store?" "What happens to instance store data on stop?"

### Day 33 — VPC fundamentals
- **Topics:** VPC, CIDR, public vs private subnets, route tables, Internet Gateway, NAT Gateway vs NAT Instance, VPC endpoints (Gateway vs Interface)
- **Practice:** Build a VPC manually: `10.0.0.0/16` with one public `/24` and one private `/24`, IGW, route table — no wizard
- **Interview angle:** "How does a private subnet reach the internet for OS updates?" (NAT Gateway via route table)

### Day 34 — Security groups vs NACLs
- **Topics:** Security groups (stateful, instance-level, allow-only), NACLs (stateless, subnet-level, allow+deny + rule numbers), default behavior, common mistakes
- **Practice:** Restrict an EC2 SG to only your IP for SSH, allow 80/443 from anywhere
- **Interview angle:** Classic: "Difference between Security Groups and NACLs?" Be ready with 3+ distinctions.

### Day 35 — Week 5 lab
- **Practice:** From scratch, build a VPC with public+private subnets, launch an EC2 in the public subnet (web), one in private (db), SSH from your laptop to public, then jump to private. Document in `notes/aws-vpc-lab.md`.
- **Mini-deliverable:** Architecture diagram (draw.io or excalidraw) + screenshots

## Week 6 — AWS Storage/DB/LB + Terraform Intro

### Day 36 — S3
- **Topics:** Buckets, objects, keys/prefixes (it's not really a filesystem), storage classes (Standard, IA, Glacier), versioning, lifecycle policies, bucket policies vs ACLs vs IAM, presigned URLs, static website hosting
- **Practice:** Create a bucket, upload via console + CLI, enable versioning, write a bucket policy denying non-TLS access, generate a presigned URL
- **Interview angle:** "How do you make an S3 bucket private but allow temporary public access to specific objects?" (Presigned URLs.) "Bucket policy vs IAM policy?"

### Day 37 — RDS, Route 53, CloudWatch
- **Topics:** RDS engines, Multi-AZ vs Read Replica (different purposes!), backups vs snapshots; Route 53 record types, alias vs CNAME, routing policies (simple/weighted/latency/failover); CloudWatch metrics vs logs vs alarms, custom metrics, log groups
- **Practice:** Launch an RDS MySQL t3.micro, connect from EC2, view CloudWatch metrics. Create an alarm on CPU > 70%.
- **Interview angle:** "Multi-AZ vs Read Replica — when use which?" "Alias vs CNAME record?"

### Day 38 — Load balancers + Auto Scaling
- **Topics:** ALB vs NLB vs CLB (CLB is legacy), target groups, health checks, listener rules, ASG (launch templates, scaling policies, lifecycle hooks)
- **Practice:** Put an ALB in front of 2 EC2 instances, configure health check, terminate one and watch traffic shift
- **Interview angle:** "ALB vs NLB?" "How does ASG decide which instance to terminate when scaling in?"

### Day 39 — AWS CLI deep dive
- **Topics:** Install/configure (named profiles, ~/.aws/credentials, ~/.aws/config), `aws configure sso`, querying with `--query` (JMESPath), `--output table/json/text`, pagination
- **Practice:** Redo everything from Week 5 via CLI: create VPC, launch EC2, attach SG, all from terminal
- **Interview angle:** "How do you query just the InstanceId and State of all running EC2s?" (`aws ec2 describe-instances --query 'Reservations[].Instances[?State.Name==\`running\`].[InstanceId,State.Name]'`)

### Day 40 — Terraform basics
- **Topics:** IaC concept, declarative vs imperative, Terraform vs CloudFormation vs Pulumi, providers, resources, `init`/`plan`/`apply`/`destroy`, state file (what it is, why it matters)
- **Practice:** Install Terraform, write `main.tf` to create a single S3 bucket, init/plan/apply, then destroy
- **Interview angle:** "What's in the Terraform state file? Why is remote state important?"

### Day 41 — Terraform deeper
- **Topics:** Variables (`variable` blocks), outputs, `terraform.tfvars`, locals, data sources, modules (basic structure), backends (S3 + DynamoDB locking)
- **Practice:** Refactor yesterday's S3 code to use variables and outputs, then move state to an S3 backend
- **Interview angle:** "How do you handle state locking with multiple engineers?" (DynamoDB lock table.) "Module vs root module?"

### Day 42 — Project 2 — Terraform AWS infra
- **Practice:** Write Terraform that creates: VPC, public subnet, IGW, route table, SG, EC2 with nginx via user-data. Use variables, outputs, modular structure.
- **Mini-deliverable:** GitHub repo `terraform-aws-basics` with README explaining the design

## Week 7 — Docker

### Day 43 — Containers vs VMs, Docker architecture
- **Topics:** Namespaces + cgroups (the actual Linux primitives), why containers are not VMs, Docker daemon vs containerd vs runc, OCI standards
- **Practice:** Install Docker Desktop, run `docker info`, `docker version`, run `hello-world`, then `docker run -it ubuntu bash`
- **Interview angle:** "What's the difference between a container and a VM?" (Be specific: kernel sharing, isolation primitives.) "What is OCI?"

### Day 44 — Working with images and containers
- **Topics:** Image layers, `docker pull/run/ps/stop/rm/rmi/exec/logs/inspect`, port publishing (`-p`), env vars (`-e`), naming (`--name`), detached mode (`-d`)
- **Practice:** Run nginx, redis, mysql containers with custom ports, env vars, names; exec into them
- **Interview angle:** "What's the difference between an image and a container?"

### Day 45 — Dockerfile
- **Topics:** Instructions (`FROM`, `RUN`, `COPY`, `ADD`, `WORKDIR`, `ENV`, `ARG`, `CMD`, `ENTRYPOINT`, `EXPOSE`, `USER`, `HEALTHCHECK`), layer caching, multi-stage builds, `.dockerignore`
- **Practice:** Write a Dockerfile for a small Python Flask app (or Node), use multi-stage to keep image small
- **Interview angle:** "`CMD` vs `ENTRYPOINT`?" "`COPY` vs `ADD`?" "How does Docker layer caching work and how do you optimize it?"

### Day 46 — Image registries
- **Topics:** Docker Hub, ECR, GHCR, image tags (why `latest` is dangerous), `docker tag`, `docker push/pull`, image signing/scanning concept
- **Practice:** Tag and push your image to Docker Hub. Pull it from another machine (or fresh container).
- **Interview angle:** "Why is `:latest` considered an anti-pattern in production?"

### Day 47 — Volumes & networks
- **Topics:** Volume types (bind mount vs named volume vs tmpfs), Docker networks (bridge, host, none, overlay), DNS resolution between containers
- **Practice:** Run mysql with a named volume so data persists across container deletion. Two containers communicating via a custom bridge network.
- **Interview angle:** "Bind mount vs named volume — when use each?" "How do containers on the same network find each other?"

### Day 48 — docker-compose
- **Topics:** compose file structure, services, networks, volumes, depends_on, healthchecks, env files, `docker compose up/down/logs/exec`
- **Practice:** Write `docker-compose.yml` for a 3-container stack: Flask app + PostgreSQL + Redis. Verify everything talks.
- **Interview angle:** "What's the difference between `docker run` and `docker compose up`?" "Is compose suitable for production?"

### Day 49 — Project 3 — Dockerized app
- **Practice:** **Containerize a small app end-to-end**
  - Multi-stage Dockerfile (build → runtime)
  - docker-compose with app + database
  - Pushed to Docker Hub with semantic version tag (not :latest)
  - README explaining how to run it
- **Mini-deliverable:** Public Docker Hub image + GitHub repo

## Week 8 — CI/CD

### Day 50 — CI/CD concepts
- **Topics:** What is CI, CD (delivery vs deployment), pipeline stages (build → test → scan → deploy), artifacts, environments (dev/staging/prod), deployment strategies (rolling, blue-green, canary)
- **Practice:** Sketch your dream pipeline on paper for the Week 7 app
- **Interview angle:** "Continuous Delivery vs Continuous Deployment?" "Explain blue-green deployment."

### Day 51 — GitHub Actions I
- **Topics:** Workflow YAML structure, events/triggers (`push`, `pull_request`, `schedule`, `workflow_dispatch`), jobs, steps, runners, actions marketplace, secrets, `${{ github.* }}` context
- **Practice:** Write `.github/workflows/ci.yml` that runs `pytest` (or `npm test`) on every push and PR
- **Interview angle:** "Jobs vs steps?" "How do you pass data between jobs?" (artifacts or job outputs)

### Day 52 — GitHub Actions II — build & push image
- **Topics:** Matrix builds, caching, conditional steps, environments + protection rules, OIDC vs static AWS creds (use OIDC), reusable workflows
- **Practice:** Extend yesterday's workflow: on push to `main`, build Docker image, tag with git SHA, push to Docker Hub
- **Interview angle:** "How do you securely give GitHub Actions access to AWS without storing keys?" (OIDC + IAM role trust policy)

### Day 53 — Jenkins
- **Topics:** Why Jenkins still matters (legacy enterprises), master/agent architecture, freestyle vs pipeline jobs, Jenkinsfile (declarative), shared libraries
- **Practice:** Run Jenkins in Docker, create a pipeline job, write a Jenkinsfile that does the same build/test as your GH Actions one
- **Interview angle:** "Declarative vs scripted pipeline?" "How do you secure Jenkins?"

### Day 54 — Pipeline patterns
- **Topics:** Trunk-based vs gitflow, branch protection, mandatory PR reviews, semantic versioning, automated changelog, signed commits/tags
- **Practice:** Configure branch protection on your GitHub repo (require PR, require checks to pass)
- **Interview angle:** "Trunk-based vs gitflow — pros/cons?" "How do you enforce no direct pushes to main?"

### Day 55 — Secrets & supply chain
- **Topics:** Secret management (env vars are weak), AWS Secrets Manager, SSM Parameter Store, sealed-secrets/vault overview, image scanning (Trivy, Grype), SBOM concept
- **Practice:** Scan your Docker image with Trivy, fix at least one CVE (or note why you can't)
- **Interview angle:** "Where do you store secrets in your CI pipeline?" "What's an SBOM?"

### Day 56 — Project 4 — CI/CD pipeline
- **Practice:** Take Project 3 (Dockerized app). Add a GitHub Actions pipeline that:
  - Runs tests on every PR
  - Scans the image with Trivy
  - On merge to main, builds + pushes a versioned image
  - Has a CI badge in README
- **Mini-deliverable:** Green CI badge on your repo

---

# MONTH 3 — ADVANCED + INTERVIEW PREP (Days 57–90)

## Week 9 — Kubernetes Core

### Day 57 — K8s architecture
- **Topics:** Control plane (apiserver, etcd, scheduler, controller-manager) vs nodes (kubelet, kube-proxy, container runtime), why K8s, install minikube (or use Docker Desktop K8s), `kubectl` install
- **Practice:** Start cluster, `kubectl get nodes`, `kubectl cluster-info`, `kubectl get pods -A` (system pods)
- **Interview angle:** "Walk through what happens from `kubectl apply -f pod.yaml` to a running pod."

### Day 58 — Pods
- **Topics:** Pod = smallest unit, multi-container pods (sidecar pattern), pod lifecycle, init containers, probes (liveness/readiness/startup), resource requests/limits
- **Practice:** Write a pod manifest with nginx + a sidecar that tails its logs. Add liveness and readiness probes.
- **Interview angle:** "Liveness vs readiness probe?" "What happens if a liveness probe fails?" "What if readiness fails?"

### Day 59 — Deployments & ReplicaSets
- **Topics:** Deployment controller, rolling update strategy (`maxSurge`, `maxUnavailable`), rollback, scaling, ReplicaSet's actual role
- **Practice:** Create a Deployment, scale it, do a rolling update with a new image, then rollback
- **Interview angle:** "What's a Deployment vs a ReplicaSet vs a Pod?" "How does rolling update work?"

### Day 60 — Services
- **Topics:** ClusterIP, NodePort, LoadBalancer, ExternalName, headless service, kube-proxy modes, service discovery via DNS
- **Practice:** Expose your Deployment via each type; understand which is reachable from where
- **Interview angle:** "When use NodePort vs LoadBalancer vs Ingress?" "How does a Service know which pods to send traffic to?" (selectors → endpoints)

### Day 61 — ConfigMaps & Secrets
- **Topics:** ConfigMap as env/file/volume, Secret types, base64 is encoding not encryption, mounting as files vs envFrom, immutable configmaps
- **Practice:** Move your app's config to a ConfigMap, DB password to a Secret, mount accordingly
- **Interview angle:** "How are Secrets stored in K8s?" (etcd — encrypted at rest if you configured it). "Better solutions than raw K8s secrets?" (SealedSecrets, External Secrets Operator, Vault)

### Day 62 — Namespaces, labels, RBAC intro
- **Topics:** Namespaces (logical isolation, not security), labels and selectors (everywhere in K8s), annotations vs labels, basic RBAC (Role, RoleBinding, ClusterRole, ClusterRoleBinding)
- **Practice:** Create `dev` and `prod` namespaces, deploy your app to both, create a ServiceAccount + Role for read-only pod access in `dev`
- **Interview angle:** "Difference between Role and ClusterRole?" "Are namespaces a security boundary?" (No — by default.)

### Day 63 — Week 9 lab
- **Practice:** Take your Dockerized app from Week 7. Write full K8s manifests (Deployment + Service + ConfigMap + Secret + HPA). Deploy to minikube. Document in `notes/k8s-week9-lab.md`.
- **Mini-deliverable:** `k8s/` folder in your repo

## Week 10 — K8s Advanced + Observability

### Day 64 — Storage (PV, PVC, StorageClass)
- **Topics:** Persistent volume lifecycle, dynamic provisioning, StorageClass, accessModes (RWO/RWX/ROX), StatefulSet brief (vs Deployment)
- **Practice:** Run PostgreSQL as a StatefulSet with a PVC, kill the pod, verify data persists
- **Interview angle:** "StatefulSet vs Deployment — when use which?" "What's a StorageClass?"

### Day 65 — Ingress
- **Topics:** Ingress controller (nginx-ingress, traefik, ALB controller), Ingress resource, host/path-based routing, TLS termination, cert-manager + Let's Encrypt
- **Practice:** Install nginx-ingress on minikube, expose your app via Ingress with path routing
- **Interview angle:** "Service of type LoadBalancer vs Ingress — when and why?" "How does TLS termination at the ingress work?"

### Day 66 — Helm
- **Topics:** Charts, templating (Go templates), values.yaml, releases, repos, `helm install/upgrade/rollback/uninstall`, dependencies, hooks
- **Practice:** Convert your raw manifests into a Helm chart with values for image tag, replica count, env
- **Interview angle:** "Why Helm and not kustomize?" "What's a release?"

### Day 67 — AWS EKS
- **Topics:** EKS architecture, control plane managed, node groups (managed vs self-managed vs Fargate), IRSA (IAM Roles for Service Accounts), EBS CSI driver, EKS pricing (control plane = $0.10/hr)
- **Practice:** Read EKS docs and write a Terraform `eks` module skeleton — **don't actually spin one up unless budget allows** ($72/month minimum)
- **Interview angle:** "What's IRSA and why does it matter?" "Managed vs self-managed node groups?"

### Day 68 — Prometheus
- **Topics:** Pull-based model, exporters, PromQL basics, metric types (counter/gauge/histogram/summary), service discovery in K8s, recording rules vs alerting rules
- **Practice:** Install kube-prometheus-stack via Helm on minikube, write 5 PromQL queries (CPU per pod, p95 latency, error rate, etc.)
- **Interview angle:** "Why does Prometheus pull instead of push?" "Counter vs gauge?" "Histogram vs summary?"

### Day 69 — Grafana + Alertmanager
- **Topics:** Datasources, panels, variables, dashboards as code (provisioning), Alertmanager routing/grouping/silencing
- **Practice:** Build a Grafana dashboard for your app with: req rate, error rate (4xx, 5xx), p95 latency, pod CPU/memory. Set up an alert on error rate > 5%.
- **Interview angle:** "Walk through your monitoring stack" — be ready with a clear diagram.

### Day 70 — Logging
- **Topics:** Centralized logging concepts, ELK stack (Elasticsearch + Logstash + Kibana), Loki + Promtail (lighter alternative), fluentd/fluent-bit as agents, structured logging (JSON)
- **Practice:** Install Loki via Helm, query app logs in Grafana, search for errors
- **Interview angle:** "ELK vs Loki?" "Why is structured logging better?"

## Week 11 — Capstone Project (Days 71–77)

**Goal:** One polished end-to-end project that becomes the centerpiece of your resume.

### Day 71 — Design + README
- **Practice:** Write the README first. Project name, what it does, architecture diagram (excalidraw/draw.io), tech stack list, how to run locally. Commit empty repo with just README.

### Day 72 — Infra (Terraform): VPC + networking
- **Practice:** Terraform code for VPC, public/private subnets across 2 AZs, IGW, NAT, route tables, SGs. Modular structure.

### Day 73 — Infra: EKS (or EC2 if cost-sensitive) + RDS
- **Practice:** Terraform for the compute layer + a small RDS Postgres. If skipping EKS due to cost, use EC2 with Docker Compose on a single instance — still credible if documented honestly.

### Day 74 — App containerization + ECR
- **Practice:** Multi-stage Dockerfile, semantic version tags, image pushed to ECR. Terraform creates the ECR repo.

### Day 75 — Deploy to cluster
- **Practice:** Helm chart or raw manifests, ConfigMap/Secret for DB connection (use IRSA or AWS Secrets Manager External Secrets), Ingress with TLS via cert-manager

### Day 76 — CI/CD pipeline
- **Practice:** GitHub Actions: PR → test → scan → preview. main → build → push to ECR → deploy to cluster via `helm upgrade`. Use OIDC for AWS auth.

### Day 77 — Monitoring + runbook
- **Practice:** Prometheus + Grafana scraping app metrics. Grafana dashboard. One alert. Write `RUNBOOK.md` describing "if alert X fires, do these steps." **Push everything. This is your portfolio centerpiece.**

## Week 12 — Interview Prep (Days 78–84)

### Day 78 — Resume rewrite
- **Practice:** One page. Top of resume: this capstone project + Projects 1–4. Rewrite your current DevOps job in STAR-ish format with quantified impact ("Reduced deployment time from 30min → 5min by..."). Use strong verbs. Match keywords from 5 real job postings.

### Day 79 — LinkedIn + GitHub polish
- **Practice:** LinkedIn headline, About section, Featured projects pointing to GitHub. Turn on "Open to work" (recruiters-only mode). GitHub profile README pinning your 5 best repos.

### Day 80 — Linux + Networking interview Qs (top 50)
- **Practice:** Pick a top-rated "DevOps interview questions" GitHub repo. Go through Linux + networking sections. Write answers in `notes/interview-linux-networking.md` in your own words. Don't copy-paste.

### Day 81 — Docker + K8s interview Qs (top 50)
- **Practice:** Same approach. Cover: container internals, K8s components, troubleshooting CrashLoopBackOff/ImagePullBackOff/Pending, networking inside K8s.

### Day 82 — AWS + Terraform interview Qs (top 40)
- **Practice:** IAM scenarios, VPC design, when-to-use-what for AWS services, Terraform state corruption recovery, modules vs workspaces.

### Day 83 — CI/CD + Git interview Qs (top 30)
- **Practice:** Pipeline design, secret handling, rollback strategies, Git scenarios (rewriting history safely, recovering deletions).

### Day 84 — Behavioral + scenario Qs
- **Practice:** "Tell me about a time you broke production." "How do you handle on-call?" "Walk me through how you'd debug a 5xx spike." Write your answers — STAR format.

## Week 13 — Mock + Apply (Days 85–90)

### Day 85 — Mock interview 1 (self-recorded)
- **Practice:** Pick 10 random questions across topics. Record yourself (phone is fine) answering aloud. Watch back. Note: filler words, vague answers, things you "knew" but couldn't articulate.

### Day 86 — Mock interview 2 + fix weak areas
- **Practice:** Re-attack the 3 worst answers from Day 85. Record again. Improvement should be visible.

### Day 87 — System design lite
- **Practice:** "Design CI/CD for a 3-microservice e-commerce app." "Design observability for a multi-region web app." Sketch on paper, talk through tradeoffs.

### Day 88 — Apply: round 1
- **Practice:** Apply to 10 DevOps Engineer roles. Tailor resume keyword-wise for each (small tweaks, not full rewrites). Track in a spreadsheet (company / date / status).

### Day 89 — Apply: round 2 + recruiter outreach
- **Practice:** 10 more applications. Message 5 recruiters on LinkedIn — short note, link to capstone project.

### Day 90 — Final review
- **Practice:** Walk through your portfolio repos. Polish READMEs. Double-check every link works. Take screenshots of dashboards for the resume. **You're interview-ready.**

---

## Resources (free, no fluff)

- **Linux:** Linux Journey (linuxjourney.com), "The Missing Semester" (MIT)
- **Networking:** Practical Networking on YouTube
- **AWS:** Stephane Maarek's AWS Certified Solutions Architect course outline (use as topic map), AWS docs
- **Docker:** Mumshad Mannambeth (KodeKloud free course), Docker docs
- **Kubernetes:** Mumshad's CKA prep, kubernetes.io docs
- **Terraform:** HashiCorp Learn (learn.hashicorp.com)
- **Interview Qs:** `DevOps-Roadmap` / `awesome-devops-interview` on GitHub

## Ground rules

1. **Hands-on > watching.** If you didn't run the command, you didn't learn it.
2. **Commit to GitHub daily.** Even tiny commits. Green grid sells you.
3. **Don't skip Weeks 1–4 fundamentals.** Your sysadmin/DevOps work history makes you think you know them — interview at 2 YOE will probe deeper than your day job has.
4. **Compress later weeks if you fall behind, not the foundation.**
5. **Set AWS billing alarms before doing anything in AWS.** A forgotten EKS cluster = ₹6000/month for nothing.
