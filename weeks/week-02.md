# Week 2 — Linux Processes, Services, Shell Plumbing (Days 8–14)

---

## Day 8 — Processes & signals

### Topics
- Process tree: PID, PPID, init (PID 1 — systemd nowadays)
- `ps` flavors: `ps -ef` (BSD-style + parent), `ps auxf` (tree view), `pstree`
- Process states: R (running), S (sleeping), D (uninterruptible sleep — disk wait), Z (zombie), T (stopped)
- Foreground/background: `&` to launch in bg, `Ctrl-Z` to suspend, `jobs`, `fg %1`, `bg %1`
- Detach from terminal: `nohup cmd &`, `disown`, or use `tmux`/`screen`
- Signals: SIGTERM (15, graceful, default for `kill`), SIGKILL (9, uncatchable), SIGHUP (1, often used to reload configs), SIGINT (2, Ctrl-C), SIGSTOP (19), SIGCONT (18)

### Practice
1. `sleep 1000 &`, then `jobs`, `kill %1`. Try with `kill -9 %1` after starting fresh.
2. Start a process, suspend with Ctrl-Z, resume with `bg`, then `fg`.
3. `nohup ping 8.8.8.8 > /tmp/ping.log &`, close the terminal, reopen, find it with `ps -ef | grep ping`.
4. Create a zombie: write a small C/Python script where the parent forks but doesn't wait. Observe with `ps`.
5. `kill -l` to list all signal names.

### Real-time task
> **Scenario:** A developer SSHed into a server and started a long-running data import (`python migrate.py`). Their SSH session dropped. The process either died or kept running. How do you find out, and how do you prevent it next time?
> **Do:** On WSL, start a long script: `bash -c 'while true; do echo $(date) >> /tmp/heartbeat.log; sleep 2; done' &`. Close the terminal. Open a new one. Find the process (`ps -ef | grep heartbeat`), check its parent (likely `1` = init = orphan that survived). Write `notes/day-08-orphans.md` covering: how to use `tmux`/`screen` for safe long-running work, why `nohup` + `&` makes a process survive SSH disconnect, and the difference between zombie and orphan.

### Interview Q&A
**Q1: Difference between `kill -9` and `kill -15`?**
A: `kill -15` (SIGTERM) is the polite request — the process traps it and can clean up (flush buffers, close files, deregister). `kill -9` (SIGKILL) is uncatchable: the kernel terminates the process immediately, no cleanup. Always try `-15` first; `-9` is last resort because it can leave corrupt files, half-written data, or orphaned subprocesses.

**Q2: What's a zombie process and how do you kill it?**
A: A zombie is a process that has finished executing but its parent hasn't called `wait()` to read its exit code, so the entry stays in the process table. You can't kill a zombie directly — it's already dead. You have to kill or fix the parent process so it reaps the zombie, or wait for init to inherit and reap it. Mass zombies usually indicate a bug in a parent process.

**Q3: A process is in state `D` (uninterruptible sleep) and you can't kill it. What's happening?**
A: State D means the process is waiting on a kernel operation, typically I/O — usually slow/hung NFS, broken disk, or hung device driver. SIGKILL won't work because the kernel won't return control to the process until I/O completes. Fixes: address the underlying I/O issue (unmount stuck NFS, fix disk), or reboot if it's a stuck driver. `cat /proc/<pid>/stack` may show where it's blocked.

---

## Day 9 — Process monitoring & resource usage

### Topics
- `top`: interactive — press M (mem), P (cpu), c (full command), 1 (per-CPU), W (save config)
- `htop`: friendlier — F6 sort, F5 tree, F9 kill
- Load average (`uptime`, top line of `top`): 1/5/15 min averages of "runnable + uninterruptible" tasks. Compare against CPU count. Load 8 on 8-core = 100%. Load 8 on 2-core = overloaded.
- `vmstat 1` — running/blocked, memory, swap I/O, system interrupts, CPU breakdown
- `iostat -x 1` (from `sysstat` pkg) — per-device throughput, util%
- `free -h` — total, used, free, buff/cache, available. Available is what matters.
- Memory: RSS (resident set, actual RAM used) vs VSZ (virtual, includes mapped-but-not-resident). Linux aggressively uses free RAM as cache — `free` shows `available` for honesty.

### Practice
1. Install: `sudo apt install -y htop sysstat stress`
2. `stress --cpu 4 --timeout 30` — watch in `htop`
3. `stress --io 4 --timeout 30` — watch `iostat -x 1`
4. `stress --vm 2 --vm-bytes 256M --timeout 30` — watch `free -h`
5. Interpret: `uptime` shows `load average: 2.5, 1.8, 0.9` on a 4-core machine. Healthy or not? (Healthy — load < cores)

### Real-time task
> **Scenario:** Your monitoring alerts "high load on app-server-1". You SSH in. CPU is at 200% (on a 2-core machine — yes, percentages can go above 100% per-core). Identify the cause within 2 minutes.
> **Do:** Practice the drill: `uptime` → `top` (press P) → identify top process → `ps -ef | grep <pid>` to see full command → `cat /proc/<pid>/status` for details. Write `notes/day-09-high-cpu-drill.md` as a runbook.

### Interview Q&A
**Q1: Load average is 8.0. Is that good or bad?**
A: It depends on CPU count. On a 16-core machine, load 8 means ~50% utilization — fine. On a 4-core machine, load 8 means tasks are queuing — bad, things will feel slow. Always interpret load against `nproc` output. Also check all three values: if 1-min is 8 but 15-min is 2, it's a recent spike that may resolve itself. The opposite (15-min high, 1-min low) means it's recovering.

**Q2: A server shows 95% memory used in `free` but the app works fine. What's going on?**
A: Linux uses spare RAM for buffer/cache (filesystem caching) — that's not "used" memory in the painful sense. Look at the `available` column in `free -h` — that's RAM that can be reclaimed for new apps. If `available` is healthy, the 95% "used" is mostly cache and the system is fine. True memory pressure shows up as swapping (`si`/`so` columns in `vmstat`) and OOM kills in `dmesg`.

**Q3: How do you find the top 5 processes by memory use?**
A: `ps aux --sort=-%mem | head -6` (one header + 5 results). Or interactively `top` → press M → see the sorted list. `htop` with F6 → MEM% is the same. For containers, `docker stats` and for K8s `kubectl top pods --sort-by=memory`.

---

## Day 10 — systemd & service management

### Topics
- systemd: init system + service manager + everything-else-controller. Replaced SysV init.
- Unit types: `.service`, `.socket`, `.timer` (cron alternative), `.mount`, `.target` (group of units, like `multi-user.target`)
- Unit file locations: `/lib/systemd/system/` (distro), `/etc/systemd/system/` (override, higher priority), `~/.config/systemd/user/` (user units)
- `systemctl` verbs: `start`, `stop`, `restart` (stop+start), `reload` (signal HUP, no downtime), `enable` (start on boot), `disable`, `mask` (block from being started at all), `status`
- `journalctl` — query systemd logs. `-u <unit>` (per service), `-f` (follow), `-n 50` (last 50), `--since "2 hours ago"`, `-p err` (priority)

### Practice
1. `sudo systemctl status nginx` (after installing nginx)
2. `sudo systemctl restart nginx` — verify with `systemctl status nginx`
3. View nginx logs: `sudo journalctl -u nginx -n 50`
4. Write `/etc/systemd/system/hello.service`:
   ```
   [Unit]
   Description=Hello service
   After=network.target

   [Service]
   ExecStart=/bin/bash -c 'while true; do echo "Hello $(date)" >> /tmp/hello.log; sleep 5; done'
   Restart=on-failure
   User=nobody

   [Install]
   WantedBy=multi-user.target
   ```
5. `sudo systemctl daemon-reload && sudo systemctl enable --now hello && sudo systemctl status hello`. Verify `/tmp/hello.log` is growing. Then `sudo systemctl stop hello`.

### Real-time task
> **Scenario:** Your team has a Python service that occasionally crashes. They start it manually after every reboot, which is dumb. Make it a proper systemd service that auto-restarts on failure, starts on boot, runs as a dedicated unprivileged user, and logs to journald.
> **Do:** Create `notes/day-10-python-service.md` with: the full unit file, the user creation steps, how to view its logs, and how to roll it back. Bonus: add `MemoryMax=200M` so a memory leak doesn't take down the host.

### Interview Q&A
**Q1: Difference between `systemctl restart` and `systemctl reload`?**
A: `restart` = stop + start. There's a brief downtime, and connections are dropped. `reload` sends SIGHUP (by default) to the process, which the service interprets as "re-read your config without exiting." No downtime, but only works for services that support it (nginx, sshd do; many don't). Always check `man <service>` or systemd unit's `ExecReload`.

**Q2: How do you make a custom script run automatically on boot?**
A: Write a systemd unit at `/etc/systemd/system/myapp.service` with `[Service] ExecStart=/path/to/script` and `[Install] WantedBy=multi-user.target`. Then `systemctl daemon-reload && systemctl enable --now myapp`. The old answer "put it in `/etc/rc.local`" is deprecated and not present on modern distros. Cron @reboot is another option but less robust (no restart-on-failure, harder logging).

**Q3: A service is failing to start. Where do you look?**
A: In this order: (1) `systemctl status <service>` for the immediate error and last few log lines. (2) `journalctl -u <service> -n 100 --no-pager` for fuller logs. (3) `systemd-analyze verify /etc/systemd/system/<service>.service` to validate the unit file syntax. (4) Try running the `ExecStart` command manually as the same user — strips systemd from the equation. (5) Check dependencies in the unit (`After=`, `Requires=`) — if a required unit is down, this one won't start.

---

## Day 11 — Pipes, redirection, grep/awk/sed

### Topics
- File descriptors: 0 (stdin), 1 (stdout), 2 (stderr)
- Redirect: `>` (truncate), `>>` (append), `<` (stdin), `2>` (stderr), `2>&1` (merge stderr into stdout), `&>` (both, bash shortcut), `/dev/null` (the void)
- Pipes: `|` connects stdout of one to stdin of next. `|&` does `2>&1 |` in bash 4+.
- `tee` — write to file AND pass through (e.g., `cmd | tee log.txt | grep ERROR`)
- `grep`: `-i` (case), `-v` (invert), `-r` (recursive), `-n` (line numbers), `-E` (extended regex), `-o` (only match), `-c` (count)
- `awk` — pattern-action language. Field-based: `$1`, `$NF` (last field), `$0` (whole line). `-F` sets delimiter.
- `sed` — stream editor. `s/old/new/g` substitute, `-i` in-place edit, address ranges (`'2,5d'` deletes lines 2–5)

### Practice
1. `grep -i error /var/log/syslog | tail -20`
2. `cat /etc/passwd | awk -F: '{print $1, $7}'` — username and shell, one per line
3. `awk -F: '$7 == "/bin/bash" {print $1}' /etc/passwd` — only bash users
4. `ps aux | awk '$3 > 1.0 {print $2, $11}'` — processes using >1% CPU
5. `sed -i.bak 's/localhost/127.0.0.1/g' /tmp/test.conf` — in-place replace, keeps `.bak` backup
6. Count top 10 IPs from a log: `awk '{print $1}' access.log | sort | uniq -c | sort -rn | head -10`

### Real-time task
> **Scenario:** Your team's web server's `access.log` (Apache/nginx common format) has 2 million lines. Your manager asks: "Which 10 IPs made the most requests today, and what's the breakdown of 4xx vs 5xx errors per IP?"
> **Do:** Find a sample nginx log or generate one (`for i in {1..1000}; do echo "$(shuf -e 10.0.0.1 10.0.0.2 10.0.0.3) - - [date] \"GET /\" $(shuf -e 200 404 500)" ; done > /tmp/access.log`). Write a one-liner that answers both questions. Save the pipeline + explanation in `notes/day-11-log-analysis.md`.

### Interview Q&A
**Q1: What does `2>&1` mean and where would you use it?**
A: `2>&1` redirects file descriptor 2 (stderr) to wherever fd 1 (stdout) is pointing. Common use: `cmd > out.log 2>&1` captures both stdout AND stderr to `out.log`. Order matters — `cmd 2>&1 > out.log` does the wrong thing (stderr inherits the terminal first, then stdout is redirected). In bash 4+, `&> out.log` is the shortcut.

**Q2: Write a one-liner to find the top 5 most common HTTP status codes in an access log where status is the 9th field.**
A: `awk '{print $9}' access.log | sort | uniq -c | sort -rn | head -5`. Breakdown: extract field 9, sort (required before uniq -c which counts adjacent), `-c` adds counts, `sort -rn` sorts numerically descending, `head -5` takes top 5.

**Q3: Why does this not work: `cat file.txt | grep foo > file.txt`?**
A: The shell sets up redirections before the command runs. `> file.txt` truncates `file.txt` to zero bytes before `cat` ever reads it — you're left with an empty file. Solution: write to a temp file then move, or use a tool that knows about this case: `sed -i '/foo/!d' file.txt`, or `grep foo file.txt > tmp && mv tmp file.txt`, or use `sponge` from `moreutils`.

---

## Day 12 — Disk, filesystem, mounts

### Topics
- `df -h` (human-readable) vs `df -i` (inodes — possible to have free space but no inodes left)
- `du -sh path` (total size), `du -sh path/*` (per child)
- `lsblk` (block devices), `blkid` (UUIDs), `fdisk -l` / `parted -l` (partition tables)
- Mounting: `mount /dev/sdb1 /mnt/data`, persistent via `/etc/fstab` (UUID is safer than `/dev/sdb1` which can renumber)
- ext4 vs xfs (RHEL default) — both stable, ext4 widely default, xfs faster for large files but can't shrink
- Swap: `swapon -s`, `mkswap`, `/etc/fstab`
- LVM concept: PV (physical volume) → VG (volume group) → LV (logical volume). Lets you resize on the fly.

### Practice
1. `df -h` and `df -i` — interpret outputs
2. `lsblk -f` — see filesystems and UUIDs
3. Find biggest dirs in your home: `du -sh ~/* | sort -hr | head`
4. In WSL, create a loopback file and mount it as a filesystem:
   ```
   dd if=/dev/zero of=/tmp/disk.img bs=1M count=100
   mkfs.ext4 /tmp/disk.img
   mkdir /tmp/mnt
   sudo mount -o loop /tmp/disk.img /tmp/mnt
   df -h /tmp/mnt
   ```
5. Practice writing an `/etc/fstab` entry (don't apply on WSL — but read the format)

### Real-time task
> **Scenario:** You've attached a new 100GB EBS volume to a Linux EC2 instance. You need to mount it at `/var/data` permanently. Walk through the full command sequence — partition optional, mkfs, mount, /etc/fstab entry using UUID.
> **Do:** Use the loopback file from Practice as your "EBS volume." Format it as ext4, mount it at `/tmp/mnt`, then add a (commented-out, since this is WSL) `/etc/fstab` entry using its UUID. Document in `notes/day-12-mount-volume.md`. Include the exact UUID-based fstab line and explain why UUID > device name.

### Interview Q&A
**Q1: `df` says the filesystem is at 100% but `du` says only 60% is used. What gives?**
A: Two common causes. (1) Deleted-but-open files: a process has a file open, the file is deleted from the directory tree (so `du` doesn't count it), but the inode and data are kept until the process closes the handle. Find with `lsof | grep deleted`, then restart the process or truncate via `/proc/<pid>/fd/N`. (2) Reserved blocks: ext4 reserves 5% by default for root, so non-root sees "full" sooner. Tunable with `tune2fs -m 1 /dev/sda1`.

**Q2: Why use UUID instead of `/dev/sdb1` in `/etc/fstab`?**
A: Device names like `/dev/sdb1` can change between reboots — if you add or remove disks, what was `sdb` might become `sdc`. UUIDs are filesystem-level identifiers that don't change. Using UUIDs prevents the system from failing to boot because it's looking for the wrong device. Always use `UUID=xxx` in `/etc/fstab`; get the UUID with `blkid` or `lsblk -f`.

**Q3: A server has plenty of free space according to `df -h`, but writes are failing with "No space left on device." What's the likely cause?**
A: Almost certainly inode exhaustion. Run `df -i` — if a filesystem is at 100% inodes, you can't create new files even with terabytes of free blocks. Common cause: millions of tiny files (cache, sessions, mail). Fix: delete the offending files (find with `find / -xdev -type f | cut -d/ -f2 | sort | uniq -c | sort -rn`), or recreate the FS with more inodes (`mkfs.ext4 -N <count>`).

---

## Day 13 — Network from CLI

### Topics
- Modern tools (use these, the old ones are deprecated):
  - `ip addr` (was `ifconfig`) — interfaces & IPs
  - `ip route` (was `route`) — routing table
  - `ss -tulnp` (was `netstat -tulnp`) — sockets, listening ports, owning process
- Connectivity: `ping`, `traceroute`/`mtr` (continuous traceroute), `curl -v` (HTTP with headers), `curl -I` (HEAD only)
- DNS: `dig +short example.com`, `dig MX gmail.com`, `dig +trace` (show full resolution path), `host`, `nslookup` (legacy but still useful)
- Packet capture (lite): `tcpdump -i any -nn port 80` — for advanced debugging
- Test TCP connectivity without browser: `nc -zv host 443` or `curl -v telnet://host:443`

### Practice
1. `ip addr show` — find your WSL IP
2. `ss -tulnp | grep :22` — confirm SSH is listening
3. `dig +short google.com`, then `dig +trace google.com`
4. `curl -v https://api.github.com` — read the TLS handshake info and HTTP headers
5. `mtr google.com` — interactive traceroute showing per-hop packet loss
6. Find what process owns port 80: `sudo ss -tulnp 'sport = :80'`

### Real-time task
> **Scenario:** Your team's app is intermittently unable to reach `api.partner.com`. Sometimes it works, sometimes it times out. Build a diagnostic toolkit you'd run on the affected server.
> **Do:** Create `notes/day-13-network-diag.md` as a runbook with: DNS check (`dig`), TCP connectivity (`nc -zv api.partner.com 443`), full HTTP test (`curl -v --max-time 10`), packet-loss check (`mtr -c 100 -r api.partner.com`), local routing (`ip route get $(dig +short api.partner.com)`). For each command, what its output tells you. This is gold for interviews.

### Interview Q&A
**Q1: Which command shows which process is listening on port 8080?**
A: `sudo ss -tulnp | grep :8080` (or `sudo ss -lntp 'sport = :8080'`). On older systems `sudo netstat -tulnp | grep :8080` works but netstat is deprecated. `sudo lsof -i :8080` is another alternative. Without `sudo` you won't see the process owner for ports owned by other users.

**Q2: How do you debug DNS resolution failures?**
A: Layered approach: (1) `cat /etc/resolv.conf` — what resolvers are configured. (2) `dig +short example.com` — does the configured resolver work? (3) `dig +trace example.com` — shows the full delegation chain from root. If `+trace` works but `+short` fails, the local resolver is broken. (4) `dig @8.8.8.8 example.com` — test against a known-good public resolver. (5) Check NXDOMAIN vs SERVFAIL: NXDOMAIN = name doesn't exist, SERVFAIL = the auth server is broken.

**Q3: An app on host A is supposed to talk to a database on host B, port 5432. Connection refused. Without changing anything, what do you check?**
A: (1) From A, can we reach B's IP? `ping B`. (2) Is port 5432 open from A's perspective? `nc -zv B 5432`. (3) On B itself, is Postgres listening, and on which interface? `ss -tulnp | grep 5432`. If it's listening on `127.0.0.1`, not `0.0.0.0`, that's the bug. (4) Firewall/security group between them? On Linux: `iptables -L -n` or `ufw status`. On AWS: check the SG inbound rules. (5) Postgres has its own `pg_hba.conf` — even if TCP works, Postgres may refuse the connecting IP/user.

---

## Day 14 (Sunday) — Weekly Test

> Self-graded 60-min exam. No notes until you've attempted.

### Part A — Multiple Choice (10 × 1 pt = 10)
1. Which signal can a process NOT catch or ignore?
   a) SIGTERM  b) SIGHUP  c) SIGKILL  d) SIGINT
2. Load average of 4.0 on a 4-core machine means:
   a) Severe overload  b) Roughly 100% utilization, no queueing  c) Idle  d) Memory pressure
3. `systemctl reload nginx` differs from `restart` because:
   a) It's slower  b) It signals HUP without restarting the process  c) It also reloads systemd itself  d) It works without sudo
4. `2>&1` means:
   a) Redirect stdin to stdout  b) Merge stderr into stdout  c) Run twice  d) Wait for both fds
5. Where do you put a custom systemd unit file?
   a) `/lib/systemd/system/`  b) `/etc/systemd/system/`  c) `/var/systemd/`  d) `/usr/lib/system/`
6. `df -i` shows:
   a) Disk encryption status  b) Inode usage  c) Inodes per file  d) IOPS
7. Which is the modern replacement for `netstat`?
   a) `ss`  b) `nc`  c) `mtr`  d) `tcpdump`
8. RSS in `ps` output is:
   a) Total virtual memory  b) Actual physical memory in use  c) Swap used  d) Shared library size
9. What does `awk '{print $NF}'` print?
   a) Number of fields  b) First field  c) Last field  d) Whole line
10. Why use UUID instead of `/dev/sdb1` in `/etc/fstab`?
    a) Shorter  b) Required for ext4  c) Device names can change between reboots  d) UUIDs are faster

### Part B — Command Recall (10 × 1 pt = 10)
1. Show last 50 log lines for systemd unit `myapp`
2. Top 5 processes by memory consumption
3. Reload nginx config without dropping connections
4. Count occurrences of "ERROR" in `/var/log/app.log`
5. Extract first and seventh fields of `/etc/passwd` (colon delimited)
6. Find the process listening on port 443
7. In-place replace "DEBUG" with "INFO" in `/etc/app.conf`, keeping a `.bak`
8. Show the full DNS resolution path for `example.com`
9. Total size of `/var/log` in human-readable form
10. Make a script run on boot via systemd (the enable command, assuming unit exists)

### Part C — Scenario (3 × 5 pt = 15)
1. **High load investigation.** A server with 4 cores shows load average `12.5, 11.0, 9.8`. App users complain about slowness. Walk through your investigation: what commands, in what order, what you'd be looking for at each step. Conclude with the most likely 3 causes.

2. **Service won't start.** Your `myapp.service` was working yesterday. Today it fails immediately. `systemctl start myapp` returns exit code 1, no obvious error. Detail your debugging steps.

3. **Network black hole.** App on `web-1` can't reach `db-1` on port 5432. Ping works. `nc -zv db-1 5432` from web-1 times out. From db-1 itself, `nc -zv localhost 5432` succeeds. List the top 4 root causes you'd investigate, with the command to check each.

---

### Self-grading rubric
Pass = 25/35 (70%). Below 70% → redo the weakest day before Week 3.

---

## Week 2 Mini-Deliverable Checklist
- [ ] `notes/day-08-orphans.md` — process disconnect handling
- [ ] `notes/day-09-high-cpu-drill.md` — high CPU runbook
- [ ] `notes/day-10-python-service.md` — production-grade systemd unit
- [ ] `notes/day-11-log-analysis.md` — access log pipeline
- [ ] `notes/day-12-mount-volume.md` — mount + fstab
- [ ] `notes/day-13-network-diag.md` — network diagnostic runbook
- [ ] Sunday test scored ≥70%
- [ ] All notes pushed to GitHub

---

## Answer key (don't peek)

**Part A:** 1-c, 2-b, 3-b, 4-b, 5-b, 6-b, 7-a, 8-b, 9-c, 10-c

**Part B:**
1. `journalctl -u myapp -n 50`
2. `ps aux --sort=-%mem | head -6`
3. `sudo systemctl reload nginx`
4. `grep -c ERROR /var/log/app.log`
5. `awk -F: '{print $1, $7}' /etc/passwd`
6. `sudo ss -tulnp | grep :443` (or `sudo lsof -i :443`)
7. `sed -i.bak 's/DEBUG/INFO/g' /etc/app.conf`
8. `dig +trace example.com`
9. `du -sh /var/log`
10. `sudo systemctl enable --now myapp`

**Part C — model answers:**

*1.* `uptime` (confirm load), `nproc` (cores — load 12 on 4 cores is bad), `top` (press P, find top CPU consumer), `top` (press M, find top memory), `iostat -x 1` (is it I/O wait, not CPU?), `vmstat 1` (look at the `wa` column for I/O wait, `si/so` for swap), `dmesg | tail` (recent kernel events, OOM kills). Likely causes: (a) runaway process, (b) I/O storm (e.g., backup job, log surge), (c) memory pressure forcing swap, which kills throughput.

*2.* `systemctl status myapp` (immediate clue), `journalctl -u myapp -n 100 --no-pager` (full logs), `systemd-analyze verify /etc/systemd/system/myapp.service` (unit syntax), try `ExecStart` command manually as the same user (strips systemd from the picture), check if a dependency (`After=`, `Requires=`) is failing, verify the binary exists and is executable, verify no recent file/permission change (`stat /path/to/binary`), check disk space (`df -h`).

*3.* (a) Postgres is bound only to `127.0.0.1`, not `0.0.0.0` — check `ss -tulnp` on db-1 and `listen_addresses` in `postgresql.conf`. (b) Firewall on db-1 (or in between) blocks port 5432 — check `iptables -L -n` / `ufw status`, or in cloud, the security group / NACL. (c) Postgres `pg_hba.conf` doesn't have a rule allowing web-1's IP/subnet. (d) Network ACL or VPC routing issue (cloud only) — check that web-1's subnet has a route to db-1's subnet and SGs reference each other.
