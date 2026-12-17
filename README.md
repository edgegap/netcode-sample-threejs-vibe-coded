# Orb Herders: a vibe-coded game made online multiplayer on Edgegap

![Orb Herders, a vibe-coded Three.js game made online multiplayer on Edgegap dedicated servers by an AI agent.](docs/images/card.jpg)

Orb Herders is a small Three.js browser game: hover drones push glowing orbs into their own goal and dash into each other to knock rivals away. It was first built as a single-player game against bots, the way a vibe coder would build it. Then an AI agent (Claude Code) with the Edgegap MCP server connected turned it into online multiplayer: each match runs on its own authoritative server, placed near its players, started by the Edgegap matchmaker and stopped when the match ends. Every line in this repo was written by the agent; the prompts are in [PROMPTS.md](PROMPTS.md).

**Play:** https://edgegap.github.io/netcode-sample-threejs-vibe-coded/ (Find Match for online, or Play vs bots). Works on phones and desktops.

## Before and after

- [`before`](https://github.com/edgegap/netcode-sample-threejs-vibe-coded/tree/before): the single-player game. Plain HTML and JS, Three.js from a CDN, no build step.
- [`after`](https://github.com/edgegap/netcode-sample-threejs-vibe-coded/tree/after): the same game with online matches on Edgegap. Solo play still works.
- [The diff](https://github.com/edgegap/netcode-sample-threejs-vibe-coded/compare/before...after): what it took to go online.

The game rules (`client/arena.js`) did not change. In the `after` version the server runs that same file and owns the match: players only send inputs, and the page draws what the server sends back.

## Do this with your own game

1. Connect the Edgegap MCP server to your agent (Claude Code, Codex, Cursor, ChatGPT...): `https://mcp.edgegap.com/mcp`, or locally with `npx @edgegap/mcp`. It needs an Edgegap API token, which stays in the agent's settings and never goes into your game.
2. Open your game's folder and give the agent one prompt, for example:

   > Make this game online multiplayer on Edgegap. Use the Edgegap MCP and its edgegap-threejs skill. Keep the solo mode, add a Find Match button. Ask me before you create anything in my Edgegap account.

The agent loads the [`edgegap-threejs`](https://github.com/edgegap/llm-agent-skills) skill through the MCP and follows it: a Node.js server per match, Find Match with the Edgegap JS SDK, a Dockerfile, a matchmaker config and tests. The account steps (registry, app version, matchmaker) are Edgegap API calls too: [`scripts/edgegap-setup.mjs`](scripts/edgegap-setup.mjs) in this repo does all of them, and the agent can use the same calls through the MCP.

The skill is written for Three.js and other browser games with their own WebSocket server (Babylon.js, PlayCanvas, Phaser, plain canvas). The MCP has skills for other engines too: Unity, Unreal, Godot, Colyseus and more.

## How it works

```
page --Find Match (Edgegap JS SDK)--> Edgegap matchmaker
                                         | groups 2-4 players (a lone player after 20 s, with bots)
                                         v
                                    one game server near those players
page <--wss://<id>.pr.edgegap.net:<port>-- game server: 60 Hz simulation, 20 Hz snapshots
                                         | match over (or nobody joins, or everyone leaves)
                                         v
                                    server stops its own deployment: billing stops
```

- **Matchmaker** (`matchmaker/arena.json`): one profile, `arena`, 2 to 4 players. Edgegap starts the server near the matched players.
- **Server** (`server/`): one Node.js process per match. It reads Edgegap's injected variables, listens on port 7777 on `0.0.0.0`, fills empty seats with bots, plays a 3-minute match (or first to 15) and then calls Edgegap's self-stop URL. It also stops if nobody joins within 2 minutes or everyone leaves for 30 seconds, and exits cleanly on SIGTERM.
- **Client** (`client/`): a static page on GitHub Pages. It only talks to the matchmaker (with the matchmaker's client token, made to ship in games) and to its match's server. The Edgegap API token is never in the page.
- **Port**: WebSocket with TLS Upgrade, so a page on `https` connects with `wss://`; the page retries the first connection while a fresh server boots.

## Run it locally

Needs Node.js 22 and, for the container tests, Docker.

```bash
npm ci
```

```bash
node server/main.js
```

```bash
npx http-server client -p 8080
```

Open http://localhost:8080 in two tabs and click **Local server :7777** in both (that button only shows on localhost). Off Edgegap the server never stops; matches loop.

Tests:

```bash
node tests/local-match.mjs
```

```bash
bash tests/parity.sh
```

```bash
MM_URL=https://<matchmaker>.edgegap.net MM_TOKEN=<matchmaker auth token> node tests/e2e.mjs arena 2
```

- `local-match.mjs`: two headless players play a full match on a local server.
- `parity.sh`: the server image run the way Edgegap runs it (injected variables, a random outside port, two servers on one host, SIGTERM, self-stop).
- `e2e.mjs`: two headless players go through the real matchmaker, play a whole match on Edgegap and check the server stopped itself.

## Run it on your own Edgegap account

The online mode needs a server image, an app version and a matchmaker in your account. One script sets all of it up with the Edgegap API (v3): it creates your container registry if needed, pushes the image with short-lived credentials (deleted after the push), creates the app and a version named with a UTC timestamp, creates and starts a matchmaker from [`matchmaker/arena.json`](matchmaker/arena.json) and prints its URL and token. It needs Node.js 22 and Docker. Create an [API token](https://app.edgegap.com) (Account > API tokens), then:

```bash
export EDGEGAP_API_TOKEN="token <your API token>"
```

```bash
node scripts/edgegap-setup.mjs --origin https://<user>.github.io
```

PowerShell: `$env:EDGEGAP_API_TOKEN = "token <your API token>"`, then the same `node` command. `--origin` adds the origin that serves your page to the matchmaker's `allowed_cors_origins` (`http://localhost:8080` and `https://edgegap.github.io` are already there). The script is idempotent: it reuses the registry, the app and a matchmaker with the same `--name` (default `orb-herders`). `--app`, `--version` and `--skip-image` are in the script header; `--delete` stops and removes the matchmaker. The free tier runs up to 3 matchmakers per organization.

Then copy the printed URL and token into `client/config.js` (or `client/config.local.js`, which is git-ignored) and serve `client/` as in "Run it locally". **Find match** now starts a server on Edgegap; the token is the matchmaker's client token, not your Edgegap API token. The server stops itself when the match ends or everyone has left. To check the whole path, run `MM_URL=<url> MM_TOKEN=<token> node tests/e2e.mjs arena 2`. The profile is called `arena`; a matchmaker that holds several games can use another profile name, which the page reads from `profile` in `client/config.js` or `?profile=<name>`.

### The same steps with curl

`$EDGEGAP_API_TOKEN` holds `token <your API token>`; `<tag>` is a UTC timestamp such as `20261217-1530`.

1. **Registry** (idempotent, no body; returns `registry_host` and `project`):

   ```bash
   curl -X POST https://api.edgegap.com/v3/container-registry -H "Authorization: $EDGEGAP_API_TOKEN"
   ```

2. **Short-lived credentials** (returns `id`, `username`, `secret`), then log in, build, push, and delete them:

   ```bash
   curl -X POST https://api.edgegap.com/v3/container-registry/short-lived-credentials -H "Authorization: $EDGEGAP_API_TOKEN" -H "Content-Type: application/json" -d '{"label":"orb-herders"}'
   ```

   ```bash
   echo "<secret>" | docker login registry.edgegap.com --username "<username>" --password-stdin
   ```

   ```bash
   docker build --platform linux/amd64 -f server/Dockerfile -t registry.edgegap.com/<project>/orb-herders:<tag> .
   ```

   ```bash
   docker push registry.edgegap.com/<project>/orb-herders:<tag>
   ```

   ```bash
   curl -X DELETE https://api.edgegap.com/v3/container-registry/short-lived-credentials/<id> -H "Authorization: $EDGEGAP_API_TOKEN"
   ```

3. **App and version**: 256 CPU units, 512 MB, one port `7777` named `gameport` with protocol WS and TLS Upgrade on, max duration 30 minutes:

   ```bash
   curl -X POST https://api.edgegap.com/v1/app -H "Authorization: $EDGEGAP_API_TOKEN" -H "Content-Type: application/json" -d '{"name":"orb-herders","is_active":true,"image":"iVBORw0KGgoAAAANSUhEUgAAAAEAAAABCAYAAAAfFcSJAAAADUlEQVR42mP8z8BQDwAEhQGAhKmMIQAAAABJRU5ErkJggg=="}'
   ```

   ```bash
   curl -X POST https://api.edgegap.com/v1/app/orb-herders/version -H "Authorization: $EDGEGAP_API_TOKEN" -H "Content-Type: application/json" -d '{"name":"<tag>","is_active":true,"docker_repository":"registry.edgegap.com","registry_profile":"Edgegap","docker_image":"<project>/orb-herders","docker_tag":"<tag>","req_cpu":256,"req_memory":512,"req_video":0,"max_duration":30,"restart_policy":"never","ports":[{"name":"gameport","port":7777,"protocol":"WS","to_check":true,"tls_upgrade":true}]}'
   ```

4. **Matchmaker**: set `profiles.arena.application.version` in `matchmaker/arena.json` to `<tag>` (and add your page's origin to `allowed_cors_origins`), then create the instance with that file as `config`, start it, and read its URL and token:

   ```bash
   curl -X POST https://api.edgegap.com/v3/managed-services/matchmaking/instances -H "Authorization: $EDGEGAP_API_TOKEN" -H "Content-Type: application/json" -d '{"name":"orb-herders","config":<contents of matchmaker/arena.json>,"tier":"free","location":null,"service_version":"3.3.3"}'
   ```

   ```bash
   curl -X POST https://api.edgegap.com/v3/managed-services/matchmaking/instances/<id>/start -H "Authorization: $EDGEGAP_API_TOKEN"
   ```

   ```bash
   curl https://api.edgegap.com/v3/managed-services/matchmaking/instances/<id>/access -H "Authorization: $EDGEGAP_API_TOKEN"
   ```

Prefer the dashboard? Container Registry, Applications and Matchmakers there offer the same steps.

## Ship a new server build

Pushing to `main` builds the image and pushes it to the Edgegap Container Registry with a UTC timestamp tag (`.github/workflows/server-image.yml`; secret `EDGEGAP_API_TOKEN`, which the workflow uses to get short-lived registry credentials from the API). Point the app version at the new tag (`POST /v1/app/<app>/version`, the MCP's `edgegap_create_app_version`, or [edgegap/deploy-action](https://github.com/edgegap/deploy-action)); running matches keep the old build. Changes under `client/` publish to GitHub Pages (`.github/workflows/pages.yml`).

## License

MIT
