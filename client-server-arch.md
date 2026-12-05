# Docker Client-Server Architecture (Beginner to Interview Ready)

## 1. Big Picture: Docker Is Two Separate Programs (Not One!)

When you run `docker run nginx:alpine`, the `docker` command you type does **not** create or run the container itself.

Docker uses a **Client-Server Architecture**:

```text
[ Docker CLI (Client) ]  ──── REST API ────▶  [ Docker Daemon (Server) ]
```

- **Client (`docker` CLI):** A lightweight remote-control program on your terminal (`windows/amd64` on your PC). It parses your command and sends an HTTP/REST API request.
- **Server (`dockerd` Daemon):** The background engine (`linux/amd64` inside Docker Desktop's Linux VM) that does all the heavy lifting: pulling images, building layers, and managing containers, networks, and volumes.

### Why This Matters on Windows
Containers share a **Linux kernel**. Because Windows does not have a Linux kernel, Docker Desktop runs a lightweight Linux VM (WSL 2) in the background:
- Your **CLI** runs on Windows (`OS/Arch: windows/amd64`).
- Your **Server/Daemon** runs inside that Linux VM (`OS/Arch: linux/amd64`).
- When Docker Desktop is **not** started yet, your CLI fails with:
  `open //./pipe/dockerDesktopLinuxEngine: The system cannot find the file specified.`
  because the Client has no running Server to talk to.

---

## 2. Full Architecture Diagram (What Talks to What)

```text
  YOUR TERMINAL (Windows)
  ┌──────────────────────────────────────────┐
  │  Docker CLI (`docker`)                   │
  │  OS/Arch: windows/amd64                  │
  │  Context: desktop-linux *                │
  └────────────────────┬─────────────────────┘
                       │
                       │  Engine REST API (JSON over HTTP)
                       │  via Windows Named Pipe:
                       │  npipe:////./pipe/dockerDesktopLinuxEngine
                       ▼
  DOCKER DESKTOP LINUX VM (OS/Arch: linux/amd64)
  ┌────────────────────────────────────────────────────────────┐
  │  1. Docker Daemon (`dockerd` - Engine 29.7.2)              │
  │     - Exposes REST API                                     │
  │     - Manages Images, Networks, Volumes, Builds            │
  │     - Pulls/pushes images from/to Registry (Docker Hub)    │
  └────────────────────┬───────────────────────────────────────┘
                       │  gRPC
                       ▼
  │  2. `containerd` (v2.2.5)                                  │
  │     - Manages container lifecycle (start, stop, pause)     │
  │     - Handles image transfer & unpacking layers            │
  └────────────────────┬───────────────────────────────────────┘
                       │  OCI Runtime Spec
                       ▼
  │  3. OCI Runtime (`runc` 1.3.6)                             │
  │     - Talks directly to the Linux kernel                   │
  │     - Creates Namespaces (isolation: PID, NET, MNT, UTS)   │
  │     - Applies cgroups (limits: --memory, --cpus)           │
  │     - Starts PID 1 process inside container                │
  └────────────────────┬───────────────────────────────────────┘
                       │
                       ▼
  ┌────────────────────────────────────────────────────────────┐
  │  Running Container Process (e.g. nginx master = PID 1)     │
  └────────────────────────────────────────────────────────────┘
                       ▲
                       │  Pull / Push Images (HTTPS)
  ┌────────────────────┴───────────────────────────────────────┐
  │  Container Registry (Docker Hub, AWS ECR, localhost:5000)  │
  └────────────────────────────────────────────────────────────┘
```

---

## 3. How the Client Finds the Server (`docker context ls`)

Because Client and Server are separate, **one CLI** can talk to **different Docker servers** (your local PC, WSL, or a remote AWS/Linux server over SSH).

```text
PS> docker context ls
NAME              DESCRIPTION                             DOCKER ENDPOINT
default           Current DOCKER_HOST based config        npipe:////./pipe/docker_engine
desktop-linux *   Docker Desktop                          npipe:////./pipe/dockerDesktopLinuxEngine
```

- The `*` marks the active endpoint (`desktop-linux`).

| Environment | How CLI Talks to Daemon |
|---|---|
| **Windows Docker Desktop** | Windows Named Pipe (`npipe:////./pipe/dockerDesktopLinuxEngine`) |
| **Linux (local)** | Unix Socket (`/var/run/docker.sock`) |
| **Remote Server** | `ssh://user@host` or `tcp://...` (TLS) |

---

## 4. Step-by-Step: What Happens When You Run `docker run -d --name web -p 8081:80 nginx:alpine`?

1. **`docker` CLI (Client)** parses `-d`, `--name`, `-p 8081:80`, and `nginx:alpine`.
2. **CLI** sends `POST /containers/create` + `POST /containers/{id}/start` REST API requests over `//./pipe/dockerDesktopLinuxEngine` to `dockerd`.
3. **`dockerd`** checks local cache (`overlayfs`) for `nginx:alpine`. If missing, `dockerd` pulls the read-only layers from the **Registry**.
4. **`dockerd`** configures the `bridge` network, assigns an IP, sets up the port forwarding rule (`8081 -> 80`), and creates an empty writable layer on top of `nginx:alpine`'s read-only layers.
5. **`dockerd`** asks **`containerd`** to create and start the container.
6. **`containerd`** invokes **`runc`** (the OCI runtime).
7. **`runc`** instructs the **Linux kernel** to set up:
   - **Namespaces** (isolating *what* the container sees: PID 1, hostname, network, mounts)
   - **cgroups** (enforcing *how much* CPU/RAM the container can use)
8. **`runc`** starts `nginx` as **PID 1** inside the container and exits; `containerd-shim` stays attached to track status and exit codes.
9. **`dockerd`** returns the 64-character Container ID to your CLI, which prints it and gives back your PowerShell prompt.

---

## 5. Proof From Our Lab Commands

- **`docker version`** showed **two** separate blocks:
  - `Client: OS/Arch: windows/amd64` (your PowerShell CLI)
  - `Server: Engine 29.7.2 | OS/Arch: linux/amd64 | containerd v2.2.5 | runc 1.3.6`
- **`docker exec arch-demo ps aux`** showed nginx as **`PID 1`** inside the container, while **`docker inspect --format "{{.State.Pid}}" arch-demo`** showed **`PID: 394`** inside the Linux VM — proving namespace translation!

---

## 6. Interview Summary (60-Second Answer)

> "Docker uses a client-server architecture. The Docker CLI is a client that sends REST API calls—over a Unix socket, Windows named pipe, or SSH/TCP—to the Docker daemon (`dockerd`). `dockerd` manages images, networks, and volumes and delegates container lifecycle to `containerd`, which uses an OCI runtime like `runc` to configure Linux namespaces (isolation) and cgroups (resource limits) and launch the container process. Images are stored and distributed through container registries like Docker Hub or AWS ECR."
