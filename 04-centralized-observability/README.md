# 4 · Centralized Observability with Loki, Promtail, and Grafana

> Added the missing visibility layer to a small LLM application — structured JSON logging in the backend, a Loki + Promtail + Grafana stack deployed alongside it via Docker Compose, a four-panel dashboard, and an alert rule that fires when the AI-API error rate breaches its threshold.

---

## What it is

This case study takes VoicePolish — the same single-tenant speech-to-text application from [section 1](../01-multi-service-containerization/) — and adds production-style observability on top of it. By the end the application emits structured JSON events for every external AI-API call, those events flow into Loki via Promtail, and Grafana renders a four-panel dashboard plus a rolling-window alert.

The work was scoped at "demonstrate the pattern end to end on a single host," not "stand up a fleet-scale observability platform." Everything in the stack runs in the same Compose project as the application itself.

---

## Why I built it this way

Before this change, the only way to see what was happening inside the backend was `docker compose logs backend`. That works for one developer staring at one terminal, but it falls apart the moment you ask any of these questions:

- What is the AI-API error rate over the last hour?
- Did latency get worse this week, and from which provider?
- Show me every failed call yesterday with its error message.
- Alert me when error rate goes above 10%.

`grep` and timestamps can answer the first three if you have an afternoon. None of them answer the fourth.

Three design constraints shaped the choices that followed:

**Constraint 1 — Structured events, not free-form English.** Centralized logging is only as useful as the data feeding it. A pile of free-form sentences is hard to aggregate; a stream of single-line JSON events is trivial. The backend was changed to emit a uniform `event="ai_api.call"` schema on every external call, so a single LogQL query can compute call volume, error rate, or latency without any string parsing.

**Constraint 2 — Loki over Elasticsearch.** For a single-application lab, Loki's "index labels, not log bodies" design is the right trade-off: about an order of magnitude cheaper to run than Elasticsearch, at the cost of slower full-text search. Full-text search isn't the bottleneck for an LLM ops dashboard — aggregating numeric fields is.

**Constraint 3 — Same Compose project as the application.** The observability stack lives in the same `docker-compose.yml` as the backend it watches. New developers get the whole environment — app, logging, dashboards — from a single `docker compose up`. The alternative (a separate Compose project, or worse, a separately-provisioned VM) raises the activation cost of using the dashboards.

---

## Architecture

The Compose stack now has five services. The application services (backend + nginx) are the same ones from section 1; the three new services are the observability stack.

```mermaid
graph LR
    Browser[👤 Browser]
    Nginx[nginx<br/>:8080]
    Backend[FastAPI backend<br/>structured JSON logs to stdout]
    DockerD[Docker daemon<br/>captures container stdout]
    Promtail[Promtail<br/>queries via docker.sock<br/>read-only]
    Loki[(Loki<br/>label-indexed log store)]
    Grafana[Grafana<br/>:3000]
    User2[👤 Operator]

    Browser -->|HTTP| Nginx
    Nginx --> Backend
    Backend -.stdout.-> DockerD
    Promtail -->|reads container logs| DockerD
    Promtail -->|push| Loki
    Grafana -->|LogQL queries| Loki
    User2 -->|dashboards + alerts| Grafana

    style Backend fill:#3776AB,stroke:#fff,color:#fff
    style Promtail fill:#F46800,stroke:#fff,color:#fff
    style Loki fill:#F9B233,stroke:#000,color:#000
    style Grafana fill:#F46800,stroke:#fff,color:#fff
```

| Service | Image | Role | Exposed to host? |
|---------|-------|------|------------------|
| `promtail` | `grafana/promtail:3.6.11` | Discovers containers through the Docker socket and tails their stdout. Attaches labels (`compose_service`, `container`, `stream`) so queries can scope to one app cleanly. No per-service config — new containers are picked up automatically. | No |
| `loki` | `grafana/loki:3.7.2` | Stores log lines plus their labels. Single-binary deployment, on-disk storage for the lab. | No |
| `grafana` | `grafana/grafana:13.0.1` | Queries Loki, renders dashboards, evaluates alert rules. Provisioning config registers Loki as a datasource on first boot. | Yes — `:3000` |

A few things worth calling out:

- **Only Grafana is reachable from the host.** Promtail and Loki are internal-only — Grafana hits Loki over the Compose network, nothing outside the host can reach either. This matches how a production deployment would be fronted by a proxy / SSO layer rather than exposing the log store directly.
- **Promtail mounts the Docker socket read-only.** Promtail needs the socket for container discovery, but it has no reason to write to it. Read-only mount limits blast radius if the container is ever compromised — the same pattern used for the nginx config in [section 1](../01-multi-service-containerization/).
- **Grafana is provisioned, not clicked.** The Loki datasource is declared in `observability/grafana/provisioning/datasources/loki.yml` and registered on first boot. A volume-blown Grafana comes back with its datasource intact.

---

## Implementation highlights

### Structured logging — the part that matters

The backend's two external API calls (Whisper for transcription, Claude for polishing) now emit a uniform event:

```json
{
  "timestamp": "2026-05-21T14:32:08",
  "logger": "app.services.polish_service",
  "level": "INFO",
  "message": "ai_api.call",
  "event": "ai_api.call",
  "provider_type": "llm",
  "provider": "anthropic",
  "model": "claude-haiku-4-5-20251001",
  "mode": "clean",
  "status": "success",
  "duration_ms": 919,
  "input_tokens": 89,
  "output_tokens": 37,
  "output_chars": 137
}
```

A few choices worth flagging:

- **`event="ai_api.call"`, not `"llm.call"`.** Whisper is a speech-to-text model, not strictly an LLM. Lumping both under `ai_api.call` and adding a `provider_type` field (`llm` vs `speech_to_text`) keeps room for image generation, embeddings, or anything else the same shape.
- **Same schema for success and failure.** Failures add `error_type` and a truncated `error_message`; everything else is identical. One query can compute error rate; another can chart latency on success only.
- **No payloads in logs.** The size of the audio in bytes and the character count of the output are recorded; the audio and the transcript text are not. Logs leak. User content shouldn't.
- **Token counts when available.** Included from Anthropic's `usage` block. Lays the groundwork for a future cost-tracking dashboard without changing the log format.

The logger setup itself lives in `backend/app/core/logging_config.py`. It installs `python-json-logger`'s `JsonFormatter` on the root logger and clears uvicorn's three internal loggers so their messages also come out as JSON, not pretty-printed. That detail matters: if uvicorn's startup banner is plain text and the application's logs are JSON, downstream parsers choke on every other line.

### LogQL — the queries behind the dashboard

LogQL is Loki's query language. A few real examples from the dashboard:

**Calls per minute, broken down by provider type:**
```logql
sum by (provider_type) (
  count_over_time(
    {compose_service="backend"} | json | event="ai_api.call" [1m]
  )
)
```

**Error rate over the last 5 minutes:**
```logql
100 * (
  (sum(count_over_time({compose_service="backend"} | json | event="ai_api.call" | status="error" [5m])) or vector(0))
  /
  sum(count_over_time({compose_service="backend"} | json | event="ai_api.call" [5m]))
)
```

The `or vector(0)` is load-bearing. Without it a five-minute window with zero errors returns an empty vector, not zero, and `empty / N = empty` — the panel renders "No data" instead of `0%`. See Lessons Learned.

**P95 latency per provider:**
```logql
quantile_over_time(
  0.95,
  {compose_service="backend"} | json | event="ai_api.call" | unwrap duration_ms [5m]
) by (provider)
```

`unwrap duration_ms` lets LogQL treat the JSON field as a number instead of a string. Without it `quantile_over_time` has nothing numeric to compute on.

### The dashboard

Four panels, in order of "how often I would actually look at this":

1. **AI API calls per minute** — time series, one line per `provider_type`. Tells you whether traffic is flowing at all.
2. **Total AI API calls (last 1h)** — single big number. The dashboard's at-a-glance health check.
3. **Error rate % (5-min rolling)** — time series, error count over total. The thing alerts fire on.
4. **API latency p50/p95 (ms)** — time series, one line per provider × per quantile. Catches "Claude got slow this morning" before users complain.

The dashboard is UI-managed and persisted in the `grafana_data` volume; exporting to JSON and committing it alongside the datasource config is a natural next step toward fully dashboard-as-code.

### Alerting

One alert rule: **`High AI API error rate`**, in the `voicepolish-alerts` folder, evaluated every minute by the `ai-api-monitoring` group. It uses the same error-rate query as the dashboard, with `WHEN QUERY IS ABOVE 10` and a two-minute pending period — meaning the threshold has to hold for two consecutive evaluations before the alert fires. That is deliberately conservative: a single transient spike from a momentary API blip should not page anyone.

The contact point is `empty` for now — alerts surface in Grafana's Alerting UI but do not dispatch email or Slack messages. Wiring real notifications takes either an SMTP block in the Grafana config or a webhook URL from Slack/Discord; both are five-minute additions when this moves out of the lab.

---

## What it looks like running

The dashboard, populated by traffic from the running application:

![Grafana dashboard titled 'VoicePolish AI Observability'. Four panels arranged in a 2x2 grid. Top-left, 'AI API calls per minute' — a time-series chart with two series (provider_type=llm in green, provider_type=speech_to_text in yellow), showing bursts of activity peaking at 2-3 calls per minute over a 15-minute window. Top-right, 'Total AI API calls (last 1h)' — a stat panel showing '14' as the single big number with an area-chart sparkline behind it. Bottom-left, 'Error rate % (5min rolling)' — a time series with a green line climbing from 0% to roughly 60% over the window, reflecting the BROKEN_KEY fault injection used to validate the alert path. Bottom-right, 'API latency p50/p95 (ms)' — four series (p50/p95 for anthropic and openai providers) all between 1000 and 4000 ms.](images/grafana-dashboard.PNG)

To verify the alert path actually works end to end, I temporarily corrupted the Anthropic API key to force a wave of `401 AuthenticationError` responses. The Loki query, the dashboard panel, and the alert evaluation all picked it up exactly as designed:

![Grafana Alerting rule view for 'High AI API error rate'. Breadcrumb: Alerting > voicepolish-alerts > ai-api-monitoring > High AI API error rate. The rule header shows a red 'Firing' badge next to the rule name, with the subtitle 'AI API error rate above 10%'. The 'Query and conditions' section shows the full LogQL query (the same error-rate expression documented above) running against Loki over a 10-minute window. The graph below it shows a green series rising from 0 to roughly 50 over a 10-minute span, crossing the red 10-threshold line around minute 7. The Threshold condition (C) reads 'Is above 10', and the result row shows 'Series 1 ... Firing'. Right-hand panel confirms: Pending period 2m, Evaluation interval Every 1m, Contact point empty (alerts surface in Grafana UI but no email/Slack dispatch yet).](images/alert-firing.PNG)

That kind of fault injection is the only honest way to know an alerting setup is real. Building a dashboard that "should" show the right number is not the same thing as proving it does.

---

## Lessons learned

**`docker compose restart` does not reload `env_file`.** When verifying the alert path, I changed an API key in `.env` and ran `docker compose restart backend` expecting the new value to take effect. It did not — the container kept reading the old key for four consecutive test rounds, which sent me down a long debugging path looking for caching layers that did not exist. The container's environment variable set is frozen at *creation* time from `env_file`; restarting the process inside the container does not re-read the file. The working incantation is `docker compose stop <svc> && docker compose up -d <svc>`, which destroys the container and recreates it from the current `env_file`. The lesson generalizes: `restart` re-runs the main process; everything that happens at container creation (env, network attach, volume mount) only re-runs on `up`.

**Promtail and Loki ship from the same repo but version independently.** My first `docker-compose.yml` pinned `loki:3.7.2` and `promtail:3.7.2` after verifying Loki's latest tag. The Promtail pull failed: `not found`. Promtail entered extended maintenance some releases back and is pinned at `3.6.11`; Loki kept moving. The trap is the shared monorepo — it suggests "these two ship together," and a lot of LLM-suggested compose files lean on that assumption. The lesson generalizes beyond Loki: any time two dependencies share a publisher (Promtail/Loki, AWS provider major versions across resources, Django/DRF), independently verify each tag — do not infer one from the other.

**Empty vectors are not zero in LogQL.** The error-rate panel returned "No data" instead of `0%` whenever there were no calls *and* no errors in the window. Cause: `sum(count_over_time({...} | status="error" [5m]))` returns an *empty vector* when nothing matches, not the scalar `0`. The division `empty / N` propagates emptiness, and the panel has no value to render. The fix is `(... or vector(0))` to coerce the missing case to zero. This is strict typing being a feature in a large setup — you do not want fake zeros polluting aggregation across thousands of services — but it surprises everyone the first time their "error rate" panel goes blank when the answer is just "zero."

---

## What I would do differently at scale

| Concern | Lab choice | Production-ish next step |
|---|---|---|
| Log storage | Local filesystem volume | S3 / GCS backend with retention by class |
| Retention | Single tier, fixed window | Hot/cold tiering, longer cold retention |
| Authentication | Single admin user, password in `.env` | OAuth / SSO, no shared admin account |
| Alerting destination | `empty` contact point | Slack webhook (5 min) or SMTP (10 min) |
| Dashboard provisioning | UI-managed, lives in volume | JSON exported, version-controlled alongside the datasource config |
| Trace correlation | None | OpenTelemetry with request IDs threaded through logs |
| Metrics | None | Prometheus + `/metrics` endpoint on the backend |

None of these are hard to add; they are out of scope for "demonstrate the observability pattern end to end."
