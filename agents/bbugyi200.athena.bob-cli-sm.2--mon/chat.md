# Chat History - ace-run (bob-cli-sm.2--mon)

- **TIMESTAMP:** 2026-12-01 11:33:04 EST
- **MODEL:** muse/muse-spark-1.3-contributor
- **AGENT:** bob-cli-sm.2--mon

## Prompt

sase monitor start --command 'SCRATCH=/tmp/bob-mac-capture-sm2; LINK=sase/repos/linked/bob-mac-capture; rsync -a --delete --exclude=.build --exclude=.git --exclude=.swiftpm "$LINK/" mac:"$SCRATCH/" && ssh mac "cd $SCRATCH && ./Scripts/bundle.sh && just typecheck-tests; rc=$?; cd /tmp && rm -rf $SCRATCH; exit $rc" && (cd "$LINK" && ./Scripts/macos-ci-check)' --reason 'macOS gates for bob-cli-sm.2: mac scratch build, typecheck, precommit CI'

## Response

sase tool run 63d68d6b19494f0c8d7f4667a5791e5f
Building for production...
[0/6] Write sources
[3/6] Write swift-version--1AB21518FC5DEDBE.txt
[5/7] Compiling CaptureCore ActiveTaskPickerPresentation.swift
/private/tmp/bob-mac-capture-sm2/Sources/CaptureCore/BobExecutableResolver.swift:4:16: warning: stored property 'fileManager' of 'Sendable'-conforming struct 'BobExecutableResolver' has non-Sendable type 'FileManager'; this is an error in the Swift 6 language mode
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

/private/tmp/bob-mac-capture-sm2/Sources/CaptureCore/CanceledDraftStashStore.swift:46:17: warning: stored property 'fileManager' of 'Sendable'-conforming struct 'FileCanceledDraftStashStore' has non-Sendable type 'FileManager'; this is an error in the Swift 6 language mode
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

/private/tmp/bob-mac-capture-sm2/Sources/CaptureCore/CaptureAgendaLayout.swift:332:13: warning: variable 'calendar' was never mutated; consider changing to 'let' constant
330 |             return nil
331 |         }
332 |         var calendar = calendar
    |             `- warning: variable 'calendar' was never mutated; consider changing to 'let' constant
333 |         let components = DateComponents(
334 |             year: year,

/private/tmp/bob-mac-capture-sm2/Sources/CaptureCore/CaptureAliasTip.swift:498:52: warning: converting non-Sendable function value to '@Sendable () -> Date' may introduce data races
496 |     public init(
497 |         defaults: UserDefaults = .standard,
498 |         now: @escaping @Sendable () -> Date = Date.init
    |                                                    `- warning: converting non-Sendable function value to '@Sendable () -> Date' may introduce data races
499 |     ) {
500 |         self.defaults = defaults

/private/tmp/bob-mac-capture-sm2/Sources/CaptureCore/CaptureMergeInPresentation.swift:64:53: warning: string interpolation produces a debug description for an optional value; did you mean to make this explicit?
 62 |         let hasEnrichedMerge = merges.contains { $0.statusName != nil }
 63 |         sourceRows = merges.map { merge in
 64 |             let stableID = "\(merge.source.path)#^\(merge.source.blockID)"
    |                                                     |            |- note: provide a default value to avoid this warning
    |                                                     |            `- note: use 'String(describing:)' to silence this warning
    |                                                     `- warning: string interpolation produces a debug description for an optional value; did you mean to make this explicit?
 65 |             if hasEnrichedMerge, merge.statusName != nil {
 66 |                 let movedText: String

/private/tmp/bob-mac-capture-sm2/Sources/CaptureCore/CaptureModels.swift:11030:13: warning: no calls to throwing functions occur within 'try' expression
11028 |         let container = try decoder.singleValueContainer()
11029 |         // Explicit null has no value; treat it as absent.
11030 |         if (try? container.decodeNil()) == true {
      |             `- warning: no calls to throwing functions occur within 'try' expression
11031 |             throw DecodingError.valueNotFound(
11032 |                 CaptureThemeSuggestion.self,

/private/tmp/bob-mac-capture-sm2/Sources/CaptureCore/MeetingNotesSession.swift:334:17: warning: no 'async' operations occur within 'await' expression
332 |             do {
333 |                 let result = try await process.meetingNotesFile(request)
334 |                 await self?.receiveWrite(result, session: token)
    |                 `- warning: no 'async' operations occur within 'await' expression
335 |             } catch {
336 |                 await self?.receiveWriteError(error, session: token)

/private/tmp/bob-mac-capture-sm2/Sources/CaptureCore/MeetingNotesSession.swift:336:17: warning: no 'async' operations occur within 'await' expression
334 |                 await self?.receiveWrite(result, session: token)
335 |             } catch {
336 |                 await self?.receiveWriteError(error, session: token)
    |                 `- warning: no 'async' operations occur within 'await' expression
337 |             }
338 |         }

/private/tmp/bob-mac-capture-sm2/Sources/CaptureCore/MeetingNotesSession.swift:375:17: warning: no 'async' operations occur within 'await' expression
373 |             do {
374 |                 let result = try await process.meetingNotesList()
375 |                 await self?.receiveList(result, session: token, list: listToken)
    |                 `- warning: no 'async' operations occur within 'await' expression
376 |             } catch {
377 |                 await self?.receiveListError(error, session: token, list: listToken)

/private/tmp/bob-mac-capture-sm2/Sources/CaptureCore/MeetingNotesSession.swift:377:17: warning: no 'async' operations occur within 'await' expression
375 |                 await self?.receiveList(result, session: token, list: listToken)
376 |             } catch {
377 |                 await self?.receiveListError(error, session: token, list: listToken)
    |                 `- warning: no 'async' operations occur within 'await' expression
378 |             }
379 |         }

/private/tmp/bob-mac-capture-sm2/Sources/CaptureCore/MeetingNotesSession.swift:399:17: warning: no 'async' operations occur within 'await' expression
397 |             do {
398 |                 let result = try await process.meetingNotesPreview(options)
399 |                 await self?.receivePreview(result, options: options, generation: token)
    |                 `- warning: no 'async' operations occur within 'await' expression
400 |             } catch {
401 |                 await self?.receivePreviewError(error, generation: token)

/private/tmp/bob-mac-capture-sm2/Sources/CaptureCore/MeetingNotesSession.swift:401:17: warning: no 'async' operations occur within 'await' expression
399 |                 await self?.receivePreview(result, options: options, generation: token)
400 |             } catch {
401 |                 await self?.receivePreviewError(error, generation: token)
    |                 `- warning: no 'async' operations occur within 'await' expression
402 |             }
403 |         }

/private/tmp/bob-mac-capture-sm2/Sources/CaptureCore/NoteGotoOpenLogStore.swift:105:17: warning: stored property 'fileManager' of 'Sendable'-conforming struct 'NoteGotoOpenLogStore' has non-Sendable type 'FileManager'; this is an error in the Swift 6 language mode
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
/private/tmp/bob-mac-capture-sm2/Sources/RefsCore/RefsRename.swift:17:12: warning: no calls to throwing functions occur within 'try' expression
 15 |     public init(from decoder: Decoder) throws {
 16 |         let container = try decoder.singleValueContainer()
 17 |         if try container.decodeNil() {
    |            `- warning: no calls to throwing functions occur within 'try' expression
 18 |             self = .null
 19 |         } else if let value = try? container.decode(Bool.self) {

/private/tmp/bob-mac-capture-sm2/Sources/RefsCore/RefsStores.swift:43:17: warning: stored property 'fileManager' of 'Sendable'-conforming struct 'RefsSnapshotStore' has non-Sendable type 'FileManager'; this is an error in the Swift 6 language mode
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

/private/tmp/bob-mac-capture-sm2/Sources/RefsCore/RefsStores.swift:184:17: warning: stored property 'fileManager' of 'Sendable'-conforming struct 'RefsOpenLogStore' has non-Sendable type 'FileManager'; this is an error in the Swift 6 language mode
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

/private/tmp/bob-mac-capture-sm2/Sources/RefsCore/RefsStores.swift:378:17: warning: stored property 'fileManager' of 'Sendable'-conforming struct 'RefsNewMarkStore' has non-Sendable type 'FileManager'; this is an error in the Swift 6 language mode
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
/private/tmp/bob-mac-capture-sm2/Sources/BobMacCapture/CaptureAgendaStore.swift:85:70: warning: converting non-Sendable function value to '@Sendable () -> String' may introduce data races
 83 |         processClient: BobProcessClient? = nil,
 84 |         vaultRootPath: String = "",
 85 |         today: @Sendable @escaping () -> String = CaptureAgendaStore.localToday,
    |                                                                      `- warning: converting non-Sendable function value to '@Sendable () -> String' may introduce data races
 86 |         now: @Sendable @escaping () -> Date = { Date() },
 87 |         workspaceCenter: NotificationCenter? = nil,

/private/tmp/bob-mac-capture-sm2/Sources/BobMacCapture/WalkAttentionStore.swift:70:70: warning: converting non-Sendable function value to '@Sendable () -> String' may introduce data races
 68 |         processClient: BobProcessClient? = nil,
 69 |         vaultRootPath: String = "",
 70 |         today: @Sendable @escaping () -> String = CaptureAgendaStore.localToday,
    |                                                                      `- warning: converting non-Sendable function value to '@Sendable () -> String' may introduce data races
 71 |         now: @Sendable @escaping () -> Date = { Date() },
 72 |         debounceInterval: @Sendable @escaping (Bool) -> TimeInterval = {

/private/tmp/bob-mac-capture-sm2/Sources/BobMacCapture/AppDelegate.swift:412:55: warning: use '#selector' instead of explicitly constructing a 'Selector'
 410 |         menu.addItem(redo)
 411 |         menu.addItem(.separator())
 412 |         menu.addItem(NSMenuItem(title: "Cut", action: Selector(("cut:")), keyEquivalent: "x"))
     |                                                       `- warning: use '#selector' instead of explicitly constructing a 'Selector'
 413 |         menu.addItem(NSMenuItem(title: "Copy", action: Selector(("copy:")), keyEquivalent: "c"))
 414 |         menu.addItem(

/private/tmp/bob-mac-capture-sm2/Sources/BobMacCapture/AppDelegate.swift:413:56: warning: use '#selector' instead of explicitly constructing a 'Selector'
 411 |         menu.addItem(.separator())
 412 |         menu.addItem(NSMenuItem(title: "Cut", action: Selector(("cut:")), keyEquivalent: "x"))
 413 |         menu.addItem(NSMenuItem(title: "Copy", action: Selector(("copy:")), keyEquivalent: "c"))
     |                                                        `- warning: use '#selector' instead of explicitly constructing a 'Selector'
 414 |         menu.addItem(
 415 |             NSMenuItem(

/private/tmp/bob-mac-capture-sm2/Sources/BobMacCapture/AppDelegate.swift:422:53: warning: use '#selector' instead of explicitly constructing a 'Selector'
 420 |         )
 421 |         menu.addItem(
 422 |             NSMenuItem(title: "Select All", action: Selector(("selectAll:")), keyEquivalent: "a"))
     |                                                     `- warning: use '#selector' instead of explicitly constructing a 'Selector'
 423 |         return menu
 424 |     }

/private/tmp/bob-mac-capture-sm2/Sources/BobMacCapture/SnoozeNoticeCoordinator.swift:142:44: warning: main actor-isolated static property 'defaultSettleDelaySeconds' can not be referenced from a nonisolated context; this is an error in the Swift 6 language mode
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

/private/tmp/bob-mac-capture-sm2/Sources/BobMacCapture/SnoozeNoticeCoordinator.swift:143:46: warning: main actor-isolated static property 'defaultRetryIntervalSeconds' can not be referenced from a nonisolated context; this is an error in the Swift 6 language mode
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

/private/tmp/bob-mac-capture-sm2/Sources/BobMacCapture/AppDelegate.swift:952:58: warning: main actor-isolated static property 'refsHighlightsAppPathKey' can not be referenced from a nonisolated context; this is an error in the Swift 6 language mode
 950 |     /// off MainActor state.
 951 |     nonisolated static func storedHighlightsAppPath() -> String {
 952 |         UserDefaults.standard.string(forKey: AppSettings.refsHighlightsAppPathKey) ?? ""
     |                                                          `- warning: main actor-isolated static property 'refsHighlightsAppPathKey' can not be referenced from a nonisolated context; this is an error in the Swift 6 language mode
 953 |     }
 954 | 

/private/tmp/bob-mac-capture-sm2/Sources/BobMacCapture/AppSettings.swift:10:16: note: static property declared here
  8 |     /// Defaults key for the Highlights override path, shared with the
  9 |     /// Sendable locator read in AppDelegate.
 10 |     static let refsHighlightsAppPathKey = "refsHighlightsAppPath"
    |                `- note: static property declared here
 11 | 
 12 |     @Published var bobExecutableOverride: String {

/private/tmp/bob-mac-capture-sm2/Sources/BobMacCapture/AppDelegate.swift:1032:62: warning: converting non-Sendable function value to '@Sendable () -> String' may introduce data races
1030 |             library: library,
1031 |             opener: WorkspaceRefsOpener(),
1032 |             highlights: HighlightsLocator(overridePath: Self.storedHighlightsAppPath),
     |                                                              `- warning: converting non-Sendable function value to '@Sendable () -> String' may introduce data races
1033 |             tabs: tabsSession,
1034 |             isAdHocSigned: { signingState == .adHoc }

/private/tmp/bob-mac-capture-sm2/Sources/BobMacCapture/AppDelegate.swift:1354:26: warning: use '#selector' instead of explicitly constructing a 'Selector'
1352 |             return
1353 |         }
1354 |         NSApp.sendAction(Selector(("paste:")), to: nil, from: sender)
     |                          `- warning: use '#selector' instead of explicitly constructing a 'Selector'
1355 |     }
1356 | 

/private/tmp/bob-mac-capture-sm2/Sources/BobMacCapture/AppSettings.swift:352:52: warning: main actor-isolated static property 'refsHighlightsAppPathKey' can not be referenced from a nonisolated context; this is an error in the Swift 6 language mode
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

/private/tmp/bob-mac-capture-sm2/Sources/BobMacCapture/CaptureAgendaDayRibbonView.swift:236:17: warning: variable 'path' was never mutated; consider changing to 'let' constant
234 |             // Off-clock beads keep a dashed outline, preserving the
235 |             // distinction even while running (pink then).
236 |             var path = Path(roundedRect: rect, cornerRadius: 3)
    |                 `- warning: variable 'path' was never mutated; consider changing to 'let' constant
237 |             let color: Color = isRunning ? .pink : PomodoroHomeColor.color(
238 |                 for: session.hue,

/private/tmp/bob-mac-capture-sm2/Sources/BobMacCapture/CaptureAgendaDayRibbonView.swift:250:17: warning: variable 'path' was never mutated; consider changing to 'let' constant
248 |                 ? .pink
249 |                 : PomodoroHomeColor.color(for: session.hue, scheme: colorScheme)
250 |             var path = Path(roundedRect: rect, cornerRadius: 3)
    |                 `- warning: variable 'path' was never mutated; consider changing to 'let' constant
251 |             context.fill(path, with: .color(color.opacity(colorContrast == .increased ? 1 : 0.85)))
252 |         }

/private/tmp/bob-mac-capture-sm2/Sources/BobMacCapture/CaptureAgendaStore.swift:384:25: warning: reference to captured var 'self' in concurrently-executing code; this is an error in the Swift 6 language mode [#SendableClosureCaptures]
382 |                 Task { [weak self] in
383 |                     await MainActor.run {
384 |                         self?.refresh(reason: .wake)
    |                         `- warning: reference to captured var 'self' in concurrently-executing code; this is an error in the Swift 6 language mode [#SendableClosureCaptures]
385 |                     }
386 |                 }

/private/tmp/bob-mac-capture-sm2/Sources/BobMacCapture/CaptureAgendaStore.swift:397:25: warning: reference to captured var 'self' in concurrently-executing code; this is an error in the Swift 6 language mode [#SendableClosureCaptures]
395 |                 Task { [weak self] in
396 |                     await MainActor.run {
397 |                         self?.refresh(reason: .unlock)
    |                         `- warning: reference to captured var 'self' in concurrently-executing code; this is an error in the Swift 6 language mode [#SendableClosureCaptures]
398 |                     }
399 |                 }

/private/tmp/bob-mac-capture-sm2/Sources/BobMacCapture/CaptureAgendaStore.swift:410:25: warning: reference to captured var 'self' in concurrently-executing code; this is an error in the Swift 6 language mode [#SendableClosureCaptures]
408 |                 Task { [weak self] in
409 |                     await MainActor.run {
410 |                         self?.refresh(reason: .dayChanged)
    |                         `- warning: reference to captured var 'self' in concurrently-executing code; this is an error in the Swift 6 language mode [#SendableClosureCaptures]
411 |                     }
412 |                 }

/private/tmp/bob-mac-capture-sm2/Sources/BobMacCapture/CaptureAgendaStore.swift:423:25: warning: reference to captured var 'self' in concurrently-executing code; this is an error in the Swift 6 language mode [#SendableClosureCaptures]
421 |                 Task { [weak self] in
422 |                     await MainActor.run {
423 |                         self?.refresh(reason: .clockChanged)
    |                         `- warning: reference to captured var 'self' in concurrently-executing code; this is an error in the Swift 6 language mode [#SendableClosureCaptures]
424 |                     }
425 |                 }

/private/tmp/bob-mac-capture-sm2/Sources/BobMacCapture/CaptureAgendaView.swift:2002:29: warning: '+' was deprecated in macOS 26.0: Use string interpolation on `Text` instead: `Text("Hello \(name)")` [#DeprecatedDeclaration]
2000 |         for segment in parsed.segments {
2001 |             let slice = String(chars[segment.range])
2002 |             result = result + styledSlice(slice, kind: segment.kind, color: color)
     |                             `- warning: '+' was deprecated in macOS 26.0: Use string interpolation on `Text` instead: `Text("Hello \(name)")` [#DeprecatedDeclaration]
2003 |         }
2004 |         return result.font(base).foregroundStyle(color)

/private/tmp/bob-mac-capture-sm2/Sources/BobMacCapture/CaptureMoveChoiceView.swift:373:13: warning: '+' was deprecated in macOS 26.0: Use string interpolation on `Text` instead: `Text("Hello \(name)")` [#DeprecatedDeclaration]
371 |         return Text(String(title[..<range.lowerBound]))
372 |             + Text(String(title[range])).bold().foregroundColor(.accentColor)
373 |             + Text(String(title[range.upperBound...]))
    |             `- warning: '+' was deprecated in macOS 26.0: Use string interpolation on `Text` instead: `Text("Hello \(name)")` [#DeprecatedDeclaration]
374 |     }
375 | 

/private/tmp/bob-mac-capture-sm2/Sources/BobMacCapture/CaptureMoveChoiceView.swift:372:13: warning: '+' was deprecated in macOS 26.0: Use string interpolation on `Text` instead: `Text("Hello \(name)")` [#DeprecatedDeclaration]
370 |         else { return Text(title) }
371 |         return Text(String(title[..<range.lowerBound]))
372 |             + Text(String(title[range])).bold().foregroundColor(.accentColor)
    |             `- warning: '+' was deprecated in macOS 26.0: Use string interpolation on `Text` instead: `Text("Hello \(name)")` [#DeprecatedDeclaration]
373 |             + Text(String(title[range.upperBound...]))
374 |     }

/private/tmp/bob-mac-capture-sm2/Sources/BobMacCapture/CapturePanelController.swift:2056:32: warning: use '#selector' instead of explicitly constructing a 'Selector'
2054 |         }
2055 | 
2056 |         textView.doCommand(by: Selector(("deleteToBeginningOfLine:")))
     |                                `- warning: use '#selector' instead of explicitly constructing a 'Selector'
2057 |         return true
2058 |     }

/private/tmp/bob-mac-capture-sm2/Sources/BobMacCapture/CapturePanelController.swift:4492:42: warning: cast from '(any NSTextViewDelegate)?' to unrelated type 'CapturePickerFilterNSTextField' always fails
4490 |         }
4491 |         if let textView = firstResponder as? NSTextView,
4492 |            let field = textView.delegate as? CapturePickerFilterNSTextField,
     |                                          `- warning: cast from '(any NSTextViewDelegate)?' to unrelated type 'CapturePickerFilterNSTextField' always fails
4493 |            field.accessibilityIdentifier() == identifier
4494 |         {

/private/tmp/bob-mac-capture-sm2/Sources/BobMacCapture/CapturePanelModel.swift:5390:41: warning: reference to property 'currentDraftHasTemplate' in closure requires explicit use of 'self' to make capture semantics explicit; this is an error in the Swift 6 language mode
 5388 |                         requireInboxRouteChoice: true,
 5389 |                         inboxRouteCapabilityAdvertised: submitContext.inboxRouteCapabilityAdvertised,
 5390 |                         templateOrigin: currentDraftHasTemplate ? templateOrigin : nil,
      |                                         `- warning: reference to property 'currentDraftHasTemplate' in closure requires explicit use of 'self' to make capture semantics explicit; this is an error in the Swift 6 language mode
 5391 |                         expectPastWindows: expectPastWindows,
 5392 |                         mailCloseDigest: mailCloseDigest

/private/tmp/bob-mac-capture-sm2/Sources/BobMacCapture/CapturePanelModel.swift:5390:67: warning: reference to property 'templateOrigin' in closure requires explicit use of 'self' to make capture semantics explicit; this is an error in the Swift 6 language mode
 5388 |                         requireInboxRouteChoice: true,
 5389 |                         inboxRouteCapabilityAdvertised: submitContext.inboxRouteCapabilityAdvertised,
 5390 |                         templateOrigin: currentDraftHasTemplate ? templateOrigin : nil,
      |                                                                   `- warning: reference to property 'templateOrigin' in closure requires explicit use of 'self' to make capture semantics explicit; this is an error in the Swift 6 language mode
 5391 |                         expectPastWindows: expectPastWindows,
 5392 |                         mailCloseDigest: mailCloseDigest

/private/tmp/bob-mac-capture-sm2/Sources/BobMacCapture/CapturePanelModel.swift:6556:20: warning: result of call to 'armEscDiscard()' is unused [#no-usage]
 6554 |         // are staged. Default Met never arms.
 6555 |         if choice.totalCloseCount > 0, !choice.outcomes.isEscArmed {
 6556 |             choice.armEscDiscard()
      |                    `- warning: result of call to 'armEscDiscard()' is unused [#no-usage]
 6557 |             pullInChoice = choice
 6558 |             let text = choice.outcomes.escArmedText ?? "Esc again to discard closes"

/private/tmp/bob-mac-capture-sm2/Sources/BobMacCapture/CapturePanelModel.swift:14112:33: warning: implicit use of 'self' in closure; use 'self.' to make capture semantics explicit; this is an error in the Swift 6 language mode
14110 |                             source: .noteGoto,
14111 |                             index: .noteGoto(
14112 |                                 makeNoteGotoIndex(candidates: candidates, noteGoto: noteGoto)
      |                                 `- warning: implicit use of 'self' in closure; use 'self.' to make capture semantics explicit; this is an error in the Swift 6 language mode
14113 |                             ),
14114 |                             candidates: candidates,

/private/tmp/bob-mac-capture-sm2/Sources/BobMacCapture/CapturePanelModel.swift:17132:19: warning: variable 'current' was never mutated; consider changing to 'let' constant
17130 |         newName: String
17131 |     ) {
17132 |         guard var current = relationLabelPrompt,
      |                   `- warning: variable 'current' was never mutated; consider changing to 'let' constant
17133 |               let rename = current.rename,
17134 |               current.draftSnapshot == draftSnapshot,

/private/tmp/bob-mac-capture-sm2/Sources/BobMacCapture/CapturePanelModel.swift:21445:27: warning: result of call to 'failGotoScopeSwapIfTarget()' is unused [#no-usage]
21443 |                         return
21444 |                     }
21445 |                     self?.failGotoScopeSwapIfTarget()
      |                           `- warning: result of call to 'failGotoScopeSwapIfTarget()' is unused [#no-usage]
21446 |                     self?.previewState = .failed(String(describing: error))
21447 |                 }

/private/tmp/bob-mac-capture-sm2/Sources/BobMacCapture/CapturePanelModel.swift:21290:23: warning: no 'async' operations occur within 'await' expression
21288 |                 }
21289 | 
21290 |                 guard await self?.isCurrentAnalysis(generation) == true else {
      |                       `- warning: no 'async' operations occur within 'await' expression
21291 |                     return
21292 |                 }

/private/tmp/bob-mac-capture-sm2/Sources/BobMacCapture/CapturePanelModel.swift:21305:35: warning: no 'async' operations occur within 'await' expression
21303 |                         CaptureGrammarGate.isCompatible(parse.grammar)
21304 |                         && parse.reportsClipDirective
21305 |                     previewTask = await self?.startLivePreview(
      |                                   `- warning: no 'async' operations occur within 'await' expression
21306 |                         draft: draft,
21307 |                         previewDraft: closePending?.trimmed ?? draft,

/private/tmp/bob-mac-capture-sm2/Sources/BobMacCapture/CapturePanelModel.swift:21320:27: warning: no 'async' operations occur within 'await' expression
21318 |                     await completionGate.value
21319 |                     try Task.checkCancellation()
21320 |                     guard await self?.isCurrentAnalysis(generation) == true else {
      |                           `- warning: no 'async' operations occur within 'await' expression
21321 |                         return
21322 |                     }

/private/tmp/bob-mac-capture-sm2/Sources/BobMacCapture/CapturePanelModel.swift:21330:47: warning: no 'async' operations occur within 'await' expression
21328 |                     shouldRequestCompletion = true
21329 |                 } else if let cursorUTF8Offset, requestCompletion {
21330 |                     shouldRequestCompletion = await self?.shouldRequestCompletion(
      |                                               `- warning: no 'async' operations occur within 'await' expression
21331 |                         parse: parse,
21332 |                         cursor: cursorUTF8Offset,

/private/tmp/bob-mac-capture-sm2/Sources/BobMacCapture/CapturePanelModel.swift:21354:37: warning: no 'async' operations occur within 'await' expression
21352 |                         return
21353 |                     }
21354 |                     if let cached = await self?.cachedRouteCompletion(
      |                                     `- warning: no 'async' operations occur within 'await' expression
21355 |                         parse: parse,
21356 |                         cursor: cursorUTF8Offset,

/private/tmp/bob-mac-capture-sm2/Sources/BobMacCapture/CapturePanelModel.swift:25700:19: warning: variable 'request' was never mutated; consider changing to 'let' constant
25698 |             )
25699 |         }
25700 |         guard var request = aliasTipRequest,
      |                   `- warning: variable 'request' was never mutated; consider changing to 'let' constant
25701 |             request.generation == generation,
25702 |             request.anchor.draft == draft

/private/tmp/bob-mac-capture-sm2/Sources/BobMacCapture/CapturePanelModel.swift:25901:19: warning: value 'pending' was defined but never used; consider replacing with boolean test [#no-usage]
25899 |     ) {
25900 |         presentedAliasTip = nil
25901 |         guard let pending = pendingAliasTip else {
      |                   `- warning: value 'pending' was defined but never used; consider replacing with boolean test [#no-usage]
25902 |             if var request = aliasTipRequest, request.openedSurface == nil {
25903 |                 request.dropReason = reason

/private/tmp/bob-mac-capture-sm2/Sources/BobMacCapture/CapturePanelView.swift:3613:13: warning: '+' was deprecated in macOS 26.0: Use string interpolation on `Text` instead: `Text("Hello \(name)")` [#DeprecatedDeclaration]
3611 |         return Text(String(label[..<range.lowerBound]))
3612 |             + Text(String(label[range])).bold()
3613 |             + Text(String(label[range.upperBound...]))
     |             `- warning: '+' was deprecated in macOS 26.0: Use string interpolation on `Text` instead: `Text("Hello \(name)")` [#DeprecatedDeclaration]
3614 |     }
3615 | 

/private/tmp/bob-mac-capture-sm2/Sources/BobMacCapture/CapturePanelView.swift:3612:13: warning: '+' was deprecated in macOS 26.0: Use string interpolation on `Text` instead: `Text("Hello \(name)")` [#DeprecatedDeclaration]
3610 |         }
3611 |         return Text(String(label[..<range.lowerBound]))
3612 |             + Text(String(label[range])).bold()
     |             `- warning: '+' was deprecated in macOS 26.0: Use string interpolation on `Text` instead: `Text("Hello \(name)")` [#DeprecatedDeclaration]
3613 |             + Text(String(label[range.upperBound...]))
3614 |     }

/private/tmp/bob-mac-capture-sm2/Sources/BobMacCapture/CapturePanelView.swift:4519:21: warning: '+' was deprecated in macOS 26.0: Use string interpolation on `Text` instead: `Text("Hello \(name)")` [#DeprecatedDeclaration]
4517 |                     + Text("●").foregroundStyle(
4518 |                         PomodoroHomeColor.color(for: hue, scheme: colorScheme))
4519 |                     + Text(parts[1]).foregroundStyle(.secondary))
     |                     `- warning: '+' was deprecated in macOS 26.0: Use string interpolation on `Text` instead: `Text("Hello \(name)")` [#DeprecatedDeclaration]
4520 |                     .font(.caption)
4521 |                     .lineLimit(1)

/private/tmp/bob-mac-capture-sm2/Sources/BobMacCapture/CapturePanelView.swift:4517:21: warning: '+' was deprecated in macOS 26.0: Use string interpolation on `Text` instead: `Text("Hello \(name)")` [#DeprecatedDeclaration]
4515 |             if parts.count == 2 {
4516 |                 (Text(parts[0]).foregroundStyle(.secondary)
4517 |                     + Text("●").foregroundStyle(
     |                     `- warning: '+' was deprecated in macOS 26.0: Use string interpolation on `Text` instead: `Text("Hello \(name)")` [#DeprecatedDeclaration]
4518 |                         PomodoroHomeColor.color(for: hue, scheme: colorScheme))
4519 |                     + Text(parts[1]).foregroundStyle(.secondary))

/private/tmp/bob-mac-capture-sm2/Sources/BobMacCapture/CapturePanelView.swift:6475:25: warning: '+' was deprecated in macOS 26.0: Use string interpolation on `Text` instead: `Text("Hello \(name)")` [#DeprecatedDeclaration]
6473 |                 if start.defaultFit != nil {
6474 |                     (Text("\(start.start)-\(start.end) ")
6475 |                         + Text("(\(start.durationMinutes)m)").foregroundStyle(.teal))
     |                         `- warning: '+' was deprecated in macOS 26.0: Use string interpolation on `Text` instead: `Text("Hello \(name)")` [#DeprecatedDeclaration]
6476 |                         .font(.system(.callout, design: .monospaced))
6477 |                         .fontWeight(.semibold)

/private/tmp/bob-mac-capture-sm2/Sources/BobMacCapture/CapturePickerView.swift:1254:33: warning: '+' was deprecated in macOS 26.0: Use string interpolation on `Text` instead: `Text("Hello \(name)")` [#DeprecatedDeclaration]
1252 |         if !label.isEmpty {
1253 |             if hasContent {
1254 |                 result = result + Text(" · ")
     |                                 `- warning: '+' was deprecated in macOS 26.0: Use string interpolation on `Text` instead: `Text("Hello \(name)")` [#DeprecatedDeclaration]
1255 |             }
1256 |             result = result + Text(Image(systemName: icon)) + Text(" \(label)")

/private/tmp/bob-mac-capture-sm2/Sources/BobMacCapture/CapturePickerView.swift:1256:61: warning: '+' was deprecated in macOS 26.0: Use string interpolation on `Text` instead: `Text("Hello \(name)")` [#DeprecatedDeclaration]
1254 |                 result = result + Text(" · ")
1255 |             }
1256 |             result = result + Text(Image(systemName: icon)) + Text(" \(label)")
     |                                                             `- warning: '+' was deprecated in macOS 26.0: Use string interpolation on `Text` instead: `Text("Hello \(name)")` [#DeprecatedDeclaration]
1257 |             hasContent = true
1258 |         }

/private/tmp/bob-mac-capture-sm2/Sources/BobMacCapture/CapturePickerView.swift:1256:29: warning: '+' was deprecated in macOS 26.0: Use string interpolation on `Text` instead: `Text("Hello \(name)")` [#DeprecatedDeclaration]
1254 |                 result = result + Text(" · ")
1255 |             }
1256 |             result = result + Text(Image(systemName: icon)) + Text(" \(label)")
     |                             `- warning: '+' was deprecated in macOS 26.0: Use string interpolation on `Text` instead: `Text("Hello \(name)")` [#DeprecatedDeclaration]
1257 |             hasContent = true
1258 |         }

/private/tmp/bob-mac-capture-sm2/Sources/BobMacCapture/CapturePickerView.swift:1260:29: warning: '+' was deprecated in macOS 26.0: Use string interpolation on `Text` instead: `Text("Hello \(name)")` [#DeprecatedDeclaration]
1258 |         }
1259 |         if let section = row.detail.section, !section.isEmpty {
1260 |             result = result + Text(" › \(section)")
     |                             `- warning: '+' was deprecated in macOS 26.0: Use string interpolation on `Text` instead: `Text("Hello \(name)")` [#DeprecatedDeclaration]
1261 |             hasContent = true
1262 |         }

/private/tmp/bob-mac-capture-sm2/Sources/BobMacCapture/CapturePickerView.swift:1265:33: warning: '+' was deprecated in macOS 26.0: Use string interpolation on `Text` instead: `Text("Hello \(name)")` [#DeprecatedDeclaration]
1263 |         if !row.detail.summary.isEmpty {
1264 |             if hasContent {
1265 |                 result = result + Text(" · ")
     |                                 `- warning: '+' was deprecated in macOS 26.0: Use string interpolation on `Text` instead: `Text("Hello \(name)")` [#DeprecatedDeclaration]
1266 |             }
1267 |             result = result + Text(row.detail.summary)

/private/tmp/bob-mac-capture-sm2/Sources/BobMacCapture/CapturePickerView.swift:1267:29: warning: '+' was deprecated in macOS 26.0: Use string interpolation on `Text` instead: `Text("Hello \(name)")` [#DeprecatedDeclaration]
1265 |                 result = result + Text(" · ")
1266 |             }
1267 |             result = result + Text(row.detail.summary)
     |                             `- warning: '+' was deprecated in macOS 26.0: Use string interpolation on `Text` instead: `Text("Hello \(name)")` [#DeprecatedDeclaration]
1268 |         }
1269 |         return result

/private/tmp/bob-mac-capture-sm2/Sources/BobMacCapture/CapturePullInChoiceView.swift:1152:19: warning: immutable value 'key' was never used; consider replacing with '_' or removing it [#no-usage]
1150 | 
1151 |     private var cancelDetailText: (text: String, faint: Bool)? {
1152 |         guard let key = offerKey, case .cancel(let reason) = verdict else {
     |                   `- warning: immutable value 'key' was never used; consider replacing with '_' or removing it [#no-usage]
1153 |             return nil
1154 |         }

/private/tmp/bob-mac-capture-sm2/Sources/BobMacCapture/CapturePullInChoiceView.swift:1219:27: warning: '+' was deprecated in macOS 26.0: Use string interpolation on `Text` instead: `Text("Hello \(name)")` [#DeprecatedDeclaration]
1217 |             let chunk = Text("\(separator)\(entry.element.text)")
1218 |                 .foregroundStyle(entry.element.tint ?? .secondary)
1219 |             return result + chunk
     |                           `- warning: '+' was deprecated in macOS 26.0: Use string interpolation on `Text` instead: `Text("Hello \(name)")` [#DeprecatedDeclaration]
1220 |         }
1221 |     }

/private/tmp/bob-mac-capture-sm2/Sources/BobMacCapture/CapturePullInLinkBand.swift:283:17: warning: '+' was deprecated in macOS 26.0: Use string interpolation on `Text` instead: `Text("Hello \(name)")` [#DeprecatedDeclaration]
281 |         if content.locatorIsSuggestion {
282 |             return Text("⊕ ").foregroundStyle(.tertiary) + head + delimiter
283 |                 + Text(id).italic().foregroundStyle(.tertiary)
    |                 `- warning: '+' was deprecated in macOS 26.0: Use string interpolation on `Text` instead: `Text("Hello \(name)")` [#DeprecatedDeclaration]
284 |         }
285 |         return head + delimiter

/private/tmp/bob-mac-capture-sm2/Sources/BobMacCapture/CapturePullInLinkBand.swift:282:67: warning: '+' was deprecated in macOS 26.0: Use string interpolation on `Text` instead: `Text("Hello \(name)")` [#DeprecatedDeclaration]
280 |         guard let id = content.locatorID else { return head }
281 |         if content.locatorIsSuggestion {
282 |             return Text("⊕ ").foregroundStyle(.tertiary) + head + delimiter
    |                                                                 `- warning: '+' was deprecated in macOS 26.0: Use string interpolation on `Text` instead: `Text("Hello \(name)")` [#DeprecatedDeclaration]
283 |                 + Text(id).italic().foregroundStyle(.tertiary)
284 |         }

/private/tmp/bob-mac-capture-sm2/Sources/BobMacCapture/CapturePullInLinkBand.swift:282:60: warning: '+' was deprecated in macOS 26.0: Use string interpolation on `Text` instead: `Text("Hello \(name)")` [#DeprecatedDeclaration]
280 |         guard let id = content.locatorID else { return head }
281 |         if content.locatorIsSuggestion {
282 |             return Text("⊕ ").foregroundStyle(.tertiary) + head + delimiter
    |                                                          `- warning: '+' was deprecated in macOS 26.0: Use string interpolation on `Text` instead: `Text("Hello \(name)")` [#DeprecatedDeclaration]
283 |                 + Text(id).italic().foregroundStyle(.tertiary)
284 |         }

/private/tmp/bob-mac-capture-sm2/Sources/BobMacCapture/CapturePullInLinkBand.swift:286:13: warning: '+' was deprecated in macOS 26.0: Use string interpolation on `Text` instead: `Text("Hello \(name)")` [#DeprecatedDeclaration]
284 |         }
285 |         return head + delimiter
286 |             + Text(id).foregroundStyle(CaptureEditorPalette.color(for: .blockID))
    |             `- warning: '+' was deprecated in macOS 26.0: Use string interpolation on `Text` instead: `Text("Hello \(name)")` [#DeprecatedDeclaration]
287 |     }
288 | 

/private/tmp/bob-mac-capture-sm2/Sources/BobMacCapture/CapturePullInLinkBand.swift:285:21: warning: '+' was deprecated in macOS 26.0: Use string interpolation on `Text` instead: `Text("Hello \(name)")` [#DeprecatedDeclaration]
283 |                 + Text(id).italic().foregroundStyle(.tertiary)
284 |         }
285 |         return head + delimiter
    |                     `- warning: '+' was deprecated in macOS 26.0: Use string interpolation on `Text` instead: `Text("Hello \(name)")` [#DeprecatedDeclaration]
286 |             + Text(id).foregroundStyle(CaptureEditorPalette.color(for: .blockID))
287 |     }

/private/tmp/bob-mac-capture-sm2/Sources/BobMacCapture/CapturePullInLinkBand.swift:417:13: warning: '+' was deprecated in macOS 26.0: Use string interpolation on `Text` instead: `Text("Hello \(name)")` [#DeprecatedDeclaration]
415 |             .foregroundStyle(Color.accentColor)
416 |             .fontWeight(.semibold)
417 |             + Text(after)
    |             `- warning: '+' was deprecated in macOS 26.0: Use string interpolation on `Text` instead: `Text("Hello \(name)")` [#DeprecatedDeclaration]
418 |     }
419 | 

/private/tmp/bob-mac-capture-sm2/Sources/BobMacCapture/CapturePullInLinkBand.swift:414:13: warning: '+' was deprecated in macOS 26.0: Use string interpolation on `Text` instead: `Text("Hello \(name)")` [#DeprecatedDeclaration]
412 |         let after = String(primary[upper..<primary.endIndex])
413 |         return Text(before)
414 |             + Text(hit)
    |             `- warning: '+' was deprecated in macOS 26.0: Use string interpolation on `Text` instead: `Text("Hello \(name)")` [#DeprecatedDeclaration]
415 |             .foregroundStyle(Color.accentColor)
416 |             .fontWeight(.semibold)

/private/tmp/bob-mac-capture-sm2/Sources/BobMacCapture/CapturePullInRecallBand.swift:165:13: warning: '+' was deprecated in macOS 26.0: Use string interpolation on `Text` instead: `Text("Hello \(name)")` [#DeprecatedDeclaration]
163 |             .foregroundStyle(Color.accentColor)
164 |             .fontWeight(.semibold)
165 |             + Text(after)
    |             `- warning: '+' was deprecated in macOS 26.0: Use string interpolation on `Text` instead: `Text("Hello \(name)")` [#DeprecatedDeclaration]
166 |             .foregroundStyle(isSelected ? Color.primary : Color.secondary)
167 |     }

/private/tmp/bob-mac-capture-sm2/Sources/BobMacCapture/CapturePullInRecallBand.swift:162:13: warning: '+' was deprecated in macOS 26.0: Use string interpolation on `Text` instead: `Text("Hello \(name)")` [#DeprecatedDeclaration]
160 |         return Text(before)
161 |             .foregroundStyle(isSelected ? Color.primary : Color.secondary)
162 |             + Text(hit)
    |             `- warning: '+' was deprecated in macOS 26.0: Use string interpolation on `Text` instead: `Text("Hello \(name)")` [#DeprecatedDeclaration]
163 |             .foregroundStyle(Color.accentColor)
164 |             .fontWeight(.semibold)

/private/tmp/bob-mac-capture-sm2/Sources/BobMacCapture/CaptureShowRefreshWindow.swift:15:51: warning: main actor-isolated static property 'pullThrottleInterval' can not be referenced from a nonisolated context; this is an error in the Swift 6 language mode
13 | /// `RefsLibrary.pullThrottleInterval` so Capture and Refs use one constant.
14 | enum CaptureShowRefreshWindow {
15 |     static let pullThrottleInterval = RefsLibrary.pullThrottleInterval
   |                                                   `- warning: main actor-isolated static property 'pullThrottleInterval' can not be referenced from a nonisolated context; this is an error in the Swift 6 language mode
16 | 
17 |     /// Show-triggered refreshes skip when the last spawn started inside

/private/tmp/bob-mac-capture-sm2/Sources/BobMacCapture/Refs/RefsLibrary.swift:172:23: note: static property declared here
 170 | 
 171 |     /// Minimum seconds between panel-open pulls on the `refs-pull` lane.
 172 |     public static let pullThrottleInterval: TimeInterval = 5
     |                       `- note: static property declared here
 173 | 
 174 |     private var fetcher: RefsFetching?

/private/tmp/bob-mac-capture-sm2/Sources/BobMacCapture/CaptureTargetsRefreshGate.swift:9:42: warning: converting non-Sendable function value to '@Sendable () -> Date' may introduce data races
 7 | struct CaptureTargetsRefreshGate: Sendable {
 8 |     var lastStartedAt: Date?
 9 |     var now: @Sendable () -> Date = Date.init
   |                                          `- warning: converting non-Sendable function value to '@Sendable () -> Date' may introduce data races
10 | 
11 |     /// Returns true when the refresh should run, recording the start.

/private/tmp/bob-mac-capture-sm2/Sources/BobMacCapture/CaptureTransferFailureCardView.swift:129:17: warning: '+' was deprecated in macOS 26.0: Use string interpolation on `Text` instead: `Text("Hello \(name)")` [#DeprecatedDeclaration]
127 |             result =
128 |                 result
129 |                 + Text(String(characters[lower..<upper]))
    |                 `- warning: '+' was deprecated in macOS 26.0: Use string interpolation on `Text` instead: `Text("Hello \(name)")` [#DeprecatedDeclaration]
130 |                 .foregroundColor(formColor(segment.part))
131 |         }

/private/tmp/bob-mac-capture-sm2/Sources/BobMacCapture/Refs/RefsAnnotationImages.swift:188:34: warning: main actor-isolated static property 'defaultByteLimit' can not be referenced from a nonisolated context; this is an error in the Swift 6 language mode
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

/private/tmp/bob-mac-capture-sm2/Sources/BobMacCapture/Refs/RefsCopyCardView.swift:771:13: warning: '+' was deprecated in macOS 26.0: Use string interpolation on `Text` instead: `Text("Hello \(name)")` [#DeprecatedDeclaration]
 769 |             .foregroundStyle(.secondary)
 770 |             + Text("●").foregroundStyle(Color.accentColor)
 771 |             + Text(String(row.preview[range.upperBound...]))
     |             `- warning: '+' was deprecated in macOS 26.0: Use string interpolation on `Text` instead: `Text("Hello \(name)")` [#DeprecatedDeclaration]
 772 |                 .foregroundStyle(.secondary)
 773 |     }

/private/tmp/bob-mac-capture-sm2/Sources/BobMacCapture/Refs/RefsCopyCardView.swift:770:13: warning: '+' was deprecated in macOS 26.0: Use string interpolation on `Text` instead: `Text("Hello \(name)")` [#DeprecatedDeclaration]
 768 |         return Text(String(row.preview[..<range.lowerBound]))
 769 |             .foregroundStyle(.secondary)
 770 |             + Text("●").foregroundStyle(Color.accentColor)
     |             `- warning: '+' was deprecated in macOS 26.0: Use string interpolation on `Text` instead: `Text("Hello \(name)")` [#DeprecatedDeclaration]
 771 |             + Text(String(row.preview[range.upperBound...]))
 772 |                 .foregroundStyle(.secondary)

/private/tmp/bob-mac-capture-sm2/Sources/BobMacCapture/Refs/RefsInspectorLoader.swift:156:21: warning: converting non-Sendable function value to '@Sendable (URL) async -> RefsPDFIntrinsics' may introduce data races
154 |                 .appendingPathComponent("org.bobs.bob-mac-capture/refs")
155 |         }
156 |         self.reader = reader ?? Self.readIntrinsics
    |                     `- warning: converting non-Sendable function value to '@Sendable (URL) async -> RefsPDFIntrinsics' may introduce data races
157 |     }
158 | 

/private/tmp/bob-mac-capture-sm2/Sources/BobMacCapture/Refs/RefsLibrary.swift:682:27: warning: expression of type 'Bool' is unused [#no-usage]
 680 |     private func refreshSnapshotAfterRename() async {
 681 |         while let current = snapshotTask {
 682 |             await current.value
     |                           `- warning: expression of type 'Bool' is unused [#no-usage]
 683 |         }
 684 |         refreshSnapshot(reason: .manual)

/private/tmp/bob-mac-capture-sm2/Sources/BobMacCapture/Refs/RefsLibrary.swift:686:27: warning: expression of type 'Bool' is unused [#no-usage]
 684 |         refreshSnapshot(reason: .manual)
 685 |         while let current = snapshotTask {
 686 |             await current.value
     |                           `- warning: expression of type 'Bool' is unused [#no-usage]
 687 |         }
 688 |     }

/private/tmp/bob-mac-capture-sm2/Sources/BobMacCapture/Refs/RefsLibrary.swift:954:27: warning: expression of type 'Bool' is unused [#no-usage]
 952 |     private func runPostScanRefresh() async {
 953 |         while let current = snapshotTask {
 954 |             await current.value
     |                           `- warning: expression of type 'Bool' is unused [#no-usage]
 955 |             if snapshotTask == nil {
 956 |                 break

/private/tmp/bob-mac-capture-sm2/Sources/BobMacCapture/Refs/RefsLibrary.swift:961:27: warning: expression of type 'Bool' is unused [#no-usage]
 959 |         refresh(reason: .scan)
 960 |         while let current = snapshotTask {
 961 |             await current.value
     |                           `- warning: expression of type 'Bool' is unused [#no-usage]
 962 |             if snapshotTask == nil {
 963 |                 break

/private/tmp/bob-mac-capture-sm2/Sources/BobMacCapture/Refs/RefsLibrary.swift:1027:24: warning: no 'async' operations occur within 'await' expression
1025 |             },
1026 |             onFailure: { [weak self] message in
1027 |                 Task { await self?.watcherFailed(message) }
     |                        `- warning: no 'async' operations occur within 'await' expression
1028 |             }
1029 |         )

/private/tmp/bob-mac-capture-sm2/Sources/BobMacCapture/Refs/RefsListView.swift:310:27: warning: main actor-isolated property 'selectedID' can not be referenced from a Sendable closure
308 |                 // rows report nil, which never clears the current rect.
309 |                 .onGeometryChange(for: CGRect?.self) { proxy in
310 |                     model.selectedID == id
    |                           `- warning: main actor-isolated property 'selectedID' can not be referenced from a Sendable closure
311 |                         ? proxy.frame(in: .named("refsPanel")) : nil
312 |                 } action: { rect in

/private/tmp/bob-mac-capture-sm2/Sources/BobMacCapture/Refs/RefsPanelModel.swift:428:40: note: property declared here
 426 |         return tabsFilter && tabsListing?.tabs[id] != nil
 427 |     }
 428 |     @Published public private(set) var selectedID: String? {
     |                                        `- note: property declared here
 429 |         didSet {
 430 |             if panelIsVisible(), let selectedID {

/private/tmp/bob-mac-capture-sm2/Sources/BobMacCapture/Refs/RefsListView.swift:358:23: warning: main actor-isolated property 'selectedID' can not be referenced from a Sendable closure
356 |             .transition(removalTransition)
357 |             .onGeometryChange(for: CGRect?.self) { proxy in
358 |                 model.selectedID == id
    |                       `- warning: main actor-isolated property 'selectedID' can not be referenced from a Sendable closure
359 |                     ? proxy.frame(in: .named("refsPanel")) : nil
360 |             } action: { rect in

/private/tmp/bob-mac-capture-sm2/Sources/BobMacCapture/Refs/RefsPanelModel.swift:428:40: note: property declared here
 426 |         return tabsFilter && tabsListing?.tabs[id] != nil
 427 |     }
 428 |     @Published public private(set) var selectedID: String? {
     |                                        `- note: property declared here
 429 |         didSet {
 430 |             if panelIsVisible(), let selectedID {

/private/tmp/bob-mac-capture-sm2/Sources/BobMacCapture/Refs/RefsPanelModel.swift:264:13: warning: variable 'configuration' was never mutated; consider changing to 'let' constant
 262 |         completion: @escaping (Error?) -> Void
 263 |     ) {
 264 |         var configuration = NSWorkspace.OpenConfiguration()
     |             `- warning: variable 'configuration' was never mutated; consider changing to 'let' constant
 265 |         configuration.activates = true
 266 |         NSWorkspace.shared.open(

/private/tmp/bob-mac-capture-sm2/Sources/BobMacCapture/Refs/RefsPanelModel.swift:313:13: warning: variable 'configuration' was never mutated; consider changing to 'let' constant
 311 | 
 312 |     public func openWithDefaultApp(_ url: URL, completion: @escaping (Error?) -> Void) {
 313 |         var configuration = NSWorkspace.OpenConfiguration()
     |             `- warning: variable 'configuration' was never mutated; consider changing to 'let' constant
 314 |         configuration.activates = true
 315 |         NSWorkspace.shared.open(url, configuration: configuration) { _, error in

/private/tmp/bob-mac-capture-sm2/Sources/BobMacCapture/Refs/RefsPanelModel.swift:831:20: warning: no 'async' operations occur within 'await' expression
 829 |         }.store(in: &subscriptions)
 830 |         library.$refreshState.sink { [weak self] _ in
 831 |             Task { await self?.refreshStateDidChange() }
     |                    `- warning: no 'async' operations occur within 'await' expression
 832 |         }.store(in: &subscriptions)
 833 |         library.onScanStarted = { [weak self] origin, isFollowUp in

/private/tmp/bob-mac-capture-sm2/Sources/BobMacCapture/Refs/RefsPanelModel.swift:3414:21: warning: no 'async' operations occur within 'await' expression
3412 |             opener.openWithDefaultApp(request.url) { [weak self] error in
3413 |                 Task {
3414 |                     await self?.finishLinkOpen(request, error: error)
     |                     `- warning: no 'async' operations occur within 'await' expression
3415 |                 }
3416 |             }

/private/tmp/bob-mac-capture-sm2/Sources/BobMacCapture/Refs/RefsPanelModel.swift:3838:13: warning: result of call to 'openSelected' is unused [#no-usage]
3836 |             openWithDefaultApp(item)
3837 |         case .note, .reveal, .task:
3838 |             openSelected(pending.target)
     |             `- warning: result of call to 'openSelected' is unused [#no-usage]
3839 |         }
3840 |     }

/private/tmp/bob-mac-capture-sm2/Sources/BobMacCapture/Refs/RefsPanelModel.swift:3887:17: warning: no 'async' operations occur within 'await' expression
3885 |         opener.openInHighlights(closed.url, app: app) { [weak self] error in
3886 |             Task {
3887 |                 await self?.finishClosedTabOpen(closed, error: error)
     |                 `- warning: no 'async' operations occur within 'await' expression
3888 |             }
3889 |         }

/private/tmp/bob-mac-capture-sm2/Sources/BobMacCapture/Refs/RefsPanelModel.swift:3914:17: warning: no 'async' operations occur within 'await' expression
3912 |         opener.openWithDefaultApp(closed.url) { [weak self] error in
3913 |             Task {
3914 |                 await self?.finishClosedTabDefaultAppOpen(closed, error: error)
     |                 `- warning: no 'async' operations occur within 'await' expression
3915 |             }
3916 |         }

/private/tmp/bob-mac-capture-sm2/Sources/BobMacCapture/Refs/RefsPanelModel.swift:3983:17: warning: no 'async' operations occur within 'await' expression
3981 |         opener.openInHighlights(pdf, app: app) { [weak self] error in
3982 |             Task {
3983 |                 await self?.finishHighlightsOpen(
     |                 `- warning: no 'async' operations occur within 'await' expression
3984 |                     itemID: item.id,
3985 |                     title: item.title.text,

/private/tmp/bob-mac-capture-sm2/Sources/BobMacCapture/Refs/RefsPanelModel.swift:4014:17: warning: no 'async' operations occur within 'await' expression
4012 |         opener.openWithDefaultApp(pdf) { [weak self] error in
4013 |             Task {
4014 |                 await self?.finishDefaultAppOpen(
     |                 `- warning: no 'async' operations occur within 'await' expression
4015 |                     itemID: item.id,
4016 |                     title: item.title.text,

/private/tmp/bob-mac-capture-sm2/Sources/BobMacCapture/SimilarTasksBandView.swift:330:26: warning: '+' was deprecated in macOS 26.0: Use string interpolation on `Text` instead: `Text("Hello \(name)")` [#DeprecatedDeclaration]
328 |                 part = part.fontWeight(.semibold)
329 |             }
330 |             return soFar + part
    |                          `- warning: '+' was deprecated in macOS 26.0: Use string interpolation on `Text` instead: `Text("Hello \(name)")` [#DeprecatedDeclaration]
331 |         }
332 |     }

/private/tmp/bob-mac-capture-sm2/Sources/BobMacCapture/SnoozeWakeAcceptanceProbe.swift:250:13: warning: main actor-isolated static property 'darwinName' can not be referenced from a nonisolated context; this is an error in the Swift 6 language mode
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

/private/tmp/bob-mac-capture-sm2/Sources/BobMacCapture/SnoozeWakeBeaconStore.swift:28:17: warning: stored property 'defaults' of 'Sendable'-conforming class 'SnoozeWakeBeaconStore' has non-Sendable type 'UserDefaults'; this is an error in the Swift 6 language mode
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

/private/tmp/bob-mac-capture-sm2/Sources/BobMacCapture/SnoozeWakeHUD.swift:613:19: warning: assuming you mean 'Optional<NSWindow.SharingType>.none'; did you mean 'NSWindow.SharingType.none' instead?
 611 |         let sharing: String = {
 612 |             switch created?.sharingType {
 613 |             case .none: return "none"
     |                   |- warning: assuming you mean 'Optional<NSWindow.SharingType>.none'; did you mean 'NSWindow.SharingType.none' instead?
     |                   |- note: use 'nil' to silence this warning
     |                   `- note: use 'none?' instead
 614 |             case .readOnly: return "readOnly"
 615 |             case .readWrite: return "readWrite"

/private/tmp/bob-mac-capture-sm2/Sources/BobMacCapture/SnoozeWakeHUD.swift:615:19: warning: 'readWrite' was deprecated in macOS 15.0: Use NSWindowSharingReadOnly instead [#DeprecatedDeclaration]
 613 |             case .none: return "none"
 614 |             case .readOnly: return "readOnly"
 615 |             case .readWrite: return "readWrite"
     |                   `- warning: 'readWrite' was deprecated in macOS 15.0: Use NSWindowSharingReadOnly instead [#DeprecatedDeclaration]
 616 |             default: return "unknown"
 617 |             }

/private/tmp/bob-mac-capture-sm2/Sources/BobMacCapture/SnoozeWakeHUD.swift:615:19: warning: 'readWrite' was deprecated in macOS 15.0: Use NSWindowSharingReadOnly instead [#DeprecatedDeclaration]
 613 |             case .none: return "none"
 614 |             case .readOnly: return "readOnly"
 615 |             case .readWrite: return "readWrite"
     |                   `- warning: 'readWrite' was deprecated in macOS 15.0: Use NSWindowSharingReadOnly instead [#DeprecatedDeclaration]
 616 |             default: return "unknown"
 617 |             }

/private/tmp/bob-mac-capture-sm2/Sources/BobMacCapture/SnoozeWakeHUD.swift:962:10: warning: 'onChange(of:perform:)' was deprecated in macOS 14.0: Use `onChange` with a two or zero parameter action closure instead. [#DeprecatedDeclaration]
 960 |             }
 961 |         }
 962 |         .onChange(of: state.batch.wakeID) { _ in
     |          `- warning: 'onChange(of:perform:)' was deprecated in macOS 14.0: Use `onChange` with a two or zero parameter action closure instead. [#DeprecatedDeclaration]
 963 |             if !reduceMotion {
 964 |                 animationTick.toggle()

/private/tmp/bob-mac-capture-sm2/Sources/BobMacCapture/SnoozeWakeHUD.swift:986:46: warning: '+' was deprecated in macOS 26.0: Use string interpolation on `Text` instead: `Text("Hello \(name)")` [#DeprecatedDeclaration]
 984 |         {
 985 |             return Text("woke \(time) · in \(destination) · ")
 986 |                 .foregroundStyle(.secondary) + budgetView
     |                                              `- warning: '+' was deprecated in macOS 26.0: Use string interpolation on `Text` instead: `Text("Hello \(name)")` [#DeprecatedDeclaration]
 987 |         }
 988 |         return Text("woke \(time) · ").foregroundStyle(.secondary) + budgetView

/private/tmp/bob-mac-capture-sm2/Sources/BobMacCapture/SnoozeWakeHUD.swift:988:69: warning: '+' was deprecated in macOS 26.0: Use string interpolation on `Text` instead: `Text("Hello \(name)")` [#DeprecatedDeclaration]
 986 |                 .foregroundStyle(.secondary) + budgetView
 987 |         }
 988 |         return Text("woke \(time) · ").foregroundStyle(.secondary) + budgetView
     |                                                                    `- warning: '+' was deprecated in macOS 26.0: Use string interpolation on `Text` instead: `Text("Hello \(name)")` [#DeprecatedDeclaration]
 989 |     }
 990 | 

/private/tmp/bob-mac-capture-sm2/Sources/BobMacCapture/SnoozeWakeHandledStore.swift:13:17: warning: stored property 'defaults' of 'Sendable'-conforming class 'SnoozeWakeHandledStore' has non-Sendable type 'UserDefaults'; this is an error in the Swift 6 language mode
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

/private/tmp/bob-mac-capture-sm2/Sources/BobMacCapture/SnoozeWakeObserver.swift:65:17: warning: no 'async' operations occur within 'await' expression
 63 |         token = register { [weak self] in
 64 |             Task { @MainActor in
 65 |                 await self?.handleEvent()
    |                 `- warning: no 'async' operations occur within 'await' expression
 66 |             }
 67 |         }

/private/tmp/bob-mac-capture-sm2/Sources/BobMacCapture/SnoozeWakePresenceSource.swift:143:27: warning: main actor-isolated property 'onLifecycleChange' can not be referenced from a Sendable closure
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

/private/tmp/bob-mac-capture-sm2/Sources/BobMacCapture/SnoozeWakePresenceSource.swift:144:27: warning: main actor-isolated property 'onChange' can not be referenced from a Sendable closure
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

/private/tmp/bob-mac-capture-sm2/Sources/BobMacCapture/SnoozeWakePresenceSource.swift:167:23: warning: main actor-isolated property 'screenLocked' can not be mutated from a Sendable closure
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

/private/tmp/bob-mac-capture-sm2/Sources/BobMacCapture/SnoozeWakePresenceSource.swift:168:23: warning: main actor-isolated property 'onLifecycleChange' can not be referenced from a Sendable closure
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

/private/tmp/bob-mac-capture-sm2/Sources/BobMacCapture/SnoozeWakePresenceSource.swift:169:23: warning: main actor-isolated property 'onChange' can not be referenced from a Sendable closure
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

/private/tmp/bob-mac-capture-sm2/Sources/BobMacCapture/SnoozeWakePresenceSource.swift:175:23: warning: main actor-isolated property 'screenLocked' can not be mutated from a Sendable closure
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

/private/tmp/bob-mac-capture-sm2/Sources/BobMacCapture/SnoozeWakePresenceSource.swift:176:23: warning: main actor-isolated property 'onLifecycleChange' can not be referenced from a Sendable closure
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

/private/tmp/bob-mac-capture-sm2/Sources/BobMacCapture/SnoozeWakePresenceSource.swift:177:23: warning: main actor-isolated property 'onChange' can not be referenced from a Sendable closure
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
Build of product 'BobMacCapture' complete! (288.77s)
/tmp/bob-mac-capture-sm2/.build/bundle/Bob Mac Capture.app/Contents/MacOS/BobMacCapture: replacing existing signature
/tmp/bob-mac-capture-sm2/.build/bundle/Bob Mac Capture.app: replacing existing signature
/tmp/bob-mac-capture-sm2/.build/bundle/Bob Mac Capture.app
zsh:1: command not found: just
macos-ci-check: repository bobs-org/bob-mac-capture
macos-ci-check: base SHA e87ff0f1711c85848c1cacc6f2b717de4add884c
macos-ci-check: snapshot SHA 0cd5633f368a350c65e1cb19f9d0771ffbc83700
macos-ci-check: remote branch ci/precommit/75ddff4db992ccf8442114be76baa47e
macos-ci-check: pushing create-only ref (checkout, HEAD, and index are unchanged)
macos-ci-check: waiting for matching run (0s elapsed, 300s discovery left; listed runs did not match SHA/branch/event)
macos-ci-check: run 46689430816 is queued (12s elapsed, 5386s left)
macos-ci-check: run 46689430816 is queued (23s elapsed, 5375s left)
macos-ci-check: run 46689430816 is queued (34s elapsed, 5364s left)
macos-ci-check: run 46689430816 is queued (45s elapsed, 5353s left)
macos-ci-check: run 46689430816 is queued (56s elapsed, 5342s left)
macos-ci-check: run 46689430816 is queued (67s elapsed, 5331s left)
macos-ci-check: run 46689430816 is queued (79s elapsed, 5319s left)
macos-ci-check: run 46689430816 is queued (90s elapsed, 5307s left)
macos-ci-check: run 46689430816 is queued (101s elapsed, 5296s left)
macos-ci-check: run 46689430816 is queued (112s elapsed, 5285s left)
macos-ci-check: run 46689430816 is queued (123s elapsed, 5275s left)
macos-ci-check: run 46689430816 is queued (134s elapsed, 5264s left)
macos-ci-check: run 46689430816 is queued (146s elapsed, 5251s left)
macos-ci-check: run 46689430816 is queued (157s elapsed, 5240s left)
macos-ci-check: run 46689430816 is queued (169s elapsed, 5228s left)
macos-ci-check: run 46689430816 is queued (180s elapsed, 5217s left)
macos-ci-check: run 46689430816 is queued (191s elapsed, 5207s left)
macos-ci-check: run 46689430816 is queued (202s elapsed, 5196s left)
macos-ci-check: run 46689430816 is queued (213s elapsed, 5185s left)
macos-ci-check: run 46689430816 is queued (224s elapsed, 5174s left)
macos-ci-check: run 46689430816 is queued (235s elapsed, 5163s left)
macos-ci-check: run 46689430816 is queued (247s elapsed, 5151s left)
macos-ci-check: run 46689430816 is queued (259s elapsed, 5139s left)
macos-ci-check: run 46689430816 is queued (270s elapsed, 5128s left)
macos-ci-check: run 46689430816 is queued (282s elapsed, 5116s left)
macos-ci-check: run 46689430816 is queued (294s elapsed, 5104s left)
macos-ci-check: run 46689430816 is queued (306s elapsed, 5092s left)
macos-ci-check: run 46689430816 is queued (318s elapsed, 5080s left)
macos-ci-check: run 46689430816 is queued (329s elapsed, 5068s left)
macos-ci-check: run 46689430816 is queued (341s elapsed, 5056s left)
macos-ci-check: run 46689430816 is queued (353s elapsed, 5044s left)
macos-ci-check: run 46689430816 is queued (365s elapsed, 5033s left)
macos-ci-check: run 46689430816 is queued (376s elapsed, 5021s left)
macos-ci-check: run 46689430816 is queued (388s elapsed, 5009s left)
macos-ci-check: run 46689430816 is queued (400s elapsed, 4998s left)
macos-ci-check: run 46689430816 is queued (411s elapsed, 4987s left)
macos-ci-check: run 46689430816 is queued (422s elapsed, 4976s left)
macos-ci-check: run 46689430816 is queued (433s elapsed, 4965s left)
macos-ci-check: run 46689430816 is queued (444s elapsed, 4954s left)
macos-ci-check: run 46689430816 is queued (456s elapsed, 4942s left)
macos-ci-check: run 46689430816 is queued (467s elapsed, 4931s left)
macos-ci-check: run 46689430816 is queued (478s elapsed, 4920s left)
macos-ci-check: run 46689430816 is queued (490s elapsed, 4908s left)
macos-ci-check: run 46689430816 is queued (501s elapsed, 4897s left)
macos-ci-check: run 46689430816 is queued (512s elapsed, 4886s left)
macos-ci-check: run 46689430816 is queued (523s elapsed, 4874s left)
macos-ci-check: run 46689430816 is queued (536s elapsed, 4862s left)
macos-ci-check: run 46689430816 is queued (547s elapsed, 4850s left)
macos-ci-check: run 46689430816 is queued (559s elapsed, 4839s left)
macos-ci-check: run 46689430816 is queued (571s elapsed, 4827s left)
macos-ci-check: run 46689430816 is queued (582s elapsed, 4816s left)
macos-ci-check: run 46689430816 is queued (593s elapsed, 4804s left)
macos-ci-check: run 46689430816 is queued (604s elapsed, 4794s left)
macos-ci-check: run 46689430816 is queued (616s elapsed, 4781s left)
macos-ci-check: run 46689430816 is queued (628s elapsed, 4770s left)
macos-ci-check: run 46689430816 is queued (638s elapsed, 4759s left)
macos-ci-check: run 46689430816 is queued (649s elapsed, 4748s left)
macos-ci-check: run 46689430816 is queued (661s elapsed, 4737s left)
macos-ci-check: run 46689430816 is queued (672s elapsed, 4726s left)
macos-ci-check: run 46689430816 is queued (684s elapsed, 4713s left)
macos-ci-check: run 46689430816 is queued (695s elapsed, 4703s left)
macos-ci-check: run 46689430816 is queued (707s elapsed, 4691s left)
macos-ci-check: run 46689430816 is queued (718s elapsed, 4680s left)
macos-ci-check: run 46689430816 is queued (731s elapsed, 4667s left)
macos-ci-check: run 46689430816 is queued (743s elapsed, 4655s left)
macos-ci-check: run 46689430816 is queued (754s elapsed, 4644s left)
macos-ci-check: run 46689430816 is queued (765s elapsed, 4633s left)
macos-ci-check: run 46689430816 is queued (776s elapsed, 4622s left)
macos-ci-check: run 46689430816 is queued (787s elapsed, 4611s left)
macos-ci-check: run 46689430816 is queued (798s elapsed, 4600s left)
macos-ci-check: run 46689430816 is queued (809s elapsed, 4589s left)
macos-ci-check: run 46689430816 is queued (820s elapsed, 4578s left)
macos-ci-check: run 46689430816 is queued (830s elapsed, 4567s left)
macos-ci-check: run 46689430816 is queued (842s elapsed, 4556s left)
macos-ci-check: run 46689430816 is queued (853s elapsed, 4545s left)
macos-ci-check: run 46689430816 is queued (864s elapsed, 4533s left)
macos-ci-check: run 46689430816 is queued (875s elapsed, 4522s left)
macos-ci-check: run 46689430816 is queued (886s elapsed, 4511s left)
macos-ci-check: run 46689430816 is queued (897s elapsed, 4501s left)
macos-ci-check: run https://github.com/bobs-org/bob-mac-capture/actions/runs/46689430816
macos-ci-check: snapshot SHA 0cd5633f368a350c65e1cb19f9d0771ffbc83700
macos-ci-check: macOS job macOS 26 SwiftPM: no steps reported
macos-ci-check: workflow failed; later required macOS steps did not run: Lint Swift formatting, Build, Test, Bundle, Verify plist and signature, Launch smoke test, Install and reinstall
macos-ci-check: failed-job logs were empty
macos-ci-check: deleted remote branch ci/precommit/75ddff4db992ccf8442114be76baa47e
failed  exit=1  duration=1207480ms

