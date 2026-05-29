# Pari — Build Plan & Status

Goal: an autonomous agent on the Mac Studio that develops iOS app changes, tests them on a physical iPhone, and pushes builds to TestFlight — controllable from a Telegram group. Runs as a **dedicated `para` user account** (now identified as **Pari**) to keep blast radius small while preserving the main user's Apple ID, Xcode install, and existing setup.

---

## Current status (May 2026)

**✅ Working today**
- Pari runs on the Mac Studio as user `para`, talking on Telegram (group "Pari Bot", home channel set).
- Hermes Agent installed, model `claude-opus-4-7` via Anthropic, persistent memory + skills.
- Telegram allowlist working (`TELEGRAM_ALLOWED_USERS` in `~/.hermes/.env`); restart-on-edit verified.
- Repos cloned + drivable end-to-end: `paragonday-systems-website` (was `paragonday-systems`), `paragonday-calendar`, `paragonday-ios`, `careering`, `pari-agent` (this repo).
- GitHub via `gh` CLI (HTTPS + PAT on `whosnorman`). PATs on `tealprocess/*` are read-only by default — Norm grants write per-repo when asked.
- Linear MCP wired up; Pari can read/write Paragonday project (`4cab006d-678c-4d39-8992-f9f0187102fe`) on team TEA.
- Web builds: Pari pushes to GitHub, Norm hits Sync & Deploy in Replit for `paragonday-systems-website`.
- iOS sim builds verified (`xcodebuild ... CODE_SIGNING_ALLOWED=NO` on booted iPhone 17 Pro sim `A7EADF9F-AD0C-4202-A9B8-0365D5D85BD6`). `idb` installed for tap/swipe automation.

**🚧 Not done yet**
- **TapKit MCP for physical device** — sim-only today; no USB-tethered iPhone driving from Pari.
- **Fastlane lane for `paragonday-ios`** — no `fastlane init`, no Fastfile, no automated TestFlight upload.
- **Signing certs / provisioning profiles** not imported into a fresh keychain — current setup reuses Norm's main user's certs.
- **launchd plist** for Pari — Hermes gateway is managed via `hermes gateway restart`, not a launchd-on-boot agent.
- **App Store Connect `.p8` key** not provisioned in `~/.appstoreconnect/`.
- **`/approve` workflow** for `main` pushes — not enforced; today Pari pushes to `main` after Norm verbally OKs.
- **Hard daily API spend cap** — not configured.
- **Cloudflare Tunnel** — deferred.

**🤔 Open questions**
- Multiple parallel conversations / threads — Slack? Telegram topics? Kanban? Not decided.
- Whether Pari needs its own GitHub identity (currently commits as `whosnorman`).
- Vercel vs other deploy target for `paragonday-calendar`.

---

## Confirmed decisions

| Decision | Choice |
|---|---|
| Strategy | **Dedicated `para` user account** (not full wipe). Main user keeps Apple ID + existing apps. ✅ |
| Agent harness | **Hermes Agent** (Nous Research) — https://hermes-agent.nousresearch.com/docs/ ✅ |
| Model | `claude-opus-4-7` via Anthropic API ✅ |
| iOS device control | **TapKit** MCP (USB-connected iPhone) — 🚧 not installed; idb works for sim |
| Remote access | **Tailscale** (SSH + Screen Sharing) + optional **Cloudflare Tunnel** |
| Secrets storage | `~/.hermes/.env` (env file), not Keychain. Pari reads from env file rather than chat-paste. |
| Telegram auth | Allowlist via `TELEGRAM_ALLOWED_USERS`; bot named "Pari" (renamed via BotFather). ✅ |
| Guardrails | Hard daily API spend cap • No push to `main` without `/approve` • Telegram notification on every external action • Auto-kill long-running tasks — 🚧 not enforced |
| iOS app | Exists in App Store Connect; bundle ID `systems.paragonday.app`; signing certs in main user's keychain. |

---

## Architecture

```
 ┌──────────────────────────┐
 │ Telegram group "Pari Bot"│  allowlist: TELEGRAM_ALLOWED_USERS
 └──────────┬───────────────┘
            │  (Hermes built-in Telegram integration)
 ┌──────────▼──────────────────────────────────────┐
 │ Pari = Hermes Agent (runs as `para` user)       │
 │  • Model: claude-opus-4-7 via Anthropic API     │
 │  • MCPs: Linear ✅                              │
 │  • MCPs planned: TapKit, GitHub                 │
 │  • Tools: terminal, file, browser, gh CLI,      │
 │    vision, idb, web                             │
 │  • Skills: hermes-agent, github-*, linear, …    │
 │  • Persistent memory + user profile             │
 │  • Sandboxed to /Users/para                     │
 └──────────┬──────────────────────────────────────┘
            │
 ┌──────────▼────────────┐    ┌───────────────────┐
 │ iOS Simulator ✅      │    │ App Store Connect │
 │ (iPhone 17 Pro sim)   │    │ fastlane pilot 🚧 │
 │ Physical device 🚧    │    │                   │
 └───────────────────────┘    └───────────────────┘

 Cross-cutting (system-level, shared across users):
  • Tailscale: SSH + Screen Sharing from anywhere
  • Cloudflare Tunnel: deferred
```

Aspirational runtime workflow (only partially built):
1. Telegram message → Pari interprets as task ✅
2. Pari writes a **technical design doc** to the repo + posts it to Telegram 🚧
3. Wait for `/approve` reply (anyone allowlisted) 🚧
4. Implement on a feature branch ✅
5. Build via `xcodebuild`, install on device, drive with TapKit, screenshot the new feature — partial (sim only)
6. Post screenshot back to Telegram ✅
7. On second `/approve`: `fastlane pilot upload` to TestFlight — 🚧 not built
8. Update Linear ticket status throughout — Pari can but doesn't auto-update

---

## What's left to wire up

Ordered roughly by what unblocks the most.

### A. Fastlane + TestFlight (the big one)

- [ ] App Store Connect API key: ASC → Users & Access → Integrations → Keys → generate, **role: Admin**. Save `.p8`, Key ID, Issuer ID.
- [ ] Stash at `~/.appstoreconnect/key.json` (fastlane wrapper format) with `chmod 600`.
- [ ] `cd ~/github/paragonday-ios && fastlane init` (already partial — `Gemfile`, `Fastfile`, `Appfile` are staged on `onboarding-v1` branch).
- [ ] Edit `fastlane/Appfile` with bundle ID `systems.paragonday.app` + team ID.
- [ ] Add a `lane :beta` that wraps `xcodebuild archive` + `pilot upload`.
- [ ] Do one **manual** `fastlane beta` run to surface cert/provisioning issues as a human.
- [ ] Confirm build appears in App Store Connect → TestFlight.
- [ ] Then create a `testflight-upload` skill so Pari can run it.

### B. Physical device control (TapKit)

- [ ] Install TapKit MCP per its docs into Pari's config (`~/.hermes/config.yaml` → `mcp.servers`).
- [ ] Plug in iPhone via USB. Trust the developer cert on the phone.
- [ ] In Xcode → Devices and Simulators → confirm phone visible.
- [ ] Manually build + install to device to confirm signing.
- [ ] Have Pari run a TapKit screenshot to verify end-to-end.

### C. Approval workflow

- [ ] `design-doc-then-approve` skill: when given a task, write `docs/design/<slug>.md`, post to Telegram, block until `/approve <slug>`.
- [ ] Branch-protection on `main` for `paragonday-ios` so even a slip-up can't bypass.
- [ ] `/approve-merge` separate from `/approve` for the merge step.

### D. Guardrails

- [ ] Daily API spend cap: $50/day to start. Refuses new tasks past threshold; Telegram alert.
- [ ] Telegram notification on every external action (TestFlight upload, GitHub push, Linear status change).
- [ ] Auto-kill: 30-minute default per task.

### E. Run-on-boot

- [ ] `~/Library/LaunchAgents/agent.pari.plist` with `KeepAlive=true` + `RunAtLoad=true`.
- [ ] Wrapper script that loads secrets from `~/.hermes/.env` (or Keychain if we migrate).
- [ ] `launchctl load`, verify survives reboot.

### F. Threading / parallelism (TBD)

- [ ] Decide: Slack? Telegram topics? Hermes Kanban?
- [ ] If multi-task: per-task git worktrees so concurrent work doesn't collide.

---

## Open follow-ups (not blocking)

- Maestro for repeatable feature regression flows
- Multi-user `/approve` if we ever gate `main` behind two-person approval
- Log dashboard (web UI on Cloudflare-tunneled port) for at-a-glance "what is Pari doing right now"
- Demote `para` to non-admin after verifying everything works — minimizes sudo blast radius
- Pari's own GitHub identity (vs committing as `whosnorman`)
- Cloudflare Tunnel for a public status page

---

## Historical reference: original Phase 0–6 plan

Kept below for context. Most of Phases 0–3 are done; Phase 4–6 are the work-remaining sections above (A–E).

<details>
<summary>Phase 0 — Gather credentials & info</summary>

**Web prep:**
- [x] Anthropic API key — `hermes-mac-studio`
- [x] Telegram bot — created via BotFather, renamed to Pari, allowlist in place
- [x] Linear API key — in `~/.hermes/.env`
- [x] GitHub PAT — `whosnorman` (HTTPS, gh CLI authed)
- [ ] App Store Connect API key (`.p8`) — **TODO**
- [ ] Cloudflare account — deferred

**From main user:**
- [ ] Export signing certs as `.p12` to fresh keychain — currently reusing main user's keychain
- [ ] Copy provisioning profiles to Pari's `~/Library/MobileDevice/Provisioning Profiles/`
- [x] iOS repo cloned to `~/github/paragonday-ios`

**Info written down:** bundle ID `systems.paragonday.app`, scheme = Paragonday (SwiftUI), iPhone 17 Pro sim UDID `A7EADF9F-AD0C-4202-A9B8-0365D5D85BD6`.
</details>

<details>
<summary>Phase 1 — Create `hermes` user + system audit</summary>

Done as `para` (not `hermes`). Tailscale not confirmed installed.
</details>

<details>
<summary>Phase 2 — Install dev toolchain</summary>

- [x] Homebrew, git, node, python, gh, jq
- [x] Xcode + CLT (shared from main user)
- [x] idb (`fb-idb` + `idb-companion`) for sim automation
- [ ] fastlane install + config — **TODO**
- [x] git identity (commits as `whosnorman`; may want a dedicated identity)
- [x] GitHub auth via `gh`
- [ ] Import signing certs to Pari's keychain — **TODO**
</details>

<details>
<summary>Phase 3 — Hermes install + config</summary>

- [x] Hermes installed at `~/.hermes/hermes-agent/`
- [x] Config in `~/.hermes/config.yaml`, secrets in `~/.hermes/.env`
- [x] Telegram integration live, gateway restartable
- [x] Linear MCP wired
- [ ] TapKit MCP — **TODO**
- [ ] GitHub MCP — using `gh` CLI directly instead; may add later
</details>

<details>
<summary>Phase 4 — Custom skills</summary>

- [ ] `design-doc-then-approve` — **TODO**
- [ ] `ios-build` (release archive, not sim) — **TODO**
- [ ] `testflight-upload` — **TODO**
- [ ] `device-screenshot` via TapKit — **TODO**
</details>

<details>
<summary>Phase 5 — Device + TestFlight dry run</summary>

Blocked on Phase 4. Sim works; physical device + fastlane do not.
</details>

<details>
<summary>Phase 6 — End-to-end demo via Telegram</summary>

Pari is conversationally end-to-end (Telegram → tasks → repo edits → pushes) but not yet TestFlight end-to-end. The full demo loop is the goal of completing sections A–C above.
</details>
