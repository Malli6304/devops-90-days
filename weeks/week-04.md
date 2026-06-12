# Week 4 — Git, GitHub, Bash (Days 22–28)

---

## Day 22 — Git fundamentals

### Topics
- Three-tree model: **working directory** (your files) → **staging area / index** (`git add`) → **repository** (`git commit`)
- Git is content-addressed: every blob/tree/commit is stored under a SHA-1 hash
- Object types: **blob** (file contents), **tree** (directory listing), **commit** (parent + tree + msg + author), **tag** (named pointer)
- Core verbs: `init`, `clone`, `add`, `commit`, `status`, `log`, `diff`, `show`
- `git log --oneline --graph --all --decorate` is your friend
- `.gitignore` — patterns of files to never track. Each line is a pattern. `**` is recursive.

### Practice
1. `mkdir gitlearn && cd gitlearn && git init`
2. `echo "# Hello" > README.md`, `git status`, `git add README.md`, `git commit -m "initial commit"`
3. Make 5 more commits with meaningful messages
4. `git log --oneline --graph` to view history
5. `git diff` (working vs staged), `git diff --cached` (staged vs last commit), `git diff HEAD~1` (working vs previous commit)
6. `git show HEAD` — full info about latest commit
7. Add a `.gitignore` with `*.log`, `node_modules/`, `.env` — commit it

### Real-time task
> **Scenario:** Your new junior asks: "I made changes but I'm confused — git status shows some files in green and some in red. What do I do?"
> **Do:** Write `notes/day-22-git-three-trees.md` with: a diagram of working directory → staging → repository, what `git status` colors mean (red = modified-not-staged, green = staged), and the recovery commands for each state ("undo unstaged changes", "unstage", "amend last commit"). This is the single most asked junior question — own it.

### Interview Q&A
**Q1: Explain the difference between `git diff` and `git diff --cached`.**
A: `git diff` shows changes in your **working directory that are NOT yet staged** — i.e., what would be added if you ran `git add`. `git diff --cached` (or `--staged`) shows changes that ARE staged but not yet committed — i.e., what would go into the next commit. To see the difference between working and last commit (both staged and unstaged), use `git diff HEAD`.

**Q2: How does Git actually store files internally?**
A: As content-addressed objects under `.git/objects/`. A file's content becomes a **blob** named by the SHA-1 of its content (so identical files share storage). A directory becomes a **tree** — a list of blobs and sub-trees with their SHAs. A **commit** is a small object pointing to one tree (the snapshot) and one or more parent commits. Branches and tags are just lightweight files containing a SHA. This is why renaming files is free in Git — the blob doesn't change, only the tree entry's name.

**Q3: What does `git commit --amend` do?**
A: Replaces the most recent commit with a new one that combines the previous commit's changes + any currently staged changes. The old commit is "lost" (unreachable, eventually GC'd) and a new SHA is generated. Useful for fixing typos in the last commit message or adding a forgotten file. Critical caveat: **never amend a commit that's been pushed and others may have pulled** — it rewrites history, breaks their local repos, and you'd need to force-push.

---

## Day 23 — Branches, merge, rebase

### Topics
- Branch = a movable pointer to a commit. `HEAD` = the current branch's pointer (usually).
- Create + switch: `git switch -c feature/x` (modern) or `git checkout -b feature/x` (legacy but works)
- Fast-forward merge: target branch is a direct ancestor of source — Git just moves the pointer forward. Clean history.
- Three-way merge: target and source have diverged — Git creates a "merge commit" with two parents.
- Rebase: replays your commits on top of the target branch. Creates linear history but rewrites commit SHAs.
- Conflict markers: `<<<<<<<`, `=======`, `>>>>>>>`. Edit the file to resolve, then `git add` + continue.
- Golden rule: **never rebase commits that have been pushed and others may have based work on.** It rewrites history and breaks their world.

### Practice
1. `git switch -c feature/login` in your repo from yesterday. Make 2 commits. `git switch main`. `git merge feature/login` — observe fast-forward.
2. Make conflicting changes: create a branch, edit a line; switch back, edit the same line; merge. Resolve the conflict.
3. Reset and try the same scenario with rebase: `git rebase main` from your feature branch. Resolve. `git rebase --continue`.
4. `git log --oneline --graph --all` to see the difference in shape

### Real-time task
> **Scenario:** Your team lead wants every feature branch to land on `main` as **a single squashed commit** so the history is clean. Your branch `feature/auth` has 7 messy commits including 3 "wip" ones. Squash them locally to one good commit before pushing.
> **Do:** Practice it. Create a branch with 7 commits, then `git rebase -i HEAD~7` (interactive — pick the first, squash the rest), write a clean commit message, push. Document the workflow in `notes/day-23-squash-workflow.md` including: when to squash vs merge, what to do if pushed already (force-push with-lease only on your own feature branch), and why GitHub's "Squash and merge" button effectively does this for you.

### Interview Q&A
**Q1: Rebase vs merge — when do you use which?**
A: **Merge** preserves history exactly as it happened — every branch and merge point is visible. Good for shared/long-lived branches (main, develop) where rewriting history is dangerous. **Rebase** rewrites your branch's commits on top of the target, producing linear history. Good for local feature branches before opening a PR — clean, easy to review. Rule of thumb: rebase locally before pushing, merge into shared branches. Never rebase commits that other people have already pulled.

**Q2: You merged a feature branch but realize it introduced a bug. The branch is already on main and others have pulled. How do you safely undo it?**
A: Use `git revert <merge-commit-sha> -m 1`. This creates a new commit that applies the inverse of the merge — it's safe because it doesn't rewrite history; it just adds a "undo" commit on top. The `-m 1` tells revert to keep the first parent (main's side) and undo the second parent's changes (the feature branch). Do NOT use `git reset --hard` on a shared branch — it rewrites published history and breaks every clone.

**Q3: What does `git pull` actually do, and why do some teams disable it?**
A: `git pull` is `git fetch` + `git merge` of the upstream branch. The merge creates a merge commit if your local branch has diverged, which clutters history with "Merge branch 'main' of github.com/..." commits. Teams often configure `git pull --rebase` (or `git config pull.rebase true`) to do `fetch + rebase` instead — linear history. Some teams ban `pull` entirely and require `fetch` + explicit merge/rebase so engineers think about what they're doing.

---

## Day 24 — Remotes, GitHub, SSH keys

### Topics
- Remotes: named references to remote repositories. `origin` is the conventional default.
- `git remote -v` to list, `git remote add <name> <url>` to add, `git remote set-url origin <new>` to change
- `git fetch` (downloads remote refs to `origin/branch`, doesn't touch your branches), `git pull` (fetch + merge), `git push` (uploads commits)
- Tracking branches: `git branch -vv` shows what each local branch tracks. `git push -u origin main` sets upstream on first push.
- SSH vs HTTPS for GitHub: SSH avoids password/token typing, HTTPS works behind some corporate firewalls. SSH is preferred for dev machines.
- `.gitignore` and `.gitattributes` (line endings, diff handlers, LFS)
- Tags: lightweight (just a pointer) vs annotated (`-a`, recommended — has message, signer, date). Used for releases: `v1.2.3`.

### Practice
1. Create a GitHub account if you don't have one. Set up MFA.
2. `ssh-keygen -t ed25519 -C "github-key"` if you haven't already. Add to GitHub → Settings → SSH and GPG keys.
3. `ssh -T git@github.com` — should say "Hi <user>! You've successfully authenticated..."
4. Create a new GitHub repo `devops-learning`. Push your local repo:
   ```
   git remote add origin git@github.com:yourname/devops-learning.git
   git branch -M main
   git push -u origin main
   ```
5. Create an annotated tag: `git tag -a v0.1.0 -m "Week 4 baseline" && git push origin v0.1.0`

### Real-time task
> **Scenario:** Your colleague says "I cloned the repo but it's stuck asking for my GitHub password every push, and SSO is blocking PAT tokens. Help."
> **Do:** Walk through the modern fix in `notes/day-24-github-auth.md`: GitHub doesn't accept passwords for git over HTTPS since 2021. Options: (a) SSH (recommended), (b) Personal Access Token + git credential helper, (c) GitHub CLI (`gh auth login`). Document the SSH setup steps and the GitHub credential helper for HTTPS. Include the SSH key permission requirements (private key 600, `.ssh` 700).

### Interview Q&A
**Q1: Difference between `git fetch` and `git pull`?**
A: `git fetch` downloads new commits/refs from the remote into `origin/branch` references **but doesn't touch your working directory or current branch**. It's safe — you can inspect with `git log origin/main` before deciding what to do. `git pull` = `git fetch` followed by `git merge origin/<current-branch>` into your branch. It modifies your working tree. Best practice: `fetch` to see what changed, then `rebase` or `merge` explicitly.

**Q2: You see "detached HEAD" in your git status. What's going on, and how do you fix it?**
A: Detached HEAD means HEAD is pointing directly at a commit SHA instead of a branch name — common when you check out a tag or specific commit (`git checkout v1.0` or `git checkout abc123`). Any commits you make here are not on a branch and will be garbage-collected when you switch away. Fix: if you want to keep changes, create a branch from current state: `git switch -c new-branch-name`. If you don't care, just `git switch main` to return.

**Q3: How do you remove a sensitive file (like a leaked secret) from Git history?**
A: Removing from HEAD isn't enough — the file is still in past commits and can be recovered. Two approaches: (1) `git filter-repo` (modern, recommended) — `git filter-repo --path secrets.env --invert-paths` rewrites every commit to exclude that file. (2) The old way: `git filter-branch` (slow, deprecated). After rewriting, force-push (`git push --force-with-lease`), and **immediately rotate the leaked secret** — assume it was scraped within seconds of being pushed.

---

## Day 25 — Advanced Git: reset, revert, stash, reflog

### Topics
- `git reset` has three modes:
  - `--soft <ref>` — moves HEAD, keeps changes staged
  - `--mixed <ref>` (default) — moves HEAD, unstages changes (keeps in working dir)
  - `--hard <ref>` — moves HEAD, discards changes. **Destructive.**
- `git revert <sha>` — creates a NEW commit that undoes the given commit. Non-destructive, safe on shared branches.
- `git stash` — stash dirty state temporarily. `git stash pop` to apply + remove from stash list. `git stash list`, `git stash show -p stash@{0}`.
- `git cherry-pick <sha>` — apply a single commit from another branch to your current branch.
- **`git reflog`** — local log of HEAD movements. Your safety net for "I just nuked everything." Each entry includes the SHA — you can `git reset --hard <reflog-sha>` to recover.
- `git log` filters: `--author`, `--since="2 weeks"`, `--grep="bug"`, `-- path/to/file`

### Practice
1. Make a commit, then `git reset --soft HEAD~1` — observe: commit gone, changes still staged
2. Reset & try `--mixed` and `--hard`
3. `git stash`, modify files, `git stash pop`
4. Simulate a disaster: `git reset --hard HEAD~5`. Check `git reflog`. Recover with `git reset --hard <reflog-entry>`.
5. Cherry-pick: make a commit on branch A, cherry-pick its SHA onto branch B
6. Filter: `git log --author="$(git config user.name)" --since="1 week"`

### Real-time task
> **Scenario:** You accidentally ran `git reset --hard HEAD~10` on your feature branch with 2 days of uncommitted work in the last 10 commits. Panic. Recover.
> **Do:** Reproduce on a test branch. Use `git reflog` to find the pre-reset SHA, `git reset --hard <sha>` to restore. Save the recovery procedure in `notes/day-25-git-reflog-recovery.md`. Mention: reflog entries expire after 90 days (or 30 for unreachable), so don't dawdle. Also mention `git fsck --lost-found` for truly orphaned objects.

### Interview Q&A
**Q1: Reset vs revert — when do you use which?**
A: **Reset** rewrites history — moves the branch pointer backward. Safe for LOCAL/UNPUSHED commits (e.g., undo a WIP). Dangerous for shared branches because force-pushing breaks every other clone. **Revert** creates a NEW commit that undoes a previous one. History is preserved (the original commit stays). Safe for shared branches — this is how you "undo" on `main` in a team. Rule: reset for your private mistakes, revert for public ones.

**Q2: How do you recover a deleted branch?**
A: Multiple paths. (1) If you still have the branch's SHA (`git reflog` if you were on it recently, or `git log` of the merged branch): `git branch <name> <sha>`. (2) `git reflog --all | grep <branch-name>` may show entries even for switched-away branches. (3) On the remote: `git fetch origin <branch-name>` if the remote still has it. (4) Worst case: `git fsck --unreachable` lists orphaned objects you can recover. Reflog is the savior for ~90 days.

**Q3: You committed a file with credentials to a public repo. You revert it immediately. Are you safe?**
A: No. The file is still in Git history — anyone can `git show <commit>` to retrieve it. GitHub scrapers/bots index public repos within minutes; assume the secret is compromised the instant you push. Steps: (1) Rotate the secret immediately — change the password/regenerate the key. (2) Remove from history with `git filter-repo` and force-push. (3) Notify your security team. (4) For the future, add pre-commit hooks (e.g., `gitleaks`, `detect-secrets`) to block secrets locally.

---

## Day 26 — Bash scripting I

### Topics
- Shebang: `#!/usr/bin/env bash` (more portable than `#!/bin/bash`)
- Variables: `VAR=value` (no spaces around `=`!), use `$VAR` or `${VAR}` to expand
- Always double-quote: `"$VAR"` not `$VAR`. Unquoted = word-splitting + globbing = bugs.
- Command substitution: `$(cmd)` modern, `` `cmd` `` legacy. Always use `$(...)`.
- Arithmetic: `$((2 + 3))`, `((i++))`. Bash doesn't do floats natively — use `bc` or `awk`.
- Test conditions:
  - `[ ... ]` (POSIX, simple)
  - `[[ ... ]]` (bash, more features — pattern matching, regex `=~`, no word-split)
  - File tests: `-f` (file exists), `-d` (dir exists), `-r/-w/-x` (readable/writable/executable), `-s` (size > 0), `-z` (string empty), `-n` (string non-empty)
  - String: `==`, `!=`. Numeric: `-eq`, `-ne`, `-lt`, `-le`, `-gt`, `-ge`
- if/elif/else/fi structure

### Practice
1. Create `~/scripts/healthcheck.sh`:
   ```bash
   #!/usr/bin/env bash
   set -euo pipefail
   service="${1:?Usage: $0 <service>}"
   if systemctl is-active --quiet "$service"; then
       echo "OK: $service is running"
       exit 0
   else
       echo "FAIL: $service is not running" >&2
       exit 1
   fi
   ```
2. `chmod +x healthcheck.sh && ./healthcheck.sh nginx`
3. Add an else-branch that tries to restart the service
4. Try `set -x` (trace) and `set -v` (verbose) for debugging
5. Run `shellcheck healthcheck.sh` (`sudo apt install shellcheck`)

### Real-time task
> **Scenario:** Your team has 5 servers, each running an `nginx` and `app` systemd unit. Write a script that, given a hostname (assume SSH config aliases set up), reports the status of both services and the disk usage of `/var/log`, in a parseable one-line format suitable for piping to other tools.
> **Do:** Write `notes/day-26-multi-host-healthcheck.sh` (the actual script). Output format: `host=foo nginx=ok app=down disk=83%`. Use SSH (`ssh -o ConnectTimeout=5 host cmd`) so the script can be re-run for multiple hosts. Include error handling for unreachable hosts.

### Interview Q&A
**Q1: Difference between `[` and `[[`?**
A: `[` is the POSIX test command — it's actually a program (`/usr/bin/[`) and follows shell word-splitting rules. `[[` is a bash builtin keyword with extra features: `&&`, `||`, `<`, `>` work inside it; pattern matching with `==` (no quotes around the pattern!); regex with `=~`; no word splitting on variables (so `[[ -z $var ]]` is safe even with spaces). Rule: in bash scripts, always use `[[` unless you need POSIX compatibility (`/bin/sh`).

**Q2: Why double-quote variables in bash?**
A: Unquoted `$VAR` undergoes (1) word splitting on whitespace — `rm $files` with `files="a.txt b.txt"` becomes `rm a.txt b.txt` (two args), but with `files="a b.txt"` (one filename with space) it becomes `rm a b.txt` (wrong). (2) Pathname expansion (globbing) — `$VAR` containing `*` expands to filenames. Quoting `"$VAR"` disables both. Exception: when you actually want the splitting/globbing (rare). When unset variables would be a problem, use `${VAR:?error message}` to fail fast.

**Q3: What's the bug here:** `if [ $count -gt 10 ]; then ...`
A: If `$count` is empty (unset variable), the expansion becomes `[ -gt 10 ]` which is a syntax error. Fix: quote and provide default — `if [ "${count:-0}" -gt 10 ]`. Or use `[[`: `if [[ ${count:-0} -gt 10 ]]`. The robust general fix is `set -u` (which makes unset variables a fatal error), then explicitly default with `${count:-0}` where empty is acceptable.

---

## Day 27 — Bash scripting II

### Topics
- Loops:
  - `for x in a b c; do ...; done`
  - `for i in {1..10}; do ...; done` (bash brace expansion)
  - `for f in *.txt; do ...; done` (globbing)
  - `while read -r line; do ...; done < file.txt`
- Functions: `myfunc() { echo "$1"; }`. Args are `$1`, `$2`, ... `$@` is all args (preserves word boundaries with quoting!), `$#` is count.
- Exit codes: 0 = success, anything else = failure. `exit 0` / `exit 1`. `$?` is the last command's exit code.
- The defensive `set` flags (memorize this):
  ```bash
  set -euo pipefail
  ```
  - `-e` exit on any command failure
  - `-u` error on unset variables
  - `-o pipefail` pipe fails if any command in it fails (not just the last)
- `trap 'cleanup' EXIT INT TERM` — run cleanup function on exit/Ctrl-C/kill
- Positional args: `$0` (script name), `$1`..., `$@` (all), `$#` (count)
- `getopts` for proper flag parsing: `while getopts "h:v" opt; do case $opt in ... esac; done`

### Practice
1. Write a script taking 3 hostnames as positional args, pinging each, outputting CSV: `host,status,latency_ms`
2. Add `--help` support with `getopts`
3. Add a cleanup trap that deletes a temp file:
   ```bash
   tmpfile=$(mktemp)
   trap 'rm -f "$tmpfile"' EXIT
   ```
4. Refactor your healthcheck.sh from yesterday with `set -euo pipefail` and a `usage` function
5. Run `shellcheck` on it — fix all warnings

### Real-time task
> **Scenario:** Your team's old "deploy.sh" is 200 lines of cowboy bash without any safety flags. Last week, someone ran it with a typo'd argument and it `rm -rf /` accidentally. You're modernizing it. Write the safety preamble that every prod script should start with.
> **Do:** Write `notes/day-27-prod-bash-template.md` containing a template every script should use:
> ```bash
> #!/usr/bin/env bash
> set -euo pipefail
> IFS=$'\n\t'   # safer field splitter
> trap 'echo "ERROR at line $LINENO"' ERR
> # ... validate args
> # ... functions with usage()
> # ... main()
> main "$@"
> ```
> Add notes on each line's purpose. Make it interview-ready.

### Interview Q&A
**Q1: What does `set -euo pipefail` do?**
A: A defensive trio. **`-e`** (errexit): exit script if any command returns non-zero. Prevents marching past failures. **`-u`** (nounset): error if you reference an unset variable. Catches typos like `$USERNMAE`. **`-o pipefail`**: by default, `cmd1 | cmd2`'s exit code is just `cmd2`'s — `false | true` returns success. `pipefail` makes the pipeline fail if any stage fails. Together they prevent the three most common script disasters: silent failures, typo'd variables, and pipeline blind spots.

**Q2: Why use `"$@"` instead of `"$*"` to forward arguments?**
A: `"$@"` expands each positional argument as a SEPARATE quoted string — preserves word boundaries. `myfunc a "b c" d` forwards 3 args. `"$*"` joins all args into a single string separated by the first char of `IFS` (space by default). Use `"$@"` 99% of the time — it's what people intuitively expect. `"$*"` is occasionally useful for displaying args as one string.

**Q3: How do you make a bash script idempotent?**
A: Multiple techniques: (1) Check before doing — `[ -d /opt/myapp ] || mkdir /opt/myapp`. (2) Use idempotent commands — `mkdir -p` (no error if exists), `apt install -y` (no error if installed). (3) Compare desired vs current state — read current value, only change if different. (4) Use a tool designed for it — Ansible/Terraform are fundamentally about idempotency; reaching for them past 100 lines of bash is a signal. (5) Guard with locks — `flock` to prevent concurrent runs.

---

## Day 28 — Project 1: Health-check CLI

### Goal
Build a polished bash tool that demonstrates everything from Weeks 1–4: filesystem, processes, networking, git, scripting. This becomes Project 1 on your resume.

### Spec
```
Usage: healthcheck [options] <config-file>

Reads a YAML-like config of services and checks:
  - host reachable (ping)
  - port open (nc)
  - HTTP endpoint returns 200 (curl)

Options:
  -h, --help          Show help
  -v, --verbose       Verbose output
  -o, --output FILE   Write JSON report to FILE (default: stdout)
  -t, --timeout SEC   Per-check timeout (default: 5)

Exit codes:
  0  All checks passed
  1  Any check failed
  2  Config or argument error
```

### Practice
1. Create new repo on GitHub: `devops-healthcheck`
2. Use the prod template from Day 27 (`set -euo pipefail`, trap, etc.)
3. Implement step by step:
   - Parse args with `getopts`
   - Parse config file (simple key:value lines is fine — don't overengineer)
   - Per-service: ping, port-check, HTTP-check (with curl `--max-time`)
   - Collect results, print colored summary to terminal
   - Write JSON report file
4. Add unit tests with `bats` (Bash Automated Testing System): `sudo apt install -y bats`
5. Write a `.github/workflows/test.yml` running shellcheck + bats on every push (you'll learn more about this Week 8 — just a stub now)
6. Write a `README.md` with: what it does, how to install, example config, example output (screenshot), exit codes

### Real-time task
> **Scenario:** This IS the real-time task. Your team's existing monitoring is heavy/expensive and overkill for a small fleet. You're building a lightweight CLI to do periodic spot-checks on critical services from a cron job.
> **Deliverable:** Working `healthcheck.sh` on GitHub with green CI badge. Add it to your LinkedIn featured section. Recruiters DO look at your GitHub.

### Interview Q&A (Project 1 walk-through prep)
**Q1: Walk me through Project 1.**
A: (Practice this aloud — it's the most important interview question per project.) Example: "I built a bash CLI tool for lightweight service health checks. Reads a config file of services, checks reachability, port, and HTTP status, outputs a JSON report for downstream tooling. Used `set -euo pipefail` for safety, `getopts` for flag parsing, and `trap` for cleanup of temp files. Tests with `bats`, lint with `shellcheck`, CI on every push via GitHub Actions. The interesting design choice was making it composable — exit codes follow Nagios conventions so it can plug into existing alerting." Keep it under 90 seconds.

**Q2: Why bash and not Python?**
A: For a small tool that does one thing well with mostly system commands (ping, curl, nc), bash is the right tool. Python would add a runtime dependency and 5x the code for the same job. If complexity grew — JSON parsing of complex APIs, structured config, multiple commands — I'd rewrite in Python. Know when to switch tools is the lesson.

**Q3: What's the worst design decision you made and how would you change it now?**
A: (Honest reflection — pick something real.) Example: "I parsed the config file with a simple `while read` loop instead of using `jq`/`yq` from the start. It worked for the demo but the moment someone wants nested config or arrays, my parser breaks. If I rebuilt today, I'd require YAML config and use `yq` to extract values — adds one dependency but is robust."

---

## Project 1 Deliverable Checklist
- [ ] GitHub repo `devops-healthcheck` public
- [ ] Working `healthcheck.sh` with all flags from spec
- [ ] At least one example `services.conf` in `examples/`
- [ ] `README.md` with usage, example config, example output
- [ ] `.gitignore`, `LICENSE` (MIT is fine)
- [ ] Bats tests in `tests/` (at least 5 tests)
- [ ] GitHub Actions workflow running shellcheck + bats — green
- [ ] Tagged `v0.1.0` release on GitHub

---

## Week 4 Mini-Deliverable Checklist
- [ ] `notes/day-22-git-three-trees.md`
- [ ] `notes/day-23-squash-workflow.md`
- [ ] `notes/day-24-github-auth.md`
- [ ] `notes/day-25-git-reflog-recovery.md`
- [ ] `notes/day-26-multi-host-healthcheck.sh`
- [ ] `notes/day-27-prod-bash-template.md`
- [ ] **Project 1 (healthcheck) repo** — public, green CI
- [ ] All pushed to GitHub

> Day 28 IS a project day rather than a Sunday test. The next test is Day 35.
