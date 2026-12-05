# myon-fitness-server

The data server for **Myon Fitness** (iOS). With the one-time purchase or the subscription, the app can keep your
schedules, plans and workout logs on your own server instead of the iPhone: **Me › Data Storage › My Server**. Then
scripts, or an AI assistant of your own, can plan your training through the API while the app plays it.

Bun + Hono + SQLite, one process, one data directory. The in-app AI coach is not part of this server; it keeps working
through Myon's own service wherever your data is. (Don't want to run a server? One-time unlock users can also use
zero-server **Me › Health & Data › External AI Export & Import** inside the app.)

Guide (中文 / English): https://www.miaclass.cn/fitness/self-host.html

## Run with Docker (HTTPS included)

The app only connects over `https://`. The compose example puts Caddy in front, which gets a certificate for your
domain automatically (ports 80 and 443 must reach the machine).

```bash
git clone https://github.com/yamoroc/myon-fitness-server.git && cd myon-fitness-server
cp docker-compose.example.yml docker-compose.yml
echo "FITNESS_DOMAIN=fit.example.com" > .env
echo "FITNESS_APP_TOKEN=$(openssl rand -hex 24)" >> .env
docker compose up -d
```

In the app: **Me › Data Storage › My Server**, enter `https://fit.example.com` and `FITNESS_APP_TOKEN`, then tap
**Save & Test Connection**. What was on the phone stays there; switch back to **On This iPhone** at any time.

## Run without Docker

Needs [Bun](https://bun.sh) 1.3.9.

```bash
bun install --frozen-lockfile
FITNESS_APP_TOKEN=... FITNESS_DATA_DIR=./data bun src/selfhost.ts   # 127.0.0.1:8720
```

Put an HTTPS reverse proxy in front, e.g. a Caddyfile:

```
fit.example.com {
    reverse_proxy 127.0.0.1:8720
}
```

Tunnels such as Cloudflare Tunnel or Tailscale Funnel work too.

## Settings

| Variable | Default | |
| --- | --- | --- |
| `FITNESS_APP_TOKEN` | required | The app's Bearer token, 16+ characters |
| `FITNESS_COACH_TOKEN` | empty | Optional second token for your own planning scripts or AI agent; its changes are recorded as `coach` |
| `FITNESS_DATA_DIR` | `~/data/fitness` (`/data` in Docker) | `fitness.db`, `media/`, `snapshots/` |
| `HOST` / `PORT` | `127.0.0.1` / `8720` (`0.0.0.0` in Docker) | |

## Data

- A new server starts with an empty exercise library. Connect the app first (**Me › Data Storage › My Server › Save & Test Connection**): the app automatically syncs its bundled exercise library to your server (images and videos stay inside the app), and registers any built-in plan you schedule on demand. Existing or edited exercises on your server are never overwritten.
- A clean copy of the database is written to `snapshots/` daily from 04:00 (14 kept). Back up the data directory
  yourself.
- Updates: `git pull && docker compose up -d --build`. Database migrations run on start.

## API & Agent Skill

`GET /openapi.json` describes every endpoint (`/v1/exercises`, `/v1/plans`, `/v1/sessions`, `/v1/workouts`,
`/v1/review/month`, `/v1/changes`, `/v1/media`). Every `/v1/*` call needs `Authorization: Bearer <token>`. The app only deals with explicit
numbers (sets, reps or seconds, tempo, rest); deciding what to train is up to you or your agent.

**Using with Claude Code / Codex / OpenClaw / Cursor:** copy [`skill/SKILL.md`](skill/SKILL.md) into your agent's skills directory (e.g. `~/.claude/skills/myon-fitness/SKILL.md`) and set `MYON_BASE_URL` and `MYON_COACH_TOKEN` in your environment. Your AI assistant can then read workout logs, review progress, build plans, and schedule sessions directly onto your phone.

## Development

```bash
bun test        # API tests
bunx tsc -p .   # typecheck
```

## License

MIT (`LICENSE`).
