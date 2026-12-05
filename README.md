# Video Stream Template

A starter project for video streaming apps with a web client, a backend API, and LiveKit and Coturn services.

**Project context:** Academic project. No longer in active development.

## Tech Stack

TypeScript, Next.js, Python, FastAPI, LiveKit, Coturn, and Docker Compose.

## Getting Started

From the repository root, install dependencies with `pnpm install`. Copy [.env.example](.env.example) to `.env` and fill in the service settings. Generate the service configurations from the same directory:

- On Linux, run `bash scripts/linux/generate_config.sh` with `envsubst` installed.
- On Windows, run `scripts\windows\generate_config.bat`.

Then start the streaming services:

```bash
docker compose up -d
```

Follow the [client guide](client/README.md) and [server guide](server/README.md) to run the app and API.

## Project Structure

- [client/](client/) — Web app and LiveKit client.
- [server/](server/) — API.
- [scripts/](scripts/) — Platform-specific configuration and development scripts.
- [docker-compose.yml](docker-compose.yml) — LiveKit and Coturn services.

## Original Development Workflow

See [commitlint.config.js](commitlint.config.js) for the commit message rules.
