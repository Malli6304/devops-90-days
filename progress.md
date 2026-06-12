# Daily Progress Tracker

> **At session start:** read this file to find the last completed item, then do the next one in `PLAN.md`.
> **At session end:** add today's date, what was covered, blockers, and tomorrow's next item.

---

## Status

- **Start date:** 2026-06-11 (Day 1)
- **Target completion:** 2026-09-08 (Day 90)
- **Current week:** Week 1 — Linux Internals & Filesystem
- **Current day:** Day 2 — next (Filesystem hierarchy + navigation)
- **Last session date:** 2026-06-11
- **Days completed:** 1 / 90

---

## Daily log

### 2026-05-26 — Day 0: Plan setup
- Created 3-month DevOps learning plan (`PLAN.md`)
- Set up memory for chat continuity across sessions

### 2026-06-09 — Pre-Day 1 orientation
- Reviewed kernel vs distribution concepts
- WSL2 Ubuntu already installed (confirmed)
- Committed to start Day 1 at 9:20 PM daily

### 2026-06-11 — Day 1: Linux landscape + environment setup ✅
- Confirmed distro: Ubuntu 24.04.4 LTS (Noble Numbat), kernel 6.18.x WSL2
- Updated apt, installed week-1 toolset (curl, wget, git, vim, tree, htop, net-tools, dnsutils, jq)
- Configured git globally (user.name, user.email, init.defaultBranch=main); fixed `defalutbranch` typo
- Learned distro families: Debian/Ubuntu (apt), RHEL family (dnf), Alpine (apk, musl libc)
- Created `D:\infra\notes\day-01-distro-check.md` documenting the 4 commands a DevOps engineer runs in first 10 sec on a new server
- Side learning: heredoc syntax (`<< 'EOF'`), `head -n N` vs `head -N` portability
- **Pending:** GitHub account confirmation + first push (asked twice, no response yet — pick up tomorrow)
- **Next session:** Day 2 — Filesystem Hierarchy Standard (FHS), navigation, symlinks vs hardlinks, find basics, disk-full investigation

---

<!--
Template for each new day — copy this when logging:

### YYYY-MM-DD — Day N: <topic>
- Covered: <bullets>
- Practiced: <commands / lab>
- Blockers: <anything stuck on>
- Mini-deliverable progress: <link or note>
- **Next session:** Day N+1 — <topic>
-->
