# Chat History - ace-run (bob-cli-t1.11.1.4--mon-0)

- **TIMESTAMP:** 2026-12-02 17:34:29 EST
- **MODEL:** codex/gpt-6-luna
- **AGENT:** bob-cli-t1.11.1.4--mon-0

## Prompt

sase monitor start --command 'set +e\nmac_repo=/home/bryan/.local/state/sase/workspaces/bobs-org/bob-cli/bob-cli_20/sase/repos/linked/bob-mac-capture\ncli_repo=/home/bryan/.local/state/sase/workspaces/bobs-org/bob-cli/bob-cli_20\ngh run watch 46983980697 --repo bobs-org/bob-mac-capture --exit-status\nci_status=$?\ngh run view 46983980697 --repo bobs-org/bob-mac-capture --json url,headSha,conclusion,status\nci_view_status=$?\ncd "$cli_repo"\njust check\ncli_check_status=$?\nscratch="$(ssh mac "mktemp -d /tmp/bob-mac-capture-t1.11.1.4.XXXXXX")"\nscratch_status=$?\nif [ "$scratch_status" -eq 0 ] && [ -n "$scratch" ]; then\n  rsync -a --delete --exclude=.build --exclude=.git "$mac_repo/" "mac:$scratch/"\n  sync_status=$?\n  if [ "$sync_status" -eq 0 ]; then ssh mac "cd $scratch && ./Scripts/bundle.sh && just typecheck-tests"; typecheck_status=$?; else typecheck_status=$sync_status; fi\n  ssh mac "rm -rf $scratch"\n  cleanup_status=$?\nelse\n  sync_status=1\n  typecheck_status=1\n  cleanup_status=0\nfi\nprintf \'CI=%s CI_VIEW=%s CLI_CHECK=%s SCRATCH_SETUP=%s RSYNC=%s MAC_TYPECHECK=%s SCRATCH_CLEANUP=%s\\n\' "$ci_status" "$ci_view_status" "$cli_check_status" "$scratch_status" "$sync_status" "$typecheck_status" "$cleanup_status"\nif [ "$ci_status" -ne 0 ] || [ "$cli_check_status" -ne 0 ] || [ "$typecheck_status" -ne 0 ] || [ "$cleanup_status" -ne 0 ]; then exit 1; fi' --reason 'Wait for exact-SHA Mac CI and finish bob-cli phase verification'

## Response

sase tool run 397e9eb35732dde3f4692b4e8032ce95
Run CI (46983980697) has already completed with 'failure'
{"conclusion":"failure","headSha":"45bbf5325a5eb7c8387717f6e132009f9ee2d517","status":"completed","url":"https://github.com/bobs-org/bob-mac-capture/actions/runs/46983980697"}

✅  CHECK
────────────────────────────────────────────────
cargo fmt --all -- --check
Error writing files: failed to resolve mod `vault_cache`: file for module found at both "/home/bryan/.local/state/sase/workspaces/bobs-org/bob-cli/bob-cli_20/src/native/vault_cache.rs" and "/home/bryan/.local/state/sase/workspaces/bobs-org/bob-cli/bob-cli_20/src/native/vault_cache/mod.rs"
error: recipe `check` failed on line 82 with exit code 1
Building for production...
[0/6] Write sources
[3/6] Write swift-version--1AB21518FC5DEDBE.txt
[5/7] Compiling CaptureCore ActiveTaskPickerPresentation.swift
/private/tmp/bob-mac-capture-t1.11.1.4.cjK21H/Sources/CaptureCore/BobExecutableResolver.swift:4:16: warning: stored property 'fileManager' of 'Sendable'-conforming struct 'BobExecutableResolver' has non-Sendable type 'FileManager'; this is an error in the Swift 6 language mode
 2 | 
 3 | public struct BobExecutableResolver: Sendable {
 4 |     public let fileManager: FileManager
   |                `- warning: stored property 'fileManager' of 'Sendable'-conforming struct 'BobExecutableResolver' has non-Sendable type 'FileManager'; this is an error in the Swift 6 language mode
 5 |     public let homeDirectory: URL
 6 |     public let candidates: [String]

/Library/Developer/CommandLineTools/SDKs/MacOSX.sdk/System/Library/Frameworks/Foundation.framework/Headers/NSFileManager.h:96:12: note: class 'FileManager' does not conform to the 'Sendable' protocol
 94 | extern NSNotificationName const NSUbiquityIdentityDidChangeNotification API_AVAILABLE(macos(10.8), ios(6.0), watchos(2.0), tvos(9.0));
 95 | 
 96 | @interface NSFileManager : NSObject
    |            `- note: class 'FileManager' does not conform to the 'Sendable' protocol
 97 | 
 98 | /* Returns the default singleton instance.

/private/tmp/bob-mac-capture-t1.11.1.4.cjK21H/Sources/CaptureCore/CanceledDraftStashStore.swift:46:17: warning: stored property 'fileManager' of 'Sendable'-conforming struct 'FileCanceledDraftStashStore' has non-Sendable type 'FileManager'; this is an error in the Swift 6 language mode
 44 | 
 45 |     private let fileURL: URL
 46 |     private let fileManager: FileManager
    |                 `- warning: stored property 'fileManager' of 'Sendable'-conforming struct 'FileCanceledDraftStashStore' has non-Sendable type 'FileManager'; this is an error in the Swift 6 language mode
 47 |     private let onError: @Sendable (String) -> Void
 48 | 

/Library/Developer/CommandLineTools/SDKs/MacOSX.sdk/System/Library/Frameworks/Foundation.framework/Headers/NSFileManager.h:96:12: note: class 'FileManager' does not conform to the 'Sendable' protocol
 94 | extern NSNotificationName const NSUbiquityIdentityDidChangeNotification API_AVAILABLE(macos(10.8), ios(6.0), watchos(2.0), tvos(9.0));
 95 | 
 96 | @interface NSFileManager : NSObject
    |            `- note: class 'FileManager' does not conform to the 'Sendable' protocol
 97 | 
 98 | /* Returns the default singleton instance.

/private/tmp/bob-mac-capture-t1.11.1.4.cjK21H/Sources/CaptureCore/CaptureAgendaLayout.swift:332:13: warning: variable 'calendar' was never mutated; consider changing to 'let' constant
330 |             return nil
331 |         }
332 |         var calendar = calendar
    |             `- warning: variable 'calendar' was never mutated; consider changing to 'let' constant
333 |         let components = DateComponents(
334 |             year: year,

/private/tmp/bob-mac-capture-t1.11.1.4.cjK21H/Sources/CaptureCore/CaptureAliasTip.swift:498:52: warning: converting non-Sendable function value to '@Sendable () -> Date' may introduce data races
496 |     public init(
497 |         defaults: UserDefaults = .standard,
498 |         now: @escaping @Sendable () -> Date = Date.init
    |                                                    `- warning: converting non-Sendable function value to '@Sendable () -> Date' may introduce data races
499 |     ) {
500 |         self.defaults = defaults

/private/tmp/bob-mac-capture-t1.11.1.4.cjK21H/Sources/CaptureCore/CaptureMergeInPresentation.swift:64:53: warning: string interpolation produces a debug description for an optional value; did you mean to make this explicit?
 62 |         let hasEnrichedMerge = merges.contains { $0.statusName != nil }
 63 |         sourceRows = merges.map { merge in
 64 |             let stableID = "\(merge.source.path)#^\(merge.source.blockID)"
    |                                                     |            |- note: provide a default value to avoid this warning
    |                                                     |            `- note: use 'String(describing:)' to silence this warning
    |                                                     `- warning: string interpolation produces a debug description for an optional value; did you mean to make this explicit?
 65 |             if hasEnrichedMerge, merge.statusName != nil {
 66 |                 let movedText: String

/private/tmp/bob-mac-capture-t1.11.1.4.cjK21H/Sources/CaptureCore/CaptureModels.swift:11484:13: warning: no calls to throwing functions occur within 'try' expression
11482 |         let container = try decoder.singleValueContainer()
11483 |         // Explicit null has no value; treat it as absent.
11484 |         if (try? container.decodeNil()) == true {
      |             `- warning: no calls to throwing functions occur within 'try' expression
11485 |             throw DecodingError.valueNotFound(
11486 |                 CaptureThemeSuggestion.self,

/private/tmp/bob-mac-capture-t1.11.1.4.cjK21H/Sources/CaptureCore/MeetingNotesSession.swift:334:17: warning: no 'async' operations occur within 'await' expression
332 |             do {
333 |                 let result = try await process.meetingNotesFile(request)
334 |                 await self?.receiveWrite(result, session: token)
    |                 `- warning: no 'async' operations occur within 'await' expression
335 |             } catch {
336 |                 await self?.receiveWriteError(error, session: token)

/private/tmp/bob-mac-capture-t1.11.1.4.cjK21H/Sources/CaptureCore/MeetingNotesSession.swift:336:17: warning: no 'async' operations occur within 'await' expression
334 |                 await self?.receiveWrite(result, session: token)
335 |             } catch {
336 |                 await self?.receiveWriteError(error, session: token)
    |                 `- warning: no 'async' operations occur within 'await' expression
337 |             }
338 |         }

/private/tmp/bob-mac-capture-t1.11.1.4.cjK21H/Sources/CaptureCore/MeetingNotesSession.swift:375:17: warning: no 'async' operations occur within 'await' expression
373 |             do {
374 |                 let result = try await process.meetingNotesList()
375 |                 await self?.receiveList(result, session: token, list: listToken)
    |                 `- warning: no 'async' operations occur within 'await' expression
376 |             } catch {
377 |                 await self?.receiveListError(error, session: token, list: listToken)

/private/tmp/bob-mac-capture-t1.11.1.4.cjK21H/Sources/CaptureCore/MeetingNotesSession.swift:377:17: warning: no 'async' operations occur within 'await' expression
375 |                 await self?.receiveList(result, session: token, list: listToken)
376 |             } catch {
377 |                 await self?.receiveListError(error, session: token, list: listToken)
    |                 `- warning: no 'async' operations occur within 'await' expression
378 |             }
379 |         }

/private/tmp/bob-mac-capture-t1.11.1.4.cjK21H/Sources/CaptureCore/MeetingNotesSession.swift:399:17: warning: no 'async' operations occur within 'await' expression
397 |             do {
398 |                 let result = try await process.meetingNotesPreview(options)
399 |                 await self?.receivePreview(result, options: options, generation: token)
    |                 `- warning: no 'async' operations occur within 'await' expression
400 |             } catch {
401 |                 await self?.receivePreviewError(error, generation: token)

/private/tmp/bob-mac-capture-t1.11.1.4.cjK21H/Sources/CaptureCore/MeetingNotesSession.swift:401:17: warning: no 'async' operations occur within 'await' expression
399 |                 await self?.receivePreview(result, options: options, generation: token)
400 |             } catch {
401 |                 await self?.receivePreviewError(error, generation: token)
    |                 `- warning: no 'async' operations occur within 'await' expression
402 |             }
403 |         }

/private/tmp/bob-mac-capture-t1.11.1.4.cjK21H/Sources/CaptureCore/NoteGotoOpenLogStore.swift:105:17: warning: stored property 'fileManager' of 'Sendable'-conforming struct 'NoteGotoOpenLogStore' has non-Sendable type 'FileManager'; this is an error in the Swift 6 language mode
103 | 
104 |     private let fileURL: URL
105 |     private let fileManager: FileManager
    |                 `- warning: stored property 'fileManager' of 'Sendable'-conforming struct 'NoteGotoOpenLogStore' has non-Sendable type 'FileManager'; this is an error in the Swift 6 language mode
106 |     private let onError: @Sendable (String) -> Void
107 |     private let now: @Sendable () -> Date

/Library/Developer/CommandLineTools/SDKs/MacOSX.sdk/System/Library/Frameworks/Foundation.framework/Headers/NSFileManager.h:96:12: note: class 'FileManager' does not conform to the 'Sendable' protocol
 94 | extern NSNotificationName const NSUbiquityIdentityDidChangeNotification API_AVAILABLE(macos(10.8), ios(6.0), watchos(2.0), tvos(9.0));
 95 | 
 96 | @interface NSFileManager : NSObject
    |            `- note: class 'FileManager' does not conform to the 'Sendable' protocol
 97 | 
 98 | /* Returns the default singleton instance.
[6/8] Compiling RefsCore HighlightsSaveScan.swift
/private/tmp/bob-mac-capture-t1.11.1.4.cjK21H/Sources/RefsCore/RefsRename.swift:17:12: warning: no calls to throwing functions occur within 'try' expression
 15 |     public init(from decoder: Decoder) throws {
 16 |         let container = try decoder.singleValueContainer()
 17 |         if try container.decodeNil() {
    |            `- warning: no calls to throwing functions occur within 'try' expression
 18 |             self = .null
 19 |         } else if let value = try? container.decode(Bool.self) {

/private/tmp/bob-mac-capture-t1.11.1.4.cjK21H/Sources/RefsCore/RefsStores.swift:43:17: warning: stored property 'fileManager' of 'Sendable'-conforming struct 'RefsSnapshotStore' has non-Sendable type 'FileManager'; this is an error in the Swift 6 language mode
 41 | 
 42 |     private let fileURL: URL
 43 |     private let fileManager: FileManager
    |                 `- warning: stored property 'fileManager' of 'Sendable'-conforming struct 'RefsSnapshotStore' has non-Sendable type 'FileManager'; this is an error in the Swift 6 language mode
 44 |     private let onError: @Sendable (String) -> Void
 45 | 

/Library/Developer/CommandLineTools/SDKs/MacOSX.sdk/System/Library/Frameworks/Foundation.framework/Headers/NSFileManager.h:96:12: note: class 'FileManager' does not conform to the 'Sendable' protocol
 94 | extern NSNotificationName const NSUbiquityIdentityDidChangeNotification API_AVAILABLE(macos(10.8), ios(6.0), watchos(2.0), tvos(9.0));
 95 | 
 96 | @interface NSFileManager : NSObject
    |            `- note: class 'FileManager' does not conform to the 'Sendable' protocol
 97 | 
 98 | /* Returns the default singleton instance.

/private/tmp/bob-mac-capture-t1.11.1.4.cjK21H/Sources/RefsCore/RefsStores.swift:184:17: warning: stored property 'fileManager' of 'Sendable'-conforming struct 'RefsOpenLogStore' has non-Sendable type 'FileManager'; this is an error in the Swift 6 language mode
182 | 
183 |     private let fileURL: URL
184 |     private let fileManager: FileManager
    |                 `- warning: stored property 'fileManager' of 'Sendable'-conforming struct 'RefsOpenLogStore' has non-Sendable type 'FileManager'; this is an error in the Swift 6 language mode
185 |     private let onError: @Sendable (String) -> Void
186 |     private let now: @Sendable () -> Date

/Library/Developer/CommandLineTools/SDKs/MacOSX.sdk/System/Library/Frameworks/Foundation.framework/Headers/NSFileManager.h:96:12: note: class 'FileManager' does not conform to the 'Sendable' protocol
 94 | extern NSNotificationName const NSUbiquityIdentityDidChangeNotification API_AVAILABLE(macos(10.8), ios(6.0), watchos(2.0), tvos(9.0));
 95 | 
 96 | @interface NSFileManager : NSObject
    |            `- note: class 'FileManager' does not conform to the 'Sendable' protocol
 97 | 
 98 | /* Returns the default singleton instance.

/private/tmp/bob-mac-capture-t1.11.1.4.cjK21H/Sources/RefsCore/RefsStores.swift:378:17: warning: stored property 'fileManager' of 'Sendable'-conforming struct 'RefsNewMarkStore' has non-Sendable type 'FileManager'; this is an error in the Swift 6 language mode
376 | 
377 |     private let fileURL: URL
378 |     private let fileManager: FileManager
    |                 `- warning: stored property 'fileManager' of 'Sendable'-conforming struct 'RefsNewMarkStore' has non-Sendable type 'FileManager'; this is an error in the Swift 6 language mode
379 |     private let onError: @Sendable (String) -> Void
380 |     private let now: @Sendable () -> Date

/Library/Developer/CommandLineTools/SDKs/MacOSX.sdk/System/Library/Frameworks/Foundation.framework/Headers/NSFileManager.h:96:12: note: class 'FileManager' does not conform to the 'Sendable' protocol
 94 | extern NSNotificationName const NSUbiquityIdentityDidChangeNotification API_AVAILABLE(macos(10.8), ios(6.0), watchos(2.0), tvos(9.0));
 95 | 
 96 | @interface NSFileManager : NSObject
    |            `- note: class 'FileManager' does not conform to the 'Sendable' protocol
 97 | 
 98 | /* Returns the default singleton instance.
[7/9] Compiling BobMacCapture AccessibilityTrust.swift
/private/tmp/bob-mac-capture-t1.11.1.4.cjK21H/Sources/BobMacCapture/CaptureAgendaStore.swift:85:70: warning: converting non-Sendable function value to '@Sendable () -> String' may introduce data races
 83 |         processClient: BobProcessClient? = nil,
 84 |         vaultRootPath: String = "",
 85 |         today: @Sendable @escaping () -> String = CaptureAgendaStore.localToday,
    |                                                                      `- warning: converting non-Sendable function value to '@Sendable () -> String' may introduce data races
 86 |         now: @Sendable @escaping () -> Date = { Date() },
 87 |         workspaceCenter: NotificationCenter? = nil,

/private/tmp/bob-mac-capture-t1.11.1.4.cjK21H/Sources/BobMacCapture/WalkAttentionStore.swift:70:70: warning: converting non-Sendable function value to '@Sendable () -> String' may introduce data races
 68 |         processClient: BobProcessClient? = nil,
 69 |         vaultRootPath: String = "",
 70 |         today: @Sendable @escaping () -> String = CaptureAgendaStore.localToday,
    |                                                                      `- warning: converting non-Sendable function value to '@Sendable () -> String' may introduce data races
 71 |         now: @Sendable @escaping () -> Date = { Date() },
 72 |         debounceInterval: @Sendable @escaping (Bool) -> TimeInterval = {

/private/tmp/bob-mac-capture-t1.11.1.4.cjK21H/Sources/BobMacCapture/AppDelegate.swift:414:55: warning: use '#selector' instead of explicitly constructing a 'Selector'
 412 |         menu.addItem(redo)
 413 |         menu.addItem(.separator())
 414 |         menu.addItem(NSMenuItem(title: "Cut", action: Selector(("cut:")), keyEquivalent: "x"))
     |                                                       `- warning: use '#selector' instead of explicitly constructing a 'Selector'
 415 |         menu.addItem(NSMenuItem(title: "Copy", action: Selector(("copy:")), keyEquivalent: "c"))
 416 |         menu.addItem(

/private/tmp/bob-mac-capture-t1.11.1.4.cjK21H/Sources/BobMacCapture/AppDelegate.swift:415:56: warning: use '#selector' instead of explicitly constructing a 'Selector'
 413 |         menu.addItem(.separator())
 414 |         menu.addItem(NSMenuItem(title: "Cut", action: Selector(("cut:")), keyEquivalent: "x"))
 415 |         menu.addItem(NSMenuItem(title: "Copy", action: Selector(("copy:")), keyEquivalent: "c"))
     |                                                        `- warning: use '#selector' instead of explicitly constructing a 'Selector'
 416 |         menu.addItem(
 417 |             NSMenuItem(

/private/tmp/bob-mac-capture-t1.11.1.4.cjK21H/Sources/BobMacCapture/AppDelegate.swift:424:53: warning: use '#selector' instead of explicitly constructing a 'Selector'
 422 |         )
 423 |         menu.addItem(
 424 |             NSMenuItem(title: "Select All", action: Selector(("selectAll:")), keyEquivalent: "a"))
     |                                                     `- warning: use '#selector' instead of explicitly constructing a 'Selector'
 425 |         return menu
 426 |     }

/private/tmp/bob-mac-capture-t1.11.1.4.cjK21H/Sources/BobMacCapture/SnoozeNoticeCoordinator.swift:142:44: warning: main actor-isolated static property 'defaultSettleDelaySeconds' can not be referenced from a nonisolated context; this is an error in the Swift 6 language mode
  61 |     }
  62 | 
  63 |     static let defaultSettleDelaySeconds: TimeInterval = 1.5
     |                `- note: static property declared here
  64 |     static let defaultRetryIntervalSeconds: TimeInterval = 30
  65 | 
     :
 140 |         agendaSnapshot: (() -> SnoozeAgendaSnapshot?)? = nil,
 141 |         requestAgendaRefresh: (() -> Void)? = nil,
 142 |         settleDelaySeconds: TimeInterval = defaultSettleDelaySeconds,
     |                                            `- warning: main actor-isolated static property 'defaultSettleDelaySeconds' can not be referenced from a nonisolated context; this is an error in the Swift 6 language mode
 143 |         retryIntervalSeconds: TimeInterval = defaultRetryIntervalSeconds
 144 |     ) {

/private/tmp/bob-mac-capture-t1.11.1.4.cjK21H/Sources/BobMacCapture/SnoozeNoticeCoordinator.swift:143:46: warning: main actor-isolated static property 'defaultRetryIntervalSeconds' can not be referenced from a nonisolated context; this is an error in the Swift 6 language mode
  62 | 
  63 |     static let defaultSettleDelaySeconds: TimeInterval = 1.5
  64 |     static let defaultRetryIntervalSeconds: TimeInterval = 30
     |                `- note: static property declared here
  65 | 
  66 |     var onPresent: (SnoozeWakeNoticeBatch, SnoozeWakeNoticePresentation) -> Void = { _, _ in }
     :
 141 |         requestAgendaRefresh: (() -> Void)? = nil,
 142 |         settleDelaySeconds: TimeInterval = defaultSettleDelaySeconds,
 143 |         retryIntervalSeconds: TimeInterval = defaultRetryIntervalSeconds
     |                                              `- warning: main actor-isolated static property 'defaultRetryIntervalSeconds' can not be referenced from a nonisolated context; this is an error in the Swift 6 language mode
 144 |     ) {
 145 |         self.claim = claim

/private/tmp/bob-mac-capture-t1.11.1.4.cjK21H/Sources/BobMacCapture/AppDelegate.swift:954:58: warning: main actor-isolated static property 'refsHighlightsAppPathKey' can not be referenced from a nonisolated context; this is an error in the Swift 6 language mode
 952 |     /// off MainActor state.
 953 |     nonisolated static func storedHighlightsAppPath() -> String {
 954 |         UserDefaults.standard.string(forKey: AppSettings.refsHighlightsAppPathKey) ?? ""
     |                                                          `- warning: main actor-isolated static property 'refsHighlightsAppPathKey' can not be referenced from a nonisolated context; this is an error in the Swift 6 language mode
 955 |     }
 956 | 

/private/tmp/bob-mac-capture-t1.11.1.4.cjK21H/Sources/BobMacCapture/AppSettings.swift:10:16: note: static property declared here
  8 |     /// Defaults key for the Highlights override path, shared with the
  9 |     /// Sendable locator read in AppDelegate.
 10 |     static let refsHighlightsAppPathKey = "refsHighlightsAppPath"
    |                `- note: static property declared here
 11 | 
 12 |     @Published var bobExecutableOverride: String {

/private/tmp/bob-mac-capture-t1.11.1.4.cjK21H/Sources/BobMacCapture/AppDelegate.swift:1034:62: warning: converting non-Sendable function value to '@Sendable () -> String' may introduce data races
1032 |             library: library,
1033 |             opener: WorkspaceRefsOpener(),
1034 |             highlights: HighlightsLocator(overridePath: Self.storedHighlightsAppPath),
     |                                                              `- warning: converting non-Sendable function value to '@Sendable () -> String' may introduce data races
1035 |             tabs: tabsSession,
1036 |             isAdHocSigned: { signingState == .adHoc }

/private/tmp/bob-mac-capture-t1.11.1.4.cjK21H/Sources/BobMacCapture/AppDelegate.swift:1364:26: warning: use '#selector' instead of explicitly constructing a 'Selector'
1362 |             return
1363 |         }
1364 |         NSApp.sendAction(Selector(("paste:")), to: nil, from: sender)
     |                          `- warning: use '#selector' instead of explicitly constructing a 'Selector'
1365 |     }
1366 | 

/private/tmp/bob-mac-capture-t1.11.1.4.cjK21H/Sources/BobMacCapture/AppSettings.swift:352:52: warning: main actor-isolated static property 'refsHighlightsAppPathKey' can not be referenced from a nonisolated context; this is an error in the Swift 6 language mode
  8 |     /// Defaults key for the Highlights override path, shared with the
  9 |     /// Sendable locator read in AppDelegate.
 10 |     static let refsHighlightsAppPathKey = "refsHighlightsAppPath"
    |                `- note: static property declared here
 11 | 
 12 |     @Published var bobExecutableOverride: String {
    :
350 |     static let refsHighlightsLinkKey = "refsHighlightsLinkKey"
351 |     static let refsHighlightsTaskKey = "refsHighlightsTaskKey"
352 |     static let refsHighlightsAppPath = AppSettings.refsHighlightsAppPathKey
    |                                                    `- warning: main actor-isolated static property 'refsHighlightsAppPathKey' can not be referenced from a nonisolated context; this is an error in the Swift 6 language mode
353 |     static let canceledDraftStashCapacity = "canceledDraftStashCapacity"
354 |     static let refsInspectorNotesPageSize = "refsInspectorNotesPageSize"

/private/tmp/bob-mac-capture-t1.11.1.4.cjK21H/Sources/BobMacCapture/CaptureAgendaDayRibbonView.swift:236:17: warning: variable 'path' was never mutated; consider changing to 'let' constant
234 |             // Off-clock beads keep a dashed outline, preserving the
235 |             // distinction even while running (pink then).
236 |             var path = Path(roundedRect: rect, cornerRadius: 3)
    |                 `- warning: variable 'path' was never mutated; consider changing to 'let' constant
237 |             let color: Color = isRunning ? .pink : PomodoroHomeColor.color(
238 |                 for: session.hue,

/private/tmp/bob-mac-capture-t1.11.1.4.cjK21H/Sources/BobMacCapture/CaptureAgendaDayRibbonView.swift:250:17: warning: variable 'path' was never mutated; consider changing to 'let' constant
248 |                 ? .pink
249 |                 : PomodoroHomeColor.color(for: session.hue, scheme: colorScheme)
250 |             var path = Path(roundedRect: rect, cornerRadius: 3)
    |                 `- warning: variable 'path' was never mutated; consider changing to 'let' constant
251 |             context.fill(path, with: .color(color.opacity(colorContrast == .increased ? 1 : 0.85)))
252 |         }

/private/tmp/bob-mac-capture-t1.11.1.4.cjK21H/Sources/BobMacCapture/CaptureAgendaStore.swift:384:25: warning: reference to captured var 'self' in concurrently-executing code; this is an error in the Swift 6 language mode [#SendableClosureCaptures]
382 |                 Task { [weak self] in
383 |                     await MainActor.run {
384 |                         self?.refresh(reason: .wake)
    |                         `- warning: reference to captured var 'self' in concurrently-executing code; this is an error in the Swift 6 language mode [#SendableClosureCaptures]
385 |                     }
386 |                 }

/private/tmp/bob-mac-capture-t1.11.1.4.cjK21H/Sources/BobMacCapture/CaptureAgendaStore.swift:397:25: warning: reference to captured var 'self' in concurrently-executing code; this is an error in the Swift 6 language mode [#SendableClosureCaptures]
395 |                 Task { [weak self] in
396 |                     await MainActor.run {
397 |                         self?.refresh(reason: .unlock)
    |                         `- warning: reference to captured var 'self' in concurrently-executing code; this is an error in the Swift 6 language mode [#SendableClosureCaptures]
398 |                     }
399 |                 }

/private/tmp/bob-mac-capture-t1.11.1.4.cjK21H/Sources/BobMacCapture/CaptureAgendaStore.swift:410:25: warning: reference to captured var 'self' in concurrently-executing code; this is an error in the Swift 6 language mode [#SendableClosureCaptures]
408 |                 Task { [weak self] in
409 |                     await MainActor.run {
410 |                         self?.refresh(reason: .dayChanged)
    |                         `- warning: reference to captured var 'self' in concurrently-executing code; this is an error in the Swift 6 language mode [#SendableClosureCaptures]
411 |                     }
412 |                 }

/private/tmp/bob-mac-capture-t1.11.1.4.cjK21H/Sources/BobMacCapture/CaptureAgendaStore.swift:423:25: warning: reference to captured var 'self' in concurrently-executing code; this is an error in the Swift 6 language mode [#SendableClosureCaptures]
421 |                 Task { [weak self] in
422 |                     await MainActor.run {
423 |                         self?.refresh(reason: .clockChanged)
    |                         `- warning: reference to captured var 'self' in concurrently-executing code; this is an error in the Swift 6 language mode [#SendableClosureCaptures]
424 |                     }
425 |                 }

/private/tmp/bob-mac-capture-t1.11.1.4.cjK21H/Sources/BobMacCapture/CaptureAgendaView.swift:2002:29: warning: '+' was deprecated in macOS 26.0: Use string interpolation on `Text` instead: `Text("Hello \(name)")` [#DeprecatedDeclaration]
2000 |         for segment in parsed.segments {
2001 |             let slice = String(chars[segment.range])
2002 |             result = result + styledSlice(slice, kind: segment.kind, color: color)
     |                             `- warning: '+' was deprecated in macOS 26.0: Use string interpolation on `Text` instead: `Text("Hello \(name)")` [#DeprecatedDeclaration]
2003 |         }
2004 |         return result.font(base).foregroundStyle(color)

/private/tmp/bob-mac-capture-t1.11.1.4.cjK21H/Sources/BobMacCapture/CaptureMoveChoiceView.swift:373:13: warning: '+' was deprecated in macOS 26.0: Use string interpolation on `Text` instead: `Text("Hello \(name)")` [#DeprecatedDeclaration]
371 |         return Text(String(title[..<range.lowerBound]))
372 |             + Text(String(title[range])).bold().foregroundColor(.accentColor)
373 |             + Text(String(title[range.upperBound...]))
    |             `- warning: '+' was deprecated in macOS 26.0: Use string interpolation on `Text` instead: `Text("Hello \(name)")` [#DeprecatedDeclaration]
374 |     }
375 | 

/private/tmp/bob-mac-capture-t1.11.1.4.cjK21H/Sources/BobMacCapture/CaptureMoveChoiceView.swift:372:13: warning: '+' was deprecated in macOS 26.0: Use string interpolation on `Text` instead: `Text("Hello \(name)")` [#DeprecatedDeclaration]
370 |         else { return Text(title) }
371 |         return Text(String(title[..<range.lowerBound]))
372 |             + Text(String(title[range])).bold().foregroundColor(.accentColor)
    |             `- warning: '+' was deprecated in macOS 26.0: Use string interpolation on `Text` instead: `Text("Hello \(name)")` [#DeprecatedDeclaration]
373 |             + Text(String(title[range.upperBound...]))
374 |     }

/private/tmp/bob-mac-capture-t1.11.1.4.cjK21H/Sources/BobMacCapture/CapturePanelController.swift:2118:32: warning: use '#selector' instead of explicitly constructing a 'Selector'
2116 |         }
2117 | 
2118 |         textView.doCommand(by: Selector(("deleteToBeginningOfLine:")))
     |                                `- warning: use '#selector' instead of explicitly constructing a 'Selector'
2119 |         return true
2120 |     }

/private/tmp/bob-mac-capture-t1.11.1.4.cjK21H/Sources/BobMacCapture/CapturePanelController.swift:4700:42: warning: cast from '(any NSTextViewDelegate)?' to unrelated type 'CapturePickerFilterNSTextField' always fails
4698 |         }
4699 |         if let textView = firstResponder as? NSTextView,
4700 |            let field = textView.delegate as? CapturePickerFilterNSTextField,
     |                                          `- warning: cast from '(any NSTextViewDelegate)?' to unrelated type 'CapturePickerFilterNSTextField' always fails
4701 |            field.accessibilityIdentifier() == identifier
4702 |         {

/private/tmp/bob-mac-capture-t1.11.1.4.cjK21H/Sources/BobMacCapture/CapturePanelModel.swift:8887:10: error: invalid redeclaration of 'preview()'
  834 |     /// coordinator forwards values for existing actions and tests without
  835 |     /// publishing preview-only changes through the panel shell.
  836 |     let preview: CapturePreviewPresentationState
      |         `- note: 'preview' previously declared here
  837 | 
  838 |     /// Observable owner of inline completion and picker presentation. The
      :
 8885 |     }
 8886 | 
 8887 |     func preview() {
      |          `- error: invalid redeclaration of 'preview()'
 8888 |         guard !inlinePromptVisible, !isSubmitting, !isPreviewing, hasDraft else {
 8889 |             return

/private/tmp/bob-mac-capture-t1.11.1.4.cjK21H/Sources/BobMacCapture/CapturePanelModel.swift:5055:19: warning: variable 'held' was never mutated; consider changing to 'let' constant
 5053 |     /// that landed during a parse stays dropped.
 5054 |     private func resumeHeldTypeExpansionReturn(id: UInt64) {
 5055 |         guard var held = heldTypeExpansionReturn, held.id == id else {
      |                   `- warning: variable 'held' was never mutated; consider changing to 'let' constant
 5056 |             return
 5057 |         }

/private/tmp/bob-mac-capture-t1.11.1.4.cjK21H/Sources/BobMacCapture/CapturePanelModel.swift:6498:41: warning: reference to property 'currentDraftHasTemplate' in closure requires explicit use of 'self' to make capture semantics explicit; this is an error in the Swift 6 language mode
 6496 |                         requireInboxRouteChoice: true,
 6497 |                         inboxRouteCapabilityAdvertised: submitContext.inboxRouteCapabilityAdvertised,
 6498 |                         templateOrigin: currentDraftHasTemplate ? templateOrigin : nil,
      |                                         `- warning: reference to property 'currentDraftHasTemplate' in closure requires explicit use of 'self' to make capture semantics explicit; this is an error in the Swift 6 language mode
 6499 |                         expectPastWindows: expectPastWindows,
 6500 |                         expectClipSHA256: expectClipSHA256,

/private/tmp/bob-mac-capture-t1.11.1.4.cjK21H/Sources/BobMacCapture/CapturePanelModel.swift:6498:67: warning: reference to property 'templateOrigin' in closure requires explicit use of 'self' to make capture semantics explicit; this is an error in the Swift 6 language mode
 6496 |                         requireInboxRouteChoice: true,
 6497 |                         inboxRouteCapabilityAdvertised: submitContext.inboxRouteCapabilityAdvertised,
 6498 |                         templateOrigin: currentDraftHasTemplate ? templateOrigin : nil,
      |                                                                   `- warning: reference to property 'templateOrigin' in closure requires explicit use of 'self' to make capture semantics explicit; this is an error in the Swift 6 language mode
 6499 |                         expectPastWindows: expectPastWindows,
 6500 |                         expectClipSHA256: expectClipSHA256,

/private/tmp/bob-mac-capture-t1.11.1.4.cjK21H/Sources/BobMacCapture/CapturePanelModel.swift:7665:20: warning: result of call to 'armEscDiscard()' is unused [#no-usage]
 7663 |         // are staged. Default Met never arms.
 7664 |         if choice.totalCloseCount > 0, !choice.outcomes.isEscArmed {
 7665 |             choice.armEscDiscard()
      |                    `- warning: result of call to 'armEscDiscard()' is unused [#no-usage]
 7666 |             pullInChoice = choice
 7667 |             let text = choice.outcomes.escArmedText ?? "Esc again to discard closes"

/private/tmp/bob-mac-capture-t1.11.1.4.cjK21H/Sources/BobMacCapture/CapturePanelModel.swift:11576:33: error: call to main actor-isolated static method 'taskCatalogIndex(source:candidates:includesClosedTasks:)' in a synchronous nonisolated context [#ActorIsolatedCall]
11574 |                 presentPicker(
11575 |                     source: source,
11576 |                     index: Self.taskCatalogIndex(source: source, candidates: snapshot.candidates),
      |                                 `- error: call to main actor-isolated static method 'taskCatalogIndex(source:candidates:includesClosedTasks:)' in a synchronous nonisolated context [#ActorIsolatedCall]
11577 |                     candidates: snapshot.candidates,
11578 |                     warnings: snapshot.warnings,
      :
11787 |     }
11788 | 
11789 |     private static func taskCatalogIndex(
      |                         `- note: calls to static method 'taskCatalogIndex(source:candidates:includesClosedTasks:)' from outside of its actor context are implicitly asynchronous
11790 |         source: CapturePickerSource,
11791 |         candidates: [CaptureCompletionCandidate],

/private/tmp/bob-mac-capture-t1.11.1.4.cjK21H/Sources/BobMacCapture/CapturePanelModel.swift:11595:29: error: call to main actor-isolated static method 'taskCatalogIndex(source:candidates:includesClosedTasks:)' in a synchronous nonisolated context [#ActorIsolatedCall]
11593 |             presentPicker(
11594 |                 source: source,
11595 |                 index: Self.taskCatalogIndex(source: source, candidates: completion.candidates),
      |                             `- error: call to main actor-isolated static method 'taskCatalogIndex(source:candidates:includesClosedTasks:)' in a synchronous nonisolated context [#ActorIsolatedCall]
11596 |                 candidates: completion.candidates,
11597 |                 warnings: completion.warnings,
      :
11787 |     }
11788 | 
11789 |     private static func taskCatalogIndex(
      |                         `- note: calls to static method 'taskCatalogIndex(source:candidates:includesClosedTasks:)' from outside of its actor context are implicitly asynchronous
11790 |         source: CapturePickerSource,
11791 |         candidates: [CaptureCompletionCandidate],

/private/tmp/bob-mac-capture-t1.11.1.4.cjK21H/Sources/BobMacCapture/CapturePanelModel.swift:11611:25: error: call to main actor-isolated static method 'taskCatalogIndex(source:candidates:includesClosedTasks:)' in a synchronous nonisolated context [#ActorIsolatedCall]
11609 |         presentPicker(
11610 |             source: source,
11611 |             index: Self.taskCatalogIndex(source: source, candidates: completion.candidates),
      |                         `- error: call to main actor-isolated static method 'taskCatalogIndex(source:candidates:includesClosedTasks:)' in a synchronous nonisolated context [#ActorIsolatedCall]
11612 |             candidates: completion.candidates,
11613 |             warnings: completion.warnings,
      :
11787 |     }
11788 | 
11789 |     private static func taskCatalogIndex(
      |                         `- note: calls to static method 'taskCatalogIndex(source:candidates:includesClosedTasks:)' from outside of its actor context are implicitly asynchronous
11790 |         source: CapturePickerSource,
11791 |         candidates: [CaptureCompletionCandidate],

/private/tmp/bob-mac-capture-t1.11.1.4.cjK21H/Sources/BobMacCapture/CapturePanelModel.swift:12305:33: error: call to main actor-isolated static method 'dependencyPickerIndex(_:direction:)' in a synchronous nonisolated context [#ActorIsolatedCall]
12303 |                 presentPicker(
12304 |                     source: source,
12305 |                     index: Self.dependencyPickerIndex(snapshot.candidates, direction: direction),
      |                                 `- error: call to main actor-isolated static method 'dependencyPickerIndex(_:direction:)' in a synchronous nonisolated context [#ActorIsolatedCall]
12306 |                     candidates: snapshot.candidates,
12307 |                     warnings: snapshot.warnings,
      :
12368 |     }
12369 | 
12370 |     private static func dependencyPickerIndex(
      |                         `- note: calls to static method 'dependencyPickerIndex(_:direction:)' from outside of its actor context are implicitly asynchronous
12371 |         _ candidates: [CaptureCompletionCandidate],
12372 |         direction: DependencyPickerDirection

/private/tmp/bob-mac-capture-t1.11.1.4.cjK21H/Sources/BobMacCapture/CapturePanelModel.swift:12323:29: error: call to main actor-isolated static method 'dependencyPickerIndex(_:direction:)' in a synchronous nonisolated context [#ActorIsolatedCall]
12321 |             presentPicker(
12322 |                 source: source,
12323 |                 index: Self.dependencyPickerIndex(completion.candidates, direction: direction),
      |                             `- error: call to main actor-isolated static method 'dependencyPickerIndex(_:direction:)' in a synchronous nonisolated context [#ActorIsolatedCall]
12324 |                 candidates: completion.candidates,
12325 |                 warnings: completion.warnings,
      :
12368 |     }
12369 | 
12370 |     private static func dependencyPickerIndex(
      |                         `- note: calls to static method 'dependencyPickerIndex(_:direction:)' from outside of its actor context are implicitly asynchronous
12371 |         _ candidates: [CaptureCompletionCandidate],
12372 |         direction: DependencyPickerDirection

/private/tmp/bob-mac-capture-t1.11.1.4.cjK21H/Sources/BobMacCapture/CapturePanelModel.swift:12338:25: error: call to main actor-isolated static method 'dependencyPickerIndex(_:direction:)' in a synchronous nonisolated context [#ActorIsolatedCall]
12336 |         presentPicker(
12337 |             source: source,
12338 |             index: Self.dependencyPickerIndex(completion.candidates, direction: direction),
      |                         `- error: call to main actor-isolated static method 'dependencyPickerIndex(_:direction:)' in a synchronous nonisolated context [#ActorIsolatedCall]
12339 |             candidates: completion.candidates,
12340 |             warnings: completion.warnings,
      :
12368 |     }
12369 | 
12370 |     private static func dependencyPickerIndex(
      |                         `- note: calls to static method 'dependencyPickerIndex(_:direction:)' from outside of its actor context are implicitly asynchronous
12371 |         _ candidates: [CaptureCompletionCandidate],
12372 |         direction: DependencyPickerDirection

/private/tmp/bob-mac-capture-t1.11.1.4.cjK21H/Sources/BobMacCapture/CapturePanelModel.swift:12442:33: error: call to main actor-isolated static method 'dependencyPickerIndex(_:direction:)' in a synchronous nonisolated context [#ActorIsolatedCall]
12368 |     }
12369 | 
12370 |     private static func dependencyPickerIndex(
      |                         `- note: calls to static method 'dependencyPickerIndex(_:direction:)' from outside of its actor context are implicitly asynchronous
12371 |         _ candidates: [CaptureCompletionCandidate],
12372 |         direction: DependencyPickerDirection
      :
12440 |                 presentPicker(
12441 |                     source: source,
12442 |                     index: Self.dependencyPickerIndex(snapshot.candidates, direction: direction),
      |                                 `- error: call to main actor-isolated static method 'dependencyPickerIndex(_:direction:)' in a synchronous nonisolated context [#ActorIsolatedCall]
12443 |                     candidates: snapshot.candidates,
12444 |                     warnings: snapshot.warnings,

/private/tmp/bob-mac-capture-t1.11.1.4.cjK21H/Sources/BobMacCapture/CapturePanelModel.swift:12461:25: error: call to main actor-isolated static method 'dependencyPickerIndex(_:direction:)' in a synchronous nonisolated context [#ActorIsolatedCall]
12368 |     }
12369 | 
12370 |     private static func dependencyPickerIndex(
      |                         `- note: calls to static method 'dependencyPickerIndex(_:direction:)' from outside of its actor context are implicitly asynchronous
12371 |         _ candidates: [CaptureCompletionCandidate],
12372 |         direction: DependencyPickerDirection
      :
12459 |         presentPicker(
12460 |             source: source,
12461 |             index: Self.dependencyPickerIndex(completion.candidates, direction: direction),
      |                         `- error: call to main actor-isolated static method 'dependencyPickerIndex(_:direction:)' in a synchronous nonisolated context [#ActorIsolatedCall]
12462 |             candidates: completion.candidates,
12463 |             warnings: completion.warnings,

/private/tmp/bob-mac-capture-t1.11.1.4.cjK21H/Sources/BobMacCapture/CapturePanelModel.swift:12829:28: error: assigning non-escaping parameter 'index' to an '@escaping' closure
12790 |     func presentPicker(
12791 |         source: CapturePickerSource,
12792 |         index: @autoclosure @Sendable () -> CapturePickerIndex,
      |         `- note: parameter 'index' is implicitly non-escaping
12793 |         candidates: [CaptureCompletionCandidate],
12794 |         warnings: [String],
      :
12827 |         let caretAtRequest = collapsedSelectionUTF8Offset()
12828 |         let processIdentity = processClient?.identityToken
12829 |         pickerIndexBuilder = index
      |                            `- error: assigning non-escaping parameter 'index' to an '@escaping' closure
12830 |         pickerIndex = nil
12831 |         pickerPresentation = nil

/private/tmp/bob-mac-capture-t1.11.1.4.cjK21H/Sources/BobMacCapture/CapturePanelModel.swift:12912:28: error: passing non-escaping parameter 'index' to function expecting an '@escaping' closure
12790 |     func presentPicker(
12791 |         source: CapturePickerSource,
12792 |         index: @autoclosure @Sendable () -> CapturePickerIndex,
      |         `- note: parameter 'index' is implicitly non-escaping
12793 |         candidates: [CaptureCompletionCandidate],
12794 |         warnings: [String],
      :
12910 |         Task { [weak self, presentationWorker] in
12911 |             let result = await presentationWorker.preparePicker(
12912 |                 makeIndex: index,
      |                            `- error: passing non-escaping parameter 'index' to function expecting an '@escaping' closure
12913 |                 filter: query,
12914 |                 revision: workerRevision

/private/tmp/bob-mac-capture-t1.11.1.4.cjK21H/Sources/BobMacCapture/CapturePanelModel.swift:15427:29: error: call to main actor-isolated static method 'taskCatalogIndex(source:candidates:includesClosedTasks:)' in a synchronous nonisolated context [#ActorIsolatedCall]
11787 |     }
11788 | 
11789 |     private static func taskCatalogIndex(
      |                         `- note: calls to static method 'taskCatalogIndex(source:candidates:includesClosedTasks:)' from outside of its actor context are implicitly asynchronous
11790 |         source: CapturePickerSource,
11791 |         candidates: [CaptureCompletionCandidate],
      :
15425 |             presentPicker(
15426 |                 source: chip.source,
15427 |                 index: Self.taskCatalogIndex(
      |                             `- error: call to main actor-isolated static method 'taskCatalogIndex(source:candidates:includesClosedTasks:)' in a synchronous nonisolated context [#ActorIsolatedCall]
15428 |                     source: chip.source,
15429 |                     candidates: chip.candidates,

/private/tmp/bob-mac-capture-t1.11.1.4.cjK21H/Sources/BobMacCapture/CapturePanelModel.swift:15652:41: error: call to main actor-isolated static method 'dependencyPickerIndex(_:direction:)' in a synchronous nonisolated context [#ActorIsolatedCall]
12368 |     }
12369 | 
12370 |     private static func dependencyPickerIndex(
      |                         `- note: calls to static method 'dependencyPickerIndex(_:direction:)' from outside of its actor context are implicitly asynchronous
12371 |         _ candidates: [CaptureCompletionCandidate],
12372 |         direction: DependencyPickerDirection
      :
15650 |                         self.presentPicker(
15651 |                             source: chip.source,
15652 |                             index: Self.dependencyPickerIndex(snapshot.candidates, direction: direction),
      |                                         `- error: call to main actor-isolated static method 'dependencyPickerIndex(_:direction:)' in a synchronous nonisolated context [#ActorIsolatedCall]
15653 |                             candidates: snapshot.candidates,
15654 |                             warnings: snapshot.warnings,

/private/tmp/bob-mac-capture-t1.11.1.4.cjK21H/Sources/BobMacCapture/CapturePanelModel.swift:15765:29: error: call to main actor-isolated static method 'dependencyPickerIndex(_:direction:)' in a synchronous nonisolated context [#ActorIsolatedCall]
12368 |     }
12369 | 
12370 |     private static func dependencyPickerIndex(
      |                         `- note: calls to static method 'dependencyPickerIndex(_:direction:)' from outside of its actor context are implicitly asynchronous
12371 |         _ candidates: [CaptureCompletionCandidate],
12372 |         direction: DependencyPickerDirection
      :
15763 |             presentPicker(
15764 |                 source: chip.source,
15765 |                 index: Self.dependencyPickerIndex(chip.candidates, direction: direction),
      |                             `- error: call to main actor-isolated static method 'dependencyPickerIndex(_:direction:)' in a synchronous nonisolated context [#ActorIsolatedCall]
15766 |                 candidates: chip.candidates,
15767 |                 warnings: chip.warnings,

/private/tmp/bob-mac-capture-t1.11.1.4.cjK21H/Sources/BobMacCapture/CapturePanelModel.swift:18512:19: warning: variable 'current' was never mutated; consider changing to 'let' constant
18510 |         newName: String
18511 |     ) {
18512 |         guard var current = relationLabelPrompt,
      |                   `- warning: variable 'current' was never mutated; consider changing to 'let' constant
18513 |               let rename = current.rename,
18514 |               current.draftSnapshot == draftSnapshot,

/private/tmp/bob-mac-capture-t1.11.1.4.cjK21H/Sources/BobMacCapture/CapturePanelModel.swift:22961:31: warning: result of call to 'failGotoScopeSwapIfTarget()' is unused [#no-usage]
22959 |                             return
22960 |                         }
22961 |                         self?.failGotoScopeSwapIfTarget()
      |                               `- warning: result of call to 'failGotoScopeSwapIfTarget()' is unused [#no-usage]
22962 |                         self?.previewState = .failed(String(describing: error))
22963 |                     }

/private/tmp/bob-mac-capture-t1.11.1.4.cjK21H/Sources/BobMacCapture/CapturePanelModel.swift:22737:27: warning: no 'async' operations occur within 'await' expression
22735 |                         }
22736 |                     }
22737 |                     guard await self?.isCurrentAnalysis(generation) == true else {
      |                           `- warning: no 'async' operations occur within 'await' expression
22738 |                         continue
22739 |                     }

/private/tmp/bob-mac-capture-t1.11.1.4.cjK21H/Sources/BobMacCapture/CapturePanelModel.swift:22794:27: warning: no 'async' operations occur within 'await' expression
22792 |                     }
22793 | 
22794 |                     guard await self?.isCurrentAnalysis(generation) == true else {
      |                           `- warning: no 'async' operations occur within 'await' expression
22795 |                         continue
22796 |                     }

/private/tmp/bob-mac-capture-t1.11.1.4.cjK21H/Sources/BobMacCapture/CapturePanelModel.swift:22809:39: warning: no 'async' operations occur within 'await' expression
22807 |                             CaptureGrammarGate.isCompatible(parse.grammar)
22808 |                             && parse.reportsClipDirective
22809 |                         previewTask = await self?.startLivePreview(
      |                                       `- warning: no 'async' operations occur within 'await' expression
22810 |                             draft: draft,
22811 |                             previewDraft: closePending?.trimmed ?? draft,

/private/tmp/bob-mac-capture-t1.11.1.4.cjK21H/Sources/BobMacCapture/CapturePanelModel.swift:22824:31: warning: no 'async' operations occur within 'await' expression
22822 |                         await completionGate.value
22823 |                         try Task.checkCancellation()
22824 |                         guard await self?.isCurrentAnalysis(generation) == true else {
      |                               `- warning: no 'async' operations occur within 'await' expression
22825 |                             continue
22826 |                         }

/private/tmp/bob-mac-capture-t1.11.1.4.cjK21H/Sources/BobMacCapture/CapturePanelModel.swift:22834:51: warning: no 'async' operations occur within 'await' expression
22832 |                         shouldRequestCompletion = true
22833 |                     } else if let cursorUTF8Offset, requestCompletion {
22834 |                         shouldRequestCompletion = await self?.shouldRequestCompletion(
      |                                                   `- warning: no 'async' operations occur within 'await' expression
22835 |                             parse: parse,
22836 |                             cursor: cursorUTF8Offset,

/private/tmp/bob-mac-capture-t1.11.1.4.cjK21H/Sources/BobMacCapture/CapturePanelModel.swift:22858:41: warning: no 'async' operations occur within 'await' expression
22856 |                             continue
22857 |                         }
22858 |                         if let cached = await self?.cachedRouteCompletion(
      |                                         `- warning: no 'async' operations occur within 'await' expression
22859 |                             parse: parse,
22860 |                             cursor: cursorUTF8Offset,

/private/tmp/bob-mac-capture-t1.11.1.4.cjK21H/Sources/BobMacCapture/CapturePanelModel.swift:27311:19: warning: variable 'request' was never mutated; consider changing to 'let' constant
27309 |             )
27310 |         }
27311 |         guard var request = aliasTipRequest,
      |                   `- warning: variable 'request' was never mutated; consider changing to 'let' constant
27312 |             request.generation == generation,
27313 |             request.anchor.draft == draft

/private/tmp/bob-mac-capture-t1.11.1.4.cjK21H/Sources/BobMacCapture/CapturePanelModel.swift:27512:19: warning: value 'pending' was defined but never used; consider replacing with boolean test [#no-usage]
27510 |     ) {
27511 |         presentedAliasTip = nil
27512 |         guard let pending = pendingAliasTip else {
      |                   `- warning: value 'pending' was defined but never used; consider replacing with boolean test [#no-usage]
27513 |             if var request = aliasTipRequest, request.openedSurface == nil {
27514 |                 request.dropReason = reason

/private/tmp/bob-mac-capture-t1.11.1.4.cjK21H/Sources/BobMacCapture/CapturePanelView.swift:2048:27: error: cannot call value of non-function type 'CapturePreviewPresentationState'
2046 |             if model.caretGoto == nil {
2047 |                 Button("Preview") {
2048 |                     model.preview()
     |                           `- error: cannot call value of non-function type 'CapturePreviewPresentationState'
2049 |                 }
2050 |                 .help("Resolves the current clipboard/history and shows the exact destination without writing anything.")

/private/tmp/bob-mac-capture-t1.11.1.4.cjK21H/Sources/BobMacCapture/CapturePanelView.swift:3676:13: warning: '+' was deprecated in macOS 26.0: Use string interpolation on `Text` instead: `Text("Hello \(name)")` [#DeprecatedDeclaration]
3674 |         return Text(String(label[..<range.lowerBound]))
3675 |             + Text(String(label[range])).bold()
3676 |             + Text(String(label[range.upperBound...]))
     |             `- warning: '+' was deprecated in macOS 26.0: Use string interpolation on `Text` instead: `Text("Hello \(name)")` [#DeprecatedDeclaration]
3677 |     }
3678 | 

/private/tmp/bob-mac-capture-t1.11.1.4.cjK21H/Sources/BobMacCapture/CapturePanelView.swift:3675:13: warning: '+' was deprecated in macOS 26.0: Use string interpolation on `Text` instead: `Text("Hello \(name)")` [#DeprecatedDeclaration]
3673 |         }
3674 |         return Text(String(label[..<range.lowerBound]))
3675 |             + Text(String(label[range])).bold()
     |             `- warning: '+' was deprecated in macOS 26.0: Use string interpolation on `Text` instead: `Text("Hello \(name)")` [#DeprecatedDeclaration]
3676 |             + Text(String(label[range.upperBound...]))
3677 |     }

/private/tmp/bob-mac-capture-t1.11.1.4.cjK21H/Sources/BobMacCapture/CapturePanelView.swift:4584:21: warning: '+' was deprecated in macOS 26.0: Use string interpolation on `Text` instead: `Text("Hello \(name)")` [#DeprecatedDeclaration]
4582 |                     + Text("●").foregroundStyle(
4583 |                         PomodoroHomeColor.color(for: hue, scheme: colorScheme))
4584 |                     + Text(parts[1]).foregroundStyle(.secondary))
     |                     `- warning: '+' was deprecated in macOS 26.0: Use string interpolation on `Text` instead: `Text("Hello \(name)")` [#DeprecatedDeclaration]
4585 |                     .font(.caption)
4586 |                     .lineLimit(1)

/private/tmp/bob-mac-capture-t1.11.1.4.cjK21H/Sources/BobMacCapture/CapturePanelView.swift:4582:21: warning: '+' was deprecated in macOS 26.0: Use string interpolation on `Text` instead: `Text("Hello \(name)")` [#DeprecatedDeclaration]
4580 |             if parts.count == 2 {
4581 |                 (Text(parts[0]).foregroundStyle(.secondary)
4582 |                     + Text("●").foregroundStyle(
     |                     `- warning: '+' was deprecated in macOS 26.0: Use string interpolation on `Text` instead: `Text("Hello \(name)")` [#DeprecatedDeclaration]
4583 |                         PomodoroHomeColor.color(for: hue, scheme: colorScheme))
4584 |                     + Text(parts[1]).foregroundStyle(.secondary))

/private/tmp/bob-mac-capture-t1.11.1.4.cjK21H/Sources/BobMacCapture/CapturePanelView.swift:6703:25: warning: '+' was deprecated in macOS 26.0: Use string interpolation on `Text` instead: `Text("Hello \(name)")` [#DeprecatedDeclaration]
6701 |                 if start.defaultFit != nil {
6702 |                     (Text("\(start.start)-\(start.end) ")
6703 |                         + Text("(\(start.durationMinutes)m)").foregroundStyle(.teal))
     |                         `- warning: '+' was deprecated in macOS 26.0: Use string interpolation on `Text` instead: `Text("Hello \(name)")` [#DeprecatedDeclaration]
6704 |                         .font(.system(.callout, design: .monospaced))
6705 |                         .fontWeight(.semibold)

/private/tmp/bob-mac-capture-t1.11.1.4.cjK21H/Sources/BobMacCapture/CapturePickerState.swift:133:48: error: value of type 'BlockIDPickerIndex' has no member 'count'
131 |         case .taskComplete(let index): return index.count
132 |         case .wikilinkTask(let index): return index.count
133 |         case .blockID(let index): return index.count
    |                                                `- error: value of type 'BlockIDPickerIndex' has no member 'count'
134 |         case .parentTask(let index): return index.count
135 |         case .projectTaskMove(let index): return index.count

/private/tmp/bob-mac-capture-t1.11.1.4.cjK21H/Sources/BobMacCapture/CapturePickerView.swift:1290:33: warning: '+' was deprecated in macOS 26.0: Use string interpolation on `Text` instead: `Text("Hello \(name)")` [#DeprecatedDeclaration]
1288 |         if !label.isEmpty {
1289 |             if hasContent {
1290 |                 result = result + Text(" · ")
     |                                 `- warning: '+' was deprecated in macOS 26.0: Use string interpolation on `Text` instead: `Text("Hello \(name)")` [#DeprecatedDeclaration]
1291 |             }
1292 |             result = result + Text(Image(systemName: icon)) + Text(" \(label)")

/private/tmp/bob-mac-capture-t1.11.1.4.cjK21H/Sources/BobMacCapture/CapturePickerView.swift:1292:61: warning: '+' was deprecated in macOS 26.0: Use string interpolation on `Text` instead: `Text("Hello \(name)")` [#DeprecatedDeclaration]
1290 |                 result = result + Text(" · ")
1291 |             }
1292 |             result = result + Text(Image(systemName: icon)) + Text(" \(label)")
     |                                                             `- warning: '+' was deprecated in macOS 26.0: Use string interpolation on `Text` instead: `Text("Hello \(name)")` [#DeprecatedDeclaration]
1293 |             hasContent = true
1294 |         }

/private/tmp/bob-mac-capture-t1.11.1.4.cjK21H/Sources/BobMacCapture/CapturePickerView.swift:1292:29: warning: '+' was deprecated in macOS 26.0: Use string interpolation on `Text` instead: `Text("Hello \(name)")` [#DeprecatedDeclaration]
1290 |                 result = result + Text(" · ")
1291 |             }
1292 |             result = result + Text(Image(systemName: icon)) + Text(" \(label)")
     |                             `- warning: '+' was deprecated in macOS 26.0: Use string interpolation on `Text` instead: `Text("Hello \(name)")` [#DeprecatedDeclaration]
1293 |             hasContent = true
1294 |         }

/private/tmp/bob-mac-capture-t1.11.1.4.cjK21H/Sources/BobMacCapture/CapturePickerView.swift:1296:29: warning: '+' was deprecated in macOS 26.0: Use string interpolation on `Text` instead: `Text("Hello \(name)")` [#DeprecatedDeclaration]
1294 |         }
1295 |         if let section = row.detail.section, !section.isEmpty {
1296 |             result = result + Text(" › \(section)")
     |                             `- warning: '+' was deprecated in macOS 26.0: Use string interpolation on `Text` instead: `Text("Hello \(name)")` [#DeprecatedDeclaration]
1297 |             hasContent = true
1298 |         }

/private/tmp/bob-mac-capture-t1.11.1.4.cjK21H/Sources/BobMacCapture/CapturePickerView.swift:1301:33: warning: '+' was deprecated in macOS 26.0: Use string interpolation on `Text` instead: `Text("Hello \(name)")` [#DeprecatedDeclaration]
1299 |         if !row.detail.summary.isEmpty {
1300 |             if hasContent {
1301 |                 result = result + Text(" · ")
     |                                 `- warning: '+' was deprecated in macOS 26.0: Use string interpolation on `Text` instead: `Text("Hello \(name)")` [#DeprecatedDeclaration]
1302 |             }
1303 |             result = result + Text(row.detail.summary)

/private/tmp/bob-mac-capture-t1.11.1.4.cjK21H/Sources/BobMacCapture/CapturePickerView.swift:1303:29: warning: '+' was deprecated in macOS 26.0: Use string interpolation on `Text` instead: `Text("Hello \(name)")` [#DeprecatedDeclaration]
1301 |                 result = result + Text(" · ")
1302 |             }
1303 |             result = result + Text(row.detail.summary)
     |                             `- warning: '+' was deprecated in macOS 26.0: Use string interpolation on `Text` instead: `Text("Hello \(name)")` [#DeprecatedDeclaration]
1304 |         }
1305 |         return result

/private/tmp/bob-mac-capture-t1.11.1.4.cjK21H/Sources/BobMacCapture/CapturePresentationWorker.swift:206:24: error: no exact matches in call to initializer 
204 |         scopes: [IncompleteParseScope]
205 |     ) -> CapturePickerNeed? {
206 |         let allNeeds = Set(needs).union(itemNeeds.joined())
    |                        `- error: no exact matches in call to initializer 
207 |         func needs(_ need: String) -> Bool {
208 |             allNeeds.contains(need)

Swift.Set.init:2:19: note: candidate requires that '(String) -> Bool' conform to 'Sequence' (requirement specified as 'Source' : 'Sequence')
1 | generic struct Set {
2 | @inlinable public init<Source>(_ sequence: __owned Source) where Element == Source.Element, Source : Sequence}
  |                   `- note: candidate requires that '(String) -> Bool' conform to 'Sequence' (requirement specified as 'Source' : 'Sequence')
3 | 

Swift.SetAlgebra.init:2:19: note: candidate requires that '(String) -> Bool' conform to 'Sequence' (requirement specified as 'S' : 'Sequence')
1 | protocol SetAlgebra {
2 | @inlinable public init<S>(_ sequence: __owned S) where S : Sequence, Self.Element == S.Element}
  |                   `- note: candidate requires that '(String) -> Bool' conform to 'Sequence' (requirement specified as 'S' : 'Sequence')
3 | 

/private/tmp/bob-mac-capture-t1.11.1.4.cjK21H/Sources/BobMacCapture/CapturePullInChoiceView.swift:1163:19: warning: immutable value 'key' was never used; consider replacing with '_' or removing it [#no-usage]
1161 | 
1162 |     private var cancelDetailText: (text: String, faint: Bool)? {
1163 |         guard let key = offerKey, case .cancel(let reason) = verdict else {
     |                   `- warning: immutable value 'key' was never used; consider replacing with '_' or removing it [#no-usage]
1164 |             return nil
1165 |         }

/private/tmp/bob-mac-capture-t1.11.1.4.cjK21H/Sources/BobMacCapture/CapturePullInChoiceView.swift:1230:27: warning: '+' was deprecated in macOS 26.0: Use string interpolation on `Text` instead: `Text("Hello \(name)")` [#DeprecatedDeclaration]
1228 |             let chunk = Text("\(separator)\(entry.element.text)")
1229 |                 .foregroundStyle(entry.element.tint ?? .secondary)
1230 |             return result + chunk
     |                           `- warning: '+' was deprecated in macOS 26.0: Use string interpolation on `Text` instead: `Text("Hello \(name)")` [#DeprecatedDeclaration]
1231 |         }
1232 |     }

/private/tmp/bob-mac-capture-t1.11.1.4.cjK21H/Sources/BobMacCapture/CapturePullInLinkBand.swift:283:17: warning: '+' was deprecated in macOS 26.0: Use string interpolation on `Text` instead: `Text("Hello \(name)")` [#DeprecatedDeclaration]
281 |         if content.locatorIsSuggestion {
282 |             return Text("⊕ ").foregroundStyle(.tertiary) + head + delimiter
283 |                 + Text(id).italic().foregroundStyle(.tertiary)
    |                 `- warning: '+' was deprecated in macOS 26.0: Use string interpolation on `Text` instead: `Text("Hello \(name)")` [#DeprecatedDeclaration]
284 |         }
285 |         return head + delimiter

/private/tmp/bob-mac-capture-t1.11.1.4.cjK21H/Sources/BobMacCapture/CapturePullInLinkBand.swift:282:67: warning: '+' was deprecated in macOS 26.0: Use string interpolation on `Text` instead: `Text("Hello \(name)")` [#DeprecatedDeclaration]
280 |         guard let id = content.locatorID else { return head }
281 |         if content.locatorIsSuggestion {
282 |             return Text("⊕ ").foregroundStyle(.tertiary) + head + delimiter
    |                                                                 `- warning: '+' was deprecated in macOS 26.0: Use string interpolation on `Text` instead: `Text("Hello \(name)")` [#DeprecatedDeclaration]
283 |                 + Text(id).italic().foregroundStyle(.tertiary)
284 |         }

/private/tmp/bob-mac-capture-t1.11.1.4.cjK21H/Sources/BobMacCapture/CapturePullInLinkBand.swift:282:60: warning: '+' was deprecated in macOS 26.0: Use string interpolation on `Text` instead: `Text("Hello \(name)")` [#DeprecatedDeclaration]
280 |         guard let id = content.locatorID else { return head }
281 |         if content.locatorIsSuggestion {
282 |             return Text("⊕ ").foregroundStyle(.tertiary) + head + delimiter
    |                                                          `- warning: '+' was deprecated in macOS 26.0: Use string interpolation on `Text` instead: `Text("Hello \(name)")` [#DeprecatedDeclaration]
283 |                 + Text(id).italic().foregroundStyle(.tertiary)
284 |         }

/private/tmp/bob-mac-capture-t1.11.1.4.cjK21H/Sources/BobMacCapture/CapturePullInLinkBand.swift:286:13: warning: '+' was deprecated in macOS 26.0: Use string interpolation on `Text` instead: `Text("Hello \(name)")` [#DeprecatedDeclaration]
284 |         }
285 |         return head + delimiter
286 |             + Text(id).foregroundStyle(CaptureEditorPalette.color(for: .blockID))
    |             `- warning: '+' was deprecated in macOS 26.0: Use string interpolation on `Text` instead: `Text("Hello \(name)")` [#DeprecatedDeclaration]
287 |     }
288 | 

/private/tmp/bob-mac-capture-t1.11.1.4.cjK21H/Sources/BobMacCapture/CapturePullInLinkBand.swift:285:21: warning: '+' was deprecated in macOS 26.0: Use string interpolation on `Text` instead: `Text("Hello \(name)")` [#DeprecatedDeclaration]
283 |                 + Text(id).italic().foregroundStyle(.tertiary)
284 |         }
285 |         return head + delimiter
    |                     `- warning: '+' was deprecated in macOS 26.0: Use string interpolation on `Text` instead: `Text("Hello \(name)")` [#DeprecatedDeclaration]
286 |             + Text(id).foregroundStyle(CaptureEditorPalette.color(for: .blockID))
287 |     }

/private/tmp/bob-mac-capture-t1.11.1.4.cjK21H/Sources/BobMacCapture/CapturePullInLinkBand.swift:417:13: warning: '+' was deprecated in macOS 26.0: Use string interpolation on `Text` instead: `Text("Hello \(name)")` [#DeprecatedDeclaration]
415 |             .foregroundStyle(Color.accentColor)
416 |             .fontWeight(.semibold)
417 |             + Text(after)
    |             `- warning: '+' was deprecated in macOS 26.0: Use string interpolation on `Text` instead: `Text("Hello \(name)")` [#DeprecatedDeclaration]
418 |     }
419 | 

/private/tmp/bob-mac-capture-t1.11.1.4.cjK21H/Sources/BobMacCapture/CapturePullInLinkBand.swift:414:13: warning: '+' was deprecated in macOS 26.0: Use string interpolation on `Text` instead: `Text("Hello \(name)")` [#DeprecatedDeclaration]
412 |         let after = String(primary[upper..<primary.endIndex])
413 |         return Text(before)
414 |             + Text(hit)
    |             `- warning: '+' was deprecated in macOS 26.0: Use string interpolation on `Text` instead: `Text("Hello \(name)")` [#DeprecatedDeclaration]
415 |             .foregroundStyle(Color.accentColor)
416 |             .fontWeight(.semibold)

/private/tmp/bob-mac-capture-t1.11.1.4.cjK21H/Sources/BobMacCapture/CapturePullInRecallBand.swift:165:13: warning: '+' was deprecated in macOS 26.0: Use string interpolation on `Text` instead: `Text("Hello \(name)")` [#DeprecatedDeclaration]
163 |             .foregroundStyle(Color.accentColor)
164 |             .fontWeight(.semibold)
165 |             + Text(after)
    |             `- warning: '+' was deprecated in macOS 26.0: Use string interpolation on `Text` instead: `Text("Hello \(name)")` [#DeprecatedDeclaration]
166 |             .foregroundStyle(isSelected ? Color.primary : Color.secondary)
167 |     }

/private/tmp/bob-mac-capture-t1.11.1.4.cjK21H/Sources/BobMacCapture/CapturePullInRecallBand.swift:162:13: warning: '+' was deprecated in macOS 26.0: Use string interpolation on `Text` instead: `Text("Hello \(name)")` [#DeprecatedDeclaration]
160 |         return Text(before)
161 |             .foregroundStyle(isSelected ? Color.primary : Color.secondary)
162 |             + Text(hit)
    |             `- warning: '+' was deprecated in macOS 26.0: Use string interpolation on `Text` instead: `Text("Hello \(name)")` [#DeprecatedDeclaration]
163 |             .foregroundStyle(Color.accentColor)
164 |             .fontWeight(.semibold)

/private/tmp/bob-mac-capture-t1.11.1.4.cjK21H/Sources/BobMacCapture/CaptureShowRefreshWindow.swift:15:51: warning: main actor-isolated static property 'pullThrottleInterval' can not be referenced from a nonisolated context; this is an error in the Swift 6 language mode
13 | /// `RefsLibrary.pullThrottleInterval` so Capture and Refs use one constant.
14 | enum CaptureShowRefreshWindow {
15 |     static let pullThrottleInterval = RefsLibrary.pullThrottleInterval
   |                                                   `- warning: main actor-isolated static property 'pullThrottleInterval' can not be referenced from a nonisolated context; this is an error in the Swift 6 language mode
16 | 
17 |     /// Show-triggered refreshes skip when the last spawn started inside

/private/tmp/bob-mac-capture-t1.11.1.4.cjK21H/Sources/BobMacCapture/Refs/RefsLibrary.swift:172:23: note: static property declared here
 170 | 
 171 |     /// Minimum seconds between panel-open pulls on the `refs-pull` lane.
 172 |     public static let pullThrottleInterval: TimeInterval = 5
     |                       `- note: static property declared here
 173 | 
 174 |     private var fetcher: RefsFetching?

/private/tmp/bob-mac-capture-t1.11.1.4.cjK21H/Sources/BobMacCapture/CaptureTargetsRefreshGate.swift:9:42: warning: converting non-Sendable function value to '@Sendable () -> Date' may introduce data races
 7 | struct CaptureTargetsRefreshGate: Sendable {
 8 |     var lastStartedAt: Date?
 9 |     var now: @Sendable () -> Date = Date.init
   |                                          `- warning: converting non-Sendable function value to '@Sendable () -> Date' may introduce data races
10 | 
11 |     /// Returns true when the refresh should run, recording the start.

/private/tmp/bob-mac-capture-t1.11.1.4.cjK21H/Sources/BobMacCapture/CaptureTaskTypeMenuView.swift:223:25: warning: '+' was deprecated in macOS 26.0: Use string interpolation on `Text` instead: `Text("Hello \(name)")` [#DeprecatedDeclaration]
221 |             chunk = chunk.underline()
222 |         }
223 |         result = result + chunk
    |                         `- warning: '+' was deprecated in macOS 26.0: Use string interpolation on `Text` instead: `Text("Hello \(name)")` [#DeprecatedDeclaration]
224 |         index = end
225 |     }

/private/tmp/bob-mac-capture-t1.11.1.4.cjK21H/Sources/BobMacCapture/CaptureTransferFailureCardView.swift:129:17: warning: '+' was deprecated in macOS 26.0: Use string interpolation on `Text` instead: `Text("Hello \(name)")` [#DeprecatedDeclaration]
127 |             result =
128 |                 result
129 |                 + Text(String(characters[lower..<upper]))
    |                 `- warning: '+' was deprecated in macOS 26.0: Use string interpolation on `Text` instead: `Text("Hello \(name)")` [#DeprecatedDeclaration]
130 |                 .foregroundColor(formColor(segment.part))
131 |         }

/private/tmp/bob-mac-capture-t1.11.1.4.cjK21H/Sources/BobMacCapture/Refs/RefsAnnotationImages.swift:188:34: warning: main actor-isolated static property 'defaultByteLimit' can not be referenced from a nonisolated context; this is an error in the Swift 6 language mode
179 | @MainActor
180 | public final class RefsDecodedImageBudget {
181 |     public static let defaultByteLimit = RefsAnnotationImageLoader.bitmapCacheByteLimit
    |                       `- note: static property declared here
182 | 
183 |     private let byteLimit: Int
    :
186 |     public private(set) var byteCost = 0
187 | 
188 |     public init(byteLimit: Int = defaultByteLimit) {
    |                                  `- warning: main actor-isolated static property 'defaultByteLimit' can not be referenced from a nonisolated context; this is an error in the Swift 6 language mode
189 |         self.byteLimit = max(byteLimit, 1)
190 |     }

/private/tmp/bob-mac-capture-t1.11.1.4.cjK21H/Sources/BobMacCapture/Refs/RefsCopyCardView.swift:771:13: warning: '+' was deprecated in macOS 26.0: Use string interpolation on `Text` instead: `Text("Hello \(name)")` [#DeprecatedDeclaration]
 769 |             .foregroundStyle(.secondary)
 770 |             + Text("●").foregroundStyle(Color.accentColor)
 771 |             + Text(String(row.preview[range.upperBound...]))
     |             `- warning: '+' was deprecated in macOS 26.0: Use string interpolation on `Text` instead: `Text("Hello \(name)")` [#DeprecatedDeclaration]
 772 |                 .foregroundStyle(.secondary)
 773 |     }

/private/tmp/bob-mac-capture-t1.11.1.4.cjK21H/Sources/BobMacCapture/Refs/RefsCopyCardView.swift:770:13: warning: '+' was deprecated in macOS 26.0: Use string interpolation on `Text` instead: `Text("Hello \(name)")` [#DeprecatedDeclaration]
 768 |         return Text(String(row.preview[..<range.lowerBound]))
 769 |             .foregroundStyle(.secondary)
 770 |             + Text("●").foregroundStyle(Color.accentColor)
     |             `- warning: '+' was deprecated in macOS 26.0: Use string interpolation on `Text` instead: `Text("Hello \(name)")` [#DeprecatedDeclaration]
 771 |             + Text(String(row.preview[range.upperBound...]))
 772 |                 .foregroundStyle(.secondary)

/private/tmp/bob-mac-capture-t1.11.1.4.cjK21H/Sources/BobMacCapture/Refs/RefsInspectorLoader.swift:156:21: warning: converting non-Sendable function value to '@Sendable (URL) async -> RefsPDFIntrinsics' may introduce data races
154 |                 .appendingPathComponent("org.bobs.bob-mac-capture/refs")
155 |         }
156 |         self.reader = reader ?? Self.readIntrinsics
    |                     `- warning: converting non-Sendable function value to '@Sendable (URL) async -> RefsPDFIntrinsics' may introduce data races
157 |     }
158 | 

/private/tmp/bob-mac-capture-t1.11.1.4.cjK21H/Sources/BobMacCapture/Refs/RefsLibrary.swift:701:27: warning: expression of type 'Bool' is unused [#no-usage]
 699 |     private func refreshSnapshotAfterRename() async {
 700 |         while let current = snapshotTask {
 701 |             await current.value
     |                           `- warning: expression of type 'Bool' is unused [#no-usage]
 702 |         }
 703 |         watcherRefreshDirty = false

/private/tmp/bob-mac-capture-t1.11.1.4.cjK21H/Sources/BobMacCapture/Refs/RefsLibrary.swift:706:27: warning: expression of type 'Bool' is unused [#no-usage]
 704 |         refreshSnapshot(reason: .manual)
 705 |         while let current = snapshotTask {
 706 |             await current.value
     |                           `- warning: expression of type 'Bool' is unused [#no-usage]
 707 |         }
 708 |     }

/private/tmp/bob-mac-capture-t1.11.1.4.cjK21H/Sources/BobMacCapture/Refs/RefsLibrary.swift:974:27: warning: expression of type 'Bool' is unused [#no-usage]
 972 |     private func runPostScanRefresh() async {
 973 |         while let current = snapshotTask {
 974 |             await current.value
     |                           `- warning: expression of type 'Bool' is unused [#no-usage]
 975 |             if snapshotTask == nil {
 976 |                 break

/private/tmp/bob-mac-capture-t1.11.1.4.cjK21H/Sources/BobMacCapture/Refs/RefsLibrary.swift:982:27: warning: expression of type 'Bool' is unused [#no-usage]
 980 |         refresh(reason: .scan)
 981 |         while let current = snapshotTask {
 982 |             await current.value
     |                           `- warning: expression of type 'Bool' is unused [#no-usage]
 983 |             if snapshotTask == nil {
 984 |                 break

/private/tmp/bob-mac-capture-t1.11.1.4.cjK21H/Sources/BobMacCapture/Refs/RefsLibrary.swift:1048:24: warning: no 'async' operations occur within 'await' expression
1046 |             },
1047 |             onFailure: { [weak self] message in
1048 |                 Task { await self?.watcherFailed(message) }
     |                        `- warning: no 'async' operations occur within 'await' expression
1049 |             }
1050 |         )

/private/tmp/bob-mac-capture-t1.11.1.4.cjK21H/Sources/BobMacCapture/Refs/RefsListView.swift:310:27: warning: main actor-isolated property 'selectedID' can not be referenced from a Sendable closure
308 |                 // rows report nil, which never clears the current rect.
309 |                 .onGeometryChange(for: CGRect?.self) { proxy in
310 |                     model.selectedID == id
    |                           `- warning: main actor-isolated property 'selectedID' can not be referenced from a Sendable closure
311 |                         ? proxy.frame(in: .named("refsPanel")) : nil
312 |                 } action: { rect in

/private/tmp/bob-mac-capture-t1.11.1.4.cjK21H/Sources/BobMacCapture/Refs/RefsPanelModel.swift:428:40: note: property declared here
 426 |         return tabsFilter && tabsListing?.tabs[id] != nil
 427 |     }
 428 |     @Published public private(set) var selectedID: String? {
     |                                        `- note: property declared here
 429 |         didSet {
 430 |             if panelIsVisible(), let selectedID {

/private/tmp/bob-mac-capture-t1.11.1.4.cjK21H/Sources/BobMacCapture/Refs/RefsListView.swift:358:23: warning: main actor-isolated property 'selectedID' can not be referenced from a Sendable closure
356 |             .transition(removalTransition)
357 |             .onGeometryChange(for: CGRect?.self) { proxy in
358 |                 model.selectedID == id
    |                       `- warning: main actor-isolated property 'selectedID' can not be referenced from a Sendable closure
359 |                     ? proxy.frame(in: .named("refsPanel")) : nil
360 |             } action: { rect in

/private/tmp/bob-mac-capture-t1.11.1.4.cjK21H/Sources/BobMacCapture/Refs/RefsPanelModel.swift:428:40: note: property declared here
 426 |         return tabsFilter && tabsListing?.tabs[id] != nil
 427 |     }
 428 |     @Published public private(set) var selectedID: String? {
     |                                        `- note: property declared here
 429 |         didSet {
 430 |             if panelIsVisible(), let selectedID {

/private/tmp/bob-mac-capture-t1.11.1.4.cjK21H/Sources/BobMacCapture/Refs/RefsPanelModel.swift:264:13: warning: variable 'configuration' was never mutated; consider changing to 'let' constant
 262 |         completion: @escaping (Error?) -> Void
 263 |     ) {
 264 |         var configuration = NSWorkspace.OpenConfiguration()
     |             `- warning: variable 'configuration' was never mutated; consider changing to 'let' constant
 265 |         configuration.activates = true
 266 |         NSWorkspace.shared.open(

/private/tmp/bob-mac-capture-t1.11.1.4.cjK21H/Sources/BobMacCapture/Refs/RefsPanelModel.swift:313:13: warning: variable 'configuration' was never mutated; consider changing to 'let' constant
 311 | 
 312 |     public func openWithDefaultApp(_ url: URL, completion: @escaping (Error?) -> Void) {
 313 |         var configuration = NSWorkspace.OpenConfiguration()
     |             `- warning: variable 'configuration' was never mutated; consider changing to 'let' constant
 314 |         configuration.activates = true
 315 |         NSWorkspace.shared.open(url, configuration: configuration) { _, error in

/private/tmp/bob-mac-capture-t1.11.1.4.cjK21H/Sources/BobMacCapture/Refs/RefsPanelModel.swift:831:20: warning: no 'async' operations occur within 'await' expression
 829 |         }.store(in: &subscriptions)
 830 |         library.$refreshState.sink { [weak self] _ in
 831 |             Task { await self?.refreshStateDidChange() }
     |                    `- warning: no 'async' operations occur within 'await' expression
 832 |         }.store(in: &subscriptions)
 833 |         library.onScanStarted = { [weak self] origin, isFollowUp in

/private/tmp/bob-mac-capture-t1.11.1.4.cjK21H/Sources/BobMacCapture/Refs/RefsPanelModel.swift:3421:21: warning: no 'async' operations occur within 'await' expression
3419 |             opener.openWithDefaultApp(request.url) { [weak self] error in
3420 |                 Task {
3421 |                     await self?.finishLinkOpen(request, error: error)
     |                     `- warning: no 'async' operations occur within 'await' expression
3422 |                 }
3423 |             }

/private/tmp/bob-mac-capture-t1.11.1.4.cjK21H/Sources/BobMacCapture/Refs/RefsPanelModel.swift:3845:13: warning: result of call to 'openSelected' is unused [#no-usage]
3843 |             openWithDefaultApp(item)
3844 |         case .note, .reveal, .task:
3845 |             openSelected(pending.target)
     |             `- warning: result of call to 'openSelected' is unused [#no-usage]
3846 |         }
3847 |     }

/private/tmp/bob-mac-capture-t1.11.1.4.cjK21H/Sources/BobMacCapture/Refs/RefsPanelModel.swift:3894:17: warning: no 'async' operations occur within 'await' expression
3892 |         opener.openInHighlights(closed.url, app: app) { [weak self] error in
3893 |             Task {
3894 |                 await self?.finishClosedTabOpen(closed, error: error)
     |                 `- warning: no 'async' operations occur within 'await' expression
3895 |             }
3896 |         }

/private/tmp/bob-mac-capture-t1.11.1.4.cjK21H/Sources/BobMacCapture/Refs/RefsPanelModel.swift:3921:17: warning: no 'async' operations occur within 'await' expression
3919 |         opener.openWithDefaultApp(closed.url) { [weak self] error in
3920 |             Task {
3921 |                 await self?.finishClosedTabDefaultAppOpen(closed, error: error)
     |                 `- warning: no 'async' operations occur within 'await' expression
3922 |             }
3923 |         }

/private/tmp/bob-mac-capture-t1.11.1.4.cjK21H/Sources/BobMacCapture/Refs/RefsPanelModel.swift:3990:17: warning: no 'async' operations occur within 'await' expression
3988 |         opener.openInHighlights(pdf, app: app) { [weak self] error in
3989 |             Task {
3990 |                 await self?.finishHighlightsOpen(
     |                 `- warning: no 'async' operations occur within 'await' expression
3991 |                     itemID: item.id,
3992 |                     title: item.title.text,

/private/tmp/bob-mac-capture-t1.11.1.4.cjK21H/Sources/BobMacCapture/Refs/RefsPanelModel.swift:4021:17: warning: no 'async' operations occur within 'await' expression
4019 |         opener.openWithDefaultApp(pdf) { [weak self] error in
4020 |             Task {
4021 |                 await self?.finishDefaultAppOpen(
     |                 `- warning: no 'async' operations occur within 'await' expression
4022 |                     itemID: item.id,
4023 |                     title: item.title.text,

/private/tmp/bob-mac-capture-t1.11.1.4.cjK21H/Sources/BobMacCapture/SimilarTasksBandView.swift:330:26: warning: '+' was deprecated in macOS 26.0: Use string interpolation on `Text` instead: `Text("Hello \(name)")` [#DeprecatedDeclaration]
328 |                 part = part.fontWeight(.semibold)
329 |             }
330 |             return soFar + part
    |                          `- warning: '+' was deprecated in macOS 26.0: Use string interpolation on `Text` instead: `Text("Hello \(name)")` [#DeprecatedDeclaration]
331 |         }
332 |     }

/private/tmp/bob-mac-capture-t1.11.1.4.cjK21H/Sources/BobMacCapture/SnoozeWakeAcceptanceProbe.swift:250:13: warning: main actor-isolated static property 'darwinName' can not be referenced from a nonisolated context; this is an error in the Swift 6 language mode
 43 |     static let bundlePrefix = "org.bobs.bob-mac-capture.accept"
 44 |     static let defaultsKey = "snoozeAcceptanceProbe"
 45 |     static let darwinName = "org.bobs.bob-mac-capture.accept.probe"
    |                `- note: static property declared here
 46 |     static let maxRequestBytes = 64 * 1024
 47 |     static let maxResponseBytes = 1024 * 1024
    :
248 |         var token: Int32 = 0
249 |         let status = notify_register_dispatch(
250 |             darwinName,
    |             `- warning: main actor-isolated static property 'darwinName' can not be referenced from a nonisolated context; this is an error in the Swift 6 language mode
251 |             &token,
252 |             DispatchQueue.main

/private/tmp/bob-mac-capture-t1.11.1.4.cjK21H/Sources/BobMacCapture/SnoozeWakeBeaconStore.swift:28:17: warning: stored property 'defaults' of 'Sendable'-conforming class 'SnoozeWakeBeaconStore' has non-Sendable type 'UserDefaults'; this is an error in the Swift 6 language mode
 26 |     }
 27 | 
 28 |     private let defaults: UserDefaults
    |                 `- warning: stored property 'defaults' of 'Sendable'-conforming class 'SnoozeWakeBeaconStore' has non-Sendable type 'UserDefaults'; this is an error in the Swift 6 language mode
 29 |     private let lock = NSLock()
 30 | 

/Library/Developer/CommandLineTools/SDKs/MacOSX.sdk/System/Library/Frameworks/Foundation.framework/Headers/NSUserDefaults.h:49:12: note: class 'UserDefaults' does not conform to the 'Sendable' protocol
 47 |  NSUserDefaults can be observed using Key-Value Observing for any key stored in it. Using NSKeyValueObservingOptionPrior to observe changes from other processes or devices will behave as though NSKeyValueObservingOptionPrior was not specified.
 48 |  */
 49 | @interface NSUserDefaults : NSObject {
    |            `- note: class 'UserDefaults' does not conform to the 'Sendable' protocol
 50 | @private
 51 |     id _kvo_;

/private/tmp/bob-mac-capture-t1.11.1.4.cjK21H/Sources/BobMacCapture/SnoozeWakeHUD.swift:613:19: warning: assuming you mean 'Optional<NSWindow.SharingType>.none'; did you mean 'NSWindow.SharingType.none' instead?
 611 |         let sharing: String = {
 612 |             switch created?.sharingType {
 613 |             case .none: return "none"
     |                   |- warning: assuming you mean 'Optional<NSWindow.SharingType>.none'; did you mean 'NSWindow.SharingType.none' instead?
     |                   |- note: use 'nil' to silence this warning
     |                   `- note: use 'none?' instead
 614 |             case .readOnly: return "readOnly"
 615 |             case .readWrite: return "readWrite"

/private/tmp/bob-mac-capture-t1.11.1.4.cjK21H/Sources/BobMacCapture/SnoozeWakeHUD.swift:615:19: warning: 'readWrite' was deprecated in macOS 15.0: Use NSWindowSharingReadOnly instead [#DeprecatedDeclaration]
 613 |             case .none: return "none"
 614 |             case .readOnly: return "readOnly"
 615 |             case .readWrite: return "readWrite"
     |                   `- warning: 'readWrite' was deprecated in macOS 15.0: Use NSWindowSharingReadOnly instead [#DeprecatedDeclaration]
 616 |             default: return "unknown"
 617 |             }

/private/tmp/bob-mac-capture-t1.11.1.4.cjK21H/Sources/BobMacCapture/SnoozeWakeHUD.swift:615:19: warning: 'readWrite' was deprecated in macOS 15.0: Use NSWindowSharingReadOnly instead [#DeprecatedDeclaration]
 613 |             case .none: return "none"
 614 |             case .readOnly: return "readOnly"
 615 |             case .readWrite: return "readWrite"
     |                   `- warning: 'readWrite' was deprecated in macOS 15.0: Use NSWindowSharingReadOnly instead [#DeprecatedDeclaration]
 616 |             default: return "unknown"
 617 |             }

/private/tmp/bob-mac-capture-t1.11.1.4.cjK21H/Sources/BobMacCapture/SnoozeWakeHUD.swift:962:10: warning: 'onChange(of:perform:)' was deprecated in macOS 14.0: Use `onChange` with a two or zero parameter action closure instead. [#DeprecatedDeclaration]
 960 |             }
 961 |         }
 962 |         .onChange(of: state.batch.wakeID) { _ in
     |          `- warning: 'onChange(of:perform:)' was deprecated in macOS 14.0: Use `onChange` with a two or zero parameter action closure instead. [#DeprecatedDeclaration]
 963 |             if !reduceMotion {
 964 |                 animationTick.toggle()

/private/tmp/bob-mac-capture-t1.11.1.4.cjK21H/Sources/BobMacCapture/SnoozeWakeHUD.swift:986:46: warning: '+' was deprecated in macOS 26.0: Use string interpolation on `Text` instead: `Text("Hello \(name)")` [#DeprecatedDeclaration]
 984 |         {
 985 |             return Text("woke \(time) · in \(destination) · ")
 986 |                 .foregroundStyle(.secondary) + budgetView
     |                                              `- warning: '+' was deprecated in macOS 26.0: Use string interpolation on `Text` instead: `Text("Hello \(name)")` [#DeprecatedDeclaration]
 987 |         }
 988 |         return Text("woke \(time) · ").foregroundStyle(.secondary) + budgetView

/private/tmp/bob-mac-capture-t1.11.1.4.cjK21H/Sources/BobMacCapture/SnoozeWakeHUD.swift:988:69: warning: '+' was deprecated in macOS 26.0: Use string interpolation on `Text` instead: `Text("Hello \(name)")` [#DeprecatedDeclaration]
 986 |                 .foregroundStyle(.secondary) + budgetView
 987 |         }
 988 |         return Text("woke \(time) · ").foregroundStyle(.secondary) + budgetView
     |                                                                    `- warning: '+' was deprecated in macOS 26.0: Use string interpolation on `Text` instead: `Text("Hello \(name)")` [#DeprecatedDeclaration]
 989 |     }
 990 | 

/private/tmp/bob-mac-capture-t1.11.1.4.cjK21H/Sources/BobMacCapture/SnoozeWakeHandledStore.swift:13:17: warning: stored property 'defaults' of 'Sendable'-conforming class 'SnoozeWakeHandledStore' has non-Sendable type 'UserDefaults'; this is an error in the Swift 6 language mode
11 |     private static let idsKey = "snoozeWakeHandledIDs"
12 | 
13 |     private let defaults: UserDefaults
   |                 `- warning: stored property 'defaults' of 'Sendable'-conforming class 'SnoozeWakeHandledStore' has non-Sendable type 'UserDefaults'; this is an error in the Swift 6 language mode
14 |     private let lock = NSLock()
15 | 

/Library/Developer/CommandLineTools/SDKs/MacOSX.sdk/System/Library/Frameworks/Foundation.framework/Headers/NSUserDefaults.h:49:12: note: class 'UserDefaults' does not conform to the 'Sendable' protocol
 47 |  NSUserDefaults can be observed using Key-Value Observing for any key stored in it. Using NSKeyValueObservingOptionPrior to observe changes from other processes or devices will behave as though NSKeyValueObservingOptionPrior was not specified.
 48 |  */
 49 | @interface NSUserDefaults : NSObject {
    |            `- note: class 'UserDefaults' does not conform to the 'Sendable' protocol
 50 | @private
 51 |     id _kvo_;

/private/tmp/bob-mac-capture-t1.11.1.4.cjK21H/Sources/BobMacCapture/SnoozeWakeObserver.swift:65:17: warning: no 'async' operations occur within 'await' expression
 63 |         token = register { [weak self] in
 64 |             Task { @MainActor in
 65 |                 await self?.handleEvent()
    |                 `- warning: no 'async' operations occur within 'await' expression
 66 |             }
 67 |         }

/private/tmp/bob-mac-capture-t1.11.1.4.cjK21H/Sources/BobMacCapture/SnoozeWakePresenceSource.swift:143:27: warning: main actor-isolated property 'onLifecycleChange' can not be referenced from a Sendable closure
 23 |     /// Lifecycle and clock signals clear a bounded retry delay before
 24 |     /// `onChange` asks the coordinator to reevaluate.
 25 |     var onLifecycleChange: () -> Void = {}
    |         `- note: property declared here
 26 | 
 27 |     private let workspaceCenter: NotificationCenter
    :
141 |                 ) { [weak self] _ in
142 |                     update()
143 |                     self?.onLifecycleChange()
    |                           `- warning: main actor-isolated property 'onLifecycleChange' can not be referenced from a Sendable closure
144 |                     self?.onChange()
145 |                 })

/private/tmp/bob-mac-capture-t1.11.1.4.cjK21H/Sources/BobMacCapture/SnoozeWakePresenceSource.swift:144:27: warning: main actor-isolated property 'onChange' can not be referenced from a Sendable closure
 20 |     /// sleep/wake, session resign/active, day/clock change, and each
 21 |     /// idle-poll tick while held.
 22 |     var onChange: () -> Void = {}
    |         `- note: property declared here
 23 |     /// Lifecycle and clock signals clear a bounded retry delay before
 24 |     /// `onChange` asks the coordinator to reevaluate.
    :
142 |                     update()
143 |                     self?.onLifecycleChange()
144 |                     self?.onChange()
    |                           `- warning: main actor-isolated property 'onChange' can not be referenced from a Sendable closure
145 |                 })
146 |         }

/private/tmp/bob-mac-capture-t1.11.1.4.cjK21H/Sources/BobMacCapture/SnoozeWakePresenceSource.swift:167:23: warning: main actor-isolated property 'screenLocked' can not be mutated from a Sendable closure
 34 |     private var idlePolling = false
 35 | 
 36 |     private var screenLocked = false
    |                 `- note: mutation of this property is only permitted within the actor
 37 |     private var displaysAsleep = false
 38 |     private var sessionInactive = false
    :
165 |                 forName: .screenIsLocked, object: nil, queue: .main
166 |             ) { [weak self] _ in
167 |                 self?.screenLocked = true
    |                       `- warning: main actor-isolated property 'screenLocked' can not be mutated from a Sendable closure
168 |                 self?.onLifecycleChange()
169 |                 self?.onChange()

/private/tmp/bob-mac-capture-t1.11.1.4.cjK21H/Sources/BobMacCapture/SnoozeWakePresenceSource.swift:168:23: warning: main actor-isolated property 'onLifecycleChange' can not be referenced from a Sendable closure
 23 |     /// Lifecycle and clock signals clear a bounded retry delay before
 24 |     /// `onChange` asks the coordinator to reevaluate.
 25 |     var onLifecycleChange: () -> Void = {}
    |         `- note: property declared here
 26 | 
 27 |     private let workspaceCenter: NotificationCenter
    :
166 |             ) { [weak self] _ in
167 |                 self?.screenLocked = true
168 |                 self?.onLifecycleChange()
    |                       `- warning: main actor-isolated property 'onLifecycleChange' can not be referenced from a Sendable closure
169 |                 self?.onChange()
170 |             })

/private/tmp/bob-mac-capture-t1.11.1.4.cjK21H/Sources/BobMacCapture/SnoozeWakePresenceSource.swift:169:23: warning: main actor-isolated property 'onChange' can not be referenced from a Sendable closure
 20 |     /// sleep/wake, session resign/active, day/clock change, and each
 21 |     /// idle-poll tick while held.
 22 |     var onChange: () -> Void = {}
    |         `- note: property declared here
 23 |     /// Lifecycle and clock signals clear a bounded retry delay before
 24 |     /// `onChange` asks the coordinator to reevaluate.
    :
167 |                 self?.screenLocked = true
168 |                 self?.onLifecycleChange()
169 |                 self?.onChange()
    |                       `- warning: main actor-isolated property 'onChange' can not be referenced from a Sendable closure
170 |             })
171 |         observers.append(

/private/tmp/bob-mac-capture-t1.11.1.4.cjK21H/Sources/BobMacCapture/SnoozeWakePresenceSource.swift:175:23: warning: main actor-isolated property 'screenLocked' can not be mutated from a Sendable closure
 34 |     private var idlePolling = false
 35 | 
 36 |     private var screenLocked = false
    |                 `- note: mutation of this property is only permitted within the actor
 37 |     private var displaysAsleep = false
 38 |     private var sessionInactive = false
    :
173 |                 forName: .screenIsUnlocked, object: nil, queue: .main
174 |             ) { [weak self] _ in
175 |                 self?.screenLocked = false
    |                       `- warning: main actor-isolated property 'screenLocked' can not be mutated from a Sendable closure
176 |                 self?.onLifecycleChange()
177 |                 self?.onChange()

/private/tmp/bob-mac-capture-t1.11.1.4.cjK21H/Sources/BobMacCapture/SnoozeWakePresenceSource.swift:176:23: warning: main actor-isolated property 'onLifecycleChange' can not be referenced from a Sendable closure
 23 |     /// Lifecycle and clock signals clear a bounded retry delay before
 24 |     /// `onChange` asks the coordinator to reevaluate.
 25 |     var onLifecycleChange: () -> Void = {}
    |         `- note: property declared here
 26 | 
 27 |     private let workspaceCenter: NotificationCenter
    :
174 |             ) { [weak self] _ in
175 |                 self?.screenLocked = false
176 |                 self?.onLifecycleChange()
    |                       `- warning: main actor-isolated property 'onLifecycleChange' can not be referenced from a Sendable closure
177 |                 self?.onChange()
178 |             })

/private/tmp/bob-mac-capture-t1.11.1.4.cjK21H/Sources/BobMacCapture/SnoozeWakePresenceSource.swift:177:23: warning: main actor-isolated property 'onChange' can not be referenced from a Sendable closure
 20 |     /// sleep/wake, session resign/active, day/clock change, and each
 21 |     /// idle-poll tick while held.
 22 |     var onChange: () -> Void = {}
    |         `- note: property declared here
 23 |     /// Lifecycle and clock signals clear a bounded retry delay before
 24 |     /// `onChange` asks the coordinator to reevaluate.
    :
175 |                 self?.screenLocked = false
176 |                 self?.onLifecycleChange()
177 |                 self?.onChange()
    |                       `- warning: main actor-isolated property 'onChange' can not be referenced from a Sendable closure
178 |             })
179 |     }

[#ActorIsolatedCall]: <https://docs.swift.org/compiler/documentation/diagnostics/actor-isolated-call>
[#DeprecatedDeclaration]: <https://docs.swift.org/compiler/documentation/diagnostics/deprecated-declaration>
[#SendableClosureCaptures]: <https://docs.swift.org/compiler/documentation/diagnostics/sendable-closure-captures>
CI=1 CI_VIEW=0 CLI_CHECK=1 SCRATCH_SETUP=0 RSYNC=0 MAC_TYPECHECK=1 SCRATCH_CLEANUP=0
failed  exit=1  duration=225088ms

