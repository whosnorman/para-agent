# Pari

The Mac Studio agent. Runs as the `para` user, talks to a small group on Telegram, drives Norm's repos.

> Built on [Hermes Agent](https://hermes-agent.nousresearch.com/docs/) (Nous Research). Model: `claude-opus-4-7` via Anthropic.

## Architecture

![Pari system architecture](docs/architecture.jpg)

### Components

**Telegram** — primary control surface. Approved-users allowlist (`TELEGRAM_ALLOWED_USERS` in `~/.hermes/.env`). Slack is open for "multiple threads" exploration.

**Hermes Agent** (on the Mac Studio) — the runtime. One process, persistent memory + skills, full tool access (terminal, file, browser, Linear MCP, GitHub via `gh`, vision, etc.).

**Claude Opus 4.7** — the brain. Provider: Anthropic, configured in `~/.hermes/config.yaml`.

### Repos Pari works on

| Repo | Type | Deploy path |
|---|---|---|
| **para-agent** | Notes / this doc | n/a |
| **paragonday-systems-website** | Web (static HTML/CSS) | Norm clicks Sync & Deploy in Replit (pulls from GitHub main) |
| **paragonday-calendar** | Web (Next.js) | Auto-deploys on merge to main (Vercel?) |
| **paragonday-ios** | Native iOS (SwiftUI) | Fastlane not tested yet; developer adds invites to new build → AppStoreConnect |

All clones live under `~/github/<repo>/`.

## Open questions

- **Multiple threads** — how does Pari handle parallel conversations or parallel work? Slack? Telegram topics? Worktrees per task?
- **Fastlane lane for `paragonday-ios`** — not yet wired up; TestFlight uploads still manual.
- **Vercel** confirmation for `paragonday-calendar` deploy target.

## Related

- [`PLAN.md`](PLAN.md) — original build plan (Phase 0–6). Some of it has shifted; treat as historical.
