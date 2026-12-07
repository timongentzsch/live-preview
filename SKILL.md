---
name: live-preview
description: Gives the user a link to the running dev server that opens on their own phone, tablet or another computer (HTTPS over their Tailscale tailnet), so they see each edit within seconds while giving feedback - no deploy, no CI. Use when the user wants to see or try work in progress on a real device, open localhost from their phone, show a colleague the dev build, or review changes live as they are made. Not for deploying, staging or hosted preview deployments (Vercel, Netlify), public tunnels, or the agent testing on a simulator itself (mobile-sim).
license: MIT
compatibility: macOS or Linux with bash, curl and python3; tailscale logged in (HTTPS certificates enabled on the tailnet) for links that work on other devices.
---

# live-preview

```
<this skill's folder>/scripts/preview start [--name N] [--port P] [--expose P]... [--tls|--local] [--] [COMMAND]
<this skill's folder>/scripts/preview list | url [N] | logs [N] [LINES] | stop [N|--all]
```

Run from the project's root. `start` launches COMMAND (default: the `dev` script for Vite,
SvelteKit, Astro or Next, through the package manager its lockfile names: npm, pnpm, yarn, bun)
in its own process group on `127.0.0.1:P`, waits until it answers (`PREVIEW_WAIT`, default 180 s),
and prints `https://<machine>.<tailnet>:P`. `{port}` in COMMAND becomes P. N defaults to the
folder's name, P to the first free port from 5173, LINES to 40. The server keeps running between
turns; edits reach the open page through the framework's hot reload.

## When the user gives feedback

1. Once per session: `preview start`, then give the user the URL (they open it on their phone,
   which must be on the same tailnet). Starting a running preview again prints its URL.
2. Per round of feedback: edit, check the change yourself (the browser or, if installed, `mobile-sim`
   on the same URL), tell the user what changed. No restart, no commit needed.
3. When the change is agreed, run the project's usual checks and ship it the usual way. The
   preview never replaces the tests or the deploy.
4. `preview stop` when done (it also removes the tailnet serves).

## What the project's dev server needs

- **Listen on 127.0.0.1:P** (`{port}`, or the exported `PORT`). A server on `localhost` alone may
  listen on ::1 only, and nothing reaches it. Anything else works the same with an explicit
  command: `preview start -- python3 manage.py runserver 127.0.0.1:{port}`,
  `-- bin/rails server -b 127.0.0.1 -p {port}`, `-- python3 -m http.server {port} --bind 127.0.0.1`.
- **Absolute URLs from env, not localhost**: COMMAND gets `PREVIEW_URL`, `PREVIEW_HOST` (the
  tailnet name; unset with `--local`) and, for each `--expose`d port, `PREVIEW_URL_<P>`. Pass
  them where the app builds links the browser follows (OAuth redirects, a storage endpoint for
  uploads, a CSP that lists them).
- **Everything the browser calls must be exposed too** (a local auth or S3 stand-in, an API on
  another port): `--expose 4000`, started by COMMAND (the port must be free before `start`).
- **Host checks**: dev servers refuse requests from other hosts. Vite's is handled (the tailnet
  name goes into `__VITE_ADDITIONAL_SERVER_ALLOWED_HOSTS`). Next (15+) blocks its hot-reload
  socket instead, so edits only show after a reload: add
  `allowedDevOrigins: process.env.PREVIEW_HOST ? [process.env.PREVIEW_HOST] : []` to
  `next.config`. Others: allow `PREVIEW_HOST` the same way (Django `ALLOWED_HOSTS`, Rails
  `config.hosts`, webpack-dev-server `allowedHosts`).
- **`--tls`** when the framework derives its own URL from the request and the page must see
  `https` (SvelteKit dev: OAuth callbacks, form CSRF): the tailnet passes TLS through and the dev
  server serves this machine's tailnet certificate itself from `PREVIEW_TLS_CERT` /
  `PREVIEW_TLS_KEY`. The detected Next command gets its `--experimental-https` flags; Vite needs
  `server.https = { cert: readFileSync(...), key: ... }` in its config when they are set.
- **Data and sign-in**: use test data and a test sign-in (a seed and stand-ins), never production
  credentials. If the project has no such script yet, write one (start the stand-ins, the dev
  server with test env, seed) and document it in the project's agent instructions.

## Limits

- Everyone on the tailnet can open the URL (`tailscale serve` is tailnet-only, never the
  internet). Don't preview real customer data.
- Linux: `tailscale serve` needs root or `sudo tailscale set --operator=$USER` once.
- `--local` (no tailnet) gives `http://127.0.0.1:P`: fine for this machine and simulators, but a
  phone can't reach it, and on another host it is not a secure context (no service worker, push).
- Simulators: the iOS simulator opens the tailnet URL like the Mac does; the Android emulator
  doesn't resolve tailnet names: open `http://localhost:P` there (mobile-sim, if installed,
  forwards it; a secure context too), or `--expose`d ports the same way.
- A port that switched between plain and `--tls` keeps a browser's old connection for a while
  (tailscale's 404): use another port or reopen the browser.
- State and logs: `$TMPDIR/live-preview/<name>.*`.
