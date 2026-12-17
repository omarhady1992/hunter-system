# Omar RPG — Real-Life Character Sheet

A mobile-first, installable (PWA) Real-Life Character Sheet for Omar's calisthenics and diet journey: daily goals, XP, levels, five attributes (STR, END, SKILL, FUEL, WILL), ranks E to S, PR titles, Trials (4-weekly benchmark tests), recovery blocks (deload weeks), the Field Camp challenge and a Streak Reset / Recovery Audit tied to the max-2-consecutive-skips rule.

- Static site, no build: `index.html`, `engine.js` (pure XP/level/rank/attribute logic), `app.js` (UI), `style.css`, `sw.js`, `manifest.webmanifest`, `icons/` (includes the character portrait `icons/character.png`).
- **Tabs:** Sheet (portrait, level, XP, body metrics, attributes, earned titles, next session, records), Daily (today's session, fuel targets, goals, weekly goal, skill unlocks), Trials (benchmark checkpoints), Log (XP per day and daily history), Titles (unlocked and locked PR titles, XP rules, backup/restore).
- **No personal data lives in this repo.** The app reads `data.json` from the private `fitness-data` repo through the GitHub API, using the key the Calisthenics Tracker already stored in this browser (same origin `omarhady1992.github.io`), or a key pasted on first launch. All XP is recomputed from that log every time the app opens, so anything logged with `data.py` shows up automatically.
- Manual goal ticks (water, posture, midday fix, 100 g by mid-afternoon), attribute points, Trial results, skill unlocks and Recovery Audit progress are stored in the browser's localStorage under the same keys as before (`hunter.state`, `hunter.cache`, `hunter.cfg`), so saved state and the sync setup carry over. Points placed on the old stats carry over to the matching attributes (AGI → END, PER → SKILL, VIT → FUEL, INT → WILL). Titles has backup/restore.

## Apps (Windows and Android)

Downloads are on the [Releases page](https://github.com/omarhady1992/hunter-system/releases/latest): `Hunter-System-1.0.0.apk` (Android 6+), `Hunter-System-Setup-1.0.0.exe` (Windows 10/11 x64 installer) and a portable Windows zip. Both apps bundle these web files and work offline; on first launch they ask for a read-only fine-grained GitHub token (fitness-data, Contents: Read-only), stored only on that device. No token is built into the apps. Existing installs pick up this redesign the next time they load the bundled or hosted web files.

`packaging/` holds the build configs: Capacitor 7 for Android (signed with a private release key kept outside this repo), Electron 33 plus an NSIS script for Windows.
