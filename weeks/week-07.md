# Week 7 — Docker (Days 43–49)

---

## Day 43 — Containers vs VMs, Docker architecture

### Topics
- **Container** = isolated process(es) on a shared kernel, using Linux primitives: **namespaces** (PID, NET, MNT, UTS, IPC, USER — isolate what the process sees) + **cgroups** (limit CPU, memory, I/O) + a layered filesystem (overlayfs)
- **VM** = full guest OS with its own kernel, running on a hypervisor (KVM, ESXi, Hyper-V). Much heavier.
- Container is NOT "lightweight VM" technically — it's "a process tree with a different view of the system"
- Docker architecture: **CLI (`docker`)** talks to **Docker daemon (`dockerd`)** over a socket. dockerd talks to **containerd** (CRI), which uses **runc** to actually start containers. The runc/containerd/CRI standardization is the **OCI** (Open Container Initiative).
- Image = stack of read-only layers + metadata. Container = image + a thin writable layer + runtime config.
- Alternatives to Docker: Podman (daemonless, root-free), nerdctl (containerd CLI), Buildah (image building only). They all read/write OCI images interchangeably.

### Practice
1. Install Docker Desktop (Windows: includes WSL2 backend). Verify: `docker version`, `docker info`
2. `docker run hello-world` — pulls image, runs container, prints message, exits
3. `docker run -it ubuntu bash` — interactive shell inside a container. Inside: `ps aux` (only your shell visible!), `whoami` (root), `ls /` (Ubuntu filesystem), `exit`
4. `docker ps` (running), `docker ps -a` (all, including exited)
5. `docker images` — local images
6. `docker rm <id>` to remove containers, `docker rmi <id>` to remove images
7. Look at namespaces from outside: `ps aux | grep dockerd`, and from inside a container `cat /proc/self/status | grep Cgroup`

### Real-time task
> **Scenario:** A teammate asks "why is Docker on Mac/Windows so much slower than on Linux servers?"
> **Do:** Write `notes/day-43-docker-architecture.md` explaining: on Linux, Docker uses the host kernel directly — containers are just processes. On Mac/Windows, there's no Linux kernel — Docker Desktop runs a small Linux VM (LinuxKit/HyperKit/WSL2) and the daemon runs inside that VM. So on Mac/Windows, "Docker" is really "VM + Docker in the VM" — the overhead is the VM. Mention WSL2 helps a lot on Windows vs the older Hyper-V backend. Frame it as a question that sounds basic but reveals real understanding of how containers actually work.

### Interview Q&A
**Q1: What's the difference between a container and a VM?**
A: A VM runs a full guest OS with its own kernel on top of a hypervisor — isolated at the hardware level, heavy (GB-scale, slow to boot). A container is a process (or process tree) running on the host kernel, isolated by Linux namespaces (so it sees only its own filesystem, network, processes) and limited by cgroups (CPU/memory caps). Containers share the kernel, so they're lightweight (MB-scale, sub-second start), but the isolation is weaker — a kernel exploit could break out. Use VMs when you need different OSes or hard security boundaries; containers when you want speed and density.

**Q2: What's OCI and why does it matter?**
A: OCI (Open Container Initiative) is the standards body that defines container image format, runtime spec, and distribution spec. It exists because early on, Docker was the de facto standard and everything was tied to it. OCI standardized things so today Docker, Podman, containerd, and CRI-O can all produce and consume the same images, and Kubernetes can run any OCI runtime via the CRI (Container Runtime Interface). Practical impact: a "Docker image" is really an OCI image; you can push to any registry and pull with any tool.

**Q3: Can you describe what happens when you run `docker run nginx`?**
A: (1) `docker` CLI sends an HTTP request to the docker daemon. (2) Daemon checks if `nginx:latest` image is local; if not, pulls from Docker Hub (or configured registry). (3) Daemon creates a new container: writable layer on top of nginx's image layers; sets up network namespace (bridge by default), mounts the union filesystem, applies cgroups for resource limits. (4) Daemon hands off to containerd, which calls runc to actually start the process (`nginx`) inside the configured namespaces. (5) The container's PID 1 is the nginx master process; when it exits, the container exits. (6) Logs go to the configured logging driver (default json-file).

---

## Day 44 — Working with images and containers

### Topics
- **Lifecycle**: pull → create → start → (pause/unpause/restart) → stop → remove
- Common flags for `docker run`:
  - `-d` detach (run in background)
  - `--name` give it a name (else random like "nice_pasteur")
  - `-p HOST:CONTAINER` publish a port (`-p 8080:80` maps host 8080 → container 80)
  - `-e KEY=VAL` env var (`-e DB_HOST=mydb`)
  - `-v /host/path:/container/path` bind mount (or `-v volname:/container/path` for named volume)
  - `--rm` auto-remove container when it exits (good for one-shots)
  - `--restart unless-stopped` restart policy
  - `--network` attach to a specific network
- `docker exec -it <container> bash` — get a shell INSIDE a running container (useful for debugging)
- `docker logs <container>`, `docker logs -f <container>` (follow)
- `docker inspect <container>` — full JSON metadata (IP, mounts, env, config)
- `docker stats` — live CPU/mem/net of running containers
- `docker stop` sends SIGTERM, waits 10s, then SIGKILL. `docker kill` is immediate SIGKILL. `docker stop -t 60` gives 60s grace.

### Practice
1. `docker run -d --name web -p 8080:80 nginx`. Visit http://localhost:8080.
2. `docker logs web`. Refresh the page, `docker logs -f web` to watch.
3. `docker exec -it web bash`. Inside: `cat /etc/nginx/nginx.conf | head -20`, exit.
4. Run a redis: `docker run -d --name cache -p 6379:6379 redis:7-alpine`. Connect with `docker exec -it cache redis-cli`. Run `SET foo bar` then `GET foo`.
5. Run mysql with env vars: `docker run -d --name db -e MYSQL_ROOT_PASSWORD=secret -e MYSQL_DATABASE=app -p 3306:3306 mysql:8`. Wait 30s, `docker logs db | tail`. Connect: `docker exec -it db mysql -uroot -psecret`.
6. `docker stats` — see resource use
7. Clean up: `docker stop web cache db && docker rm web cache db`

### Real-time task
> **Scenario:** Your team needs a local PostgreSQL for development with persistent data, exposed only to localhost, with a specific version pinned, auto-restart on host reboot.
> **Do:** Write the single `docker run` command in `notes/day-44-dev-postgres.md`. Requirements: image `postgres:15.6-alpine` (specific version, small base), volume `pg-dev-data` for `/var/lib/postgresql/data`, port `127.0.0.1:5432:5432` (loopback only, not exposed to LAN), env vars for DB/user/pass, `--restart unless-stopped`. Explain each flag. Show the alternative as a `docker-compose.yml` (you'll formalize compose tomorrow).

### Interview Q&A
**Q1: What's the difference between an image and a container?**
A: An **image** is a passive, layered, read-only template — like a class in OOP. It's just files on disk + JSON metadata. A **container** is a running (or stopped) instance of an image — like an object. The container adds a thin writable layer on top of the image's read-only layers, plus runtime state (PID, network config, mounts). One image can produce many containers. Stopping a container doesn't delete it; removing it does.

**Q2: A container exits immediately after `docker run` and I can't figure out why. How do you debug?**
A: (1) `docker ps -a` to confirm it exited; note exit code (`Exited (N)`). (2) `docker logs <name>` for stdout/stderr — most apps log the reason. (3) Try `docker run -it <image> /bin/sh` to get a shell BEFORE the default CMD runs — explore the image, run the CMD manually. (4) `docker inspect <id>` shows the actual CMD/ENTRYPOINT being run — might be wrong. (5) Common causes: app crashes immediately due to bad config; the image's CMD is a foreground process that exits (e.g., a script that does its work and exits); missing env var; PID 1 problem (`tini` not used and `/bin/sh -c` swallows signals).

**Q3: How would you give a container a memory limit of 256MB and a max of 0.5 CPUs?**
A: `docker run --memory=256m --cpus=0.5 ...`. Under the hood this sets cgroup limits. If the container exceeds memory, the Linux OOM killer terminates a process inside it (usually PID 1, ending the container — exit code 137). CPU limit is soft (CFS scheduling) — it doesn't kill; it throttles. Always set memory limits in production; without them, a runaway container can OOM-kill other things on the host. In Kubernetes the equivalent is `resources.limits.memory` and `resources.limits.cpu`.

---

## Day 45 — Dockerfile

### Topics
- **Dockerfile** = recipe to build an image. Each instruction creates a new layer.
- Common instructions:
  - `FROM image:tag` — base image. Always pin a version (not `:latest`).
  - `WORKDIR /app` — sets working dir, creates if missing
  - `COPY src dest` — copy from build context. Prefer over `ADD` (which has magic — tar extraction, URL fetching — surprising)
  - `RUN cmd` — execute during build. Each `RUN` = a new layer. Combine related steps with `&&` and clean up (`apt-get clean`) in the same RUN.
  - `ENV KEY=VAL` — environment variable
  - `ARG name` — build-time arg, available only during build (not runtime)
  - `EXPOSE 80` — documents the port (does NOT publish — that's `docker run -p`)
  - `USER appuser` — switch to non-root (best practice for security)
  - `CMD ["executable", "param"]` — default command when container starts (overridable with `docker run image newcmd`)
  - `ENTRYPOINT ["executable"]` — like CMD but harder to override; combined with CMD as args
  - `HEALTHCHECK CMD curl -f http://localhost/ || exit 1` — periodic health probe
- **Layer caching**: each instruction's result is cached. If you change line 5, lines 1-4 still use cache, 5+ re-run. Order strategically: put rarely-changing stuff (apt-get install) before frequently-changing stuff (COPY ./src).
- **Multi-stage builds**: multiple `FROM` blocks. Copy artifacts from one stage to another. Final image is small (only the last stage's contents).
- `.dockerignore`: like `.gitignore` for build context. Critical for performance — without it, your `.git/`, `node_modules/`, build artifacts all get copied to the daemon.

### Practice
1. Create a tiny Flask app `app.py`:
   ```python
   from flask import Flask
   app = Flask(__name__)
   @app.route("/")
   def hello(): return "Hello from container\n"
   if __name__ == "__main__":
       app.run(host="0.0.0.0", port=8080)
   ```
   And `requirements.txt` with `Flask==3.0.0`
2. Write `Dockerfile`:
   ```dockerfile
   FROM python:3.12-slim
   WORKDIR /app
   COPY requirements.txt .
   RUN pip install --no-cache-dir -r requirements.txt
   COPY app.py .
   EXPOSE 8080
   USER 1000
   CMD ["python", "app.py"]
   ```
3. Add `.dockerignore` containing `__pycache__`, `*.pyc`, `.git/`
4. `docker build -t myapp:0.1 .` Observe layer-by-layer build output
5. Run: `docker run -d -p 8080:8080 --name myapp myapp:0.1`. Visit http://localhost:8080.
6. Now multi-stage with a Go example (small final image):
   ```dockerfile
   FROM golang:1.22-alpine AS build
   WORKDIR /src
   COPY . .
   RUN go build -o app

   FROM gcr.io/distroless/static
   COPY --from=build /src/app /app
   ENTRYPOINT ["/app"]
   ```
   Notice: final image has NO shell, NO package manager, NO bash — just the binary.

### Real-time task
> **Scenario:** Your team's Dockerfile produces 1.2GB images for a small Python app. Slow to push, slow to pull, more attack surface. Slim it.
> **Do:** Write `notes/day-45-image-slimming.md` covering the techniques: (1) base image — `python:3.12-slim` (~150MB) or `-alpine` (~50MB but musl issues) vs full `python:3.12` (~1GB); (2) multi-stage build separating build deps from runtime; (3) `--no-cache-dir` for pip and `apt-get clean && rm -rf /var/lib/apt/lists/*` for apt; (4) combine RUN steps to avoid storing intermediate state across layers; (5) `.dockerignore` to keep `.git`, tests, etc. out of the build context; (6) distroless or scratch for compiled languages. Show before/after sizes for a sample app.

### Interview Q&A
**Q1: `CMD` vs `ENTRYPOINT` — when use which?**
A: Both define what runs when the container starts. **`CMD`** is the default command **AND** can be fully overridden by `docker run image othercmd`. **`ENTRYPOINT`** sets the executable; `docker run image arg1 arg2` passes args to it. Common pattern: `ENTRYPOINT ["python", "app.py"]` + `CMD ["--debug"]` → default args are `--debug`, but `docker run image --release` would pass `--release` instead. Use ENTRYPOINT when the image is "an app" (e.g., a CLI tool). Use just CMD when the image is "a runtime" (e.g., a generic Python image).

**Q2: How does Docker layer caching work and how do you optimize for it?**
A: Each Dockerfile instruction creates a layer. Docker caches each layer by its instruction + the previous layer's hash + the files involved (for COPY/ADD, the file checksums). On rebuild, if everything matches the cached layer, it reuses; otherwise, that layer and ALL subsequent layers are rebuilt. Optimization: order instructions from least-changing to most-changing. For Node/Python apps, the pattern is: `COPY package.json` → `RUN install` → `COPY src/`. So when you edit source code, `install` is cached, only the COPY src and after re-run. Without this order, every code change re-installs deps from scratch.

**Q3: Why is `:latest` considered an anti-pattern in production?**
A: `:latest` means "the most recently pushed image with that tag" — which is mutable. Your deployment from yesterday and today may pull different images even though "the manifest" says `image:latest`. Effects: (1) Deploys are non-reproducible — same code on prod might run different image. (2) Rollback is impossible because you don't know what version was running. (3) Security scanning lags reality — you scanned `myapp:latest` two days ago; today it's different. Always use immutable tags: semantic version (`myapp:1.4.2`), git SHA (`myapp:a3b2c1d`), or build number. Pull `:latest` only in dev/local for convenience.

---

## Day 46 — Image registries

### Topics
- **Docker Hub** — default public registry. Free for public images, limits on pulls for unauthenticated users (rate limits).
- **AWS ECR** (Elastic Container Registry) — private (or public via ECR Public Gallery), tightly integrated with IAM
- **GitHub Container Registry (GHCR)** — `ghcr.io/owner/image:tag`, free for public, integrates with GitHub Actions
- **Self-hosted**: Harbor (open source, comprehensive), Sonatype Nexus, JFrog Artifactory
- Image naming: `[registry/]namespace/image:tag[@digest]`. Default registry is Docker Hub. Default tag is `latest`. Digest is content-addressable (immutable).
  - `nginx` = `docker.io/library/nginx:latest`
  - `ghcr.io/myorg/myapp:1.2.3` = full form
  - `@sha256:abc...` = pin to exact image
- `docker login <registry>` to authenticate. Stores creds in `~/.docker/config.json` (or in a credential helper).
- Pulling: `docker pull image`. Push: `docker push image`. You must `docker tag` to the registry path first.
- Image scanning: tools like **Trivy** (free, fast), Snyk, Docker Scout. Scan for known CVEs in OS packages and language libs.
- Signing/verification: **cosign** (Sigstore). Sign images so consumers can verify they came from you. Adoption growing.

### Practice
1. Create a Docker Hub account if needed
2. `docker login` — enter creds
3. Tag your image: `docker tag myapp:0.1 <yourhub>/myapp:0.1`
4. `docker push <yourhub>/myapp:0.1`
5. From another machine (or `docker rmi` then `docker pull`), pull it back
6. Inspect manifest: `docker manifest inspect <yourhub>/myapp:0.1`
7. Pull by digest: `docker pull <yourhub>/myapp@sha256:...` (immutable)
8. Install Trivy: see aquasecurity.github.io/trivy. Scan: `trivy image myapp:0.1`. Look at the CVEs reported. Try `trivy image --severity HIGH,CRITICAL myapp:0.1` to filter.

### Real-time task
> **Scenario:** Your team's CI just hit Docker Hub's pull rate limit (100 pulls / 6h for anonymous users). Builds are failing. You need a fast fix and a long-term solution.
> **Do:** Write `notes/day-46-docker-rate-limit.md` covering: short term — authenticate `docker login` with a Docker Hub account in CI (gets 200/6h). Medium — pull through ECR Pull-Through Cache or set up a mirror with Harbor. Long term — migrate base images to ECR or GHCR (no rate limits). Mention: every CI build that does `FROM ubuntu:22.04` (anonymous pull) counts. Adding `--cache-from` and using BuildKit's registry cache also reduces pulls.

### Interview Q&A
**Q1: Why prefer pinning by digest vs by tag?**
A: Tags are mutable — `myapp:1.2.3` can be re-pushed to point to a different image (accidentally or maliciously). Digests are immutable content addresses — `myapp@sha256:abc...` is THIS exact image, byte-for-byte. For production, digest pinning gives: (1) reproducible deploys, (2) tamper detection (if someone re-pushes the tag, your deploy still gets the old digest), (3) clear audit trail. Many GitOps systems (Flux, Argo) support both — they resolve tag → digest at sync time.

**Q2: How do you give EKS pods access to pull from a private ECR repo?**
A: Best practice: **IRSA** (IAM Roles for Service Accounts). Create an IAM role with `AmazonEC2ContainerRegistryReadOnly` policy, configure trust to allow the pod's K8s ServiceAccount to assume it (via OIDC provider configured for the cluster). Pods using that SA get temporary ECR creds via IMDS-like mechanism. Pre-IRSA pattern: attach the policy to the node IAM role — works but every pod on the node gets the perms (less secure). For non-EKS K8s: use `imagePullSecrets` with creds for the registry.

**Q3: An image was just published with a critical CVE. Your prod is running an older version of the same image. Are you safe?**
A: Not necessarily. The CVE might exist in the older version too — the publisher just discovered it. Check the CVE's affected versions. Steps: (1) Scan your running images with Trivy/Grype to see what CVEs they have. (2) Compare the CVE's affected version list with your running version. (3) If you're affected, plan a rebuild + redeploy. (4) Set up automated scanning in CI so future builds are checked. (5) Consider ECR's image scanning + EventBridge to notify on new CVEs in deployed images. The lesson: image age isn't a proxy for security; you need active scanning.

---

## Day 47 — Volumes & networks

### Topics
**Volumes / storage:**
- **Bind mount**: `-v /host/path:/container/path` — host path mounted into container. Tightly coupled, OS-specific paths, useful in dev (mount your code into the container).
- **Named volume**: `-v myvol:/data` — Docker-managed storage (under `/var/lib/docker/volumes/`). Survives container removal. Use for state: databases, persistent app data.
- **tmpfs**: `--tmpfs /tmp` — in-memory only, never hits disk. Use for secrets at runtime or scratch.
- `docker volume create/ls/rm/prune`

**Networks:**
- **bridge** (default) — virtual bridge `docker0`. Containers get IPs in `172.17.0.0/16` by default. Cross-container by IP only on the default bridge; user-defined bridges add DNS-based discovery.
- **host** — container shares host network stack. No isolation. Use for performance or special networking needs (RFC1918-free deployments).
- **none** — no network. Truly isolated.
- **overlay** — multi-host (Docker Swarm). For Kubernetes, ignore — K8s uses its own CNI plugins.
- **macvlan** — container gets a MAC address on the LAN. Niche.
- Create user-defined network: `docker network create app-net`. Then `docker run --network app-net ...` — containers on the same custom network can address each other by **container name** (DNS).

### Practice
1. Named volume:
   ```
   docker volume create pgdata
   docker run -d --name db -v pgdata:/var/lib/postgresql/data -e POSTGRES_PASSWORD=s postgres:15
   docker exec -it db psql -U postgres -c "CREATE TABLE t (x int);"
   docker rm -f db
   docker run -d --name db2 -v pgdata:/var/lib/postgresql/data -e POSTGRES_PASSWORD=s postgres:15
   docker exec -it db2 psql -U postgres -c "SELECT * FROM t;"   # data survived
   ```
2. Bind mount for dev: `docker run -v $(pwd):/app -w /app python:3.12 python app.py` — your local code runs inside the container without rebuilding
3. User-defined network for cross-container DNS:
   ```
   docker network create app-net
   docker run -d --name redis --network app-net redis:7-alpine
   docker run -it --rm --network app-net redis:7-alpine redis-cli -h redis ping   # "PONG"
   ```
   Note: the second container reaches `redis` by NAME, not IP. Custom networks give you DNS.
4. Compare: try the same with `--network bridge` (default) — DNS doesn't work; must use IP.

### Real-time task
> **Scenario:** Dev complains "I edited the code but the change isn't reflecting in the running container." They built and ran with `docker run myapp`.
> **Do:** Diagnose in `notes/day-47-dev-bind-mounts.md`: their image baked the code in at build time, so editing source files locally doesn't affect the running container. Two fixes: (1) rebuild image after every change (slow), (2) for dev, use a bind mount — `docker run -v $(pwd):/app myapp` so the container reads source from the host live. Cover the pitfalls: file permission mismatch (host UID vs container UID), `node_modules` issues with anonymous volume tricks, Windows path translation. Show the production-ready answer: separate Dockerfile or build target for dev vs prod.

### Interview Q&A
**Q1: Bind mount vs named volume — when use which?**
A: **Bind mount**: when you need a specific path on the host (config files, source code for dev, host log directory). Pros: easy to inspect from host. Cons: tightly coupled to host filesystem layout; not portable across hosts. **Named volume**: when you need persistent storage that's container-app-centric, not host-path-centric. Pros: Docker manages it, portable, drivers support remote storage. Cons: harder to inspect (need to find `/var/lib/docker/volumes/...` or `docker run --rm -v vol:/x alpine ls /x`). Rule: bind mounts for dev convenience, named volumes for production state.

**Q2: How do containers on a user-defined network find each other?**
A: Docker runs an embedded DNS server (127.0.0.11) on user-defined networks. When you `--network app-net --name redis`, the container is registered with name "redis" in the DNS for that network. Any other container on the same network resolves `redis` to its current IP — even after restarts that change the IP. On the default bridge network, this DNS-based discovery does NOT work — you'd need `--link` (legacy) or use IPs. This is why even single-host setups should use a custom network for compose-like service discovery.

**Q3: What's a "data container" pattern, and why don't we use it anymore?**
A: Old pattern (pre-named-volumes): create a stopped container whose only purpose was to own a volume, and `--volumes-from` it onto other containers. Pre-named-volumes, this was the only way to share volumes without bind mounts. Today: named volumes do the same thing cleanly — `docker volume create x` then `-v x:/path` on any container. Data containers were a workaround that became unnecessary in Docker 1.9+ (2015). Modern Docker tutorials still mention it; treat as historical knowledge.

---

## Day 48 — docker-compose

### Topics
- **Compose** = define and run multi-container apps via YAML. Single command brings up everything: app, DB, cache, message broker.
- `docker-compose.yml` (or `compose.yaml` in v2 — both work)
- Key sections: `services`, `volumes`, `networks`, `secrets`, `configs`
- Service config: `image` or `build`, `ports`, `environment`, `volumes`, `depends_on`, `restart`, `command`, `healthcheck`
- Commands: `docker compose up -d` (start), `docker compose down` (stop + remove containers, networks), `docker compose down -v` (also remove volumes — DESTRUCTIVE), `docker compose logs -f [svc]`, `docker compose exec svc bash`, `docker compose ps`
- `depends_on` with `condition: service_healthy` waits for the dependency's healthcheck to pass before starting (otherwise just waits for "started").
- Profiles: tag services into profiles so you can selectively bring up subsets: `docker compose --profile dev up`
- Environment files: `env_file: .env` or shell `${VAR}` interpolation in compose YAML.

### Practice
1. Write `docker-compose.yml` for a 3-tier dev stack:
   ```yaml
   services:
     web:
       build: .
       ports: ["8080:8080"]
       environment:
         DATABASE_URL: postgres://app:s3cret@db:5432/appdb
         REDIS_URL: redis://cache:6379
       depends_on:
         db:
           condition: service_healthy
         cache:
           condition: service_started
       restart: unless-stopped

     db:
       image: postgres:15-alpine
       environment:
         POSTGRES_DB: appdb
         POSTGRES_USER: app
         POSTGRES_PASSWORD: s3cret
       volumes:
         - pgdata:/var/lib/postgresql/data
       healthcheck:
         test: ["CMD-SHELL", "pg_isready -U app -d appdb"]
         interval: 5s
         timeout: 5s
         retries: 5

     cache:
       image: redis:7-alpine

   volumes:
     pgdata:
   ```
2. `docker compose up -d`. Verify with `docker compose ps`. All healthy?
3. `docker compose logs -f web` — see your app
4. `docker compose exec db psql -U app -d appdb -c '\dt'`
5. `docker compose down` — note volumes persist
6. `docker compose up -d` again — data is still there
7. `docker compose down -v` — fully wipe

### Real-time task
> **Scenario:** Your team's local dev setup currently requires running 5 separate commands: start postgres, start redis, start app, set up env vars, run migrations. New hires take a day to get unstuck. Replace it with a single `docker compose up` flow.
> **Do:** Write a production-style `docker-compose.yml` + README in `notes/day-48-dev-stack/`. Include: healthchecks on every service, a `migrate` service with profile `init` that runs DB migrations and exits, env-file separation (`.env.example` committed, `.env` gitignored), Makefile shortcuts (`make up`, `make logs`, `make psql`). Frame the commit message: "improve local dev onboarding from ~1 hour to <5 minutes."

### Interview Q&A
**Q1: What's the difference between `docker run` and `docker compose up`?**
A: `docker run` starts one container with the flags you give on the command line. `docker compose up` reads a YAML file describing potentially many services + networks + volumes, and brings them all up together with their interconnections defined. Compose is essentially a higher-level layer that issues many `docker run`/`docker network create`/`docker volume create` calls based on the YAML. For a single container, `docker run` is fine. For an app stack, compose.

**Q2: Is docker-compose suitable for production?**
A: For very small deployments on a single host, yes — many small teams run compose on a single VM for years. Limitations vs Kubernetes: (1) no built-in HA across hosts (compose is single-host), (2) limited orchestration (no rolling updates, no auto-scale, no self-healing of node failures), (3) no real service mesh, (4) no built-in secret management (compose secrets exist but limited). For production at scale, K8s (or ECS) is the next step. Docker Swarm exists between compose and K8s but is largely abandoned. Bottom line: compose for dev / small prod, K8s for scale.

**Q3: In a compose file, what does `depends_on` actually do?**
A: By default, `depends_on: [db]` makes Docker start `db` BEFORE `web` — but only at the container-start level. It does NOT wait for the DB to be ready to accept connections. So `web` may start before `db` is listening, and crash. The modern fix: `depends_on: { db: { condition: service_healthy } }` + a `healthcheck` on `db`. Compose then waits for the healthcheck to pass before starting `web`. Without that, you need app-level retry logic.

---

## Day 49 — Project 3: Dockerized app + Sunday mini-test

### Project goal
Take a small web app, write a production-quality multi-stage Dockerfile, set up docker-compose for local dev, publish a versioned image to Docker Hub. **This is Project 3.**

### Project spec
- App: anything small — Python/Flask, Node/Express, Go/HTTP. Picks: a URL shortener, a paste service, a tiny notes API.
- Multi-stage Dockerfile: builder + runtime stages
- Runtime stage: minimal base image (slim/alpine/distroless), non-root user, healthcheck
- docker-compose.yml for local dev: app + database + (optional) cache, with healthchecks and depends_on
- README: architecture diagram, how to run locally, how to build/push, env var documentation
- `.dockerignore` properly configured
- Semantic version tag (`1.0.0`, not `latest`) pushed to Docker Hub
- A simple `Makefile` with: `build`, `run`, `test`, `push`

### Practice — Project 3 build
1. Create repo `dockerized-app` on GitHub
2. Build the app (steal an example from Flask/Express docs if needed — don't get stuck building business logic)
3. Multi-stage Dockerfile:
   ```dockerfile
   # Stage 1: builder
   FROM python:3.12-slim AS builder
   WORKDIR /app
   COPY requirements.txt .
   RUN pip install --user --no-cache-dir -r requirements.txt

   # Stage 2: runtime
   FROM python:3.12-slim
   RUN useradd -m -u 1000 appuser
   WORKDIR /app
   COPY --from=builder /root/.local /home/appuser/.local
   ENV PATH=/home/appuser/.local/bin:$PATH
   COPY . .
   USER appuser
   EXPOSE 8080
   HEALTHCHECK --interval=30s --timeout=3s CMD curl -f http://localhost:8080/healthz || exit 1
   CMD ["python", "app.py"]
   ```
4. `docker build -t youruser/dockerized-app:1.0.0 .`
5. Scan with Trivy: `trivy image --severity HIGH,CRITICAL youruser/dockerized-app:1.0.0`. Fix what you can.
6. docker-compose.yml for local dev with DB
7. Push: `docker push youruser/dockerized-app:1.0.0`
8. README with screenshots
9. Tag GitHub release `v1.0.0`

### Sunday mini-test (15 min)

#### Quick questions (10 × 1 pt)
1. What Linux primitives provide container isolation?
2. Difference between an image and a container?
3. CMD vs ENTRYPOINT?
4. Why use `:tag` or `:digest` instead of `:latest` in prod?
5. What does `--no-cache-dir` do in a `pip install`?
6. Bind mount vs named volume?
7. How do containers on a user-defined network find each other?
8. What's a multi-stage Dockerfile and why use it?
9. What does `EXPOSE 80` do in a Dockerfile?
10. How would you give a container a 512MB memory cap?

#### Self-grading
Pass = 7/10.

---

## Week 7 / Project 3 Deliverable Checklist
- [ ] `notes/day-43-docker-architecture.md`
- [ ] `notes/day-44-dev-postgres.md`
- [ ] `notes/day-45-image-slimming.md`
- [ ] `notes/day-46-docker-rate-limit.md`
- [ ] `notes/day-47-dev-bind-mounts.md`
- [ ] `notes/day-48-dev-stack/` (compose + README + Makefile)
- [ ] **Project 3** repo `dockerized-app` with multi-stage Dockerfile, compose, README, image on Docker Hub
- [ ] Sunday mini-test ≥7/10

---

## Answer key
1. Namespaces (PID, NET, MNT, UTS, IPC, USER) for isolation + cgroups for resource limits + overlayfs for layered filesystem.
2. Image = read-only template (files + metadata). Container = a running (or stopped) instance with a writable layer + runtime state.
3. CMD = default command, fully overridable. ENTRYPOINT = the executable, args from CMD or run-time appended. Use ENTRYPOINT when image is "an app"; CMD alone when image is "a runtime."
4. `:latest` is mutable — deploys become non-reproducible, rollback ambiguous, scanning lags. Pin to immutable tags (semver, git SHA, or digest).
5. Prevents pip from caching the downloaded wheels — smaller image layer.
6. Bind mount = host path mapped in (dev workflow, config). Named volume = Docker-managed storage (production state, DBs).
7. Embedded Docker DNS on 127.0.0.11 resolves container names to current IPs (only on user-defined networks, not default bridge).
8. Multiple FROM stages, copy artifacts from earlier to later. Final image only contains the last stage — small + secure (no build tools, no source).
9. Documents the port. Does NOT publish — you still need `-p` on `docker run`. Used by some tools (compose, K8s) as a hint.
10. `docker run --memory=512m ...` (sets cgroup memory limit; container OOM-killed if exceeded).
