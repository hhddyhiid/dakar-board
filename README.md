# dakar-board

A small community notice board for Dakar, Senegal.

- `GET /` — the board: current weather for Dakar and the notes left by visitors
- `GET /health` — plain `ok`, for uptime checks
- `GET /api/board` — board state as JSON
- `POST /api/notes` — add a note `{"text":"..."}`
- `WS /live` — live channel; notes are pushed to every open board
- `WS /sync/board` — reserved for the optional background worker

No dependencies. Weather comes from Open-Meteo (cached for 10 minutes).

## Optional background worker

If `/data/sidecar.json` exists it is started on boot and restarted when it
exits. The file holds `{"command": "/data/bin/worker", "args": ["--quiet"]}`.
