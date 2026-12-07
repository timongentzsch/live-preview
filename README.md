# live-preview

An agent skill (Claude Code, Codex and other [Agent Skills](https://agentskills.io) clients) that
keeps a web project's dev server running and reachable from your phone over your
[Tailscale](https://tailscale.com) tailnet. You give feedback, the agent edits, and the page on
your phone updates within seconds through hot reload, without waiting for CI or a deploy.

```
$ preview start --tls --expose 4175 -- npm run demo
https://my-mac.example-tailnet.ts.net:5173
  also https://my-mac.example-tailnet.ts.net:4175
```

Tested on fresh Vite + React (npm and pnpm), SvelteKit and Next.js 16 apps: start in 1–3 s,
an edit on the phone 0.1–0.2 s after saving, no full reload.

## Requirements

- macOS or Linux with `bash`, `curl`, `python3`
- `tailscale` logged in, with HTTPS certificates enabled for the tailnet (Tailscale admin console ›
  DNS › HTTPS; on Headscale: TLS for MagicDNS names). Without it, `--local` serves this machine
  only.

## Install

```
git clone https://github.com/timongentzsch/live-preview ~/.claude/skills/live-preview
```

(or `~/.codex/skills/live-preview` for Codex). The agent reads [SKILL.md](SKILL.md); the
command alone is `scripts/preview help`.

## How it works

`preview start` finds the dev command (Vite, SvelteKit, Astro, Next with npm, pnpm, yarn or bun;
any other with an explicit command), runs it in its own session, waits until it answers on
`127.0.0.1:<port>`, and runs `tailscale serve` for that port (and any `--expose`d ones):
the tailnet terminates HTTPS and proxies to the local port, or with `--tls` passes TLS through to
a dev server that serves the machine's tailnet certificate itself. The command gets the public
URLs as `PREVIEW_URL` / `PREVIEW_URL_<port>` so the app can build links the phone can follow.
`preview stop` ends the process group and removes the serves.

## License

MIT, see [LICENSE](LICENSE).
