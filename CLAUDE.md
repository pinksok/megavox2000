# MegaVox 2000 - Development Guide

## Project Overview

Headless music player for Raspberry Pi with web-based control interface. Branded as "MegaVox 2000 - Mega Bass Digital XBS Processing System" with a retro 90s terminal aesthetic. Supports multiple music services via a provider abstraction layer.

**Active services**: YouTube Music (fully implemented), Spotify (stub), Pandora (stub).
**Auth**: Google OAuth2 device flow with QR code. YouTube Data API v3 for library. yt-dlp for audio. OAuth credentials can be updated from the web UI via `/auth/config` (no SSH needed).
**Distribution**: `prep-sd.sh` (Windows SD card prep), `install.sh` (direct Pi install), pre-built SD card images (planned).

## Branches

- **`main`** -- Production branch. Targets Raspberry Pi 3. No Bluetooth UI. Ships on SD card images.
- **`dev`** -- Development branch. Targets Raspberry Pi 5. Includes Bluetooth MPRIS and connect UI.

## Units: identical code, git lives on the PC

Two units run identical code from `main`:

| Unit | SSH | User | Role |
|---|---|---|---|
| **mega** (Pi 3) | `ssh mega` | `mega` | Primary unit |
| **mega2** (garage boombox) | `ssh mega2` | `pi` | Same code as mega |

- Workflow: edit in the PC clone (`C:\Github\megavox2000`), commit and push
  from the PC. Then pull on both units and restart the player:
  `ssh mega 'cd ~/megavox2000 && git pull --ff-only && systemctl --user restart megavox2000'`
  (same for `mega2`). Check nothing is playing first, the restart cuts it off.
- Never edit on the Pis. They only pull (public repo over HTTPS, no
  credentials on the Pis).
- The installed `~/megavox2000/megavox-boot.sh` is per-device (root-owned copy
  of `system/megavox-boot.sh` with `APP_USER` set, gitignored). When the
  template changes, reinstall it on each unit:
  `sudo cp system/megavox-boot.sh megavox-boot.sh && sudo sed -i "s|^APP_USER=.*|APP_USER=\"$USER\"|" megavox-boot.sh`
- Per-device data stays per-device (gitignored): history, volume, OAuth tokens,
  `cookies.txt`.

## Repository Structure

```
megavox2000/
├── app/                         # Application code
│   ├── app.py                   # Flask server, routes, captive portal, service registration
│   ├── config.py                # Paths, constants (BASE_DIR-relative)
│   ├── state.py                 # Shared mutable playback state
│   ├── history.py               # Local playback history
│   ├── player.py                # yt-dlp, ffplay, PulseAudio control
│   ├── mpris.py                 # MPRIS D-Bus for Bluetooth buttons (dev branch only)
│   ├── services.py              # Service registry/dispatcher
│   ├── service_youtube.py       # YouTube adapter (direct API v3, reads oauth_config.json)
│   ├── service_spotify.py       # Spotify adapter (stub)
│   ├── service_pandora.py       # Pandora adapter (stub)
│   ├── auth.py                  # Auth route dispatcher + /auth/config credential update
│   ├── library.py               # Library route dispatcher
│   ├── wifi_setup.py            # Wi-Fi onboarding Blueprint
│   ├── favicon.svg              # Browser icon
│   ├── oauth_config.json.example
│   └── templates/
│       ├── index.html           # Main web UI
│       └── setup.html           # Wi-Fi setup captive portal
├── system/                      # Systemd and boot config (templates)
│   ├── megavox2000.service      # User service template
│   ├── megavox-setup.service    # System boot service template
│   ├── megavox-boot.sh          # Boot script template
│   └── captive-portal.conf      # DNS hijack for AP mode
├── install.sh                   # Full setup script (runs on Pi)
├── prep-sd.sh                   # SD card prep from Windows (copies files, sets up firstrun)
├── build-image.md               # SD card image build instructions
├── README.md                    # End-user documentation
├── LICENSE                      # MIT
└── .gitignore
```

## Key Design Decisions

### No hardcoded secrets
OAuth credentials are loaded from `app/oauth_config.json` (gitignored). For SD card images, credentials are baked in during image build but never committed to git.

### YouTube Data API v3 (not ytmusicapi)
ytmusicapi's OAuth is broken (HTTP 400 on all calls). We bypass it entirely and call YouTube Data API v3 directly with `requests`. Search still uses ytmusicapi unauthenticated (no quota cost).

### yt-dlp playback auth (NOT anonymous as of 2026)
yt-dlp handles audio URL resolution. This is a SEPARATE auth path from the OAuth/Data API above -- OAuth tokens do NOT apply to yt-dlp. As of 2026 YouTube demands two things or playback fails:
- **Cookies** (`app/cookies.txt`, browser-exported Netscape format, gitignored) to pass the "confirm you're not a bot" wall. `yt_dlp_base_args()` in `player.py` auto-appends `--cookies` when the file exists. Cookies expire (days-weeks); `_bot_check_message()` surfaces an "expired" message to the UI. See README "YouTube cookies" for the export routine.
- **A JS challenge solver** for the "n challenge": a JS runtime + `yt-dlp[default]` pip (bundles `yt-dlp-ejs`). Primary runtime is **Node v22** (armv6l build from unofficial-builds.nodejs.org installed to `/opt`, symlinked at `/usr/local/bin/node` -- Debian's apt `nodejs` is v20, below yt-dlp's required v22, and Deno has no 32-bit ARM build). V8's JIT solves the challenge in ~2s vs ~60s interpreted by QuickJS, cutting track resolution from ~75-90s to ~18-20s on a Pi 3. The `quickjs` apt package stays installed as a fallback runtime. Runtime flags: `--js-runtimes node --js-runtimes quickjs` (see `yt_dlp_base_args()`). `resolve_url()` keeps a 90s timeout so the QuickJS fallback path still fits.
  - **Node build differs per unit**: mega has a 32-bit (armhf) userland and uses the armv6l unofficial build; **mega2 is a Pi 3B with a 64-bit (arm64) userland** and uses the official `node-v22.x-linux-arm64.tar.xz` from nodejs.org, same `/opt` + `/usr/local/bin/node` symlink. Check with `dpkg --print-architecture`. If `yt-dlp -v` shows `JS runtimes: node-20.x (unsupported)`, the symlink is missing and every track fails with "Requested format is not available".

### Keep yt-dlp current (YouTube breaks old versions)
YouTube changes regularly break old yt-dlp releases. On 2026-11-13 a 4-month-old yt-dlp (2026.07.04) on mega, plus the client list of the time, left every track on the 360p combined itag 18 (~30-80s to resolve), and mega2 (2026.03.17, node 20) could not play at all. Update on **each unit** (it's a system pip install, not in git; no restart needed since yt-dlp runs per track):
```
sudo pip install -U --break-system-packages "yt-dlp[default]"
```
- **Stale symptoms**: `yt-dlp -v` warns "older than 90 days"; warnings like "formats require a GVS PO Token" / "SABR-only streaming" / "Only images are available"; tracks skipping or "URL resolution timed out".
- **Player clients** (`YOUTUBE_PLAYER_CLIENTS` in `player.py`) are tied to what YouTube allows at the time. When updating yt-dlp doesn't fix it, re-test clients by fetching bytes from the resolved URL (`curl -r 0-300000 "$url"` -> expect 206), not just `-g`. The comment above the constant records the last test.
- **Test a unit end-to-end** without playing anything: `cd ~/megavox2000/app && python3 -c "import player; print(player.resolve_url('https://www.youtube.com/watch?v=7PP-J9vL3GE'))"` -> expect a URL with `itag=251` (audio-only), or `itag=18` while YouTube keeps audio-only SABR-gated (the case since 2026-11-24), no error. A `manifest.googlevideo.com/.../hls_playlist` URL means the format selector fell through to HLS video. mega ~22s; mega2 ~40s (weak garage Wi-Fi).

### Auto-next runs on the Pi, not in the browser
The frontend used to drive auto-next by polling `/status` and POSTing the next
`/play` when it saw Playing -> Idle. Phones throttle/suspend a locked or
backgrounded page, so the song ended unseen and nothing played next. Now
`/play` carries the list the track was picked from (`queue` [{id,title}],
`index`, `source`, `auto_next`) and the Pi keeps it in `state.queue`.
`watch_player()` starts `queue[queue_index + 1]` itself when ffplay exits 0 and
it is still the current process (stop/seek/skip bump the generation or swap
`player_process`, so they never trigger it). A `/play` without a queue (Play
button resume, pasted URL) and the boot auto-resume fall back to local history
as the queue (`_history_queue()` in `app.py`) -- before that fallback, the Play
button sent no queue and auto-next silently never fired. The journal logs
`[PLAY] ... queue= index=` and `[AUTO-NEXT] track ended ...` for diagnosis. `/status` reports `track_id`/`queue_index`/`queue_source` so
the page follows along; `/autonext {enabled}` mirrors the checkbox.
`POST /next` and `POST /previous` skip through that same server-side queue for
remotes (Home Assistant's MegaVox tab); `/previous` restarts the track first if
it is >3s in, like the web UI's back button. The web UI itself still skips from
its own list. `POST /pause` with nothing loaded starts the last history track
(`_prepare_last_played()`, shared with boot auto-resume) so a remote's Play
button works from idle; the web UI handles idle Play itself via `/play`.

### Next-track pre-resolve (instant auto-next/skip)
5s after a track starts, `_preresolve_next()` resolves the next queued track in
the background and caches the result in `state.preresolve_cache` (keyed by URL,
max 3 entries, 2h TTL -- googlevideo URLs live ~6h). `start_playback()` checks
the cache first; a hit starts playback in ~300ms instead of ~20s. Entries are
popped on use so a dead URL is never served twice, and every miss/failure falls
through to the normal resolve path. Live streams are never cached. The
`/preresolve {id}` route still exists for manual use.

### BASE_DIR-relative paths
All runtime files (history.json, volume.json, service.json, oauth.json) are stored relative to the app directory using `os.path.dirname(os.path.abspath(__file__))`. No hardcoded home directory paths.

### Dynamic UID
PulseAudio environment uses `os.getuid()` instead of hardcoded UID 1000. Works regardless of which user runs the service.

### Pi 3 optimized (main branch)
- ffplay: `-analyzeduration 500000 -probesize 1000000` (reduced from Pi 5 values)
- yt-dlp timeouts (`player.py`): 90s per `resolve_url()` attempt (it retries once without `-f bestaudio/best`), 30s for the `_check_is_live()` probe, 120s for `fetch_playlist()`. 90s leaves room for the QuickJS fallback and mega2's slow Wi-Fi (~40s typical there)
- yt-dlp path: `yt-dlp` (PATH resolution, not hardcoded `/usr/local/bin/`)

### Live stream support (WIP -- NOT WORKING)
Live YouTube streams (live radio channels) are detected via `_check_is_live()` in `player.py`. The frontend shows a "LIVE" indicator, disables seeking, and skips auto-next. However, **live audio playback itself does not work** -- ffplay with `-infbuf` on a Pi 3 cannot reliably stream live content. Needs a fundamentally different approach (mpv, buffering proxy, or format transcoding).

#### yt-dlp pitfalls (do NOT repeat these)
- **Never use `-j` for URL resolution** -- the JSON `url` field is not a playable direct URL. Always use `-g`.
- **Never mix `-g`/`--get-*` with `--print`** -- output line order becomes unpredictable.
- **yt-dlp `--get-*` output order**: title first, then URL (from `-g`), then thumbnail, then duration -- despite `-g` being listed first in the command.

### Service templates
System service files use `INSTALL_DIR_PLACEHOLDER` and `INSTALL_UID_PLACEHOLDER` markers that `install.sh` replaces with actual values via `sed`.

## Service Provider Pattern

Each music service is a Python module (`service_*.py`) implementing:
```python
SERVICE_NAME = "youtube"
SERVICE_DISPLAY_NAME = "YouTube"
is_authenticated() -> bool
auth_status() -> dict
auth_start() -> dict
auth_complete() -> dict
get_liked(offset, limit) -> dict
get_playlists() -> dict
get_playlist_tracks(id, offset, limit) -> dict
search(query, limit) -> dict
build_url(track_id) -> str
parse_track_id(url) -> str | None
```

## Adding a New Music Service

1. Create `app/service_<name>.py` following the protocol above
2. Import and register it in `app/app.py`: `services.register(service_<name>)`
3. Frontend, auth routes, and library routes automatically support it

## Color Scheme

```css
--primary-green: #6a9955;      /* Text, borders, accents */
--dark-green: #4a6a4a;         /* Borders, buttons */
--cyan: #7ac5cd;               /* Now playing text */
--red: #c24848;                /* Errors, visualizer top */
--black: #000;                 /* Background */
--dark-gray: #1a1a1a;          /* Panel backgrounds */
```

## Network & Hostname

- **Hostname**: `mega` (set by install.sh)
- **Port redirect**: iptables 80 -> 5000 (set by boot service)
- **AP mode**: "MegaVox2000-Setup" hotspot, password: mega2000, WPS disabled
- **Captive portal**: DNS hijack via dnsmasq config + Flask before_request handler for OS probes
- **Mode file**: `/tmp/megavox-mode` ("ap" or "client")

## Planned Feature: SPI Display for Cassette Window

### Overview
Add-on physical display mounted in the boombox cassette deck window (2.5" x 1" opening). Shows track info and real-time spectrum analyzer. Standalone service — no changes to existing MegaVox codebase required.

### Hardware
- **Display**: BuyDisplay 2.25" bar-type IPS TFT LCD, 76x284 pixels, ST7789P3 driver, SPI interface (~$5)
  - Active area: 14.8mm x 55.3mm (0.58" x 2.18") — fits inside the 2.5" x 1" cassette window
  - Board size: 30mm x 63mm (1.18" x 2.48")
  - Mounted landscape (284px horizontal, 76px vertical)
  - Sources: [BuyDisplay](https://www.buydisplay.com/spi-tft-2-25-lcd-76x284-display-module-st7789-breakout-board-for-arduino-raspberry-pi), [Amazon](https://www.amazon.com/Display-Screen-76x284-Long-Strip-Interface/dp/B0FBW9T8FS)

### GPIO Wiring
| Display Pin | Pi GPIO | Pi Physical Pin |
|---|---|---|
| VCC | 3.3V | Pin 1 |
| GND | GND | Pin 6 |
| SCL/SCLK | GPIO 11 | Pin 23 |
| SDA/MOSI | GPIO 10 | Pin 19 |
| CS | GPIO 8 | Pin 24 |
| DC/RS | GPIO 25 | Pin 22 |
| RST | GPIO 24 | Pin 18 |
| BL | GPIO 18 (or 3.3V for always-on) | Pin 12 |

### Software Stack
- **Display rendering**: `luma.lcd` or `spidev` + `Pillow` for frame rendering
- **Spectrum data**: C.A.V.A. (Console-based Audio Visualizer for ALSA) in raw output mode, taps into PipeWire
- **Display service**: Standalone Python script as its own systemd user service
  - Polls `/status` endpoint for track title, artist, elapsed time
  - Reads C.A.V.A. raw output for spectrum bars
  - Shows scanning/loading animation (matching web UI) during track load

### Display Layout (76px tall x 284px wide)
```
┌──────────────────────────────────────────┐
│  TRACK TITLE SCROLLING...          12:34 │  (~16px)
│  Artist Name                             │  (~12px)
│  ▁ ▃ ▅ ▇ █ ▅ ▃ ▁ ▃ ▇ █ ▅ ▃ ▁ ▃ ▅ ▇ █ │  (~44px)
│                                          │  (~4px padding)
└──────────────────────────────────────────┘
```

### Additional Dependencies
```bash
# System packages:
cava

# pip packages:
luma.lcd Pillow
```

### Integration Notes
- No changes to app.py, player.py, or index.html needed
- Display service reads from existing `/status` API endpoint
- SPI must be enabled: `sudo raspi-config` → Interface Options → SPI
- Runs as a separate systemd user service (e.g., `megavox-display.service`)

## Important Notes

- **Never commit oauth_config.json** -- contains OAuth client credentials
- **Never commit oauth.json** -- contains user tokens
- **Test before committing** -- restart service and verify
- **WorkingDirectory is critical** -- the systemd service must set `WorkingDirectory` to the `app/` directory for Python imports to work

## Dependencies

```bash
# System packages:
python3-flask python3-dbus python3-gi python3-requests ffmpeg
pipewire pipewire-pulse wireplumber quickjs
# Node v22+ from nodejs.org into /opt (NOT apt nodejs, which is v20) -- see "yt-dlp playback auth"

# pip packages:
yt-dlp[default] qrcode ytmusicapi   # [default] pulls in yt-dlp-ejs (JS challenge solver)

# Dev branch only (Bluetooth):
bluetooth bluez-tools
```

## Service Management

```bash
systemctl --user restart megavox2000
systemctl --user status megavox2000
journalctl --user -u megavox2000 -f
sudo systemctl restart megavox-setup   # Re-run Wi-Fi check
```

## Git Workflow

Commit and push from the PC clone only, never from a Pi (see "Units: identical
code, git lives on the PC"):

```bash
cd /c/Github/megavox2000
git add <changed files>
git commit -m "description"
git push origin main
```

Then pull and restart on each unit:

```bash
ssh mega 'cd ~/megavox2000 && git pull --ff-only && systemctl --user restart megavox2000'
ssh mega2 'cd ~/megavox2000 && git pull --ff-only && systemctl --user restart megavox2000'
```

mega2 is often powered off; pull it when it is back on.

**Remote (PC clone)**: git@github.com:pinksok/megavox2000.git (SSH). The Pis
pull over HTTPS with no credentials.
