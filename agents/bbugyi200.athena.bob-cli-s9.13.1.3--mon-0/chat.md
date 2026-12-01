# Chat History - ace-run (bob-cli-s9.13.1.3--mon-0)

- **TIMESTAMP:** 2026-12-01 02:07:14 EST
- **MODEL:** muse/muse-spark-1.3-contributor
- **AGENT:** bob-cli-s9.13.1.3--mon-0

## Prompt

sase monitor start --command 'BOB_PLUGINS_DIR=/home/bryan/.local/state/sase/workspaces/bobs-org/bob-cli/bob-cli_11/sase/repos/linked/bob-plugins sh /tmp/obsidian-perf-s9.13.1.3-run.sh' --reason 'live-vault baseline matrix for bob-cli-s9.13.1.3, second attempt with 180-min overall bound (load-gated 2-run profiles + sentinel + summary)'

## Response

sase: running unwrapped (no profile (monitor.tool_wrap is verify))
repo=6bb804fd15f2e139c79d60d75c9f965477b8b640
bob=bob 0.6.0
node=v22.14.0
host=athena
=== load gate: wait for quiet box (1-min avg < 5.0, 3 consecutive checks, cap 120 min) ===
gate check 1: load1=13.62 quiet_streak=0 2026-11-30T22:20:57-05:00
gate check 2: load1=11.37 quiet_streak=0 2026-11-30T22:21:57-05:00
gate check 3: load1=13.60 quiet_streak=0 2026-11-30T22:22:57-05:00
gate check 4: load1=8.04 quiet_streak=0 2026-11-30T22:23:57-05:00
gate check 5: load1=6.45 quiet_streak=0 2026-11-30T22:24:57-05:00
gate check 6: load1=7.75 quiet_streak=0 2026-11-30T22:25:57-05:00
gate check 7: load1=8.29 quiet_streak=0 2026-11-30T22:26:57-05:00
gate check 8: load1=8.49 quiet_streak=0 2026-11-30T22:27:57-05:00
gate check 9: load1=9.02 quiet_streak=0 2026-11-30T22:28:57-05:00
gate check 10: load1=9.61 quiet_streak=0 2026-11-30T22:29:57-05:00
gate check 11: load1=9.12 quiet_streak=0 2026-11-30T22:30:57-05:00
gate check 12: load1=7.13 quiet_streak=0 2026-11-30T22:31:57-05:00
gate check 13: load1=8.38 quiet_streak=0 2026-11-30T22:32:57-05:00
gate check 14: load1=9.03 quiet_streak=0 2026-11-30T22:33:57-05:00
gate check 15: load1=6.82 quiet_streak=0 2026-11-30T22:34:57-05:00
gate check 16: load1=8.18 quiet_streak=0 2026-11-30T22:35:57-05:00
gate check 17: load1=13.37 quiet_streak=0 2026-11-30T22:36:57-05:00
gate check 18: load1=9.49 quiet_streak=0 2026-11-30T22:37:57-05:00
gate check 19: load1=9.07 quiet_streak=0 2026-11-30T22:38:57-05:00
gate check 20: load1=13.89 quiet_streak=0 2026-11-30T22:39:57-05:00
gate check 21: load1=9.81 quiet_streak=0 2026-11-30T22:40:57-05:00
gate check 22: load1=7.22 quiet_streak=0 2026-11-30T22:41:57-05:00
gate check 23: load1=6.04 quiet_streak=0 2026-11-30T22:42:57-05:00
gate check 24: load1=6.43 quiet_streak=0 2026-11-30T22:43:57-05:00
gate check 25: load1=9.68 quiet_streak=0 2026-11-30T22:44:57-05:00
gate check 26: load1=10.91 quiet_streak=0 2026-11-30T22:45:57-05:00
gate check 27: load1=12.58 quiet_streak=0 2026-11-30T22:46:57-05:00
gate check 28: load1=9.54 quiet_streak=0 2026-11-30T22:47:57-05:00
gate check 29: load1=7.87 quiet_streak=0 2026-11-30T22:48:57-05:00
gate check 30: load1=7.12 quiet_streak=0 2026-11-30T22:49:57-05:00
gate check 31: load1=7.63 quiet_streak=0 2026-11-30T22:50:57-05:00
gate check 32: load1=6.66 quiet_streak=0 2026-11-30T22:51:57-05:00
gate check 33: load1=5.23 quiet_streak=0 2026-11-30T22:52:57-05:00
gate check 34: load1=4.53 quiet_streak=0 2026-11-30T22:53:57-05:00
gate check 35: load1=5.48 quiet_streak=1 2026-11-30T22:54:57-05:00
gate check 36: load1=13.21 quiet_streak=0 2026-11-30T22:55:57-05:00
gate check 37: load1=22.42 quiet_streak=0 2026-11-30T22:56:57-05:00
gate check 38: load1=18.89 quiet_streak=0 2026-11-30T22:57:57-05:00
gate check 39: load1=13.82 quiet_streak=0 2026-11-30T22:58:57-05:00
gate check 40: load1=16.93 quiet_streak=0 2026-11-30T22:59:57-05:00
gate check 41: load1=13.17 quiet_streak=0 2026-11-30T23:00:57-05:00
gate check 42: load1=11.71 quiet_streak=0 2026-11-30T23:01:57-05:00
gate check 43: load1=8.67 quiet_streak=0 2026-11-30T23:02:57-05:00
gate check 44: load1=6.26 quiet_streak=0 2026-11-30T23:03:57-05:00
gate check 45: load1=6.99 quiet_streak=0 2026-11-30T23:04:57-05:00
gate check 46: load1=8.08 quiet_streak=0 2026-11-30T23:05:57-05:00
gate check 47: load1=7.73 quiet_streak=0 2026-11-30T23:06:57-05:00
gate check 48: load1=6.02 quiet_streak=0 2026-11-30T23:07:57-05:00
gate check 49: load1=4.70 quiet_streak=0 2026-11-30T23:08:57-05:00
gate check 50: load1=4.25 quiet_streak=1 2026-11-30T23:09:57-05:00
gate check 51: load1=5.36 quiet_streak=2 2026-11-30T23:10:57-05:00
gate check 52: load1=7.28 quiet_streak=0 2026-11-30T23:11:57-05:00
gate check 53: load1=7.69 quiet_streak=0 2026-11-30T23:12:57-05:00
gate check 54: load1=8.08 quiet_streak=0 2026-11-30T23:13:57-05:00
gate check 55: load1=8.27 quiet_streak=0 2026-11-30T23:14:57-05:00
gate check 56: load1=12.53 quiet_streak=0 2026-11-30T23:15:57-05:00
gate check 57: load1=10.99 quiet_streak=0 2026-11-30T23:16:57-05:00
gate check 58: load1=9.83 quiet_streak=0 2026-11-30T23:17:57-05:00
gate check 59: load1=11.83 quiet_streak=0 2026-11-30T23:18:57-05:00
gate check 60: load1=8.70 quiet_streak=0 2026-11-30T23:19:57-05:00
gate check 61: load1=8.96 quiet_streak=0 2026-11-30T23:20:57-05:00
gate check 62: load1=11.58 quiet_streak=0 2026-11-30T23:21:57-05:00
gate check 63: load1=7.62 quiet_streak=0 2026-11-30T23:22:57-05:00
gate check 64: load1=8.66 quiet_streak=0 2026-11-30T23:23:57-05:00
gate check 65: load1=33.73 quiet_streak=0 2026-11-30T23:24:57-05:00
gate check 66: load1=19.98 quiet_streak=0 2026-11-30T23:25:57-05:00
gate check 67: load1=28.53 quiet_streak=0 2026-11-30T23:26:57-05:00
gate check 68: load1=13.05 quiet_streak=0 2026-11-30T23:27:57-05:00
gate check 69: load1=9.27 quiet_streak=0 2026-11-30T23:28:57-05:00
gate check 70: load1=8.84 quiet_streak=0 2026-11-30T23:29:57-05:00
gate check 71: load1=13.23 quiet_streak=0 2026-11-30T23:30:57-05:00
gate check 72: load1=18.08 quiet_streak=0 2026-11-30T23:31:57-05:00
gate check 73: load1=18.97 quiet_streak=0 2026-11-30T23:32:57-05:00
gate check 74: load1=20.71 quiet_streak=0 2026-11-30T23:33:57-05:00
gate check 75: load1=19.08 quiet_streak=0 2026-11-30T23:34:57-05:00
gate check 76: load1=12.17 quiet_streak=0 2026-11-30T23:35:57-05:00
gate check 77: load1=8.74 quiet_streak=0 2026-11-30T23:36:57-05:00
gate check 78: load1=6.96 quiet_streak=0 2026-11-30T23:37:57-05:00
gate check 79: load1=7.65 quiet_streak=0 2026-11-30T23:38:57-05:00
gate check 80: load1=12.43 quiet_streak=0 2026-11-30T23:39:57-05:00
gate check 81: load1=17.70 quiet_streak=0 2026-11-30T23:40:57-05:00
gate check 82: load1=20.15 quiet_streak=0 2026-11-30T23:41:57-05:00
gate check 83: load1=21.89 quiet_streak=0 2026-11-30T23:42:57-05:00
gate check 84: load1=16.76 quiet_streak=0 2026-11-30T23:43:57-05:00
gate check 85: load1=10.30 quiet_streak=0 2026-11-30T23:44:57-05:00
gate check 86: load1=7.54 quiet_streak=0 2026-11-30T23:45:57-05:00
gate check 87: load1=5.50 quiet_streak=0 2026-11-30T23:46:57-05:00
gate check 88: load1=5.30 quiet_streak=0 2026-11-30T23:47:57-05:00
gate check 89: load1=5.24 quiet_streak=0 2026-11-30T23:48:57-05:00
gate check 90: load1=5.80 quiet_streak=0 2026-11-30T23:49:57-05:00
gate check 91: load1=6.03 quiet_streak=0 2026-11-30T23:50:57-05:00
gate check 92: load1=5.80 quiet_streak=0 2026-11-30T23:51:57-05:00
gate check 93: load1=4.37 quiet_streak=0 2026-11-30T23:52:57-05:00
gate check 94: load1=4.74 quiet_streak=1 2026-11-30T23:53:57-05:00
gate check 95: load1=3.36 quiet_streak=2 2026-11-30T23:54:57-05:00
box is quiet; starting runs
=== profile run 1 start 2026-11-30T23:54:57-05:00 ===

> bob-plugins@0.1.0 profile:obsidian
> xvfb-run -a node scripts/obsidian-perf.cjs -v /home/bryan/bob -e /snap/obsidian/current/app/obsidian -b /home/bryan/.cargo/bin/bob -o /tmp/obsidian-perf-s9.13.1.3/run1.json -r 10 -w 3

Profiling scenario all-enabled
Profiling scenario without-metadata-menu-and-copy-chips
Profiling scenario third-party-only
Sanitized report: /tmp/obsidian-perf-s9.13.1.3/run1.json
Markdown summary: /tmp/obsidian-perf-s9.13.1.3/run1.md
=== profile run 1 done 2026-12-01T01:59:37-05:00 ===
=== profile run 2 start 2026-12-01T01:59:37-05:00 ===

> bob-plugins@0.1.0 profile:obsidian
> xvfb-run -a node scripts/obsidian-perf.cjs -v /home/bryan/bob -e /snap/obsidian/current/app/obsidian -b /home/bryan/.cargo/bin/bob -o /tmp/obsidian-perf-s9.13.1.3/run2.json -r 10 -w 3

Profiling scenario all-enabled
profile failed; no report was published (review walk did not move the focused editor selection {"origin":{"hasPath":true,"pathChanged":false,"line":15,"head":422,"focused":true,"vim":true},"after":{"hasPath":true,"pathChanged":false,"line":15,"head":422,"focused":true,"vim":true},"nav":{"busy":false,"hasJump":true,"command":true,"current":{"hasPath":true,"line":15,"hasKey":true,"tier":"pre"},"landing":{"hasPath":true,"hasKey":true,"tier":"pre"}},"queue":{"tasksLoaded":true,"tasksState":"Warm","taskCount":5886,"freshness":true,"queueLength":45,"tiers":["pre","pre","pre","pre","pre","pre","pre","pre","pre","pre","pre","pre","pre","pre","pre","pre","new","new","new","new","pending","pending","pending","pending","pending","pending","pending","pending","pending","pending","pending","next","next","next","next","next","next","next","next","next","next","next","post","post","post"]}} (DevTools listening on ws://127.0.0.1:43089/devtools/browser/a97e267e-d460-4639-98e8-ed760a2d1026 Error: net::ERR_INTERNET_DISCONNECTED at SimpleURLLoaderWrapper.<anonymous> (node:electron/js2c/browser_init:2:139478) at SimpleURLLoaderWrapper.emit (node:events:514:28) Error: net::ERR_INTERNET_DISCONNECTED at SimpleURLLoaderWrapper.<anonymous> (node:electron/js2c/browser_init:2:139478) at SimpleURLLoaderWrapper.emit (node:events:514:28)))
profile failed; no report was published (isolated profiler process failed)

