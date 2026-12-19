# Chat History - ace-run (bob-cli-113.5--mon-2)

- **TIMESTAMP:** 2026-12-19 17:47:47 EST
- **MODEL:** agy/gemini-4-neon-xhigh
- **AGENT:** bob-cli-113.5--mon-2

## Prompt

sase monitor start --command 'sha=$(git rev-parse HEAD); echo "Watching bob-mac-capture master CI for SHA $sha"; run_id=""; for _ in $(seq 1 30); do run_id=$(gh run list -R bobs-org/bob-mac-capture --branch master --event push --limit 10 --json databaseId,headSha --jq ".[] | select(.headSha == \\"$sha\\") | .databaseId" | head -n 1); [ -n "$run_id" ] && break; sleep 10; done; if [ -z "$run_id" ]; then echo "Timed out waiting for master CI run for $sha" >&2; exit 1; fi; echo "Found run $run_id for $sha"; gh run watch "$run_id" -R bobs-org/bob-mac-capture --exit-status -i 15' --reason 'Watch exact-SHA master macOS CI for bob-cli-113.5 follow-up fix'

## Response

sase: running unwrapped (no profile (monitor.tool_wrap is verify))
Watching bob-mac-capture master CI for SHA 44d257aae3c8770a9ae4bc04f735034e044b6443
Found run 50546498675 for 44d257aae3c8770a9ae4bc04f735034e044b6443
Refreshing run status every 15 seconds. Press Ctrl+C to quit.

* master CI · 50546498675
Triggered via push less than a minute ago

JOBS
* macOS 26 SwiftPM (ID 155965749428)
  ✓ Set up job
  ✓ Check out repository
  * Check scripts
  * Show toolchain
  * Lint Swift formatting
  * Build
  * Test
  * Upload render fixtures
  * Upload test hang samples
  * Bundle
  * Verify plist and signature
  * Launch smoke test
  * Upload launch smoke test diagnostics
  * Install and reinstall
  * Post Check out repository
Refreshing run status every 15 seconds. Press Ctrl+C to quit.

* master CI · 50546498675
Triggered via push less than a minute ago

JOBS
* macOS 26 SwiftPM (ID 155965749428)
  ✓ Set up job
  ✓ Check out repository
  * Check scripts
  * Show toolchain
  * Lint Swift formatting
  * Build
  * Test
  * Upload render fixtures
  * Upload test hang samples
  * Bundle
  * Verify plist and signature
  * Launch smoke test
  * Upload launch smoke test diagnostics
  * Install and reinstall
  * Post Check out repository
Refreshing run status every 15 seconds. Press Ctrl+C to quit.

* master CI · 50546498675
Triggered via push about 1 minute ago

JOBS
* macOS 26 SwiftPM (ID 155965749428)
  ✓ Set up job
  ✓ Check out repository
  * Check scripts
  * Show toolchain
  * Lint Swift formatting
  * Build
  * Test
  * Upload render fixtures
  * Upload test hang samples
  * Bundle
  * Verify plist and signature
  * Launch smoke test
  * Upload launch smoke test diagnostics
  * Install and reinstall
  * Post Check out repository
Refreshing run status every 15 seconds. Press Ctrl+C to quit.

* master CI · 50546498675
Triggered via push about 1 minute ago

JOBS
* macOS 26 SwiftPM (ID 155965749428)
  ✓ Set up job
  ✓ Check out repository
  ✓ Check scripts
  ✓ Show toolchain
  * Lint Swift formatting
  * Build
  * Test
  * Upload render fixtures
  * Upload test hang samples
  * Bundle
  * Verify plist and signature
  * Launch smoke test
  * Upload launch smoke test diagnostics
  * Install and reinstall
  * Post Check out repository
Refreshing run status every 15 seconds. Press Ctrl+C to quit.

* master CI · 50546498675
Triggered via push about 1 minute ago

JOBS
* macOS 26 SwiftPM (ID 155965749428)
  ✓ Set up job
  ✓ Check out repository
  ✓ Check scripts
  ✓ Show toolchain
  * Lint Swift formatting
  * Build
  * Test
  * Upload render fixtures
  * Upload test hang samples
  * Bundle
  * Verify plist and signature
  * Launch smoke test
  * Upload launch smoke test diagnostics
  * Install and reinstall
  * Post Check out repository
Refreshing run status every 15 seconds. Press Ctrl+C to quit.

* master CI · 50546498675
Triggered via push about 1 minute ago

JOBS
* macOS 26 SwiftPM (ID 155965749428)
  ✓ Set up job
  ✓ Check out repository
  ✓ Check scripts
  ✓ Show toolchain
  * Lint Swift formatting
  * Build
  * Test
  * Upload render fixtures
  * Upload test hang samples
  * Bundle
  * Verify plist and signature
  * Launch smoke test
  * Upload launch smoke test diagnostics
  * Install and reinstall
  * Post Check out repository
Refreshing run status every 15 seconds. Press Ctrl+C to quit.

* master CI · 50546498675
Triggered via push about 2 minutes ago

JOBS
* macOS 26 SwiftPM (ID 155965749428)
  ✓ Set up job
  ✓ Check out repository
  ✓ Check scripts
  ✓ Show toolchain
  ✓ Lint Swift formatting
  * Build
  * Test
  * Upload render fixtures
  * Upload test hang samples
  * Bundle
  * Verify plist and signature
  * Launch smoke test
  * Upload launch smoke test diagnostics
  * Install and reinstall
  * Post Check out repository
Refreshing run status every 15 seconds. Press Ctrl+C to quit.

* master CI · 50546498675
Triggered via push about 2 minutes ago

JOBS
* macOS 26 SwiftPM (ID 155965749428)
  ✓ Set up job
  ✓ Check out repository
  ✓ Check scripts
  ✓ Show toolchain
  ✓ Lint Swift formatting
  * Build
  * Test
  * Upload render fixtures
  * Upload test hang samples
  * Bundle
  * Verify plist and signature
  * Launch smoke test
  * Upload launch smoke test diagnostics
  * Install and reinstall
  * Post Check out repository
Refreshing run status every 15 seconds. Press Ctrl+C to quit.

* master CI · 50546498675
Triggered via push about 2 minutes ago

JOBS
* macOS 26 SwiftPM (ID 155965749428)
  ✓ Set up job
  ✓ Check out repository
  ✓ Check scripts
  ✓ Show toolchain
  ✓ Lint Swift formatting
  * Build
  * Test
  * Upload render fixtures
  * Upload test hang samples
  * Bundle
  * Verify plist and signature
  * Launch smoke test
  * Upload launch smoke test diagnostics
  * Install and reinstall
  * Post Check out repository
Refreshing run status every 15 seconds. Press Ctrl+C to quit.

* master CI · 50546498675
Triggered via push about 2 minutes ago

JOBS
* macOS 26 SwiftPM (ID 155965749428)
  ✓ Set up job
  ✓ Check out repository
  ✓ Check scripts
  ✓ Show toolchain
  ✓ Lint Swift formatting
  * Build
  * Test
  * Upload render fixtures
  * Upload test hang samples
  * Bundle
  * Verify plist and signature
  * Launch smoke test
  * Upload launch smoke test diagnostics
  * Install and reinstall
  * Post Check out repository
Refreshing run status every 15 seconds. Press Ctrl+C to quit.

* master CI · 50546498675
Triggered via push about 3 minutes ago

JOBS
* macOS 26 SwiftPM (ID 155965749428)
  ✓ Set up job
  ✓ Check out repository
  ✓ Check scripts
  ✓ Show toolchain
  ✓ Lint Swift formatting
  * Build
  * Test
  * Upload render fixtures
  * Upload test hang samples
  * Bundle
  * Verify plist and signature
  * Launch smoke test
  * Upload launch smoke test diagnostics
  * Install and reinstall
  * Post Check out repository
Refreshing run status every 15 seconds. Press Ctrl+C to quit.

* master CI · 50546498675
Triggered via push about 3 minutes ago

JOBS
* macOS 26 SwiftPM (ID 155965749428)
  ✓ Set up job
  ✓ Check out repository
  ✓ Check scripts
  ✓ Show toolchain
  ✓ Lint Swift formatting
  * Build
  * Test
  * Upload render fixtures
  * Upload test hang samples
  * Bundle
  * Verify plist and signature
  * Launch smoke test
  * Upload launch smoke test diagnostics
  * Install and reinstall
  * Post Check out repository
Refreshing run status every 15 seconds. Press Ctrl+C to quit.

* master CI · 50546498675
Triggered via push about 3 minutes ago

JOBS
* macOS 26 SwiftPM (ID 155965749428)
  ✓ Set up job
  ✓ Check out repository
  ✓ Check scripts
  ✓ Show toolchain
  ✓ Lint Swift formatting
  * Build
  * Test
  * Upload render fixtures
  * Upload test hang samples
  * Bundle
  * Verify plist and signature
  * Launch smoke test
  * Upload launch smoke test diagnostics
  * Install and reinstall
  * Post Check out repository
Refreshing run status every 15 seconds. Press Ctrl+C to quit.

* master CI · 50546498675
Triggered via push about 3 minutes ago

JOBS
* macOS 26 SwiftPM (ID 155965749428)
  ✓ Set up job
  ✓ Check out repository
  ✓ Check scripts
  ✓ Show toolchain
  ✓ Lint Swift formatting
  * Build
  * Test
  * Upload render fixtures
  * Upload test hang samples
  * Bundle
  * Verify plist and signature
  * Launch smoke test
  * Upload launch smoke test diagnostics
  * Install and reinstall
  * Post Check out repository
Refreshing run status every 15 seconds. Press Ctrl+C to quit.

* master CI · 50546498675
Triggered via push about 4 minutes ago

JOBS
* macOS 26 SwiftPM (ID 155965749428)
  ✓ Set up job
  ✓ Check out repository
  ✓ Check scripts
  ✓ Show toolchain
  ✓ Lint Swift formatting
  * Build
  * Test
  * Upload render fixtures
  * Upload test hang samples
  * Bundle
  * Verify plist and signature
  * Launch smoke test
  * Upload launch smoke test diagnostics
  * Install and reinstall
  * Post Check out repository
Refreshing run status every 15 seconds. Press Ctrl+C to quit.

* master CI · 50546498675
Triggered via push about 4 minutes ago

JOBS
* macOS 26 SwiftPM (ID 155965749428)
  ✓ Set up job
  ✓ Check out repository
  ✓ Check scripts
  ✓ Show toolchain
  ✓ Lint Swift formatting
  * Build
  * Test
  * Upload render fixtures
  * Upload test hang samples
  * Bundle
  * Verify plist and signature
  * Launch smoke test
  * Upload launch smoke test diagnostics
  * Install and reinstall
  * Post Check out repository
Refreshing run status every 15 seconds. Press Ctrl+C to quit.

* master CI · 50546498675
Triggered via push about 4 minutes ago

JOBS
* macOS 26 SwiftPM (ID 155965749428)
  ✓ Set up job
  ✓ Check out repository
  ✓ Check scripts
  ✓ Show toolchain
  ✓ Lint Swift formatting
  * Build
  * Test
  * Upload render fixtures
  * Upload test hang samples
  * Bundle
  * Verify plist and signature
  * Launch smoke test
  * Upload launch smoke test diagnostics
  * Install and reinstall
  * Post Check out repository
Refreshing run status every 15 seconds. Press Ctrl+C to quit.

* master CI · 50546498675
Triggered via push about 5 minutes ago

JOBS
* macOS 26 SwiftPM (ID 155965749428)
  ✓ Set up job
  ✓ Check out repository
  ✓ Check scripts
  ✓ Show toolchain
  ✓ Lint Swift formatting
  * Build
  * Test
  * Upload render fixtures
  * Upload test hang samples
  * Bundle
  * Verify plist and signature
  * Launch smoke test
  * Upload launch smoke test diagnostics
  * Install and reinstall
  * Post Check out repository
Refreshing run status every 15 seconds. Press Ctrl+C to quit.

* master CI · 50546498675
Triggered via push about 5 minutes ago

JOBS
* macOS 26 SwiftPM (ID 155965749428)
  ✓ Set up job
  ✓ Check out repository
  ✓ Check scripts
  ✓ Show toolchain
  ✓ Lint Swift formatting
  * Build
  * Test
  * Upload render fixtures
  * Upload test hang samples
  * Bundle
  * Verify plist and signature
  * Launch smoke test
  * Upload launch smoke test diagnostics
  * Install and reinstall
  * Post Check out repository
Refreshing run status every 15 seconds. Press Ctrl+C to quit.

* master CI · 50546498675
Triggered via push about 5 minutes ago

JOBS
* macOS 26 SwiftPM (ID 155965749428)
  ✓ Set up job
  ✓ Check out repository
  ✓ Check scripts
  ✓ Show toolchain
  ✓ Lint Swift formatting
  * Build
  * Test
  * Upload render fixtures
  * Upload test hang samples
  * Bundle
  * Verify plist and signature
  * Launch smoke test
  * Upload launch smoke test diagnostics
  * Install and reinstall
  * Post Check out repository
Refreshing run status every 15 seconds. Press Ctrl+C to quit.

* master CI · 50546498675
Triggered via push about 5 minutes ago

JOBS
* macOS 26 SwiftPM (ID 155965749428)
  ✓ Set up job
  ✓ Check out repository
  ✓ Check scripts
  ✓ Show toolchain
  ✓ Lint Swift formatting
  * Build
  * Test
  * Upload render fixtures
  * Upload test hang samples
  * Bundle
  * Verify plist and signature
  * Launch smoke test
  * Upload launch smoke test diagnostics
  * Install and reinstall
  * Post Check out repository
Refreshing run status every 15 seconds. Press Ctrl+C to quit.

* master CI · 50546498675
Triggered via push about 6 minutes ago

JOBS
* macOS 26 SwiftPM (ID 155965749428)
  ✓ Set up job
  ✓ Check out repository
  ✓ Check scripts
  ✓ Show toolchain
  ✓ Lint Swift formatting
  ✓ Build
  * Test
  * Upload render fixtures
  * Upload test hang samples
  * Bundle
  * Verify plist and signature
  * Launch smoke test
  * Upload launch smoke test diagnostics
  * Install and reinstall
  * Post Check out repository
Refreshing run status every 15 seconds. Press Ctrl+C to quit.

* master CI · 50546498675
Triggered via push about 6 minutes ago

JOBS
* macOS 26 SwiftPM (ID 155965749428)
  ✓ Set up job
  ✓ Check out repository
  ✓ Check scripts
  ✓ Show toolchain
  ✓ Lint Swift formatting
  ✓ Build
  * Test
  * Upload render fixtures
  * Upload test hang samples
  * Bundle
  * Verify plist and signature
  * Launch smoke test
  * Upload launch smoke test diagnostics
  * Install and reinstall
  * Post Check out repository
Refreshing run status every 15 seconds. Press Ctrl+C to quit.

* master CI · 50546498675
Triggered via push about 6 minutes ago

JOBS
* macOS 26 SwiftPM (ID 155965749428)
  ✓ Set up job
  ✓ Check out repository
  ✓ Check scripts
  ✓ Show toolchain
  ✓ Lint Swift formatting
  ✓ Build
  * Test
  * Upload render fixtures
  * Upload test hang samples
  * Bundle
  * Verify plist and signature
  * Launch smoke test
  * Upload launch smoke test diagnostics
  * Install and reinstall
  * Post Check out repository
Refreshing run status every 15 seconds. Press Ctrl+C to quit.

* master CI · 50546498675
Triggered via push about 6 minutes ago

JOBS
* macOS 26 SwiftPM (ID 155965749428)
  ✓ Set up job
  ✓ Check out repository
  ✓ Check scripts
  ✓ Show toolchain
  ✓ Lint Swift formatting
  ✓ Build
  * Test
  * Upload render fixtures
  * Upload test hang samples
  * Bundle
  * Verify plist and signature
  * Launch smoke test
  * Upload launch smoke test diagnostics
  * Install and reinstall
  * Post Check out repository
Refreshing run status every 15 seconds. Press Ctrl+C to quit.

* master CI · 50546498675
Triggered via push about 7 minutes ago

JOBS
* macOS 26 SwiftPM (ID 155965749428)
  ✓ Set up job
  ✓ Check out repository
  ✓ Check scripts
  ✓ Show toolchain
  ✓ Lint Swift formatting
  ✓ Build
  * Test
  * Upload render fixtures
  * Upload test hang samples
  * Bundle
  * Verify plist and signature
  * Launch smoke test
  * Upload launch smoke test diagnostics
  * Install and reinstall
  * Post Check out repository
Refreshing run status every 15 seconds. Press Ctrl+C to quit.

* master CI · 50546498675
Triggered via push about 7 minutes ago

JOBS
* macOS 26 SwiftPM (ID 155965749428)
  ✓ Set up job
  ✓ Check out repository
  ✓ Check scripts
  ✓ Show toolchain
  ✓ Lint Swift formatting
  ✓ Build
  * Test
  * Upload render fixtures
  * Upload test hang samples
  * Bundle
  * Verify plist and signature
  * Launch smoke test
  * Upload launch smoke test diagnostics
  * Install and reinstall
  * Post Check out repository
Refreshing run status every 15 seconds. Press Ctrl+C to quit.

* master CI · 50546498675
Triggered via push about 7 minutes ago

JOBS
* macOS 26 SwiftPM (ID 155965749428)
  ✓ Set up job
  ✓ Check out repository
  ✓ Check scripts
  ✓ Show toolchain
  ✓ Lint Swift formatting
  ✓ Build
  * Test
  * Upload render fixtures
  * Upload test hang samples
  * Bundle
  * Verify plist and signature
  * Launch smoke test
  * Upload launch smoke test diagnostics
  * Install and reinstall
  * Post Check out repository
Refreshing run status every 15 seconds. Press Ctrl+C to quit.

* master CI · 50546498675
Triggered via push about 7 minutes ago

JOBS
* macOS 26 SwiftPM (ID 155965749428)
  ✓ Set up job
  ✓ Check out repository
  ✓ Check scripts
  ✓ Show toolchain
  ✓ Lint Swift formatting
  ✓ Build
  * Test
  * Upload render fixtures
  * Upload test hang samples
  * Bundle
  * Verify plist and signature
  * Launch smoke test
  * Upload launch smoke test diagnostics
  * Install and reinstall
  * Post Check out repository
Refreshing run status every 15 seconds. Press Ctrl+C to quit.

* master CI · 50546498675
Triggered via push about 8 minutes ago

JOBS
* macOS 26 SwiftPM (ID 155965749428)
  ✓ Set up job
  ✓ Check out repository
  ✓ Check scripts
  ✓ Show toolchain
  ✓ Lint Swift formatting
  ✓ Build
  * Test
  * Upload render fixtures
  * Upload test hang samples
  * Bundle
  * Verify plist and signature
  * Launch smoke test
  * Upload launch smoke test diagnostics
  * Install and reinstall
  * Post Check out repository
Refreshing run status every 15 seconds. Press Ctrl+C to quit.

* master CI · 50546498675
Triggered via push about 8 minutes ago

JOBS
* macOS 26 SwiftPM (ID 155965749428)
  ✓ Set up job
  ✓ Check out repository
  ✓ Check scripts
  ✓ Show toolchain
  ✓ Lint Swift formatting
  ✓ Build
  * Test
  * Upload render fixtures
  * Upload test hang samples
  * Bundle
  * Verify plist and signature
  * Launch smoke test
  * Upload launch smoke test diagnostics
  * Install and reinstall
  * Post Check out repository
Refreshing run status every 15 seconds. Press Ctrl+C to quit.

* master CI · 50546498675
Triggered via push about 8 minutes ago

JOBS
* macOS 26 SwiftPM (ID 155965749428)
  ✓ Set up job
  ✓ Check out repository
  ✓ Check scripts
  ✓ Show toolchain
  ✓ Lint Swift formatting
  ✓ Build
  * Test
  * Upload render fixtures
  * Upload test hang samples
  * Bundle
  * Verify plist and signature
  * Launch smoke test
  * Upload launch smoke test diagnostics
  * Install and reinstall
  * Post Check out repository
Refreshing run status every 15 seconds. Press Ctrl+C to quit.

* master CI · 50546498675
Triggered via push about 8 minutes ago

JOBS
* macOS 26 SwiftPM (ID 155965749428)
  ✓ Set up job
  ✓ Check out repository
  ✓ Check scripts
  ✓ Show toolchain
  ✓ Lint Swift formatting
  ✓ Build
  * Test
  * Upload render fixtures
  * Upload test hang samples
  * Bundle
  * Verify plist and signature
  * Launch smoke test
  * Upload launch smoke test diagnostics
  * Install and reinstall
  * Post Check out repository
Refreshing run status every 15 seconds. Press Ctrl+C to quit.

* master CI · 50546498675
Triggered via push about 9 minutes ago

JOBS
* macOS 26 SwiftPM (ID 155965749428)
  ✓ Set up job
  ✓ Check out repository
  ✓ Check scripts
  ✓ Show toolchain
  ✓ Lint Swift formatting
  ✓ Build
  * Test
  * Upload render fixtures
  * Upload test hang samples
  * Bundle
  * Verify plist and signature
  * Launch smoke test
  * Upload launch smoke test diagnostics
  * Install and reinstall
  * Post Check out repository
Refreshing run status every 15 seconds. Press Ctrl+C to quit.

* master CI · 50546498675
Triggered via push about 9 minutes ago

JOBS
* macOS 26 SwiftPM (ID 155965749428)
  ✓ Set up job
  ✓ Check out repository
  ✓ Check scripts
  ✓ Show toolchain
  ✓ Lint Swift formatting
  ✓ Build
  * Test
  * Upload render fixtures
  * Upload test hang samples
  * Bundle
  * Verify plist and signature
  * Launch smoke test
  * Upload launch smoke test diagnostics
  * Install and reinstall
  * Post Check out repository
Refreshing run status every 15 seconds. Press Ctrl+C to quit.

* master CI · 50546498675
Triggered via push about 9 minutes ago

JOBS
* macOS 26 SwiftPM (ID 155965749428)
  ✓ Set up job
  ✓ Check out repository
  ✓ Check scripts
  ✓ Show toolchain
  ✓ Lint Swift formatting
  ✓ Build
  * Test
  * Upload render fixtures
  * Upload test hang samples
  * Bundle
  * Verify plist and signature
  * Launch smoke test
  * Upload launch smoke test diagnostics
  * Install and reinstall
  * Post Check out repository
Refreshing run status every 15 seconds. Press Ctrl+C to quit.

* master CI · 50546498675
Triggered via push about 10 minutes ago

JOBS
* macOS 26 SwiftPM (ID 155965749428)
  ✓ Set up job
  ✓ Check out repository
  ✓ Check scripts
  ✓ Show toolchain
  ✓ Lint Swift formatting
  ✓ Build
  * Test
  * Upload render fixtures
  * Upload test hang samples
  * Bundle
  * Verify plist and signature
  * Launch smoke test
  * Upload launch smoke test diagnostics
  * Install and reinstall
  * Post Check out repository
Refreshing run status every 15 seconds. Press Ctrl+C to quit.

* master CI · 50546498675
Triggered via push about 10 minutes ago

JOBS
* macOS 26 SwiftPM (ID 155965749428)
  ✓ Set up job
  ✓ Check out repository
  ✓ Check scripts
  ✓ Show toolchain
  ✓ Lint Swift formatting
  ✓ Build
  * Test
  * Upload render fixtures
  * Upload test hang samples
  * Bundle
  * Verify plist and signature
  * Launch smoke test
  * Upload launch smoke test diagnostics
  * Install and reinstall
  * Post Check out repository
Refreshing run status every 15 seconds. Press Ctrl+C to quit.

* master CI · 50546498675
Triggered via push about 10 minutes ago

JOBS
* macOS 26 SwiftPM (ID 155965749428)
  ✓ Set up job
  ✓ Check out repository
  ✓ Check scripts
  ✓ Show toolchain
  ✓ Lint Swift formatting
  ✓ Build
  * Test
  * Upload render fixtures
  * Upload test hang samples
  * Bundle
  * Verify plist and signature
  * Launch smoke test
  * Upload launch smoke test diagnostics
  * Install and reinstall
  * Post Check out repository
Refreshing run status every 15 seconds. Press Ctrl+C to quit.

* master CI · 50546498675
Triggered via push about 10 minutes ago

JOBS
* macOS 26 SwiftPM (ID 155965749428)
  ✓ Set up job
  ✓ Check out repository
  ✓ Check scripts
  ✓ Show toolchain
  ✓ Lint Swift formatting
  ✓ Build
  * Test
  * Upload render fixtures
  * Upload test hang samples
  * Bundle
  * Verify plist and signature
  * Launch smoke test
  * Upload launch smoke test diagnostics
  * Install and reinstall
  * Post Check out repository
Refreshing run status every 15 seconds. Press Ctrl+C to quit.

* master CI · 50546498675
Triggered via push about 11 minutes ago

JOBS
* macOS 26 SwiftPM (ID 155965749428)
  ✓ Set up job
  ✓ Check out repository
  ✓ Check scripts
  ✓ Show toolchain
  ✓ Lint Swift formatting
  ✓ Build
  * Test
  * Upload render fixtures
  * Upload test hang samples
  * Bundle
  * Verify plist and signature
  * Launch smoke test
  * Upload launch smoke test diagnostics
  * Install and reinstall
  * Post Check out repository
Refreshing run status every 15 seconds. Press Ctrl+C to quit.

* master CI · 50546498675
Triggered via push about 11 minutes ago

JOBS
* macOS 26 SwiftPM (ID 155965749428)
  ✓ Set up job
  ✓ Check out repository
  ✓ Check scripts
  ✓ Show toolchain
  ✓ Lint Swift formatting
  ✓ Build
  * Test
  * Upload render fixtures
  * Upload test hang samples
  * Bundle
  * Verify plist and signature
  * Launch smoke test
  * Upload launch smoke test diagnostics
  * Install and reinstall
  * Post Check out repository
Refreshing run status every 15 seconds. Press Ctrl+C to quit.

* master CI · 50546498675
Triggered via push about 11 minutes ago

JOBS
* macOS 26 SwiftPM (ID 155965749428)
  ✓ Set up job
  ✓ Check out repository
  ✓ Check scripts
  ✓ Show toolchain
  ✓ Lint Swift formatting
  ✓ Build
  * Test
  * Upload render fixtures
  * Upload test hang samples
  * Bundle
  * Verify plist and signature
  * Launch smoke test
  * Upload launch smoke test diagnostics
  * Install and reinstall
  * Post Check out repository
Refreshing run status every 15 seconds. Press Ctrl+C to quit.

* master CI · 50546498675
Triggered via push about 11 minutes ago

JOBS
* macOS 26 SwiftPM (ID 155965749428)
  ✓ Set up job
  ✓ Check out repository
  ✓ Check scripts
  ✓ Show toolchain
  ✓ Lint Swift formatting
  ✓ Build
  * Test
  * Upload render fixtures
  * Upload test hang samples
  * Bundle
  * Verify plist and signature
  * Launch smoke test
  * Upload launch smoke test diagnostics
  * Install and reinstall
  * Post Check out repository
Refreshing run status every 15 seconds. Press Ctrl+C to quit.

* master CI · 50546498675
Triggered via push about 12 minutes ago

JOBS
* macOS 26 SwiftPM (ID 155965749428)
  ✓ Set up job
  ✓ Check out repository
  ✓ Check scripts
  ✓ Show toolchain
  ✓ Lint Swift formatting
  ✓ Build
  * Test
  * Upload render fixtures
  * Upload test hang samples
  * Bundle
  * Verify plist and signature
  * Launch smoke test
  * Upload launch smoke test diagnostics
  * Install and reinstall
  * Post Check out repository
Refreshing run status every 15 seconds. Press Ctrl+C to quit.

* master CI · 50546498675
Triggered via push about 12 minutes ago

JOBS
* macOS 26 SwiftPM (ID 155965749428)
  ✓ Set up job
  ✓ Check out repository
  ✓ Check scripts
  ✓ Show toolchain
  ✓ Lint Swift formatting
  ✓ Build
  * Test
  * Upload render fixtures
  * Upload test hang samples
  * Bundle
  * Verify plist and signature
  * Launch smoke test
  * Upload launch smoke test diagnostics
  * Install and reinstall
  * Post Check out repository
Refreshing run status every 15 seconds. Press Ctrl+C to quit.

* master CI · 50546498675
Triggered via push about 12 minutes ago

JOBS
* macOS 26 SwiftPM (ID 155965749428)
  ✓ Set up job
  ✓ Check out repository
  ✓ Check scripts
  ✓ Show toolchain
  ✓ Lint Swift formatting
  ✓ Build
  * Test
  * Upload render fixtures
  * Upload test hang samples
  * Bundle
  * Verify plist and signature
  * Launch smoke test
  * Upload launch smoke test diagnostics
  * Install and reinstall
  * Post Check out repository
Refreshing run status every 15 seconds. Press Ctrl+C to quit.

* master CI · 50546498675
Triggered via push about 12 minutes ago

JOBS
* macOS 26 SwiftPM (ID 155965749428)
  ✓ Set up job
  ✓ Check out repository
  ✓ Check scripts
  ✓ Show toolchain
  ✓ Lint Swift formatting
  ✓ Build
  * Test
  * Upload render fixtures
  * Upload test hang samples
  * Bundle
  * Verify plist and signature
  * Launch smoke test
  * Upload launch smoke test diagnostics
  * Install and reinstall
  * Post Check out repository
Refreshing run status every 15 seconds. Press Ctrl+C to quit.

* master CI · 50546498675
Triggered via push about 13 minutes ago

JOBS
* macOS 26 SwiftPM (ID 155965749428)
  ✓ Set up job
  ✓ Check out repository
  ✓ Check scripts
  ✓ Show toolchain
  ✓ Lint Swift formatting
  ✓ Build
  * Test
  * Upload render fixtures
  * Upload test hang samples
  * Bundle
  * Verify plist and signature
  * Launch smoke test
  * Upload launch smoke test diagnostics
  * Install and reinstall
  * Post Check out repository
Refreshing run status every 15 seconds. Press Ctrl+C to quit.

* master CI · 50546498675
Triggered via push about 13 minutes ago

JOBS
* macOS 26 SwiftPM (ID 155965749428)
  ✓ Set up job
  ✓ Check out repository
  ✓ Check scripts
  ✓ Show toolchain
  ✓ Lint Swift formatting
  ✓ Build
  * Test
  * Upload render fixtures
  * Upload test hang samples
  * Bundle
  * Verify plist and signature
  * Launch smoke test
  * Upload launch smoke test diagnostics
  * Install and reinstall
  * Post Check out repository
Refreshing run status every 15 seconds. Press Ctrl+C to quit.

* master CI · 50546498675
Triggered via push about 13 minutes ago

JOBS
* macOS 26 SwiftPM (ID 155965749428)
  ✓ Set up job
  ✓ Check out repository
  ✓ Check scripts
  ✓ Show toolchain
  ✓ Lint Swift formatting
  ✓ Build
  * Test
  * Upload render fixtures
  * Upload test hang samples
  * Bundle
  * Verify plist and signature
  * Launch smoke test
  * Upload launch smoke test diagnostics
  * Install and reinstall
  * Post Check out repository
Refreshing run status every 15 seconds. Press Ctrl+C to quit.

* master CI · 50546498675
Triggered via push about 13 minutes ago

JOBS
* macOS 26 SwiftPM (ID 155965749428)
  ✓ Set up job
  ✓ Check out repository
  ✓ Check scripts
  ✓ Show toolchain
  ✓ Lint Swift formatting
  ✓ Build
  * Test
  * Upload render fixtures
  * Upload test hang samples
  * Bundle
  * Verify plist and signature
  * Launch smoke test
  * Upload launch smoke test diagnostics
  * Install and reinstall
  * Post Check out repository
Refreshing run status every 15 seconds. Press Ctrl+C to quit.

* master CI · 50546498675
Triggered via push about 14 minutes ago

JOBS
* macOS 26 SwiftPM (ID 155965749428)
  ✓ Set up job
  ✓ Check out repository
  ✓ Check scripts
  ✓ Show toolchain
  ✓ Lint Swift formatting
  ✓ Build
  * Test
  * Upload render fixtures
  * Upload test hang samples
  * Bundle
  * Verify plist and signature
  * Launch smoke test
  * Upload launch smoke test diagnostics
  * Install and reinstall
  * Post Check out repository
Refreshing run status every 15 seconds. Press Ctrl+C to quit.

* master CI · 50546498675
Triggered via push about 14 minutes ago

JOBS
* macOS 26 SwiftPM (ID 155965749428)
  ✓ Set up job
  ✓ Check out repository
  ✓ Check scripts
  ✓ Show toolchain
  ✓ Lint Swift formatting
  ✓ Build
  * Test
  * Upload render fixtures
  * Upload test hang samples
  * Bundle
  * Verify plist and signature
  * Launch smoke test
  * Upload launch smoke test diagnostics
  * Install and reinstall
  * Post Check out repository
Refreshing run status every 15 seconds. Press Ctrl+C to quit.

* master CI · 50546498675
Triggered via push about 14 minutes ago

JOBS
* macOS 26 SwiftPM (ID 155965749428)
  ✓ Set up job
  ✓ Check out repository
  ✓ Check scripts
  ✓ Show toolchain
  ✓ Lint Swift formatting
  ✓ Build
  * Test
  * Upload render fixtures
  * Upload test hang samples
  * Bundle
  * Verify plist and signature
  * Launch smoke test
  * Upload launch smoke test diagnostics
  * Install and reinstall
  * Post Check out repository
Refreshing run status every 15 seconds. Press Ctrl+C to quit.

* master CI · 50546498675
Triggered via push about 15 minutes ago

JOBS
* macOS 26 SwiftPM (ID 155965749428)
  ✓ Set up job
  ✓ Check out repository
  ✓ Check scripts
  ✓ Show toolchain
  ✓ Lint Swift formatting
  ✓ Build
  * Test
  * Upload render fixtures
  * Upload test hang samples
  * Bundle
  * Verify plist and signature
  * Launch smoke test
  * Upload launch smoke test diagnostics
  * Install and reinstall
  * Post Check out repository
Refreshing run status every 15 seconds. Press Ctrl+C to quit.

* master CI · 50546498675
Triggered via push about 15 minutes ago

JOBS
* macOS 26 SwiftPM (ID 155965749428)
  ✓ Set up job
  ✓ Check out repository
  ✓ Check scripts
  ✓ Show toolchain
  ✓ Lint Swift formatting
  ✓ Build
  * Test
  * Upload render fixtures
  * Upload test hang samples
  * Bundle
  * Verify plist and signature
  * Launch smoke test
  * Upload launch smoke test diagnostics
  * Install and reinstall
  * Post Check out repository
Refreshing run status every 15 seconds. Press Ctrl+C to quit.

* master CI · 50546498675
Triggered via push about 15 minutes ago

JOBS
* macOS 26 SwiftPM (ID 155965749428)
  ✓ Set up job
  ✓ Check out repository
  ✓ Check scripts
  ✓ Show toolchain
  ✓ Lint Swift formatting
  ✓ Build
  * Test
  * Upload render fixtures
  * Upload test hang samples
  * Bundle
  * Verify plist and signature
  * Launch smoke test
  * Upload launch smoke test diagnostics
  * Install and reinstall
  * Post Check out repository
Refreshing run status every 15 seconds. Press Ctrl+C to quit.

* master CI · 50546498675
Triggered via push about 15 minutes ago

JOBS
* macOS 26 SwiftPM (ID 155965749428)
  ✓ Set up job
  ✓ Check out repository
  ✓ Check scripts
  ✓ Show toolchain
  ✓ Lint Swift formatting
  ✓ Build
  * Test
  * Upload render fixtures
  * Upload test hang samples
  * Bundle
  * Verify plist and signature
  * Launch smoke test
  * Upload launch smoke test diagnostics
  * Install and reinstall
  * Post Check out repository
Refreshing run status every 15 seconds. Press Ctrl+C to quit.

* master CI · 50546498675
Triggered via push about 16 minutes ago

JOBS
* macOS 26 SwiftPM (ID 155965749428)
  ✓ Set up job
  ✓ Check out repository
  ✓ Check scripts
  ✓ Show toolchain
  ✓ Lint Swift formatting
  ✓ Build
  * Test
  * Upload render fixtures
  * Upload test hang samples
  * Bundle
  * Verify plist and signature
  * Launch smoke test
  * Upload launch smoke test diagnostics
  * Install and reinstall
  * Post Check out repository
Refreshing run status every 15 seconds. Press Ctrl+C to quit.

* master CI · 50546498675
Triggered via push about 16 minutes ago

JOBS
* macOS 26 SwiftPM (ID 155965749428)
  ✓ Set up job
  ✓ Check out repository
  ✓ Check scripts
  ✓ Show toolchain
  ✓ Lint Swift formatting
  ✓ Build
  * Test
  * Upload render fixtures
  * Upload test hang samples
  * Bundle
  * Verify plist and signature
  * Launch smoke test
  * Upload launch smoke test diagnostics
  * Install and reinstall
  * Post Check out repository
Refreshing run status every 15 seconds. Press Ctrl+C to quit.

* master CI · 50546498675
Triggered via push about 16 minutes ago

JOBS
* macOS 26 SwiftPM (ID 155965749428)
  ✓ Set up job
  ✓ Check out repository
  ✓ Check scripts
  ✓ Show toolchain
  ✓ Lint Swift formatting
  ✓ Build
  * Test
  * Upload render fixtures
  * Upload test hang samples
  * Bundle
  * Verify plist and signature
  * Launch smoke test
  * Upload launch smoke test diagnostics
  * Install and reinstall
  * Post Check out repository
Refreshing run status every 15 seconds. Press Ctrl+C to quit.

* master CI · 50546498675
Triggered via push about 16 minutes ago

JOBS
* macOS 26 SwiftPM (ID 155965749428)
  ✓ Set up job
  ✓ Check out repository
  ✓ Check scripts
  ✓ Show toolchain
  ✓ Lint Swift formatting
  ✓ Build
  * Test
  * Upload render fixtures
  * Upload test hang samples
  * Bundle
  * Verify plist and signature
  * Launch smoke test
  * Upload launch smoke test diagnostics
  * Install and reinstall
  * Post Check out repository
Refreshing run status every 15 seconds. Press Ctrl+C to quit.

* master CI · 50546498675
Triggered via push about 17 minutes ago

JOBS
* macOS 26 SwiftPM (ID 155965749428)
  ✓ Set up job
  ✓ Check out repository
  ✓ Check scripts
  ✓ Show toolchain
  ✓ Lint Swift formatting
  ✓ Build
  * Test
  * Upload render fixtures
  * Upload test hang samples
  * Bundle
  * Verify plist and signature
  * Launch smoke test
  * Upload launch smoke test diagnostics
  * Install and reinstall
  * Post Check out repository
Refreshing run status every 15 seconds. Press Ctrl+C to quit.

* master CI · 50546498675
Triggered via push about 17 minutes ago

JOBS
* macOS 26 SwiftPM (ID 155965749428)
  ✓ Set up job
  ✓ Check out repository
  ✓ Check scripts
  ✓ Show toolchain
  ✓ Lint Swift formatting
  ✓ Build
  * Test
  * Upload render fixtures
  * Upload test hang samples
  * Bundle
  * Verify plist and signature
  * Launch smoke test
  * Upload launch smoke test diagnostics
  * Install and reinstall
  * Post Check out repository
Refreshing run status every 15 seconds. Press Ctrl+C to quit.

* master CI · 50546498675
Triggered via push about 17 minutes ago

JOBS
* macOS 26 SwiftPM (ID 155965749428)
  ✓ Set up job
  ✓ Check out repository
  ✓ Check scripts
  ✓ Show toolchain
  ✓ Lint Swift formatting
  ✓ Build
  * Test
  * Upload render fixtures
  * Upload test hang samples
  * Bundle
  * Verify plist and signature
  * Launch smoke test
  * Upload launch smoke test diagnostics
  * Install and reinstall
  * Post Check out repository
Refreshing run status every 15 seconds. Press Ctrl+C to quit.

* master CI · 50546498675
Triggered via push about 17 minutes ago

JOBS
* macOS 26 SwiftPM (ID 155965749428)
  ✓ Set up job
  ✓ Check out repository
  ✓ Check scripts
  ✓ Show toolchain
  ✓ Lint Swift formatting
  ✓ Build
  * Test
  * Upload render fixtures
  * Upload test hang samples
  * Bundle
  * Verify plist and signature
  * Launch smoke test
  * Upload launch smoke test diagnostics
  * Install and reinstall
  * Post Check out repository
Refreshing run status every 15 seconds. Press Ctrl+C to quit.

* master CI · 50546498675
Triggered via push about 18 minutes ago

JOBS
* macOS 26 SwiftPM (ID 155965749428)
  ✓ Set up job
  ✓ Check out repository
  ✓ Check scripts
  ✓ Show toolchain
  ✓ Lint Swift formatting
  ✓ Build
  * Test
  * Upload render fixtures
  * Upload test hang samples
  * Bundle
  * Verify plist and signature
  * Launch smoke test
  * Upload launch smoke test diagnostics
  * Install and reinstall
  * Post Check out repository
Refreshing run status every 15 seconds. Press Ctrl+C to quit.

* master CI · 50546498675
Triggered via push about 18 minutes ago

JOBS
* macOS 26 SwiftPM (ID 155965749428)
  ✓ Set up job
  ✓ Check out repository
  ✓ Check scripts
  ✓ Show toolchain
  ✓ Lint Swift formatting
  ✓ Build
  * Test
  * Upload render fixtures
  * Upload test hang samples
  * Bundle
  * Verify plist and signature
  * Launch smoke test
  * Upload launch smoke test diagnostics
  * Install and reinstall
  * Post Check out repository
Refreshing run status every 15 seconds. Press Ctrl+C to quit.

* master CI · 50546498675
Triggered via push about 18 minutes ago

JOBS
* macOS 26 SwiftPM (ID 155965749428)
  ✓ Set up job
  ✓ Check out repository
  ✓ Check scripts
  ✓ Show toolchain
  ✓ Lint Swift formatting
  ✓ Build
  * Test
  * Upload render fixtures
  * Upload test hang samples
  * Bundle
  * Verify plist and signature
  * Launch smoke test
  * Upload launch smoke test diagnostics
  * Install and reinstall
  * Post Check out repository
Refreshing run status every 15 seconds. Press Ctrl+C to quit.

* master CI · 50546498675
Triggered via push about 19 minutes ago

JOBS
* macOS 26 SwiftPM (ID 155965749428)
  ✓ Set up job
  ✓ Check out repository
  ✓ Check scripts
  ✓ Show toolchain
  ✓ Lint Swift formatting
  ✓ Build
  * Test
  * Upload render fixtures
  * Upload test hang samples
  * Bundle
  * Verify plist and signature
  * Launch smoke test
  * Upload launch smoke test diagnostics
  * Install and reinstall
  * Post Check out repository
Refreshing run status every 15 seconds. Press Ctrl+C to quit.

* master CI · 50546498675
Triggered via push about 19 minutes ago

JOBS
* macOS 26 SwiftPM (ID 155965749428)
  ✓ Set up job
  ✓ Check out repository
  ✓ Check scripts
  ✓ Show toolchain
  ✓ Lint Swift formatting
  ✓ Build
  * Test
  * Upload render fixtures
  * Upload test hang samples
  * Bundle
  * Verify plist and signature
  * Launch smoke test
  * Upload launch smoke test diagnostics
  * Install and reinstall
  * Post Check out repository
Refreshing run status every 15 seconds. Press Ctrl+C to quit.

* master CI · 50546498675
Triggered via push about 19 minutes ago

JOBS
* macOS 26 SwiftPM (ID 155965749428)
  ✓ Set up job
  ✓ Check out repository
  ✓ Check scripts
  ✓ Show toolchain
  ✓ Lint Swift formatting
  ✓ Build
  * Test
  * Upload render fixtures
  * Upload test hang samples
  * Bundle
  * Verify plist and signature
  * Launch smoke test
  * Upload launch smoke test diagnostics
  * Install and reinstall
  * Post Check out repository
Refreshing run status every 15 seconds. Press Ctrl+C to quit.

* master CI · 50546498675
Triggered via push about 19 minutes ago

JOBS
* macOS 26 SwiftPM (ID 155965749428)
  ✓ Set up job
  ✓ Check out repository
  ✓ Check scripts
  ✓ Show toolchain
  ✓ Lint Swift formatting
  ✓ Build
  * Test
  * Upload render fixtures
  * Upload test hang samples
  * Bundle
  * Verify plist and signature
  * Launch smoke test
  * Upload launch smoke test diagnostics
  * Install and reinstall
  * Post Check out repository
Refreshing run status every 15 seconds. Press Ctrl+C to quit.

* master CI · 50546498675
Triggered via push about 20 minutes ago

JOBS
* macOS 26 SwiftPM (ID 155965749428)
  ✓ Set up job
  ✓ Check out repository
  ✓ Check scripts
  ✓ Show toolchain
  ✓ Lint Swift formatting
  ✓ Build
  * Test
  * Upload render fixtures
  * Upload test hang samples
  * Bundle
  * Verify plist and signature
  * Launch smoke test
  * Upload launch smoke test diagnostics
  * Install and reinstall
  * Post Check out repository
Refreshing run status every 15 seconds. Press Ctrl+C to quit.

* master CI · 50546498675
Triggered via push about 20 minutes ago

JOBS
* macOS 26 SwiftPM (ID 155965749428)
  ✓ Set up job
  ✓ Check out repository
  ✓ Check scripts
  ✓ Show toolchain
  ✓ Lint Swift formatting
  ✓ Build
  * Test
  * Upload render fixtures
  * Upload test hang samples
  * Bundle
  * Verify plist and signature
  * Launch smoke test
  * Upload launch smoke test diagnostics
  * Install and reinstall
  * Post Check out repository
Refreshing run status every 15 seconds. Press Ctrl+C to quit.

* master CI · 50546498675
Triggered via push about 20 minutes ago

JOBS
* macOS 26 SwiftPM (ID 155965749428)
  ✓ Set up job
  ✓ Check out repository
  ✓ Check scripts
  ✓ Show toolchain
  ✓ Lint Swift formatting
  ✓ Build
  * Test
  * Upload render fixtures
  * Upload test hang samples
  * Bundle
  * Verify plist and signature
  * Launch smoke test
  * Upload launch smoke test diagnostics
  * Install and reinstall
  * Post Check out repository
Refreshing run status every 15 seconds. Press Ctrl+C to quit.

* master CI · 50546498675
Triggered via push about 20 minutes ago

JOBS
* macOS 26 SwiftPM (ID 155965749428)
  ✓ Set up job
  ✓ Check out repository
  ✓ Check scripts
  ✓ Show toolchain
  ✓ Lint Swift formatting
  ✓ Build
  * Test
  * Upload render fixtures
  * Upload test hang samples
  * Bundle
  * Verify plist and signature
  * Launch smoke test
  * Upload launch smoke test diagnostics
  * Install and reinstall
  * Post Check out repository
Refreshing run status every 15 seconds. Press Ctrl+C to quit.

* master CI · 50546498675
Triggered via push about 21 minutes ago

JOBS
* macOS 26 SwiftPM (ID 155965749428)
  ✓ Set up job
  ✓ Check out repository
  ✓ Check scripts
  ✓ Show toolchain
  ✓ Lint Swift formatting
  ✓ Build
  * Test
  * Upload render fixtures
  * Upload test hang samples
  * Bundle
  * Verify plist and signature
  * Launch smoke test
  * Upload launch smoke test diagnostics
  * Install and reinstall
  * Post Check out repository
Refreshing run status every 15 seconds. Press Ctrl+C to quit.

* master CI · 50546498675
Triggered via push about 21 minutes ago

JOBS
* macOS 26 SwiftPM (ID 155965749428)
  ✓ Set up job
  ✓ Check out repository
  ✓ Check scripts
  ✓ Show toolchain
  ✓ Lint Swift formatting
  ✓ Build
  * Test
  * Upload render fixtures
  * Upload test hang samples
  * Bundle
  * Verify plist and signature
  * Launch smoke test
  * Upload launch smoke test diagnostics
  * Install and reinstall
  * Post Check out repository
Refreshing run status every 15 seconds. Press Ctrl+C to quit.

* master CI · 50546498675
Triggered via push about 21 minutes ago

JOBS
* macOS 26 SwiftPM (ID 155965749428)
  ✓ Set up job
  ✓ Check out repository
  ✓ Check scripts
  ✓ Show toolchain
  ✓ Lint Swift formatting
  ✓ Build
  * Test
  * Upload render fixtures
  * Upload test hang samples
  * Bundle
  * Verify plist and signature
  * Launch smoke test
  * Upload launch smoke test diagnostics
  * Install and reinstall
  * Post Check out repository
Refreshing run status every 15 seconds. Press Ctrl+C to quit.

* master CI · 50546498675
Triggered via push about 21 minutes ago

JOBS
* macOS 26 SwiftPM (ID 155965749428)
  ✓ Set up job
  ✓ Check out repository
  ✓ Check scripts
  ✓ Show toolchain
  ✓ Lint Swift formatting
  ✓ Build
  * Test
  * Upload render fixtures
  * Upload test hang samples
  * Bundle
  * Verify plist and signature
  * Launch smoke test
  * Upload launch smoke test diagnostics
  * Install and reinstall
  * Post Check out repository
Refreshing run status every 15 seconds. Press Ctrl+C to quit.

* master CI · 50546498675
Triggered via push about 22 minutes ago

JOBS
* macOS 26 SwiftPM (ID 155965749428)
  ✓ Set up job
  ✓ Check out repository
  ✓ Check scripts
  ✓ Show toolchain
  ✓ Lint Swift formatting
  ✓ Build
  * Test
  * Upload render fixtures
  * Upload test hang samples
  * Bundle
  * Verify plist and signature
  * Launch smoke test
  * Upload launch smoke test diagnostics
  * Install and reinstall
  * Post Check out repository
Refreshing run status every 15 seconds. Press Ctrl+C to quit.

* master CI · 50546498675
Triggered via push about 22 minutes ago

JOBS
* macOS 26 SwiftPM (ID 155965749428)
  ✓ Set up job
  ✓ Check out repository
  ✓ Check scripts
  ✓ Show toolchain
  ✓ Lint Swift formatting
  ✓ Build
  * Test
  * Upload render fixtures
  * Upload test hang samples
  * Bundle
  * Verify plist and signature
  * Launch smoke test
  * Upload launch smoke test diagnostics
  * Install and reinstall
  * Post Check out repository
Refreshing run status every 15 seconds. Press Ctrl+C to quit.

* master CI · 50546498675
Triggered via push about 22 minutes ago

JOBS
* macOS 26 SwiftPM (ID 155965749428)
  ✓ Set up job
  ✓ Check out repository
  ✓ Check scripts
  ✓ Show toolchain
  ✓ Lint Swift formatting
  ✓ Build
  * Test
  * Upload render fixtures
  * Upload test hang samples
  * Bundle
  * Verify plist and signature
  * Launch smoke test
  * Upload launch smoke test diagnostics
  * Install and reinstall
  * Post Check out repository
Refreshing run status every 15 seconds. Press Ctrl+C to quit.

* master CI · 50546498675
Triggered via push about 22 minutes ago

JOBS
* macOS 26 SwiftPM (ID 155965749428)
  ✓ Set up job
  ✓ Check out repository
  ✓ Check scripts
  ✓ Show toolchain
  ✓ Lint Swift formatting
  ✓ Build
  * Test
  * Upload render fixtures
  * Upload test hang samples
  * Bundle
  * Verify plist and signature
  * Launch smoke test
  * Upload launch smoke test diagnostics
  * Install and reinstall
  * Post Check out repository
Refreshing run status every 15 seconds. Press Ctrl+C to quit.

* master CI · 50546498675
Triggered via push about 23 minutes ago

JOBS
* macOS 26 SwiftPM (ID 155965749428)
  ✓ Set up job
  ✓ Check out repository
  ✓ Check scripts
  ✓ Show toolchain
  ✓ Lint Swift formatting
  ✓ Build
  * Test
  * Upload render fixtures
  * Upload test hang samples
  * Bundle
  * Verify plist and signature
  * Launch smoke test
  * Upload launch smoke test diagnostics
  * Install and reinstall
  * Post Check out repository
Refreshing run status every 15 seconds. Press Ctrl+C to quit.

* master CI · 50546498675
Triggered via push about 23 minutes ago

JOBS
* macOS 26 SwiftPM (ID 155965749428)
  ✓ Set up job
  ✓ Check out repository
  ✓ Check scripts
  ✓ Show toolchain
  ✓ Lint Swift formatting
  ✓ Build
  * Test
  * Upload render fixtures
  * Upload test hang samples
  * Bundle
  * Verify plist and signature
  * Launch smoke test
  * Upload launch smoke test diagnostics
  * Install and reinstall
  * Post Check out repository
Refreshing run status every 15 seconds. Press Ctrl+C to quit.

* master CI · 50546498675
Triggered via push about 23 minutes ago

JOBS
* macOS 26 SwiftPM (ID 155965749428)
  ✓ Set up job
  ✓ Check out repository
  ✓ Check scripts
  ✓ Show toolchain
  ✓ Lint Swift formatting
  ✓ Build
  * Test
  * Upload render fixtures
  * Upload test hang samples
  * Bundle
  * Verify plist and signature
  * Launch smoke test
  * Upload launch smoke test diagnostics
  * Install and reinstall
  * Post Check out repository
Refreshing run status every 15 seconds. Press Ctrl+C to quit.

* master CI · 50546498675
Triggered via push about 24 minutes ago

JOBS
* macOS 26 SwiftPM (ID 155965749428)
  ✓ Set up job
  ✓ Check out repository
  ✓ Check scripts
  ✓ Show toolchain
  ✓ Lint Swift formatting
  ✓ Build
  * Test
  * Upload render fixtures
  * Upload test hang samples
  * Bundle
  * Verify plist and signature
  * Launch smoke test
  * Upload launch smoke test diagnostics
  * Install and reinstall
  * Post Check out repository
Refreshing run status every 15 seconds. Press Ctrl+C to quit.

* master CI · 50546498675
Triggered via push about 24 minutes ago

JOBS
* macOS 26 SwiftPM (ID 155965749428)
  ✓ Set up job
  ✓ Check out repository
  ✓ Check scripts
  ✓ Show toolchain
  ✓ Lint Swift formatting
  ✓ Build
  * Test
  * Upload render fixtures
  * Upload test hang samples
  * Bundle
  * Verify plist and signature
  * Launch smoke test
  * Upload launch smoke test diagnostics
  * Install and reinstall
  * Post Check out repository
Refreshing run status every 15 seconds. Press Ctrl+C to quit.

* master CI · 50546498675
Triggered via push about 24 minutes ago

JOBS
* macOS 26 SwiftPM (ID 155965749428)
  ✓ Set up job
  ✓ Check out repository
  ✓ Check scripts
  ✓ Show toolchain
  ✓ Lint Swift formatting
  ✓ Build
  * Test
  * Upload render fixtures
  * Upload test hang samples
  * Bundle
  * Verify plist and signature
  * Launch smoke test
  * Upload launch smoke test diagnostics
  * Install and reinstall
  * Post Check out repository
Refreshing run status every 15 seconds. Press Ctrl+C to quit.

* master CI · 50546498675
Triggered via push about 24 minutes ago

JOBS
* macOS 26 SwiftPM (ID 155965749428)
  ✓ Set up job
  ✓ Check out repository
  ✓ Check scripts
  ✓ Show toolchain
  ✓ Lint Swift formatting
  ✓ Build
  * Test
  * Upload render fixtures
  * Upload test hang samples
  * Bundle
  * Verify plist and signature
  * Launch smoke test
  * Upload launch smoke test diagnostics
  * Install and reinstall
  * Post Check out repository
Refreshing run status every 15 seconds. Press Ctrl+C to quit.

* master CI · 50546498675
Triggered via push about 25 minutes ago

JOBS
* macOS 26 SwiftPM (ID 155965749428)
  ✓ Set up job
  ✓ Check out repository
  ✓ Check scripts
  ✓ Show toolchain
  ✓ Lint Swift formatting
  ✓ Build
  * Test
  * Upload render fixtures
  * Upload test hang samples
  * Bundle
  * Verify plist and signature
  * Launch smoke test
  * Upload launch smoke test diagnostics
  * Install and reinstall
  * Post Check out repository
Refreshing run status every 15 seconds. Press Ctrl+C to quit.

* master CI · 50546498675
Triggered via push about 25 minutes ago

JOBS
* macOS 26 SwiftPM (ID 155965749428)
  ✓ Set up job
  ✓ Check out repository
  ✓ Check scripts
  ✓ Show toolchain
  ✓ Lint Swift formatting
  ✓ Build
  * Test
  * Upload render fixtures
  * Upload test hang samples
  * Bundle
  * Verify plist and signature
  * Launch smoke test
  * Upload launch smoke test diagnostics
  * Install and reinstall
  * Post Check out repository
Refreshing run status every 15 seconds. Press Ctrl+C to quit.

* master CI · 50546498675
Triggered via push about 25 minutes ago

JOBS
* macOS 26 SwiftPM (ID 155965749428)
  ✓ Set up job
  ✓ Check out repository
  ✓ Check scripts
  ✓ Show toolchain
  ✓ Lint Swift formatting
  ✓ Build
  * Test
  * Upload render fixtures
  * Upload test hang samples
  * Bundle
  * Verify plist and signature
  * Launch smoke test
  * Upload launch smoke test diagnostics
  * Install and reinstall
  * Post Check out repository
Refreshing run status every 15 seconds. Press Ctrl+C to quit.

* master CI · 50546498675
Triggered via push about 25 minutes ago

JOBS
* macOS 26 SwiftPM (ID 155965749428)
  ✓ Set up job
  ✓ Check out repository
  ✓ Check scripts
  ✓ Show toolchain
  ✓ Lint Swift formatting
  ✓ Build
  ✓ Test
  * Upload render fixtures
  * Upload test hang samples
  * Bundle
  * Verify plist and signature
  * Launch smoke test
  * Upload launch smoke test diagnostics
  * Install and reinstall
  * Post Check out repository
Refreshing run status every 15 seconds. Press Ctrl+C to quit.

* master CI · 50546498675
Triggered via push about 26 minutes ago

JOBS
* macOS 26 SwiftPM (ID 155965749428)
  ✓ Set up job
  ✓ Check out repository
  ✓ Check scripts
  ✓ Show toolchain
  ✓ Lint Swift formatting
  ✓ Build
  ✓ Test
  ✓ Upload render fixtures
  - Upload test hang samples
  * Bundle
  * Verify plist and signature
  * Launch smoke test
  * Upload launch smoke test diagnostics
  * Install and reinstall
  * Post Check out repository
Refreshing run status every 15 seconds. Press Ctrl+C to quit.

* master CI · 50546498675
Triggered via push about 26 minutes ago

JOBS
* macOS 26 SwiftPM (ID 155965749428)
  ✓ Set up job
  ✓ Check out repository
  ✓ Check scripts
  ✓ Show toolchain
  ✓ Lint Swift formatting
  ✓ Build
  ✓ Test
  ✓ Upload render fixtures
  - Upload test hang samples
  * Bundle
  * Verify plist and signature
  * Launch smoke test
  * Upload launch smoke test diagnostics
  * Install and reinstall
  * Post Check out repository
Refreshing run status every 15 seconds. Press Ctrl+C to quit.

* master CI · 50546498675
Triggered via push about 26 minutes ago

JOBS
* macOS 26 SwiftPM (ID 155965749428)
  ✓ Set up job
  ✓ Check out repository
  ✓ Check scripts
  ✓ Show toolchain
  ✓ Lint Swift formatting
  ✓ Build
  ✓ Test
  ✓ Upload render fixtures
  - Upload test hang samples
  * Bundle
  * Verify plist and signature
  * Launch smoke test
  * Upload launch smoke test diagnostics
  * Install and reinstall
  * Post Check out repository
Refreshing run status every 15 seconds. Press Ctrl+C to quit.

* master CI · 50546498675
Triggered via push about 26 minutes ago

JOBS
* macOS 26 SwiftPM (ID 155965749428)
  ✓ Set up job
  ✓ Check out repository
  ✓ Check scripts
  ✓ Show toolchain
  ✓ Lint Swift formatting
  ✓ Build
  ✓ Test
  ✓ Upload render fixtures
  - Upload test hang samples
  * Bundle
  * Verify plist and signature
  * Launch smoke test
  * Upload launch smoke test diagnostics
  * Install and reinstall
  * Post Check out repository
Refreshing run status every 15 seconds. Press Ctrl+C to quit.

* master CI · 50546498675
Triggered via push about 27 minutes ago

JOBS
* macOS 26 SwiftPM (ID 155965749428)
  ✓ Set up job
  ✓ Check out repository
  ✓ Check scripts
  ✓ Show toolchain
  ✓ Lint Swift formatting
  ✓ Build
  ✓ Test
  ✓ Upload render fixtures
  - Upload test hang samples
  * Bundle
  * Verify plist and signature
  * Launch smoke test
  * Upload launch smoke test diagnostics
  * Install and reinstall
  * Post Check out repository
Refreshing run status every 15 seconds. Press Ctrl+C to quit.

* master CI · 50546498675
Triggered via push about 27 minutes ago

JOBS
* macOS 26 SwiftPM (ID 155965749428)
  ✓ Set up job
  ✓ Check out repository
  ✓ Check scripts
  ✓ Show toolchain
  ✓ Lint Swift formatting
  ✓ Build
  ✓ Test
  ✓ Upload render fixtures
  - Upload test hang samples
  * Bundle
  * Verify plist and signature
  * Launch smoke test
  * Upload launch smoke test diagnostics
  * Install and reinstall
  * Post Check out repository
Refreshing run status every 15 seconds. Press Ctrl+C to quit.

* master CI · 50546498675
Triggered via push about 27 minutes ago

JOBS
* macOS 26 SwiftPM (ID 155965749428)
  ✓ Set up job
  ✓ Check out repository
  ✓ Check scripts
  ✓ Show toolchain
  ✓ Lint Swift formatting
  ✓ Build
  ✓ Test
  ✓ Upload render fixtures
  - Upload test hang samples
  * Bundle
  * Verify plist and signature
  * Launch smoke test
  * Upload launch smoke test diagnostics
  * Install and reinstall
  * Post Check out repository
Refreshing run status every 15 seconds. Press Ctrl+C to quit.

* master CI · 50546498675
Triggered via push about 27 minutes ago

JOBS
* macOS 26 SwiftPM (ID 155965749428)
  ✓ Set up job
  ✓ Check out repository
  ✓ Check scripts
  ✓ Show toolchain
  ✓ Lint Swift formatting
  ✓ Build
  ✓ Test
  ✓ Upload render fixtures
  - Upload test hang samples
  * Bundle
  * Verify plist and signature
  * Launch smoke test
  * Upload launch smoke test diagnostics
  * Install and reinstall
  * Post Check out repository
Refreshing run status every 15 seconds. Press Ctrl+C to quit.

* master CI · 50546498675
Triggered via push about 28 minutes ago

JOBS
* macOS 26 SwiftPM (ID 155965749428)
  ✓ Set up job
  ✓ Check out repository
  ✓ Check scripts
  ✓ Show toolchain
  ✓ Lint Swift formatting
  ✓ Build
  ✓ Test
  ✓ Upload render fixtures
  - Upload test hang samples
  * Bundle
  * Verify plist and signature
  * Launch smoke test
  * Upload launch smoke test diagnostics
  * Install and reinstall
  * Post Check out repository
Refreshing run status every 15 seconds. Press Ctrl+C to quit.

* master CI · 50546498675
Triggered via push about 28 minutes ago

JOBS
* macOS 26 SwiftPM (ID 155965749428)
  ✓ Set up job
  ✓ Check out repository
  ✓ Check scripts
  ✓ Show toolchain
  ✓ Lint Swift formatting
  ✓ Build
  ✓ Test
  ✓ Upload render fixtures
  - Upload test hang samples
  * Bundle
  * Verify plist and signature
  * Launch smoke test
  * Upload launch smoke test diagnostics
  * Install and reinstall
  * Post Check out repository
Refreshing run status every 15 seconds. Press Ctrl+C to quit.

* master CI · 50546498675
Triggered via push about 28 minutes ago

JOBS
* macOS 26 SwiftPM (ID 155965749428)
  ✓ Set up job
  ✓ Check out repository
  ✓ Check scripts
  ✓ Show toolchain
  ✓ Lint Swift formatting
  ✓ Build
  ✓ Test
  ✓ Upload render fixtures
  - Upload test hang samples
  * Bundle
  * Verify plist and signature
  * Launch smoke test
  * Upload launch smoke test diagnostics
  * Install and reinstall
  * Post Check out repository
Refreshing run status every 15 seconds. Press Ctrl+C to quit.

* master CI · 50546498675
Triggered via push about 29 minutes ago

JOBS
* macOS 26 SwiftPM (ID 155965749428)
  ✓ Set up job
  ✓ Check out repository
  ✓ Check scripts
  ✓ Show toolchain
  ✓ Lint Swift formatting
  ✓ Build
  ✓ Test
  ✓ Upload render fixtures
  - Upload test hang samples
  * Bundle
  * Verify plist and signature
  * Launch smoke test
  * Upload launch smoke test diagnostics
  * Install and reinstall
  * Post Check out repository
Refreshing run status every 15 seconds. Press Ctrl+C to quit.

* master CI · 50546498675
Triggered via push about 29 minutes ago

JOBS
* macOS 26 SwiftPM (ID 155965749428)
  ✓ Set up job
  ✓ Check out repository
  ✓ Check scripts
  ✓ Show toolchain
  ✓ Lint Swift formatting
  ✓ Build
  ✓ Test
  ✓ Upload render fixtures
  - Upload test hang samples
  * Bundle
  * Verify plist and signature
  * Launch smoke test
  * Upload launch smoke test diagnostics
  * Install and reinstall
  * Post Check out repository
Refreshing run status every 15 seconds. Press Ctrl+C to quit.

* master CI · 50546498675
Triggered via push about 29 minutes ago

JOBS
* macOS 26 SwiftPM (ID 155965749428)
  ✓ Set up job
  ✓ Check out repository
  ✓ Check scripts
  ✓ Show toolchain
  ✓ Lint Swift formatting
  ✓ Build
  ✓ Test
  ✓ Upload render fixtures
  - Upload test hang samples
  * Bundle
  * Verify plist and signature
  * Launch smoke test
  * Upload launch smoke test diagnostics
  * Install and reinstall
  * Post Check out repository
Refreshing run status every 15 seconds. Press Ctrl+C to quit.

* master CI · 50546498675
Triggered via push about 29 minutes ago

JOBS
* macOS 26 SwiftPM (ID 155965749428)
  ✓ Set up job
  ✓ Check out repository
  ✓ Check scripts
  ✓ Show toolchain
  ✓ Lint Swift formatting
  ✓ Build
  ✓ Test
  ✓ Upload render fixtures
  - Upload test hang samples
  * Bundle
  * Verify plist and signature
  * Launch smoke test
  * Upload launch smoke test diagnostics
  * Install and reinstall
  * Post Check out repository
Refreshing run status every 15 seconds. Press Ctrl+C to quit.

* master CI · 50546498675
Triggered via push about 30 minutes ago

JOBS
* macOS 26 SwiftPM (ID 155965749428)
  ✓ Set up job
  ✓ Check out repository
  ✓ Check scripts
  ✓ Show toolchain
  ✓ Lint Swift formatting
  ✓ Build
  ✓ Test
  ✓ Upload render fixtures
  - Upload test hang samples
  * Bundle
  * Verify plist and signature
  * Launch smoke test
  * Upload launch smoke test diagnostics
  * Install and reinstall
  * Post Check out repository
Refreshing run status every 15 seconds. Press Ctrl+C to quit.

* master CI · 50546498675
Triggered via push about 30 minutes ago

JOBS
* macOS 26 SwiftPM (ID 155965749428)
  ✓ Set up job
  ✓ Check out repository
  ✓ Check scripts
  ✓ Show toolchain
  ✓ Lint Swift formatting
  ✓ Build
  ✓ Test
  ✓ Upload render fixtures
  - Upload test hang samples
  * Bundle
  * Verify plist and signature
  * Launch smoke test
  * Upload launch smoke test diagnostics
  * Install and reinstall
  * Post Check out repository
Refreshing run status every 15 seconds. Press Ctrl+C to quit.

* master CI · 50546498675
Triggered via push about 30 minutes ago

JOBS
* macOS 26 SwiftPM (ID 155965749428)
  ✓ Set up job
  ✓ Check out repository
  ✓ Check scripts
  ✓ Show toolchain
  ✓ Lint Swift formatting
  ✓ Build
  ✓ Test
  ✓ Upload render fixtures
  - Upload test hang samples
  * Bundle
  * Verify plist and signature
  * Launch smoke test
  * Upload launch smoke test diagnostics
  * Install and reinstall
  * Post Check out repository
Refreshing run status every 15 seconds. Press Ctrl+C to quit.

* master CI · 50546498675
Triggered via push about 30 minutes ago

JOBS
* macOS 26 SwiftPM (ID 155965749428)
  ✓ Set up job
  ✓ Check out repository
  ✓ Check scripts
  ✓ Show toolchain
  ✓ Lint Swift formatting
  ✓ Build
  ✓ Test
  ✓ Upload render fixtures
  - Upload test hang samples
  * Bundle
  * Verify plist and signature
  * Launch smoke test
  * Upload launch smoke test diagnostics
  * Install and reinstall
  * Post Check out repository
Refreshing run status every 15 seconds. Press Ctrl+C to quit.

* master CI · 50546498675
Triggered via push about 31 minutes ago

JOBS
* macOS 26 SwiftPM (ID 155965749428)
  ✓ Set up job
  ✓ Check out repository
  ✓ Check scripts
  ✓ Show toolchain
  ✓ Lint Swift formatting
  ✓ Build
  ✓ Test
  ✓ Upload render fixtures
  - Upload test hang samples
  * Bundle
  * Verify plist and signature
  * Launch smoke test
  * Upload launch smoke test diagnostics
  * Install and reinstall
  * Post Check out repository
Refreshing run status every 15 seconds. Press Ctrl+C to quit.

* master CI · 50546498675
Triggered via push about 31 minutes ago

JOBS
* macOS 26 SwiftPM (ID 155965749428)
  ✓ Set up job
  ✓ Check out repository
  ✓ Check scripts
  ✓ Show toolchain
  ✓ Lint Swift formatting
  ✓ Build
  ✓ Test
  ✓ Upload render fixtures
  - Upload test hang samples
  * Bundle
  * Verify plist and signature
  * Launch smoke test
  * Upload launch smoke test diagnostics
  * Install and reinstall
  * Post Check out repository
Refreshing run status every 15 seconds. Press Ctrl+C to quit.

* master CI · 50546498675
Triggered via push about 31 minutes ago

JOBS
* macOS 26 SwiftPM (ID 155965749428)
  ✓ Set up job
  ✓ Check out repository
  ✓ Check scripts
  ✓ Show toolchain
  ✓ Lint Swift formatting
  ✓ Build
  ✓ Test
  ✓ Upload render fixtures
  - Upload test hang samples
  * Bundle
  * Verify plist and signature
  * Launch smoke test
  * Upload launch smoke test diagnostics
  * Install and reinstall
  * Post Check out repository
Refreshing run status every 15 seconds. Press Ctrl+C to quit.

* master CI · 50546498675
Triggered via push about 31 minutes ago

JOBS
* macOS 26 SwiftPM (ID 155965749428)
  ✓ Set up job
  ✓ Check out repository
  ✓ Check scripts
  ✓ Show toolchain
  ✓ Lint Swift formatting
  ✓ Build
  ✓ Test
  ✓ Upload render fixtures
  - Upload test hang samples
  * Bundle
  * Verify plist and signature
  * Launch smoke test
  * Upload launch smoke test diagnostics
  * Install and reinstall
  * Post Check out repository
Refreshing run status every 15 seconds. Press Ctrl+C to quit.

* master CI · 50546498675
Triggered via push about 32 minutes ago

JOBS
* macOS 26 SwiftPM (ID 155965749428)
  ✓ Set up job
  ✓ Check out repository
  ✓ Check scripts
  ✓ Show toolchain
  ✓ Lint Swift formatting
  ✓ Build
  ✓ Test
  ✓ Upload render fixtures
  - Upload test hang samples
  * Bundle
  * Verify plist and signature
  * Launch smoke test
  * Upload launch smoke test diagnostics
  * Install and reinstall
  * Post Check out repository
Refreshing run status every 15 seconds. Press Ctrl+C to quit.

* master CI · 50546498675
Triggered via push about 32 minutes ago

JOBS
* macOS 26 SwiftPM (ID 155965749428)
  ✓ Set up job
  ✓ Check out repository
  ✓ Check scripts
  ✓ Show toolchain
  ✓ Lint Swift formatting
  ✓ Build
  ✓ Test
  ✓ Upload render fixtures
  - Upload test hang samples
  * Bundle
  * Verify plist and signature
  * Launch smoke test
  * Upload launch smoke test diagnostics
  * Install and reinstall
  * Post Check out repository
Refreshing run status every 15 seconds. Press Ctrl+C to quit.

* master CI · 50546498675
Triggered via push about 32 minutes ago

JOBS
* macOS 26 SwiftPM (ID 155965749428)
  ✓ Set up job
  ✓ Check out repository
  ✓ Check scripts
  ✓ Show toolchain
  ✓ Lint Swift formatting
  ✓ Build
  ✓ Test
  ✓ Upload render fixtures
  - Upload test hang samples
  ✓ Bundle
  ✓ Verify plist and signature
  ✓ Launch smoke test
  - Upload launch smoke test diagnostics
  * Install and reinstall
  * Post Check out repository
Refreshing run status every 15 seconds. Press Ctrl+C to quit.

* master CI · 50546498675
Triggered via push about 32 minutes ago

JOBS
* macOS 26 SwiftPM (ID 155965749428)
  ✓ Set up job
  ✓ Check out repository
  ✓ Check scripts
  ✓ Show toolchain
  ✓ Lint Swift formatting
  ✓ Build
  ✓ Test
  ✓ Upload render fixtures
  - Upload test hang samples
  ✓ Bundle
  ✓ Verify plist and signature
  ✓ Launch smoke test
  - Upload launch smoke test diagnostics
  * Install and reinstall
  * Post Check out repository
Refreshing run status every 15 seconds. Press Ctrl+C to quit.

* master CI · 50546498675
Triggered via push about 33 minutes ago

JOBS
* macOS 26 SwiftPM (ID 155965749428)
  ✓ Set up job
  ✓ Check out repository
  ✓ Check scripts
  ✓ Show toolchain
  ✓ Lint Swift formatting
  ✓ Build
  ✓ Test
  ✓ Upload render fixtures
  - Upload test hang samples
  ✓ Bundle
  ✓ Verify plist and signature
  ✓ Launch smoke test
  - Upload launch smoke test diagnostics
  * Install and reinstall
  * Post Check out repository
✓ master CI · 50546498675
Triggered via push about 33 minutes ago

JOBS
✓ macOS 26 SwiftPM in 33m18s (ID 155965749428)
  ✓ Set up job
  ✓ Check out repository
  ✓ Check scripts
  ✓ Show toolchain
  ✓ Lint Swift formatting
  ✓ Build
  ✓ Test
  ✓ Upload render fixtures
  - Upload test hang samples
  ✓ Bundle
  ✓ Verify plist and signature
  ✓ Launch smoke test
  - Upload launch smoke test diagnostics
  ✓ Install and reinstall
  ✓ Post Check out repository
  ✓ Complete job

ANNOTATIONS
! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/upload-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
macOS 26 SwiftPM: .github#2

- Due to capacity constraints, jobs targeting macOS arm64 runners may experience longer queue times.
macOS 26 SwiftPM: .github#1


