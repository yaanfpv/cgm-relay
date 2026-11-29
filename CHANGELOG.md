# Changelog

All notable changes to this project are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/).

## [Unreleased]

### Changed

- Updated the built-in Tailscale and the SQLite driver to their latest releases.

## [1.1.2] - 2026-11-19

### Fixed

- Keep this Mac awake now works on a laptop where another app, such as Amphetamine, already allows the sleep setting: turning it on asks for your password and sets up CGM Relay's own permission.
- When CGM Relay can't change the sleep setting because its permission is missing, it now says so.

## [1.1.1] - 2026-11-18

### Fixed

- CGM Relay keeps your settings, and opens normally, when macOS fails to hand them back, instead of starting setup again.
- When Settings doesn't open from the menu bar panel, CGM Relay tries once more.
- CGM Relay no longer quits when you press Stop just after Start.

## [1.1.0] - 2026-11-16

### Added

- Keep this Mac awake while the relay runs, from setup or Settings: plugged in, it stays awake with the lid closed, and on battery it sleeps as usual. It asks for your password once, and for Login Items approval so the Mac can sleep after a crash.
- Use the Tailscale built into CGM Relay: choose it with a button and sign in once. Your phone gets a public https address that needs your token for your readings, and nothing to install.
- Settings warns you before your Tailscale sign-in expires. Switching to your own Tailscale or to This Mac only logs this Mac out of your Tailscale account, where it stays listed as expired until you remove it.
- Signing out of LibreLinkUp keeps the built-in address, so it works again when you sign back in.
- Sweet Dreams and Zukka join the follower apps in Connect. Sweet Dreams needs the built-in address, and Connect offers to switch.
- Updating from an earlier version opens a short "What's New in This Update" window with only the new steps. Later closes it until the next launch.

### Changed

- A follower app that checks the connection with a wrong token now gets Nightscout's "unauthorized" answer, so a mistyped token shows up at setup.
- Follower apps that ask for insulin and carbs on board get Nightscout's own empty answer.
- The local network route is removed in favour of Tailscale. If you used it, the relay stays on this Mac only until you choose a Tailscale way, and the saved certificate is deleted.
- The libraries CGM Relay is built on are updated.

### Fixed

- Opening CGM Relay while it is already running brings the running copy forward.
- A second copy started at the same moment can no longer undo the sign-in or keys the first one saved.
- Stopping the relay signals only the processes CGM Relay started.
- Stopping the relay, or retrying a Tailscale logout, no longer waits forever when something outside CGM Relay has paused one of its background processes.
- If CGM Relay can't confirm that its relay stopped, it asks you to quit and reopen the app, and until you do it never starts a second relay or lets another of its own processes use its Tailscale folder.
- The logout of the built-in Tailscale no longer sends its node's logs to Tailscale, the same as the relay itself.
- The helper that lets the Mac sleep again after a crash now ends a command that hangs after 10 seconds instead of waiting for it forever.
- After a restart, a status check that finishes late no longer puts the old relay's status back in the menu.
- A quick second click on a slow action, such as leaving the built-in route, signing in, or turning on Tailscale HTTPS or keep-awake, no longer starts it twice, and Use My Tailscale is unavailable while a leave runs.
- A double click on Start starts the relay once, and a Stop, a sign-out, a quit or a settings change made while the relay is starting takes effect once that start has finished.
- Turning Tailscale HTTPS on or off no longer runs its command a second time while the first may still be running.

## [1.0.2] - 2026-10-14

### Changed

- The certificate sheet now says the certificate is made only for your Mac's own name and private network addresses, without promising what your phone will enforce.
- The page that hands a phone the certificate serves a few connections at a time, so a busy network can't hold the app up while it is open.
- Failed connection attempts to the relay's Wi-Fi address no longer fill the log with other devices' addresses.

## [1.0.1] - 2026-10-13

### Changed

- Choose how your phone reaches your Mac at any time, in setup and in Settings. Tailscale HTTPS sits in the same list as your tailnet and your local network, and nothing is greyed out while it is on. Switching to another way leaves Tailscale HTTPS set up in Tailscale, turning it off never changes your choice, and CGM Relay never turns it on for you, even when it finds one left by an earlier install.
- Setting up HTTPS on a phone now asks which phone you have first, leaves Tailscale out of it, and lists the steps an iPhone actually shows, from allowing the download to the check mark at the end.
- After you change the port, CGM Relay tells you that follower apps on the old address need the new one, in Settings and once in the menu.

### Fixed

- A port another app holds is refused when you press Return, whichever address that app listens on, including loopback only and IPv6.
- After you turn off Tailscale HTTPS in CGM Relay, the port stays editable even if Tailscale then stops.

## [1.0.0] - 2026-10-11

### Added

- A Mac menu bar app that checks your LibreLinkUp account about once a minute and keeps every reading it fetches, so a follower app on your phone catches up when it opens, even after a night asleep. A minute it didn't fetch, for example while your Mac was off or your phone was offline, is covered only by LibreLinkUp's own history of one reading every 15 minutes.
- Works with xDrip4iOS, xDrip+, LoopFollow, Nightguard and any app that follows a Nightscout site: CGM Relay serves the part of the Nightscout API those apps use, accepts every token form they send, and compresses large responses for apps that ask.
- First-launch setup: a short safety notice, then sign in to LibreLinkUp (checked before anything is saved, with a plain reason when a check fails), choose how your phone reaches your Mac, connect your app, and turn on Open at Login. Setup finishes only once a phone can actually reach the Mac, and moves to a free port when the default is taken.
- Connect your app without typing the token: pick your app and scan its QR code. xDrip+ and LoopFollow import their settings straight from it; xDrip4iOS and Nightguard open a short-lived page served by the relay with each value and its own Copy button, and the token is never in the code. The steps follow each app's own settings screen, in the order it asks.
- One-click Tailscale HTTPS: a private address your phone reaches at home and away, with no port forwarding. It takes port 443, or the nearest free port above it when something else on your tailnet already serves 443.
- HTTPS on your home Wi-Fi without a public certificate: CGM Relay keeps its own small certificate authority for your Mac's `.local` name and private network addresses, and a guided sheet hands each phone its certificate once by scanning a code. Every address it gives a follower app on your local network is https, so readings never cross your Wi-Fi in plaintext.
- A calm menu bar icon that stays monochrome while readings are current, turns amber when one is late and red when something stops, and shows the latest reading and its trend beside it unless you turn that off. The menu shows the reading, how fresh it is, and whether your app is keeping up.
- Button labels that read clearly in Light and Dark, including in a window behind another app: white on a deeper teal in Light, and a readable grey when the window is in the background or the button isn't available yet.
- Readings encrypted on your Mac (AES-256-GCM, key in your Keychain), kept 30 days by default and adjustable from 1 to 90; lowering the number asks before anything is deleted. The relay's local status port needs a secret the app and its relay share, so another program on the Mac cannot read your follower token through it.
- Optional alerts when no new reading arrives for a while and when sign-in is failing, with a plain note that alerts can be late or missed and don't replace the official app's alarms.
- In-app updates from GitHub: a quiet daily check, a signed download, and an install the next time you quit, with What's New in Settings and About. Turn the check off in Settings > Updates.
- Settings for your account, connecting apps, units (mg/dL or mmol/L), retention, port and who can reach the relay, alerts, updates, and an About page with Copy Diagnostics, Report a Bug and Suggest a Feature.
- The menu opens from the keyboard and from VoiceOver as well as a click, and the right-click menu offers Settings, Report a Bug and Quit.
- Run it on a Linux server instead of a Mac: a single `cgm-relay` program with `setup` and `serve`, configured by a file or environment variables, with a loopback-only status page.
- A disk image that opens to a window showing where to drag CGM Relay.
- If the saved readings can't be opened (after a Keychain reset, a restored backup or a move to a new Mac), the menu says what happened and offers Start Fresh, which moves the old file aside rather than deleting it. A second copy opened by mistake says the first one is running and offers to try again once it quits.
- Its own app icon.
- The engine's log names each skipped stretch with how many checks saw the earlier reading in between, how many failed, and the longest time between checks, so a gap can be traced to the phone's uploads or to the relay's timing.
- For contributors: a fake LibreLinkUp server (`go run ./cmd/llufake`) and development launch arguments, so the engine and the app run end to end without a real account and never touch an installed copy.
- For contributors: pull request checks for Go formatting, vet, tests and build, Swift tests, the Mac app build and the changelog entry, each naming the failing file and line where there is one and the command to run it, one final `gate` check that passes only when the build and test checks have, and the changelog entry as a check of its own.
- For maintainers: release tooling that builds, signs, notarizes, publishes and verifies a release.
