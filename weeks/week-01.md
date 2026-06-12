# Week 1 — Linux Internals & Filesystem (Days 1–7)

> **Daily structure:** Topics → Practice → Real-time task (workplace scenario) → Interview Q&A
> Each day ≈ 1–2 hours. Don't move to the next day until the real-time task is done.

---

## Day 1 — Linux landscape + environment setup

### Topics
- Linux kernel vs distribution (kernel = core, distro = kernel + userland + package manager + defaults)
- Major families: Debian/Ubuntu (apt, .deb) vs RHEL/CentOS/Rocky/Amazon Linux (yum/dnf, .rpm) vs Alpine (apk, tiny, used in containers)
- Why Ubuntu LTS dominates cloud (long support, large community, AWS/Azure/GCP default images)
- What "rolling release" means (Arch) vs "fixed release" (Ubuntu LTS)

### Practice
1. Open PowerShell **as Administrator** and run: `wsl --install -d Ubuntu-22.04`
2. Reboot if prompted, create your Linux username + password
3. Update: `sudo apt update && sudo apt upgrade -y`
4. Install basic tools: `sudo apt install -y curl wget git vim tree htop net-tools dnsutils jq`
5. Configure git: `git config --global user.name "Your Name"` and `git config --global user.email "..."`
6. Confirm: `lsb_release -a`, `uname -a`, `cat /etc/os-release`

### Real-time task
> **Scenario:** A new junior just joined your team. They've been given a fresh Ubuntu server and ask: "How do I know what version of Linux this is, and where do I look for security updates?"
> **Do:** Run `lsb_release -a`, `cat /etc/os-release`, `uname -r`, `apt list --upgradable` on your WSL Ubuntu. Write a 5-line answer in `D:\infra\notes\day-01-distro-check.md` explaining what each command tells you. Commit it to GitHub.

### Interview Q&A
**Q1: What is the difference between the Linux kernel and a Linux distribution?**
A: The kernel is the core OS component managing hardware, processes, memory, and I/O. A distribution bundles the kernel with userland tools (GNU coreutils, bash), a package manager (apt/yum/apk), an init system (systemd), and default configurations. Ubuntu, RHEL, and Alpine all share the Linux kernel but differ in everything wrapped around it.

**Q2: Why did Red Hat kill CentOS, and what replaced it?**
A: Red Hat shifted CentOS from a downstream RHEL rebuild to CentOS Stream — an upstream preview of RHEL. This broke the "free production RHEL" promise. The community responded with Rocky Linux and AlmaLinux as drop-in RHEL replacements. AWS users often pivoted to Amazon Linux 2 or 2023, which is RHEL-family but maintained by AWS.

**Q3: When would you choose Alpine Linux over Ubuntu?**
A: Alpine is the default base for many Docker images because it's ~5MB (vs Ubuntu's ~70MB). Use it when image size matters and you control the dependencies. Caveat: Alpine uses musl libc instead of glibc, which occasionally breaks software that assumes glibc (especially Python/Node native modules) — that's why Debian-slim is a common middle ground.

---

## Day 2 — Filesystem hierarchy + navigation

### Topics
- FHS (Filesystem Hierarchy Standard): `/etc` configs, `/var` variable data (logs, mail, cache), `/usr` user binaries and libs, `/opt` third-party software, `/tmp` ephemeral, `/proc` and `/sys` virtual filesystems
- Absolute (`/home/user`) vs relative (`./file`, `../file`) paths
- Hidden files (`.dotfile`), home directory shortcut (`~`)
- Symbolic links (`ln -s`) vs hard links (`ln`) — they're fundamentally different

### Practice
1. Explore: `ls /`, `ls /etc`, `ls /var/log`, `ls /proc`
2. `cat /proc/cpuinfo` (CPU info), `cat /proc/meminfo` (memory), `cat /proc/uptime`
3. Create a file, then a soft link and a hard link to it; delete the original; observe behavior
4. `find /etc -name "*.conf" -type f | head -20`
5. `du -sh /var/log/*` to see which logs eat space

### Real-time task
> **Scenario:** Your monitoring alerts: "Disk full on /var on prod web server." You SSH in. You have 30 seconds before your manager pings.
> **Do:** Practice the muscle memory now. From your home directory, find the 5 biggest directories under `/var` (`du -sh /var/* | sort -hr | head -5`), then drill into the biggest one. Write your findings in `notes/day-02-disk-investigation.md` — exactly the commands you'd run, in order, in production.

### Interview Q&A
**Q1: Difference between hard link and soft link?**
A: A hard link is a second directory entry pointing to the same inode (same file data). Deleting the "original" doesn't delete the data; the data is freed only when the last hard link is removed. A soft link (symlink) is a small file containing a path string pointing to another path. If the target is deleted or moved, the symlink breaks (dangling). Hard links can't cross filesystems or link to directories; symlinks can.

**Q2: What is `/proc`?**
A: `/proc` is a virtual filesystem exposed by the kernel — files in it don't exist on disk, they're generated on read. It exposes per-process info (`/proc/<pid>/`) and system info (`/proc/cpuinfo`, `/proc/meminfo`, `/proc/loadavg`). Tools like `ps`, `top`, `free` read from `/proc`.

**Q3: A user complains they're out of disk space, but `du -sh /home/user` shows only 2GB used. `df` shows the partition is full. What's happening?**
A: Likely a deleted file still held open by a process — `du` walks the directory tree (file is gone, not counted) but the inode remains until the process closes the handle. Find it with `lsof | grep deleted`. Common cause: log rotated/deleted but the app still has the file open. Fix: restart the process or truncate via `/proc/<pid>/fd/N`.

---

## Day 3 — File operations + viewing

### Topics
- `cp -r` (recursive), `cp -a` (archive — preserves permissions/timestamps/symlinks)
- `mv` (move/rename — atomic within a filesystem)
- `rm -rf` and the danger of variable expansion (`rm -rf $UNSET/`)
- Wildcards/globbing: `*` (anything), `?` (one char), `[abc]` (one of), `{a,b,c}` (brace expansion is shell, not glob)
- Viewing: `cat`, `less` (better — `/search`, `n`, `q`), `head -n`, `tail -n`, `tail -f` (follow)
- `find` — the swiss army knife. `-name`, `-iname`, `-type f/d`, `-mtime`, `-size`, `-exec`, `-delete`

### Practice
1. `find /var/log -name "*.log" -type f -mtime -7` (modified in last 7 days)
2. `find . -type f -size +100M` (files bigger than 100MB)
3. `find /tmp -type f -mtime +30 -exec rm {} \;` (delete files older than 30 days — try in a test dir!)
4. `tail -f /var/log/syslog` in one terminal, generate events in another
5. `cp -a /etc/nginx /tmp/nginx-backup` and check permissions are preserved

### Real-time task
> **Scenario:** Your team's app writes log files to `/var/log/myapp/`. They never get rotated. You need to delete all `.log` files older than 14 days, but keep anything from the last 14 days, and skip files currently being written to. Write the one-liner.
> **Do:** Build it up step by step in `notes/day-03-cleanup-script.md`: first `find` to list, then add filters, then `-exec`. The final command should be safe to run in production (echo first, then delete). Save it.

### Interview Q&A
**Q1: How do you find all files modified in the last 24 hours under `/var`?**
A: `find /var -type f -mtime -1`. The `-mtime -1` means "modified less than 1 day ago" (more recent than 24h). `-mtime +7` means "older than 7 days." `-mtime 0` means "today."

**Q2: What's the difference between `cp -r` and `cp -a`?**
A: `cp -r` copies recursively but resets permissions/timestamps/ownership to defaults. `cp -a` (archive) preserves all metadata, follows symlinks correctly, and is recursive — it's the right choice for backups or moving config trees.

**Q3: A coworker runs `rm -rf $DIR/` and accidentally wipes the root because `$DIR` was empty. How do you prevent this in scripts?**
A: Multiple defenses: (1) `set -u` (treats unset vars as errors); (2) explicitly check `[[ -n "$DIR" && -d "$DIR" ]]` before destructive ops; (3) prefer `${DIR:?DIR must be set}` parameter expansion; (4) test scripts with `bash -n` (syntax check) and `bash -x` (trace). In CI, lint with `shellcheck`.

---

## Day 4 — vim survival

### Topics
- Modes: Normal (default), Insert (`i`/`a`/`o`), Visual (`v`/`V`), Command (`:`)
- Motion in Normal: `h j k l` (left/down/up/right), `w` (next word), `b` (back word), `0` (line start), `$` (line end), `gg` (top), `G` (bottom), `:N` (go to line N)
- Edit: `dd` (delete line), `yy` (copy line), `p` (paste), `u` (undo), `Ctrl-r` (redo), `x` (delete char), `r` (replace char)
- Search/replace: `/pattern`, `n` next, `?` reverse, `:%s/old/new/g` global replace
- Save/quit: `:w` write, `:q` quit, `:wq` both, `:q!` force quit

### Practice
1. `vimtutor` — go through it once (~30 min)
2. Edit `~/.bashrc` in vim: add an alias `alias ll='ls -la'`, save
3. Open a large file (`/var/log/syslog`), navigate with `G`, `gg`, `:1000`, search for "error"
4. Practice `:%s/foo/bar/gc` (with confirm on each match)

### Real-time task
> **Scenario:** Production server is having issues. You SSH in. There's no vscode, no nano (some hardened images strip it). You need to edit `/etc/nginx/nginx.conf` to change `worker_processes auto;` to `worker_processes 4;`, then reload nginx. No internet on this server to install anything.
> **Do:** Do exactly this on your WSL with a test nginx config (`sudo apt install nginx -y` if needed). Time yourself. Goal: under 60 seconds from SSH to reloaded service. Note the commands in `notes/day-04-vim-prod.md`.

### Interview Q&A
**Q1: You opened a file in vim and can't exit. What's happening and how do you exit?**
A: Almost certainly you're in Insert mode and pressed `:` — but `:` only works in Normal mode. Press `Esc` first to ensure Normal mode, then `:q!` to quit without saving (or `:wq` to save and quit). The famous joke about "how to exit vim" is rooted in this — `Esc` is the answer to almost any "stuck" state.

**Q2: How do you replace all occurrences of "localhost" with "127.0.0.1" in a file using vim?**
A: In Normal mode, type `:%s/localhost/127.0.0.1/g`. Breakdown: `%` = all lines, `s` = substitute, `/g` = global (all on each line, not just first). Add `c` (`:%s/.../.../gc`) to confirm each replacement interactively.

**Q3: Why is vim still used in 2025 when modern editors exist?**
A: It's installed by default on almost every Linux server, works over SSH without latency issues, requires no GUI, and is fast for power users. For DevOps, you'll always end up editing files on remote/restricted servers — vim is the only reliable assumption. You don't need to be a vim wizard; you need to be vim-survivable.

---

## Day 5 — Permissions deep dive

### Topics
- rwx for user/group/other (`ls -l` output: `-rwxr-xr--`)
- Octal: r=4, w=2, x=1 → 755 = rwxr-xr-x, 644 = rw-r--r--, 600 = rw-------
- `chmod` (numeric or symbolic: `chmod u+x`, `chmod g-w`, `chmod o=r`)
- `chown user:group file`, `chgrp`
- Directory permissions: `x` on a dir = "can enter/traverse", `r` = "can list contents", `w` = "can create/delete files inside"
- Special bits: SUID (4xxx — run as file owner, e.g. `/usr/bin/passwd`), SGID (2xxx — inherit group on dirs), Sticky (1xxx — only owner can delete, e.g. `/tmp`)
- `umask` — default permission mask (typically 022 → new files 644, new dirs 755)

### Practice
1. `ls -l /usr/bin/passwd` — observe the `s` in user-execute slot (SUID)
2. `ls -ld /tmp` — observe the `t` (sticky)
3. Create a file, `chmod 600`, try to read as another user (create one with `sudo useradd -m test`, then `sudo -u test cat yourfile`)
4. Create a shared dir with SGID: `mkdir /tmp/shared && chmod 2775 /tmp/shared && chgrp staff /tmp/shared` — new files inherit `staff` group
5. Read your `umask`, change it temporarily, create a file, observe perms

### Real-time task
> **Scenario:** Your team has a shared directory `/srv/team-data` on a server. New files created by anyone in the `devops` group should be readable by everyone in the group, no exceptions. Currently new files get random group ownership and 644 perms. Make it work permanently.
> **Do:** Set up `/tmp/team-data` on WSL the right way: SGID bit so group is inherited, plus a default ACL (`setfacl -d -m g::rw /tmp/team-data`). Test by creating a file as one user, verifying perms as another. Document in `notes/day-05-shared-dir.md`.

### Interview Q&A
**Q1: What does `chmod 755` mean, and when would you use it vs `644`?**
A: 755 = `rwxr-xr-x` — owner has full access, others can read and execute. Use for executables, scripts, and directories (need `x` to enter). 644 = `rw-r--r--` — owner can write, others read-only. Use for regular files like configs and documents. Never `chmod 777` in production — it's a red flag.

**Q2: What is SUID and where might you see it being abused?**
A: SUID = "Set User ID" — a binary with this bit runs with the file owner's privileges, not the caller's. Legit example: `/usr/bin/passwd` is owned by root with SUID so any user can update their password (which requires modifying `/etc/shadow`). Abuse: attackers create SUID-root binaries for privilege escalation; defenders audit with `find / -perm -4000 -type f 2>/dev/null` and look for unexpected entries.

**Q3: A user can `ls` a directory but not `cd` into it. Why?**
A: The user has read (`r`) on the directory but not execute (`x`). On directories, `r` lets you list contents, `x` lets you traverse/enter. Both are needed to do anything meaningful inside. Fix: `chmod o+x` (or `g+x`) on the dir.

---

## Day 6 — Users, groups, sudo

### Topics
- `/etc/passwd` format: `username:x:UID:GID:gecos:home:shell` (the `x` means password is in `/etc/shadow`)
- `/etc/shadow` format: hashed passwords + aging info — readable only by root
- `/etc/group`: group name, GID, members
- `useradd` (low-level, no home dir by default) vs `adduser` (Debian wrapper, interactive)
- Modifying users: `usermod -aG groupname user` (the `-a` is critical — without it you replace all groups!)
- `passwd` to change passwords, `chage` for password aging
- sudo: `/etc/sudoers` (edit only with `visudo`), `/etc/sudoers.d/` (preferred for custom rules), NOPASSWD option, command restrictions

### Practice
1. `sudo useradd -m -s /bin/bash alice` then `sudo passwd alice`
2. `sudo groupadd devops` and `sudo usermod -aG devops alice`
3. Verify with `id alice` and `groups alice`
4. Create `/etc/sudoers.d/alice` with: `alice ALL=(ALL) NOPASSWD: /usr/bin/systemctl restart nginx` — alice can restart nginx without a password but nothing else
5. Test: `sudo -u alice sudo systemctl restart nginx` should work, `sudo -u alice sudo ls /root` should fail

### Real-time task
> **Scenario:** Your CTO asks you to onboard a new developer "John" to a Linux server. He needs: SSH access via his public key only (no password), sudo to restart only the application service, and access to read application logs in `/var/log/app/`.
> **Do:** Walk through the full onboarding on WSL: create user, set up `~/.ssh/authorized_keys` with the right perms (700 on `.ssh`, 600 on `authorized_keys`), disable password auth for him, set up the targeted sudo rule, add him to a group with read access to the logs. Document every command in `notes/day-06-onboard-john.md` — this is interview-quality runbook material.

### Interview Q&A
**Q1: What's the difference between `useradd` and `adduser`?**
A: `useradd` is the low-level binary present on all distros — by default it doesn't create a home directory, doesn't set a shell properly, and doesn't prompt for anything. `adduser` is a friendly Perl wrapper (Debian/Ubuntu) that prompts interactively and uses sensible defaults. For scripts: `useradd -m -s /bin/bash username`. For interactive setup: `adduser`. RHEL family has only `useradd` (the friendlier `adduser` is a symlink to it there).

**Q2: How do you give a user sudo access to ONLY restart nginx, nothing else?**
A: Create `/etc/sudoers.d/<name>` (always via `visudo -f`):
```
username ALL=(ALL) NOPASSWD: /usr/bin/systemctl restart nginx
```
Then `chmod 0440` on the file. The user can run `sudo systemctl restart nginx` but no other command via sudo. Always test with a non-privileged shell.

**Q3: A developer's commit broke production. You disable their account immediately while investigating. How?**
A: `sudo usermod -L <user>` locks the password (prepends `!` to the shadow hash). To also lock SSH key-based logins, set their shell to `/sbin/nologin`: `sudo chsh -s /sbin/nologin <user>`. To do both reliably, also expire the account: `sudo chage -E 0 <user>`. To reverse: `usermod -U`, restore shell, `chage -E -1`.

---

## Day 7 (Sunday) — Weekly Test + Cheatsheet

> **Sunday test format** — every 7th day, no new topics. Self-graded 60-min exam. Anything below 70% means redo that day before moving on.
> **Time-box yourself.** Don't peek at notes until you've attempted everything.

### Part A — Multiple Choice (10 questions, 2 min each = 20 min)
1. Which file stores hashed passwords on a modern Linux system?
   a) `/etc/passwd`  b) `/etc/shadow`  c) `/etc/group`  d) `/etc/hashes`
2. What does `chmod 750` translate to in symbolic notation?
   a) `rwxr-xr-x`  b) `rwxr-x---`  c) `rwx---r-x`  d) `rw-r-x---`
3. `find /tmp -type f -mtime +7` finds files:
   a) Modified less than 7 days ago  b) Modified exactly 7 days ago  c) Older than 7 days  d) Newer than 7 hours
4. To add a user to a group WITHOUT removing them from other groups, you use:
   a) `usermod -G grp user`  b) `usermod -aG grp user`  c) `usermod -g grp user`  d) `groupadd -a user grp`
5. A directory has permissions `r--r--r--`. A user can:
   a) Enter the directory  b) Read filenames only  c) Read file contents  d) Nothing useful
6. Which signal does `kill -9` send?
   a) SIGTERM (graceful)  b) SIGHUP (reload)  c) SIGKILL (forced, uncatchable)  d) SIGINT (interrupt)
7. `/proc` is:
   a) A regular directory of system logs  b) A virtual filesystem exposing kernel info  c) A backup of `/etc`  d) Reserved for root processes
8. The sticky bit on `/tmp` ensures:
   a) Files persist on reboot  b) Only file owner (or root) can delete files  c) Files inherit parent group  d) Files are read-only
9. `cp -a` differs from `cp -r` because it:
   a) Is faster  b) Preserves permissions, timestamps, and symlinks  c) Skips errors  d) Adds a new copy at end
10. SUID on `/usr/bin/passwd` exists because:
    a) Root needs to run it  b) Regular users need to write to `/etc/shadow` (a root-owned file) temporarily during password change  c) It speeds up login  d) Historical reason only

### Part B — Command Recall (10 short answers, 2 min each = 20 min)
Write the single command for each:
1. Show top 5 largest directories under `/var` sorted by size
2. Find all files in `/home` larger than 100MB
3. Replace all occurrences of "localhost" with "127.0.0.1" in a vim buffer
4. Create user `bob` with home directory and bash shell
5. Add `bob` to group `docker` without affecting other group memberships
6. Find files in `/etc` modified in the last 24 hours
7. Recursively change ownership of `/srv/app` to user `deploy` and group `deploy`
8. Show what process is listening on port 8080
9. Tail the last 100 lines of `/var/log/syslog` and follow new entries
10. Make `script.sh` executable for owner only

### Part C — Scenario / Troubleshooting (3 questions, ~7 min each = 20 min)
Write your full approach (not just the command — include reasoning, what you'd check, in what order):

1. **Disk full alarm on prod web server.** `df -h` shows `/` at 98%. Walk me through your investigation and resolution, including what you'd do if `du` shows less space used than `df` reports.

2. **Onboarding playbook.** A new contractor named "Priya" needs SSH access (key-only, no password) to a single production server. She must be able to view application logs in `/var/log/app/` and restart only the `app.service` systemd unit. Write the complete onboarding command sequence.

3. **Suspicious activity.** Your security tool flags that `/usr/local/bin/helper` has the SUID bit set and is owned by root. You don't recognize this binary. What commands do you run to investigate, and what would you do next?

---

### Self-grading rubric
- Part A: 1 point each = 10 points
- Part B: 1 point each (must be syntactically runnable) = 10 points
- Part C: 5 points each (full reasoning, correct order, no critical mistakes) = 15 points
- **Total: 35 points.** Pass = 25+ (70%). Below 25 → redo the weakest day before starting Week 2.

### After the test
- Build your cheatsheet now: `notes/linux-week1-cheatsheet.md` — 40+ commands grouped by topic with one-line gotcha each
- Update `progress.md` with your score (be honest)
- Push everything to GitHub

### Answer key
Bottom of this file — only look after attempting.

---

## Week 1 Mini-Deliverable Checklist

- [ ] WSL2 Ubuntu installed and configured
- [ ] `notes/day-01-distro-check.md` — distro identification commands
- [ ] `notes/day-02-disk-investigation.md` — disk full investigation playbook
- [ ] `notes/day-03-cleanup-script.md` — safe find/delete command
- [ ] `notes/day-04-vim-prod.md` — vim production edit timing
- [ ] `notes/day-05-shared-dir.md` — SGID + ACL shared directory
- [ ] `notes/day-06-onboard-john.md` — user onboarding runbook
- [ ] **Sunday test completed and scored** (≥70%)
- [ ] `notes/linux-week1-cheatsheet.md` — 40+ commands, grouped, with gotchas
- [ ] All notes pushed to GitHub
- [ ] Comfortable answering all 18 interview questions from this week aloud

---

## Answer key (don't peek before attempting)

**Part A:** 1-b, 2-b, 3-c, 4-b, 5-b, 6-c, 7-b, 8-b, 9-b, 10-b

**Part B:**
1. `du -sh /var/* | sort -hr | head -5`
2. `find /home -type f -size +100M`
3. `:%s/localhost/127.0.0.1/g`
4. `sudo useradd -m -s /bin/bash bob`
5. `sudo usermod -aG docker bob`
6. `find /etc -type f -mtime -1`
7. `sudo chown -R deploy:deploy /srv/app`
8. `sudo ss -tulnp | grep :8080` (or `sudo lsof -i :8080`)
9. `tail -n 100 -f /var/log/syslog`
10. `chmod 700 script.sh` (or `chmod u+x,go-rwx script.sh`)

**Part C — model answers:**

*1. Disk full investigation:*
First `df -h` to identify which filesystem is full. Then `du -sh /<that-fs>/* | sort -hr | head -10` to find biggest dirs. Drill down recursively. Common culprits: `/var/log/` (rotate or truncate), `/var/lib/docker/` (prune), `/tmp` (clean). If `du` total << `df` shows used, it's deleted-but-open files: `lsof | grep deleted | sort -k7 -nr | head` — the listed process holds the file; restart it (gracefully if possible) to free the space. Permanent fix: install/configure logrotate, set up disk usage alarms at 75% and 90% in monitoring.

*2. Priya onboarding:*
```
sudo useradd -m -s /bin/bash priya
sudo passwd -l priya               # lock password — key-only
sudo mkdir -p /home/priya/.ssh && sudo chmod 700 /home/priya/.ssh
sudo tee /home/priya/.ssh/authorized_keys < priya_pubkey.pub
sudo chmod 600 /home/priya/.ssh/authorized_keys
sudo chown -R priya:priya /home/priya/.ssh
sudo groupadd app-readers
sudo usermod -aG app-readers priya
sudo chgrp -R app-readers /var/log/app && sudo chmod -R g+rX /var/log/app
echo 'priya ALL=(ALL) NOPASSWD: /usr/bin/systemctl restart app.service' | sudo tee /etc/sudoers.d/priya
sudo chmod 0440 /etc/sudoers.d/priya
sudo visudo -c                     # validate
```

*3. Suspicious SUID binary:*
```
ls -la /usr/local/bin/helper       # confirm SUID + owner
file /usr/local/bin/helper          # is it a binary, script, what arch?
md5sum /usr/local/bin/helper        # hash for IR comparison
stat /usr/local/bin/helper          # creation/modification times
dpkg -S /usr/local/bin/helper       # which package owns it (none = suspicious)
strings /usr/local/bin/helper | head -50   # quick look for clues
sudo lsof | grep helper             # is it running now?
ps -ef | grep helper
last -a | head                      # recent logins around the file's mtime
```
Next step: if no package owns it and the mtime correlates with no known deployment, treat as compromised. Isolate the host (security group lock-down), snapshot disk for forensics, escalate to security team, do not delete the binary until forensics is done.
