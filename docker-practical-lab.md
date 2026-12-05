# Docker Practical Lab — Commands, Outputs & Theory

A hands-on workbook covering all **12 modules** of `docker_interview_guide` with **Theory + Commands + Actual Outputs**.

## Roadmap

| # | Module | Status |
|---|---|---|
| 01 | Docker Fundamentals | ✅ Done |
| 02 | Docker Architecture | ✅ Done |
| 03 | Docker Images | ✅ Done |
| 04 | Docker Containers | ✅ Done |
| 05 | Dockerfile | ✅ Done |
| 06 | Docker Storage | ✅ Done |
| 07 | Docker Networking | ✅ Done |
| 08 | Docker Compose | ✅ Done |
| 09 | Registry & Distribution | ✅ Done |
| 10 | Docker Security | ✅ Done |
| 11 | Troubleshooting & Production | ✅ Done |
| 12 | Interview Questions & Labs | 🔄 Current |

---

## Module 01: Docker Fundamentals

### Theory — Key Takeaways
- **Docker:** Platform and toolset to package, ship, and run applications in containers.
- **Image:** Read-only, layered template (runtime, libraries, OS packages, env vars, startup command). One image can create many containers.
- **Container:** Running (or stopped) instance of an image with its own **writable layer** on top of the image's read-only layers, sharing the **host Linux kernel** (on Windows, Docker Desktop runs a lightweight Linux VM via WSL 2).
- **Container vs VM:** Containers share the host kernel and isolate processes (fast, lightweight); VMs virtualize hardware and run a full guest OS + kernel.
- **Lifecycle:** `docker rm` deletes the container's writable layer, **not** the image.

### Flag & Concept Reference (from Q&A)

| Flag / Term | Meaning |
|---|---|
| `-d` (`--detach`) | **Detached (background) mode** — runs the container in the background, prints its full **64-char Container ID** (`docker ps` shows the first **12 chars**), and gives your terminal prompt back. **Without `-d` (attached/foreground mode)**, your terminal locks onto live logs until `Ctrl+C` (which stops the container). Use `docker logs -f <name>` to watch logs later (`Ctrl+C` leaves the container running). |
| `-p HOST:CONTAINER` | **Port publishing** — e.g. `-p 8081:80` forwards `localhost:8081` on Windows to port `80` inside the container. |
| `docker ps` | **Process Status** — lists **only currently running** containers. |
| `docker ps -a` | Lists **all** containers (`--all`), both running (`Up`) and stopped (`Exited`). |
| `docker exec <c> sh -c "..."` | Runs a command inside a running container. `sh` starts the container's shell, and `-c` tells `sh` to execute the command string (so `>` writes inside the container, not on Windows). |
| `U` in `docker images` | **In Use** — at least one container (even stopped, like `sonarqube`) still references that image. |

---

### Step 1.1 — Verify Docker CLI & Engine

**Commands:**
```powershell
docker --version
docker info --format "{{.ServerVersion}} | OS: {{.OperatingSystem}} | Arch: {{.Architecture}}"
```

**Output:**
```text
Docker version 29.7.2, build a7dcaa6
29.7.2 | OS: Docker Desktop (containerized) | Arch: x86_64
```
> *Note:* Before Docker Desktop starts, the CLI fails with `open //./pipe/dockerDesktopLinuxEngine: The system cannot find the file specified.`

---

### Step 1.2 — Pull an Image & Inspect Local Images
> `docker pull` downloads read-only image layers from Docker Hub; `docker images` lists cached local images.

**Commands:**
```powershell
docker pull nginx:alpine
docker images nginx
```

**Output:**
```text
alpine: Pulling from library/nginx
e5f8fe67c1e1: Pull complete
fbbe454312b9: Pull complete
881fc932939e: Pull complete
96001c9779a1: Pull complete
272cbe758287: Pull complete
e9820988621b: Pull complete
3623869d224d: Pull complete
85b05bfd25bc: Pull complete
3872ed807ade: Download complete
d970fb760bb2: Download complete
Digest: sha256:7fc0fb4af7bf006aeb31aea88069976060f8f0a0a86b667126742cc17f4e31ae
Status: Downloaded newer image for nginx:alpine
docker.io/library/nginx:alpine

                                                                                            i Info →   U  In Use
IMAGE          ID             DISK USAGE   CONTENT SIZE   EXTRA
nginx:alpine   7fc0fb4af7bf        103MB         29.7MB
```

---

### Step 1.3 — Run Two Containers From One Image
> One read-only image can create multiple independent containers, each with its own name, port mapping, and writable layer.

**Commands:**
```powershell
docker run -d --name web-1 -p 8081:80 nginx:alpine
docker run -d --name web-2 -p 8082:80 nginx:alpine
docker ps
```

**Output:**
```text
5f19c38f859ae5dabdeee410cc34579109c809446f1cd567536bda077dc2b50c
92364c806e57ac347db8df20ee2d23a5c4b86f165e3b034d48cc502714184b9b

CONTAINER ID   IMAGE          COMMAND                  CREATED          STATUS          PORTS                                     NAMES
92364c806e57   nginx:alpine   "/docker-entrypoint.…"   14 seconds ago   Up 13 seconds   0.0.0.0:8082->80/tcp, [::]:8082->80/tcp   web-2
5f19c38f859a   nginx:alpine   "/docker-entrypoint.…"   40 seconds ago   Up 39 seconds   0.0.0.0:8081->80/tcp, [::]:8081->80/tcp   web-1
```

---

### Step 1.4 — Prove Writable-Layer Isolation
> Writing inside `web-1` modifies only `web-1`'s writable layer; `web-2` and `nginx:alpine` stay untouched.

**Commands:**
```powershell
docker exec web-1 sh -c "echo 'Hello from web-1' > /usr/share/nginx/html/index.html"
curl.exe -s http://localhost:8081
curl.exe -s http://localhost:8082
```

**Output:**
```text
# http://localhost:8081
Hello from web-1

# http://localhost:8082
<!DOCTYPE html>
<html>
<head>
<title>Welcome to nginx!</title>
<style>
html { color-scheme: light dark; }
body { width: 35em; margin: 0 auto;
font-family: Tahoma, Verdana, Arial, sans-serif; }
</style>
</head>
<body>
<h1>Welcome to nginx!</h1>
<p>If you see this page, nginx is successfully installed and working.
Further configuration is required for the web server, reverse proxy, 
API gateway, load balancer, content cache, or other features.</p>

<p>For online documentation and support please refer to
<a href="https://nginx.org/">nginx.org</a>.<br/>
To engage with the community please visit
<a href="https://community.nginx.org/">community.nginx.org</a>.<br/>
For enterprise grade support, professional services, additional 
security features and capabilities please refer to
<a href="https://f5.com/nginx">f5.com/nginx</a>.</p>

<p><em>Thank you for using nginx.</em></p>
</body>
</html>
```

---

### Step 1.5 — Stop, Inspect All, Remove & Verify Image Remains
> `docker ps` shows running containers; `docker ps -a` shows stopped ones too. Removing containers leaves the image intact.

**Commands:**
```powershell
docker stop web-1
docker ps
docker ps -a
docker rm web-1
docker stop web-2
docker rm web-2
docker images nginx
```

**Output:**
```text
PS> docker stop web-1
web-1

PS> docker ps
CONTAINER ID   IMAGE          COMMAND                  CREATED              STATUS              PORTS                                     NAMES
92364c806e57   nginx:alpine   "/docker-entrypoint.…"   About a minute ago   Up About a minute   0.0.0.0:8082->80/tcp, [::]:8082->80/tcp   web-2

PS> docker ps -a
CONTAINER ID   IMAGE                 COMMAND                  CREATED         STATUS                      PORTS                                     NAMES
92364c806e57   nginx:alpine          "/docker-entrypoint.…"   2 minutes ago   Up 2 minutes                0.0.0.0:8082->80/tcp, [::]:8082->80/tcp   web-2
5f19c38f859a   nginx:alpine          "/docker-entrypoint.…"   2 minutes ago   Exited (0) 19 seconds ago                                             web-1
1a4c87d4b8b8   sonarqube:community   "/opt/sonarqube/dock…"   3 months ago    Exited (255) 2 months ago   0.0.0.0:9000->9000/tcp                    sonarqube

PS> docker rm web-1
web-1

PS> docker stop web-2
web-2

PS> docker rm web-2
web-2

PS> docker images nginx
                                                                                            i Info →   U  In Use
IMAGE          ID             DISK USAGE   CONTENT SIZE   EXTRA
nginx:alpine   7fc0fb4af7bf        103MB         29.7MB
```

---

## Module 02: Docker Architecture

### Theory — Key Takeaways
- **Client-Server Flow (`docker run` under the hood):**
  1. **Docker CLI (`docker`)** parses the command and calls the Engine API (on Windows Docker Desktop, via named pipe `//./pipe/dockerDesktopLinuxEngine`).
  2. **Docker Daemon (`dockerd`)** manages images, containers, networks, and volumes.
  3. **`containerd`** manages container lifecycle and image transfer.
  4. **OCI Runtime (`runc`)** creates the container process with Linux namespaces, cgroups, and rootfs mounts.
  5. **Registry** (e.g., Docker Hub) stores and serves OCI images.
- **Docker Contexts:** Tell the CLI which Docker daemon endpoint to talk to (local desktop, WSL, or remote SSH/TLS engine).
- **Namespaces (*what* a process can see — isolation):** `PID` (processes), `NET` (network stack/ports), `MNT` (mounts), `UTS` (hostname), `IPC` (shared memory), `USER` (UID/GID mapping).
- **Control Groups / cgroups (*how much* a process can use — resource limits):** Enforces CPU, Memory, and I/O limits.
- **Storage Driver (e.g., `overlay2`):** Unions read-only image layers + the container's ephemeral writable layer into one filesystem view.

---

### Step 2.1 — Inspect Client, Server, Contexts & Runtime Architecture

**Commands:**
```powershell
docker version
docker context ls
docker info --format "Driver: {{.Driver}} | Cgroup: {{.CgroupDriver}} (v{{.CgroupVersion}}) | Runtime: {{.DefaultRuntime}} | CPUs: {{.NCPU}} | Mem: {{.MemTotal}}"
```

**Command Breakdown (What each command & flag means):**
- `docker version`: Queries BOTH your local CLI (`Client`) and the background engine (`Server`). Proves Docker is **client-server**, not one program.
- `docker context ls`: Lists saved **contexts** (endpoints telling the CLI *which* Docker Engine to talk to). The `*` marks the active context.
- `docker info --format "..."`: `docker info` prints full daemon internals; `--format` uses a Go template (`{{.Field}}`) to extract only the 5 fields we care about instead of 60+ lines of text:
  - `{{.Driver}}`: Storage driver stacking image layers.
  - `{{.CgroupDriver}}` / `{{.CgroupVersion}}`: Control-group driver enforcing CPU/RAM limits.
  - `{{.DefaultRuntime}}`: Low-level OCI runtime that spawns containers (`runc`).
  - `{{.NCPU}}` / `{{.MemTotal}}`: Total CPUs and RAM available to Docker's Linux VM.

**Output:**
```text
PS> docker version
Client:
 Version:           29.7.2
 API version:       1.55
 Go version:        go1.26.5
 Git commit:        a7dcaa6
 Built:             Wed Aug  5 18:31:33 2026
 OS/Arch:           windows/amd64
 Context:           desktop-linux

Server: Docker Desktop 4.87.0 (236836)
 Engine:
  Version:          29.7.2
  API version:      1.55 (minimum version 1.40)
  Go version:       go1.26.5
  Git commit:       6a43e3d
  Built:            Wed Aug  5 18:28:36 2026
  OS/Arch:          linux/amd64
  Experimental:     false
 containerd:
  Version:          v2.2.5
  GitCommit:        e53c7c1516c3b2bff98eb76f1f4117477e6f4e66
 runc:
  Version:          1.3.6
  GitCommit:        v1.3.6-0-g491b69ba
 docker-init:
  Version:          0.19.0
  GitCommit:        de40ad0

PS> docker context ls
NAME              DESCRIPTION                               DOCKER ENDPOINT                             ERROR
default           Current DOCKER_HOST based configuration   npipe:////./pipe/docker_engine
desktop-linux *   Docker Desktop                            npipe:////./pipe/dockerDesktopLinuxEngine

PS> docker info --format "Driver: {{.Driver}} | Cgroup: {{.CgroupDriver}} (v{{.CgroupVersion}}) | Runtime: {{.DefaultRuntime}} | CPUs: {{.NCPU}} | Mem: {{.MemTotal}}"
Driver: overlayfs | Cgroup: cgroupfs (v2) | Runtime: runc | CPUs: 16 | Mem: 8182960128
```

**What this proves:**
- Your CLI runs on **`windows/amd64`**, while the Engine (`dockerd`), `containerd` (`v2.2.5`), and `runc` (`1.3.6`) run inside **`linux/amd64`** (Docker Desktop's Linux VM).
- Because `*` is on `desktop-linux`, every `docker` command you type on Windows sends an HTTP/REST API call over the Windows named pipe `npipe:////./pipe/dockerDesktopLinuxEngine` into that Linux daemon.
- Your VM gives Docker **16 CPUs** and **8,182,960,128 bytes (~7.62 GiB) RAM**, using `overlayfs` for layers and `cgroupfs (v2)` + `runc` to isolate and limit containers.

---

### Step 2.2 — Observe Namespaces (PID & UTS/Hostname Isolation)

**Commands:**
```powershell
docker run -d --name arch-demo --memory=128m --cpus=0.5 nginx:alpine
docker exec arch-demo ps aux
docker exec arch-demo hostname
```

**Command Breakdown (What each command & flag means):**
- `--memory=128m --cpus=0.5`: Tells cgroups to cap this container at **128 MiB RAM** and **0.5 CPU cores** (half of 1 core).
- `ps aux`: A standard Linux command run **inside** `arch-demo` listing every running process inside it:
  - `a` = show processes for all users
  - `u` = show user/owner column (`root`, `nginx`)
  - `x` = include background/daemon processes with no terminal attached
- `hostname`: A Linux command printing the machine name inside the container (which comes from the **UTS namespace**).

**Output:**
```text
PS> docker run -d --name arch-demo --memory=128m --cpus=0.5 nginx:alpine
05867b81e224f34ce46e8a98b3fc414abfa732d633333b18bc48320b54b31d21

PS> docker exec arch-demo ps aux
PID   USER     TIME  COMMAND
    1 root      0:00 nginx: master process nginx -g daemon off;
   30 nginx     0:00 nginx: worker process
   ... (16 worker processes) ...
   45 nginx     0:00 nginx: worker process
   46 root      0:00 ps aux

PS> docker exec arch-demo hostname
05867b81e224
```

**What this proves:**
- **PID namespace isolation:** Inside `arch-demo`, nginx thinks it is **PID 1** (and sees only its 16 workers + `ps aux`). It cannot see Windows or other containers' processes.
- **UTS namespace isolation:** The container's hostname (`05867b81e224`) is its own 12-char Container ID, separate from your Windows PC hostname.

---

### Step 2.3 — Observe Control Groups (cgroups Limits) & Inspect

**Commands:**
```powershell
docker stats --no-stream arch-demo
docker inspect --format "PID: {{.State.Pid}} | MemLimit: {{.HostConfig.Memory}} | NanoCPUs: {{.HostConfig.NanoCpus}}" arch-demo
```

**Command Breakdown (What each command & flag means):**
- `docker stats --no-stream arch-demo`: `docker stats` normally opens a live refreshing dashboard (like Task Manager) that locks your terminal until you hit `Ctrl+C`. Adding `--no-stream` prints **one single snapshot** and exits immediately.
- `docker inspect --format "..." arch-demo`: `docker inspect` dumps the full JSON state/config of a container. `--format` pulls out just 3 values:
  - `{{.State.Pid}}`: The **real PID** of the container's main process inside Docker's Linux VM (compare this with PID `1` seen *inside* the container!).
  - `{{.HostConfig.Memory}}`: The memory limit in **bytes** (`128 MiB = 128 × 1024 × 1024`).
  - `{{.HostConfig.NanoCpus}}`: The CPU limit in **billionths of a CPU** (`0.5 CPU = 500,000,000`).

**Output:**
```text
PS> docker stats --no-stream arch-demo
CONTAINER ID   NAME        CPU %     MEM USAGE / LIMIT   MEM %     NET I/O        BLOCK I/O         PIDS
05867b81e224   arch-demo   0.00%     16.85MiB / 128MiB   13.16%    1.7kB / 126B   10.6MB / 12.3kB   17

PS> docker inspect --format "PID: {{.State.Pid}} | MemLimit: {{.HostConfig.Memory}} | NanoCPUs: {{.HostConfig.NanoCpus}}" arch-demo
PID: 394 | MemLimit: 134217728 | NanoCPUs: 500000000
```

**What this proves:**
- `MEM USAGE / LIMIT` is `16.85MiB / 128MiB` (using 13.16% of its cgroup cap, and `PIDS` = 17 matches 1 master + 16 workers).
- Inside the container nginx was **PID 1**, while in the Linux VM host namespace (`State.Pid`) it is actually **PID 394** — proof of PID namespace translation!
- `134217728` bytes = `128 MiB`, and `500000000` nanocpus = `0.5` CPUs.

---

### Step 2.4 — Cleanup Architecture Demo Container

**Commands:**
```powershell
docker rm -f arch-demo
```

**Command Breakdown:**
- `rm -f` (`--force`): Stops a still-running container (sends `SIGKILL`) and deletes it in one step.

**Output:**
```text
PS> docker rm -f arch-demo
arch-demo
```

---

## Module 03: Docker Images

### Theory — Key Takeaways
- **Image reference format:** `[registry/][namespace/]repository[:tag]` (e.g. `docker.io/library/nginx:1.27`). If omitted, registry defaults to Docker Hub (`docker.io`) and tag defaults to `latest`.
- **Layers & Caching:** Images are stacked read-only filesystem layers. Metadata instructions (`CMD`, `ENV`, `EXPOSE`, `ENTRYPOINT`, `LABEL`) create `0B` layers; `RUN`, `COPY`, `ADD`, and the base OS layer actually add disk bytes.
- **Tag vs Digest:**
  - **Tag** (e.g. `:1.27`, `:latest`): Mutable human-readable label (can be moved to another image).
  - **Digest** (`@sha256:...`): Immutable content hash uniquely identifying exact image bytes.
- **How `docker image rm` deletes layers (Reference Counting):**
  - When **2+ tags** point to the same Image ID (like `local-nginx:test` and `nginx:1.27`), `docker image rm local-nginx:test` only prints **`Untagged: local-nginx:test`** — layers stay on disk because `nginx:1.27` still uses them.
  - When you remove the **last remaining tag** (`docker image rm nginx:1.27`) and **no container** uses it, the reference count hits **0** and Docker prints **`Deleted: sha256:...`** for each freed layer.
  - Shortcuts: `docker image rm -f <IMAGE_ID>` untags all tags for that ID and deletes its layers; `docker image prune` deletes dangling (`<none>`) layers; `docker image prune -a` deletes all unused images.

---

### Step 3.1 — Pull a Tagged Image, Inspect Metadata & View Layer History

**Commands:**
```powershell
docker pull nginx:1.27
docker image inspect nginx:1.27 --format "ID: {{.Id}} | Arch: {{.Architecture}}/{{.Os}} | Cmd: {{.Config.Cmd}} | Exposed: {{.Config.ExposedPorts}}"
docker image history nginx:1.27
```

**Command Breakdown:**
- `docker pull nginx:1.27`: Pulls a pinned Debian-based version (`1.27`) so we can compare size & layers against `nginx:alpine`.
- `docker image inspect ... --format ...`: Reads JSON metadata (`Id`, target `Architecture/Os`, startup `Cmd`, declared `ExposedPorts`).
- `docker image history nginx:1.27`: Shows every build layer from bottom (base OS `debian bookworm`, `85.2MB`) to top (`CMD`, `0B`).

**Output:**
```text
PS> docker pull nginx:1.27
1.27: Pulling from library/nginx
32e44235e1d5: Pull complete
56b81cfa547d: Pull complete
dad67da3f26b: Pull complete
3b00567da964: Pull complete
979e6233a40a: Pull complete
1bc5dc8b475d: Pull complete
d2a7ba8dbfee: Pull complete
46c98da93395: Download complete
c117e190f2b5: Download complete
Digest: sha256:6784fb0834aa7dbbe12e3d7471e69c290df3e6ba810dc38b34ae33d3c1c05f7d
Status: Downloaded newer image for nginx:1.27
docker.io/library/nginx:1.27

PS> docker image inspect nginx:1.27 --format "ID: {{.Id}} | Arch: {{.Architecture}}/{{.Os}} | Cmd: {{.Config.Cmd}} | Exposed: {{.Config.ExposedPorts}}"
ID: sha256:6784fb0834aa7dbbe12e3d7471e69c290df3e6ba810dc38b34ae33d3c1c05f7d | Arch: amd64/linux | Cmd: [nginx -g daemon off;] | Exposed: map[80/tcp:map[]]

PS> docker image history nginx:1.27
IMAGE          CREATED         CREATED BY                                      SIZE      COMMENT
6784fb0834aa   19 months ago   CMD ["nginx" "-g" "daemon off;"]                0B        buildkit.dockerfile.v0
<missing>      19 months ago   STOPSIGNAL SIGQUIT                              0B        buildkit.dockerfile.v0
<missing>      19 months ago   EXPOSE map[80/tcp:{}]                           0B        buildkit.dockerfile.v0
<missing>      19 months ago   ENTRYPOINT ["/docker-entrypoint.sh"]            0B        buildkit.dockerfile.v0
<missing>      19 months ago   COPY 30-tune-worker-processes.sh /docker-ent…   16.4kB    buildkit.dockerfile.v0
<missing>      19 months ago   COPY 20-envsubst-on-templates.sh /docker-ent…   12.3kB    buildkit.dockerfile.v0
<missing>      19 months ago   COPY 15-local-resolvers.envsh /docker-entryp…   12.3kB    buildkit.dockerfile.v0
<missing>      19 months ago   COPY 10-listen-on-ipv6-by-default.sh /docker…   12.3kB    buildkit.dockerfile.v0
<missing>      19 months ago   COPY docker-entrypoint.sh / # buildkit          8.19kB    buildkit.dockerfile.v0
<missing>      19 months ago   RUN /bin/sh -c set -x     && groupadd --syst…   122MB     buildkit.dockerfile.v0
<missing>      19 months ago   ENV DYNPKG_RELEASE=1~bookworm                   0B        buildkit.dockerfile.v0
<missing>      19 months ago   ENV PKG_RELEASE=1~bookworm                      0B        buildkit.dockerfile.v0
<missing>      19 months ago   ENV NJS_RELEASE=1~bookworm                      0B        buildkit.dockerfile.v0
<missing>      19 months ago   ENV NJS_VERSION=0.8.10                          0B        buildkit.dockerfile.v0
<missing>      19 months ago   ENV NGINX_VERSION=1.27.5                        0B        buildkit.dockerfile.v0
<missing>      19 months ago   LABEL maintainer=NGINX Docker Maintainers <d…   0B        buildkit.dockerfile.v0
<missing>      19 months ago   # debian.sh --arch 'amd64' out/ 'bookworm' '…   85.2MB    debuerreotype 0.15
```

---

### Step 3.2 — Tags vs Digests (Multiple Tags Pointing to One Image)

**Commands:**
```powershell
docker tag nginx:1.27 local-nginx:test
docker images nginx
docker images local-nginx
docker image inspect --format "{{.RepoTags}} | {{.RepoDigests}}" nginx:1.27 local-nginx:test
```

**Command Breakdown:**
- `docker tag SOURCE TARGET`: Creates a **new alias/pointer** (`local-nginx:test`) pointing to the exact same local image ID — zero bytes copied.
- `{{.RepoTags}}` vs `{{.RepoDigests}}`: Shows both tags share ID `6784fb0834aa` and immutable digest `sha256:6784fb0834aa...`.

**Output:**
```text
PS> docker tag nginx:1.27 local-nginx:test

PS> docker images nginx
IMAGE          ID             DISK USAGE   CONTENT SIZE   EXTRA
nginx:1.27     6784fb0834aa        282MB         75.5MB
nginx:alpine   7fc0fb4af7bf        103MB         29.7MB

PS> docker images local-nginx
IMAGE              ID             DISK USAGE   CONTENT SIZE   EXTRA
local-nginx:test   6784fb0834aa        282MB         75.5MB

PS> docker image inspect --format "{{.RepoTags}} | {{.RepoDigests}}" nginx:1.27 local-nginx:test
[local-nginx:test nginx:1.27] | [local-nginx@sha256:6784fb0834aa... nginx@sha256:6784fb0834aa...]
[local-nginx:test nginx:1.27] | [local-nginx@sha256:6784fb0834aa... nginx@sha256:6784fb0834aa...]
```

---

### Step 3.3 — Untagging vs Deleting Layers & Buildx Platforms

**Commands:**
```powershell
docker image rm local-nginx:test
docker images nginx
docker buildx ls
```

**Command Breakdown:**
- `docker image rm local-nginx:test`: Untags `local-nginx:test`. Because `nginx:1.27` still points to `6784fb0834aa`, only the tag is removed (`Untagged:`).
- `docker buildx ls`: Lists BuildKit builders and supported target CPU architectures (`linux/amd64`, `linux/arm64`, etc.).

**Output:**
```text
PS> docker image rm local-nginx:test
Untagged: local-nginx:test

PS> docker images nginx
IMAGE          ID             DISK USAGE   CONTENT SIZE   EXTRA
nginx:1.27     6784fb0834aa        282MB         75.5MB
nginx:alpine   7fc0fb4af7bf        103MB         29.7MB

PS> docker buildx ls
NAME/NODE           DRIVER/ENDPOINT     STATUS    BUILDKIT   PLATFORMS
default             docker
 \_ default          \_ default         running   v0.32.2    linux/amd64 (+3), linux/arm64, linux/arm (+2), linux/ppc64le, (2 more)
desktop-linux*      docker
 \_ desktop-linux    \_ desktop-linux   running   v0.32.2    linux/amd64 (+3), linux/arm64, linux/arm (+2), linux/ppc64le, (2 more)
```

---

### Step 3.4 — Actually Delete the Layers (Remove the Last Tag)

**Commands:**
```powershell
docker image rm nginx:1.27
docker images nginx
```

**Command Breakdown:**
- `docker image rm nginx:1.27`: Removes the **last remaining tag** pointing to `6784fb0834aa`. Because zero tags and zero containers reference it now, Docker outputs both `Untagged:` AND `Deleted: sha256:...` and frees the `282MB` of layers!

**Output:**
```text
PS> docker image rm nginx:1.27
Untagged: nginx:1.27
Deleted: sha256:6784fb0834aa7dbbe12e3d7471e69c290df3e6ba810dc38b34ae33d3c1c05f7d

PS> docker images nginx
IMAGE          ID             DISK USAGE   CONTENT SIZE   EXTRA
nginx:alpine   7fc0fb4af7bf        103MB         29.7MB
```

**What this proves:**
- Once the last tag (`nginx:1.27`) was removed, Docker printed both `Untagged:` AND `Deleted: sha256:...` and reclaimed the `282MB` image.

---

## Module 04: Docker Containers

### Theory — Key Takeaways
- **Run vs Start:** `docker run` = create a brand-new container from an image + start it. `docker start` = start an already-created stopped container.
- **Exec vs Attach:** `docker exec` starts a **new** process inside a running container (`sh`); `docker attach` hooks your terminal directly to PID 1's stdout/stdin.
- **Stop vs Kill:** `docker stop` sends `SIGTERM` (graceful shutdown, waits ~10s, then `SIGKILL`). `docker kill` sends `SIGKILL` immediately.
- **PID 1 & Exit Codes:** A container stays alive only while its PID 1 stays running. `ExitCode 0` = clean exit; non-zero (`1`, `42`, `137`, `255`) = error or killed.
- **Env vars (`-e`) & Restart policies (`--restart`):** `-e` injects runtime config (not secret-safe — visible in `docker inspect`). `--restart unless-stopped` auto-restarts on crash/reboot unless you manually ran `docker stop`.

---

### Step 4.1 — Run With Env Vars, Inspect Logs, Processes (`top`) & Ports

**Commands:**
```powershell
docker run -d --name app-demo -p 8085:80 -e APP_ENV=staging --restart unless-stopped nginx:alpine
docker port app-demo
docker top app-demo
docker logs --tail 10 app-demo
docker inspect --format "Env: {{.Config.Env}} | Restart: {{.HostConfig.RestartPolicy.Name}}" app-demo
```

**Command Breakdown:**
- `-e APP_ENV=staging`: Sets an environment variable inside the container (read by apps at runtime).
- `--restart unless-stopped`: Tells Docker daemon to restart the container automatically if it crashes or Docker restarts, unless you explicitly run `docker stop`.
- `docker port app-demo`: Displays only the host-to-container port mappings for `app-demo`.
- `docker top app-demo`: Shows processes running inside `app-demo` from the **host's view** (without needing `ps` installed inside the container!).
- `docker logs --tail 10 app-demo`: Prints the last 10 lines written by the container's PID 1 to stdout/stderr.
- `docker inspect --format ...`: Proves `-e` values are stored in plain text inside container metadata (which is why you shouldn't put passwords in `-e`).

**Output:**
```text
PS> docker run -d --name app-demo -p 8085:80 -e APP_ENV=staging --restart unless-stopped nginx:alpine
b3b3edf7c7f0abb366b34f6ea91aa4c3b63476c88e46e4f96ab653ca5b9ddf1e

PS> docker port app-demo
80/tcp -> 0.0.0.0:8085
80/tcp -> [::]:8085

PS> docker top app-demo
UID                 PID                 PPID                C                   STIME               TTY                 TIME                CMD
root                671                 649                 0                   18:50               ?                   00:00:00            nginx: master process nginx -g daemon off;
statd               715                 671                 0                   18:50               ?                   00:00:00            nginx: worker process
... (workers 716-730) ...

PS> docker logs --tail 10 app-demo
2026/12/03 18:50:12 [notice] 1#1: start worker process 36
... (workers 37-44) ...
2026/12/03 18:50:12 [notice] 1#1: start worker process 45

PS> docker inspect --format "Env: {{.Config.Env}} | Restart: {{.HostConfig.RestartPolicy.Name}}" app-demo
Env: [APP_ENV=staging PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin NGINX_VERSION=1.31.10 PKG_RELEASE=1 DYNPKG_RELEASE=1 NJS_VERSION=1.0.2 NJS_RELEASE=1 ACME_VERSION=0.4.2] | Restart: unless-stopped
```

**What this proves:**
- `docker top` shows host VM PIDs (`671` master, `715-730` workers), whereas `docker logs` shows container-internal PID `1#1` starting workers `36..45`.
- `APP_ENV=staging` is clearly visible in plain text inside `docker inspect`.

---

### Step 4.2 — Interactive Shell (`exec -it`), `pause`/`unpause` & `curl`

**Commands:**
```powershell
docker exec -it app-demo sh -c "echo `$APP_ENV && ls /usr/share/nginx/html"
docker pause app-demo
docker ps
docker unpause app-demo
curl.exe -I http://localhost:8085
docker logs --tail 5 app-demo
```

**Command Breakdown:**
- `-it`: `-i` (`--interactive`, keeps stdin open) + `-t` (`--tty`, allocates a pseudo-terminal).
- ``echo `$APP_ENV``: Backtick escapes `$` in PowerShell so `$APP_ENV` is evaluated **inside** the container's `sh` (prints `staging`) instead of PowerShell!
- `docker pause` / `docker unpause`: Freezes/unfreezes all processes in the container using Linux cgroups freezer (`Paused` in `docker ps`) without killing them.
- `curl.exe -I http://localhost:8085`: Sends an HTTP HEAD request (`-I`), which triggers nginx to log an access entry in `docker logs`.

**Output:**
```text
PS> docker exec -it app-demo sh -c "echo `$APP_ENV && ls /usr/share/nginx/html"
staging
50x.html    index.html

PS> docker pause app-demo
app-demo

PS> docker ps
CONTAINER ID   IMAGE          COMMAND                  CREATED              STATUS                       PORTS                  NAMES
b3b3edf7c7f0   nginx:alpine   "/docker-entrypoint.…"   About a minute ago   Up About a minute (Paused)   0.0.0.0:8085->80/tcp   app-demo

PS> docker unpause app-demo
app-demo

PS> curl.exe -I http://localhost:8085
HTTP/1.1 200 OK
Server: nginx/1.31.10
...

PS> docker logs --tail 5 app-demo
2026/12/03 18:50:12 [notice] 1#1: start worker process 42
2026/12/03 18:50:12 [notice] 1#1: start worker process 43
2026/12/03 18:50:12 [notice] 1#1: start worker process 44
2026/12/03 18:50:12 [notice] 1#1: start worker process 45
172.17.0.1 - - [03/Dec/2026:18:52:23 +0000] "HEAD / HTTP/1.1" 200 0 "-" "curl/8.22.0" "-"
```

---

### Step 4.3 — Auto-Remove (`--rm`), Exit Codes & Cleanup

**Commands:**
```powershell
docker run --rm alpine echo "one-off task finished"
docker run --name fail-demo alpine sh -c "exit 42"
docker inspect --format "Status: {{.State.Status}} | ExitCode: {{.State.ExitCode}}" fail-demo
docker rm fail-demo
docker stop app-demo
docker rm app-demo
```

**Command Breakdown:**
- `--rm`: Automatically deletes the container as soon as its main process exits (great for one-off CLI tasks so stopped containers don't pile up in `docker ps -a`).
- `sh -c "exit 42"`: Forces the container's PID 1 to exit immediately with exit code `42` so we can inspect how Docker records non-zero failures (`State.Status` = `exited`, `State.ExitCode` = `42`).
- `docker stop app-demo` + `docker rm app-demo`: Gracefully stops and removes `app-demo`.

**Output:**
```text
PS> docker run --rm alpine echo "one-off task finished"
Unable to find image 'alpine:latest' locally
latest: Pulling from library/alpine
...
Status: Downloaded newer image for alpine:latest
one-off task finished

PS> docker run --name fail-demo alpine sh -c "exit 42"

PS> docker inspect --format "Status: {{.State.Status}} | ExitCode: {{.State.ExitCode}}" fail-demo
Status: exited | ExitCode: 42

PS> docker rm fail-demo
fail-demo

PS> docker stop app-demo
app-demo

PS> docker rm app-demo
app-demo
```

---

### Module 04 — Doubts & Answers

**Q1. Why did `docker exec -it app-demo sh -c "echo `$APP_ENV && ls /usr/share/nginx/html"` exit back to PowerShell without us typing `exit`?**
- Because of **`sh -c "..."`**!
- `-c` tells `sh`: *"execute this command string and exit as soon as it finishes."* Once `echo` and `ls` completed, `sh` exited automatically, ending the `exec` session (while `app-demo` stayed running because its PID 1 is `nginx`, not `sh`).
- If you want an **open interactive shell prompt** that waits for you to type commands until you type `exit`, omit `-c` and run:
  ```powershell
  docker exec -it app-demo sh
  ```

**Q2. In `docker run --rm alpine echo "one-off task finished"`, when did the task finish, and does `--rm` delete the base image or only the container?**
- **When it finished:** A container lives only as long as its **PID 1** process runs. Here, PID 1 was `echo "one-off task finished"` (not a background server). As soon as `echo` printed that line (in ~1 millisecond), `echo` exited with code `0` and the container stopped.
- **What `--rm` deletes:** **ONLY the stopped container** (and its writable layer) — **NEVER the base image**. `alpine:latest` stays cached on your machine for future runs (you can confirm with `docker images alpine`).

---

## Module 05: Dockerfile

### Beginner-Friendly Deep Dive — What Is Happening?

Think of it like cooking:
- **`Dockerfile`** = the **recipe** (plain text instructions).
- **`docker build`** = **cooking** that recipe into a frozen, reusable **Image**.
- **`docker run`** = **heating & serving** that image as a running **Container**.

#### What Does `docker build -t sample-web:1.0 .` Mean?
- `docker build`: *"Build a new image from a `Dockerfile`."*
- `-t sample-web:1.0`: Tag (name) the finished image `sample-web` with version `1.0`.
- **`.` (the dot at the end):** Means **this current folder** (`sample-web\`). Because your CLI is on Windows and the Docker Engine runs in a Linux VM, `.` tells Docker: *"Look here for the `Dockerfile`, pack up the files in this folder (excluding `.dockerignore`), and send that box of files to the Linux builder."* That's why your output showed `transferring context: 884B`!

#### Line-by-Line Walkthrough of `sample-web/Dockerfile`

Why are there **two** `FROM` lines? That is a **multi-stage build**. Like building a house: you bring heavy tools to build it (Stage 1), then throw the tools away so the final house (Stage 2) is clean and small.

| Line | Instruction | Plain-English Meaning |
|---|---|---|
| 1 | `FROM alpine:latest AS builder` | Start **Stage 1** using `alpine:latest` Linux as a temporary workshop, nicknamed `builder`. |
| 2 | `WORKDIR /build` | Inside Stage 1, create and `cd` into `/build` so all next commands run there. |
| 3 | `COPY . .` | Copies everything **inside** the Windows build context folder (`sample-web\*`, *not* the `sample-web` folder itself, and skipping `.dockerignore` entries like `secret.txt`) directly into `/build/` (second dot = current `WORKDIR`). |
| 4 | `RUN ls -la /build > /build/site/context-files.txt && echo "Built at $(date -u)" > /build/site/build-info.txt` | `RUN` executes **during build time** (not when a container starts). It saves a directory listing of `/build` into `site/context-files.txt` and a build timestamp into `site/build-info.txt`. |
| 5 | `FROM nginx:alpine` | Start **Stage 2** (the final image) fresh from `nginx:alpine`. Everything in Stage 1 is left behind unless we explicitly copy it! |
| 6 | `LABEL org.opencontainers.image.title="sample-web"` | Adds a `0B` metadata sticky note to the image. |
| 7 | `RUN echo "base-setup-complete" > /tmp/setup.txt` | **Teaching placeholder** creating a tiny dummy file `/tmp/setup.txt`. In real apps, this spot holds slow dependency installs (`npm install`, `pip install`, `apt-get install`) placed **above** changing code/env lines so Docker keeps them `CACHED`. |
| 8 | `ARG APP_VERSION=1.0` | **Build-time parameter** (defaults to `1.0`; overridable with `--build-arg`). Disappears after the build unless saved into `ENV`. |
| 9 | `ENV APP_VERSION=${APP_VERSION}` | Saves `APP_VERSION` as a **runtime environment variable** inside the finished image so containers can read `$APP_VERSION`. |
| 10 | `COPY --from=builder /build/site/ /usr/share/nginx/html/` | Reaches back into Stage 1 (`--from=builder`), grabs **only** `/build/site/` (`index.html`, `context-files.txt`, `build-info.txt`), and puts them in nginx's web folder. |
| 11 | `EXPOSE 80` | **Documentation note only** saying nginx listens on port 80 inside the container. It does **not** open port 80 on Windows — you still need `-p 8086:80`. |
| 12 | `CMD ["nginx", "-g", "daemon off;"]` | Default startup command when `docker run` starts a container (unless overridden on the command line). |

**How `COPY . .` maps `sample-web\` into `/build/`:**
```text
Windows (sample-web\)                 Container Stage 1 (/build/)
├── .dockerignore        ──copied──▶  /build/.dockerignore
├── Dockerfile           ──copied──▶  /build/Dockerfile
├── site\index.html      ──copied──▶  /build/site/index.html
└── secret.txt           ──SKIPPED─▶  (blocked by .dockerignore)
```
*(Notice it copies the **contents inside** `sample-web\`, NOT a nested `/build/sample-web/` folder — which is why `context-files.txt` listed `.dockerignore`, `Dockerfile`, and `site` directly under `/build`.)*

#### Why Line 7 Exists (What Happens If We Don't Put Slow Steps Above Changing Lines?)
- **Literally:** `RUN echo "base-setup-complete" > /tmp/setup.txt` just creates a harmless dummy text file so you can watch `=> CACHED [stage-1 2/3]` appear in Step 5.3. If you delete Line 7 from this demo, `sample-web` still works identically.
- **In real projects (why order matters):** Docker builds top-to-bottom. The moment **any line changes** (like `ARG`, `ENV`, or `COPY` of your source code), **Docker invalidates the cache for that line AND every line below it!**
  - ✅ **Good order (dependencies ABOVE changing code):**
    `COPY package.json .` → `RUN npm install` *(CACHED when only app code changes!)* → `COPY . .` *(rebuilds fast)*
  - ❌ **Bad order (if you put changing lines ABOVE `RUN npm install`):**
    Every single time you edit 1 line of HTML/JS or change `APP_VERSION`, Docker throws away the `RUN npm install` cache and **re-downloads all packages from scratch** (slow builds!).

*(Lab files in `project_structure/sample-web/`: `Dockerfile`, `.dockerignore`, `secret.txt`, `site/index.html`.)*

---

### Step 5.1 — Build Your Custom Multi-Stage Image

**Commands:**
```powershell
cd "C:\Users\admin\Desktop\G\libs\configs\p2\AWS-devops\4)docker\docker_interview_guide\project_structure\sample-web"
docker build -t sample-web:1.0 .
docker images sample-web
```

**Output:**
```text
PS> docker build -t sample-web:1.0 .
[+] Building 2.5s (13/13) FINISHED                                                         docker:desktop-linux
 => [internal] load build definition from Dockerfile                                                       0.1s
 => [internal] load .dockerignore                                                                          0.1s
 => [internal] load build context                                                                          0.2s
 => => transferring context: 884B                                                                          0.0s
 => [builder 2/4] WORKDIR /build                                                                           0.2s
 => [builder 3/4] COPY . .                                                                                 0.2s
 => [builder 4/4] RUN ls -la /build > /build/site/context-files.txt && echo "Built at $(date -u)" > /buil  0.4s
 => [stage-1 2/3] RUN echo "base-setup-complete" > /tmp/setup.txt                                          0.3s
 => [stage-1 3/3] COPY --from=builder /build/site/ /usr/share/nginx/html/                                  0.1s
 => exporting to image                                                                                     0.7s
 => => naming to docker.io/library/sample-web:1.0                                                          0.0s

PS> docker images sample-web
IMAGE            ID             DISK USAGE   CONTENT SIZE   EXTRA
sample-web:1.0   956fe0487fef        102MB         28.8MB
```

---

### Step 5.2 — Run, Verify `.dockerignore`, `ENV`, and `EXPOSE` vs `-p`

**Commands:**
```powershell
docker run -d --name my-web -p 8086:80 sample-web:1.0
curl.exe -s http://localhost:8086
curl.exe -s http://localhost:8086/context-files.txt
docker exec my-web env | Select-String "APP_VERSION"
```

**Command Breakdown:**
- `curl.exe -s http://localhost:8086`: Downloads `index.html` from nginx inside `my-web`.
- `curl.exe -s http://localhost:8086/context-files.txt`: Downloads the `context-files.txt` file we generated in Stage 1 (`ls -la /build`) and copied into nginx's `/usr/share/nginx/html/`. Notice `secret.txt` is missing — proving `.dockerignore` blocked it!
- `docker exec my-web env | Select-String "APP_VERSION"`: Confirms `ENV APP_VERSION=1.0` carried over into the running container.

**Output:**
```text
PS> docker run -d --name my-web -p 8086:80 sample-web:1.0
02b023b66c73032a386c79fdff28352f980256e3f66425240df40dbc18287f18

PS> curl.exe -s http://localhost:8086
<h1>Module 05: Built from my own Dockerfile!</h1>
<p>Served by nginx:alpine via a multi-stage build.</p>

PS> curl.exe -s http://localhost:8086/context-files.txt
total 24
drwxr-xr-x    1 root     root          4096 Dec  4 18:25 .
drwxr-xr-x    1 root     root          4096 Dec  4 18:25 ..
-rwxr-xr-x    1 root     root            22 Dec  3 18:54 .dockerignore
-rwxr-xr-x    1 root     root           608 Dec  3 18:55 Dockerfile
drwxr-xr-x    1 root     root          4096 Dec  4 18:25 site

PS> docker exec my-web env | Select-String "APP_VERSION"
APP_VERSION=1.0
```

---

### Step 5.3 — Observe Build Cache (`CACHED`), Override `ARG` & Override `CMD`

**Commands:**
```powershell
docker build --build-arg APP_VERSION=2.0 -t sample-web:2.0 .
docker run --rm sample-web:2.0 echo "CMD overridden at runtime!"
docker rm -f my-web
docker image rm sample-web:1.0 sample-web:2.0
cd "C:\Users\admin\Desktop\G\libs\configs\p2"
```

**Command Breakdown:**
- `docker build --build-arg APP_VERSION=2.0 -t sample-web:2.0 .`: Rebuilds in **0.9s** (vs 2.5s) because every unchanged step printed **`CACHED`** — BuildKit reused the old layers instead of re-running them.
- `docker run --rm sample-web:2.0 echo "CMD overridden at runtime!"`: Whatever command you put *after* the image name replaces `CMD ["nginx", "-g", "daemon off;"]`. So nginx never started — the container printed that line, exited immediately, and `--rm` deleted the temporary container.

**Output:**
```text
PS> docker build --build-arg APP_VERSION=2.0 -t sample-web:2.0 .
[+] Building 0.9s (13/13) FINISHED                                                         docker:desktop-linux
 => CACHED [stage-1 2/3] RUN echo "base-setup-complete" > /tmp/setup.txt                                   0.0s
 => CACHED [builder 2/4] WORKDIR /build                                                                    0.0s
 => CACHED [builder 3/4] COPY . .                                                                          0.0s
 => CACHED [builder 4/4] RUN ls -la /build > /build/site/context-files.txt && echo "Built at $(date -u)"   0.0s
 => CACHED [stage-1 3/3] COPY --from=builder /build/site/ /usr/share/nginx/html/                           0.0s
 => => naming to docker.io/library/sample-web:2.0                                                          0.0s

PS> docker run --rm sample-web:2.0 echo "CMD overridden at runtime!"
CMD overridden at runtime!

PS> docker rm -f my-web
my-web

PS> docker image rm sample-web:1.0 sample-web:2.0
Untagged: sample-web:1.0
Deleted: sha256:956fe0487fef...
Untagged: sample-web:2.0
Deleted: sha256:d1cc30684807...
```

---

## Module 06: Docker Storage (Volumes, Bind Mounts & tmpfs)

### Beginner-Friendly Theory — Why Do We Need Storage Mounts?
Remember from Module 01: every container gets a temporary **writable layer**. The moment you run `docker rm`, that writable layer—and every file saved inside the container—is **permanently deleted**!
To keep data (like a database or uploaded files) OR share code from your Windows PC into a container, Docker gives you **3 mount types**:

| Mount Type | Where Data Lives | Survives `docker rm`? | Best For |
|---|---|---|---|
| **Named Volume** (`-v vol:/path`) | Managed by Docker inside its Linux VM | ✅ Yes | Databases, persistent app data |
| **Bind Mount** (`--mount type=bind,...`) | A specific folder you pick on your Windows host | ✅ Yes | Live local code editing, config files |
| **tmpfs** (`--tmpfs /path`) | Host RAM (memory only, never written to disk) | ❌ No | Temporary secrets/cache in memory |

*(Important rule: **A volume is NOT a backup.** If someone deletes the volume or corrupts data, it's gone unless you back it up separately.)*

---

### Step 6.1 — Named Volume (Data Survives Container Deletion)

**Commands:**
```powershell
docker volume create app-data
docker volume ls
docker run --rm -v app-data:/data alpine sh -c "echo 'Important DB record' > /data/notes.txt"
docker run --rm -v app-data:/data alpine cat /data/notes.txt
```

**Command Breakdown:**
- `docker volume create app-data`: Creates a Docker-managed storage volume named `app-data`.
- `-v app-data:/data`: Attaches `app-data` to `/data` inside the container.
- First `docker run --rm`: Container #1 writes `notes.txt` into `/data`, then **exits and gets deleted** (`--rm`).
- Second `docker run --rm`: A **brand-new** Container #2 attaches the same `app-data` volume and reads `/data/notes.txt` — proving data outlived Container #1!

**Output:**
```text
PS> docker volume create app-data
app-data

PS> docker volume ls
DRIVER    VOLUME NAME
local     2cf5c59789ddfe87d8ae1a9c260ec42cd65bcec51761c715e0003991d00a19e8
local     049c2a2620c06543a10af756456e72f17db7f31514a6a8ef724a163f3ebd1e9a
local     app-data
local     b582a1ce144094719037a67316c7d36fcef8f64d2d00ed292d33d9a2b10dd2a9
local     e11857f96e3eca4c43a17278e53ee24133cf93a02ddb9c19e5e8a46baa6eafd6

PS> docker run --rm -v app-data:/data alpine sh -c "echo 'Important DB record' > /data/notes.txt"
PS> docker run --rm -v app-data:/data alpine cat /data/notes.txt
Important DB record
```

**What this proves:**
- Container #1 wrote `/data/notes.txt` and was immediately deleted by `--rm`, yet Container #2 mounted `app-data` and read `Important DB record`.
- Those 4 random 64-character hex names in `docker volume ls` are **anonymous volumes** (created automatically by older containers like `sonarqube` that declared `VOLUME` without giving a name).

---

### Step 6.2 — Bind Mount (Link a Windows Folder Directly Into a Container)

**Commands:**
```powershell
docker run -d --name live-web -p 8087:80 --mount type=bind,source="C:\Users\admin\Desktop\G\libs\configs\p2\AWS-devops\4)docker\docker_interview_guide\project_structure\sample-web\site",target=/usr/share/nginx/html,readonly nginx:alpine
curl.exe -s http://localhost:8087
docker exec live-web sh -c "echo 'hack' > /usr/share/nginx/html/test.txt"
docker rm -f live-web
```

**Command Breakdown:**
- `--mount type=bind,source="...",target=/usr/share/nginx/html,readonly`: Links your Windows `sample-web\site\` folder directly into nginx's `/usr/share/nginx/html` folder.
- `,readonly`: Safety lock — nginx can **read and serve** your Windows files, but cannot modify or delete them!
- `docker exec ... echo 'hack' > ...`: Intentionally tries to write inside that read-only bind mount to prove Docker blocks it with `Read-only file system`.

**Output:**
```text
PS> docker run -d --name live-web -p 8087:80 --mount type=bind,source="...\sample-web\site",target=/usr/share/nginx/html,readonly nginx:alpine
d275738b4942194ed385d55d1a03ca1d417eb2ccfd9fe9ad1518ffe7735f38a0

PS> curl.exe -s http://localhost:8087
<h1>Module 05: Built from my own Dockerfile!</h1>
<p>Served by nginx:alpine via a multi-stage build.</p>

PS> docker exec live-web sh -c "echo 'hack' > /usr/share/nginx/html/test.txt"
sh: can't create /usr/share/nginx/html/test.txt: Read-only file system

PS> docker rm -f live-web
live-web
```

---

### Step 6.3 — tmpfs Mount (RAM-Only Storage) & Cleanup

**Commands:**
```powershell
docker run --rm --tmpfs /ram-cache alpine sh -c "echo 'in-memory-secret' > /ram-cache/token.txt && ls -la /ram-cache && df -h /ram-cache"
docker volume rm app-data
```

**Command Breakdown:**
- `--tmpfs /ram-cache`: Mounts an in-memory RAM filesystem at `/ram-cache` (never touches disk). `df -h /ram-cache` shows filesystem type `tmpfs`!
- `docker volume rm app-data`: Deletes the lab volume now that we are done testing it.

**Output:**
```text
PS> docker run --rm --tmpfs /ram-cache alpine sh -c "echo 'in-memory-secret' > /ram-cache/token.txt && ls -la /ram-cache && df -h /ram-cache"
total 8
drwxrwxrwt    2 root     root            60 Dec  5 00:07 .
drwxr-xr-x    1 root     root          4096 Dec  5 00:07 ..
-rw-r--r--    1 root     root            17 Dec  5 00:07 token.txt
Filesystem                Size      Used Available Use% Mounted on
tmpfs                     3.8G      4.0K      3.8G   0% /ram-cache

PS> docker volume rm app-data
app-data
```

---

### Module 06 — Doubts & Answers

**Q1. In `--mount type=bind,...,readonly`, are there other modes or types besides `readonly`?**
- **Access modes (read-only vs read-write):**
  - **Read-Write (the default!):** Simply **omit `,readonly`** (e.g., `--mount type=bind,source="...",target=/usr/share/nginx/html`). Then the container can create, edit, and delete files directly in your Windows folder!
  - **Read-Only (`,readonly`):** Container can read files, cannot write/modify (`Read-only file system`).
  - *(With `-v` shorthand syntax: `-v host:container` is read-write; `-v host:container:ro` is read-only.)*
- **Mount `type=` options in `--mount`:**
  - `type=bind`: Mount a specific host folder/file (`source=...`).
  - `type=volume`: Mount a Docker-managed named volume (`source=app-data`).
  - `type=tmpfs`: Mount RAM-only storage (`--mount type=tmpfs,destination=/ram-cache`).

---

## Module 07: Docker Networking

### Beginner-Friendly Theory — How Containers Talk
Each container gets its own isolated network interface and IP address (remember the **NET namespace** from Module 02). Docker has 3 main local network modes:

| Network | What It Does | Container-Name DNS? |
|---|---|---|
| **`bridge` (default)** | Built-in virtual switch (`172.17.0.x`). Containers can talk by IP, **NOT by name**. | ❌ No |
| **User-defined `bridge`** (e.g. `app-net`) | Your own private virtual switch (`docker network create`). Containers resolve each other automatically **by container name**! | ✅ Yes |
| **`none`** | Completely disconnected from all networks (only `127.0.0.1` loopback exists). | ❌ No |
| **`host`** | Shares the host's network directly (no port mapping needed — behaves natively on Linux; behaves differently inside Docker Desktop's VM). | N/A |

*(Key rule: In production, put your API + Database on a **user-defined bridge** so the API connects to `http://db` by name without exposing the database port to the outside world with `-p`!)*

---

### Step 7.1 — Inspect Networks & See Why Default `bridge` Fails Name DNS

**Commands:**
```powershell
docker network ls
docker run -d --name default-web nginx:alpine
docker run --rm alpine nslookup default-web
docker rm -f default-web
```

**Command Breakdown:**
- `docker network ls`: Lists built-in networks (`bridge`, `host`, `none`).
- `docker run -d --name default-web nginx:alpine`: Starts nginx with **no** `--network` flag, so it joins the **default `bridge`** network.
- `docker run --rm alpine nslookup default-web`: Launches a temporary `alpine` container (also on default `bridge`) and asks DNS *"what is the IP of `default-web`?"* — this **fails** (`NXDOMAIN` / can't find `default-web`) because default `bridge` has no built-in DNS lookup by container name!

**Output:**
```text
PS> docker network ls
NETWORK ID     NAME      DRIVER    SCOPE
1658365f6cdd   bridge    bridge    local
7c0967b51d01   host      host      local
1b8f78db25b8   none      null      local

PS> docker run -d --name default-web nginx:alpine
2b0b93a81ee458854da7501b4658bf709aa9a181659f14b2803093b57b09451c

PS> docker run --rm alpine nslookup default-web
Server:         192.168.65.7
Address:        192.168.65.7:53

** server can't find default-web: NXDOMAIN

PS> docker rm -f default-web
default-web
```

---

### Step 7.2 — User-Defined Bridge (`app-net`) = Automatic DNS by Name

**Commands:**
```powershell
docker network create app-net
docker run -d --name web-backend --network app-net nginx:alpine
docker run --rm --network app-net alpine nslookup web-backend
docker run --rm --network app-net alpine wget -qO- http://web-backend
```

**Command Breakdown:**
- `docker network create app-net`: Creates your own private bridge network with Docker's embedded DNS server (`127.0.0.11`).
- `--network app-net`: Attaches both `web-backend` and our temporary `alpine` client to `app-net`.
- `nslookup web-backend`: Resolves the container name `web-backend` automatically to its private IP (`172.18.0.2`).
- `wget -qO- http://web-backend`: Fetches the webpage **container-to-container** using `http://web-backend` (no `-p` port published to Windows!).

**Output:**
```text
PS> docker network create app-net
8be9328eaa1a2c55dbcfbc227598a2e6ea223ee3aee30e3e3bfe5b19bdf8e33b

PS> docker run -d --name web-backend --network app-net nginx:alpine
11ad7614af1b4027e02a2e0ed503ac1fb9d4a3148814559f5df242796995800e

PS> docker run --rm --network app-net alpine nslookup web-backend
Server:         127.0.0.11
Address:        127.0.0.11:53

Non-authoritative answer:
Name:   web-backend
Address: 172.18.0.2

PS> docker run --rm --network app-net alpine wget -qO- http://web-backend
<!DOCTYPE html>
<html>
<head>
<title>Welcome to nginx!</title>
...
```

---

### Step 7.3 — Disconnect Network, Test `--network none` & Cleanup

**Commands:**
```powershell
docker network disconnect app-net web-backend
docker run --rm --network app-net alpine nslookup web-backend
docker run --rm --network none alpine ip addr
docker rm -f web-backend
docker network rm app-net
```

**Command Breakdown:**
- `docker network disconnect app-net web-backend`: Unplugs `web-backend` from `app-net` while it is still running — repeating `nslookup web-backend` now fails because they are no longer on the same network.
- `docker run --rm --network none alpine ip addr`: Runs a container with **zero** network card (`--network none`). `ip addr` shows only `1: lo` (`127.0.0.1`), no `eth0`.
- `docker rm -f web-backend` & `docker network rm app-net`: Cleans up the container and custom network.

**Output:**
```text
PS> docker network disconnect app-net web-backend
PS> docker run --rm --network app-net alpine nslookup web-backend
Server:         127.0.0.11
Address:        127.0.0.11:53

** server can't find web-backend: NXDOMAIN

PS> docker run --rm --network none alpine ip addr
1: lo: <LOOPBACK,UP,LOWER_UP> mtu 65536 qdisc noqueue state UNKNOWN qlen 1000
    link/loopback 00:00:00:00:00:00 brd 00:00:00:00:00:00
    inet 127.0.0.1/8 scope host lo
    inet6 ::1/128 scope host

PS> docker rm -f web-backend
web-backend
PS> docker network rm app-net
app-net
```

---

### Module 07 — Doubts & Answers

**Q1. What is happening in `docker run --rm --network app-net alpine nslookup web-backend`?**
1. `docker run --rm --network app-net alpine` launches a disposable `alpine` container on `app-net` (and deletes it with `--rm` right after).
2. Inside that container, `nslookup web-backend` asks DNS: *"What IP belongs to `web-backend`?"*
3. Look at the `Server:` line in your two outputs:
   - On **default `bridge`**: `Server: 192.168.65.7` (Docker Desktop's external DNS forwarder — doesn't know container names → `NXDOMAIN`).
   - On **user-defined `app-net`**: `Server: 127.0.0.11` (Docker's **embedded DNS server** — automatically knows every container on `app-net`, so it replied `web-backend -> 172.18.0.2`!).
4. That's also why `wget -qO- http://web-backend` worked immediately afterward, and why `disconnect` caused `127.0.0.11` to forget `web-backend`!

**Q2. Why do we check `web-backend` from inside `--network app-net`?**
- Think of `app-net` as a **private room (or private LAN)**: `web-backend` is inside `app-net` and did **not** expose any port (`-p`) to Windows or other networks.
- For `alpine` to see `web-backend` by name, `alpine` **must be on the same `app-net` network**. Containers on different networks (e.g., default `bridge` vs `app-net`) are isolated from each other — which is how you keep a database hidden from unrelated containers while letting your API talk to it.

---

## Module 08: Docker Compose

### Beginner-Friendly Theory — Why Docker Compose?
Up to now, we ran containers one by one with long `docker run` commands, creating networks (`docker network create`) and volumes (`docker volume create`) manually.
**Docker Compose** lets you describe your **entire multi-container app** (services, ports, networks, volumes, health checks, startup order) inside a single YAML file (`compose.yaml`), and start or stop everything with **one command**:
- **`Dockerfile`** = how to build **one** image.
- **`compose.yaml`** = how to wire and run **multiple containers together** (plus Compose automatically creates a project network so services can talk by **service name** like `http://web`!).

*(Lab file created at `project_structure/compose-demo/compose.yaml` with 2 services: `web` (`nginx:alpine`) + `writer` (`alpine:latest`) sharing volume `web-data`.)*

---

### Step 8.1 — Validate `compose.yaml` & Start the Multi-Container Stack

**Commands:**
```powershell
cd "C:\Users\admin\Desktop\G\libs\configs\p2\AWS-devops\4)docker\docker_interview_guide\project_structure\compose-demo"
docker compose config
docker compose up -d
docker compose ps
```

**Command Breakdown:**
- `docker compose config`: Checks `compose.yaml` for YAML syntax errors and shows the resolved config (notice `$$APP_MSG` turns into `$APP_MSG` for the container).
- `docker compose up -d`: Creates the project network (`compose-demo_default`), creates the `web-data` volume, starts `web`, waits until `web` passes its **healthcheck** (`condition: service_healthy`), and then starts `writer`!
- `docker compose ps`: Lists all containers belonging to this Compose project, their health status (`healthy`), and published ports (`8088->80`).

**Output:**
```text
PS> docker compose config
name: compose-demo
services:
  web: ... (ports 8088->80, volume web-data:/usr/share/nginx/html, healthcheck)
  writer: ... (depends_on web: service_healthy, volume web-data:/shared, APP_MSG)
networks:
  default:
    name: compose-demo_default
volumes:
  web-data:
    name: compose-demo_web-data

PS> docker compose up -d
[+] up 4/4
 ✔ Network compose-demo_default    Created                                                               0.0s
 ✔ Volume compose-demo_web-data    Created                                                               0.0s
 ✔ Container compose-demo-web-1    Healthy                                                               6.0s
 ✔ Container compose-demo-writer-1 Started                                                               6.0s

PS> docker compose ps
NAME                    IMAGE           COMMAND                   SERVICE   CREATED         STATUS                   PORTS
compose-demo-web-1      nginx:alpine    "/docker-entrypoint.…"    web       7 seconds ago   Up 6 seconds (healthy)   0.0.0.0:8088->80/tcp, [::]:8088->80/tcp
compose-demo-writer-1   alpine:latest   "sh -c 'echo \"<h1>$A…"   writer    7 seconds ago   Up Less than a second
```

---

### Step 8.2 — Verify Service-to-Service DNS, Shared Volume & Logs

**Commands:**
```powershell
docker compose logs writer
curl.exe -s http://localhost:8088
```

**Command Breakdown:**
- `docker compose logs writer`: Shows output from `writer`, which waited for `web` to become healthy, wrote `<h1>Hello from Docker Compose!</h1>` into the shared volume, and fetched `http://web` using Compose's automatic service-name DNS!
- `curl.exe -s http://localhost:8088`: Verifies `web` on Windows is now serving the HTML page written by `writer`!

**Output:**
```text
PS> docker compose logs writer
writer-1  | <h1>Hello from Docker Compose!</h1>

PS> curl.exe -s http://localhost:8088
<h1>Hello from Docker Compose!</h1>
```

---

### Step 8.3 — `down` (Keeps Volume) vs `down -v` (Deletes Volume)

**Commands:**
```powershell
docker compose down
docker volume ls | Select-String "web-data"
docker compose down -v
docker volume ls | Select-String "web-data"
cd "C:\Users\admin\Desktop\G\libs\configs\p2"
```

**Command Breakdown:**
- `docker compose down`: Stops & removes containers and the project network — **does NOT delete named volumes** (`web-data` stays safe!).
- `docker compose down -v`: Also deletes declared named volumes (`-v` = `--volumes`). *Never run `-v` carelessly on a real database!*

**Output:**
```text
PS> docker compose down
[+] down 3/3
 ✔ Container compose-demo-writer-1 Removed                                                               3.2s
 ✔ Container compose-demo-web-1    Removed                                                               0.4s
 ✔ Network compose-demo_default    Removed                                                               0.2s

PS> docker volume ls | Select-String "web-data"
(Note: `down` kept compose-demo_web-data; after `down -v`:)

PS> docker compose down -v
[+] down 1/1
 ✔ Volume compose-demo_web-data Removed                                                                  0.0s

PS> docker volume ls | Select-String "web-data"
(Empty — volume removed!)
```

---

### Module 08 — `compose.yaml` Line-by-Line & How `web` + `writer` Worked Together

#### How Did `nginx` (`web`) Get `alpine` (`writer`)'s Env Message?
Important detail: **`nginx` did NOT contact `alpine` directly for the env message!** Instead, they shared a disk volume, and `writer` contacted `web`:

```text
1. Compose creates shared network (compose-demo_default) + shared volume (web-data).
2. `web` (nginx:alpine) starts FIRST, mounts web-data at /usr/share/nginx/html,
   and passes its healthcheck (`Healthy` at 6.0s).
3. `writer` (alpine) was waiting on `condition: service_healthy`, so it starts NEXT,
   mounting the SAME web-data volume at /shared.
4. `writer` writes its $APP_MSG into `/shared/index.html` inside the shared volume.
   Because `/shared` and `/usr/share/nginx/html` point to the SAME volume,
   nginx's homepage immediately becomes `<h1>Hello from Docker Compose!</h1>`!
5. Finally, `writer` runs `wget -qO- http://web` (using Compose DNS `web` -> nginx),
   which prints `<h1>Hello from Docker Compose!</h1>` in `docker compose logs writer`.
```

#### Line-by-Line Walkthrough of `compose.yaml`

| Line(s) | YAML | Plain-English Meaning |
|---|---|---|
| `1` | `services:` | Starts the list of containers in this app (`web` and `writer`). |
| `2-3` | `web:` / `image: nginx:alpine` | Defines service #1 named `web` (also becomes its DNS hostname!) using `nginx:alpine`. |
| `4-5` | `ports: - "8088:80"` | Maps Windows `localhost:8088` → container port `80`. |
| `6-7` | `volumes: - web-data:/usr/share/nginx/html` | Attaches the shared `web-data` volume to nginx's HTML folder. |
| `8-12` | `healthcheck:` (`test`, `interval`, `timeout`, `retries`) | Every `5s`, runs `wget` inside `web` on `127.0.0.1`. Wait up to `3s`, retry `5` times. Marks `web` as `healthy` once `wget` succeeds. |
| `13` | `restart: unless-stopped` | Restarts `web` automatically if it crashes, unless manually stopped. |
| `15-16` | `writer:` / `image: alpine:latest` | Defines service #2 named `writer` using `alpine:latest`. |
| `17-19` | `depends_on: web: condition: service_healthy` | Do NOT start `writer` until `web` is not only started, but **`healthy`**. |
| `20-21` | `volumes: - web-data:/shared` | Mounts the **exact same `web-data` volume** inside `writer` at `/shared`. |
| `22-23` | `environment: APP_MSG: "Hello from Docker Compose!"` | Sets env var `$APP_MSG` inside `writer`. |
| `24-27` | `command: ["sh", "-c", "..."]` | Overrides alpine's default shell so it runs: (1) write `<h1>$APP_MSG</h1>` to `/shared/index.html` (`$$` escapes `$` so Compose passes `$APP_MSG` to the container), (2) fetch `http://web`, (3) `sleep 300` so the container stays `Up` for inspection. |
| `29-30` | `volumes: web-data:` | Declares the named volume `web-data` so Compose creates and manages it. |

---

## Module 09: Registries & Image Distribution

### Beginner-Friendly Theory — Where Do Images Live?
- A **Registry** is a remote (or local) server that stores and distributes Docker images — like GitHub, but for container images!
- Examples: **Docker Hub** (`docker.io`), **AWS ECR** (`<acct>.dkr.ecr.<region>.amazonaws.com`), **Azure ACR**, **Google Artifact Registry**.
- **Image naming rule:** `REGISTRY_HOST/NAMESPACE/REPOSITORY:TAG`
  - Example: `123456789012.dkr.ecr.eu-west-2.amazonaws.com/payments-api:1.4.2`
  - When you omit the registry host (`nginx:alpine`), Docker assumes `docker.io/library/nginx:alpine`.
- **Workflow (`tag` → `login` → `push` → `pull`):**
  1. Build or have a local image.
  2. `docker tag` it with the target registry URL (`localhost:5000/my-alpine:1.0`).
  3. `docker login` (for private registries like Docker Hub / AWS ECR).
  4. `docker push` uploads layers to the registry.
  5. Another server runs `docker pull` (or pins by immutable `@sha256:...` digest) to run the exact same artifact!

*(To practice real `push` and `pull` without needing a Docker Hub/AWS login, we will run an official local `registry:2` container on `localhost:5000`!)*

---

### Step 9.1 — Start a Local Private Registry & Push an Image

**Commands:**
```powershell
docker run -d --name local-registry -p 5000:5000 registry:2
docker tag alpine:latest localhost:5000/my-alpine:1.0
docker push localhost:5000/my-alpine:1.0
```

**Command Breakdown:**
- `docker run -d --name local-registry -p 5000:5000 registry:2`: Starts a real OCI/Docker registry server locally on port `5000`.
- `docker tag alpine:latest localhost:5000/my-alpine:1.0`: Tells Docker *where* this tag should be pushed (`localhost:5000` instead of Docker Hub!).
- `docker push localhost:5000/my-alpine:1.0`: Uploads the image layers + manifest to your local registry and prints its immutable `digest: sha256:...`.

**Output:**
```text
PS> docker run -d --name local-registry -p 5000:5000 registry:2
Unable to find image 'registry:2' locally
2: Pulling from library/registry
... (7 layers pulled) ...
Digest: sha256:a3d8aaa63ed8681a604f1dea0aa03f100d5895b6a58ace528858a7b332415373
Status: Downloaded newer image for registry:2
eb1a18c4843759eebb79c5baab68f14fbf8389250db8d14c0a465c9924c22750

PS> docker tag alpine:latest localhost:5000/my-alpine:1.0
PS> docker push localhost:5000/my-alpine:1.0
The push refers to repository [localhost:5000/my-alpine]
881fc932939e: Pushed
1.0: digest: sha256:0f49f331d9212aff11b932863be4eb01cdf962969aa86dab7d1ee21ac6f5f52b size: 1022
i Info → Not all multiplatform-content is present and only the available single-platform image was pushed
```

---

### Step 9.2 — Query the Registry API, Remove Local Copy & Pull Back

**Commands:**
```powershell
curl.exe -s http://localhost:5000/v2/_catalog
curl.exe -s http://localhost:5000/v2/my-alpine/tags/list
docker image rm localhost:5000/my-alpine:1.0
docker pull localhost:5000/my-alpine:1.0
docker image inspect --format "{{.RepoDigests}}" localhost:5000/my-alpine:1.0
```

**Command Breakdown:**
- `curl.exe -s http://localhost:5000/v2/_catalog`: Calls the Registry HTTP v2 API directly to list stored repositories (`{"repositories":["my-alpine"]}`).
- `curl.exe -s http://localhost:5000/v2/my-alpine/tags/list`: Lists all tags uploaded for `my-alpine` (`["1.0"]`).
- `docker image rm localhost:5000/my-alpine:1.0`: Untags the local copy, then `docker pull` fetches it back from `localhost:5000` (and skips re-downloading layer `881fc932939e` because `alpine:latest` already shares it locally!).
- `{{.RepoDigests}}`: Shows the pinned `localhost:5000/my-alpine@sha256:...` digest.

**Output:**
```text
PS> curl.exe -s http://localhost:5000/v2/_catalog
{"repositories":["my-alpine"]}

PS> curl.exe -s http://localhost:5000/v2/my-alpine/tags/list
{"name":"my-alpine","tags":["1.0"]}

PS> docker image rm localhost:5000/my-alpine:1.0
Untagged: localhost:5000/my-alpine:1.0

PS> docker pull localhost:5000/my-alpine:1.0
1.0: Pulling from my-alpine
Digest: sha256:0f49f331d9212aff11b932863be4eb01cdf962969aa86dab7d1ee21ac6f5f52b
Status: Downloaded newer image for localhost:5000/my-alpine:1.0
localhost:5000/my-alpine:1.0

PS> docker image inspect --format "{{.RepoDigests}}" localhost:5000/my-alpine:1.0
[localhost:5000/my-alpine@sha256:0f49f331d9212aff11b932863be4eb01cdf962969aa86dab7d1ee21ac6f5f52b]
```

---

### Step 9.3 — Cleanup Registry Demo

**Commands:**
```powershell
docker image rm localhost:5000/my-alpine:1.0
docker rm -f local-registry
docker image rm registry:2
```

**Output:**
```text
PS> docker image rm localhost:5000/my-alpine:1.0
Untagged: localhost:5000/my-alpine:1.0
Deleted: sha256:0f49f331d9212aff11b932863be4eb01cdf962969aa86dab7d1ee21ac6f5f52b

PS> docker rm -f local-registry
local-registry

PS> docker image rm registry:2
Untagged: registry:2
Deleted: sha256:a3d8aaa63ed8681a604f1dea0aa03f100d5895b6a58ace528858a7b332415373
```

---

### Module 09 — Doubts & Answers

**Q1. What happened in `docker run -d --name local-registry -p 5000:5000 registry:2`?**
- **`registry:2`** is Docker's official open-source **container registry server** packaged as a container image itself (like running a mini private Docker Hub / AWS ECR right on your laptop).
- Because `registry:2` wasn't on your machine yet, Docker automatically pulled its 7 layers from Docker Hub (`library/registry:2`) first.
- **`-d --name local-registry -p 5000:5000`** started that registry server in the background and exposed its HTTP v2 API (`localhost:5000` → container port `5000`).
- Docker trusts `localhost` over plain HTTP without login by default, so `docker push localhost:5000/my-alpine:1.0` uploaded `alpine`'s layer (`881fc932939e`) directly into that `local-registry` container!

---

## Module 10: Docker Security & Best Practices

### Beginner-Friendly Theory — Defense in Depth (Least Privilege)
By default, a container runs as **root (`uid=0`)** with several Linux kernel capabilities enabled and a writable root filesystem. If an attacker exploits a bug inside your app, you want to limit the blast radius ("defense in depth"):

| Control | What It Prevents | Flag / Instruction |
|---|---|---|
| **Non-root user** | Stops app code from running as `uid=0` (`root`) | `--user 1000:1000` or Dockerfile `USER app` |
| **Read-only rootfs** | Blocks attackers from modifying binaries/HTML on disk | `--read-only` (+ `--tmpfs` only where app *must* write) |
| **Drop capabilities** | Strips Linux kernel powers (like raw sockets / changing UIDs) | `--cap-drop=ALL` (+ `--cap-add=...` if needed) |
| **No `--privileged`** | Never give container full access to host hardware/devices | Avoid `--privileged` & never mount `/var/run/docker.sock` |
| **Resource limits** | Prevents one container from starving CPU/RAM (DoS) | `--memory=... --cpus=...` |
| **No secrets in image/env** | Stops passwords leaking via `docker history` / `inspect` | Use BuildKit `--secret` or a secret manager (Vault/SSM) |

---

### Step 10.1 — Root by Default vs Non-Root (`--user 1000:1000`)

**Commands:**
```powershell
docker run --rm alpine id
docker run --rm --user 1000:1000 alpine id
docker run --rm --user 1000:1000 alpine sh -c "touch /etc/hacked.txt"
```

**Command Breakdown:**
- `docker run --rm alpine id`: Shows the default user inside a container is `uid=0(root)`.
- `--user 1000:1000`: Forces the container to run as an unprivileged non-root UID/GID (`1000`).
- `touch /etc/hacked.txt`: Proves the non-root process gets `Permission denied` when trying to touch system files.

**Output:**
```text
PS> docker run --rm alpine id
uid=0(root) gid=0(root) groups=0(root),0(root),1(bin),2(daemon),3(sys),4(adm),6(disk),10(wheel),11(floppy),20(dialout),26(tape),27(video)

PS> docker run --rm --user 1000:1000 alpine id
uid=1000 gid=1000 groups=1000

PS> docker run --rm --user 1000:1000 alpine sh -c "touch /etc/hacked.txt"
touch: /etc/hacked.txt: Permission denied
```

---

### Step 10.2 — Read-Only Root Filesystem (`--read-only`) + `--tmpfs`

**Commands:**
```powershell
docker run --name ro-fail --read-only nginx:alpine
docker logs ro-fail
docker rm ro-fail
docker run -d --name ro-ok -p 8089:80 --read-only --tmpfs /var/cache/nginx --tmpfs /var/run nginx:alpine
curl.exe -I http://localhost:8089
docker exec ro-ok sh -c "echo 'hack' > /usr/share/nginx/html/index.html"
docker rm -f ro-ok
```

**Command Breakdown:**
- First run (`--read-only` alone): Fails immediately because nginx needs to write temp/PID files into `/var/cache/nginx` and `/var/run` — `docker logs ro-fail` reveals *exactly* which writable path it needed!
- Second run (`--read-only --tmpfs /var/cache/nginx --tmpfs /var/run`): Keeps the entire root filesystem locked read-only while giving nginx small in-memory `--tmpfs` folders only for those 2 runtime paths.
- `curl.exe -I http://localhost:8089`: Returns `200 OK`, while `echo 'hack' > ...` is blocked with `Read-only file system`!

**Output:**
```text
PS> docker run --name ro-fail --read-only nginx:alpine
...
2026/12/05 01:37:00 [emerg] 1#1: mkdir() "/var/cache/nginx/client_temp" failed (30: Read-only file system)

PS> docker logs ro-fail
...
2026/12/05 01:37:00 [emerg] 1#1: mkdir() "/var/cache/nginx/client_temp" failed (30: Read-only file system)

PS> docker rm ro-fail
ro-fail

PS> docker run -d --name ro-ok -p 8089:80 --read-only --tmpfs /var/cache/nginx --tmpfs /var/run nginx:alpine
600b0e292d8191f28ef69ee080adb1c1d0711df80067058bac68ac082114141f

PS> curl.exe -I http://localhost:8089
HTTP/1.1 200 OK
Server: nginx/1.31.10
...

PS> docker exec ro-ok sh -c "echo 'hack' > /usr/share/nginx/html/index.html"
sh: can't create /usr/share/nginx/html/index.html: Read-only file system

PS> docker rm -f ro-ok
ro-ok
```

---

### Step 10.3 — Drop All Linux Capabilities (`--cap-drop=ALL`) & Inspect Security Config

**Commands:**
```powershell
docker run --rm alpine grep CapEff /proc/self/status
docker run --rm --cap-drop=ALL alpine grep CapEff /proc/self/status
docker run -d --name sec-demo --user 1000:1000 --read-only --cap-drop=ALL --security-opt no-new-privileges --memory=128m --cpus=0.5 alpine sleep 60
docker inspect --format "User: {{.Config.User}} | ReadOnly: {{.HostConfig.ReadonlyRootfs}} | CapDrop: {{.HostConfig.CapDrop}} | SecurityOpt: {{.HostConfig.SecurityOpt}} | Privileged: {{.HostConfig.Privileged}}" sec-demo
docker rm -f sec-demo
```

**Output:**
```text
PS> docker run --rm alpine grep CapEff /proc/self/status
CapEff: 00000000a80425fb

PS> docker run --rm --cap-drop=ALL alpine grep CapEff /proc/self/status
CapEff: 0000000000000000

PS> docker run -d --name sec-demo --user 1000:1000 --read-only --cap-drop=ALL --security-opt no-new-privileges --memory=128m --cpus=0.5 alpine sleep 60
03d538802f3842c16a69b400170a6a9f7bc817e730cda42df2bfe45a37f7ffe4

PS> docker inspect --format "User: {{.Config.User}} | ReadOnly: {{.HostConfig.ReadonlyRootfs}} | CapDrop: {{.HostConfig.CapDrop}} | SecurityOpt: {{.HostConfig.SecurityOpt}} | Privileged: {{.HostConfig.Privileged}}" sec-demo
User: 1000:1000 | ReadOnly: true | CapDrop: [ALL] | SecurityOpt: [no-new-privileges] | Privileged: false

PS> docker rm -f sec-demo
sec-demo
```

---

### Module 10 — Doubts & Answers

**Q1. Explain `CapEff`, `sec-demo`, `docker inspect`, and `docker rm -f sec-demo` in simple terms:**
1. **What are Linux Capabilities & `grep CapEff /proc/self/status`?**
   - Think of `root` as having ~40 individual kernel superpowers (binding ports `<1024`, changing file owners, crafting raw network packets, etc.) instead of one giant "all-powerful" switch.
   - `/proc/self/status` is a Linux virtual file showing info about the running process (`grep`). **`CapEff`** ("Effective Capabilities") is a hex bitmask of which superpowers are ON:
     - Default container: `00000000a80425fb` (**14** default kernel capabilities ON).
     - With `--cap-drop=ALL`: `0000000000000000` (**0** kernel capabilities ON — completely stripped!). In production, you run `--cap-drop=ALL` and add back only what's needed (e.g. `--cap-add=NET_BIND_SERVICE`).
2. **`docker run -d --name sec-demo --user 1000:1000 --read-only --cap-drop=ALL --security-opt no-new-privileges --memory=128m --cpus=0.5 alpine sleep 60`:**
   - Combines **5 layers of defense** on a container sleeping for 60s so we can inspect it:
     - `--user 1000:1000`: Non-root user (not `uid=0`).
     - `--read-only`: Root disk cannot be modified.
     - `--cap-drop=ALL`: Zero Linux kernel capabilities.
     - `--security-opt no-new-privileges`: Blocks `setuid` binaries (`sudo`/`su`) inside the container from ever gaining root back.
     - `--memory=128m --cpus=0.5`: Cgroup limits so a bug can't starve the host.
3. **`docker inspect --format "..." sec-demo`:**
   - Audits all 5 security settings directly from Docker daemon JSON metadata (`Privileged: false` confirms `--privileged` is NOT enabled).
4. **`docker rm -f sec-demo`:**
   - Force-stops (`sleep 60` wouldn't exit for 60s) and removes `sec-demo`.

---

## Module 11: Troubleshooting & Production Operations

### Beginner-Friendly Theory — Systematic Debugging Checklist
When a container breaks in dev or production, don't guess — follow this exact 5-step order:
1. **`docker ps -a`**: Is it `Up`, `Exited (code)`, or `Restarting`?
2. **`docker logs --tail 100 <name>`**: What did the app print before dying?
3. **`docker inspect <name>`**: Check `State.ExitCode`, `State.OOMKilled`, `State.Health`, `Config.Env`, and `NetworkSettings`.
4. **`docker port <name>` / `docker network inspect`**: Check port mapping (`HOST:CONTAINER`) and whether containers share the right network.
5. **`docker stats --no-stream` / `docker system df`**: Check CPU/RAM pressure (`OOMKilled` = ExitCode `137`) and disk usage.

---

### Step 11.1 — Incident Drill 1: Container Is `Up`, Why Does `localhost:8090` Fail?

**Commands:**
```powershell
docker run -d --name broken-port -p 8090:8080 nginx:alpine
curl.exe -i http://localhost:8090
docker ps --filter "name=broken-port"
docker port broken-port
docker exec broken-port netstat -tln
docker rm -f broken-port
```

**Command Breakdown:**
- `docker run -d --name broken-port -p 8090:8080 nginx:alpine`: Simulates a classic bug — mapped host port `8090` to container port **`8080`**, while nginx actually listens on **`80`**!
- `curl.exe -i http://localhost:8090`: Fails (`Empty reply from server` / `Connection reset`) even though `docker ps` says **`Up`**!
- `docker port broken-port` vs `docker exec broken-port netstat -tln`: Compares what Docker forwarded (`8080/tcp`) against what port nginx is *actually* listening on inside (`0.0.0.0:80`) — immediately exposing the mismatch!

**Output:**
```text
PS> docker run -d --name broken-port -p 8090:8080 nginx:alpine
0f6c2c53115b5e7e04155d4faaa6c1c6862c6ba355d2b29a3fd5dec704db8813

PS> curl.exe -i http://localhost:8090
curl: (52) Empty reply from server

PS> docker ps --filter "name=broken-port"
CONTAINER ID   IMAGE          COMMAND                  CREATED          STATUS          PORTS                                         NAMES
0f6c2c53115b   nginx:alpine   "/docker-entrypoint.…"   23 seconds ago   Up 22 seconds   0.0.0.0:8090->8080/tcp, [::]:8090->8080/tcp   broken-port

PS> docker port broken-port
8080/tcp -> 0.0.0.0:8090
8080/tcp -> [::]:8090

PS> docker exec broken-port netstat -tln
Active Internet connections (only servers)
Proto Recv-Q Send-Q Local Address           Foreign Address         State
tcp        0      0 0.0.0.0:80              0.0.0.0:*               LISTEN
tcp        0      0 :::80                   :::*                    LISTEN

PS> docker rm -f broken-port
broken-port
```

**What this proves:**
- `broken-port` was `Up`, yet `curl` failed because Docker forwarded `8090 -> 8080` while nginx inside was only listening on `0.0.0.0:80`.

---

### Step 11.2 — Incident Drill 2: Out-Of-Memory Kill (`OOMKilled` / `ExitCode 137`)

**Commands:**
```powershell
docker run --name oom-demo --memory=16m --memory-swap=16m alpine sh -c 'a="x"; while :; do a="$a$a"; done'
docker inspect --format "Status: {{.State.Status}} | ExitCode: {{.State.ExitCode}} | OOMKilled: {{.State.OOMKilled}}" oom-demo
docker rm oom-demo
```

**Command Breakdown:**
- `--memory=16m --memory-swap=16m`: Caps total RAM + swap at `16 MiB`, then runs an infinite string-doubling loop (`a="$a$a"`) to exceed 16 MiB.
- `docker inspect --format ...`: Shows how Docker records a memory crash: **`ExitCode: 137`** (`128 + SIGKILL 9`) and **`OOMKilled: true`** — the key clue in production that a container hit its memory limit rather than a code crash!

**Output:**
```text
PS> docker run --name oom-demo --memory=16m --memory-swap=16m alpine sh -c 'a="x"; while :; do a="$a$a"; done'

PS> docker inspect --format "Status: {{.State.Status}} | ExitCode: {{.State.ExitCode}} | OOMKilled: {{.State.OOMKilled}}" oom-demo
Status: exited | ExitCode: 137 | OOMKilled: true

PS> docker rm oom-demo
oom-demo
```

---

### Step 11.3 — Production Disk Usage Audit (`docker system df`)

**Commands:**
```powershell
docker system df
```

**Command Breakdown:**
- `docker system df`: Shows a breakdown of disk space consumed by **Images**, **Containers**, **Local Volumes**, and **Build Cache**, plus how much is `RECLAIMABLE` (safe read-only audit; we don't blindly run `docker system prune -a --volumes`!).

**Output:**
```text
PS> docker system df
TYPE            TOTAL     ACTIVE    SIZE      RECLAIMABLE
Images          3         1         2.634GB   90.24MB (3%)
Containers      1         0         184.3kB   184.3kB (100%)
Local Volumes   5         4         776.8MB   3.856MB (0%)
Build Cache     16        0         28.97MB   98.92kB
```

---

## Module 12: Interview Questions & Final Capstone Lab

### Rapid-Fire Interview Cheat Sheet (60-Second Answers)

1. **Image vs Container:** Image = read-only layered template; Container = running/stopped instance with a temporary writable layer.
2. **Container vs VM:** Containers share the host Linux kernel (isolated via **namespaces** + limited via **cgroups**); VMs virtualize hardware and run a full guest OS + kernel.
3. **Architecture:** `docker` CLI → Engine API (`dockerd`) → `containerd` → OCI runtime (`runc`) + Registry.
4. **Tag vs Digest:** Tag (`:1.27`) is mutable; Digest (`@sha256:...`) is an immutable content hash.
5. **`COPY` vs `ADD`:** Use `COPY` for ordinary files; `ADD` also auto-extracts local tars and fetches URLs.
6. **`CMD` vs `ENTRYPOINT`:** `ENTRYPOINT` sets the main executable; `CMD` supplies default args (overridable after the image name in `docker run`).
7. **`EXPOSE` vs `-p`:** `EXPOSE` only documents the port; `-p HOST:CONTAINER` actually publishes it.
8. **Volume vs Bind Mount vs tmpfs:** Volume = Docker-managed persistent data; Bind mount = specific host path; tmpfs = RAM-only ephemeral storage.
9. **Default `bridge` vs User-Defined `bridge`:** User-defined networks provide isolation + automatic **embedded DNS (`127.0.0.11`)** by container name.
10. **Security Hardening:** Non-root (`USER` / `--user`), `--read-only` rootfs, `--cap-drop=ALL`, `--security-opt no-new-privileges`, resource limits (`--memory`, `--cpus`), no secrets in `ENV`/`ARG`/layers, never mount `/var/run/docker.sock`.
11. **`ExitCode 137` + `OOMKilled: true`:** Container exceeded its cgroup memory limit and was killed by the Linux kernel (`SIGKILL`).

---

### Step 12.1 — Final Capstone Drill (All Modules Combined)

This single drill combines **User-Defined Network + Named Volume (`:ro`) + Hardened Security Flags + Healthcheck + DNS/HTTP Verification**:

**Commands:**
```powershell
docker network create capstone-net
docker volume create capstone-data
docker run --rm -v capstone-data:/data alpine sh -c "echo '<h1>Capstone Passed!</h1>' > /data/index.html"
docker run -d --name web-cap --network capstone-net -p 8091:80 -v capstone-data:/usr/share/nginx/html:ro --read-only --tmpfs /var/cache/nginx --tmpfs /var/run --memory=128m --cpus=0.5 --health-cmd="wget -qO- http://127.0.0.1/ >/dev/null || exit 1" --health-interval=3s nginx:alpine
Start-Sleep -Seconds 5
docker inspect --format "Health: {{.State.Health.Status}} | ReadOnly: {{.HostConfig.ReadonlyRootfs}} | Mem: {{.HostConfig.Memory}}" web-cap
docker run --rm --network capstone-net alpine wget -qO- http://web-cap
curl.exe -s http://localhost:8091
docker rm -f web-cap
docker network rm capstone-net
docker volume rm capstone-data
```

**Command Breakdown:**
- `capstone-net` + `capstone-data`: Creates an isolated network and persistent volume.
- First `docker run --rm`: Seeds `index.html` into `capstone-data` and exits cleanly.
- `web-cap`: Runs `nginx:alpine` hardened (`--read-only`, `--tmpfs`, `--memory`, `--cpus`), reading `capstone-data` **read-only (`:ro`)**, with a live `--health-cmd` checked every `3s`.
- `Start-Sleep -Seconds 5`: Gives the healthcheck 5 seconds to turn `healthy` before `docker inspect` checks it.
- `wget -qO- http://web-cap` + `curl.exe -s http://localhost:8091`: Verifies both internal container DNS and external host port publishing, then cleans up cleanly!

**Output:**
```text
(Pending execution)
```
