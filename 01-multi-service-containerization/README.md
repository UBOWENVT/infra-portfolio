# 1 · Multi-Service Containerization with Docker Compose

> Took a single-process FastAPI app and turned it into a multi-service stack — backend behind an nginx reverse proxy, a multi-stage Dockerfile that keeps the runtime image lean, and a one-command local startup that mirrors the topology of production.

---

## What it is

VoicePolish, the application this case study is built around, is a speech-to-text web app I designed and operate ([live demo](https://voice-polish-nine.vercel.app/)). Its production deployment is split across two providers — frontend on Vercel, backend on Railway — which works well in production but is awkward to run locally: a developer would have to start two separate processes, configure two URLs, and remember that the production setup uses an nginx-style reverse proxy that the local dev setup does not have.

This case study collapses that split-provider topology onto a single host with Docker Compose. One command — `docker compose up` — brings up the full stack (frontend + backend + reverse proxy + persistent storage) on a developer's laptop in a way that exercises the same code paths as production.

---

## Why I built it this way

Three design constraints shaped the choices:

**Constraint 1 — Production parity over local convenience.** A common local-dev setup is "run `uvicorn` directly, open the HTML file in a browser." It works, but it bypasses things production actually does: the reverse proxy that routes `/api/*` to the backend, the same database path the production volume uses, the same environment-variable contract. Bugs that only appear under a reverse proxy (CORS quirks, trailing-slash differences, request-size limits) are invisible until production. The Compose stack runs the production topology locally so those bugs surface during development.

**Constraint 2 — Lean runtime images.** The naive Dockerfile installs `pip` and all its build tooling, NLTK data downloads, and the application code into a single layer. The resulting image is large and includes a lot of attack surface that the running app never uses. A multi-stage build splits this in two — a fat builder stage that does the installation, and a slim runtime stage that copies only the final artifacts. The runtime image carries no pip, no build leftovers, no cached wheels.

**Constraint 3 — One command, no extra setup steps.** Compose was chosen over hand-written `docker run` invocations because the project has more than one service (backend, nginx, and later Loki/Promtail/Grafana in section 4). Coordinating them with shell scripts is fragile; Compose handles networking, named volumes, and service ordering declaratively.

---

## Architecture

The Compose stack runs three primary services on a shared Docker network. For this case study I am hiding the observability stack (covered in [section 4](../04-centralized-observability/)) so the diagram stays focused.

```mermaid
graph LR
    Browser[👤 Browser<br/>localhost:8080]
    Nginx[nginx:alpine<br/>reverse proxy + static host]
    Backend[FastAPI backend<br/>multi-stage Python 3.12-slim]
    Volume[(voicepolish_data<br/>named volume<br/>SQLite)]

    Browser -->|HTTP :8080| Nginx
    Nginx -->|/api/*, /health<br/>→ backend:8000| Backend
    Nginx -.->|else: static files<br/>from mounted volume| Static[/frontend/VoicePolish.html/]
    Backend --> Volume

    style Nginx fill:#009688,stroke:#fff,color:#fff
    style Backend fill:#3776AB,stroke:#fff,color:#fff
    style Volume fill:#003B57,stroke:#fff,color:#fff
```

| Service | Image | Role | Exposed to host? |
|---------|-------|------|------------------|
| `nginx` | `nginx:alpine` | Reverse proxy for `/api/*` and `/health`; static file server for the single-file HTML frontend | Yes — `:8080` |
| `backend` | locally built from `backend/Dockerfile` | FastAPI on uvicorn; owns the database and all external API keys | No — internal only |
| `voicepolish_data` (volume) | n/a | Named Docker volume mounted at `/data` inside the backend container; holds the SQLite database file | n/a |

Two things worth calling out about this layout:

- **The backend is not exposed to the host.** Only nginx publishes a port. Every request from the browser hits nginx first, and nginx decides whether to serve a static file or proxy to the backend. This mirrors the production split (Vercel serves static, Railway runs backend) while still letting the local stack run on one machine.
- **The database lives in a named volume, not a bind mount.** Named volumes are managed by Docker and survive `docker compose down`; bind mounts to the host filesystem couple the container to a specific host path. For a stateful service whose data should persist across container restarts but is not meant to be hand-edited by developers, a named volume is the right default.

---

## Implementation highlights

### Multi-stage Dockerfile

The backend image is built in two stages. The builder installs everything; the runtime stage copies only what is needed to run.

```dockerfile
# ─── Stage 1: builder ────────────────────────────────────────────────────────
FROM python:3.12-slim AS builder

WORKDIR /app

COPY requirements.txt .
RUN pip install --no-cache-dir --upgrade pip && \
    pip install --no-cache-dir -r requirements.txt

# Pre-download NLTK data into the builder's HOME so first-request
# downloads don't hit the network at runtime.
RUN python -c "import nltk; \
    nltk.download('punkt_tab', quiet=True); \
    nltk.download('stopwords', quiet=True)"


# ─── Stage 2: runtime ────────────────────────────────────────────────────────
FROM python:3.12-slim AS runtime

WORKDIR /app

# Cherry-pick from builder:
#   1. site-packages — used by `import` statements
#   2. /usr/local/bin — CLI launcher scripts (uvicorn, pip, etc.)
#   3. NLTK data — pre-downloaded so /opt is hot
COPY --from=builder /usr/local/lib/python3.12/site-packages \
                    /usr/local/lib/python3.12/site-packages
COPY --from=builder /usr/local/bin /usr/local/bin
COPY --from=builder /root/nltk_data /root/nltk_data

# Application code last — changes most often, so this layer is what
# gets rebuilt during normal development. The heavy site-packages
# COPY above stays cached.
COPY app/ ./app/

EXPOSE 8000

CMD ["uvicorn", "app.main:app", "--host", "0.0.0.0", "--port", "8000"]
```

Two of these lines have a subtle history — see Lessons Learned below.

### Compose service definition (excerpt)

```yaml
services:
  backend:
    build:
      context: ./backend
      dockerfile: Dockerfile
    image: voicepolish-backend:local
    env_file:
      - ./backend/.env
    environment:
      DATABASE_URL: "sqlite:////data/voicepolish.db"
      ALLOWED_ORIGINS: "http://localhost:8080,http://127.0.0.1:8080"
    volumes:
      - voicepolish_data:/data
    restart: unless-stopped

  nginx:
    image: nginx:alpine
    ports:
      - "8080:80"
    volumes:
      - ./frontend:/usr/share/nginx/html:ro
      - ./nginx/nginx.conf:/etc/nginx/conf.d/default.conf:ro
    depends_on:
      - backend
    restart: unless-stopped

volumes:
  voicepolish_data:
```

The `:ro` (read-only) flag on the nginx volume mounts is small but worth noting — nginx never needs to write to its config or to the static files, and read-only mounts limit blast radius if the container is ever compromised. The same principle shows up again in section 4 when Promtail mounts the Docker socket read-only.

### nginx reverse-proxy config

The reverse proxy has two responsibilities: forward `/api/*` (and `/health`) to the backend container, and serve everything else as a static file from the mounted frontend directory.

```nginx
server {
    listen 80;

    location /api/ {
        proxy_pass http://backend:8000;
        proxy_http_version 1.1;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;

        # Whisper accepts multi-megabyte audio uploads; the default
        # nginx 1m limit would 413 a long recording.
        client_max_body_size 50m;
    }

    location = /health {
        proxy_pass http://backend:8000/health;
    }

    location / {
        root /usr/share/nginx/html;
        index VoicePolish.html;
        try_files $uri $uri/ /VoicePolish.html;
    }
}
```

The hostname `backend` in `proxy_pass http://backend:8000` is resolved by Docker's built-in DNS — it points at the `backend` service in the same Compose project. No hard-coded IPs, no extra service-discovery setup.

---

## What it looks like running

The full stack starts with one command:

```console
$ docker compose up -d
[+] Running 3/3
 ✔ Network voicepolish_default      Created
 ✔ Container voicepolish-backend    Started
 ✔ Container voicepolish-nginx      Started
```

`docker compose ps` shows the running stack — the full Compose project including the observability services from [section 4](../04-centralized-observability/):

![docker compose ps output showing five services all Up: voicepolish-backend, voicepolish-grafana, voicepolish-loki, voicepolish-nginx, voicepolish-promtail. Only nginx (port 8080) and grafana (port 3000) publish ports to the host; backend, loki, and promtail are internal-only.](images/compose-up.PNG)

The application is then live at `http://localhost:8080`, with the same `/api/*` → backend routing the production deployment uses on Railway:

![VoicePolish UI loaded in the browser at localhost:8080. The header shows a green "BACKEND ONLINE" status pill, confirming that nginx successfully proxied the /health request to the backend container. The two-column UI — "01 — CAPTURE" with a Start Recording button on top, "02 — REFINE" with five polishing modes (Clean up, Formal, Casual, Bullet points, Summary) below — renders entirely from static files served by nginx from the mounted frontend volume.](images/voicepolish-ui.PNG)

---

## Lessons learned

**Multi-stage builds: copying `site-packages` is not enough.** My first multi-stage Dockerfile copied only `/usr/local/lib/python3.12/site-packages` from the builder to the runtime stage. The container started, then immediately crashed with `executable file not found in $PATH` when the `CMD ["uvicorn", ...]` line ran. Cause: `pip install uvicorn` installs *two* things — the importable Python package (used by `import uvicorn`) lives in `site-packages`, but the CLI launcher script (`/usr/local/bin/uvicorn`, used when the shell invokes `uvicorn` by name) lives in `/usr/local/bin`. Copying one without the other leaves CLI tools broken. The fix is the three-copy pattern in the Dockerfile above: site-packages **and** `/usr/local/bin` **and** any pre-downloaded data directories.

---

## What I would do differently at scale

This Compose stack is a single-host setup. To take the same architecture to fleet scale I would change three things:

- **Replace SQLite with PostgreSQL.** A named Docker volume on a single host is a single point of failure and a single-writer bottleneck. Postgres on a managed service (or an operator on Kubernetes) is the right next step.
- **Replace `depends_on` with proper healthchecks** so the reverse proxy never returns 502 to a real user during a rolling deploy.
- **Replace the local Compose file with a Helm chart (or Kustomize overlay) and a real reverse proxy fronting multiple backend replicas.** The Compose topology becomes the development inner loop; the production deployment becomes a managed Kubernetes cluster with the same service shape but horizontally scaled.

These changes are out of scope for the case study but flagged here to make the bridge from "small lab" to "production-scale" explicit.
