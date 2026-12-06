---
name: live-preview
description: Runs a project's dev server in the background and serves it over the tailnet (HTTPS via tailscale serve), so the user sees each edit on their phone or another computer within seconds, with hot reload and without CI or a deploy. Use when the user wants to give feedback on a web app change live, try a change on a real phone before it ships, or asks for a preview, staging or dev link they can open themselves.
license: MIT
compatibility: macOS or Linux with bash, curl and python3; tailscale logged in (HTTPS certificates enabled on the tailnet) for links that work on other devices.
---

# live-preview

```
<this skill's folder>/preview start [--name N] [--port P] [--expose P]... [--tls|--local] [--] [COMMAND]
<this skill's folder>/preview list | url [N] | logs [N] [LINES] | stop [N|--all]
```

Run from the project's root. `start` launches COMMAND (default: `npm run dev` for Vite, SvelteKit,
Astro or Next) in its own process group on `127.0.0.1:P`, waits until it answers, and prints
`https://<machine>.<tailnet>:P`. The server keeps running between turns; edits reach the open page
through the framework's hot reload. `{port}` in COMMAND becomes P. `preview help` has the details.

## When the user gives feedback

1. Once per session: `preview start`, then give the user the URL (they open it on their phone,
   which must be on the same tailnet). Starting again prints the running preview's URL.
2. Per round of feedback: edit, check the change yourself (the browser or `mobile-sim` on the same
   URL), tell the user what changed. No restart, no commit needed.
3. When the change is agreed, run the project's usual checks and ship it the usual way. The
   preview never replaces the tests or the deploy.
4. `preview stop` when done (it also removes the tailnet serves).

## What the project's dev server needs

- **Listen on 127.0.0.1:P** (`{port}`, or the exported `PORT`). A server on `localhost` alone may
  listen on ::1 only, and nothing reaches it.
- **Absolute URLs from env, not localhost**: COMMAND gets `PREVIEW_URL` and, for each `--expose`d
  port, `PREVIEW_URL_<P>`. Pass them where the app builds links the browser follows (OAuth
  redirects, a storage endpoint for uploads, a CSP that lists them).
- **Everything the browser calls must be exposed too**: a local auth or S3 stand-in, an API on
  another port: `--expose 4000`.
- **Host checks**: Vite's is handled (the tailnet name is added through
  `__VITE_ADDITIONAL_SERVER_ALLOWED_HOSTS`); other servers may need the host allowed by hand.
- **`--tls`** when the framework derives its own URL from the request and the page must see
  `https` (SvelteKit dev: OAuth callbacks, form CSRF): the tailnet passes TLS through and the dev
  server serves this machine's tailnet certificate itself from `PREVIEW_TLS_CERT` /
  `PREVIEW_TLS_KEY`, e.g. in `vite.config`: `server.https = { cert: readFileSync(...), key: ... }`
  when they are set.
- **Data and sign-in**: use test data and a test sign-in (a seed and stand-ins), never production
  credentials. If the project has no such script yet, write one (start the stand-ins, the dev
  server with test env, seed) and document it in the project's agent instructions.

## Limits

- Everyone on the tailnet can open the URL (`tailscale serve` is tailnet-only, never the
  internet). Don't preview real customer data.
- `--local` (no tailnet) gives `http://127.0.0.1:P`: fine for this machine and simulators, but a
  phone can't reach it, and on another host it is not a secure context (no service worker, push).
- A port that switched between plain and `--tls` keeps a browser's old connection for a while
  (tailscale's 404): use another port or reopen the browser.
- State and logs: `$TMPDIR/live-preview/<name>.*`.
