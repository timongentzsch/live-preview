# live-preview

An [Agent Skill](https://agentskills.io) for any agent that reads `SKILL.md` (Claude Code, Codex, OpenCode and others) that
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
git clone https://github.com/timongentzsch/live-preview ~/.agents/skills/live-preview   # Codex, OpenCode, …
ln -s ~/.agents/skills/live-preview ~/.claude/skills/live-preview                         # Claude Code
```

The agent reads [SKILL.md](SKILL.md), which also
explains how it works; the command alone is `scripts/preview help`.

`evals/triggers.json` lists prompts that should and shouldn't load the skill; `python3 evals/run_triggers.py` measures how often an agent (Claude Code or Codex) loads it.

## License

MIT, see [LICENSE](LICENSE).
