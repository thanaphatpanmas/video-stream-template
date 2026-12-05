# Video Stream Template

A starter project for video streaming apps with a web client, an API, and local LiveKit and Coturn services.

> **Status** · Academic project · Discontinued

## Tech Stack

TypeScript, Next.js, Python 3.11, FastAPI, LiveKit, Coturn, and Docker Compose.

## Getting Started

Use Node.js 20, pnpm, Python 3.11 with Poetry, and Docker Compose. Copy the [root environment example](.env.example) to `.env` and fill in the streaming service settings. Install the client dependencies from the repository root:

```bash
pnpm install
```

Generate the LiveKit and Coturn configuration from the repository root. On Linux, install `envsubst` and run `bash scripts/linux/generate_config.sh`. On Windows, run `.\scripts\windows\generate_config.bat`.

Start the streaming services:

```bash
docker compose up -d
```

Configure the [API environment](server/.env.example) and [client environment](client/.env.example). Run the API and web app in separate terminals from the repository root.

| Component | Commands | Guide |
| --- | --- | --- |
| API | `cd server`, `poetry install`, `poetry run fastapi dev` | [Server setup](server/README.md) |
| Web app | `cd client`, `pnpm dev` | [Client setup](client/README.md) |

Open `http://localhost:3000` for the web app.

## Project Structure

- [client/](client/) — Web app and LiveKit client.
- [server/](server/) — API.
- [scripts/](scripts/) — Configuration and development scripts for Linux and Windows.
- [docker-compose.yml](docker-compose.yml) — LiveKit and Coturn services.

## Development History

See the [commit message rules](commitlint.config.js) for the original workflow.
