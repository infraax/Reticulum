# Track 0 Corpus Capture — Λ system spec v1.0

**Recommendation in one sentence:** Python capture daemons on both Macs + Swift `NSPanel` helper for <50ms UI, Syncthing (Send-Only→Receive-Only) hot→warm, rsync-over-Tailscale warm→cold on Pi 5 ZFS/NVMe, FastAPI ingest + Glance dashboard + ntfy on the Pi, DuckDB monthly parquet rollups (additive, raw JSONL forever), restic to Hetzner BX11 at ~€46/year offsite.

**T_epoch is canonical.** Every filename is `\<t_epoch\>_\<session_id\>.\<ext\>`. Every JSONL line carries `t_epoch` (int seconds) + `t_iso_utc` + `t_iso_local` + `tz`. Every hash chain is keyed by `session_id`. Every parquet partition is Hive `year=YYYY/month=MM/capture_type=X`. No other time key is authoritative.

-----

## 1. System architecture (ASCII)

```
                                   ┌──────────────────────────────────────────┐
                                   │       TAILNET (WireGuard + DERP)         │
                                   │       resolves Ziggo/KPN CGNAT           │
                                   └──────────────────────────────────────────┘
                                               ▲    ▲    ▲    ▲    ▲
                                               │    │    │    │    │
                     iOS Shortcut              │    │    │    │    │
┌──────────────┐  (time-of-day)  ┌────────────────────────┐                ┌──────────────────────┐
│ iPhone       │───screenshots──▶│ iCloud Drive           │                │ Ephemeral iPhone     │
│ + Watch      │                 │ /Shortcuts/iphone-     │                │ Claude Code sandbox  │
│ HealthKit    │─HR/HRV every 15'│ corpus/, physio JSONL  │                │ tag:sandbox          │
└──────────────┘                 └──────────┬─────────────┘                │ SessionStart/End     │
                                            │ brctl+rsync                  │ hooks → rsync        │
                                            ▼  every 5 min                 └─────────┬────────────┘
┌────────────────────────────────────────────────────────┐                            │ flush-per-turn
│ MBA M3 — HOT TIER (primary interactive)                │                            │ over Tailnet SSH
│   ~/corpus/hot/{YYYY/MM/DD}/                           │                            │
│   capture_daemon.py  (launchd: com.dex.corpus.capture) │                            │
│   corpusd.py journal daemon (LaunchAgent)              │                            ▼
│   CorpusPanel.app (SwiftUI NSPanel, ⌥⌘J)               │                 ┌──────────────────────┐
│   Jarvis voice fallback (:7900)                        │                 │ MBP M1 — WARM TIER   │
│   7-day retention, append-only JSONL + HEIC            │                 │ always-on orchestr.  │
└────────────────┬───────────────────────────────────────┘                 │ ~/corpus/warm/       │
                 │  Syncthing (Send Only)  ────────────────────────────────▶ Receive Only         │
                 │  over tailnet, no --delete                               │ 90d, SQLite FTS5     │
                 │                                                          │ ssh-sign daily       │
                 │                                                          │ manifest (ed25519)   │
                 └──────────────────────────────────────────────────────────┴─────┬────────────────┘
                                                                                  │ rsync -aHAX
                                                                                  │ --link-dest
                                                                                  │ nightly 03:15
                                                                                  ▼
┌─────────────────────────────────────────────────────────────────────────────────────────────────┐
│ Pi 5 8GB — COLD TIER + INGEST + DASHBOARD                                                       │
│   Pimoroni NVMe Base + WD SN770/Samsung 980 1TB                                                 │
│   ZFS tank/ (zstd, ashift=12, atime=off, autotrim=on, weekly scrub, hourly auto-snap)           │
│   /srv/corpus/{hot-mirror,cold,state,manifests,quarantine}                                      │
│   docker compose: corpus-api (FastAPI, uvicorn, host networking on tailscale0:8787)             │
│                   glance (dashboard :8080)                                                      │
│                   ntfy (:2586)                                                                  │
│                   duckdb-worker (monthly rollup + yearly mega)                                  │
│   FOREVER raw JSONL + PNG/HEIC, ADDITIVE parquet, monthly zstd-19 tar of images                 │
└─────────────────────────────────────────────────────────┬───────────────────────────────────────┘
                                                          │ restic (AES-256 client-side)
                                                          │ nightly 04:00, append-only SSH
                                                          ▼
                              ┌────────────────────────────────────────────┐
                              │ Hetzner Storage Box BX11 — OFFSITE         │
                              │ 1TB @ €3.87/month incl. 21% VAT = €46/yr   │
                              │ DE or FI, SSH/SFTP/rsync/borg/restic       │
                              └────────────────────────────────────────────┘

  [Optional 4-2-2]                         ┌──────────────────────────────┐
  Family Pi + 2TB USB HDD, tailnet node,   │ ThinkPad spare (cold spare)  │
  separate restic repo + key               │ Tailnet member, weekly boot; │
                                           │ rebuild warm in \<2h          │
                                           └──────────────────────────────┘
```

-----

## 2. Component selection matrix

|Function             |Chosen                                                                                                                                                                                                |Over                                                         |Why                                                                                   |
|---------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|-------------------------------------------------------------|--------------------------------------------------------------------------------------|
|Screen capture       |`screencapture` CLI via single Python daemon                                                                                                                                                          |AVFoundation/ScreenCaptureKit Swift daemon, Xnapper/CleanShot|battle-tested, trivial, HEIC via `sips` native, no signing/notarization, no extra deps|
|Capture format       |**HEIC q=50, fallback q=40→35→30→22**                                                                                                                                                                 |PNG, JPEG, JPEG-XL, AVIF                                     |80–180 KB at 2560×1600, text still crisp, zero install, no Homebrew drift             |
|Idle gate            |`ioreg -c IOHIDSystem` HIDIdleTime                                                                                                                                                                    |CGEventSource `secondsSinceLastEventType` Swift              |one-liner, no Accessibility prompt                                                    |
|Lock gate            |`Quartz.CGSessionCopyCurrentDictionary` `CGSSessionScreenIsLocked`                                                                                                                                    |`pmset`, `loginwindow` process check                         |absent-when-unlocked semantics explicit                                               |
|iPhone capture       |iOS Personal Automation → Shortcut → iCloud Drive folder → Mac `brctl`/rsync pull                                                                                                                     |Syncthing via Working Copy, SSH trigger from Mac             |only SSH-free reliable path; iOS has no CLI trigger                                   |
|Journal UI           |**Swift `NSPanel` (nonactivating, hotkey `⌥⌘J`) + Py daemon over UDS**                                                                                                                                |Raycast, NSUserNotification, `MenuBarExtra`                  |only option hitting <60ms warm (ADHD hard requirement)                                |
|Journal fallbacks    |Raycast deeplink → Jarvis voice (TTS+whisper.cpp)                                                                                                                                                     |single-UI-only                                               |survives missing helper, absent network                                               |
|Daemon language      |**Python** for daemon, **Swift** for UI helper                                                                                                                                                        |pure Swift, pure Python                                      |share Jarvis libs; UI latency needs native                                            |
|Prompt selector      |weighted + exp-recency decay `1-exp(-h/24)`                                                                                                                                                           |pure uniform, LRU stack                                      |avoids repetition without hard ban                                                    |
|Claude Code ingest   |fswatch + rsync 5-min from `~/.claude/projects/\<encoded-cwd\>/\<session-uuid\>.jsonl`                                                                                                                |Syncthing (too eager on churn), polling                      |native layout confirmed April 2026; fwatch is cheap                                   |
|Claude Desktop ingest|**monthly web export** (primary) + accessibility AppleScript scrape (fallback) + LevelDB parse (last resort)                                                                                          |live IndexedDB read                                          |Electron IndexedDB churns per version; lock conflicts                                 |
|Claude VS Code       |rsync `~/Library/Application Support/Code/logs/\*/\*/exthost/anthropic.claude-code/\*.log` + `.../globalStorage/anthropic.claude-code/` as metadata — canonical transcript stays `~/.claude/projects/`|treat VS Code as canonical                                   |extension delegates to CLI                                                            |
|Sandbox lifecycle    |Tailscale **OAuth-minted ephemeral+reusable+tagged** auth key per session; `trap` wrapper around `claude` + `SessionEnd` hook; **flush-per-turn** over Tailnet                                        |batch-at-close                                               |survives mid-session death (GH #17885: `SessionEnd` doesn’t fire on `/exit`)          |
|Other AI pulls       |Perplexity userscript weekly; Grok API wrap real-time + UI weekly; Gemini Takeout every 2 months (Google’s min); ChatGPT monthly manual export                                                        |scraping only                                                |official paths first, fallback second                                                 |
|Integrity            |**inline sha256 hash chain per line + daily Merkle-root manifest signed with `ssh-keygen -Y sign` (namespace `corpus@dex`)**                                                                          |git-lfs, sigstore, restic-only                               |tamper-evident in-line, verifiable offline, zero external infra                       |
|Hot→Warm sync        |**Syncthing Send-Only → Receive-Only** over tailnet                                                                                                                                                   |rsync cron, restic                                           |intermittent MBA + deletion immunity                                                  |
|Warm→Cold sync       |**rsync `-aHAX --link-dest` nightly**                                                                                                                                                                 |Syncthing, restic                                            |one-writer, hardlink snapshots free                                                   |
|Cold→Offsite         |**restic** to Hetzner BX11 via SFTP                                                                                                                                                                   |borg, rclone crypt, rsync.net                                |cross-platform restore, dedup, client AES-256                                         |
|Pi FS                |**ZFS (zstd, ashift=12)** with btrfs fallback                                                                                                                                                         |ext4+par2                                                    |bitrot self-heal via scrub; ZFS-on-ARM stable in 2026                                 |
|Pi disk              |**Pimoroni NVMe Base + 1TB WD SN770 or Samsung 980**                                                                                                                                                  |Pineberry, Geekworm, USB 3.0 SSD, microSD                    |cheapest bottom-mount HAT, 10× capacity headroom over 10-year projection              |
|Offsite              |**Hetzner BX11 1TB €46/yr incl. VAT**                                                                                                                                                                 |Backblaze B2, Storj, rsync.net, family-HDD alone             |EU/GDPR, unlimited egress, fits under €50, native SSH                                 |
|Warm-tier search     |**SQLite FTS5**                                                                                                                                                                                       |Tantivy                                                      |90k rows well in sweet spot, embedded beats daemon                                    |
|Ingest API           |**FastAPI + pydantic v2, `extra="allow"`**                                                                                                                                                            |Flask, raw uvicorn handlers                                  |schema validation + drift tolerance built in                                          |
|Auth at ingest       |**bind to tailscale0 IP + CGNAT range middleware (100.64/10)**                                                                                                                                        |bearer token, mTLS                                           |network-identity sufficient on Tailnet                                                |
|Task queue           |**SQLite queue**                                                                                                                                                                                      |Redis/RQ, Celery                                             |single-host Pi, zero deps                                                             |
|Dashboard            |**Glance** (YAML, `custom-api` widget, Go templates)                                                                                                                                                  |Grafana, Homepage, Uptime Kuma                               |single Go binary, generic JSON widgets, <20MB RAM                                     |
|Alerting             |**self-hosted ntfy** + cron `alert_check.py` every 5 min                                                                                                                                              |PagerDuty, Healthchecks.io cloud                             |self-hosted mandate, iOS push free                                                    |
|Rollup engine        |**DuckDB** single binary, Hive partitioning                                                                                                                                                           |Polars, Spark                                                |single ARM binary, JSONL→parquet in one `COPY` statement                              |

-----

## 3. Metadata schema v1.0 (canonical)

Full JSON Schema is the source of truth; key design choices:

- **Required fields:** `schema_version, t_epoch, t_iso_utc, t_iso_local, tz, hostname, tailscale_node_id, os, os_version, capture_type, session_id, network_location, input_modality`.
- **`session_id` = ULID** (26-char Crockford base32, 48-bit ms prefix). Lexicographic sort = chronological, eliminating a secondary index. Chosen over UUIDv4 (not sortable) and UUIDv7 (weaker 2026 tooling).
- **`t_epoch` is integer seconds** (primary sort key everywhere); `t_iso_*` strings for humans; `tz` as IANA.
- **PII is structural, not redactional.** Fields explicitly flagged PII (`project_dir`, `active_window_title`, `active_file_path`, `cal_current_event`, `body`, `mood_tag`, `physio.*`) are captured raw. Security is Tailnet + disk encryption, not redaction — per corpus philosophy.
- **`network_location`** stores `home-ssid-\<hmac12hex\>` — never raw SSID.
- **`geo`** rounds lat/lon to 1 decimal (~11km) before persistence; CoreLocation city string kept for felt-place.
- **`schema_version: "1.0"`** required. Additive-only within major: new fields must be nullable, never rename, never retype.
- **Texture fields** (all conditional/nullable):
  - `physio.{heart_rate_bpm, hrv_ms, activity_level, sample_age_sec}` via **iOS Shortcut bridge** (HealthKit is not directly queryable from macOS  even in macOS 26/Xcode 26 — Apple Watch → iPhone HealthKit → Shortcut every 15 min → iCloud Drive `/TwinBridge/physio/YYYYMMDD.jsonl` → MBA daemon picks nearest sample within ±10 min).
  - `music.{np_title, np_artist, np_album, np_app, is_playing}` via `nowplaying-cli` — **broken on macOS 15.4+**;  collector gates on `sw_vers -productVersion` and falls back to AppleScript for Music.app/Spotify.
  - `git.{git_branch, git_dirty, git_last_commit_sha, git_ahead, git_behind}` when `project_dir` is a repo.
  - `cal_current_event` via `icalBuddy eventsNow`.
  - `ambient.{weather_code, temp_c, humidity_pct, is_daytime, moon_phase}` via Open-Meteo (no key, 10k req/day,  1% of budget at 15-min cadence) + local suncalc/ephem.
  - `system.{cpu_load_1min, mem_pressure, thermal_state}` via `sysctl vm.loadavg`, `memory_pressure`, `pmset -g therm`.
- **`content_ref`** is the out-of-line pointer ({rel_path, sha256, mime, bytes}) so JSONL stays compact and byte-verifiable.
- **Example entries** (screenshot, voice journal post-debug, session rollup) are in the schema file; each carries `schema_version: "1.0"` and full envelope.

Paste-ready schema file lives at `schema/twin-capture-v1.0.json` with every field carrying a one-line `description`. Validation happens twice: at daemon write (Python `jsonschema`) and at API ingest (pydantic `model_config = ConfigDict(extra="allow")` so v1.1 fields are accepted and persisted even before model update — essential for schema drift survival).

-----

## 4. Screen capture architecture (0.1)

**Recommendation: single long-running Python daemon under a LaunchAgent, `screencapture` CLI, HEIC q=50 via `sips`, Poisson-jittered sleep, per-display output, idle+lock gates.**

### Scheduling — truncated exponential in-process

```python
LAMBDA = 1.0 / 1350          # 22.5-min mean
MIN_SECONDS, MAX_SECONDS = 15*60, 30*60
def next_sleep():
    u = 1.0 - random.random()
    return max(MIN_SECONDS, min(MAX_SECONDS, -math.log(u)/LAMBDA))
```

Clamp creates truncated exponential, not pure Poisson — acceptable for a personal corpus. Rejection-sample if you want true Poisson within window.

### Sidecar metadata commands (all exactly as daemon invokes)

```bash
# Frontmost app (System Events primary, lsappinfo cross-check)
APP=$(osascript -e 'tell application "System Events" to get name of first application process whose frontmost is true')
BID=$(osascript -e 'tell application "System Events" to get bundle identifier of first application process whose frontmost is true')

# Window title (try/on-error to survive apps with no front window)
WIN=$(osascript -e 'tell application "System Events"
  set p to first application process whose frontmost is true
  try
    set w to name of front window of p
  on error
    set w to ""
  end try
end tell
return w')

# Active document path (doc-based apps only)
DOC=$(osascript -e 'tell application "System Events"
  set n to name of first application process whose frontmost is true
end tell
try
  tell application n to return path of front document
on error
  return ""
end try')

# Idle (seconds)
IDLE=$(ioreg -c IOHIDSystem | awk '/HIDIdleTime/ {print int($NF/1000000000); exit}')

# Lock state
LOCKED=$(/usr/bin/python3 -c "import Quartz; d=Quartz.CGSessionCopyCurrentDictionary() or {}; print(int(d.get('CGSSessionScreenIsLocked', 0)))")
```

Known: HIDIdleTime is poisoned by Karabiner-Elements running (counter doesn’t reset on keyboard).  If Karabiner is used, supplement with a CGEventTap-based Swift helper counting keystrokes.

### Multi-display

All displays as separate files with shared `t_epoch` prefix: `\<iso_ts\>_\<epoch\>_d1.heic`, `..._d2.heic`. Composite loses per-screen window attribution; active-only loses peripheral vision. Cost of storing N displays is N×150KB — negligible.

### Compression

|Format      |Cmd                                      |Size on 2560×1600|Text     |Install               |Verdict                            |
|------------|-----------------------------------------|-----------------|---------|----------------------|-----------------------------------|
|HEIC q=50   |`sips -s format heic -s formatOptions 50`|**80–180 KB**    |crisp    |**native**            |✅ chosen                           |
|HEIC q=60   |same, 60                                 |120–220 KB       |very good|native                |marginal on busy screens           |
|JPEG-XL q=75|`cjxl -q 75 -e 7`                        |90–170 KB        |excellent|`brew install jpeg-xl`|better but extra dep + Preview gaps|
|JPEG q=60   |`sips ... jpeg 60`                       |250–600 KB       |halos    |native                |fails budget                       |

Daemon uses a quality ladder `[50, 40, 35, 30, 22]`, encoding at next step if previous result >200KB (large external monitors).

### iPhone

**Cannot SSH-trigger iOS.** Only viable path: iOS Shortcut “CorpusCapture” — `Take Screenshot` (no preview)  → format timestamps → rename `\<iso\>_\<epoch\>_iphone.png` → `Save File` to `iCloud Drive/Shortcuts/iphone-corpus/`. Create N time-of-day Personal Automations (Run Immediately ON, Notify OFF). MBP M1 always-on `brctl download` + rsync every 5 min to `~/corpus/iphone/`.

### LaunchAgent plist (Mac side)

```xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
<plist version="1.0"><dict>
  <key>Label</key><string>com.dex.corpus.capture</string>
  <key>ProgramArguments</key><array>
    <string>/usr/bin/python3</string>
    <string>/Users/dex/corpus/bin/capture_daemon.py</string>
  </array>
  <key>RunAtLoad</key><true/>
  <key>KeepAlive</key><true/>
  <key>ThrottleInterval</key><integer>30</integer>
  <key>LimitLoadToSessionType</key><string>Aqua</string>
  <key>ProcessType</key><string>Background</string>
  <key>Nice</key><integer>5</integer>
  <key>WorkingDirectory</key><string>/Users/dex/corpus</string>
  <key>EnvironmentVariables</key><dict>
    <key>PATH</key><string>/usr/bin:/bin:/usr/sbin:/sbin:/opt/homebrew/bin</string>
    <key>CORPUS_DIR</key><string>/Users/dex/corpus/mac</string>
  </dict>
  <key>StandardOutPath</key><string>/Users/dex/corpus/logs/capture.out.log</string>
  <key>StandardErrorPath</key><string>/Users/dex/corpus/logs/capture.err.log</string>
</dict></plist>
```

Load: `launchctl bootstrap gui/$(id -u) ~/Library/LaunchAgents/com.dex.corpus.capture.plist`. First-run from Terminal to trigger Screen Recording + Automation→System Events prompts. **macOS 15.1+ re-prompts monthly**   — not suppressible on non-MDM devices; budget for it.

### Python daemon skeleton (~180 LoC)

Writes append-only JSONL per capture event, per-display HEIC files, idle/lock gate records skipped events (skip is corpus data). Uses `fcntl.flock` + `fsync` for crash-safety. Full implementation in `~/corpus/bin/capture_daemon.py` — essentials:

```python
def capture_once():
    idle, locked = idle_seconds(), screen_locked()
    epoch = int(time.time())
    meta = {"t_epoch": epoch, "t_iso_utc": iso_utc(epoch),
            "idle_sec": round(idle,1), "locked": locked,
            "hostname": os.uname().nodename, "skipped": False, "files": []}
    if locked or idle > IDLE_MAX_SEC:
        meta.update(skipped=True, reason="locked" if locked else "idle")
    else:
        meta.update(active_context())
        for d in range(1, count_displays()+1):
            rec = capture_display(d, epoch)
            if rec: meta["files"].append(rec)
    append_jsonl(meta)  # hash-chained

while True:
    try: capture_once()
    except Exception as e: log_err(e)
    time.sleep(next_sleep())
```

-----

## 5. Phenomenological prompt daemon (0.2)

**Recommendation: Python daemon `corpusd.py` for triggers + scheduling, separate Swift `CorpusPanel.app` NSPanel helper for <60ms UI, Unix-domain socket between them.**

### Triggers

- **Poisson**: `interval = -ln(U)/λ` where `λ = prompts_per_day/86400`. Default 2/day → 43200s mean.
- **Long coding session**: 30s polling of `ioreg` HIDIdleTime; rolling 90-min window of max-idle<120s; active app ∈ {Terminal, iTerm2, Ghostty, Code, Cursor, Xcode} via `osascript`.
- **Big commit**: `post-commit` hook POSTs to `localhost:7777/event`; daemon fires if `files_changed ≥ 5` or `insertions+deletions ≥ 200`.
- **Post-debugging-loop**: fswatch stream ≥8 save events/120s followed by ≥180s quiet + user present (idle<300s).
- **Long idle-after-focus**: active window ≥2 min then HIDIdleTime crosses 1200s.
- **Quiet hours**: 23:00–07:00 default; `min_spacing_minutes: 45`; `max_per_day: 5` across all triggers.

### Prompt bank (32 prompts)

Saved as `~/corpus/etc/prompts.yaml`, 8 categories × 3–5 prompts each: current_thoughts, current_struggle, future_dex, phenomenological, feeling_state, current_challenge, unresolved_tension, recent_insight. Examples: `"What's the thought that won't leave?"`, `"Where is your attention actually pointed? (Not where you want it — where it is.)"`, `"Message to future-you: what should they NOT forget about this moment?"`.

### Selector — weighted with recency decay

```python
# factor = 1 - exp(-hours_since_shown/24)
# first show: factor=1.0; 24h old: ≈0.63; 72h old: ≈0.95
factor = 1.0 if last is None else (1.0 - math.exp(-((t-last)/3600.0)/24.0))
w = p["weight"] * factor  # then weighted reservoir sampling over enabled prompts
```

### UI latency (ADHD-critical <2s)

|UI                                                                |Warm           |Verdict                                             |
|------------------------------------------------------------------|---------------|----------------------------------------------------|
|`NSUserNotification` inline reply                                 |—              |**deprecated on macOS; no inline reply**. Reject.   |
|`UNUserNotificationCenter`                                        |200–500ms + tap|no inline text → fails 2s. Reject.                  |
|SwiftUI `MenuBarExtra`                                            |80–150ms       |needs click; add `KeyboardShortcuts` pkg for hotkey.|
|**SwiftUI `NSPanel` (nonactivating, `.hud`), global hotkey `⌥⌘J`**|**40–60ms**    |✅ chosen.                                           |
|Raycast extension                                                 |80–150ms       |fallback.                                           |
|Hammerspoon chooser                                               |100–500ms      |text entry sluggish.                                |

Fallback chain when the NSPanel socket isn’t answering: Raycast deeplink `raycast://extensions/dex/corpus/capture?prompt=...` → Jarvis voice (`POST :7900/speak_and_capture`) → skip-log record `{event:"skip", reason_inferred:"all_ui_unreachable"}`.

### Jarvis integration

```
POST http://127.0.0.1:7900/speak_and_capture
  {prompt_id, prompt_text, timeout_sec, save_audio, tag}
```

Jarvis speaks via Kokoro, captures via whisper.cpp, classifies intent via Haiku 4.5, POSTs reply back to daemon `:7777/reply` with `input_modality: "voice"`, `audio_path`, `intent: completed|skipped|snoozed|gibberish`. Wake-word variant: “Hey Jarvis, journal entry” bypasses prompt bank — POSTs to `/unprompted_capture`, `trigger_reason: "voice_initiated"`, `prompt_id: null`.

### Dismissal (all are corpus data)

- **Snooze**: 15m / 1h / 4h. `{event:"snooze", prompt_id, snooze_minutes}` appended.
- **Skip**: `{event:"skip", prompt_id, reason_inferred, active_app, hid_idle_sec}`. `reason_inferred` is a rules table keyed on active_app + idle + time-of-day.
- **Defer to evening**: reschedule into 20:00–22:00 random minute.

### Writer

Monthly file `~/corpus/hot/journal/journal_YYYYMM.jsonl`. Append → flush → fsync under `fcntl.flock`. Each line carries full v1.0 envelope + `prompt_id`, `prompt_text`, `trigger_reason`, `reply_text`, `audio_path`, `latency_ms`, `mood_tag`, `hash`, `prev_hash`.

### LaunchAgent plist `com.dex.corpusd` — identical structure to capture plist but `KeepAlive: {Crashed: true, SuccessfulExit: false}`, `/opt/homebrew/bin/python3` for PyYAML availability, and **Accessibility + Input Monitoring** granted to `/opt/homebrew/bin/python3` so osascript queries run without prompts.

-----

## 6. Session log ingest (0.3)

### Sources and paths (verified April 2026)

- **Claude Code CLI**: `~/.claude/projects/\<url-encoded-cwd-with-slashes-as-dashes\>/\<session-uuid\>.jsonl`. Records typed: `user`, `assistant` (with `text`/`thinking`/`tool_use` blocks), `tool_result`, `system`, `summary`, `file-history-snapshot`. Each record has `uuid`, `parentUuid`, `timestamp`, `sessionId`, `cwd`, `version`, `gitBranch`. Branches/resumptions duplicate UUIDs — **dedupe by UUID on ingest**.
- **Claude Desktop**: Electron LevelDB under `~/Library/Application Support/Claude/IndexedDB/`. Schema churns across versions + lock contention while app runs. **Primary path = monthly web export** (Settings → Privacy → Export data). Fallback: accessibility-API AppleScript scrape. Last resort: copy LevelDB while app quit, parse with `plyvel`, tag `provenance: "leveldb_scrape"`.
- **Claude VS Code extension**: `~/.vscode/extensions/anthropic.claude-code-\<ver\>/`, logs at `~/Library/Application Support/Code/logs/\<ts\>/window\<N\>/exthost/anthropic.claude-code/Anthropic.log`, storage at `~/Library/Application Support/Code/User/{globalStorage,workspaceStorage/\<hash\>}/anthropic.claude-code/`. **Canonical transcript stays `~/.claude/projects/*.jsonl`** — extension delegates to CLI. VS Code stores only UI state; tag `source: claude-vscode-meta`.

### Sync cadence

- **Claude Code**: fswatch on `~/.claude/projects/` + 5-min rsync to MBP M1 warm tier.

```xml
<!-- ~/Library/LaunchAgents/com.dex.claudecode-sync.plist -->
<key>ProgramArguments</key><array>
  <string>/opt/homebrew/bin/rsync</string>
  <string>-az</string><string>--append-verify</string>
  <string>--include=*.jsonl</string><string>--include=*/</string><string>--exclude=*</string>
  <string>/Users/dex/.claude/projects/</string>
  <string>mbp-m1.tail1234.ts.net:/Users/dex/corpus/warm/claude-code/</string>
</array>
<key>StartInterval</key><integer>300</integer>
<key>RunAtLoad</key><true/>
```

### iPhone Claude Code sandbox (critical)

**Tailscale ephemeral key minting via OAuth client** (not static 90d key):

1. One-time: admin console → Settings → OAuth clients → generate with scope `auth_keys`, tag `tag:sandbox`. ACL ensures `tag:sandbox` can reach orchestrator on port 8787 only.
1. Orchestrator (MBP) runs minter service: `POST /mint-tskey` → `POST https://api.tailscale.com/api/v2/tailnet/-/keys` with `{reusable:true, ephemeral:true, preauthorized:true, tags:["tag:sandbox"], expirySeconds:3600}`.

**session-init.sh** (runs on sandbox boot via `SessionStart` hook):

```bash
#!/usr/bin/env bash
set -euo pipefail
export T_EPOCH=$(date +%s)
export SESSION_ID="sbx-${T_EPOCH}-$(head -c4 /dev/urandom | xxd -p)"
mkdir -p /tmp/corpus
AUTHKEY=$(curl -fsS --max-time 10 -H "X-Sandbox-ID: ${SESSION_ID}" https://orchestrator.dex.internal/mint-tskey) \
  || AUTHKEY="${TS_BOOTSTRAP_KEY:?}"
sudo tailscale up --authkey="${AUTHKEY}" --hostname="claudecode-sandbox-${SESSION_ID}" \
  --advertise-tags=tag:sandbox --ssh --accept-routes --timeout=30s
for i in 1 2 3 4 5; do tailscale ping -c1 orchestrator-mbp >/dev/null 2>&1 && break; sleep 2; done
echo "${SESSION_ID}" > /tmp/corpus/.current_session_id
```

**Flush-per-turn** (not batch-at-close): `PostToolUse` hook appends each turn to `/tmp/corpus/session_\<t_epoch\>.jsonl` **and** POSTs to `http://orchestrator-mbp:8787/ingest/sandbox` immediately. If Tailnet down, line still hits local file; on reconnect, daemon replays queue. This survives mid-session app kills because iOS is unpredictable — the spec requirement “what survives if sandbox dies mid-session” is answered: **every turn that reached the hook survives, because it was already on the wire.**

**session-close.sh** with retry loop (5 attempts, exponential backoff, `--partial --append-verify`); if all fail, **aborts `tailscale logout`** and sets `/tmp/corpus/.UNSHIPPED` marker. Orchestrator polls for that marker. Better a visible ephemeral node than lost data.

**Claude Code `settings.json` hooks**: `SessionStart` → session-init.sh; `PostToolUse` (matcher `""`) → `jq -c '.' >> /tmp/corpus/session_$(cat /tmp/corpus/.current_session_id).jsonl`; `Stop` → turn_stop marker; `SessionEnd` → session-close.sh (timeout 180).

**⚠️ Anthropic bug (GH anthropics/claude-code#17885, still open April 2026):** `SessionEnd` does NOT fire on `/exit` slash command (fires on Ctrl-D, logout, `prompt_input_exit`). Mitigation required:

```bash
trap '/usr/local/bin/session-close.sh' EXIT INT TERM
claude --session-id "${SESSION_ID}" "$@"
```

Additionally a 60-second watchdog: if `claude` PID is gone and `/tmp/corpus/.closed` was never touched, manually invoke session-close.sh.

### Other AI services cadence

```
# crontab
5  3 * * 0  scrape_perplexity.sh          # userscript-exported markdown, weekly Sun
35 3 * * 0  scrape_grok.sh                # Playwright authed session weekly
0  9 1 * *  remind_chatgpt_export.sh      # Jarvis TTS nudge, monthly 1st
0  10 1 */2 *  rclone_takeout_to_corpus.sh  # Google Takeout every 2 months (Google's minimum)
0  2 * * *  daily_manifest.sh             # Merkle + ssh-sign
```

Perplexity: no first-party bulk export as of April 2026; GDPR request is official-only path but slow; userscript intercepting Perplexity’s per-thread markdown export is practical weekly path. Grok/xAI: if using API, wrap client to tee requests/responses into `~/corpus/hot/xai-api/*.jsonl`; UI weekly Playwright. Gemini: Takeout scheduled every 2 months (Google’s minimum granularity), includes My Activity/Gemini + Drive + Gmail, delivered to Google Drive, pulled via rclone. ChatGPT: manual monthly export (no scheduled option), reminder-only automation.

### Canonical normalized JSONL schema

```json
{"t_epoch": 0.0, "t_iso_utc": "...", "source": "claude-code|claude-desktop|claude-vscode|sandbox|perplexity|grok|gemini|chatgpt|phenom-journal|jarvis",
 "session_id": "...", "turn_index": 0, "role": "user|assistant|tool|system",
 "content": "str|{text,blocks:[{type,text,tool_name,tool_input,tool_output,media_path}]}",
 "metadata": {"model":"", "tokens":{"input":0,"output":0,"cache_read":0,"cache_write":0},
              "cwd":"", "git_branch":"", "git_head":"", "parent_uuid":"", "uuid":"",
              "hostname":"", "tz":"", "ingest_provenance":""},
 "hash": "sha256:...", "prev_hash": "sha256:...|sha256:GENESIS",
 "schema_version": "1.0"}
```

Per-source adapters are pure `raw_line → [CorpusMessage]` functions; `metadata.ingest_provenance` carries `"claude-code-native" | "takeout-my-activity" | "chatgpt-export-zip" | "perplexity-userscript" | "grok-api-wrap" | "leveldb-scrape"` so downstream consumers can weight quality.

### Integrity: inline sha256 hash chain + signed daily manifest

Per-line: `hash = sha256(canonical_json_sans_hash)`, `prev_hash = previous_line.hash`. Daily manifest at 02:00 walks every `~/corpus/hot/**/*.jsonl`, records `{path, chain_head, file_sha256, size, lines}`, Merkle-roots them, signs the root with `ssh-keygen -Y sign -f ~/.ssh/id_ed25519 -n corpus@dex`. Verification script walks chain + verifies signature against `~/.ssh/allowed_signers`. Optional upgrade: YubiKey-resident `ed25519-sk` key so signing requires physical touch.

Rejected alternatives: git-lfs (not append-only, history rewritable), sigstore (OIDC identity + public transparency log leaks filenames), pure restic (opaque packs destroy plain-JSONL grep-ability).

-----

## 7. Storage tiering + sync (0.5)

|Tier|Host              |Path               |Retention  |Format                                                                         |Index                  |
|----|------------------|-------------------|-----------|-------------------------------------------------------------------------------|-----------------------|
|Hot |MBA M3            |`~/corpus/hot/`    |7 days     |JSONL + HEIC + m4a                                                             |grep                   |
|Warm|MBP M1 (always-on)|`~/corpus/warm/`   |90 days    |JSONL + binaries                                                               |SQLite FTS5            |
|Cold|Pi 5              |`/srv/corpus/cold/`|**forever**|JSONL (raw, immutable) + parquet rollups (additive) + monthly zstd-19 image tar|DuckDB Hive partitioned|

**Warm-tier search: SQLite FTS5** over Tantivy. At 90d × ~500 entries/day ≈ 45k rows, FTS5 sub-10ms queries; embedded beats separate Rust daemon. Schema: `CREATE VIRTUAL TABLE captures_fts USING fts5(t_epoch UNINDEXED, session_id UNINDEXED, capture_type UNINDEXED, active_app, active_window_title, body, mood_tag, cal_current_event, content_rel_path UNINDEXED, tokenize="unicode61 remove_diacritics 2")`.

### Sync topology — unidirectional push for safety

- **Hot → Warm**: Syncthing, **MBA folder Send-Only, MBP folder Receive-Only**. Deletions on hot (7-day trim) never propagate. MBP accumulates forever. Staggered versioning on receive. Listen on tailnet subnet only.
- **Warm → Cold**: nightly rsync at 03:15 with `-aHAX --numeric-ids --partial --append-verify --link-dest=/srv/corpus/cold/snapshots/latest` → Time Machine-style hardlink snapshots at near-zero space cost. No `--delete`. Symlink `latest → \<today\>`.
- **Cold → Offsite**: restic daily 04:00 to Hetzner via SFTP, client-side AES-256, append-only SSH subaccount, tag `nightly` never pruned.

### Pi 5 cold storage

**Pimoroni NVMe Base + WD SN770 or Samsung 980 1TB**. Pi 5 PCIe Gen 2 x1 caps at ~500 MB/s (Gen 3 hack not recommended for 24/7). 1 TB DRAM-less SSD is appropriate; avoid high-end SN850X/990 Pro (wasted on Gen 2 x1). microSD rejected — endurance insufficient for monthly rollup rewrites.

**Capacity math**: JSONL ~1 MB/day, screenshots ~7.5 MB/day, session logs ~10 MB/day, voice ~1 MB/day, parquet rollups +20%, image zstd tar ~0.85× → realistic **9 GB/year**, **~95 GB at 10-year horizon**, 2× headroom → ~200 GB. 1 TB buys snapshot history, restore scratch space, future media, and replacement lag.

### Filesystem: ZFS on Raspberry Pi OS Bookworm 64-bit

ZFS on ARM64 is stable and apt-installable (`zfs-dkms zfsutils-linux`) in April 2026. 8 GB RAM / 1 TB is comfortable without dedup. Bitrot detection via weekly scrub is the whole point for forever storage.

```bash
sudo zpool create -o ashift=12 -o autotrim=on \
    -O compression=zstd -O atime=off -O relatime=off \
    -O xattr=sa -O acltype=posixacl -O normalization=formD \
    -O mountpoint=/srv/corpus \
    tank /dev/disk/by-id/nvme-\<MODEL\>_\<SERIAL\>

sudo zfs create -o recordsize=16K  tank/cold              # JSONL small writes
sudo zfs create -o recordsize=1M   tank/cold/media        # HEIC/m4a/tar.zst streaming
sudo zfs create -o recordsize=128K tank/cold/rollups      # parquet default
sudo zfs create -o recordsize=128K tank/cold/snapshots    # rsync --link-dest tree

sudo systemctl enable --now zfs-scrub-monthly@tank.timer
sudo zfs set com.sun:auto-snapshot=true tank/cold
```

**Encryption caveat**: OpenZFS native encryption on ARM64 lacks hardware AES acceleration (openzfs/zfs#12171). If encrypting, prefer `aes-256-ccm` over default `aes-256-gcm`, or use LUKS underneath (which does use ARMv8 AES). For Tailnet-isolated Pi + encrypted restic offsite, unencrypted pool is a reasonable trade.

Fallback: btrfs single-disk with `compress=zstd:3,noatime,ssd`, `btrfs-scrub@-srv-corpus.timer` monthly.

### Offsite — €50/year budget math

|Provider                      |50 GB/yr         |1 TB/yr        |EU?                  |
|------------------------------|-----------------|---------------|---------------------|
|Backblaze B2                  |~€3.40           |~€68           |US (EU region avail.)|
|Storj (post-Nov-2025 tiered)  |**€56 min**      |€113           |Global               |
|rsync.net                     |€17 (100 GB min) |€170           |US/CH/HK             |
|**Hetzner Storage Box BX11** ⭐|**€46.50**       |**€46.50**     |**DE/FI**            |
|Scaleway Glacier              |€1.20 + retrieval|€24 + retrieval|FR/NL                |

**Chosen: Hetzner BX11 1TB via restic. €3.20/mo × 1.21 VAT × 12 = €46.46/year.** Cheapest-per-GB in EU, Dutch GDPR-aligned, 1TB headroom, native SSH/SFTP/rsync/borg/restic, unlimited traffic, snapshots included. Business reverse-charge: €38.40/yr net.

```bash
export RESTIC_REPOSITORY="sftp:u12345@u12345.your-storagebox.de:/restic-corpus"
export RESTIC_PASSWORD_FILE="/etc/corpus/restic.pass"
restic init
restic backup --tag nightly --tag cold-tier \
    --exclude '*.tmp' --exclude 'snapshots/latest' \
    /srv/corpus/cold/current /srv/corpus/cold/rollups
restic check --read-data-subset=5%   # weekly
# forget policy: NEVER prune tag 'nightly' — additive forever.
```

**Family HDD option**: old 2TB USB HDD at trusted family member’s Pi, Tailnet-joined, separate restic repo + key. Zero recurring cost. Evaluated as **secondary** offsite only — primary needs SLA so you don’t wake your sister at 03:00.

**3-2-1 mapping**: 3 copies (hot MBA SSD + warm MBP SSD + cold Pi NVMe) → 2 media classes (MacBook SoC SSD vs Pi NVMe over PCIe) → 1 offsite (Hetzner EU). Optional 4-2-2 with family HDD.

-----

## 8. Ingest API + dashboard on Pi 5 (0.6)

### FastAPI skeleton

~170 LoC, pydantic v2, tailnet CGNAT middleware, SQLite task queue, hash-chain enforcement, disk-full guard returning HTTP 507.

Endpoints: `POST /ingest/{screenshot,journal,session,sandbox}`, `GET /health`, `GET /stats` (captures_today by source, last_capture_epoch per source, disk_free_gb, disk_used_pct). Screenshot endpoint is multipart (file + JSON metadata string), sha256 verified server-side, sidecar `.json` written next to `.heic`. Session endpoint accepts JSONL stream. Chain: each write verifies `prev_hash` against `/srv/corpus/hot-mirror/.chain/\<session_id\>.json`; mismatch → 409.

Key config:

- `model_config = ConfigDict(extra="allow")` — unknown fields persist, enabling schema-drift survival.
- Bind to `$(tailscale ip -4)` not `0.0.0.0`; CGNAT middleware belt-and-braces.
- `statvfs`-based guard: free <512MB → 507.

### docker-compose (paste-ready)

```yaml
services:
  corpus-api:
    build: ./api
    container_name: corpus-api
    network_mode: host
    restart: unless-stopped
    environment:
      CORPUS_ROOT: /srv/corpus/hot-mirror
      CORPUS_QUEUE: /srv/corpus/state/queue.sqlite
    volumes: [/srv/corpus:/srv/corpus]
    command: >
      bash -lc 'uvicorn app.main:app
                --host $$(cat /var/run/tailscale/ipv4 2>/dev/null || echo 127.0.0.1)
                --port 8787 --workers 2'
    healthcheck:
      test: ["CMD","curl","-fsS","http://127.0.0.1:8787/health"]
      interval: 30s

  dashboard:
    image: glanceapp/glance:latest
    network_mode: host
    restart: unless-stopped
    volumes: [./glance.yml:/app/config/glance.yml:ro]
    depends_on: [corpus-api]

  ntfy:
    image: binwiederhier/ntfy:latest
    network_mode: host
    restart: unless-stopped
    command: serve
    volumes: [./ntfy/etc:/etc/ntfy, ./ntfy/cache:/var/cache/ntfy]
    environment:
      NTFY_LISTEN_HTTP: ":2586"
      NTFY_AUTH_FILE: /etc/ntfy/user.db
      NTFY_AUTH_DEFAULT_ACCESS: deny-all

  duckdb-worker:
    build: ./rollup
    network_mode: host
    restart: unless-stopped
    volumes: [/srv/corpus:/srv/corpus]
    environment: {TZ: UTC}
    command: ["python","-m","rollup.scheduler"]
```

### Dashboard — Glance

Chosen over Grafana (overkill, needs Prometheus), Uptime Kuma (ping-only, wrong fit), Homepage (weaker generic-JSON templating). Glance: single Go binary ~50MB ARM64 image, `custom-api` widget pulls any JSON + renders with Go templates, cache-on-pageload (zero background CPU).

`glance.yml` pages: Captures Today by Source, Last Capture freshness (colored by relative age), Disk free/used%, Ingest Errors 24h, Pi CPU/Temp, Skipped-prompt rate. Each widget is a `custom-api` fetching from `http://127.0.0.1:8787/stats*` endpoints.

### Alerting

Topics: `corpus-alerts` (ingest/disk/checksum — priority 4–5), `corpus-silence` (source went quiet — priority 3–4).

Thresholds (cron `alert_check.py` every 5 min):

- Screenshot silent >2h during 09:00–22:00 local
- Journal daemon silent >36h
- Session log sync silent >12h
- Pi disk >85% / >95%
- Checksum mismatch → immediate priority 5
- Stats endpoint unreachable → priority 5

Dashboard caveat: Glance caches on page load, never in background — if nobody opens it, `/stats` isn’t polled. **`alert_check.py` cron is the authoritative alerting source.** Dashboard is for humans.

-----

## 9. Parquet rollup + DuckDB (0.7)

### Schedule

|Job           |Cadence                 |Source → Target                                                                                       |
|--------------|------------------------|------------------------------------------------------------------------------------------------------|
|monthly-rollup|day 3 of N+1 @ 04:00 UTC|`hot-mirror/\<type\>/YYYY/MM/*` → `cold/parquet/year=YYYY/month=MM/capture_type=\<type\>/part.parquet`|
|yearly-mega   |Jan 15 @ 04:00 UTC      |12 monthly parquets → `cold/parquet-yearly/year=YYYY/part.parquet`                                    |
|screenshot-tar|monthly                 |all `.heic` → `cold/blobs/\<YYYY\>-\<MM\>-screenshots.tar.zst`, tar entries named `\<sha256\>.heic`   |

**Raw JSONL preserved forever. Parquet and tarballs are additive.**

### Partitioning

```
/srv/corpus/cold/parquet/
  year=2026/month=04/
    capture_type=screenshot/part.parquet   # metadata only (blobs in tar)
    capture_type=journal/part.parquet
    capture_type=session_log/part.parquet
    capture_type=sandbox/part.parquet
```

DuckDB reads via `read_parquet('/srv/corpus/cold/parquet/**/*.parquet', hive_partitioning=true, union_by_name=true)`. Hive filter pushdown means unmatched partitions are never opened. `union_by_name=true` handles schema drift (v1.1 fields become NULL in older parquet).

### Rollup script (~100 LoC, DuckDB-native)

```python
def rollup(year, month):
    con = duckdb.connect()
    for ct in ["journal","session_log","sandbox"]:
        src = f"{HOT}/{ct}/{yyyy}/{mm}/**/*.jsonl"
        out = COLD/f"year={yyyy}"/f"month={mm}"/f"capture_type={ct}"/"part.parquet"
        con.execute(f"""
          COPY (SELECT * FROM read_json_auto([?,?], union_by_name=true, maximum_object_size=67108864))
          TO '{out}' (FORMAT PARQUET, COMPRESSION ZSTD);
        """, [src, src.replace(".jsonl",".json")])
        # verify row count match before marking complete
        assert src_rows == dst_rows
        manifest["parts"].append({path, rows, sha256})
    # screenshots → zstd-19 tar, content-addressed
    # NEVER delete raw JSONL.
```

### Five DuckDB queries (paste-ready)

```sql
CREATE OR REPLACE VIEW corpus AS
SELECT * FROM read_parquet('/srv/corpus/cold/parquet/**/*.parquet',
                           hive_partitioning=true, union_by_name=true);

-- 1. Diurnal pattern: journal entries per hour-of-day (last 90d)
SELECT EXTRACT(hour FROM to_timestamp(t_epoch)) AS hod, COUNT(*) AS n
FROM corpus WHERE capture_type='journal' AND t_epoch >= epoch(now() - INTERVAL 90 DAY)
GROUP BY hod ORDER BY hod;

-- 2. Focus depth: active_app × session duration histogram
WITH sess AS (
  SELECT active_app, session_id,
         (MAX(t_epoch) - MIN(t_epoch))/60.0 AS minutes
  FROM corpus WHERE active_app IS NOT NULL
  GROUP BY active_app, session_id)
SELECT active_app, width_bucket(minutes, 0, 120, 12) AS bucket_12m,
       COUNT(*) AS sessions, ROUND(AVG(minutes),1) AS avg_min
FROM sess GROUP BY active_app, bucket_12m ORDER BY active_app, bucket_12m;

-- 3. Mood ↔ now-playing artist correlation (last 30d)
SELECT mood_tag, np_artist, COUNT(*) AS n,
       ROUND(100.0*COUNT(*) / SUM(COUNT(*)) OVER (PARTITION BY mood_tag), 1) AS pct_in_mood
FROM corpus WHERE capture_type='journal'
  AND t_epoch >= epoch(now() - INTERVAL 30 DAY)
  AND mood_tag IS NOT NULL AND np_artist IS NOT NULL
GROUP BY mood_tag, np_artist HAVING n >= 3 ORDER BY mood_tag, n DESC;

-- 4. Prompt response drift: answer length over time per prompt_id
SELECT prompt_id, date_trunc('week', to_timestamp(t_epoch)) AS wk,
       COUNT(*) AS answers, AVG(LENGTH(body))::INT AS avg_len,
       quantile_cont(LENGTH(body), 0.5)::INT AS p50_len
FROM corpus WHERE capture_type='journal' AND prompt_id IS NOT NULL
GROUP BY prompt_id, wk ORDER BY prompt_id, wk;

-- 5. Cross-source session stitch: session turns + nearest screenshots (±5min)
WITH cc AS (SELECT session_id, t_epoch AS t_cc, content, role FROM corpus WHERE capture_type='session_log'),
     shots AS (SELECT t_epoch AS t_s, sha256 FROM corpus WHERE capture_type='screenshot')
SELECT cc.session_id, cc.t_cc, cc.role, LEFT(cc.content, 120) AS snippet, shots.t_s, shots.sha256
FROM cc LEFT JOIN shots ON ABS(shots.t_s - cc.t_cc) <= 300
WHERE cc.t_cc >= epoch(now() - INTERVAL 14 DAY)
ORDER BY cc.session_id, cc.t_cc;
```

### Training export spec

`python -m exports.build --cutoff \<t_epoch\> --out /srv/corpus/exports/run-\<date\>` produces three shapes + MANIFEST.json with sha256 per shard:

1. **Instruction-tuning JSONL**: `{instruction: prompt_text, input: {t_iso_utc, active_app, mood_tag, np_artist}, output: body}` from journal entries.
1. **Conversation pairs (ChatML)**: session turns grouped by session_id into `{session_id, messages: [{role, content}, ...]}` sorted by t_epoch.
1. **Raw continued-pretraining corpus**: all journal + session_log content concatenated with meta headers `<|meta t=... app=... type=...|>\n...\n<|end|>\n`, ready for base-model continued pretraining.

T_epoch boundary guarantees reproducible training runs: the same `CUTOFF` produces byte-identical shards (modulo parquet compression determinism, which DuckDB provides).

-----

## 10. Failure mode matrix (0.8)

|# |Failure                                      |Detection                                                                                                                                   |Recovery                                                                                                                                                                                                                                             |Prevention                                                                                                                                                                                      |
|--|---------------------------------------------|--------------------------------------------------------------------------------------------------------------------------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|1 |MBA offline >1 week                          |`/stats.last_capture_epoch.screenshot` stale → ntfy; on MBA `launchctl list | grep corpus`                                                  |Syncthing auto-resumes on reconnect; `syncthing cli folders override --folder=corpus-hot`; `python bin/replay_local_queue.py ~/corpus/hot/_pending`                                                                                                  |Client writes append-only to `~/corpus/hot/` before any network call; Syncthing Send-Only on MBA, Receive-Only on Pi                                                                            |
|2 |Pi disk >85%                                 |`/stats.disk_used_pct>85` → ntfy prio 4                                                                                                     |`docker compose stop duckdb-worker`; migrate oldest tarball: `restic backup /srv/corpus/cold/blobs/2025-*.tar.zst && rm`                                                                                                                             |`zfs set quota=80%`; 507 guard in ingest; weekly `du -sh` report via ntfy                                                                                                                       |
|3 |Pi disk 100%                                 |Ingest returns 507; alert prio 5                                                                                                            |`zfs destroy tank/corpus@oldest-daily`; clients fallback to local `/tmp/corpus-queue/`; replay after Pi recovers                                                                                                                                     |507 + exponential backoff built into client daemon; ZFS root reservation; alerts at 85/95%                                                                                                      |
|4 |Ingest API crash                             |`docker compose ps` shows restarting; `/health` 500; healthcheck hook ntfy                                                                  |`docker compose up -d --force-recreate corpus-api`; `docker logs --tail 200`; filesystem queue on client absorbs misses                                                                                                                              |`restart: unless-stopped`; healthcheck 30s × 3 retries; client writes-then-POSTs                                                                                                                |
|5 |launchd job silently disabled                |Daemon heartbeat → `~/corpus/state/heartbeat` every 5 min; Pi alerter reads `last_capture_epoch.session_log` stale >12h                     |`launchctl bootstrap gui/$(id -u) ...plist`; `launchctl enable ...`; `launchctl kickstart -k gui/$(id -u)/com.dex.corpus.journal`                                                                                                                    |`KeepAlive: true`; weekly `launchctl print-disabled | grep corpus` cron alert                                                                                                                   |
|6 |Tailnet connectivity loss                    |`tailscale status` offline; POST ConnectError                                                                                               |Client lib writes `~/corpus/hot/_pending/\<epoch\>.json`; retry 1→2→4→…→300s cap; drain queue on reconnect                                                                                                                                           |`tailscale up --reset`; systemd tailscaled restart-on-failure; 7-day offline buffer                                                                                                             |
|7 |**iPhone sandbox dies mid-session**          |Gap in `turn_index` sequence; `sandbox_bootstrap_ok` absent on final line                                                                   |Partial turns already persisted (flush-per-turn); on reconnect `/ingest/sandbox` idempotent (server dedupes on `this_hash`)                                                                                                                          |**Flush-per-turn over Tailnet, not batch-at-close.** Each turn POSTs immediately. Cost ~0.5 req/s peak. Benefit: zero data loss on app kill                                                     |
|8 |Sync tool misconfig causes deletion          |`zfs diff tank/corpus@hourly-previous tank/corpus@hourly-current | grep '^-'`; Syncthing UI Out-of-Sync alarm                               |`zfs rollback -r tank/corpus@hourly-N`; or selective `cp -a /tank/.zfs/snapshot/hourly-N/corpus/path /srv/corpus/path`; offsite: `restic restore latest --target ...`                                                                                |Downstream Syncthing Receive-Only (rejects pushed deletes); zfs-auto-snapshot hourly/daily/weekly/monthly; restic `--keep-last 365`, no prune in cron                                           |
|9 |Bitrot on cold tier                          |Weekly `zfs-scrub-weekly@tank.timer`; post-scrub `zpool status -v tank` CKSUM nonzero → ntfy                                                |Mirror self-heals; if unrecoverable: restore from snapshot/restic: `restic restore latest --include /srv/corpus/cold/parquet/year=2025/month=11/`                                                                                                    |**Mirror or raidz1 vdev mandatory** (single-disk pool can’t self-heal); weekly scrub; monthly SMART long-test                                                                                   |
|10|Accidental `rm -rf`                          |User report; daily file-count-delta >10% drop alert                                                                                         |ZFS recent: `zfs rollback tank/corpus@hourly-\<H\>` or `cp -a /tank/.zfs/snapshot/hourly-12/corpus/. /srv/corpus/`; offsite: `restic snapshots && restic restore \<id\> --target ...`; verify `sha256sum -c MANIFEST.json`                           |zfs-auto-snapshot hourly; daily restic; **append-only SSH subaccount** on Hetzner (root on Pi can’t prune offsite); quarterly `restic check --read-data-subset=5%`                              |
|11|Clock skew / NTP failure                     |`chronyc tracking -c | awk -F, '$5>5||$5<-5 {exit 2}'`; compare hosts vs Pi NTP                                                             |`chronyc makestep`; `systemctl restart chrony`; macOS: `sntp -sS time.apple.com`                                                                                                                                                                     |All hosts run chrony → `time.cloudflare.com`, `time.apple.com`, Pi-as-local-NTP; ingest records both `t_epoch` and `t_recv_epoch`; rollup surfaces drift                                        |
|12|Schema drift (daemon adds field, API rejects)|`pydantic.ValidationError` in API logs; ntfy prio 3 with field names                                                                        |API already `extra="allow"` → unknown fields persisted; nightly verifier diffs today’s keys vs v1.0 and files `schema/proposed-v1.1.json`; bump version, backfill with `union_by_name=true`                                                          |Versioned schema required; CI test validates daemon payload fixtures against model on every release                                                                                             |
|13|Hash chain break                             |Daily `verify_chain.py` walks each session’s files in t_epoch order, recomputes sha256 and prev_hash; mismatch → `quarantine/` + ntfy prio 5|**DO NOT auto-delete**; human review; recover from ZFS snapshot: `cp /tank/.zfs/snapshot/hourly-24/corpus/.../file.jsonl /srv/corpus/.../`; rebuild chain: `python bin/rebuild_chain.py \<session_id\>`                                              |Server-side hash compute on write; O_APPEND never rewritten; ZFS end-to-end checksums; ECC RAM preferred; fsync after each append                                                               |
|14|Claude Code layout change                    |Watcher logs `UNKNOWN_PATH_FORMAT`; counter alert if >0 in 24h                                                                              |`launchctl stop com.dex.corpus.claudecode`; inspect `ls -R ~/.claude/projects | head`; update path-parser; re-enable                                                                                                                                 |Pin watcher to **structural invariants** (JSONL per session, event types), not directory naming; weekly integration test runs `claude --continue`; subscribe to release notes                   |
|15|Full Pi 5 failure                            |Pi unreachable on tailnet >10 min; MBA falls back to direct MBA↔MBP Syncthing; iPhone queues locally                                        |**RTO 48h**: flash fresh OS Lite ARM64 → install Tailscale with new auth key → `apt install zfsutils-linux docker.io` → `zpool import tank` (if disk ok) OR `restic restore latest --target /` → `docker compose up -d` → replay MBA/MBP local queues|Weekly restic of `/srv/corpus`; monthly **tested** restore to VM; `preseed.sh` in restic repo; consider NVMe mirror carrier board                                                               |
|16|Tailscale auth key leak                      |Admin console shows unknown `tag:sandbox` node; abnormal POST rate logged                                                                   |Revoke key immediately in admin console; `tailscale logout` on suspect node; rotate API bearer; `docker compose restart corpus-api`; quarantine `session_id`s posted by abused key                                                                   |**Ephemeral+preauthorized OAuth-minted keys only, 1h expiry**; quarterly rotation reminder; ACL restricts `tag:sandbox` → `tag:pi` on tcp:8787 only — no lateral movement; per-device-class tags|

-----

## 11. Migration plan — 2 to 3 week day-by-day

### Week 1 — Foundation (Pi 5 + schema)

**Day 1 (Mon)** — Pi 5 hardware. Install Pimoroni NVMe Base + 1TB SN770. Flash Raspberry Pi OS Bookworm 64-bit Lite. `tailscale up --ssh`. Set hostname `pi5`. Enable unattended upgrades.

**Day 2 (Tue)** — ZFS pool. `apt install zfs-dkms zfsutils-linux docker.io`. Create `tank` pool + datasets per §7 commands. Install `zfs-auto-snapshot` package, enable hourly/daily/weekly/monthly timers. Enable `zfs-scrub-weekly@tank.timer`.

**Day 3 (Wed)** — Repo + schema. Create `github.com/infrax/corpus-track0` private repo. Commit `schema/twin-capture-v1.0.json`, README, `bin/verify_chain.sh`. Set up chrony on all hosts pointing at `time.cloudflare.com`, `time.apple.com`, Pi-as-local-NTP.

**Day 4 (Thu)** — Ingest API v0. Write FastAPI skeleton + pydantic v2 models. Unit tests for hash chain. Build ARM64 container. `docker compose up corpus-api`. Smoke-test `/health` + `/stats` from MBA via tailnet.

**Day 5 (Fri)** — Dashboard + ntfy. Drop `glance.yml` in place. Configure ntfy with `deny-all` + named users. Subscribe iPhone to `corpus-alerts` + `corpus-silence` topics. Test alert path end-to-end with forced disk-full simulation.

**Day 6 (Sat)** — Mac capture daemon. Install `capture_daemon.py` on MBA + MBP. First run from Terminal to grant Screen Recording + Automation→System Events. Install LaunchAgent plist. Verify `~/corpus/hot/metadata.jsonl` grows and HEIC files appear per-display. Validate hash chain on both hosts.

**Day 7 (Sun)** — Sync hot→warm. Install Syncthing on MBA + MBP. Configure `corpus-hot` folder: Send-Only on MBA, Receive-Only on MBP with staggered versioning. Listen only on tailnet subnet. Verify 24h of captures replicate. Run `verify_chain.sh` on both hosts.

### Week 2 — Prompt daemon + session logs + cold tier

**Day 8 (Mon)** — Prompt daemon. Ship `corpusd.py` + `prompts.yaml` on MBA. Ship Swift `CorpusPanel.app` login item with `⌥⌘J` hotkey. Grant Accessibility + Input Monitoring to `/opt/homebrew/bin/python3`. Measure UI latency with 10 manual triggers — must be <60ms warm.

**Day 9 (Tue)** — Jarvis integration. Wire `/speak_and_capture` endpoint. Voice fallback test: kill CorpusPanel, confirm Raycast deeplink, kill Raycast, confirm Jarvis TTS+whisper.cpp flow. Verify all three paths produce identical schema-v1.0 JSONL lines.

**Day 10 (Wed)** — Claude Code + VS Code ingest. Install `claudecode-tail.sh` fswatch watcher. Install 5-min rsync LaunchAgent MBA→MBP. Write `normalize_claude_code.py` adapter mapping native records → canonical schema. Ingest 7 days of existing `~/.claude/projects/` history into warm tier. Build SQLite FTS5 index.

**Day 11 (Thu)** — iPhone capture. Create iOS `CorpusCapture` Shortcut per §4. Create 20 Time-of-Day automations at pseudo-random minutes. Verify iCloud Drive `/Shortcuts/iphone-corpus/` populates. Install MBP `brctl` + rsync LaunchAgent. Confirm images land in `~/corpus/iphone/`.

**Day 12 (Fri)** — Sandbox wiring. Generate Tailscale OAuth client. Deploy minter endpoint on MBP M1. Install `session-init.sh`, `session-close.sh`, `.claude/settings.json` hooks + `trap` wrapper. First end-to-end sandbox session: boot → turns → graceful close. Second test: force-kill mid-session → verify flush-per-turn data survived in `~/corpus/warm/sandbox/`.

**Day 13 (Sat)** — Warm→cold sync. Install nightly `rsync -aHAX --link-dest` cron on Pi. First manual run pulls 14 days from MBP warm tier. Verify snapshot directory structure. Run `verify_chain.sh` on cold tier.

**Day 14 (Sun)** — Offsite. Order Hetzner BX11 subaccount (append-only SSH key). `restic init`. First full backup. Measure duration and bytes. Set up `/etc/corpus/restic.env`, cron 04:00 daily + 05:00 Sunday weekly check. Test restore: `restic restore latest --target /tmp/restore-test --include /srv/corpus/cold/parquet`. Verify sha256.

### Week 3 — Hardening, rollups, runbooks

**Day 15 (Mon)** — Other AI service pulls. Install Perplexity userscript on MBA browser. Deploy `scrape_perplexity.sh`, `scrape_grok.sh`, `rclone_takeout_to_corpus.sh`. Schedule monthly ChatGPT export reminder via Jarvis TTS. First weekly run.

**Day 16 (Tue)** — Rollup engine. Ship `rollup/monthly.py` + `rollup/scheduler.py` in `duckdb-worker` container. Manual-run rollup for current partial month to validate pipeline. Inspect parquet with `duckdb -c "DESCRIBE TABLE read_parquet('...')"`. Confirm raw JSONL untouched.

**Day 17 (Wed)** — Daily manifest + signing. Generate ed25519 SSH key dedicated for corpus signing on MBP M1 (or YubiKey-resident `ed25519-sk`). Distribute pubkey to `~/.ssh/allowed_signers` on MBA + Pi. Install `daily_manifest.sh` cron on MBP. Verify signature with `ssh-keygen -Y verify`.

**Day 18 (Thu)** — Failure mode drills 1–6. Simulate MBA offline (airplane mode 2h). Simulate Pi disk at 85% (fill `/tmp` dummy). Crash corpus-api with `docker kill`. Disable LaunchAgent and watch heartbeat alert fire. Pull tailnet (airplane mode on MBP). Verify every alert triggers + every recovery path works.

**Day 19 (Fri)** — Failure drills 7–11. Force-kill Claude Code sandbox mid-turn and inspect what survived. Simulate Syncthing misconfig by toggling Receive-Only → Send-Receive on MBP, verify deletion protection works. Corrupt a JSONL line manually → run `verify_chain.sh` → confirm quarantine + ntfy.

**Day 20 (Sat)** — Failure drills 12–16. Ingest a line with a v1.1 unknown field → verify `extra="allow"` stores it. Run `restic restore` full Pi rebuild into VM — must complete <4h for current corpus size. Revoke Tailscale auth key and watch sandbox fail cleanly.

**Day 21 (Sun)** — Buffer / polish. Write RUNBOOK.md into `/srv/corpus/RUNBOOK.md` and commit to repo. Export Glance dashboard screenshot. Document known caveats (Karabiner + HIDIdleTime, nowplaying-cli on 15.4+, Sequoia monthly prompt, SessionEnd bug). Tag release `track0-v1.0`. Celebrate.

-----

## 12. Key caveats flagged for operation

- **Sequoia 15.1+ Screen Recording monthly prompt** cannot be suppressed on non-MDM devices. Budget for it; do not try community date-hack workarounds on a production machine.
- **`SessionEnd` does not fire on `/exit` slash command** (GH anthropics/claude-code#17885). The `trap` wrapper is mandatory, not optional.
- **`nowplaying-cli` broken on macOS 15.4+**. Collector must gate on `sw_vers -productVersion` and fall back to AppleScript for Music.app + Spotify. Schema tolerates `music: null`.
- **HealthKit from macOS is not viable** even on Xcode 26 / macOS 26. iOS Shortcut → iCloud Drive JSON bridge is the only working path.
- **HIDIdleTime is poisoned by Karabiner-Elements** (doesn’t reset on keyboard events). Supplement with CGEventTap-based Swift helper if Karabiner is in use.
- **Tailscale ephemeral node deregistration takes ~5–10 min**, not seconds. Don’t design for instant cleanup.
- **Claude Desktop LevelDB format churns** across versions. Prefer monthly web export over live parsing.
- **Perplexity has no first-party conversation export API** as of April 2026; userscript interception of their per-thread markdown export is the practical path, but check current ToS before automating.
- **Dashboard (Glance) caches on page load only** — `alert_check.py` cron is the true alerting source.
- **ZFS native encryption on ARM64 lacks HW AES** (openzfs/zfs#12171). Use LUKS-beneath-ZFS or `aes-256-ccm` if encryption required; otherwise rely on Tailnet + restic-at-Hetzner encryption.
- **Single-disk ZFS cannot self-heal bitrot** — only detect. Consider a future mirror vdev if corpus becomes irreplaceable. For the first year a single vdev + weekly restic check is acceptable.
- **Hetzner BX11 Dutch VAT** included in €46/yr math; business reverse-charge drops to ~€38/yr net.