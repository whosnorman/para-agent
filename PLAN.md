# Mac Studio Agent System — Build Plan

Goal: set up an autonomous agent on the Mac Studio that develops iOS app changes, tests them on a physical iPhone, and pushes builds to TestFlight — controllable from a Telegram group. The agent runs as a **dedicated `hermes` user account** to keep blast radius small while preserving your main user's Apple ID, Xcode install, and existing setup. End-of-day target: one feature shipped via Telegram to TestFlight.

---

## Confirmed decisions

| Decision | Choice |
|---|---|
| Strategy | **Dedicated `hermes` user account** (not full wipe). Main user keeps Apple ID + existing apps. |
| Agent harness | **Hermes Agent** (Nous Research) — https://hermes-agent.nousresearch.com/docs/ |
| Model | `claude-opus-4-7` via Anthropic API |
| iOS device control | **TapKit** MCP (USB-connected iPhone) |
| Remote access | **Tailscale** (SSH + Screen Sharing, system-level) + optional **Cloudflare Tunnel** |
| Secrets storage | hermes user's macOS Keychain → exported as env vars by launchd |
| Telegram auth | Open group; anyone can issue commands and `/approve` |
| Guardrails | Hard daily API spend cap • No push to `main` without `/approve` • Telegram notification on every external action • Auto-kill long-running tasks |
| iOS app | Exists in App Store Connect; bundle ID known; signing certs already in main user's keychain |

---

## Why dedicated user instead of full wipe

Running the agent as its own user account neutralizes most blast-radius concerns without losing a day to a wipe + reinstall:

- Hermes can't read `/Users/mattohagan` without sudo → no accidental access to your SSH keys, git history, browser sessions, dev tool credentials
- Fresh git identity → no commits as your personal email
- Fresh keychain → no cross-contamination of saved credentials
- Fresh shell config → no inherited env vars / aliases pointing at old AWS/GCP/etc. accounts
- Agent screenshots only capture the hermes user's (empty) desktop → no notification leaks to Telegram
- Xcode (in `/Applications`) is shared across users → no 40GB redownload, no signing toolchain reinstall

Tradeoff: system-level state (Wi-Fi passwords, configuration profiles, system launchd, `/Library`) is shared and survives. Brief audit in Phase 1 covers that.

---

## Architecture

```
 ┌──────────────────────────┐
 │ Telegram group           │  anyone can command
 └──────────┬───────────────┘
            │  (Hermes built-in Telegram integration)
 ┌──────────▼──────────────────────────────────────┐
 │ Hermes Agent (runs as `hermes` user)            │
 │  • Model: claude-opus-4-7 via Anthropic API     │
 │  • MCPs: TapKit, Linear, GitHub                 │
 │  • Custom skills:                               │
 │      design-doc-then-approve                    │
 │      ios-build (xcodebuild)                     │
 │      testflight-upload (fastlane pilot)         │
 │      device-screenshot (TapKit wrapper)         │
 │  • launchd-managed, restarts on crash/reboot    │
 │  • Sandboxed to /Users/hermes — can't read main │
 │    user's files without sudo                    │
 └──────────┬──────────────────────────────────────┘
            │
 ┌──────────▼────────────┐    ┌───────────────────┐
 │ iPhone via TapKit     │    │ App Store Connect │
 │ (USB-tethered)        │    │ fastlane pilot    │
 └───────────────────────┘    └───────────────────┘

 Cross-cutting (system-level, shared across users):
  • Tailscale: SSH + Screen Sharing from anywhere (tailnet-only)
  • Cloudflare Tunnel: optional public status dashboard with Access auth
```

Agent runtime workflow:
1. Telegram message → Hermes interprets as task
2. Agent writes a **technical design doc** to the repo + posts it to Telegram
3. Wait for `/approve` reply (anyone in the group)
4. Implement on a feature branch (never push directly to `main`)
5. Build via `xcodebuild`, install on the USB iPhone, drive with TapKit, screenshot the new feature
6. Post screenshot back to Telegram for review
7. On second `/approve`: `fastlane pilot upload` to TestFlight, post the build link
8. Update Linear ticket status throughout

---

## Phase 0 — Gather credentials & info (~30–45 min)

Do this first; needed regardless of approach. Most can be done from any device.

**Web prep (parallel):**
- [ ] **App Store Connect API key**: App Store Connect → Users and Access → Integrations → Keys → Generate. **Role: Admin** (App Manager won't let fastlane upload). Download the `.p8` immediately (one-time download). Save Key ID + Issuer ID.
- [ ] **Anthropic API key**: console.anthropic.com → API Keys → create one named `hermes-mac-studio`. Note monthly spend cap.
- [ ] **Telegram bot**: DM `@BotFather` → `/newbot` → save token. Add bot to your group, send any message, then `curl https://api.telegram.org/bot<TOKEN>/getUpdates` to get the chat ID.
- [ ] **Linear API token**: Linear → Settings → API → Personal API key.
- [ ] **GitHub PAT or SSH deploy key** for the hermes user to clone/push (don't reuse your personal SSH key).
- [ ] **Cloudflare account** (free tier) — only if you want the optional status page.

**From your main user (now, on this Mac):**
- [ ] **Export signing certs from main user's keychain**: Keychain Access → find `Apple Distribution: …` and `Apple Development: …` → right-click → **Export `.p12` WITH PRIVATE KEY**. Save to `~/Desktop/hermes-bootstrap/`. *Without the private key, the cert is useless.*
- [ ] **Copy provisioning profiles**: `cp -R ~/Library/MobileDevice/Provisioning\ Profiles/ ~/Desktop/hermes-bootstrap/profiles/`
- [ ] (Optional) **Push iOS repo** to remote if there's uncommitted work — the hermes user will do a fresh clone.

**Info to write down (you'll plug these into the hermes user setup):**
- Apple Developer **Team ID**
- iOS app **bundle ID** + Xcode scheme + workspace/project name
- Current TestFlight **build number** (so we don't collide)
- iOS repo URL
- Anthropic API key, Linear API key, Telegram bot token, Telegram chat ID
- ASC: Key ID, Issuer ID, `.p8` file path

---

## Phase 1 — Create `hermes` user + system audit (~30 min)

**Create the user:**
1. System Settings → Users & Groups → Add Account
2. Account type: **Administrator** (needed for `xcodebuild`, fastlane installing tools, and TapKit's device access — we'll harden later if you want)
3. Full name: `Hermes Agent` · Account name: `hermes`
4. Strong password, save to your password manager
5. Don't enable auto-login for this account

**Audit system-level state (still shared across users):**
```bash
# Wi-Fi networks — forget anything sensitive
# System Settings → Network → Wi-Fi → Advanced → forget non-essential

# Bluetooth pairings — remove anything sensitive
# System Settings → Bluetooth → remove devices

# Configuration profiles (MDM, enterprise certs) — should usually be empty
# System Settings → Privacy & Security → Profiles

# System-level launchd agents/daemons — review for anything unexpected
sudo ls /Library/LaunchDaemons
sudo ls /Library/LaunchAgents
ls /Library/Application\ Support  # quick scan

# VPN profiles
# System Settings → Network → look for unexpected entries
```

**Remote access (system-level, benefits both users):**
1. Install Tailscale (cask) on your main user: `brew install --cask tailscale`. Log in, enable **Magic DNS**.
2. System Settings → General → Sharing → enable **Remote Login (SSH)** and **Screen Sharing**. For each, **add the `hermes` user** to the allowed list (and your main user if not already).
3. Restrict both services to local users — tailnet handles network-level auth.
4. (Optional) `brew install cloudflared` — defer Cloudflare Tunnel setup until after MVP works.

Now log out of your main user and log into `hermes` for the rest of the phases.

---

## Phase 2 — Install dev toolchain for hermes user (~30–60 min)

**Shared resources you can reuse:**
- **Xcode** is in `/Applications` — already installed, accessible to hermes. On first launch: `sudo xcodebuild -license accept` (run as hermes; needs sudo once), then open Xcode UI → accept additional components install → Settings → Accounts → sign in with your Apple ID (or a dedicated dev Apple ID) so Xcode can download platform support.
- **Xcode CLT** is system-wide: `xcode-select --install` already done by main user. Hermes inherits it.

**Per-hermes-user installs:**

```bash
# 1. Homebrew — install fresh for hermes (keeps it cleanly separated from main user's brew)
# Note: this installs to /opt/homebrew with ownership granted to whoever runs the installer.
# If main user already owns /opt/homebrew, EITHER:
#   (a) chown to hermes:  sudo chown -R hermes:admin /opt/homebrew    (gives hermes ownership; main user still has read)
#   (b) leave it, hermes uses /opt/homebrew read-only and installs personal tools via mise/asdf
# Path (a) is simpler — recommended.

# Add Homebrew to hermes's PATH
echo 'eval "$(/opt/homebrew/bin/brew shellenv)"' >> ~/.zprofile
source ~/.zprofile

# 2. Toolchain
brew install git node python@3.12 gh jq
brew install fastlane

# 3. Verify
xcodebuild -version
fastlane --version
gh --version
```

**Set hermes's git identity (dedicated, not your personal email):**
```bash
git config --global user.name "Hermes Agent"
git config --global user.email "hermes-agent@<your-domain-or-noreply>"   # or use a GitHub noreply address
git config --global init.defaultBranch main
```

**Generate hermes-specific SSH key (don't reuse personal key):**
```bash
ssh-keygen -t ed25519 -C "hermes-agent@macstudio" -f ~/.ssh/id_ed25519 -N ""
cat ~/.ssh/id_ed25519.pub
# Add this public key to GitHub as a deploy key for the iOS repo (read+write)
# OR as a separate SSH key on a dedicated bot GitHub account
```

**GitHub auth:**
```bash
gh auth login   # use HTTPS + PAT, or SSH with the key above
```

**Import signing certs + provisioning profiles into hermes's keychain:**
```bash
# Open the .p12 files from ~/Desktop/hermes-bootstrap/ (you exported them in Phase 0)
# Double-click each → enter the export password → they import into hermes's login keychain

# Copy provisioning profiles into hermes's path:
mkdir -p ~/Library/MobileDevice/Provisioning\ Profiles
cp /Users/mattohagan/Desktop/hermes-bootstrap/profiles/* ~/Library/MobileDevice/Provisioning\ Profiles/
# (You may need to grant Terminal Full Disk Access in System Settings → Privacy & Security to read main user's Desktop)
# Alternative: drop the bootstrap folder in /Users/Shared/ instead of main user's Desktop
```

**Clone the iOS repo into hermes's home:**
```bash
mkdir -p ~/dev
cd ~/dev
git clone <iOS-repo-URL>
cd <repo>
```

**Stash ASC API key for fastlane:**
```bash
mkdir -p ~/.appstoreconnect
mv /Users/Shared/hermes-bootstrap/<key>.p8 ~/.appstoreconnect/
# Build the fastlane key JSON wrapper — fastlane needs this format:
cat > ~/.appstoreconnect/key.json <<EOF
{
  "key_id": "<ASC_KEY_ID>",
  "issuer_id": "<ASC_ISSUER_ID>",
  "key": "$(cat ~/.appstoreconnect/<key>.p8 | sed ':a;N;$!ba;s/\n/\\n/g')",
  "in_house": false
}
EOF
chmod 600 ~/.appstoreconnect/key.json
```

---

## Phase 3 — Hermes Agent install + config (~1hr)

```bash
# 1. Install Hermes (as hermes user)
curl -fsSL https://raw.githubusercontent.com/NousResearch/hermes-agent/main/scripts/install.sh | bash

# 2. Store secrets in hermes's user Keychain
security add-generic-password -a "$USER" -s ANTHROPIC_API_KEY  -w "sk-ant-..."
security add-generic-password -a "$USER" -s TELEGRAM_BOT_TOKEN -w "..."
security add-generic-password -a "$USER" -s TELEGRAM_CHAT_ID   -w "..."
security add-generic-password -a "$USER" -s LINEAR_API_KEY     -w "..."
security add-generic-password -a "$USER" -s ASC_API_KEY_ID     -w "..."
security add-generic-password -a "$USER" -s ASC_ISSUER_ID      -w "..."
```

**Configure Hermes** (consult `hermes-agent.nousresearch.com/docs/` for exact config schema at install time):
- Model endpoint: Anthropic, `claude-opus-4-7`
- Telegram integration: bot token + chat ID
- MCP servers:
  - `tapkit` (per TapKit docs — install MCP config in hermes's home, not main user's)
  - `linear` (token from Keychain)
  - `github` (uses `gh` auth from Phase 2)
- Working directory: `/Users/hermes/dev/<repo>`

**Drop a CLAUDE.md / agent context file at repo root** describing:
- Design-doc-first workflow (must write `docs/design/<task-slug>.md` and post to Telegram before coding)
- Feature-branch-only (never push to `main` without `/approve`)
- Build command + scheme name
- TestFlight deploy command
- Git identity: this is the hermes-agent identity; never commit as anyone else

---

## Phase 4 — Custom skills (~2hr)

Three thin skill wrappers. Each is a short shell script + skill metadata YAML in the Hermes skills directory.

**`design-doc-review`**
- Input: task description
- Action: writes `docs/design/<slug>.md` with summary, approach, files-touched, risks
- Posts to Telegram, then awaits `/approve` reply mentioning the slug
- Blocks the task until approval

**`ios-build`**
```bash
xcodebuild \
  -workspace <Name>.xcworkspace \
  -scheme <Scheme> \
  -configuration Release \
  -destination 'generic/platform=iOS' \
  -archivePath build/<Name>.xcarchive \
  archive

xcodebuild \
  -exportArchive \
  -archivePath build/<Name>.xcarchive \
  -exportOptionsPlist exportOptions.plist \
  -exportPath build/
```
Returns IPA path on success, parsed error on failure.

**`testflight-upload`**
```bash
fastlane pilot upload \
  --api_key_path ~/.appstoreconnect/key.json \
  --ipa build/<Name>.ipa \
  --skip_waiting_for_build_processing false
```
Posts the build number + TestFlight link to Telegram when done.

**`device-screenshot`** — thin wrapper that calls TapKit MCP screenshot tool, saves to `~/dev/<repo>/screenshots/`, returns file path so Hermes can post it to Telegram.

---

## Phase 5 — Device + TestFlight dry run (~2–3hr)

**Do this BEFORE letting the agent drive end-to-end.** First-time fastlane always surfaces cert/provisioning issues; debug as a human, not via Telegram.

1. **Plug in iPhone via USB.** On the phone: Settings → General → VPN & Device Management → trust the developer cert. In Xcode (running as hermes user) → Window → Devices and Simulators → confirm the phone shows up.
2. Open the iOS project in Xcode → Signing & Capabilities → confirm Team + provisioning profile match.
3. Build and install to the device manually from Xcode → confirm app launches.
4. Verify TapKit can see the phone from hermes user: try a screenshot, a tap, read it back.
5. Do one **manual** `fastlane pilot upload`:
   ```bash
   cd ~/dev/<repo>
   fastlane init   # if not already done; choose "Manual setup"
   # Edit fastlane/Appfile: bundle ID + team ID
   # Edit fastlane/Fastfile: add a `lane :beta` that wraps the upload command above
   fastlane beta
   ```
6. Confirm the build shows in App Store Connect → TestFlight → and finishes processing (~5–15 min).

---

## Phase 6 — End-to-end demo via Telegram (~1hr)

1. Set up Hermes as a launchd agent. Create `~/Library/LaunchAgents/agent.hermes.plist` (under hermes user):
   - Load secrets from Keychain into env at start (use a wrapper script that calls `security find-generic-password -w -s NAME`)
   - Set working directory to `/Users/hermes/dev/<repo>`
   - `KeepAlive=true` so it restarts on crash
   - `RunAtLoad=true` so it survives reboot
   - `launchctl load ~/Library/LaunchAgents/agent.hermes.plist`
2. Verify in Telegram: send a `/status` (or whatever Hermes's built-in is) and confirm the agent responds.
3. Send a small change request, e.g. "Change the home screen welcome text from X to Y, screenshot it, push to TestFlight."
4. Agent posts design doc → reply `/approve` → agent codes on a feature branch → builds → installs on phone → TapKit screenshot posted to chat → reply `/approve` again → TestFlight upload → link posted to chat.
5. On your phone, open TestFlight, see the new build, install.

---

## Guardrails (configure in Phase 3/4)

- **Hard daily API spend cap**: $50/day to start. Hermes refuses new tasks past the threshold; sends a Telegram alert. Tune up after a week of observation.
- **No push to `main` without `/approve`**: enforce in the `git-push` skill — agent can push to `feature/*` freely; `main` requires a separate `/approve-merge` from the group.
- **Telegram notification on every external action**: TestFlight upload, GitHub push, Linear status change all post to the group.
- **Auto-kill long-running tasks**: 30-minute default per task; agent posts a recap and exits.
- **No access to main user's files**: enforced by macOS permissions — hermes can't read `/Users/mattohagan` without sudo. Don't give the agent sudo.

---

## Remote access details

**Tailscale** (primary):
- After install + login, the Mac gets a `100.x.x.x` IP and a `<machine>.<tailnet>.ts.net` hostname
- From any device on your tailnet: `ssh hermes@<machine>.<tailnet>.ts.net` (debug the agent) or `ssh mattohagan@<machine>.<tailnet>.ts.net` (your main user)
- Screen control: Finder → Go → Connect to Server → `vnc://<machine>.<tailnet>.ts.net`

**Cloudflare Tunnel** (optional, defer):
- `cloudflared tunnel login` → authorize in browser
- `cloudflared tunnel create hermes-status`
- DNS route to your domain → local status endpoint (e.g. `localhost:8080`)
- Protect with **Cloudflare Access** policy (email-based auth)

Don't bother with the tunnel for MVP — Tailscale covers "I need to debug it when away."

---

## Open follow-ups (not blocking today)

- Maestro for repeatable feature regression flows (adds ~2hr — defer)
- Web repos support: clone any web repo into `~/dev/`, Hermes works the same (no extra setup needed beyond Node/Python)
- Multi-user `/approve` workflow if you decide later to gate `main` behind two-person approval
- Per-task git worktrees if concurrent requests become a thing
- Log dashboard (web UI on Cloudflare-tunneled port) for at-a-glance "what is the agent doing right now"
- Demote `hermes` to non-admin after verifying everything works — minimizes sudo blast radius

---

## What to do RIGHT NOW

1. Work through Phase 0 — gather credentials, export signing certs, web account prep.
2. Create the `hermes` user (Phase 1), do the system audit, set up Tailscale.
3. Log in as `hermes`, work through Phase 2 (toolchain) → Phase 3 (Hermes install) → Phase 4 (skills).
4. Phase 5: manual TestFlight upload first (debug certs as a human).
5. Phase 6: end-to-end demo from Telegram.

If you hit a wall on any phase, debug it before continuing — the later phases assume earlier ones work.
