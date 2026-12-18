# Chat History - ace-run (bob-cli-10s.1--mon-4)

- **TIMESTAMP:** 2026-12-18 09:32:23 EST
- **MODEL:** codex/gpt-6-luna
- **AGENT:** bob-cli-10s.1--mon-4

## Prompt

sase monitor start --command 'ssh mac \'cd /tmp/bob-mac-capture-typecheck.W3yiJN; rc=0; Scripts/bundle.sh || rc=$?; if [ "$rc" -eq 0 ]; then just typecheck-tests || rc=$?; fi; rm -rf /tmp/bob-mac-capture-typecheck.W3yiJN; exit "$rc"\'' --reason 'Type-check the capture alias tip test on the Mac'

## Response

sase tool run 881a19ae0e599298922a9bef79367066
Building for production...
[0/6] Write sources
[3/6] Write swift-version--1AB21518FC5DEDBE.txt
[5/7] Compiling CaptureCore ActiveTaskPickerPresentation.swift
/private/tmp/bob-mac-capture-typecheck.W3yiJN/Sources/CaptureCore/BobExecutableResolver.swift:4:16: warning: stored property 'fileManager' of 'Sendable'-conforming struct 'BobExecutableResolver' has non-Sendable type 'FileManager'; this is an error in the Swift 6 language mode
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

/private/tmp/bob-mac-capture-typecheck.W3yiJN/Sources/CaptureCore/CanceledDraftStashStore.swift:46:17: warning: stored property 'fileManager' of 'Sendable'-conforming struct 'FileCanceledDraftStashStore' has non-Sendable type 'FileManager'; this is an error in the Swift 6 language mode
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

/private/tmp/bob-mac-capture-typecheck.W3yiJN/Sources/CaptureCore/CaptureAgendaLayout.swift:359:13: warning: variable 'calendar' was never mutated; consider changing to 'let' constant
357 |             return nil
358 |         }
359 |         var calendar = calendar
    |             `- warning: variable 'calendar' was never mutated; consider changing to 'let' constant
360 |         let components = DateComponents(
361 |             year: year,

/private/tmp/bob-mac-capture-typecheck.W3yiJN/Sources/CaptureCore/CaptureAliasTip.swift:545:52: warning: converting non-Sendable function value to '@Sendable () -> Date' may introduce data races
543 |     public init(
544 |         defaults: UserDefaults = .standard,
545 |         now: @escaping @Sendable () -> Date = Date.init
    |                                                    `- warning: converting non-Sendable function value to '@Sendable () -> Date' may introduce data races
546 |     ) {
547 |         self.defaults = defaults

/private/tmp/bob-mac-capture-typecheck.W3yiJN/Sources/CaptureCore/CaptureMergeInPresentation.swift:64:53: warning: string interpolation produces a debug description for an optional value; did you mean to make this explicit?
 62 |         let hasEnrichedMerge = merges.contains { $0.statusName != nil }
 63 |         sourceRows = merges.map { merge in
 64 |             let stableID = "\(merge.source.path)#^\(merge.source.blockID)"
    |                                                     |            |- note: provide a default value to avoid this warning
    |                                                     |            `- note: use 'String(describing:)' to silence this warning
    |                                                     `- warning: string interpolation produces a debug description for an optional value; did you mean to make this explicit?
 65 |             if hasEnrichedMerge, merge.statusName != nil {
 66 |                 let movedText: String

/private/tmp/bob-mac-capture-typecheck.W3yiJN/Sources/CaptureCore/CaptureModels.swift:11868:13: warning: no calls to throwing functions occur within 'try' expression
11866 |         let container = try decoder.singleValueContainer()
11867 |         // Explicit null has no value; treat it as absent.
11868 |         if (try? container.decodeNil()) == true {
      |             `- warning: no calls to throwing functions occur within 'try' expression
11869 |             throw DecodingError.valueNotFound(
11870 |                 CaptureThemeSuggestion.self,

/private/tmp/bob-mac-capture-typecheck.W3yiJN/Sources/CaptureCore/MeetingNotesSession.swift:334:17: warning: no 'async' operations occur within 'await' expression
332 |             do {
333 |                 let result = try await process.meetingNotesFile(request)
334 |                 await self?.receiveWrite(result, session: token)
    |                 `- warning: no 'async' operations occur within 'await' expression
335 |             } catch {
336 |                 await self?.receiveWriteError(error, session: token)

/private/tmp/bob-mac-capture-typecheck.W3yiJN/Sources/CaptureCore/MeetingNotesSession.swift:336:17: warning: no 'async' operations occur within 'await' expression
334 |                 await self?.receiveWrite(result, session: token)
335 |             } catch {
336 |                 await self?.receiveWriteError(error, session: token)
    |                 `- warning: no 'async' operations occur within 'await' expression
337 |             }
338 |         }

/private/tmp/bob-mac-capture-typecheck.W3yiJN/Sources/CaptureCore/MeetingNotesSession.swift:375:17: warning: no 'async' operations occur within 'await' expression
373 |             do {
374 |                 let result = try await process.meetingNotesList()
375 |                 await self?.receiveList(result, session: token, list: listToken)
    |                 `- warning: no 'async' operations occur within 'await' expression
376 |             } catch {
377 |                 await self?.receiveListError(error, session: token, list: listToken)

/private/tmp/bob-mac-capture-typecheck.W3yiJN/Sources/CaptureCore/MeetingNotesSession.swift:377:17: warning: no 'async' operations occur within 'await' expression
375 |                 await self?.receiveList(result, session: token, list: listToken)
376 |             } catch {
377 |                 await self?.receiveListError(error, session: token, list: listToken)
    |                 `- warning: no 'async' operations occur within 'await' expression
378 |             }
379 |         }

/private/tmp/bob-mac-capture-typecheck.W3yiJN/Sources/CaptureCore/MeetingNotesSession.swift:399:17: warning: no 'async' operations occur within 'await' expression
397 |             do {
398 |                 let result = try await process.meetingNotesPreview(options)
399 |                 await self?.receivePreview(result, options: options, generation: token)
    |                 `- warning: no 'async' operations occur within 'await' expression
400 |             } catch {
401 |                 await self?.receivePreviewError(error, generation: token)

/private/tmp/bob-mac-capture-typecheck.W3yiJN/Sources/CaptureCore/MeetingNotesSession.swift:401:17: warning: no 'async' operations occur within 'await' expression
399 |                 await self?.receivePreview(result, options: options, generation: token)
400 |             } catch {
401 |                 await self?.receivePreviewError(error, generation: token)
    |                 `- warning: no 'async' operations occur within 'await' expression
402 |             }
403 |         }

/private/tmp/bob-mac-capture-typecheck.W3yiJN/Sources/CaptureCore/NoteGotoOpenLogStore.swift:105:17: warning: stored property 'fileManager' of 'Sendable'-conforming struct 'NoteGotoOpenLogStore' has non-Sendable type 'FileManager'; this is an error in the Swift 6 language mode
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
[6/8] Compiling RefsCore HighlightsLinkHints.swift
/private/tmp/bob-mac-capture-typecheck.W3yiJN/Sources/RefsCore/RefsRename.swift:17:12: warning: no calls to throwing functions occur within 'try' expression
 15 |     public init(from decoder: Decoder) throws {
 16 |         let container = try decoder.singleValueContainer()
 17 |         if try container.decodeNil() {
    |            `- warning: no calls to throwing functions occur within 'try' expression
 18 |             self = .null
 19 |         } else if let value = try? container.decode(Bool.self) {

/private/tmp/bob-mac-capture-typecheck.W3yiJN/Sources/RefsCore/RefsStores.swift:43:17: warning: stored property 'fileManager' of 'Sendable'-conforming struct 'RefsSnapshotStore' has non-Sendable type 'FileManager'; this is an error in the Swift 6 language mode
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

/private/tmp/bob-mac-capture-typecheck.W3yiJN/Sources/RefsCore/RefsStores.swift:184:17: warning: stored property 'fileManager' of 'Sendable'-conforming struct 'RefsOpenLogStore' has non-Sendable type 'FileManager'; this is an error in the Swift 6 language mode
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

/private/tmp/bob-mac-capture-typecheck.W3yiJN/Sources/RefsCore/RefsStores.swift:378:17: warning: stored property 'fileManager' of 'Sendable'-conforming struct 'RefsNewMarkStore' has non-Sendable type 'FileManager'; this is an error in the Swift 6 language mode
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
/private/tmp/bob-mac-capture-typecheck.W3yiJN/Sources/BobMacCapture/CaptureAgendaStore.swift:85:70: warning: converting non-Sendable function value to '@Sendable () -> String' may introduce data races
 83 |         processClient: BobProcessClient? = nil,
 84 |         vaultRootPath: String = "",
 85 |         today: @Sendable @escaping () -> String = CaptureAgendaStore.localToday,
    |                                                                      `- warning: converting non-Sendable function value to '@Sendable () -> String' may introduce data races
 86 |         now: @Sendable @escaping () -> Date = { Date() },
 87 |         workspaceCenter: NotificationCenter? = nil,

/private/tmp/bob-mac-capture-typecheck.W3yiJN/Sources/BobMacCapture/WalkAttentionStore.swift:70:70: warning: converting non-Sendable function value to '@Sendable () -> String' may introduce data races
 68 |         processClient: BobProcessClient? = nil,
 69 |         vaultRootPath: String = "",
 70 |         today: @Sendable @escaping () -> String = CaptureAgendaStore.localToday,
    |                                                                      `- warning: converting non-Sendable function value to '@Sendable () -> String' may introduce data races
 71 |         now: @Sendable @escaping () -> Date = { Date() },
 72 |         debounceInterval: @Sendable @escaping (Bool) -> TimeInterval = {

/private/tmp/bob-mac-capture-typecheck.W3yiJN/Sources/BobMacCapture/KeepStatusStore.swift:68:70: warning: converting non-Sendable function value to '@Sendable () -> String' may introduce data races
 66 |     public init(
 67 |         processClient: BobProcessClient? = nil,
 68 |         today: @Sendable @escaping () -> String = CaptureAgendaStore.localToday,
    |                                                                      `- warning: converting non-Sendable function value to '@Sendable () -> String' may introduce data races
 69 |         now: @Sendable @escaping () -> Date = { Date() },
 70 |         workspaceCenter: NotificationCenter? = nil,

/private/tmp/bob-mac-capture-typecheck.W3yiJN/Sources/BobMacCapture/AppDelegate.swift:455:55: warning: use '#selector' instead of explicitly constructing a 'Selector'
 453 |         menu.addItem(redo)
 454 |         menu.addItem(.separator())
 455 |         menu.addItem(NSMenuItem(title: "Cut", action: Selector(("cut:")), keyEquivalent: "x"))
     |                                                       `- warning: use '#selector' instead of explicitly constructing a 'Selector'
 456 |         menu.addItem(NSMenuItem(title: "Copy", action: Selector(("copy:")), keyEquivalent: "c"))
 457 |         menu.addItem(

/private/tmp/bob-mac-capture-typecheck.W3yiJN/Sources/BobMacCapture/AppDelegate.swift:456:56: warning: use '#selector' instead of explicitly constructing a 'Selector'
 454 |         menu.addItem(.separator())
 455 |         menu.addItem(NSMenuItem(title: "Cut", action: Selector(("cut:")), keyEquivalent: "x"))
 456 |         menu.addItem(NSMenuItem(title: "Copy", action: Selector(("copy:")), keyEquivalent: "c"))
     |                                                        `- warning: use '#selector' instead of explicitly constructing a 'Selector'
 457 |         menu.addItem(
 458 |             NSMenuItem(

/private/tmp/bob-mac-capture-typecheck.W3yiJN/Sources/BobMacCapture/AppDelegate.swift:465:53: warning: use '#selector' instead of explicitly constructing a 'Selector'
 463 |         )
 464 |         menu.addItem(
 465 |             NSMenuItem(title: "Select All", action: Selector(("selectAll:")), keyEquivalent: "a"))
     |                                                     `- warning: use '#selector' instead of explicitly constructing a 'Selector'
 466 |         return menu
 467 |     }

/private/tmp/bob-mac-capture-typecheck.W3yiJN/Sources/BobMacCapture/SnoozeNoticeCoordinator.swift:142:44: warning: main actor-isolated static property 'defaultSettleDelaySeconds' can not be referenced from a nonisolated context; this is an error in the Swift 6 language mode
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

/private/tmp/bob-mac-capture-typecheck.W3yiJN/Sources/BobMacCapture/SnoozeNoticeCoordinator.swift:143:46: warning: main actor-isolated static property 'defaultRetryIntervalSeconds' can not be referenced from a nonisolated context; this is an error in the Swift 6 language mode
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

/private/tmp/bob-mac-capture-typecheck.W3yiJN/Sources/BobMacCapture/AppDelegate.swift:996:58: warning: main actor-isolated static property 'refsHighlightsAppPathKey' can not be referenced from a nonisolated context; this is an error in the Swift 6 language mode
 994 |     /// off MainActor state.
 995 |     nonisolated static func storedHighlightsAppPath() -> String {
 996 |         UserDefaults.standard.string(forKey: AppSettings.refsHighlightsAppPathKey) ?? ""
     |                                                          `- warning: main actor-isolated static property 'refsHighlightsAppPathKey' can not be referenced from a nonisolated context; this is an error in the Swift 6 language mode
 997 |     }
 998 | 

/private/tmp/bob-mac-capture-typecheck.W3yiJN/Sources/BobMacCapture/AppSettings.swift:10:16: note: static property declared here
  8 |     /// Defaults key for the Highlights override path, shared with the
  9 |     /// Sendable locator read in AppDelegate.
 10 |     static let refsHighlightsAppPathKey = "refsHighlightsAppPath"
    |                `- note: static property declared here
 11 | 
 12 |     @Published var bobExecutableOverride: String {

/private/tmp/bob-mac-capture-typecheck.W3yiJN/Sources/BobMacCapture/AppDelegate.swift:1076:62: warning: converting non-Sendable function value to '@Sendable () -> String' may introduce data races
1074 |             library: library,
1075 |             opener: WorkspaceRefsOpener(),
1076 |             highlights: HighlightsLocator(overridePath: Self.storedHighlightsAppPath),
     |                                                              `- warning: converting non-Sendable function value to '@Sendable () -> String' may introduce data races
1077 |             tabs: tabsSession,
1078 |             isAdHocSigned: { signingState == .adHoc }

/private/tmp/bob-mac-capture-typecheck.W3yiJN/Sources/BobMacCapture/AppDelegate.swift:1424:26: warning: use '#selector' instead of explicitly constructing a 'Selector'
1422 |             return
1423 |         }
1424 |         NSApp.sendAction(Selector(("paste:")), to: nil, from: sender)
     |                          `- warning: use '#selector' instead of explicitly constructing a 'Selector'
1425 |     }
1426 | 

/private/tmp/bob-mac-capture-typecheck.W3yiJN/Sources/BobMacCapture/AppSettings.swift:362:52: warning: main actor-isolated static property 'refsHighlightsAppPathKey' can not be referenced from a nonisolated context; this is an error in the Swift 6 language mode
  8 |     /// Defaults key for the Highlights override path, shared with the
  9 |     /// Sendable locator read in AppDelegate.
 10 |     static let refsHighlightsAppPathKey = "refsHighlightsAppPath"
    |                `- note: static property declared here
 11 | 
 12 |     @Published var bobExecutableOverride: String {
    :
360 |     static let refsHighlightsLinkKey = "refsHighlightsLinkKey"
361 |     static let refsHighlightsTaskKey = "refsHighlightsTaskKey"
362 |     static let refsHighlightsAppPath = AppSettings.refsHighlightsAppPathKey
    |                                                    `- warning: main actor-isolated static property 'refsHighlightsAppPathKey' can not be referenced from a nonisolated context; this is an error in the Swift 6 language mode
363 |     static let canceledDraftStashCapacity = "canceledDraftStashCapacity"
364 |     static let refsInspectorNotesPageSize = "refsInspectorNotesPageSize"

/private/tmp/bob-mac-capture-typecheck.W3yiJN/Sources/BobMacCapture/CaptureAgendaStore.swift:384:25: warning: reference to captured var 'self' in concurrently-executing code; this is an error in the Swift 6 language mode [#SendableClosureCaptures]
382 |                 Task { [weak self] in
383 |                     await MainActor.run {
384 |                         self?.refresh(reason: .wake)
    |                         `- warning: reference to captured var 'self' in concurrently-executing code; this is an error in the Swift 6 language mode [#SendableClosureCaptures]
385 |                     }
386 |                 }

/private/tmp/bob-mac-capture-typecheck.W3yiJN/Sources/BobMacCapture/CaptureAgendaStore.swift:397:25: warning: reference to captured var 'self' in concurrently-executing code; this is an error in the Swift 6 language mode [#SendableClosureCaptures]
395 |                 Task { [weak self] in
396 |                     await MainActor.run {
397 |                         self?.refresh(reason: .unlock)
    |                         `- warning: reference to captured var 'self' in concurrently-executing code; this is an error in the Swift 6 language mode [#SendableClosureCaptures]
398 |                     }
399 |                 }

/private/tmp/bob-mac-capture-typecheck.W3yiJN/Sources/BobMacCapture/CaptureAgendaStore.swift:410:25: warning: reference to captured var 'self' in concurrently-executing code; this is an error in the Swift 6 language mode [#SendableClosureCaptures]
408 |                 Task { [weak self] in
409 |                     await MainActor.run {
410 |                         self?.refresh(reason: .dayChanged)
    |                         `- warning: reference to captured var 'self' in concurrently-executing code; this is an error in the Swift 6 language mode [#SendableClosureCaptures]
411 |                     }
412 |                 }

/private/tmp/bob-mac-capture-typecheck.W3yiJN/Sources/BobMacCapture/CaptureAgendaStore.swift:423:25: warning: reference to captured var 'self' in concurrently-executing code; this is an error in the Swift 6 language mode [#SendableClosureCaptures]
421 |                 Task { [weak self] in
422 |                     await MainActor.run {
423 |                         self?.refresh(reason: .clockChanged)
    |                         `- warning: reference to captured var 'self' in concurrently-executing code; this is an error in the Swift 6 language mode [#SendableClosureCaptures]
424 |                     }
425 |                 }

/private/tmp/bob-mac-capture-typecheck.W3yiJN/Sources/BobMacCapture/CaptureAgendaView.swift:2221:29: warning: '+' was deprecated in macOS 26.0: Use string interpolation on `Text` instead: `Text("Hello \(name)")` [#DeprecatedDeclaration]
2219 |         for segment in parsed.segments {
2220 |             let slice = String(chars[segment.range])
2221 |             result = result + styledSlice(slice, kind: segment.kind, color: color)
     |                             `- warning: '+' was deprecated in macOS 26.0: Use string interpolation on `Text` instead: `Text("Hello \(name)")` [#DeprecatedDeclaration]
2222 |         }
2223 |         return result.font(base).foregroundStyle(color)

/private/tmp/bob-mac-capture-typecheck.W3yiJN/Sources/BobMacCapture/CaptureMoveChoiceView.swift:373:13: warning: '+' was deprecated in macOS 26.0: Use string interpolation on `Text` instead: `Text("Hello \(name)")` [#DeprecatedDeclaration]
371 |         return Text(String(title[..<range.lowerBound]))
372 |             + Text(String(title[range])).bold().foregroundColor(.accentColor)
373 |             + Text(String(title[range.upperBound...]))
    |             `- warning: '+' was deprecated in macOS 26.0: Use string interpolation on `Text` instead: `Text("Hello \(name)")` [#DeprecatedDeclaration]
374 |     }
375 | 

/private/tmp/bob-mac-capture-typecheck.W3yiJN/Sources/BobMacCapture/CaptureMoveChoiceView.swift:372:13: warning: '+' was deprecated in macOS 26.0: Use string interpolation on `Text` instead: `Text("Hello \(name)")` [#DeprecatedDeclaration]
370 |         else { return Text(title) }
371 |         return Text(String(title[..<range.lowerBound]))
372 |             + Text(String(title[range])).bold().foregroundColor(.accentColor)
    |             `- warning: '+' was deprecated in macOS 26.0: Use string interpolation on `Text` instead: `Text("Hello \(name)")` [#DeprecatedDeclaration]
373 |             + Text(String(title[range.upperBound...]))
374 |     }

/private/tmp/bob-mac-capture-typecheck.W3yiJN/Sources/BobMacCapture/CapturePanelController.swift:2180:32: warning: use '#selector' instead of explicitly constructing a 'Selector'
2178 |         }
2179 | 
2180 |         textView.doCommand(by: Selector(("deleteToBeginningOfLine:")))
     |                                `- warning: use '#selector' instead of explicitly constructing a 'Selector'
2181 |         return true
2182 |     }

/private/tmp/bob-mac-capture-typecheck.W3yiJN/Sources/BobMacCapture/CapturePanelController.swift:5073:42: warning: cast from '(any NSTextViewDelegate)?' to unrelated type 'CapturePickerFilterNSTextField' always fails
5071 |         }
5072 |         if let textView = firstResponder as? NSTextView,
5073 |            let field = textView.delegate as? CapturePickerFilterNSTextField,
     |                                          `- warning: cast from '(any NSTextViewDelegate)?' to unrelated type 'CapturePickerFilterNSTextField' always fails
5074 |            field.accessibilityIdentifier() == identifier
5075 |         {

/private/tmp/bob-mac-capture-typecheck.W3yiJN/Sources/BobMacCapture/CapturePanelModel.swift:5671:19: warning: variable 'held' was never mutated; consider changing to 'let' constant
 5669 |     /// that landed during a parse stays dropped.
 5670 |     private func resumeHeldTypeExpansionReturn(id: UInt64) {
 5671 |         guard var held = heldTypeExpansionReturn, held.id == id else {
      |                   `- warning: variable 'held' was never mutated; consider changing to 'let' constant
 5672 |             return
 5673 |         }

/private/tmp/bob-mac-capture-typecheck.W3yiJN/Sources/BobMacCapture/CapturePanelModel.swift:8597:20: warning: result of call to 'armEscDiscard()' is unused [#no-usage]
 8595 |         // are staged. Default Met never arms.
 8596 |         if choice.totalCloseCount > 0, !choice.outcomes.isEscArmed {
 8597 |             choice.armEscDiscard()
      |                    `- warning: result of call to 'armEscDiscard()' is unused [#no-usage]
 8598 |             pullInChoice = choice
 8599 |             let text = choice.outcomes.escArmedText ?? "Esc again to discard closes"

/private/tmp/bob-mac-capture-typecheck.W3yiJN/Sources/BobMacCapture/CapturePanelModel.swift:20151:19: warning: variable 'current' was never mutated; consider changing to 'let' constant
20149 |         newName: String
20150 |     ) {
20151 |         guard var current = relationLabelPrompt,
      |                   `- warning: variable 'current' was never mutated; consider changing to 'let' constant
20152 |               let rename = current.rename,
20153 |               current.draftSnapshot == draftSnapshot,

/private/tmp/bob-mac-capture-typecheck.W3yiJN/Sources/BobMacCapture/CapturePanelModel.swift:25358:31: warning: result of call to 'failGotoScopeSwapIfTarget()' is unused [#no-usage]
25356 |                             return
25357 |                         }
25358 |                         self?.failGotoScopeSwapIfTarget()
      |                               `- warning: result of call to 'failGotoScopeSwapIfTarget()' is unused [#no-usage]
25359 |                         self?.previewState = .failed(String(describing: error))
25360 |                     }

/private/tmp/bob-mac-capture-typecheck.W3yiJN/Sources/BobMacCapture/CapturePanelModel.swift:25077:27: warning: no 'async' operations occur within 'await' expression
25075 |                         }
25076 |                     }
25077 |                     guard await self?.isCurrentAnalysis(generation) == true else {
      |                           `- warning: no 'async' operations occur within 'await' expression
25078 |                         continue
25079 |                     }

/private/tmp/bob-mac-capture-typecheck.W3yiJN/Sources/BobMacCapture/CapturePanelModel.swift:25146:27: warning: no 'async' operations occur within 'await' expression
25144 |                     }
25145 | 
25146 |                     guard await self?.isCurrentAnalysis(generation) == true else {
      |                           `- warning: no 'async' operations occur within 'await' expression
25147 |                         continue
25148 |                     }

/private/tmp/bob-mac-capture-typecheck.W3yiJN/Sources/BobMacCapture/CapturePanelModel.swift:25161:39: warning: no 'async' operations occur within 'await' expression
25159 |                             CaptureGrammarGate.isCompatible(parse.grammar)
25160 |                             && parse.reportsClipDirective
25161 |                         previewTask = await self?.startLivePreview(
      |                                       `- warning: no 'async' operations occur within 'await' expression
25162 |                             draft: draft,
25163 |                             previewDraft: closePending?.trimmed ?? draft,

/private/tmp/bob-mac-capture-typecheck.W3yiJN/Sources/BobMacCapture/CapturePanelModel.swift:25176:31: warning: no 'async' operations occur within 'await' expression
25174 |                         await completionGate.value
25175 |                         try Task.checkCancellation()
25176 |                         guard await self?.isCurrentAnalysis(generation) == true else {
      |                               `- warning: no 'async' operations occur within 'await' expression
25177 |                             continue
25178 |                         }

/private/tmp/bob-mac-capture-typecheck.W3yiJN/Sources/BobMacCapture/CapturePanelModel.swift:25186:51: warning: no 'async' operations occur within 'await' expression
25184 |                         shouldRequestCompletion = true
25185 |                     } else if let cursorUTF8Offset, requestCompletion {
25186 |                         shouldRequestCompletion = await self?.shouldRequestCompletion(
      |                                                   `- warning: no 'async' operations occur within 'await' expression
25187 |                             parse: parse,
25188 |                             cursor: cursorUTF8Offset,

/private/tmp/bob-mac-capture-typecheck.W3yiJN/Sources/BobMacCapture/CapturePanelModel.swift:25219:41: warning: no 'async' operations occur within 'await' expression
25217 |                             continue
25218 |                         }
25219 |                         if let cached = await self?.cachedEmptyQueryCompletion(
      |                                         `- warning: no 'async' operations occur within 'await' expression
25220 |                             parse: parse,
25221 |                             cursor: cursorUTF8Offset,

/private/tmp/bob-mac-capture-typecheck.W3yiJN/Sources/BobMacCapture/CapturePanelModel.swift:25242:48: warning: no 'async' operations occur within 'await' expression
25240 |                                 self?.editAnalysisBaseline = draft
25241 |                             }
25242 |                         } else if let cached = await self?.cachedRouteCompletion(
      |                                                `- warning: no 'async' operations occur within 'await' expression
25243 |                             parse: parse,
25244 |                             cursor: cursorUTF8Offset,

/private/tmp/bob-mac-capture-typecheck.W3yiJN/Sources/BobMacCapture/CapturePanelModel.swift:30144:19: warning: variable 'request' was never mutated; consider changing to 'let' constant
30142 |             )
30143 |         }
30144 |         guard var request = aliasTipRequest,
      |                   `- warning: variable 'request' was never mutated; consider changing to 'let' constant
30145 |             request.generation == generation,
30146 |             request.anchor.draft == draft

/private/tmp/bob-mac-capture-typecheck.W3yiJN/Sources/BobMacCapture/CapturePanelModel.swift:30348:19: warning: value 'pending' was defined but never used; consider replacing with boolean test [#no-usage]
30346 |     ) {
30347 |         presentedAliasTip = nil
30348 |         guard let pending = pendingAliasTip else {
      |                   `- warning: value 'pending' was defined but never used; consider replacing with boolean test [#no-usage]
30349 |             if var request = aliasTipRequest, request.openedSurface == nil {
30350 |                 request.dropReason = reason

/private/tmp/bob-mac-capture-typecheck.W3yiJN/Sources/BobMacCapture/CapturePanelView.swift:3797:13: warning: '+' was deprecated in macOS 26.0: Use string interpolation on `Text` instead: `Text("Hello \(name)")` [#DeprecatedDeclaration]
3795 |         return Text(String(label[..<range.lowerBound]))
3796 |             + Text(String(label[range])).bold()
3797 |             + Text(String(label[range.upperBound...]))
     |             `- warning: '+' was deprecated in macOS 26.0: Use string interpolation on `Text` instead: `Text("Hello \(name)")` [#DeprecatedDeclaration]
3798 |     }
3799 | 

/private/tmp/bob-mac-capture-typecheck.W3yiJN/Sources/BobMacCapture/CapturePanelView.swift:3796:13: warning: '+' was deprecated in macOS 26.0: Use string interpolation on `Text` instead: `Text("Hello \(name)")` [#DeprecatedDeclaration]
3794 |         }
3795 |         return Text(String(label[..<range.lowerBound]))
3796 |             + Text(String(label[range])).bold()
     |             `- warning: '+' was deprecated in macOS 26.0: Use string interpolation on `Text` instead: `Text("Hello \(name)")` [#DeprecatedDeclaration]
3797 |             + Text(String(label[range.upperBound...]))
3798 |     }

/private/tmp/bob-mac-capture-typecheck.W3yiJN/Sources/BobMacCapture/CapturePanelView.swift:4755:21: warning: '+' was deprecated in macOS 26.0: Use string interpolation on `Text` instead: `Text("Hello \(name)")` [#DeprecatedDeclaration]
4753 |                     + Text("●").foregroundStyle(
4754 |                         PomodoroHomeColor.color(for: hue, scheme: colorScheme))
4755 |                     + Text(parts[1]).foregroundStyle(.secondary))
     |                     `- warning: '+' was deprecated in macOS 26.0: Use string interpolation on `Text` instead: `Text("Hello \(name)")` [#DeprecatedDeclaration]
4756 |                     .font(.caption)
4757 |                     .lineLimit(1)

/private/tmp/bob-mac-capture-typecheck.W3yiJN/Sources/BobMacCapture/CapturePanelView.swift:4753:21: warning: '+' was deprecated in macOS 26.0: Use string interpolation on `Text` instead: `Text("Hello \(name)")` [#DeprecatedDeclaration]
4751 |             if parts.count == 2 {
4752 |                 (Text(parts[0]).foregroundStyle(.secondary)
4753 |                     + Text("●").foregroundStyle(
     |                     `- warning: '+' was deprecated in macOS 26.0: Use string interpolation on `Text` instead: `Text("Hello \(name)")` [#DeprecatedDeclaration]
4754 |                         PomodoroHomeColor.color(for: hue, scheme: colorScheme))
4755 |                     + Text(parts[1]).foregroundStyle(.secondary))

/private/tmp/bob-mac-capture-typecheck.W3yiJN/Sources/BobMacCapture/CapturePanelView.swift:6891:25: warning: '+' was deprecated in macOS 26.0: Use string interpolation on `Text` instead: `Text("Hello \(name)")` [#DeprecatedDeclaration]
6889 |                 if start.defaultFit != nil {
6890 |                     (Text("\(start.start)-\(start.end) ")
6891 |                         + Text("(\(start.durationMinutes)m)").foregroundStyle(.teal))
     |                         `- warning: '+' was deprecated in macOS 26.0: Use string interpolation on `Text` instead: `Text("Hello \(name)")` [#DeprecatedDeclaration]
6892 |                         .font(.system(.callout, design: .monospaced))
6893 |                         .fontWeight(.semibold)

/private/tmp/bob-mac-capture-typecheck.W3yiJN/Sources/BobMacCapture/CapturePickerView.swift:1303:33: warning: '+' was deprecated in macOS 26.0: Use string interpolation on `Text` instead: `Text("Hello \(name)")` [#DeprecatedDeclaration]
1301 |         if !label.isEmpty {
1302 |             if hasContent {
1303 |                 result = result + Text(" · ")
     |                                 `- warning: '+' was deprecated in macOS 26.0: Use string interpolation on `Text` instead: `Text("Hello \(name)")` [#DeprecatedDeclaration]
1304 |             }
1305 |             result = result + Text(Image(systemName: icon)) + Text(" \(label)")

/private/tmp/bob-mac-capture-typecheck.W3yiJN/Sources/BobMacCapture/CapturePickerView.swift:1305:61: warning: '+' was deprecated in macOS 26.0: Use string interpolation on `Text` instead: `Text("Hello \(name)")` [#DeprecatedDeclaration]
1303 |                 result = result + Text(" · ")
1304 |             }
1305 |             result = result + Text(Image(systemName: icon)) + Text(" \(label)")
     |                                                             `- warning: '+' was deprecated in macOS 26.0: Use string interpolation on `Text` instead: `Text("Hello \(name)")` [#DeprecatedDeclaration]
1306 |             hasContent = true
1307 |         }

/private/tmp/bob-mac-capture-typecheck.W3yiJN/Sources/BobMacCapture/CapturePickerView.swift:1305:29: warning: '+' was deprecated in macOS 26.0: Use string interpolation on `Text` instead: `Text("Hello \(name)")` [#DeprecatedDeclaration]
1303 |                 result = result + Text(" · ")
1304 |             }
1305 |             result = result + Text(Image(systemName: icon)) + Text(" \(label)")
     |                             `- warning: '+' was deprecated in macOS 26.0: Use string interpolation on `Text` instead: `Text("Hello \(name)")` [#DeprecatedDeclaration]
1306 |             hasContent = true
1307 |         }

/private/tmp/bob-mac-capture-typecheck.W3yiJN/Sources/BobMacCapture/CapturePickerView.swift:1309:29: warning: '+' was deprecated in macOS 26.0: Use string interpolation on `Text` instead: `Text("Hello \(name)")` [#DeprecatedDeclaration]
1307 |         }
1308 |         if let section = row.detail.section, !section.isEmpty {
1309 |             result = result + Text(" › \(section)")
     |                             `- warning: '+' was deprecated in macOS 26.0: Use string interpolation on `Text` instead: `Text("Hello \(name)")` [#DeprecatedDeclaration]
1310 |             hasContent = true
1311 |         }

/private/tmp/bob-mac-capture-typecheck.W3yiJN/Sources/BobMacCapture/CapturePickerView.swift:1314:33: warning: '+' was deprecated in macOS 26.0: Use string interpolation on `Text` instead: `Text("Hello \(name)")` [#DeprecatedDeclaration]
1312 |         if !row.detail.summary.isEmpty {
1313 |             if hasContent {
1314 |                 result = result + Text(" · ")
     |                                 `- warning: '+' was deprecated in macOS 26.0: Use string interpolation on `Text` instead: `Text("Hello \(name)")` [#DeprecatedDeclaration]
1315 |             }
1316 |             result = result + Text(row.detail.summary)

/private/tmp/bob-mac-capture-typecheck.W3yiJN/Sources/BobMacCapture/CapturePickerView.swift:1316:29: warning: '+' was deprecated in macOS 26.0: Use string interpolation on `Text` instead: `Text("Hello \(name)")` [#DeprecatedDeclaration]
1314 |                 result = result + Text(" · ")
1315 |             }
1316 |             result = result + Text(row.detail.summary)
     |                             `- warning: '+' was deprecated in macOS 26.0: Use string interpolation on `Text` instead: `Text("Hello \(name)")` [#DeprecatedDeclaration]
1317 |         }
1318 |         return result

/private/tmp/bob-mac-capture-typecheck.W3yiJN/Sources/BobMacCapture/CapturePullInChoiceView.swift:1163:19: warning: immutable value 'key' was never used; consider replacing with '_' or removing it [#no-usage]
1161 | 
1162 |     private var cancelDetailText: (text: String, faint: Bool)? {
1163 |         guard let key = offerKey, case .cancel(let reason) = verdict else {
     |                   `- warning: immutable value 'key' was never used; consider replacing with '_' or removing it [#no-usage]
1164 |             return nil
1165 |         }

/private/tmp/bob-mac-capture-typecheck.W3yiJN/Sources/BobMacCapture/CapturePullInChoiceView.swift:1230:27: warning: '+' was deprecated in macOS 26.0: Use string interpolation on `Text` instead: `Text("Hello \(name)")` [#DeprecatedDeclaration]
1228 |             let chunk = Text("\(separator)\(entry.element.text)")
1229 |                 .foregroundStyle(entry.element.tint ?? .secondary)
1230 |             return result + chunk
     |                           `- warning: '+' was deprecated in macOS 26.0: Use string interpolation on `Text` instead: `Text("Hello \(name)")` [#DeprecatedDeclaration]
1231 |         }
1232 |     }

/private/tmp/bob-mac-capture-typecheck.W3yiJN/Sources/BobMacCapture/CapturePullInLinkBand.swift:283:17: warning: '+' was deprecated in macOS 26.0: Use string interpolation on `Text` instead: `Text("Hello \(name)")` [#DeprecatedDeclaration]
281 |         if content.locatorIsSuggestion {
282 |             return Text("⊕ ").foregroundStyle(.tertiary) + head + delimiter
283 |                 + Text(id).italic().foregroundStyle(.tertiary)
    |                 `- warning: '+' was deprecated in macOS 26.0: Use string interpolation on `Text` instead: `Text("Hello \(name)")` [#DeprecatedDeclaration]
284 |         }
285 |         return head + delimiter

/private/tmp/bob-mac-capture-typecheck.W3yiJN/Sources/BobMacCapture/CapturePullInLinkBand.swift:282:67: warning: '+' was deprecated in macOS 26.0: Use string interpolation on `Text` instead: `Text("Hello \(name)")` [#DeprecatedDeclaration]
280 |         guard let id = content.locatorID else { return head }
281 |         if content.locatorIsSuggestion {
282 |             return Text("⊕ ").foregroundStyle(.tertiary) + head + delimiter
    |                                                                 `- warning: '+' was deprecated in macOS 26.0: Use string interpolation on `Text` instead: `Text("Hello \(name)")` [#DeprecatedDeclaration]
283 |                 + Text(id).italic().foregroundStyle(.tertiary)
284 |         }

/private/tmp/bob-mac-capture-typecheck.W3yiJN/Sources/BobMacCapture/CapturePullInLinkBand.swift:282:60: warning: '+' was deprecated in macOS 26.0: Use string interpolation on `Text` instead: `Text("Hello \(name)")` [#DeprecatedDeclaration]
280 |         guard let id = content.locatorID else { return head }
281 |         if content.locatorIsSuggestion {
282 |             return Text("⊕ ").foregroundStyle(.tertiary) + head + delimiter
    |                                                          `- warning: '+' was deprecated in macOS 26.0: Use string interpolation on `Text` instead: `Text("Hello \(name)")` [#DeprecatedDeclaration]
283 |                 + Text(id).italic().foregroundStyle(.tertiary)
284 |         }

/private/tmp/bob-mac-capture-typecheck.W3yiJN/Sources/BobMacCapture/CapturePullInLinkBand.swift:286:13: warning: '+' was deprecated in macOS 26.0: Use string interpolation on `Text` instead: `Text("Hello \(name)")` [#DeprecatedDeclaration]
284 |         }
285 |         return head + delimiter
286 |             + Text(id).foregroundStyle(CaptureEditorPalette.color(for: .blockID))
    |             `- warning: '+' was deprecated in macOS 26.0: Use string interpolation on `Text` instead: `Text("Hello \(name)")` [#DeprecatedDeclaration]
287 |     }
288 | 

/private/tmp/bob-mac-capture-typecheck.W3yiJN/Sources/BobMacCapture/CapturePullInLinkBand.swift:285:21: warning: '+' was deprecated in macOS 26.0: Use string interpolation on `Text` instead: `Text("Hello \(name)")` [#DeprecatedDeclaration]
283 |                 + Text(id).italic().foregroundStyle(.tertiary)
284 |         }
285 |         return head + delimiter
    |                     `- warning: '+' was deprecated in macOS 26.0: Use string interpolation on `Text` instead: `Text("Hello \(name)")` [#DeprecatedDeclaration]
286 |             + Text(id).foregroundStyle(CaptureEditorPalette.color(for: .blockID))
287 |     }

/private/tmp/bob-mac-capture-typecheck.W3yiJN/Sources/BobMacCapture/CapturePullInLinkBand.swift:417:13: warning: '+' was deprecated in macOS 26.0: Use string interpolation on `Text` instead: `Text("Hello \(name)")` [#DeprecatedDeclaration]
415 |             .foregroundStyle(Color.accentColor)
416 |             .fontWeight(.semibold)
417 |             + Text(after)
    |             `- warning: '+' was deprecated in macOS 26.0: Use string interpolation on `Text` instead: `Text("Hello \(name)")` [#DeprecatedDeclaration]
418 |     }
419 | 

/private/tmp/bob-mac-capture-typecheck.W3yiJN/Sources/BobMacCapture/CapturePullInLinkBand.swift:414:13: warning: '+' was deprecated in macOS 26.0: Use string interpolation on `Text` instead: `Text("Hello \(name)")` [#DeprecatedDeclaration]
412 |         let after = String(primary[upper..<primary.endIndex])
413 |         return Text(before)
414 |             + Text(hit)
    |             `- warning: '+' was deprecated in macOS 26.0: Use string interpolation on `Text` instead: `Text("Hello \(name)")` [#DeprecatedDeclaration]
415 |             .foregroundStyle(Color.accentColor)
416 |             .fontWeight(.semibold)

/private/tmp/bob-mac-capture-typecheck.W3yiJN/Sources/BobMacCapture/CapturePullInRecallBand.swift:167:13: warning: '+' was deprecated in macOS 26.0: Use string interpolation on `Text` instead: `Text("Hello \(name)")` [#DeprecatedDeclaration]
165 |             .foregroundStyle(Color.accentColor)
166 |             .fontWeight(.semibold)
167 |             + Text(after)
    |             `- warning: '+' was deprecated in macOS 26.0: Use string interpolation on `Text` instead: `Text("Hello \(name)")` [#DeprecatedDeclaration]
168 |             .foregroundStyle(isSelected ? Color.primary : Color.secondary)
169 |     }

/private/tmp/bob-mac-capture-typecheck.W3yiJN/Sources/BobMacCapture/CapturePullInRecallBand.swift:164:13: warning: '+' was deprecated in macOS 26.0: Use string interpolation on `Text` instead: `Text("Hello \(name)")` [#DeprecatedDeclaration]
162 |         return Text(before)
163 |             .foregroundStyle(isSelected ? Color.primary : Color.secondary)
164 |             + Text(hit)
    |             `- warning: '+' was deprecated in macOS 26.0: Use string interpolation on `Text` instead: `Text("Hello \(name)")` [#DeprecatedDeclaration]
165 |             .foregroundStyle(Color.accentColor)
166 |             .fontWeight(.semibold)

/private/tmp/bob-mac-capture-typecheck.W3yiJN/Sources/BobMacCapture/CaptureShowRefreshWindow.swift:15:51: warning: main actor-isolated static property 'pullThrottleInterval' can not be referenced from a nonisolated context; this is an error in the Swift 6 language mode
13 | /// `RefsLibrary.pullThrottleInterval` so Capture and Refs use one constant.
14 | enum CaptureShowRefreshWindow {
15 |     static let pullThrottleInterval = RefsLibrary.pullThrottleInterval
   |                                                   `- warning: main actor-isolated static property 'pullThrottleInterval' can not be referenced from a nonisolated context; this is an error in the Swift 6 language mode
16 | 
17 |     /// Show-triggered refreshes skip when the last spawn started inside

/private/tmp/bob-mac-capture-typecheck.W3yiJN/Sources/BobMacCapture/Refs/RefsLibrary.swift:173:23: note: static property declared here
 171 | 
 172 |     /// Minimum seconds between panel-open pulls on the `refs-pull` lane.
 173 |     public static let pullThrottleInterval: TimeInterval = 5
     |                       `- note: static property declared here
 174 | 
 175 |     private var fetcher: RefsFetching?

/private/tmp/bob-mac-capture-typecheck.W3yiJN/Sources/BobMacCapture/CaptureTargetsRefreshGate.swift:9:42: warning: converting non-Sendable function value to '@Sendable () -> Date' may introduce data races
 7 | struct CaptureTargetsRefreshGate: Sendable {
 8 |     var lastStartedAt: Date?
 9 |     var now: @Sendable () -> Date = Date.init
   |                                          `- warning: converting non-Sendable function value to '@Sendable () -> Date' may introduce data races
10 | 
11 |     /// Returns true when the refresh should run, recording the start.

/private/tmp/bob-mac-capture-typecheck.W3yiJN/Sources/BobMacCapture/CaptureTaskTypeMenuView.swift:223:25: warning: '+' was deprecated in macOS 26.0: Use string interpolation on `Text` instead: `Text("Hello \(name)")` [#DeprecatedDeclaration]
221 |             chunk = chunk.underline()
222 |         }
223 |         result = result + chunk
    |                         `- warning: '+' was deprecated in macOS 26.0: Use string interpolation on `Text` instead: `Text("Hello \(name)")` [#DeprecatedDeclaration]
224 |         index = end
225 |     }

/private/tmp/bob-mac-capture-typecheck.W3yiJN/Sources/BobMacCapture/CaptureTransferFailureCardView.swift:129:17: warning: '+' was deprecated in macOS 26.0: Use string interpolation on `Text` instead: `Text("Hello \(name)")` [#DeprecatedDeclaration]
127 |             result =
128 |                 result
129 |                 + Text(String(characters[lower..<upper]))
    |                 `- warning: '+' was deprecated in macOS 26.0: Use string interpolation on `Text` instead: `Text("Hello \(name)")` [#DeprecatedDeclaration]
130 |                 .foregroundColor(formColor(segment.part))
131 |         }

/private/tmp/bob-mac-capture-typecheck.W3yiJN/Sources/BobMacCapture/RecordNotePreviewView.swift:521:17: warning: '+' was deprecated in macOS 26.0: Use string interpolation on `Text` instead: `Text("Hello \(name)")` [#DeprecatedDeclaration]
519 |             (lead
520 |                 + Text(" — ").foregroundStyle(.secondary)
521 |                 + Text(
    |                 `- warning: '+' was deprecated in macOS 26.0: Use string interpolation on `Text` instead: `Text("Hello \(name)")` [#DeprecatedDeclaration]
522 |                     CapturePickerRichText.displayText(
523 |                         parsed.text,

/private/tmp/bob-mac-capture-typecheck.W3yiJN/Sources/BobMacCapture/RecordNotePreviewView.swift:520:17: warning: '+' was deprecated in macOS 26.0: Use string interpolation on `Text` instead: `Text("Hello \(name)")` [#DeprecatedDeclaration]
518 |             )
519 |             (lead
520 |                 + Text(" — ").foregroundStyle(.secondary)
    |                 `- warning: '+' was deprecated in macOS 26.0: Use string interpolation on `Text` instead: `Text("Hello \(name)")` [#DeprecatedDeclaration]
521 |                 + Text(
522 |                     CapturePickerRichText.displayText(

/private/tmp/bob-mac-capture-typecheck.W3yiJN/Sources/BobMacCapture/RecordNotePreviewView.swift:574:25: warning: '+' was deprecated in macOS 26.0: Use string interpolation on `Text` instead: `Text("Hello \(name)")` [#DeprecatedDeclaration]
572 |                     (lead
573 |                         + Text(" — ").foregroundStyle(.secondary)
574 |                         + Text(
    |                         `- warning: '+' was deprecated in macOS 26.0: Use string interpolation on `Text` instead: `Text("Hello \(name)")` [#DeprecatedDeclaration]
575 |                             CapturePickerRichText.displayText(
576 |                                 parsed.text,

/private/tmp/bob-mac-capture-typecheck.W3yiJN/Sources/BobMacCapture/RecordNotePreviewView.swift:573:25: warning: '+' was deprecated in macOS 26.0: Use string interpolation on `Text` instead: `Text("Hello \(name)")` [#DeprecatedDeclaration]
571 |                     )
572 |                     (lead
573 |                         + Text(" — ").foregroundStyle(.secondary)
    |                         `- warning: '+' was deprecated in macOS 26.0: Use string interpolation on `Text` instead: `Text("Hello \(name)")` [#DeprecatedDeclaration]
574 |                         + Text(
575 |                             CapturePickerRichText.displayText(

/private/tmp/bob-mac-capture-typecheck.W3yiJN/Sources/BobMacCapture/RecordNotePreviewView.swift:621:9: warning: '+' was deprecated in macOS 26.0: Use string interpolation on `Text` instead: `Text("Hello \(name)")` [#DeprecatedDeclaration]
619 |     guard let actor else { return stampText }
620 |     return stampText
621 |         + Text(" · 🤖 \(actor)")
    |         `- warning: '+' was deprecated in macOS 26.0: Use string interpolation on `Text` instead: `Text("Hello \(name)")` [#DeprecatedDeclaration]
622 |         .font(actorFont)
623 |         .foregroundStyle(.tertiary)

/private/tmp/bob-mac-capture-typecheck.W3yiJN/Sources/BobMacCapture/Refs/RefsAnnotationImages.swift:188:34: warning: main actor-isolated static property 'defaultByteLimit' can not be referenced from a nonisolated context; this is an error in the Swift 6 language mode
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

/private/tmp/bob-mac-capture-typecheck.W3yiJN/Sources/BobMacCapture/Refs/RefsCopyCardView.swift:771:13: warning: '+' was deprecated in macOS 26.0: Use string interpolation on `Text` instead: `Text("Hello \(name)")` [#DeprecatedDeclaration]
 769 |             .foregroundStyle(.secondary)
 770 |             + Text("●").foregroundStyle(Color.accentColor)
 771 |             + Text(String(row.preview[range.upperBound...]))
     |             `- warning: '+' was deprecated in macOS 26.0: Use string interpolation on `Text` instead: `Text("Hello \(name)")` [#DeprecatedDeclaration]
 772 |                 .foregroundStyle(.secondary)
 773 |     }

/private/tmp/bob-mac-capture-typecheck.W3yiJN/Sources/BobMacCapture/Refs/RefsCopyCardView.swift:770:13: warning: '+' was deprecated in macOS 26.0: Use string interpolation on `Text` instead: `Text("Hello \(name)")` [#DeprecatedDeclaration]
 768 |         return Text(String(row.preview[..<range.lowerBound]))
 769 |             .foregroundStyle(.secondary)
 770 |             + Text("●").foregroundStyle(Color.accentColor)
     |             `- warning: '+' was deprecated in macOS 26.0: Use string interpolation on `Text` instead: `Text("Hello \(name)")` [#DeprecatedDeclaration]
 771 |             + Text(String(row.preview[range.upperBound...]))
 772 |                 .foregroundStyle(.secondary)

/private/tmp/bob-mac-capture-typecheck.W3yiJN/Sources/BobMacCapture/Refs/RefsInspectorLoader.swift:156:21: warning: converting non-Sendable function value to '@Sendable (URL) async -> RefsPDFIntrinsics' may introduce data races
154 |                 .appendingPathComponent("org.bobs.bob-mac-capture/refs")
155 |         }
156 |         self.reader = reader ?? Self.readIntrinsics
    |                     `- warning: converting non-Sendable function value to '@Sendable (URL) async -> RefsPDFIntrinsics' may introduce data races
157 |     }
158 | 

/private/tmp/bob-mac-capture-typecheck.W3yiJN/Sources/BobMacCapture/Refs/RefsLibrary.swift:852:23: warning: result of call to 'refreshAndWait(reason:)' is unused [#no-usage]
 850 |                 notePath: notePath, route: route, dryRun: false)
 851 |             if shouldReconcileUncertainWrite(wroteFiles: response.wroteFiles) {
 852 |                 await refreshAndWait(reason: .reparent)
     |                       `- warning: result of call to 'refreshAndWait(reason:)' is unused [#no-usage]
 853 |             }
 854 |             return response

/private/tmp/bob-mac-capture-typecheck.W3yiJN/Sources/BobMacCapture/Refs/RefsLibrary.swift:857:23: warning: result of call to 'refreshAndWait(reason:)' is unused [#no-usage]
 855 |         } catch {
 856 |             if shouldReconcileUncertainWrite(error: error) {
 857 |                 await refreshAndWait(reason: .reparent)
     |                       `- warning: result of call to 'refreshAndWait(reason:)' is unused [#no-usage]
 858 |             }
 859 |             throw error

/private/tmp/bob-mac-capture-typecheck.W3yiJN/Sources/BobMacCapture/Refs/RefsLibrary.swift:876:23: warning: result of call to 'refreshAndWait(reason:)' is unused [#no-usage]
 874 |             let response = try await fetcher.moveBack(command)
 875 |             if shouldReconcileUncertainWrite(wroteFiles: response.wroteFiles) {
 876 |                 await refreshAndWait(reason: .reparent)
     |                       `- warning: result of call to 'refreshAndWait(reason:)' is unused [#no-usage]
 877 |             }
 878 |             return response

/private/tmp/bob-mac-capture-typecheck.W3yiJN/Sources/BobMacCapture/Refs/RefsLibrary.swift:881:23: warning: result of call to 'refreshAndWait(reason:)' is unused [#no-usage]
 879 |         } catch {
 880 |             if shouldReconcileUncertainWrite(error: error) {
 881 |                 await refreshAndWait(reason: .reparent)
     |                       `- warning: result of call to 'refreshAndWait(reason:)' is unused [#no-usage]
 882 |             }
 883 |             throw error

/private/tmp/bob-mac-capture-typecheck.W3yiJN/Sources/BobMacCapture/Refs/RefsLibrary.swift:911:27: warning: expression of type 'Bool' is unused [#no-usage]
 909 |     private func refreshSnapshotAfterRename() async {
 910 |         while let current = snapshotTask {
 911 |             await current.value
     |                           `- warning: expression of type 'Bool' is unused [#no-usage]
 912 |         }
 913 |         watcherRefreshDirty = false

/private/tmp/bob-mac-capture-typecheck.W3yiJN/Sources/BobMacCapture/Refs/RefsLibrary.swift:916:27: warning: expression of type 'Bool' is unused [#no-usage]
 914 |         refreshSnapshot(reason: .manual)
 915 |         while let current = snapshotTask {
 916 |             await current.value
     |                           `- warning: expression of type 'Bool' is unused [#no-usage]
 917 |         }
 918 |     }

/private/tmp/bob-mac-capture-typecheck.W3yiJN/Sources/BobMacCapture/Refs/RefsLibrary.swift:1182:27: warning: expression of type 'Bool' is unused [#no-usage]
1180 |     private func runPostScanRefresh() async {
1181 |         while let current = snapshotTask {
1182 |             await current.value
     |                           `- warning: expression of type 'Bool' is unused [#no-usage]
1183 |             if snapshotTask == nil {
1184 |                 break

/private/tmp/bob-mac-capture-typecheck.W3yiJN/Sources/BobMacCapture/Refs/RefsLibrary.swift:1190:27: warning: expression of type 'Bool' is unused [#no-usage]
1188 |         refresh(reason: .scan)
1189 |         while let current = snapshotTask {
1190 |             await current.value
     |                           `- warning: expression of type 'Bool' is unused [#no-usage]
1191 |             if snapshotTask == nil {
1192 |                 break

/private/tmp/bob-mac-capture-typecheck.W3yiJN/Sources/BobMacCapture/Refs/RefsLibrary.swift:1301:24: warning: no 'async' operations occur within 'await' expression
1299 |             },
1300 |             onFailure: { [weak self] message in
1301 |                 Task { await self?.watcherFailed(message) }
     |                        `- warning: no 'async' operations occur within 'await' expression
1302 |             }
1303 |         )

/private/tmp/bob-mac-capture-typecheck.W3yiJN/Sources/BobMacCapture/Refs/RefsListView.swift:310:27: warning: main actor-isolated property 'selectedID' can not be referenced from a Sendable closure
308 |                 // rows report nil, which never clears the current rect.
309 |                 .onGeometryChange(for: CGRect?.self) { proxy in
310 |                     model.selectedID == id
    |                           `- warning: main actor-isolated property 'selectedID' can not be referenced from a Sendable closure
311 |                         ? proxy.frame(in: .named("refsPanel")) : nil
312 |                 } action: { rect in

/private/tmp/bob-mac-capture-typecheck.W3yiJN/Sources/BobMacCapture/Refs/RefsPanelModel.swift:554:40: note: property declared here
 552 |         return tabsFilter && tabsListing?.tabs[id] != nil
 553 |     }
 554 |     @Published public private(set) var selectedID: String? {
     |                                        `- note: property declared here
 555 |         didSet {
 556 |             if panelIsVisible(), let selectedID {

/private/tmp/bob-mac-capture-typecheck.W3yiJN/Sources/BobMacCapture/Refs/RefsListView.swift:358:23: warning: main actor-isolated property 'selectedID' can not be referenced from a Sendable closure
356 |             .transition(removalTransition)
357 |             .onGeometryChange(for: CGRect?.self) { proxy in
358 |                 model.selectedID == id
    |                       `- warning: main actor-isolated property 'selectedID' can not be referenced from a Sendable closure
359 |                     ? proxy.frame(in: .named("refsPanel")) : nil
360 |             } action: { rect in

/private/tmp/bob-mac-capture-typecheck.W3yiJN/Sources/BobMacCapture/Refs/RefsPanelModel.swift:554:40: note: property declared here
 552 |         return tabsFilter && tabsListing?.tabs[id] != nil
 553 |     }
 554 |     @Published public private(set) var selectedID: String? {
     |                                        `- note: property declared here
 555 |         didSet {
 556 |             if panelIsVisible(), let selectedID {

/private/tmp/bob-mac-capture-typecheck.W3yiJN/Sources/BobMacCapture/Refs/RefsPanelModel.swift:264:13: warning: variable 'configuration' was never mutated; consider changing to 'let' constant
 262 |         completion: @escaping (Error?) -> Void
 263 |     ) {
 264 |         var configuration = NSWorkspace.OpenConfiguration()
     |             `- warning: variable 'configuration' was never mutated; consider changing to 'let' constant
 265 |         configuration.activates = true
 266 |         NSWorkspace.shared.open(

/private/tmp/bob-mac-capture-typecheck.W3yiJN/Sources/BobMacCapture/Refs/RefsPanelModel.swift:313:13: warning: variable 'configuration' was never mutated; consider changing to 'let' constant
 311 | 
 312 |     public func openWithDefaultApp(_ url: URL, completion: @escaping (Error?) -> Void) {
 313 |         var configuration = NSWorkspace.OpenConfiguration()
     |             `- warning: variable 'configuration' was never mutated; consider changing to 'let' constant
 314 |         configuration.activates = true
 315 |         NSWorkspace.shared.open(url, configuration: configuration) { _, error in

/private/tmp/bob-mac-capture-typecheck.W3yiJN/Sources/BobMacCapture/Refs/RefsPanelModel.swift:1091:20: warning: no 'async' operations occur within 'await' expression
1089 |         }.store(in: &subscriptions)
1090 |         library.$refreshState.sink { [weak self] _ in
1091 |             Task { await self?.refreshStateDidChange() }
     |                    `- warning: no 'async' operations occur within 'await' expression
1092 |         }.store(in: &subscriptions)
1093 |         library.onScanStarted = { [weak self] origin, isFollowUp in

/private/tmp/bob-mac-capture-typecheck.W3yiJN/Sources/BobMacCapture/Refs/RefsPanelModel.swift:3467:27: warning: reference to captured var 'self' in concurrently-executing code; this is an error in the Swift 6 language mode [#SendableClosureCaptures]
3465 |             if !slot.isCurrent(worker) { return ReparentPreviewDrainTick.stop }
3466 |             return await ReparentPreviewMainHop.run { () -> ReparentPreviewDrainTick in
3467 |                 guard let self else { return .stop }
     |                           `- warning: reference to captured var 'self' in concurrently-executing code; this is an error in the Swift 6 language mode [#SendableClosureCaptures]
3468 |                 return self.takeReparentPreviewDrainTick(
3469 |                     token: token, workerID: workerID, worker: worker)

/private/tmp/bob-mac-capture-typecheck.W3yiJN/Sources/BobMacCapture/Refs/RefsPanelModel.swift:3484:35: warning: reference to captured var 'self' in concurrently-executing code; this is an error in the Swift 6 language mode [#SendableClosureCaptures]
3482 |                 { [weak self] response, request in
3483 |                     await ReparentPreviewMainHop.run {
3484 |                         guard let self, slot.isCurrent(worker),
     |                                   `- warning: reference to captured var 'self' in concurrently-executing code; this is an error in the Swift 6 language mode [#SendableClosureCaptures]
3485 |                             self.ownsReparentPreviewWorker(
3486 |                                 workerID: workerID, worker: worker)

/private/tmp/bob-mac-capture-typecheck.W3yiJN/Sources/BobMacCapture/Refs/RefsPanelModel.swift:3498:35: warning: reference to captured var 'self' in concurrently-executing code; this is an error in the Swift 6 language mode [#SendableClosureCaptures]
3496 |                 { [weak self] problem, request in
3497 |                     await ReparentPreviewMainHop.run {
3498 |                         guard let self, slot.isCurrent(worker),
     |                                   `- warning: reference to captured var 'self' in concurrently-executing code; this is an error in the Swift 6 language mode [#SendableClosureCaptures]
3499 |                             self.ownsReparentPreviewWorker(
3500 |                                 workerID: workerID, worker: worker)

/private/tmp/bob-mac-capture-typecheck.W3yiJN/Sources/BobMacCapture/Refs/RefsPanelModel.swift:4565:21: warning: no 'async' operations occur within 'await' expression
4563 |             opener.openWithDefaultApp(request.url) { [weak self] error in
4564 |                 Task {
4565 |                     await self?.finishLinkOpen(request, error: error)
     |                     `- warning: no 'async' operations occur within 'await' expression
4566 |                 }
4567 |             }

/private/tmp/bob-mac-capture-typecheck.W3yiJN/Sources/BobMacCapture/Refs/RefsPanelModel.swift:5104:13: warning: result of call to 'openSelected' is unused [#no-usage]
5102 |             openWithDefaultApp(item)
5103 |         case .note, .reveal, .task:
5104 |             openSelected(pending.target)
     |             `- warning: result of call to 'openSelected' is unused [#no-usage]
5105 |         }
5106 |     }

/private/tmp/bob-mac-capture-typecheck.W3yiJN/Sources/BobMacCapture/Refs/RefsPanelModel.swift:5153:17: warning: no 'async' operations occur within 'await' expression
5151 |         opener.openInHighlights(closed.url, app: app) { [weak self] error in
5152 |             Task {
5153 |                 await self?.finishClosedTabOpen(closed, error: error)
     |                 `- warning: no 'async' operations occur within 'await' expression
5154 |             }
5155 |         }

/private/tmp/bob-mac-capture-typecheck.W3yiJN/Sources/BobMacCapture/Refs/RefsPanelModel.swift:5180:17: warning: no 'async' operations occur within 'await' expression
5178 |         opener.openWithDefaultApp(closed.url) { [weak self] error in
5179 |             Task {
5180 |                 await self?.finishClosedTabDefaultAppOpen(closed, error: error)
     |                 `- warning: no 'async' operations occur within 'await' expression
5181 |             }
5182 |         }

/private/tmp/bob-mac-capture-typecheck.W3yiJN/Sources/BobMacCapture/Refs/RefsPanelModel.swift:5249:17: warning: no 'async' operations occur within 'await' expression
5247 |         opener.openInHighlights(pdf, app: app) { [weak self] error in
5248 |             Task {
5249 |                 await self?.finishHighlightsOpen(
     |                 `- warning: no 'async' operations occur within 'await' expression
5250 |                     itemID: item.id,
5251 |                     title: item.title.text,

/private/tmp/bob-mac-capture-typecheck.W3yiJN/Sources/BobMacCapture/Refs/RefsPanelModel.swift:5280:17: warning: no 'async' operations occur within 'await' expression
5278 |         opener.openWithDefaultApp(pdf) { [weak self] error in
5279 |             Task {
5280 |                 await self?.finishDefaultAppOpen(
     |                 `- warning: no 'async' operations occur within 'await' expression
5281 |                     itemID: item.id,
5282 |                     title: item.title.text,

/private/tmp/bob-mac-capture-typecheck.W3yiJN/Sources/BobMacCapture/SimilarTasksBandView.swift:330:26: warning: '+' was deprecated in macOS 26.0: Use string interpolation on `Text` instead: `Text("Hello \(name)")` [#DeprecatedDeclaration]
328 |                 part = part.fontWeight(.semibold)
329 |             }
330 |             return soFar + part
    |                          `- warning: '+' was deprecated in macOS 26.0: Use string interpolation on `Text` instead: `Text("Hello \(name)")` [#DeprecatedDeclaration]
331 |         }
332 |     }

/private/tmp/bob-mac-capture-typecheck.W3yiJN/Sources/BobMacCapture/SnoozeWakeAcceptanceProbe.swift:250:13: warning: main actor-isolated static property 'darwinName' can not be referenced from a nonisolated context; this is an error in the Swift 6 language mode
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

/private/tmp/bob-mac-capture-typecheck.W3yiJN/Sources/BobMacCapture/SnoozeWakeBeaconStore.swift:28:17: warning: stored property 'defaults' of 'Sendable'-conforming class 'SnoozeWakeBeaconStore' has non-Sendable type 'UserDefaults'; this is an error in the Swift 6 language mode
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

/private/tmp/bob-mac-capture-typecheck.W3yiJN/Sources/BobMacCapture/SnoozeWakeHUD.swift:613:19: warning: assuming you mean 'Optional<NSWindow.SharingType>.none'; did you mean 'NSWindow.SharingType.none' instead?
 611 |         let sharing: String = {
 612 |             switch created?.sharingType {
 613 |             case .none: return "none"
     |                   |- warning: assuming you mean 'Optional<NSWindow.SharingType>.none'; did you mean 'NSWindow.SharingType.none' instead?
     |                   |- note: use 'nil' to silence this warning
     |                   `- note: use 'none?' instead
 614 |             case .readOnly: return "readOnly"
 615 |             case .readWrite: return "readWrite"

/private/tmp/bob-mac-capture-typecheck.W3yiJN/Sources/BobMacCapture/SnoozeWakeHUD.swift:615:19: warning: 'readWrite' was deprecated in macOS 15.0: Use NSWindowSharingReadOnly instead [#DeprecatedDeclaration]
 613 |             case .none: return "none"
 614 |             case .readOnly: return "readOnly"
 615 |             case .readWrite: return "readWrite"
     |                   `- warning: 'readWrite' was deprecated in macOS 15.0: Use NSWindowSharingReadOnly instead [#DeprecatedDeclaration]
 616 |             default: return "unknown"
 617 |             }

/private/tmp/bob-mac-capture-typecheck.W3yiJN/Sources/BobMacCapture/SnoozeWakeHUD.swift:615:19: warning: 'readWrite' was deprecated in macOS 15.0: Use NSWindowSharingReadOnly instead [#DeprecatedDeclaration]
 613 |             case .none: return "none"
 614 |             case .readOnly: return "readOnly"
 615 |             case .readWrite: return "readWrite"
     |                   `- warning: 'readWrite' was deprecated in macOS 15.0: Use NSWindowSharingReadOnly instead [#DeprecatedDeclaration]
 616 |             default: return "unknown"
 617 |             }

/private/tmp/bob-mac-capture-typecheck.W3yiJN/Sources/BobMacCapture/SnoozeWakeHUD.swift:962:10: warning: 'onChange(of:perform:)' was deprecated in macOS 14.0: Use `onChange` with a two or zero parameter action closure instead. [#DeprecatedDeclaration]
 960 |             }
 961 |         }
 962 |         .onChange(of: state.batch.wakeID) { _ in
     |          `- warning: 'onChange(of:perform:)' was deprecated in macOS 14.0: Use `onChange` with a two or zero parameter action closure instead. [#DeprecatedDeclaration]
 963 |             if !reduceMotion {
 964 |                 animationTick.toggle()

/private/tmp/bob-mac-capture-typecheck.W3yiJN/Sources/BobMacCapture/SnoozeWakeHUD.swift:986:46: warning: '+' was deprecated in macOS 26.0: Use string interpolation on `Text` instead: `Text("Hello \(name)")` [#DeprecatedDeclaration]
 984 |         {
 985 |             return Text("woke \(time) · in \(destination) · ")
 986 |                 .foregroundStyle(.secondary) + budgetView
     |                                              `- warning: '+' was deprecated in macOS 26.0: Use string interpolation on `Text` instead: `Text("Hello \(name)")` [#DeprecatedDeclaration]
 987 |         }
 988 |         return Text("woke \(time) · ").foregroundStyle(.secondary) + budgetView

/private/tmp/bob-mac-capture-typecheck.W3yiJN/Sources/BobMacCapture/SnoozeWakeHUD.swift:988:69: warning: '+' was deprecated in macOS 26.0: Use string interpolation on `Text` instead: `Text("Hello \(name)")` [#DeprecatedDeclaration]
 986 |                 .foregroundStyle(.secondary) + budgetView
 987 |         }
 988 |         return Text("woke \(time) · ").foregroundStyle(.secondary) + budgetView
     |                                                                    `- warning: '+' was deprecated in macOS 26.0: Use string interpolation on `Text` instead: `Text("Hello \(name)")` [#DeprecatedDeclaration]
 989 |     }
 990 | 

/private/tmp/bob-mac-capture-typecheck.W3yiJN/Sources/BobMacCapture/SnoozeWakeHandledStore.swift:13:17: warning: stored property 'defaults' of 'Sendable'-conforming class 'SnoozeWakeHandledStore' has non-Sendable type 'UserDefaults'; this is an error in the Swift 6 language mode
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

/private/tmp/bob-mac-capture-typecheck.W3yiJN/Sources/BobMacCapture/SnoozeWakeObserver.swift:65:17: warning: no 'async' operations occur within 'await' expression
 63 |         token = register { [weak self] in
 64 |             Task { @MainActor in
 65 |                 await self?.handleEvent()
    |                 `- warning: no 'async' operations occur within 'await' expression
 66 |             }
 67 |         }

/private/tmp/bob-mac-capture-typecheck.W3yiJN/Sources/BobMacCapture/SnoozeWakePresenceSource.swift:143:27: warning: main actor-isolated property 'onLifecycleChange' can not be referenced from a Sendable closure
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

/private/tmp/bob-mac-capture-typecheck.W3yiJN/Sources/BobMacCapture/SnoozeWakePresenceSource.swift:144:27: warning: main actor-isolated property 'onChange' can not be referenced from a Sendable closure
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

/private/tmp/bob-mac-capture-typecheck.W3yiJN/Sources/BobMacCapture/SnoozeWakePresenceSource.swift:167:23: warning: main actor-isolated property 'screenLocked' can not be mutated from a Sendable closure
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

/private/tmp/bob-mac-capture-typecheck.W3yiJN/Sources/BobMacCapture/SnoozeWakePresenceSource.swift:168:23: warning: main actor-isolated property 'onLifecycleChange' can not be referenced from a Sendable closure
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

/private/tmp/bob-mac-capture-typecheck.W3yiJN/Sources/BobMacCapture/SnoozeWakePresenceSource.swift:169:23: warning: main actor-isolated property 'onChange' can not be referenced from a Sendable closure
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

/private/tmp/bob-mac-capture-typecheck.W3yiJN/Sources/BobMacCapture/SnoozeWakePresenceSource.swift:175:23: warning: main actor-isolated property 'screenLocked' can not be mutated from a Sendable closure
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

/private/tmp/bob-mac-capture-typecheck.W3yiJN/Sources/BobMacCapture/SnoozeWakePresenceSource.swift:176:23: warning: main actor-isolated property 'onLifecycleChange' can not be referenced from a Sendable closure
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

/private/tmp/bob-mac-capture-typecheck.W3yiJN/Sources/BobMacCapture/SnoozeWakePresenceSource.swift:177:23: warning: main actor-isolated property 'onChange' can not be referenced from a Sendable closure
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

[#DeprecatedDeclaration]: <https://docs.swift.org/compiler/documentation/diagnostics/deprecated-declaration>
[#SendableClosureCaptures]: <https://docs.swift.org/compiler/documentation/diagnostics/sendable-closure-captures>
[7/9] Write Objects.LinkFileList
[8/9] Linking BobMacCapture
Build of product 'BobMacCapture' complete! (308.01s)
/tmp/bob-mac-capture-typecheck.W3yiJN/.build/bundle/Bob Mac Capture.app/Contents/MacOS/BobMacCapture: replacing existing signature
/tmp/bob-mac-capture-typecheck.W3yiJN/.build/bundle/Bob Mac Capture.app: replacing existing signature
/tmp/bob-mac-capture-typecheck.W3yiJN/.build/bundle/Bob Mac Capture.app
zsh:1: command not found: just
failed  exit=127  duration=312646ms

