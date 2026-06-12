# Week 8 — CI/CD (Days 50–56)

---

## Day 50 — CI/CD concepts

### Topics
- **CI (Continuous Integration)**: every code change is automatically built, tested, and verified against the main branch. Goal: catch breakage fast, encourage small commits, keep `main` always shippable.
- **CD** has two meanings:
  - **Continuous Delivery**: every change that passes CI is *deployable* but requires manual approval to release
  - **Continuous Deployment**: every change that passes CI is *automatically* released to production
- Typical pipeline stages: **lint** → **build** → **unit tests** → **package/image** → **scan** → **integration tests** → **deploy to dev** → (gate) → **deploy to staging** → (gate) → **deploy to prod**
- **Environments**: dev (always latest), staging (release candidate), prod (released). May have additional ones: QA, perf, canary.
- **Deployment strategies**:
  - **Recreate**: stop old, start new. Simple, has downtime.
  - **Rolling**: replace instances N at a time. No downtime if app handles overlap. Default in K8s Deployments.
  - **Blue-Green**: stand up the new version (green) parallel to old (blue), cut traffic over atomically, keep blue around for instant rollback.
  - **Canary**: route a small % of traffic to the new version, monitor, gradually increase. Best for risk control.
  - **Feature flags**: deploy code dark, toggle at runtime. Decouples deploy from release.
- **Artifacts**: outputs of build that get passed to deploy (image, tarball, jar, helm chart, etc.). Should be versioned + immutable + signed.

### Practice
1. Sketch on paper (or in `notes/day-50-pipeline-sketch.md`) a pipeline for your Week 7 Dockerized app: lint → unit test → build image → scan → push → deploy
2. For each stage, write: tool you'd use, what triggers it, what the failure looks like
3. Read the CD Foundation's "DORA metrics": deployment frequency, lead time for changes, change failure rate, MTTR — interview gold

### Real-time task
> **Scenario:** Your VP of engineering asks: "How would you describe our CI/CD maturity? What should we invest in next?"
> **Do:** Write `notes/day-50-cicd-maturity.md` covering the 5 maturity levels (no automation → manual deploys → automated CI → continuous delivery → continuous deployment). For each, what's needed (test coverage, monitoring, rollback ability, feature flags, observability). Self-assess where a typical mid-size team sits. Make it a one-page exec-friendly memo.

### Interview Q&A
**Q1: Difference between Continuous Delivery and Continuous Deployment?**
A: Both share the same automation pipeline up to "ready to release." **Continuous Delivery** stops there — every commit produces a release candidate, but a human approves the production push (with a button, a Slack approval, a deployment window, etc.). **Continuous Deployment** removes that gate — every passing commit goes to prod automatically. CD requires high trust in your tests, monitoring, and rollback. Most companies practice delivery; only a few mature engineering orgs do full deployment (think Etsy, Netflix, GitLab). For 2 YOE interviews, knowing the distinction is enough.

**Q2: Explain blue-green deployment.**
A: You run two identical production environments — "blue" (current live) and "green" (new version). Deploy the new version to green, run smoke tests, then switch the load balancer / DNS to point at green. Blue stays running as instant rollback. After confidence builds, blue becomes the next deploy target. Pros: zero downtime, instant rollback. Cons: 2× infrastructure cost while both are running, complicated for stateful systems (DBs need careful migration plans), traffic switch is binary (no gradual). Variant: **canary** = blue-green but with gradual traffic shifting (5% → 50% → 100%) instead of an atomic flip.

**Q3: What does the term "shift left" mean in DevSecOps?**
A: Move things that traditionally happened late in the lifecycle (production, post-release) earlier into the dev/CI process. Examples: (1) security scanning during PR review (SAST, SCA, secret scanning), not pen-testing weeks after release. (2) integration tests on every PR, not just before release. (3) cost estimation in PR comments via Infracost. (4) policy checks (Open Policy Agent, Conftest) in CI to catch IAM mistakes before they hit AWS. Cheaper to fix issues early; faster feedback to devs. "DevSecOps" is largely about left-shifting security.

---

## Day 51 — GitHub Actions I

### Topics
- **Workflow** = YAML file in `.github/workflows/*.yml`
- Structure:
  ```yaml
  name: CI
  on:                # triggers
    push:
      branches: [main]
    pull_request:
    workflow_dispatch:   # manual button
    schedule:
      - cron: "0 6 * * *"   # daily 6am UTC

  jobs:
    test:                  # job ID
      runs-on: ubuntu-latest
      steps:
        - uses: actions/checkout@v4
        - name: Setup Python
          uses: actions/setup-python@v5
          with: { python-version: "3.12" }
        - run: pip install -r requirements.txt
        - run: pytest
  ```
- **Runners**: where jobs execute. `ubuntu-latest`, `windows-latest`, `macos-latest` (free for public repos; minutes-quota for private). **Self-hosted runners** for special needs (GPU, internal network access).
- **Actions**: reusable steps from the marketplace, referenced as `org/name@version`. Always pin: `actions/checkout@v4` not `@main`.
- **Secrets**: stored in repo (Settings → Secrets and variables → Actions). Used as `${{ secrets.MY_TOKEN }}`. NEVER echoed; masked in logs.
- **Contexts**: `${{ github.* }}`, `${{ env.* }}`, `${{ secrets.* }}`, `${{ runner.* }}`
- **Outputs**: pass data between steps/jobs. `echo "key=value" >> $GITHUB_OUTPUT`; consume via `steps.<id>.outputs.<key>`.
- **Matrix builds**: run same job over multiple combinations (e.g., Python 3.10, 3.11, 3.12)

### Practice
1. In your `dockerized-app` repo from Week 7, create `.github/workflows/test.yml`:
   ```yaml
   name: Test
   on: [push, pull_request]
   jobs:
     test:
       runs-on: ubuntu-latest
       steps:
         - uses: actions/checkout@v4
         - uses: actions/setup-python@v5
           with: { python-version: "3.12" }
         - run: pip install -r requirements.txt
         - run: pip install pytest
         - run: pytest -v
   ```
2. Push. Watch it run in GitHub Actions tab.
3. Add a matrix to test on Python 3.10, 3.11, 3.12:
   ```yaml
   strategy:
     matrix:
       python: ["3.10", "3.11", "3.12"]
   ```
4. Add a `lint` job that runs `shellcheck` if you have any shell scripts
5. Add a badge to README: `![CI](https://github.com/yourname/dockerized-app/actions/workflows/test.yml/badge.svg)`

### Real-time task
> **Scenario:** Your team's repo has 5 different test types (unit, integration, e2e, lint, security). They currently run serially on every PR taking 45 minutes. The lead asks you to make it faster without skipping any.
> **Do:** Write `notes/day-51-parallel-jobs.md` showing: how to split into parallel jobs (unit + lint + security as parallel jobs, integration depends on unit, e2e depends on integration), how to share artifacts between jobs (`upload-artifact` / `download-artifact`), how to cache deps (`actions/cache`), how to fail fast (`strategy.fail-fast: true`). Show before/after pipeline DAGs. Expected: 45min → 12min.

### Interview Q&A
**Q1: Difference between a job and a step in GitHub Actions?**
A: A **workflow** contains **jobs**. Jobs run on different runners (different machines/containers, in parallel by default unless `needs:` defines ordering). A **step** is one unit of work within a job — runs sequentially on the same runner. Steps share the same filesystem and env; jobs do not (need artifacts or outputs to pass data). Use jobs to parallelize and isolate (e.g., lint job, test job). Use steps to compose a job's work.

**Q2: How do you pass data between two jobs?**
A: Two main ways. (1) **Outputs** for small data (strings):
```yaml
jobs:
  produce:
    outputs:
      version: ${{ steps.x.outputs.version }}
    steps:
      - id: x
        run: echo "version=1.2.3" >> $GITHUB_OUTPUT
  consume:
    needs: produce
    steps:
      - run: echo "got ${{ needs.produce.outputs.version }}"
```
(2) **Artifacts** for files: `upload-artifact` in producer, `download-artifact` in consumer. Persist for the run; available across jobs and (with retention) after.

**Q3: How do you securely give GitHub Actions access to AWS without storing keys?**
A: **OIDC federation**. AWS IAM has a built-in OIDC provider for GitHub Actions. Steps: (1) Create an IAM OIDC provider in AWS pointing at `token.actions.githubusercontent.com`. (2) Create an IAM role with a trust policy restricting which repo/branch/env can assume it (e.g., `repo:myorg/myrepo:ref:refs/heads/main`). (3) Workflow uses `aws-actions/configure-aws-credentials@v4` with the role ARN — Actions exchanges its OIDC token for AWS temporary creds, no static keys involved. Benefits: rotation-free, no long-lived secrets, per-branch/per-env permission scoping, full audit in CloudTrail.

---

## Day 52 — GitHub Actions II — build & push image

### Topics
- Use `docker/login-action` + `docker/build-push-action` for image workflows
- **Buildx** = next-gen builder, supports multi-arch (amd64 + arm64) and remote build cache
- **Caching strategies**:
  - GHA cache: `cache-from: type=gha,scope=...`, `cache-to: type=gha,...`
  - Registry cache: push cache as a separate image tag in your registry
  - Layer cache from previous builds saves big % of build time
- **Versioning the image tag**: typical patterns
  - `${{ github.sha }}` — every commit = unique tag
  - `${{ github.run_number }}` — incrementing build number
  - On tag push: extract semver
- **Reusable workflows**: factor common steps into `.github/workflows/build.yml` callable from other workflows via `workflow_call`
- **Environments** + protection rules: define `production` env with required reviewers — deploy job pauses until approved
- **Concurrency**: prevent overlapping runs of the same workflow on the same branch:
  ```yaml
  concurrency:
    group: ${{ github.workflow }}-${{ github.ref }}
    cancel-in-progress: true
  ```

### Practice
1. Add to your existing test workflow OR create `.github/workflows/release.yml`:
   ```yaml
   name: Build & Push
   on:
     push:
       branches: [main]
     workflow_dispatch:

   jobs:
     build:
       runs-on: ubuntu-latest
       permissions:
         contents: read
         id-token: write   # for OIDC, if using AWS later
       steps:
         - uses: actions/checkout@v4
         - uses: docker/setup-buildx-action@v3
         - uses: docker/login-action@v3
           with:
             username: ${{ secrets.DOCKERHUB_USERNAME }}
             password: ${{ secrets.DOCKERHUB_TOKEN }}
         - id: meta
           uses: docker/metadata-action@v5
           with:
             images: yourdockerhub/dockerized-app
             tags: |
               type=sha
               type=raw,value=latest,enable={{is_default_branch}}
         - uses: docker/build-push-action@v5
           with:
             context: .
             push: true
             tags: ${{ steps.meta.outputs.tags }}
             cache-from: type=gha
             cache-to: type=gha,mode=max
   ```
2. Add `DOCKERHUB_USERNAME` and `DOCKERHUB_TOKEN` to repo secrets (use a Docker Hub PAT, not your password)
3. Push to main, observe the workflow building and pushing
4. Check Docker Hub — your image should appear with the SHA tag
5. Pull from another machine: `docker pull yourdockerhub/dockerized-app:sha-abc1234`

### Real-time task
> **Scenario:** Your team wants every PR to produce a "preview" image tagged with the PR number, so reviewers can pull it and test locally. After PR is closed, the preview image should be deleted to save space.
> **Do:** Write the workflow YAML in `notes/day-52-pr-preview-images.md`. Triggers: `pull_request: [opened, synchronize]` and `pull_request: [closed]`. On open/sync: build + push with tag `pr-${{ github.event.number }}`. On closed: call Docker Hub API (or GHCR API) to delete the tag. Mention security: PR-from-fork won't have access to your DOCKERHUB_TOKEN (fork PRs run with read-only token by default — design accordingly).

### Interview Q&A
**Q1: What's the difference between `docker/build-push-action` with and without Buildx?**
A: Without Buildx, you'd use the classic builder — works but slower, no multi-platform, no advanced cache. Buildx (BuildKit-based) adds: (a) multi-arch builds via QEMU (`platforms: linux/amd64,linux/arm64`), (b) layer caching to a registry or GHA cache (much faster CI), (c) better build secrets handling (`--secret`), (d) advanced Dockerfile features (mounts, `--mount=type=cache`). On modern CI, always use Buildx via `setup-buildx-action`.

**Q2: How would you make a deploy job wait for manual approval before running?**
A: GitHub Environments with protection rules. Define an `environment: production` in the deploy job:
```yaml
deploy:
  environment: production
  runs-on: ubuntu-latest
  steps: [...]
```
In repo Settings → Environments → production, add required reviewers (specific users/teams). When the workflow reaches this job, it pauses with a "Review pending" status. Approvers click "Review deployments" → "Approve and deploy" to continue. Bonus: define different environments (staging vs prod) with different approval rules.

**Q3: A workflow run is stuck or you want to cancel an in-flight one when a new commit comes in. How?**
A: `concurrency` block. Pattern:
```yaml
concurrency:
  group: ${{ github.workflow }}-${{ github.ref }}
  cancel-in-progress: true
```
Group key — runs in the same group cannot run concurrently. `cancel-in-progress` cancels the older one when a new one starts. Useful for: feature branch with rapid commits (only test the latest), avoiding parallel deploys to the same env. Drop `cancel-in-progress` if you want them to queue instead.

---

## Day 53 — Jenkins

### Topics
- **Jenkins** = open-source automation server, the old-guard CI tool. Still widely used in enterprises with self-hosted, regulated, or air-gapped needs.
- **Master/Controller** + **Agents (slaves)** architecture. Controller schedules jobs; agents execute (on different OSes, hardware, isolation needs).
- **Freestyle jobs** (legacy GUI-driven) vs **Pipeline jobs** (`Jenkinsfile` in repo, version-controlled). Modern Jenkins = pipelines.
- **Jenkinsfile** is Groovy-based DSL. Two syntaxes:
  - **Declarative** (recommended) — structured, `pipeline { ... stages { ... } }`
  - **Scripted** (older, more flexible, more dangerous)
- **Plugins ecosystem** — massive (1800+). Power and curse: most things have a plugin, but plugin management is the #1 Jenkins pain.
- **Shared libraries**: factor common pipeline code into a Git repo, import into Jenkinsfiles
- **Multibranch Pipeline**: auto-discover branches in a repo, create a pipeline per branch
- **Credentials**: stored centrally, referenced by ID (`withCredentials(...) { }`)
- Jenkins vs GitHub Actions: Jenkins is self-hosted, you own the infra (more control, more ops). GitHub Actions is SaaS, less to manage. For new projects today, Actions/GitLab CI usually wins unless you have specific needs Jenkins solves better.

### Practice
1. Run Jenkins in Docker:
   ```
   docker run -d --name jenkins -p 8080:8080 -p 50000:50000 \
     -v jenkins_home:/var/jenkins_home jenkins/jenkins:lts
   ```
2. `docker logs jenkins` to find the initial admin password (`/var/jenkins_home/secrets/initialAdminPassword`)
3. Visit http://localhost:8080, paste password, install suggested plugins
4. Create an admin user
5. Create a pipeline job. Use this `Jenkinsfile` (paste inline or point at your GitHub repo):
   ```groovy
   pipeline {
     agent any
     options { timeout(time: 30, unit: 'MINUTES') }
     stages {
       stage('Checkout') { steps { checkout scm } }
       stage('Test') {
         steps {
           sh 'pip install -r requirements.txt'
           sh 'pytest -v'
         }
       }
       stage('Build') {
         steps {
           sh 'docker build -t myapp:${BUILD_NUMBER} .'
         }
       }
     }
     post {
       always { echo "Pipeline finished: ${currentBuild.currentResult}" }
       failure { echo "Failed!" }
     }
   }
   ```
6. Run the job, observe stages

### Real-time task
> **Scenario:** You inherited a "Jenkins server" that's actually just a single VM with no backups, no agents, plugins pinned to versions from 2019, and one engineer who left has all the admin creds. Audit it.
> **Do:** Write `notes/day-53-jenkins-audit.md` as the audit + remediation plan. Cover: backup `$JENKINS_HOME`, plugin update strategy (don't update all at once — pinned set + tested upgrades), agent topology (move from "everything on controller" to dedicated agents), credentials cleanup (rotate, restrict, store in a real vault not Jenkins config), upgrade Jenkins LTS, RBAC. This is real DevOps work — exactly what a 2 YOE candidate is asked about.

### Interview Q&A
**Q1: Declarative vs scripted pipeline?**
A: **Declarative** (newer, recommended) has a structured syntax: `pipeline { agent ... stages { stage('name') { steps { ... } } } }`. Easier to read, has built-in safety (timeout, retry, post-conditions), most tooling/lint exists for it. **Scripted** is just Groovy — full programming language. Powerful but easy to write spaghetti and security holes. Rule: declarative for 95% of pipelines; drop to scripted only when you need something declarative can't express (rare).

**Q2: How do you secure Jenkins?**
A: Multi-layered. (1) Network: not exposed to the internet — only via VPN or jump host. (2) AuthN: SSO via OIDC/SAML; no shared accounts. (3) AuthZ: role-based access control (Matrix or Role Strategy plugin); least-privilege. (4) Agents: dedicated, ephemeral (Kubernetes plugin, EC2 spot agents) — kill after each build to limit blast radius. (5) Credentials: stored in Jenkins credentials store, ideally backed by HashiCorp Vault or AWS Secrets Manager. (6) Plugins: minimal install; audit updates; subscribe to Jenkins security advisories. (7) Pipeline approval: declarative pipelines only; sandbox enabled; restrict who can approve scripts that escape the sandbox. (8) Backup `$JENKINS_HOME` continuously.

**Q3: Jenkins vs GitHub Actions — when pick which?**
A: **Pick Actions when:** your code is already on GitHub, you want SaaS (less ops), you don't need self-hosted runners with special hardware, the workflows are typical CI/CD. **Pick Jenkins when:** you have strict on-prem/air-gap requirements (regulated industries), need complex agent topology with custom hardware/OSes, have existing Jenkins investment (shared libraries, plugins), or need flexibility Actions doesn't offer (yet). New projects in 2025 default to GitHub Actions / GitLab CI; Jenkins is brownfield. Knowing both is interview gold because real-world DevOps roles often inherit Jenkins.

---

## Day 54 — Pipeline patterns

### Topics
- **Branching strategies**:
  - **Trunk-based**: everyone commits to `main` (or short-lived feature branches < 1 day). Requires high test coverage. Used at Google, Etsy, etc.
  - **Git Flow**: `develop`, `feature/*`, `release/*`, `hotfix/*`, `main`. Heavy ceremony. Mostly fallen out of favor.
  - **GitHub Flow**: feature branches off `main`, PR review, merge to `main`, deploy. Most common today.
- **Branch protection rules** (GitHub): require PR review (≥1), require status checks (your CI), require linear history (no merges), require signed commits, restrict who can push to main
- **Semantic versioning**: `MAJOR.MINOR.PATCH`. Bump MAJOR for breaking, MINOR for features, PATCH for fixes. Used for libraries; apps often use `MAJOR.MINOR.commit`.
- **Conventional Commits**: `feat: add user search`, `fix: handle empty list`, `chore:`, `docs:`. Enables automated changelog + version bump (semantic-release, release-please).
- **Automated changelog**: tools like release-please scan commits, propose version bump, generate CHANGELOG.md, cut a release.
- **Signed commits**: `git commit -S` with GPG, or SSH commit signing (newer). Branch protection can require it.

### Practice
1. On your `dockerized-app` repo, configure branch protection:
   - Settings → Branches → Add rule for `main`
   - Require pull request before merging (1 approval)
   - Require status checks to pass — pick your CI workflow
   - Require linear history
   - Do not allow bypassing
2. Try to push directly to main — rejected. Open a PR — must pass CI + get review.
3. Set up Conventional Commits: install `commitlint` in repo (or just train yourself + add a `CONTRIBUTING.md`)
4. Try `release-please-action` or `semantic-release` in CI to automate versioning (advanced — optional)

### Real-time task
> **Scenario:** Your team is debating whether to use trunk-based or GitHub Flow. Half want long-lived feature branches "for stability." Half want continuous deploys to prod. Write a position memo.
> **Do:** Write `notes/day-54-branching-strategy-memo.md`. Cover: (1) what each strategy is, (2) prerequisites (test coverage, deployment automation, feature flags), (3) tradeoffs (release predictability vs change velocity), (4) recommendation for the team (be opinionated — probably "trunk-based + feature flags" for product velocity, with a release branch only if compliance forces it). Keep under one page. This kind of writing is what gets you promoted at senior level — practice it now.

### Interview Q&A
**Q1: Trunk-based vs Git Flow — pros and cons?**
A: **Trunk-based**: everyone commits to main (or merges very short feature branches). Pros: fast feedback, no merge hell, encourages small commits, integrates with continuous deployment. Cons: requires high test coverage and feature flags (you can't half-finish a feature on main). **Git Flow**: separate develop, feature, release, hotfix branches. Pros: explicit release lifecycle, suits regulated/long-cycle releases. Cons: lots of merges, hotfixes get complicated, slow integration, doesn't suit modern continuous delivery. Today: trunk-based for product engineering, Git Flow only when you genuinely have long release cycles (firmware, regulated software, etc.).

**Q2: How do you enforce that no one can push directly to main?**
A: GitHub Branch Protection Rules. Settings → Branches → Add rule for `main`: (1) Require PR before merging, (2) Require N approvals (1 minimum), (3) Require status checks to pass, (4) Require linear history (prevents force-pushes), (5) Require signed commits (optional, strict), (6) "Do not allow bypassing the above" (prevents admins from bypassing). For self-hosted GitLab/Bitbucket: equivalent "protected branches" feature. For sneaky bypasses, monitor with org-wide policies + branch protection rules at the org level.

**Q3: Why use Conventional Commits / semantic-release?**
A: Conventional Commits is a structured commit message format: `type(scope): description` (e.g., `feat(auth): add OAuth flow`, `fix(api): handle null body`). Combined with semantic-release / release-please, the commit history becomes the source of truth for: (1) determining the next version bump (`feat:` → minor, `fix:` → patch, `BREAKING CHANGE:` footer → major), (2) generating CHANGELOG.md automatically, (3) tagging releases, (4) publishing to npm/PyPI/Docker Hub with the right version. Eliminates the bikeshedding "what version do we bump to?" question — the commits decide.

---

## Day 55 — Secrets & supply chain

### Topics
- **Secret management** levels (worst → best):
  1. Hardcoded in code → 🚫 illegal at work
  2. Env vars in deployment config → exposed in logs, dumps, error messages
  3. CI secrets store (GitHub Secrets, GitLab CI vars) → fine for CI-time use
  4. Cloud-native: AWS Secrets Manager, SSM Parameter Store, GCP Secret Manager → versioned, audited, rotated
  5. Centralized: HashiCorp Vault, AWS KMS for envelope encryption → enterprise-grade
- **Secret zero problem**: how does your app get the credential to fetch secrets? Solutions: IAM role on the instance/pod (IRSA), workload identity, OIDC federation — the running context proves identity without a secret.
- **Image scanning** tools: **Trivy** (free, open source, scans OS packages + language libs + IaC + secrets in images), **Grype** (similar), **Snyk** (commercial, deeper), **AWS ECR Scanning** (built-in)
- **SBOM** (Software Bill of Materials): a machine-readable list of every dependency in your software. Formats: SPDX, CycloneDX. Tools: `syft` generates them, `grype` scans them.
- **Image signing**: Sigstore/Cosign. Sign images with a key (or ephemeral OIDC identity), consumers verify. Detects tampering and unauthorized publishes.
- **Supply chain attacks**: malicious dependencies (left-pad, ua-parser-js incident), typosquatted package names, compromised maintainers, build-system attacks (SolarWinds). Mitigations: dependency review, lockfiles, vendor pinning, runtime monitoring.

### Practice
1. Install Trivy: docs.aquasecurity.github.io/trivy
2. Scan your Project 3 image: `trivy image yourname/dockerized-app:1.0.0`
3. Try `trivy image --severity HIGH,CRITICAL --exit-code 1 yourname/dockerized-app:1.0.0` — exits non-zero if findings (useful in CI)
4. Generate SBOM:
   ```
   trivy image --format spdx-json --output sbom.json yourname/dockerized-app:1.0.0
   ```
5. Scan a Dockerfile: `trivy config Dockerfile` — detects misconfigurations (running as root, no HEALTHCHECK, etc.)
6. Test secret scanning: `trivy fs --scanners secret .` — should pick up any AWS keys/tokens
7. Sigstore cosign: install, generate a key, sign an image, verify

### Real-time task
> **Scenario:** Your team accidentally commits an AWS access key + secret to a public GitHub repo. You're paged.
> **Do:** Write `notes/day-55-leaked-key-runbook.md` as the incident runbook. Steps in order: (1) Rotate IMMEDIATELY in IAM (deactivate the leaked key, create a new one if needed). (2) Audit usage via CloudTrail — what did the leaked key do in the last N hours? (3) Remove from git history (`git filter-repo`). (4) Force-push to overwrite (only if you understand the implications). (5) Notify security team. (6) Add prevention: pre-commit hooks (`gitleaks`, `detect-secrets`), GitHub secret scanning, push-protection. Mention that AWS itself scans GitHub and emails you within minutes — assume the key is exploited before you finish reading the alert.

### Interview Q&A
**Q1: Where do you store secrets in your CI pipeline?**
A: Layered: (1) **CI-native secrets store** (GitHub Secrets, GitLab CI Variables) for CI-time creds that don't need to leave the pipeline. (2) For cloud creds, use **OIDC federation** so CI assumes a role with temporary credentials (no static keys). (3) For app runtime secrets (DB passwords, API keys), store in a **secrets manager** (AWS Secrets Manager, Vault); the app fetches at startup using its workload identity (IRSA / Pod Identity / IAM instance profile). (4) Never commit `.env` files; use `.env.example` with dummy values. (5) Scan repos with gitleaks in pre-commit + CI.

**Q2: What's an SBOM and why does it matter?**
A: A Software Bill of Materials is a machine-readable list of every component (libraries, OS packages, transitive dependencies) in your built artifact. Formats: SPDX, CycloneDX. Why: (a) When a CVE is announced (e.g., Log4Shell), you grep your SBOMs to know which deployed images are affected. (b) Compliance (NTIA, EU CRA, US executive orders) requires SBOMs for federal procurement. (c) Supply chain visibility — know what you're shipping. Generate with `syft <image>` or `trivy ... --format spdx-json`. Store alongside the image (registry attestation).

**Q3: A pip/npm package you depend on was just compromised — the new version exfiltrates env vars. How do you respond?**
A: (1) **Immediately**: pin to the last-known-good version (lockfile + Dockerfile). Rebuild + redeploy. (2) **Audit**: what was deployed between when the compromise was published and when you noticed? Did your CI build pull the bad version? Check build artifacts and registry pulls. (3) **Rotate any secrets** that might have been exposed during the window (env vars, API keys in the affected containers). (4) **Mitigate going forward**: require lockfiles, enable Dependabot security updates, use a private proxy/mirror with quarantine for new versions, run `npm audit` / `pip-audit` in CI. (5) **Communicate** to stakeholders if customer data may have been affected.

---

## Day 56 — Project 4: Complete CI/CD pipeline + Sunday mini-test

### Project goal
Take your Project 3 (Dockerized app). Add a complete CI/CD pipeline that: tests on every PR, scans the image, builds + pushes versioned image on main, and has the foundation for deploying to AWS (the actual deploy will come in Week 11). **Project 4 on the resume.**

### Project spec
- `.github/workflows/`:
  - `test.yml` — on every push and PR: lint, unit tests, matrix Python versions
  - `release.yml` — on push to main and tag: build + Trivy scan + push image (tags: SHA, version, latest)
  - (optional) `preview.yml` — on PR: build preview image with PR number tag
- Branch protection on `main` enforced
- README with pipeline diagram, CI/CD badges
- Conventional Commits (CONTRIBUTING.md mentions it)
- `.github/dependabot.yml` configured for `npm`/`pip` + `docker` + `github-actions`
- Documented OIDC setup for future AWS deploy (don't have to make it work — just document the plan)

### Practice — Project 4 build
1. Open Project 3 repo
2. Write `test.yml` (from Day 51 with improvements)
3. Write `release.yml`:
   ```yaml
   name: Release
   on:
     push:
       branches: [main]
       tags: ["v*.*.*"]
   permissions:
     contents: read
     id-token: write
   jobs:
     build-and-push:
       runs-on: ubuntu-latest
       steps:
         - uses: actions/checkout@v4
         - uses: docker/setup-buildx-action@v3
         - uses: docker/login-action@v3
           with:
             username: ${{ secrets.DOCKERHUB_USERNAME }}
             password: ${{ secrets.DOCKERHUB_TOKEN }}
         - id: meta
           uses: docker/metadata-action@v5
           with:
             images: yourdockerhub/dockerized-app
             tags: |
               type=ref,event=branch
               type=sha
               type=semver,pattern={{version}}
         - id: build
           uses: docker/build-push-action@v5
           with:
             context: .
             push: true
             tags: ${{ steps.meta.outputs.tags }}
             cache-from: type=gha
             cache-to: type=gha,mode=max
         - name: Scan image with Trivy
           uses: aquasecurity/trivy-action@master
           with:
             image-ref: yourdockerhub/dockerized-app:sha-${{ github.sha }}
             severity: HIGH,CRITICAL
             exit-code: 1
             ignore-unfixed: true
   ```
4. Set up Dependabot: `.github/dependabot.yml`:
   ```yaml
   version: 2
   updates:
     - package-ecosystem: pip
       directory: "/"
       schedule: { interval: weekly }
     - package-ecosystem: docker
       directory: "/"
       schedule: { interval: weekly }
     - package-ecosystem: github-actions
       directory: "/"
       schedule: { interval: weekly }
   ```
5. Enable branch protection rules
6. Update README:
   - CI/CD badges
   - Pipeline diagram (mermaid in markdown is great): code → PR → tests → review → merge → build → scan → push → (deploy later)
   - "How releases work" section
7. Cut a v1.0.0 release: create a release on GitHub, observe the release workflow build + push image with tag `1.0.0`

### Sunday mini-test (15 min)

#### Quick questions (10 × 1 pt)
1. Continuous Delivery vs Continuous Deployment?
2. Blue-green vs canary deployment?
3. In GitHub Actions, how do you cancel an in-progress workflow when a new commit arrives?
4. How do you securely auth GitHub Actions to AWS without static keys?
5. What does `git commit -S` do?
6. Why pin actions versions (`actions/checkout@v4`) instead of `@main`?
7. Difference between job-level and step-level in GHA?
8. What's an SBOM?
9. What's "shift left" in DevSecOps?
10. Where do you put OS-level CVE scanning in a CI pipeline?

#### Self-grading
Pass = 7/10.

---

## Week 8 / Project 4 Deliverable Checklist
- [ ] `notes/day-50-cicd-maturity.md`
- [ ] `notes/day-50-pipeline-sketch.md`
- [ ] `notes/day-51-parallel-jobs.md`
- [ ] `notes/day-52-pr-preview-images.md`
- [ ] `notes/day-53-jenkins-audit.md`
- [ ] `notes/day-54-branching-strategy-memo.md`
- [ ] `notes/day-55-leaked-key-runbook.md`
- [ ] **Project 4**: complete CI/CD on `dockerized-app` repo — green CI badges, branch protection, semver releases
- [ ] Sunday mini-test ≥7/10

---

## Answer key
1. Both auto-build/test. Delivery: deploy gated by human approval. Deployment: every passing commit auto-prod.
2. Blue-green = atomic flip between two environments (instant rollback). Canary = gradual traffic shift (e.g., 5% → 50% → 100%) with monitoring.
3. `concurrency` block with `group:` and `cancel-in-progress: true`.
4. OIDC federation: AWS IAM OIDC provider trusts `token.actions.githubusercontent.com`; role trust policy restricts which repo/branch/env can assume; `aws-actions/configure-aws-credentials@v4` exchanges token for temp creds.
5. Signs the commit with your GPG key (or SSH key with newer git). Allows verifying commit authorship — branch protection can require it.
6. `@main` is a moving target — the action can change under you, breaking your pipeline (and possibly introducing malicious code). Pinning to a version (or a commit SHA for max security) ensures reproducible builds.
7. Jobs run on separate runners (separate machines), in parallel by default. Steps run sequentially on the same runner, sharing filesystem.
8. Software Bill of Materials — machine-readable list of every dependency in your artifact. Used for CVE response, compliance, supply chain visibility.
9. Move security/quality checks earlier in the development lifecycle — scan in PRs, lint locally, policy in CI — instead of finding issues post-deploy.
10. In the build job, after the image is built but before push. Fail fast if HIGH/CRITICAL CVEs found.
