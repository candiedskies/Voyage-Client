# Voyage Client contributor guide

Voyage Client is a version 83 browser game and Node.js server. Read `CONTRIBUTING.md` before changing behavior: the goal is fidelity to the original client, including timings, formulas, messages, and unusual details. Do not add game assets extracted from the game; users supply their own.

## Setup and commands

- Install locked dependencies with `npm ci`.
- Build the browser bundle with `npm run build`. This calls `server/build.mjs`, the shared builder used by Docker and the server; it honors `Build.Obfuscate` when a local `conf/client.conf` exists.
- Run the server with `npm start` (or `node server.js`). The server builds the bundle on startup.
- `package.json` currently defines no test or lint script. Use focused checks for the change and, for client/server protocol behavior, verify compatibility with Voyage-Server.

## Project conventions

- The project uses JavaScript ES modules. Browser code is under `src/`; the Express server and supporting modules are under `server/`.
- `public/Voyage.js` is generated and ignored. Change its source or `server/build.mjs`, not the generated bundle.
- `conf/client.conf.dist` is the tracked TOML settings template. Runtime `conf/client.conf` is generated locally and ignored; document setting changes in the template and keep defaults consistent with `server/serverconfigs.mjs`.
- Keep changes focused and preserve existing behavior unless a behavior change is specifically intended and supported by evidence. Follow the contribution and pull request guidance in `CONTRIBUTING.md`.
