# Free-tier deployment: Render (web + API) + MongoDB Atlas (data)

Two Render services built from this repo's `main` branch (the only branch; both services deploy
it); the data lives in MongoDB Atlas, so Render's disk being lost on restart no longer matters.

## 1. MongoDB Atlas (M0, free)

1. Create a free cluster, a database user (user + strong password) and, under Network Access,
   allow `0.0.0.0/0` (Render's free tier has no fixed outbound IP; the password is the protection).
2. Copy the connection string: `mongodb+srv://USER:PASS@cluster.../?retryWrites=true&w=majority`.

## 2. Render: `opengym-api-personal` (Web Service, Docker)

Dockerfile `api/Dockerfile`, context `api`. No disk needed. Environment:

| Variable | Value |
|---|---|
| `MONGODB_URI` | the connection string above |
| `MONGODB_DB` | `opengym` (optional) |
| `DATA_DIR` | `/data` |
| `PORT` | `3000` |
| `TRUST_PROXY` | `1` |
| `RP_ID` | `opengym-web-personal.onrender.com` |
| `ORIGIN` | `https://opengym-web-personal.onrender.com` |
| `ADMIN_UIDS` | your Account ID (Settings, Account): the admin dashboard, where the Coach is set up |
| `INVITE_ONLY` | `1`: the address is public, so without it anyone who finds it can make an account; new people then need an invite code from the admin |
| `MCP` | `on` only with the mcp service below |

How the mirror works (`api/mirror.js`): the API keeps using files in `/data`. At boot they are
restored from Mongo; afterwards every change to `db.json`, `state-*.json`, `secret`, `vapid.json`,
`coach*.json`, `org.json`, `watch-*.json`, `audit.log` and the JSON stores in `share/`, `coach/`
(the Coach's waiting proposals and recent jobs), `integrations/` and `shared/` is uploaded, and a write is answered only once it is in Mongo. If
`MONGODB_URI` is set but Mongo cannot be reached the API refuses to start. Not mirrored: photos and
videos (`uploads/`, `shared/media/`), which are lost on a restart.

An existing instance migrates itself: with an empty Mongo, the files found in `/data` at first boot
are uploaded.

## 3. Render: `opengym-web-personal` (Web Service, Docker)

Dockerfile `web/Dockerfile`, context `.` (repo root). nginx reaches the API through its public
HTTPS address:

- `BACKEND=opengym-api-personal.onrender.com`
- `BACKEND_SCHEME=https`
- `BACKEND_PORT=443`
- `BACKEND_HOST_HEADER=opengym-api-personal.onrender.com` (Render routes by Host header)
- `RESOLVER=1.1.1.1`
- `NGINX_PORT=10000`, and **remove** any `PORT` variable (or set it to `10000`): Render waits for
  the web service on `PORT`, so it must not hold the API's port.

If the API is a Render *private service* instead, use `BACKEND=opengym-api-personal`,
`BACKEND_SCHEME=http`, `BACKEND_PORT=3000` and leave `BACKEND_HOST_HEADER` unset.

## 4. Optional: `opengym-mcp-personal` (Claude, ChatGPT or Gemini on your own plan)

The "use your subscription" route (docs/MCP_REMOTE.md): the assistant you already pay for adds
openGym as a connector and reads and writes your training with openGym's tools. No AI key on the
server. A third Web Service, Docker, Dockerfile `mcp/Dockerfile`, context `.` (repo root).
`render.yaml` describes it, so New, Blueprint, this repository creates it with these variables
(check first that its `region` is the one the api is in):

| Variable | Value |
|---|---|
| `OPENGYM_API_URL` | `https://opengym-api-personal.onrender.com` |
| `ORIGIN` | `https://opengym-web-personal.onrender.com` |
| `MCP_PORT` | `3100` |
| `PORT` | `3100` |

On the API: `MCP=on`. On the web service, so `/mcp` reaches it like `/api`:
`MCP_BACKEND=opengym-mcp-personal.onrender.com`, `MCP_SCHEME=https`, `MCP_PORT=443`,
`MCP_HOST_HEADER=opengym-mcp-personal.onrender.com`.

Then in the app, Settings, Use your subscription: the address is
`https://opengym-web-personal.onrender.com/mcp`. A sleeping service makes the assistant's first
call after a while time out; ask again a minute later.

## Known limits

- Render free sleeps after ~15 min idle; the first request wakes it (about a minute).
- Atlas M0: 512 MB, 100 ops/s.
- Two API instances at once (Render's overlap during a deploy) can each hold a different copy for a
  few seconds; with one user this is unlikely to matter.

## This fork

openGym-personal is upstream openGym (github.com/DuarteSantos8/openGym) plus a few changes for
this deployment, all on `main`:

- `web/nginx.conf.template`, `web/Dockerfile`, `web/10-backend-port.envsh`: `BACKEND_SCHEME`,
  `BACKEND_PORT` and `BACKEND_HOST_HEADER`, so nginx reaches the API over its public HTTPS
  address; a sleeping API answers with a JSON 503.
- `api/mirror.js` (+ `api/server.js`, `api/Dockerfile`, `mongodb` in `api/package.json`): the
  MongoDB mirror of `DATA_DIR`.
- `frontend/public/sw.js`, `frontend/src/store/useStore.js`: the cached app keeps working while
  Render wakes up.
- `web/nginx.conf.template`, `web/Dockerfile`: `MCP_SCHEME` and `MCP_HOST_HEADER`, the same for
  `/mcp`.
- `render.yaml`: the Blueprint of the mcp service (section 4).
- `api/mirror.js` also keeps `coach/<uid>.json`, which upstream leaves on the disk.
- `.github`: only `Tests` runs (on pushes to `main` and pull requests); `iOS` is manual; the
  upstream release, mirror, CLA, Pages and audit workflows and Dependabot are removed.

Last upstream version merged: 1.4.6 (`97f0c9192`). To update, merge a newer upstream into `main`
and check after it: a new file the API keeps in `DATA_DIR` must be added to `MIRRORED` in
`api/mirror.js`, or it is lost on every restart; a new `proxy_pass` to the API in
`web/nginx.conf.template` must use `${BACKEND_SCHEME}://${BACKEND}:${BACKEND_PORT}` and
`Host ${BACKEND_HOST_HEADER}`.
