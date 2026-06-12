# Week 3 — Networking for DevOps (Days 15–21)

---

## Day 15 — TCP/IP model & encapsulation

### Topics
- OSI 7-layer model (1 Physical, 2 Data Link, 3 Network, 4 Transport, 5 Session, 6 Presentation, 7 Application) — interview lingua franca
- TCP/IP 4-layer model (Link, Internet, Transport, Application) — what the internet actually uses
- Encapsulation: each layer adds a header. Ethernet frame contains IP packet contains TCP segment contains HTTP request
- TCP vs UDP: TCP = ordered, reliable, connection-oriented (3-way handshake SYN/SYN-ACK/ACK, FIN to close). UDP = fire-and-forget, no handshake, lower latency. Use UDP for DNS, VoIP, video streaming; TCP for HTTP, SSH, anything where you must not lose bytes
- MTU (maximum transmission unit) — typically 1500 on Ethernet. Larger payloads get fragmented. Path MTU discovery uses ICMP — when ICMP is blocked, "PMTU black hole" causes weird hangs
- Ports: well-known (0–1023, need root), registered (1024–49151), ephemeral (49152–65535, client-side)

### Practice
1. `tcpdump -i any -nn -c 10 port 80` in one terminal. In another: `curl http://example.com`. Watch the SYN → SYN-ACK → ACK handshake and HTTP request.
2. `ss -s` — socket statistics summary
3. Compare TCP and UDP: `nc -l 9999` (TCP listen), `nc -ul 9999` (UDP). Connect from another terminal.
4. `ip link show` — check MTU on your interfaces

### Real-time task
> **Scenario:** Your team reports "occasional connection resets" when calling an internal HTTPS API from a Kubernetes pod. The connection works most of the time. They suspect "something networky."
> **Do:** Build a diagnostic mental model. Write `notes/day-15-tcp-debugging.md` covering: what TCP RST means (vs FIN), common causes (firewall mid-connection, OOM-killed app, half-open connections, MTU mismatch), and the commands you'd use (`tcpdump`, `ss -nti` for TCP info, kernel counters in `/proc/net/snmp`).

### Interview Q&A
**Q1: Walk me through the TCP 3-way handshake.**
A: Client sends SYN with initial sequence number X. Server replies SYN-ACK acknowledging X+1 and sending its own seq Y. Client replies ACK acknowledging Y+1. Both sides now have synchronized sequence numbers and the connection is ESTABLISHED. Connection close is 4-way: each side sends FIN and receives ACK independently, since either side can stop sending while the other still has data. RST is an abrupt abort — no handshake, throws away the connection state.

**Q2: When would you use UDP over TCP?**
A: When low latency matters more than reliability: DNS (small payload, retry at application layer), VoIP/video streaming (a lost packet creates a glitch, but a retransmit creates worse latency), real-time gaming, monitoring telemetry (statsd, NetFlow). Also for one-shot fire-and-forget messages where the app handles retries itself (e.g., syslog over UDP). TCP for anything where ordered, exactly-once delivery matters: HTTP, SSH, database connections.

**Q3: An app's outgoing connections are using ephemeral ports. Suddenly they fail with "Cannot assign requested address." What's happening?**
A: The ephemeral port range is exhausted. Default Linux range is `32768–60999` = ~28K ports. If the app makes many short-lived connections that linger in TIME_WAIT (60 seconds default), it can exhaust the range. Fixes: (1) widen the range via `net.ipv4.ip_local_port_range` sysctl; (2) reuse TIME_WAIT sockets with `net.ipv4.tcp_tw_reuse=1`; (3) better: use connection pooling so the app doesn't create new connections per request.

---

## Day 16 — IPv4, subnets, CIDR

### Topics
- IPv4 address: 32 bits = 4 octets, e.g. `10.0.0.0`. Each octet 0–255
- Private ranges (RFC 1918): `10.0.0.0/8` (huge), `172.16.0.0/12`, `192.168.0.0/16`
- CIDR notation: `/N` means N leading bits are the network. `10.0.0.0/24` = 256 addresses (10.0.0.0 to 10.0.0.255). `/16` = 65,536 addresses. `/27` = 32 addresses.
- Special addresses in a subnet: network address (first, all-zeros host bits), broadcast (last, all-ones host bits). In AWS subnets, AWS reserves 5 addresses, not 2.
- Subnet math: bits = 32 − prefix → addresses = 2^bits. `/24` → 2^8 = 256 (254 usable in plain networks, 251 in AWS).
- VLSM: variable-length subnet masking — splitting a big block into uneven smaller blocks
- Public vs private routing — your VPC's private IPs aren't routable on the internet, that's the entire reason NAT exists

### Practice
1. Install `ipcalc`: `sudo apt install -y ipcalc`. Try `ipcalc 10.0.0.0/24`, `ipcalc 10.0.0.0/16`, `ipcalc 172.16.5.0/27`.
2. Math drills (without ipcalc — then check):
   - How many usable hosts in `/26`? (2^6 - 2 = 62, or -5 in AWS)
   - What's the broadcast for `10.0.1.128/25`? (10.0.1.255)
   - Can subnets `10.0.0.0/24` and `10.0.1.0/24` exist together in the same `10.0.0.0/16`? (Yes, non-overlapping)
3. Subnet design exercise: split `10.0.0.0/16` into 4 equal-sized subnets across 2 AZs. Write down the CIDRs.

### Real-time task
> **Scenario:** You're designing an AWS VPC for a 3-tier app (web, app, db) deployed across 2 AZs (us-east-1a, us-east-1b). You're given `10.42.0.0/16`. Design the subnet layout: public + private for each AZ. Document.
> **Do:** Write `notes/day-16-vpc-design.md` with a table:
> | Purpose | CIDR | AZ | Type | Notes |
> Pick reasonable sizes (don't waste with /24 unless needed; `/24` is fine for most). Justify why each subnet has its size. This is asked in nearly every cloud/DevOps interview at 2+ YOE.

### Interview Q&A
**Q1: How many IPs in `/24`? In `/27`? How many usable in AWS?**
A: `/24` = 2^(32-24) = 256 addresses total. In a plain network: minus network + broadcast = 254 usable. In AWS: minus 5 reserved = 251 usable (AWS reserves .0 network, .1 router, .2 DNS, .3 future, .255 broadcast). `/27` = 2^5 = 32 total, 30 plain, 27 in AWS.

**Q2: A subnet is `192.168.10.0/22`. What's the range of IPs?**
A: `/22` means 22 network bits, 10 host bits → 2^10 = 1024 addresses. Range: `192.168.8.0` to `192.168.11.255`. The "10" in the third octet means the third octet's first 6 bits (8.0=00001000) align with the mask boundary 8 (00001000.000000), so the network actually starts at `192.168.8.0`, not `192.168.10.0`. This is why CIDR math is asked — sloppy answers fail.

**Q3: Can two VPCs both use `10.0.0.0/16` and be peered?**
A: No. VPC peering requires non-overlapping CIDR blocks because there's no NAT in peering — packets must be routable end-to-end. If your VPCs collide, your options are: (a) recreate one with a different CIDR (painful), (b) use AWS PrivateLink for service-level access without full peering, or (c) use AWS Transit Gateway with appropriate isolation but the CIDR rule still applies. Always plan VPC CIDRs centrally to avoid this.

---

## Day 17 — DNS

### Topics
- Record types: A (IPv4), AAAA (IPv6), CNAME (alias to another name), MX (mail), NS (nameserver delegation), SOA (start of authority — admin/timing metadata), TXT (SPF, DKIM, DMARC, ownership verification), SRV (service location), PTR (reverse lookup)
- TTL: how long a resolver caches a record. Low TTL (60s) = fast updates, more queries. High TTL (1 day) = efficient but slow to change.
- Resolution path: stub resolver (your OS) → recursive resolver (your ISP or 8.8.8.8) → root NS (.) → TLD NS (.com) → authoritative NS for the domain → answer cached at each level
- CNAME caveat: cannot exist alongside other records for the same name, and cannot be at the zone apex (e.g., `example.com` itself — that's why Route 53 ALIAS records exist)
- DNS over UDP/53 (small responses) and TCP/53 (large responses, AXFR zone transfers). Modern: DoH (DNS over HTTPS), DoT (DNS over TLS).

### Practice
1. `dig +short google.com`, `dig MX google.com`, `dig TXT google.com`
2. `dig +trace google.com` — full delegation chain
3. `dig @1.1.1.1 example.com` — query a specific resolver
4. Compare TTLs: `dig google.com | grep -A1 "ANSWER SECTION"` (note the TTL)
5. Set up `/etc/hosts` override: add `127.0.0.1 myapp.local` and confirm `ping myapp.local` resolves locally (overrides DNS)

### Real-time task
> **Scenario:** Your team migrated `api.company.com` from one IP to a new server. After deploy, half the users still hit the old IP. Manager wants an explanation.
> **Do:** Write `notes/day-17-dns-cutover.md` explaining: TTL behavior during cutover, why TTL should be lowered to 60s a day BEFORE the change, what tools to verify the change (`dig +noall +answer` against multiple public resolvers), how long propagation realistically takes, and the safer alternative: use a load balancer with the stable DNS name and just swap backends (no DNS change at all).

### Interview Q&A
**Q1: A and CNAME — what's the difference, and can the apex domain be a CNAME?**
A: An A record maps a name directly to an IPv4 address. A CNAME makes a name an alias for another name (so resolution continues from that target). At the zone apex (`example.com` with no subdomain), you cannot have a CNAME — RFC 1034 forbids it because the apex must have SOA and NS records, and CNAME cannot coexist with other record types. That's why providers invented synthetic "ALIAS" records (Route 53 alias, Cloudflare flattened CNAME) that act like CNAMEs at the apex but resolve to A records server-side.

**Q2: How does `dig +trace` differ from regular `dig`?**
A: Regular `dig` asks your configured resolver (in `/etc/resolv.conf`) and trusts whatever it returns from cache. `+trace` starts at the root nameservers (`.`) and walks the delegation chain itself: root → TLD (com) → authoritative for the domain → final answer. This bypasses all caches and shows you where the answer really comes from — useful for debugging "the resolver says X but I expect Y" issues.

**Q3: You updated a DNS record but `dig` still shows the old value. Why?**
A: Caching at one of several layers: (1) your local OS resolver (`systemd-resolved`, `nscd`, `dnsmasq` — flush with `resolvectl flush-caches`), (2) your stub resolver in `/etc/resolv.conf`, (3) your ISP's recursive resolver (you can't flush this), (4) the TTL of the OLD record hadn't expired before the change. Workarounds: query the authoritative nameserver directly with `dig @ns1.example.com record`, or query a fresh public resolver `dig @1.1.1.1`. If you control DNS, lower TTL well before any planned change.

---

## Day 18 — HTTP/HTTPS

### Topics
- Methods: GET (read, idempotent, cacheable), POST (create, not idempotent), PUT (replace, idempotent), PATCH (partial update), DELETE (idempotent), HEAD (GET without body), OPTIONS (capability check, CORS preflight)
- Status codes — memorize the families and key codes: 200 OK, 201 Created, 204 No Content, 301 Moved Permanently (cached), 302 Found (not cached), 304 Not Modified, 400 Bad Request, 401 Unauthorized (auth missing/wrong), 403 Forbidden (auth OK but no permission), 404 Not Found, 429 Too Many Requests, 500 Internal Server Error, 502 Bad Gateway (upstream returned invalid response), 503 Service Unavailable (overloaded/maintenance), 504 Gateway Timeout (upstream too slow)
- Important headers: Host, User-Agent, Accept, Authorization (Bearer/Basic), Content-Type, Content-Length, Cookie, Cache-Control, ETag, Location (redirect target), X-Forwarded-For (client IP behind LB)
- HTTPS = HTTP over TLS. TLS handshake (simplified): ClientHello → ServerHello + cert → key exchange → encrypted data. Cert validates server identity via CA chain.
- HTTP/1.1 vs HTTP/2 (multiplexed, header compression, server push) vs HTTP/3 (QUIC, over UDP)

### Practice
1. `curl -v https://github.com` — read the full output: TLS handshake, request headers, response headers, body
2. `curl -I https://google.com` — HEAD only, see headers
3. `curl -X POST -H "Content-Type: application/json" -d '{"name":"test"}' https://httpbin.org/post`
4. `curl -L https://bit.ly/anyshortlink` — follow redirects (-L). Observe the 301/302 chain with `-v`
5. Inspect a cert: `openssl s_client -connect google.com:443 -servername google.com < /dev/null 2>/dev/null | openssl x509 -noout -dates -subject -issuer`

### Real-time task
> **Scenario:** Your app started returning 502 errors after a deployment. Users see "Bad Gateway." Walk through a diagnosis.
> **Do:** Write `notes/day-18-502-debug.md` covering: what 502 actually means (load balancer received an invalid response from the upstream), the layers to check (LB → app → DB → external deps), the difference between 502 vs 504 vs 503, and the curl commands to test each layer (`curl -v` directly to the LB, then with `--resolve` to test backends individually).

### Interview Q&A
**Q1: Difference between 502 and 504?**
A: Both come from a gateway/load balancer/reverse proxy. **502 Bad Gateway** = the upstream sent an invalid or empty response (likely the upstream app crashed or returned garbage). **504 Gateway Timeout** = the upstream didn't respond within the gateway's timeout window. 502 = "broken," 504 = "too slow." Adjacent: **503 Service Unavailable** = the LB itself decided not to forward (no healthy upstreams, or maintenance mode).

**Q2: Walk through what happens during a TLS handshake.**
A: (1) Client sends `ClientHello` with supported TLS versions, cipher suites, and a random number. (2) Server picks a cipher suite, sends `ServerHello` with its choice + its certificate (containing public key, signed by CA). (3) Client verifies the cert chain against its trusted CA store and checks the hostname matches. (4) They establish a shared session key — in TLS 1.2 this uses RSA or DHE/ECDHE key exchange; in TLS 1.3 it's always (EC)DHE for forward secrecy. (5) Both sides exchange `Finished` messages encrypted with the new key to confirm everything's working. Now bulk data flows under symmetric encryption (AES-GCM, ChaCha20).

**Q3: What does the `X-Forwarded-For` header do, and what's the security pitfall?**
A: When traffic goes through a proxy/load balancer, the LB's IP becomes the source IP to the backend. The LB sets `X-Forwarded-For: <original client IP>` so the app can log the real client. Pitfall: clients can SEND `X-Forwarded-For` headers themselves. If your app trusts the header without verifying it came from your LB, attackers can spoof IPs for logging, rate limiting bypass, or country-based blocking. Always: only trust XFF when the connection's source IP is your LB, and strip/overwrite at the LB edge.

---

## Day 19 — SSH deep dive

### Topics
- Authentication methods: password (weak), public key (preferred), 2FA via PAM
- Key types: RSA-2048 (legacy, OK), RSA-4096 (overkill), Ed25519 (modern, fast, recommended). Generate: `ssh-keygen -t ed25519 -C "your-email"`
- Files: `~/.ssh/id_ed25519` (private — keep secret), `~/.ssh/id_ed25519.pub` (public — share), `~/.ssh/authorized_keys` (on server, listing public keys allowed to log in), `~/.ssh/known_hosts` (servers you've trusted), `~/.ssh/config` (per-host shortcuts)
- Strict permissions or SSH refuses to use the file: `~/.ssh` 700, private keys 600, `authorized_keys` 600
- `~/.ssh/config` superpower:
  ```
  Host bastion
    HostName bastion.example.com
    User ec2-user
    IdentityFile ~/.ssh/work-key

  Host prod-*
    User ec2-user
    ProxyJump bastion
    IdentityFile ~/.ssh/work-key
  ```
- Port forwarding: `-L localport:dest:destport` (local — your laptop → service via remote), `-R` (reverse — expose your local service to remote), `-D port` (dynamic SOCKS proxy)

### Practice
1. Generate a key: `ssh-keygen -t ed25519 -C "devops-learning"` (no passphrase for ease; use one in real life)
2. Set up `~/.ssh/config` with at least one alias and an `IdentityFile`
3. Set up your GitHub SSH key (paste public key into GitHub Settings → SSH keys), then `ssh -T git@github.com`
4. Local port forward exercise: `ssh -L 8080:localhost:80 user@remote-host` (in a real or test setup), then `curl localhost:8080` from your laptop
5. ProxyJump: practice writing the config for `ProxyJump bastion`

### Real-time task
> **Scenario:** Your team has a production database in a private subnet. No direct access from laptops. There's a bastion host in the public subnet. You need to query the database from your laptop using a local SQL client (DBeaver/psql). Set this up with SSH only.
> **Do:** Document the full flow in `notes/day-19-ssh-tunnel.md`: SSH key onboarding to bastion, `~/.ssh/config` with `ProxyJump`, local port forward `-L 5432:db-private-host:5432 bastion`, then connect your local client to `localhost:5432`. Include a diagram (ASCII is fine). Include the security tradeoffs (anyone on your laptop with port 5432 can hit prod — use `127.0.0.1:5432` to bind only to loopback).

### Interview Q&A
**Q1: How would you set up a bastion host architecture?**
A: Place the bastion in a public subnet with strict ingress (only port 22 from your office IP / VPN). Backend instances in private subnets only accept SSH from the bastion's security group (`SG: allow port 22 from bastion-sg`). On user laptops, configure `~/.ssh/config` with `ProxyJump bastion` for the backend hosts — the SSH client tunnels through bastion transparently, no separate `ssh && ssh` dance. Hardening: disable password auth (`PasswordAuthentication no`), use Ed25519 keys, log all sessions (e.g., via AWS Systems Manager Session Manager instead of SSH, which is even better — no inbound port at all).

**Q2: Difference between `-L` and `-R` SSH port forwarding?**
A: Direction. `-L <local>:<target>:<port>` is **local forwarding**: opens a port on YOUR laptop that, when connected, tunnels through SSH and reaches the target from the remote server's perspective. Use it to access private resources via a bastion. `-R <remote>:<target>:<port>` is **reverse forwarding**: opens a port on the REMOTE server that tunnels back to a target reachable from your laptop. Use it to expose your laptop's local service to a remote machine (e.g., demo a localhost dev server to a colleague's bastion). Memory aid: -L = "local opens", -R = "remote opens."

**Q3: How do you eliminate SSH key management entirely on AWS?**
A: Use **AWS Systems Manager Session Manager**. The EC2 instance just needs the SSM agent (installed by default on Amazon Linux 2/Ubuntu AMIs) and an IAM instance profile with the SSM managed policy. Users get shell access via `aws ssm start-session --target i-xxx`. Benefits: no public inbound port (no security group rule for 22), no key distribution problem, full audit log in CloudTrail/CloudWatch, fine-grained IAM control of who can connect. This is the modern best practice.

---

## Day 20 — Firewalls, NAT, load balancing concepts

### Topics
- Stateful vs stateless firewalls:
  - **Stateful** (iptables/nftables/AWS Security Group/firewalld): tracks connection state. Allow outbound implies reply traffic is allowed. Simpler rules.
  - **Stateless** (AWS NACL, classic ACL): each packet evaluated independently. Must explicitly allow ephemeral return ports.
- iptables chains: INPUT, OUTPUT, FORWARD. Tables: filter (default), nat, mangle. Modern Linux uses nftables under the hood but iptables CLI still works.
- NAT (Network Address Translation):
  - **SNAT** / Masquerade: source-NAT, used outbound — many private IPs share one public IP
  - **DNAT** / Port forwarding: destination-NAT, used inbound — incoming traffic rewritten to private backend
- Load balancing layers:
  - **L4 (TCP/UDP)**: makes decisions based on IP/port. Fast, transparent, doesn't see HTTP. AWS NLB.
  - **L7 (HTTP)**: terminates the connection, parses HTTP, can route by URL path/host/headers/cookies. AWS ALB, nginx, HAProxy, Traefik.
- Reverse proxy: server that accepts requests on behalf of backends. Use cases: SSL termination, load balancing, caching, WAF, rewriting paths

### Practice
1. Set up nginx as a reverse proxy. Install nginx, edit `/etc/nginx/sites-enabled/default`:
   ```
   server {
       listen 80;
       location /api/ {
           proxy_pass http://localhost:8080/;
       }
       location / {
           proxy_pass http://localhost:9000/;
       }
   }
   ```
2. Run two backends on different ports (`python3 -m http.server 8080` and `9000`), test path-based routing
3. Look at `iptables -L -n` (or `nft list ruleset`) — see what's there
4. Read about `ufw` (Ubuntu's user-friendly firewall wrapper): `sudo ufw status`

### Real-time task
> **Scenario:** Your team has a single ALB in front of two microservices: `users-api` and `orders-api`. You want `/users/*` to go to one target group and `/orders/*` to the other, with everything else returning 404.
> **Do:** First sketch this in nginx config (since we don't have an ALB locally yet). Save as `notes/day-20-path-routing.md`. Then describe how the SAME logic maps to ALB listener rules in AWS (you'll do this in Week 6). The point: nginx reverse proxy and AWS ALB do the same thing conceptually — knowing one helps with the other in interviews.

### Interview Q&A
**Q1: Difference between L4 and L7 load balancing?**
A: L4 LBs route based on IP and port — they don't open the packet's payload. Pros: fast, low latency, protocol-agnostic, can handle non-HTTP (TCP, UDP, custom protocols). Cons: can't make HTTP-aware decisions. L7 LBs terminate the TCP connection, parse the HTTP request, and can route by URL path, hostname, header, cookie. Pros: smart routing, SSL termination, WAF integration. Cons: more CPU, only for HTTP/HTTPS. AWS NLB = L4, AWS ALB = L7. Pick L7 unless you need raw TCP (e.g., game servers, MQTT).

**Q2: Security Groups vs NACLs in AWS — explain at least 3 differences.**
A: (1) **Stateful vs stateless**: SGs track connections — return traffic for an allowed outbound is implicitly allowed. NACLs evaluate each packet — you must explicitly allow ephemeral return ports (32768–60999). (2) **Allow vs deny**: SGs are allow-only. NACLs support both allow AND deny rules, processed by rule number in order. (3) **Scope**: SGs attach to instances/ENIs. NACLs apply to subnets — affect everything in the subnet. (4) **Defaults**: default SG denies all inbound, allows all outbound. Default NACL allows everything. (5) **Reference syntax**: SGs can reference other SG IDs ("allow from this SG"). NACLs only take CIDR blocks.

**Q3: When would you use a NAT Gateway vs a NAT Instance vs an Internet Gateway?**
A: **Internet Gateway (IGW)**: required for any internet access from a VPC. Attached to the VPC. Public subnets have routes via IGW. **NAT Gateway**: managed AWS service that allows instances in private subnets to initiate outbound internet connections (for OS updates, API calls) while remaining unreachable from the internet. Highly available within an AZ, scales automatically. **NAT Instance**: a regular EC2 with `source/dest check` disabled and NAT software — older pattern, manual HA, cheaper for low traffic but operationally worse. Today: always pick NAT Gateway unless you have a very specific reason. For multi-AZ, deploy one NAT Gateway per AZ to avoid cross-AZ data charges and single-AZ failures.

---

## Day 21 (Sunday) — Weekly Test

### Part A — Multiple Choice (10 × 1 pt)
1. The TCP handshake is:
   a) SYN, ACK  b) SYN, SYN-ACK, ACK  c) SYN, ACK, FIN  d) HELLO, HI, READY
2. UDP is preferred for:
   a) File downloads  b) DNS queries  c) Database connections  d) SSH
3. `/16` has how many IPv4 addresses?
   a) 256  b) 1024  c) 65,536  d) 4,096
4. CNAME cannot exist:
   a) For subdomains  b) At the zone apex  c) With low TTL  d) For .com domains
5. HTTP 502 means:
   a) Gateway timed out  b) Upstream returned invalid response  c) Server overloaded  d) Auth required
6. Ed25519 vs RSA-2048 keys:
   a) RSA is more secure  b) Ed25519 is faster and considered secure  c) Ed25519 needs 4096 bits to be safe  d) Both are deprecated
7. `ProxyJump` in `~/.ssh/config` is used for:
   a) HTTP proxying  b) Tunneling through a bastion automatically  c) Skipping authentication  d) Load balancing SSH
8. AWS NACL is:
   a) Stateful, instance-level  b) Stateless, subnet-level  c) Stateful, subnet-level  d) Stateless, instance-level
9. ALB operates at:
   a) L3  b) L4  c) L7  d) L2
10. The `X-Forwarded-For` header contains:
    a) The user-agent  b) The original client IP behind a proxy  c) The next-hop IP  d) The session token

### Part B — Command Recall (10 × 1 pt)
1. Show the MX records for `gmail.com`
2. Trace DNS resolution from root for `example.org`
3. Generate an Ed25519 SSH key with comment "interview-prep"
4. Local-forward port 5432 on your laptop to `db-private:5432` via SSH host `bastion`
5. Find what process is listening on port 80, including PID
6. Send a POST request with JSON body to `https://httpbin.org/post` containing `{"k":"v"}`
7. Show response headers only for `https://example.com`
8. Capture 10 packets on port 443 on any interface
9. Set proper permissions on a new `~/.ssh` directory and `authorized_keys` file
10. Query DNS using Cloudflare's public resolver

### Part C — Scenario (3 × 5 pt)
1. **DNS cutover plan.** Your company is moving `api.company.com` to a new IP (new load balancer in a different region). Plan the cutover to minimize user-visible impact. Cover: TTL strategy, verification, rollback, and the safer alternative architecture that avoids DNS changes entirely.

2. **Intermittent 502s.** App returns 502 about 5% of the time. Latency on healthy requests is normal. Walk through your investigation in order: what layers to check, what logs/metrics to inspect, what commands to run, and at least 3 possible root causes.

3. **VPC design.** Given `10.50.0.0/16`, design subnets for a 2-AZ deployment with public/private/database tiers. Specify CIDR per subnet, AZ, and a one-line justification for the size of each.

---

### Self-grading rubric
Pass = 25/35.

---

## Week 3 Mini-Deliverable Checklist
- [ ] `notes/day-15-tcp-debugging.md`
- [ ] `notes/day-16-vpc-design.md`
- [ ] `notes/day-17-dns-cutover.md`
- [ ] `notes/day-18-502-debug.md`
- [ ] `notes/day-19-ssh-tunnel.md`
- [ ] `notes/day-20-path-routing.md`
- [ ] Sunday test ≥70%
- [ ] All pushed to GitHub

---

## Answer key

**Part A:** 1-b, 2-b, 3-c, 4-b, 5-b, 6-b, 7-b, 8-b, 9-c, 10-b

**Part B:**
1. `dig MX gmail.com`
2. `dig +trace example.org`
3. `ssh-keygen -t ed25519 -C "interview-prep"`
4. `ssh -L 5432:db-private:5432 bastion`
5. `sudo ss -tulnp | grep :80` (or `sudo lsof -i :80`)
6. `curl -X POST -H "Content-Type: application/json" -d '{"k":"v"}' https://httpbin.org/post`
7. `curl -I https://example.com`
8. `sudo tcpdump -i any -nn -c 10 port 443`
9. `chmod 700 ~/.ssh && chmod 600 ~/.ssh/authorized_keys`
10. `dig @1.1.1.1 example.com`

**Part C — model answers:**

*1. DNS cutover:*
T-7 days: lower record TTL to 60s. T-day: verify TTL is propagated (`dig` from multiple resolvers shows 60s). T-0: update record to new IP. Verify via `dig @1.1.1.1`, `dig @8.8.8.8`, `dig @9.9.9.9`. Keep old infra running for 24h. Rollback = update record back to old IP. Safer alternative: keep DNS pointed at a stable LB (e.g., Route 53 alias to an ALB), and swap target groups behind the LB — no DNS change required, no propagation wait, instant rollback.

*2. Intermittent 502:*
Layers (top-down): client → DNS → LB → backend pods/instances → DB/dependencies. Steps: (a) ALB access logs — filter for 502s, identify if they cluster on one target. (b) Backend logs around 502 timestamps — crashes? OOM? slow queries? (c) Target health metrics: are health checks flapping? (d) Resource metrics: CPU/memory pressure causing the backend to drop connections. (e) Network metrics: TCP retransmits, target group's TargetConnectionErrorCount. Likely causes: (1) backend container crashing under load (check restarts, OOMs), (2) keepalive mismatch between LB and backend (backend closes connection while LB has it pooled — set backend keepalive > LB idle timeout), (3) backend overwhelmed and dropping connections (raise capacity or scale out).

*3. VPC design `10.50.0.0/16` (~65K addrs):*
| Purpose | CIDR | AZ | Type | Size justification |
|---|---|---|---|---|
| Public-a | 10.50.0.0/24 | us-east-1a | Public | NAT GW + ALB, /24 is overkill but conventional |
| Public-b | 10.50.1.0/24 | us-east-1b | Public | Same |
| App-private-a | 10.50.16.0/20 | us-east-1a | Private | Largest — pods/EC2 scale; /20 = 4K IPs |
| App-private-b | 10.50.32.0/20 | us-east-1b | Private | Same |
| DB-private-a | 10.50.48.0/24 | us-east-1a | Private | RDS Multi-AZ, only DB instances — /24 plenty |
| DB-private-b | 10.50.49.0/24 | us-east-1b | Private | Same |
Total used: 10.50.0–49.x. Reserves ~80% of the /16 for growth.
