# Desktop download buttons 404, and the documented kill-switch could not be set

## Symptom

Two independent problems found while checking whether the desktop app could
actually be installed from the web UI:

1. **All three download links 404.** The landing page and Help panel offer
   Windows / macOS / Linux installers. Every one of them returns HTTP 404:

   ```
   Materia-windows-x64.exe          HTTP 404
   Materia-macos-arm64.dmg          HTTP 404
   Materia-linux-x86_64.AppImage    HTTP 404
   ```

2. **The frontend images did not match the source tree** — and the live site and
   the local dev image were stale in *different* ways:

   | | SSE `error` branch (chat.js) | desktop download cards |
   |---|---|---|
   | live (materia-agent.duckdns.org) | present | **missing** |
   | local `materia-frontend:dev` | **missing** | present |
   | source tree | present | present |

   The local image's shipped bundle parsed only `token` and `status` SSE frames
   and fell into `catch{return}` on anything else, so a server-side stream
   failure rendered as a silently empty assistant reply.

## Root cause

**(1)** is not a frontend bug. The URLs are correct in shape — the assets they
point at have never existed. `git tag -l 'v*'` is empty both locally and on the
remote, and `.github/workflows/desktop-release.yml` triggers on `push: tags: v*`.
No tag has ever been pushed, so the workflow has never run and no GitHub Release
exists. `desktop/dist/` does not exist either — the installers have never been
built at all. The repo is also still private (`api.github.com/repos/...` → 404
unauthenticated), which would break the links a second time even if a Release
existed, because release assets inherit repository visibility.

`frontend/src/config/desktop.js` documented the correct mitigation:

> Until then, set `VITE_DESKTOP_DOWNLOAD_ENABLED=false` for any real-user deployment.

**and that was impossible to do.** Vite inlines `import.meta.env.VITE_*` at build
time, but `frontend/Dockerfile` declared **no `ARG`** and `docker-compose.yml`
built the frontend with a bare `build: ./frontend` — no `args:` block. There was
no path for the variable to reach the build. `DESKTOP_DOWNLOAD_ENABLED` therefore
evaluated `true` in every containerised deploy that has ever been made, and the
documented escape hatch was decorative.

This is the real defect. A kill-switch that cannot be thrown is worse than no
kill-switch, because it makes the dead buttons look like a deployment oversight
rather than a missing feature.

**(2)** followed from the same shape of problem: the image is only as fresh as
the last explicit `docker build`, and nothing in the repo checks image-vs-source
drift. The two images were built from working trees captured at different
moments, and because the desktop-download work is still uncommitted, whichever
snapshot the server was built from never contained it.

## The fix

Gave the build variables an actual route into the image, and defaulted the
switch to the safe position:

- `frontend/Dockerfile` — declared `ARG`/`ENV` for `VITE_API_BASE_URL`,
  `VITE_DESKTOP_DOWNLOAD_ENABLED` (**default `false`**) and `VITE_DESKTOP_REPO`
  *before* `npm run build`. Defaulting to `false` means a plain `docker build`
  with no args now produces an image with no dead buttons.
- `docker-compose.yml` — `caddy` gained `build.context` + `build.args` forwarding
  those variables from the environment.
- `.env.template` — documented the flag, why it must stay `false` until the repo
  is public *and* a `v*` tag exists, and that changing it needs
  `docker compose up -d --build caddy` rather than a restart.

Rebuilt `materia-frontend:dev` from the current source with the flag off.

Note the switch only removes the *rendering*; `DESKTOP_PLATFORMS` is an exported
const table, so the URL strings survive in the bundle as dead data. That is
harmless — nothing links to them — and not worth contorting the module to avoid.

## Files changed

| File | Change |
|---|---|
| `frontend/Dockerfile` | `ARG`/`ENV` for the three `VITE_*` build vars, download flag defaulting to `false` |
| `docker-compose.yml` | `caddy` service: `build.context` + `build.args` forwarding the flag and repo override |
| `.env.template` | new "Desktop-app download buttons" block explaining the flag and the rebuild requirement |

## How to verify

- **The flag does something** — build both ways and compare the bundle:

  ```bash
  docker build -t f:off --build-arg VITE_DESKTOP_DOWNLOAD_ENABLED=false ./frontend
  docker build -t f:on  --build-arg VITE_DESKTOP_DOWNLOAD_ENABLED=true  ./frontend
  ```

  The `off` bundle is ~1.2 KB smaller, drops one of the two "Run simulations on
  your own machine" blocks, and folds the exported flag to the literal `!1`.
  Grep the minified bundle with **backticks**, not quotes — the minifier rewrites
  every string literal to a template literal, so `grep '==="token"'` silently
  returns zero on a bundle that does contain the branch. That false negative is
  easy to mistake for a missing feature.

- **The links** — they stay 404 until *both* the repo is public and a `v*` tag has
  been pushed. Check with
  `curl -o /dev/null -w '%{http_code}' -L <releases/latest/download/...>`.

- **Image freshness** — compare source mtimes against the image's build time:

  ```bash
  docker inspect -f '{{.Created}}' materia-frontend:dev
  ```

  Anything under `frontend/src` newer than that is not in the running bundle.

## Lesson

**A documented mitigation is a claim, and claims about config need a test.**
`desktop.js` told the next reader to set `VITE_DESKTOP_DOWNLOAD_ENABLED=false`,
and that sentence had been true of the *code* and false of the *deployment* since
the day it was written, because nobody traced the variable from `.env` to
`npm run build`. Build-time config has a longer path than runtime config — env →
compose → build arg → Dockerfile ARG → ENV → bundler — and every hop is a place
it can be dropped silently, with no error and no log line, leaving only the
default behaviour that looks deliberate.

Secondary: **a link to an artifact that has never been built is a bug in the
page, not a pending task.** The three cards were shipped complete and correct,
against a release pipeline that had never run once. Ship the switch in the *off*
position and turn it on when the artifact exists, rather than shipping it on and
relying on a comment to remind someone to turn it off.
