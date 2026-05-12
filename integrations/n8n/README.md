# n8n for WLED

A self-hosted [n8n](https://n8n.io/) instance for automating WLED devices via
their [JSON API](https://kno.wled.ge/interfaces/json-api/). Runs in Docker and
is fully separate from the firmware build — nothing here is compiled into WLED.

## Quick start

```bash
cd integrations/n8n
cp .env.example .env
# edit .env and set WLED_HOST to your device's IP or hostname
docker compose up -d
```

Open the editor at <http://localhost:5678> and create the owner account on
first launch.

To stop it:

```bash
docker compose down
```

Workflow data is persisted in the named volume `n8n_data`.

## Files

| Path | Purpose |
| --- | --- |
| `docker-compose.yml` | n8n service definition. |
| `.env.example` | Template for local config; copy to `.env`. |
| `workflows/` | Example workflows. Mounted read-only at `/workflows` inside the container so you can import them from the editor. |

## Importing the example workflow

1. In the n8n editor, choose **Workflows → Import from file**.
2. Pick `workflows/wled-sunset-on.json`.
3. Activate the workflow once you've verified the schedule and `WLED_HOST`.

The example fires daily at 19:30, sends `POST /json/state` to WLED, and
enables a segment with effect 88, palette 35, and brightness 160. Tweak the
JSON body for your own scenes.

## Talking to WLED from n8n

WLED exposes its state at `/json/state` on the device. Common patterns using
the **HTTP Request** node:

- **Turn on**: `POST http://{{$env.WLED_HOST}}/json/state` with body
  `{"on": true}`.
- **Set brightness**: body `{"bri": 200}` (0–255).
- **Apply a preset**: body `{"ps": 3}`.
- **Apply effect to a segment**: body
  `{"seg": [{"id": 0, "fx": 12, "sx": 128, "ix": 200, "pal": 6}]}`.
- **Read current state**: `GET http://{{$env.WLED_HOST}}/json/state`.

`$env.WLED_HOST` is populated from the `.env` file via docker-compose.

## Production notes

- Set `N8N_BASIC_AUTH_ACTIVE=true` and credentials in `.env` if exposing the
  editor beyond localhost.
- For external webhooks, set `N8N_HOST`, `N8N_PROTOCOL`, and `WEBHOOK_URL` to
  the public URL and front n8n with a TLS-terminating reverse proxy.
- Back up the `n8n_data` volume — it holds your workflows, credentials, and
  execution history.
