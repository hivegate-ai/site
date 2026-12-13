---
title: "Run Agno AgentOS in Docker: image, Compose and what it needs"
description: "Is Agno AgentOS available in Docker? Yes: Agno's agentos-docker template builds it. What it needs: Postgres, no Redis for one replica, ports and env."
date: 2026-12-07
---

Yes, you can run Agno's AgentOS in Docker, and Agno maintains the way to do it: the [agentos-docker](https://github.com/agno-agi/agentos-docker) template, documented in Agno's docs as [AgentOS on self-hosted Docker](https://docs.agno.com/deploy/templates/docker/overview). You don't pull a ready-made AgentOS image. You clone the template, and `docker compose up --build` builds the API image from its `Dockerfile`, with your agents inside it. The only image it pulls is `agnohq/pgvector:18` for Postgres. It needs Postgres. It doesn't need Redis until you run more than one API container.

This post covers what the template runs, what each part is for, the commands for a local and a production start, and the settings that trip people up. It's written from the template as of its 2026-10-31 commit, which pins `agno==3.1.12`. The template has moved since: on 2026-12-11 it went to `agno==3.3.3` and added platform-management agents, a durable job queue in Postgres and setup skills for coding agents. The parts this post covers haven't changed: you build your own image, Postgres is required, and Redis comes in only with a second API instance.

## Deploy an Agno agent in 3 steps

1. `git clone https://github.com/agno-agi/agentos-docker agent-platform`, then `cp example.env .env` and set `OPENAI_API_KEY`.
2. Put your agent in `agents/` and add it to the `agents=[...]` list in `app/main.py`.
3. `docker compose up -d --build` locally, or `docker compose -f compose.yaml -f compose.prod.yaml up -d --build` on a server with a public HTTPS URL.

The rest of this post explains each step.

## Is there an AgentOS Docker image?

Not one the template uses. There is an `agnohq/agentos` repository on Docker Hub, but it has no description, its last push was on 2026-08-24 (tag `agno-3.0.0`), and the current template doesn't reference it. Treat the template as the supported path.

Building your own image is a deliberate choice. In AgentOS your agents are Python code, so they have to be in the image that serves them. The `Dockerfile` starts from `agnohq/python:3.14`, installs `requirements.txt` with `uv`, copies the repo into `/app` and runs:

```sh
uvicorn app.main:app --host 0.0.0.0 --port 8000
```

An entrypoint script waits for Postgres when `WAIT_FOR_DB` is set, then starts that command.

## What it needs: components, Postgres, Redis

The template's `compose.yaml` has two services and one volume:

| Service | Image | What it does |
|---|---|---|
| `agentos-db` | `agnohq/pgvector:18` | Postgres with pgvector, on volume `pgdata` |
| `agentos-api` | built from the repo, tagged `agentos:latest` | The FastAPI app `app.main:app` on port 8000 |

On the host you need Git, Docker with Compose, and an OpenAI API key. The production override uses the `!reset` and `!override` tags, so production needs Docker Compose 2.24.4 or newer. Both ports bind to `127.0.0.1`, so nothing is reachable from outside the host until you put a proxy in front of the API.

**Postgres** holds everything that has to survive a restart: sessions and conversations, memory, knowledge vectors (pgvector, in the same database), Company records, schedule claims and the durable run queue. `app/main.py` builds the `AgentOS` with `queue=QueueConfig(durable=True, db=db)`, so queued runs are stored in Postgres too. The API container itself needs no attached disk.

**Redis** isn't in the template. Agno's own scaling guide says it plainly: start with one API instance, one Uvicorn worker and Postgres. Redis comes in only when you run several API replicas. It shares live run events and cancellation between instances, through Agno's `QueueConfig.redis`, while the durable queue stays in Postgres. Sticky sessions alone don't replace it: a request can land on instance A while a queue worker on instance B runs it.

So the requirements question has a short answer. One replica: Postgres, no Redis. Several replicas: Postgres plus a shared, private Redis, and a few more settings, covered under scaling below.

## Run it locally

```sh
git clone https://github.com/agno-agi/agentos-docker agent-platform
cd agent-platform
cp example.env .env        # set OPENAI_API_KEY
docker compose up -d --build
```

The first build takes a few minutes. Then check the API:

```sh
curl http://localhost:8000/health
# {"status": "ok", "instantiated_at": "..."}
```

The OpenAPI docs are at `http://localhost:8000/docs`. To use the web UI, sign in at [os.agno.com](https://os.agno.com), choose **Connect OS**, pick a local connection and enter `http://localhost:8000`. The UI runs in your browser and talks to your instance; your data stays in your Postgres.

## Add your own agent

An agent is a Python file in `agents/`. This one has no tools, so it needs nothing beyond the OpenAI key:

```python
# agents/meeting_notes.py
from agno.agent import Agent

from app.settings import default_model
from db import get_postgres_db

meeting_notes = Agent(
    id="meeting-notes",
    name="Meeting Notes",
    model=default_model(),
    db=get_postgres_db(),
    instructions="Turn pasted meeting notes into decisions, action items and open questions.",
    add_history_to_context=True,
    num_history_runs=5,
)
```

Register it in `app/main.py`:

```python
from agents.meeting_notes import meeting_notes

agent_os = AgentOS(
    # ...the template's other settings stay as they are
    agents=[meeting_notes],
)
```

`get_postgres_db()` returns the shared `PostgresDb`, built from the `DB_*` variables, so the agent's sessions land in the same database as everything else. In local mode the API container mounts the repo and runs uvicorn with `--reload`, so saving the file reloads the app. No rebuild.

Call it over REST. Runs are form posts:

```sh
curl -X POST http://localhost:8000/agents/meeting-notes/runs \
  -F message="Notes: ship Friday. Dana owns the release notes. Pricing still open." \
  -F stream=false \
  -F user_id=user-42 \
  -F session_id=standup-1207
```

`stream` defaults to `true`, which returns Server-Sent Events. Send the same `session_id` again and the agent sees the earlier messages, because history is in Postgres.

## What local mode does that production shouldn't

The dev `compose.yaml` is convenient, and four of its settings are wrong for a server:

- `RUNTIME_ENV: dev` turns off token checks. Anyone who can reach port 8000 can call your agents.
- `.:/app` mounts your working copy over the code in the image, and `--reload` restarts on every change.
- `/var/run/docker.sock` is mounted into the API container, because the template's coding agents can start Docker sandboxes. Access to that socket is root on the host.
- `DB_PASS` defaults to `ai`, and so do the user and the database name.

The production override changes the first three. The fourth is up to you.

## Run it in production

You need a stable public HTTPS URL routed to port 8000 on the host, through a reverse proxy or an HTTPS tunnel. Then:

1. In `.env`, set `OPENAI_API_KEY`, `AGENTOS_URL` (your public URL; the scheduler and the MCP server use it), a strong `DB_PASS`, and `MCP_CONNECT_SECRET` (`openssl rand -base64 32`).
2. At os.agno.com, choose **Connect OS → Live**, enter your public URL and enable token-based authorization. Put the public key in `.env` as `JWT_VERIFICATION_KEY`, the whole multi-line value in quotes.
3. Start it:

```sh
docker compose -f compose.yaml -f compose.prod.yaml up -d --build
```

`compose.prod.yaml` sets `RUNTIME_ENV: prd`, so JWT checks are on and the app refuses to serve without `JWT_VERIFICATION_KEY` or `JWT_JWKS_FILE`. It drops the bind mount and `--reload`, so the container runs the code built into the image, and it removes the Docker socket. Postgres stays on loopback. The coding-agent sandbox provider switches to `agentcore` (AWS), and the coding agents are off by default anyway.

Then check it from outside: `/health` and `/docs` should answer on your public URL, and `/agents` should reject a request without a token.

Day-to-day commands:

```sh
docker compose -f compose.yaml -f compose.prod.yaml up -d --build      # after a code or .env change
docker compose -f compose.yaml -f compose.prod.yaml logs -f agentos-api
docker compose -f compose.yaml -f compose.prod.yaml down               # keeps the pgdata volume
```

`down -v` deletes the volume and every conversation in it. Back up Postgres like any other database.

## Settings that trip people up

- **Placeholders are real values.** Compose passes `.env` through unchanged. A leftover `sk-***` line reaches the container as a key, and that agent fails authentication. Delete the lines you don't fill in.
- **Changing `DB_PASS` later doesn't change the database password.** Postgres sets it only when the volume is first created. Change it inside Postgres, and don't delete the volume to "reset" it.
- **`DB_HOST` depends on where the code runs.** Inside Compose it's `agentos-db`, and the compose file sets that for you. From the host, for `psql` or the evals, it's `localhost`.
- **Keep Postgres on `127.0.0.1`.** A port published on all interfaces goes through Docker's own iptables rules, which can bypass a ufw-style host firewall. The containers reach the database over the compose network either way.

## Scaling past one container

The template README says to keep one API container. Agno's `docs/scaling.md` lists what more than one needs: a shared Redis through `QueueConfig.redis`, a shared scheduler credential, and the same JWT and MCP settings on every replica. Coding agents also need AgentCore and S3 with the same checkpoint bucket. Then test through the load balancer: start, stream, reconnect and cancel a run on different instances before you rely on it. Most teams can stay on one container for a long time; size the machine first.

## When AgentOS isn't the whole answer

If your agents are Python in your repo and one team runs them, AgentOS in Docker is the simplest self-hosted setup, and it comes from the Agno team.

[HiveGate](https://github.com/hivegate-ai/hivegate), the MIT-licensed FastAPI service we maintain, is also built on Agno, for a narrower case: agents that act *for your users* in their own Google or Microsoft accounts. It stores each user's OAuth tokens encrypted and refreshes them on the server. Write tool calls stop at `status: "PAUSED"` until your app commits the decision with `POST /v2/agents/{id}/chat/commit`. Agents and prompts are records you change through the API, and every model call is metered per user. Its Compose stack is also Postgres without Redis, with Qdrant as an option. One limit to know: HiveGate keeps paused runs in process memory, so it also runs as a single replica when you use approvals.

- Both stacks side by side, with the requirements table: [Self-host Agno AgentOS or HiveGate with Docker Compose](/blog/self-host-agno-agentos-docker-compose/)
- Serving Agno agents over REST, with sessions and API keys: [Deploying Agno agents to production as a REST API](/blog/deploy-agno-agents-production-rest-api/)
- HiveGate's own deployment guide: [hivegate.dev/docs/deployment](/docs/deployment/)

If this helped, star the repo: ⭐ [github.com/hivegate-ai/hivegate](https://github.com/hivegate-ai/hivegate)
