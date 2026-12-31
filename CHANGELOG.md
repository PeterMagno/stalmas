# Changelog

All notable changes to STALMAS are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).
Release notes for testers: [v1.0.0-beta.9](docs/releases/v1.0.0-beta.9.md) ([Español](docs/releases/v1.0.0-beta.9.es.md)).

## [1.0.0-beta.9] — closed testing (Google Play, versionCode 17)

### Fixed
- Importing a local model file that cannot be used for chat now shows a message and refreshes the installed list.
- Hugging Face downloads with the generic file name `model` are saved with the author and repository name, so they no longer overwrite each other.

## [1.0.0-beta.8] — closed testing (Google Play, versionCode 16)

### Changed
- "Allow self-signed certificates" now also works on public hosts: the app asks you to trust the certificate fingerprint (SHA-256) the first time and warns if it changes.

### Fixed
- In Swarm, `ingress` and `docker_gwbridge` are treated as system networks.
- Images without a tag but with a digest are no longer shown as dangling.
- The Start/Stop progress bar stays until the new state is shown.

## [1.0.0-beta.7] — closed testing (Google Play, versionCode 15)

### Added
- Docker Swarm with several nodes (Portainer Agent): volumes and images from all nodes with per-node deletion and cleanup, and stacks created from the command line shown as External, read-only.

### Fixed
- In Swarm, container details, logs, stats, actions and console failed on nodes other than the one answering (403, 404, 500).
- Dashboard "Stopped" and "Running" now open the filtered list; large counts fit inside the ring.
- The container list keeps its scroll position.
- The local model download notification stayed at 99%, and chatting during the download showed a contradictory error.
- Turning off device details in a report removes the whole block; errors shown on screen are included in recent events.

### Known issues
- In Swarm, `ingress` and `docker_gwbridge` are listed as unused networks.

## [1.0.0-beta.6] — closed testing (Google Play, versionCode 14)

### Changed
- Leaving the form after a failed connection (Portainer or Linux SSH) now asks whether to keep editing, discard or save without verifying. A Linux server saved this way shows "Unverified".

## [1.0.0-beta.5] — closed testing (Google Play, versionCode 13)

### Added
- Pull to refresh on Servers, showing the error when a server is down.

### Fixed
- An environment could stay DOWN after recovering until the app was closed.
- The widget setup screen now respects the system bars.

## [1.0.0-beta.4] — closed testing (Google Play, versionCode 12)

Includes the changes of beta.3, which was not released to closed testing.

### Changed
- Portainer "API Key" is now **Access token (API key)**, with in-app help for SSO, OIDC and 2FA accounts; surrounding spaces are trimmed.
- Background monitoring has a time budget per check and shorter timeouts, and warns when Android may pause it to save battery.

### Fixed
- AI chat showed raw LaTeX instead of readable symbols.
- The access token help went off screen.

## [1.0.0-beta.2] — closed testing (Google Play, versionCode 10)

### Added
- **Servers & Security:** direct Portainer (API Key or Username/Password, optional self-signed TLS) and Linux SSH connections (password or `.pem`/`.key` private key with first-connection TOFU host key verification); no accounts or middleman servers. Local SQLCipher (AES-256) database and AES-256-GCM preferences protected by the Android Keystore, PIN and biometric app lock, and encrypted AES-256 Google Drive backup (Pro).
- **Dashboard:** per-environment health overview (healthy, failing and stopped containers, live CPU/RAM, reclaimable space and quick actions), plus Pro customizable layouts, presets and extra cards ("All your servers", "AI diagnosis", "Last 24 h", "Activity", "Trend").
- **Containers & Logs:** start, stop, restart, pause, resume, rename, kill, delete, bulk actions, image updates (with full-stack redeploy option), in-container console (`exec`), live usage charts and processes, 6 h / 24 h / 7 d usage history (Pro), and colorized ANSI logs with search, error/warning filters, date ranges and `.log` export.
- **Stacks & Resources:** create stacks from Compose Editor, Git (Source on Portainer 2.45+ or URL/token on older versions) or templates; edit Compose and environment variables, redeploy, pull Git changes, inspect standalone containers, manage images and volumes, inspect read-only networks, and run safe cleanup (prune).
- **SSH Terminal:** `xterm-256color` emulator with Esc, Tab, Ctrl and arrow keys, command history (50 Free / 500 Pro), snippets (10 Free / unlimited with `{{name}}` variables Pro), customizable key row with cursor pad (Pro), and keep-screen-on option.
- **AI Assistant:** floating STALMAS assistant with cloud Gemini (BYOK, streaming, model selector and 7-day local usage count), Privacy Gatekeeper (automatic masking of IPs, domains, passwords and keys), dangerous command confirmation, response reporting, and Pro features: on-device local AI (LiteRT-LM), Auto/Local-first mode, reversible IP/host pseudonyms, per-server notes, custom skills, one-tap diagnostics for containers/logs/compose/storage, and full searchable/exportable history.
- **Monitoring & Widgets:** Summary home-screen widget (Free), per-container widget with Restart button (Pro), and background container/environment alerts with optional per-container watch (Pro).
- **Themes & Support:** bilingual UI (English / Spanish), Nord theme (Free) and OLED, Catppuccin and STALMAS themes (Pro), 3-sheet onboarding, Reports center (readable errors, "Ask the AI what it means" and reviewable email drafts).
