# Chat History - ace-run (bob-cli-s0.2--mon-1)

- **TIMESTAMP:** 2026-11-29 14:24:07 EST
- **MODEL:** codex/gpt-6-luna
- **AGENT:** bob-cli-s0.2--mon-1

## Prompt

sase monitor start --command 'set -eu\nverification_dir=/tmp/bob-mac-capture-s0.2-athena-verify-1795980100\ncleanup() {\n  ssh athena "rm -rf $verification_dir"\n}\ntrap cleanup EXIT\nssh athena "mkdir -p $verification_dir"\nrsync -a --delete --exclude=.git --exclude=.build /home/bryan/.local/state/sase/workspaces/bobs-org/bob-cli/bob-cli_10/sase/repos/linked/bob-mac-capture/ "athena:$verification_dir/"\nssh athena "cd $verification_dir && swift build --build-tests && swift test"\nScripts/macos-ci-check' --reason 'Run Athena portable build and tests, then exact-SHA macOS CI for bob-cli-s0.2'

## Response

sase tool run 8854ced9b25a2c396184739e6b95226a
Building for debugging...
[0/21] Write sources
[5/21] Write swift-version--413BBEA0737331CC.txt
[7/156] Compiling CaptureCore CapturePomodoroBlockPresentation.swift
[8/156] Compiling CaptureCore CapturePomodoroClosePresentation.swift
[9/158] Compiling CaptureCore TaskCompletePickerPresentation.swift
[10/158] Compiling CaptureCore TaskDisplayText.swift
[11/158] Compiling CaptureCore BobMacCaptureLaunchContext.swift
[12/158] Compiling CaptureCore BobProcessClient.swift
[13/158] Compiling CaptureCore CanceledDraftStashStore.swift
[14/158] Compiling CaptureCore CapturePomodoroSplitPresentation.swift
[15/158] Compiling CaptureCore CapturePomodoroStartPresentation.swift
[16/158] Compiling CaptureCore ActiveTaskPickerPresentation.swift
[17/158] Compiling CaptureCore BlockIDPickerIndex.swift
[18/158] Compiling CaptureCore BlockIDRules.swift
[19/158] Compiling CaptureCore CaptureSuccessorOfferRows.swift
[20/158] Compiling CaptureCore CaptureSuccessorPresentation.swift
[21/158] Compiling CaptureCore CaptureAgendaSnoozedPresentation.swift
/tmp/bob-mac-capture-s0.2-athena-verify-1795980100/Sources/CaptureCore/CaptureAliasTip.swift:498:52: warning: converting non-sendable function value to '@Sendable () -> Date' may introduce data races
496 |     public init(
497 |         defaults: UserDefaults = .standard,
498 |         now: @escaping @Sendable () -> Date = Date.init
    |                                                    `- warning: converting non-sendable function value to '@Sendable () -> Date' may introduce data races
499 |     ) {
500 |         self.defaults = defaults
[22/158] Compiling CaptureCore CaptureAgendaVisibility.swift
/tmp/bob-mac-capture-s0.2-athena-verify-1795980100/Sources/CaptureCore/CaptureAliasTip.swift:498:52: warning: converting non-sendable function value to '@Sendable () -> Date' may introduce data races
496 |     public init(
497 |         defaults: UserDefaults = .standard,
498 |         now: @escaping @Sendable () -> Date = Date.init
    |                                                    `- warning: converting non-sendable function value to '@Sendable () -> Date' may introduce data races
499 |     ) {
500 |         self.defaults = defaults
[23/158] Compiling CaptureCore CaptureAliasTip.swift
/tmp/bob-mac-capture-s0.2-athena-verify-1795980100/Sources/CaptureCore/CaptureAliasTip.swift:498:52: warning: converting non-sendable function value to '@Sendable () -> Date' may introduce data races
496 |     public init(
497 |         defaults: UserDefaults = .standard,
498 |         now: @escaping @Sendable () -> Date = Date.init
    |                                                    `- warning: converting non-sendable function value to '@Sendable () -> Date' may introduce data races
499 |     ) {
500 |         self.defaults = defaults
[24/158] Compiling CaptureCore CaptureCloseTaskCommaAssist.swift
[25/158] Compiling CaptureCore CaptureCloseTaskCommaProvenance.swift
[26/158] Compiling CaptureCore CaptureRelationshipCopy.swift
[27/158] Compiling CaptureCore CaptureRelationshipPresentation.swift
[28/158] Compiling CaptureCore CaptureUnconfiguredThemePresentation.swift
[29/158] Compiling CaptureCore CaptureWordMotion.swift
[30/158] Compiling CaptureCore CaptureTaskThemePresentation.swift
[31/158] Compiling CaptureCore CaptureTaskTypeMenuPresentation.swift
[32/158] Compiling CaptureCore CaptureAgendaBoundaryRefresh.swift
[33/158] Compiling CaptureCore CaptureAgendaFitPlanner.swift
[34/158] Compiling CaptureCore CaptureAgendaHold.swift
[35/158] Compiling CaptureCore BobEnvironment.swift
[36/158] Compiling CaptureCore BobErrors.swift
[37/158] Compiling CaptureCore BobExecutableResolver.swift
[38/158] Compiling CaptureCore NoteGotoSnapshotStore.swift
[39/158] Compiling CaptureCore ObsidianOpenURL.swift
[40/158] Compiling CaptureCore SimilarTasksBandPolicy.swift
[41/158] Compiling CaptureCore SimilarTasksBandPresentation.swift
[42/158] Compiling CaptureCore CaptureMergeInModels.swift
/tmp/bob-mac-capture-s0.2-athena-verify-1795980100/Sources/CaptureCore/CaptureMergeInPresentation.swift:64:53: warning: string interpolation produces a debug description for an optional value; did you mean to make this explicit?
 62 |         let hasEnrichedMerge = merges.contains { $0.statusName != nil }
 63 |         sourceRows = merges.map { merge in
 64 |             let stableID = "\(merge.source.path)#^\(merge.source.blockID)"
    |                                                     |            |- note: use 'String(describing:)' to silence this warning
    |                                                     |            `- note: provide a default value to avoid this warning
    |                                                     `- warning: string interpolation produces a debug description for an optional value; did you mean to make this explicit?
 65 |             if hasEnrichedMerge, merge.statusName != nil {
 66 |                 let movedText: String
[43/158] Compiling CaptureCore CaptureMergeInPresentation.swift
/tmp/bob-mac-capture-s0.2-athena-verify-1795980100/Sources/CaptureCore/CaptureMergeInPresentation.swift:64:53: warning: string interpolation produces a debug description for an optional value; did you mean to make this explicit?
 62 |         let hasEnrichedMerge = merges.contains { $0.statusName != nil }
 63 |         sourceRows = merges.map { merge in
 64 |             let stableID = "\(merge.source.path)#^\(merge.source.blockID)"
    |                                                     |            |- note: use 'String(describing:)' to silence this warning
    |                                                     |            `- note: provide a default value to avoid this warning
    |                                                     `- warning: string interpolation produces a debug description for an optional value; did you mean to make this explicit?
 65 |             if hasEnrichedMerge, merge.statusName != nil {
 66 |                 let movedText: String
[44/158] Compiling CaptureCore CaptureEditWrite.swift
[45/158] Compiling CaptureCore CaptureEqualsGesture.swift
[46/158] Compiling CaptureCore CapturePastBoundary.swift
[47/158] Compiling CaptureCore CapturePickerHelpers.swift
[48/158] Compiling CaptureCore CaptureCompletionMenu.swift
[49/158] Compiling CaptureCore CaptureDrawerAnnotation.swift
[50/158] Compiling CaptureCore CaptureInboxRoutePresentation.swift
[51/158] Compiling CaptureCore CaptureLineCaseToggle.swift
[52/158] Compiling CaptureCore CaptureBlockDiffRow.swift
[53/158] Compiling CaptureCore CaptureBlockIDSplice.swift
[54/158] Compiling CaptureCore CaptureClipPresentation.swift
[55/158] Compiling CaptureCore WalkAttentionRefreshPolicy.swift
[56/158] Compiling CaptureCore WalkAttentionTone.swift
[57/158] Compiling CaptureCore GcalNoteModels.swift
[58/158] Compiling CaptureCore GcalNotePresentation.swift
[59/158] Compiling CaptureCore WikilinkTaskPickerPresentation.swift
[60/158] Compiling CaptureCore WorkBadgeTone.swift
[61/158] Compiling CaptureCore ProjectTaskMovePickerPresentation.swift
[62/158] Compiling CaptureCore PullInLinkState.swift
[63/158] Compiling CaptureCore CaptureTaskCompletePresentation.swift
[64/158] Compiling CaptureCore CaptureTaskGotoScopeState.swift
[65/158] Emitting module CaptureCore
/tmp/bob-mac-capture-s0.2-athena-verify-1795980100/Sources/CaptureCore/CaptureAliasTip.swift:498:52: warning: converting non-sendable function value to '@Sendable () -> Date' may introduce data races
496 |     public init(
497 |         defaults: UserDefaults = .standard,
498 |         now: @escaping @Sendable () -> Date = Date.init
    |                                                    `- warning: converting non-sendable function value to '@Sendable () -> Date' may introduce data races
499 |     ) {
500 |         self.defaults = defaults
[66/158] Compiling CaptureCore CaptureRelationCloseEffect.swift
[67/158] Compiling CaptureCore CaptureRelationCompletePresentation.swift
[68/158] Compiling CaptureCore PullInLinkTasks.swift
[69/158] Compiling CaptureCore SimilarTasksBandEdits.swift
[70/158] Compiling CaptureCore ParentTaskPickerPresentation.swift
[71/158] Compiling CaptureCore PomodoroHomes.swift
[72/158] Compiling CaptureCore CaptureRequirementMark.swift
[73/158] Compiling CaptureCore CaptureSavedTemplates.swift
[74/158] Compiling CaptureCore EventTimeRail.swift
[75/158] Compiling CaptureCore FuzzyMatcher.swift
[76/158] Compiling CaptureCore CaptureRelationHeldPresentation.swift
[77/158] Compiling CaptureCore CaptureRelationSuccessorModels.swift
[78/158] Compiling CaptureCore NoteGotoOpenLogStore.swift
[79/158] Compiling CaptureCore NoteGotoPickerPresentation.swift
[80/158] Compiling CaptureCore CaptureAgendaInlineText.swift
/tmp/bob-mac-capture-s0.2-athena-verify-1795980100/Sources/CaptureCore/CaptureAgendaLayout.swift:321:13: warning: variable 'calendar' was never mutated; consider changing to 'let' constant
319 |             return nil
320 |         }
321 |         var calendar = calendar
    |             `- warning: variable 'calendar' was never mutated; consider changing to 'let' constant
322 |         let components = DateComponents(
323 |             year: year,
[81/158] Compiling CaptureCore CaptureAgendaLayout.swift
/tmp/bob-mac-capture-s0.2-athena-verify-1795980100/Sources/CaptureCore/CaptureAgendaLayout.swift:321:13: warning: variable 'calendar' was never mutated; consider changing to 'let' constant
319 |             return nil
320 |         }
321 |         var calendar = calendar
    |             `- warning: variable 'calendar' was never mutated; consider changing to 'let' constant
322 |         let components = DateComponents(
323 |             year: year,
[82/158] Compiling CaptureCore CaptureAgendaModels.swift
/tmp/bob-mac-capture-s0.2-athena-verify-1795980100/Sources/CaptureCore/CaptureAgendaLayout.swift:321:13: warning: variable 'calendar' was never mutated; consider changing to 'let' constant
319 |             return nil
320 |         }
321 |         var calendar = calendar
    |             `- warning: variable 'calendar' was never mutated; consider changing to 'let' constant
322 |         let components = DateComponents(
323 |             year: year,
[83/158] Compiling CaptureCore CompletionRowContent.swift
[84/158] Compiling CaptureCore DependencyPickerPresentation.swift
[85/158] Compiling CaptureCore CapturePickerPresentation.swift
[86/158] Compiling CaptureCore CapturePlaceMenuPresentation.swift
[87/158] Compiling CaptureCore CaptureTransferPresentation.swift
[88/158] Compiling CaptureCore CaptureTypeAheadHold.swift
[89/158] Compiling CaptureCore CaptureTargetsCache.swift
[90/158] Compiling CaptureCore CaptureTaskBlockPresentation.swift
[91/158] Compiling CaptureCore CapturePomodoroLineTokens.swift
[92/158] Compiling CaptureCore CapturePomodoroLinkPresentation.swift
[93/158] Compiling CaptureCore CaptureLinkGuardPresentation.swift
[94/158] Compiling CaptureCore CaptureList.swift
[95/158] Compiling CaptureCore SnoozeWakeList.swift
[96/158] Compiling CaptureCore SnoozeWakeNoticePolicy.swift
[97/158] Compiling CaptureCore GcalNoteSession.swift
[98/158] Compiling CaptureCore LogRecallBandPresentation.swift
[99/158] Compiling CaptureCore SnoozeWakeNoticePresentation.swift
[100/158] Compiling CaptureCore SnoozeWakeReceipt.swift
[101/158] Compiling CaptureCore CaptureGmailPeek.swift
[102/158] Compiling CaptureCore CaptureGrammarGate.swift
[103/158] Compiling CaptureCore CapturePlanBudgetPresentation.swift
[104/158] Compiling CaptureCore CapturePomodoroAdjustPresentation.swift
[105/158] Compiling CaptureCore CaptureOpenPlan.swift
[106/158] Compiling CaptureCore CapturePanelPlacement.swift
[107/158] Compiling CaptureCore CaptureNoteGotoScopeState.swift
[108/158] Compiling CaptureCore CaptureNotePullPresentation.swift
[109/158] Compiling CaptureCore CapturePomodoroMergePresentation.swift
[110/158] Compiling CaptureCore CapturePomodoroPastPresentation.swift
[111/158] Compiling CaptureCore CaptureSnoozeWake.swift
[112/158] Compiling CaptureCore CaptureSubBulletPresentation.swift
[113/158] Compiling CaptureCore CapturePomodoroResetPresentation.swift
[114/158] Compiling CaptureCore CapturePomodoroShiftPresentation.swift
[115/158] Compiling CaptureCore CaptureNotebookPresentation.swift
[116/158] Compiling CaptureCore CaptureOpenHintPresentation.swift
[117/158] Compiling CaptureCore CaptureProjectNotePresentation.swift
[118/158] Compiling CaptureCore CapturePullInOutcomes.swift
[119/158] Compiling CaptureCore LogRecallState.swift
[120/158] Compiling CaptureCore MeetingNotesModels.swift
[121/158] Compiling CaptureCore CaptureRefFileUnder.swift
[122/158] Compiling CaptureCore CaptureRefPresentation.swift
[123/158] Compiling CaptureCore CaptureAgendaPresentation.swift
[124/158] Compiling CaptureCore CaptureAgendaRefreshFilter.swift
[125/158] Compiling CaptureCore CaptureAgendaRefreshState.swift
[126/158] Compiling CaptureCore CaptureRecordPresentation.swift
[127/158] Compiling CaptureCore CaptureRecordPreviewPresentation.swift
[128/158] Compiling CaptureCore MeetingNotesPresentation.swift
/tmp/bob-mac-capture-s0.2-athena-verify-1795980100/Sources/CaptureCore/MeetingNotesSession.swift:334:17: warning: no 'async' operations occur within 'await' expression
332 |             do {
333 |                 let result = try await process.meetingNotesFile(request)
334 |                 await self?.receiveWrite(result, session: token)
    |                 `- warning: no 'async' operations occur within 'await' expression
335 |             } catch {
336 |                 await self?.receiveWriteError(error, session: token)

/tmp/bob-mac-capture-s0.2-athena-verify-1795980100/Sources/CaptureCore/MeetingNotesSession.swift:336:17: warning: no 'async' operations occur within 'await' expression
334 |                 await self?.receiveWrite(result, session: token)
335 |             } catch {
336 |                 await self?.receiveWriteError(error, session: token)
    |                 `- warning: no 'async' operations occur within 'await' expression
337 |             }
338 |         }

/tmp/bob-mac-capture-s0.2-athena-verify-1795980100/Sources/CaptureCore/MeetingNotesSession.swift:375:17: warning: no 'async' operations occur within 'await' expression
373 |             do {
374 |                 let result = try await process.meetingNotesList()
375 |                 await self?.receiveList(result, session: token, list: listToken)
    |                 `- warning: no 'async' operations occur within 'await' expression
376 |             } catch {
377 |                 await self?.receiveListError(error, session: token, list: listToken)

/tmp/bob-mac-capture-s0.2-athena-verify-1795980100/Sources/CaptureCore/MeetingNotesSession.swift:377:17: warning: no 'async' operations occur within 'await' expression
375 |                 await self?.receiveList(result, session: token, list: listToken)
376 |             } catch {
377 |                 await self?.receiveListError(error, session: token, list: listToken)
    |                 `- warning: no 'async' operations occur within 'await' expression
378 |             }
379 |         }

/tmp/bob-mac-capture-s0.2-athena-verify-1795980100/Sources/CaptureCore/MeetingNotesSession.swift:399:17: warning: no 'async' operations occur within 'await' expression
397 |             do {
398 |                 let result = try await process.meetingNotesPreview(options)
399 |                 await self?.receivePreview(result, options: options, generation: token)
    |                 `- warning: no 'async' operations occur within 'await' expression
400 |             } catch {
401 |                 await self?.receivePreviewError(error, generation: token)

/tmp/bob-mac-capture-s0.2-athena-verify-1795980100/Sources/CaptureCore/MeetingNotesSession.swift:401:17: warning: no 'async' operations occur within 'await' expression
399 |                 await self?.receivePreview(result, options: options, generation: token)
400 |             } catch {
401 |                 await self?.receivePreviewError(error, generation: token)
    |                 `- warning: no 'async' operations occur within 'await' expression
402 |             }
403 |         }
[129/158] Compiling CaptureCore MeetingNotesSession.swift
/tmp/bob-mac-capture-s0.2-athena-verify-1795980100/Sources/CaptureCore/MeetingNotesSession.swift:334:17: warning: no 'async' operations occur within 'await' expression
332 |             do {
333 |                 let result = try await process.meetingNotesFile(request)
334 |                 await self?.receiveWrite(result, session: token)
    |                 `- warning: no 'async' operations occur within 'await' expression
335 |             } catch {
336 |                 await self?.receiveWriteError(error, session: token)

/tmp/bob-mac-capture-s0.2-athena-verify-1795980100/Sources/CaptureCore/MeetingNotesSession.swift:336:17: warning: no 'async' operations occur within 'await' expression
334 |                 await self?.receiveWrite(result, session: token)
335 |             } catch {
336 |                 await self?.receiveWriteError(error, session: token)
    |                 `- warning: no 'async' operations occur within 'await' expression
337 |             }
338 |         }

/tmp/bob-mac-capture-s0.2-athena-verify-1795980100/Sources/CaptureCore/MeetingNotesSession.swift:375:17: warning: no 'async' operations occur within 'await' expression
373 |             do {
374 |                 let result = try await process.meetingNotesList()
375 |                 await self?.receiveList(result, session: token, list: listToken)
    |                 `- warning: no 'async' operations occur within 'await' expression
376 |             } catch {
377 |                 await self?.receiveListError(error, session: token, list: listToken)

/tmp/bob-mac-capture-s0.2-athena-verify-1795980100/Sources/CaptureCore/MeetingNotesSession.swift:377:17: warning: no 'async' operations occur within 'await' expression
375 |                 await self?.receiveList(result, session: token, list: listToken)
376 |             } catch {
377 |                 await self?.receiveListError(error, session: token, list: listToken)
    |                 `- warning: no 'async' operations occur within 'await' expression
378 |             }
379 |         }

/tmp/bob-mac-capture-s0.2-athena-verify-1795980100/Sources/CaptureCore/MeetingNotesSession.swift:399:17: warning: no 'async' operations occur within 'await' expression
397 |             do {
398 |                 let result = try await process.meetingNotesPreview(options)
399 |                 await self?.receivePreview(result, options: options, generation: token)
    |                 `- warning: no 'async' operations occur within 'await' expression
400 |             } catch {
401 |                 await self?.receivePreviewError(error, generation: token)

/tmp/bob-mac-capture-s0.2-athena-verify-1795980100/Sources/CaptureCore/MeetingNotesSession.swift:401:17: warning: no 'async' operations occur within 'await' expression
399 |                 await self?.receivePreview(result, options: options, generation: token)
400 |             } catch {
401 |                 await self?.receivePreviewError(error, generation: token)
    |                 `- warning: no 'async' operations occur within 'await' expression
402 |             }
403 |         }
[130/158] Compiling CaptureCore CapturePullInRequirementChoices.swift
[131/158] Compiling CaptureCore CapturePullInRequirementModels.swift
[132/158] Compiling CaptureCore TaskLinkPickerPresentation.swift
[133/158] Compiling CaptureCore WalkAttentionModels.swift
[134/158] Compiling CaptureCore CaptureTogglePresentation.swift
[135/158] Compiling CaptureCore CaptureTransferFailurePresentation.swift
[136/158] Compiling CaptureCore CaptureRelatedModels.swift
[137/158] Compiling CaptureCore CaptureRelationCancelPresentation.swift
[138/158] Compiling CaptureCore LogRecallCatalog.swift
[139/158] Compiling CaptureCore LogRecallRanking.swift
[140/158] Compiling CaptureCore CaptureModels.swift
/tmp/bob-mac-capture-s0.2-athena-verify-1795980100/Sources/CaptureCore/CaptureModels.swift:10890:13: warning: no calls to throwing functions occur within 'try' expression
10888 |         let container = try decoder.singleValueContainer()
10889 |         // Explicit null has no value; treat it as absent.
10890 |         if (try? container.decodeNil()) == true {
      |             `- warning: no calls to throwing functions occur within 'try' expression
10891 |             throw DecodingError.valueNotFound(
10892 |                 CaptureThemeSuggestion.self,
[141/158] Compiling CaptureCore CaptureMoveChoicePresentation.swift
/tmp/bob-mac-capture-s0.2-athena-verify-1795980100/Sources/CaptureCore/CaptureModels.swift:10890:13: warning: no calls to throwing functions occur within 'try' expression
10888 |         let container = try decoder.singleValueContainer()
10889 |         // Explicit null has no value; treat it as absent.
10890 |         if (try? container.decodeNil()) == true {
      |             `- warning: no calls to throwing functions occur within 'try' expression
10891 |             throw DecodingError.valueNotFound(
10892 |                 CaptureThemeSuggestion.self,
[142/158] Compiling CaptureCore CaptureTextRanges.swift
[143/158] Compiling CaptureCore CaptureTodayPomodoroGoto.swift
[144/159] Wrapping AST for CaptureCore for debugging
[146/344] Compiling RefsCore RefsPickerScope.swift
[147/344] Compiling RefsCore RefsPDFUpdates.swift
[148/344] Compiling RefsCore RefsPanelGeometry.swift
[149/344] Compiling RefsCore RefsNew.swift
[150/344] Compiling RefsCore RefsNewest.swift
[151/344] Compiling RefsCore RefsToday.swift
[152/344] Compiling CaptureCoreTests CaptureDrawerTextSpanTests.swift
[153/344] Compiling CaptureCoreTests CaptureEditWriteTests.swift
[154/344] Compiling CaptureCoreTests CaptureEqualsGestureTests.swift
[155/346] Compiling RefsCore RefsTabsRanking.swift
[156/346] Compiling RefsCore RefsScanReceipt.swift
[157/346] Compiling RefsCore RefsRename.swift
/tmp/bob-mac-capture-s0.2-athena-verify-1795980100/Sources/RefsCore/RefsRename.swift:17:12: warning: no calls to throwing functions occur within 'try' expression
 15 |     public init(from decoder: Decoder) throws {
 16 |         let container = try decoder.singleValueContainer()
 17 |         if try container.decodeNil() {
    |            `- warning: no calls to throwing functions occur within 'try' expression
 18 |             self = .null
 19 |         } else if let value = try? container.decode(Bool.self) {
[158/346] Compiling RefsCore RefsModel.swift
[159/346] Compiling RefsCore RefsListScroll.swift
[160/346] Compiling RefsCore RefsHighlightPicker.swift
[161/346] Compiling RefsCore RefsDecoding.swift
[162/346] Compiling RefsCore RefsFetching.swift
[163/346] Compiling CaptureCoreTests WikilinkTaskPickerPresentationTests.swift
[164/346] Compiling CaptureCoreTests WorkBadgeToneTests.swift
[165/346] Compiling CaptureCoreTests WalkAttentionDecodingTests.swift
[166/346] Compiling CaptureCoreTests WalkAttentionPresentationTests.swift
[167/346] Compiling RefsCore RefsArrivals.swift
[168/346] Compiling CaptureCoreTests WalkAttentionRefreshPolicyTests.swift
[169/346] Compiling CaptureCoreTests WalkAttentionToneTests.swift
[170/346] Compiling CaptureCoreTests FuzzyMatcherTests.swift
[171/346] Compiling CaptureCoreTests GcalNoteContractTests.swift
[172/346] Compiling RefsCore RefsInspectorImages.swift
[173/346] Compiling RefsCore RefsLinks.swift
[174/346] Emitting module RefsCore
[175/346] Compiling RefsCore HighlightsSaveScan.swift
[176/346] Compiling RefsCore RefsTodayLinkModels.swift
[177/346] Compiling RefsCore RefsTabClose.swift
[178/346] Compiling RefsCore RefsSectionedWindow.swift
[179/346] Compiling RefsCore RefsSelection.swift
[180/346] Compiling RefsCore RefsWatcherRelevance.swift
[181/346] Compiling CaptureCoreTests CaptureRequirementCardDecodingTests.swift
[182/346] Compiling CaptureCoreTests CaptureRequirementMarkTests.swift
[183/346] Compiling RefsCore RefsRanking.swift
[184/346] Compiling CaptureCoreTests SimilarTasksBandPolicyTests.swift
[185/346] Compiling CaptureCoreTests SimilarTasksBandPresentationTests.swift
[186/346] Compiling CaptureCoreTests CaptureTaskGotoScopeStateTests.swift
[187/346] Compiling CaptureCoreTests CaptureTaskThemeTests.swift
[188/346] Compiling CaptureCoreTests CaptureSuccessorOfferRowsTests.swift
[189/346] Compiling CaptureCoreTests CaptureSuccessorPresentationTests.swift
[190/346] Compiling CaptureCoreTests CapturePanelPlacementTests.swift
[191/346] Compiling CaptureCoreTests CapturePickerPresentationTests.swift
[192/346] Compiling CaptureCoreTests CapturePlaceMenuPresentationTests.swift
[193/346] Compiling CaptureCoreTests CaptureGmailDecodingTests.swift
[194/346] Compiling CaptureCoreTests CaptureGrammarGateTests.swift
[195/346] Compiling CaptureCoreTests CaptureInboxRouteClientTests.swift
[196/346] Compiling CaptureCoreTests TaskDisplayTextTests.swift
[197/346] Compiling CaptureCoreTests TaskGotoPickerPresentationTests.swift
[198/346] Compiling CaptureCoreTests LogRecallRankingTests.swift
[199/346] Compiling CaptureCoreTests LogRecallStateTests.swift
[200/346] Compiling CaptureCoreTests MeetingNotesAgendaTests.swift
[201/346] Compiling CaptureCoreTests MeetingNotesContractTests.swift
[202/346] Compiling CaptureCoreTests LogRecallCatalogTests.swift
[203/346] Compiling CaptureCoreTests LogRecallClientTests.swift
[204/346] Compiling CaptureCoreTests MeetingNotesSessionTests.swift
/tmp/bob-mac-capture-s0.2-athena-verify-1795980100/Tests/CaptureCoreTests/MeetingNotesSessionTests.swift:494:17: warning: no 'async' operations occur within 'await' expression
492 |             Task {
493 |                 try await Task.sleep(nanoseconds: nanoseconds)
494 |                 await self.timeout()
    |                 `- warning: no 'async' operations occur within 'await' expression
495 |             }
496 |         }
[205/346] Compiling CaptureCoreTests NoteGotoOpenLogStoreTests.swift
/tmp/bob-mac-capture-s0.2-athena-verify-1795980100/Tests/CaptureCoreTests/MeetingNotesSessionTests.swift:494:17: warning: no 'async' operations occur within 'await' expression
492 |             Task {
493 |                 try await Task.sleep(nanoseconds: nanoseconds)
494 |                 await self.timeout()
    |                 `- warning: no 'async' operations occur within 'await' expression
495 |             }
496 |         }
[206/346] Compiling CaptureCoreTests CaptureAgendaBoundaryRefreshTests.swift
[207/346] Compiling CaptureCoreTests CaptureAgendaBufferTests.swift
[208/346] Compiling CaptureCoreTests CaptureAgendaCalendarPlannerTests.swift
[209/346] Compiling RefsCore RefsHighlightsTabs.swift
[210/346] Compiling RefsCore RefsInspector.swift
[211/346] Compiling CaptureCoreTests CaptureRelationCompleteTests.swift
[212/346] Compiling CaptureCoreTests CaptureRelationHeldPresentationTests.swift
[213/346] Compiling RefsCore RefsCaption.swift
[214/346] Compiling RefsCore RefsCode.swift
[215/346] Compiling RefsCore RefsCopy.swift
[216/346] Compiling CaptureCoreTests CaptureLinkGuardPresentationTests.swift
[217/346] Compiling CaptureCoreTests CaptureListTests.swift
[218/346] Compiling CaptureCoreTests CaptureMailCloseTests.swift
[219/346] Emitting module CaptureCoreTests
[220/346] Compiling CaptureCoreTests CaptureSnoozeWakePolicyTests.swift
[221/346] Compiling CaptureCoreTests CaptureSubBulletPresentationTests.swift
[222/346] Compiling CaptureCoreTests CaptureTaskTypeTests.swift
[223/346] Compiling CaptureCoreTests CaptureTodayPomodoroGotoTests.swift
[224/346] Compiling CaptureCoreTests CaptureProjectNotePresentationTests.swift
[225/346] Compiling CaptureCoreTests CapturePullInClientTests.swift
[226/346] Compiling CaptureCoreTests CapturePomodorosTests.swift
[227/346] Compiling CaptureCoreTests CaptureProjectNoteMovePresentationTests.swift
[228/346] Compiling CaptureCoreTests CaptureCaretGotoDecodingTests.swift
[229/346] Compiling CaptureCoreTests CaptureClipPresentationTests.swift
[230/346] Compiling CaptureCoreTests CaptureCloseTaskCommaAssistTests.swift
[231/346] Compiling CaptureCoreTests CaptureCompletionMenuTests.swift
[232/346] Compiling CaptureCoreTests CaptureDirectiveWireTests.swift
[233/346] Compiling CaptureCoreTests CaptureDrawerAnnotationTests.swift
[234/346] Compiling CaptureCoreTests CaptureRewriteResponseTests.swift
[235/346] Compiling CaptureCoreTests CaptureSavedTemplatesTests.swift
[236/346] Compiling RefsCore RefsQuoteUnderline.swift
[237/346] Compiling RefsCore RefsScan.swift
[238/346] Compiling RefsCore RefsTodayLinkCard.swift
[239/346] Compiling RefsCore RefsStores.swift
[240/346] Compiling RefsCore RefsTodayLinkPresentation.swift
[242/347] Compiling CaptureCoreTests CapturePullInDecodingTests.swift
[243/347] Compiling CaptureCoreTests CapturePullInOutcomesTests.swift
[244/347] Compiling CaptureCoreTests CapturePullInRequirementOutcomesTests.swift
[245/347] Compiling CaptureCoreTests CaptureRecordPreviewTests.swift
[246/347] Compiling CaptureCoreTests CaptureTypeAheadHoldTests.swift
[247/347] Compiling CaptureCoreTests CaptureUnconfiguredThemePresentationTests.swift
[247/347] Wrapping AST for RefsCore for debugging
[249/347] Compiling CaptureCoreTests CaptureTaskBlockPresentationTests.swift
[250/347] Compiling CaptureCoreTests CaptureTaskCompletePresentationTests.swift
[251/364] Compiling CaptureCoreTests CaptureRecordRevisitsTests.swift
[252/364] Compiling CaptureCoreTests CaptureRecordTests.swift
[253/364] Compiling CaptureCoreTests CaptureRefFileUnderTests.swift
[254/364] Compiling CaptureCoreTests CaptureRefPresentationTests.swift
[255/381] Compiling RefsCoreTests RefsNewTests.swift
[256/381] Emitting module refs_rank
[257/381] Compiling refs_rank main.swift
[258/382] Wrapping AST for refs-rank for debugging
[259/382] Write Objects.LinkFileList
[261/382] Compiling RefsCoreTests RefsPDFUpdatesTests.swift
[262/382] Compiling RefsCoreTests RefsCopyAlternatesTests.swift
[263/382] Compiling RefsCoreTests RefsListScrollTests.swift
[264/382] Compiling RefsCoreTests RefsModelTests.swift
[265/382] Compiling RefsCoreTests RefsStoresTests.swift
[266/382] Compiling RefsCoreTests RefsTabCloseTests.swift
[267/382] Compiling RefsCoreTests RefsArrivalsTests.swift
[268/382] Emitting module RefsCoreTests
[269/382] Compiling RefsCoreTests RefsCodeTests.swift
[270/382] Compiling CaptureCoreTests CaptureAgendaSnoozedTests.swift
[271/382] Compiling CaptureCoreTests CaptureAliasTipDecodingTests.swift
[272/382] Compiling CaptureCoreTests CaptureAliasTipPresentationTests.swift
[273/382] Compiling CaptureCoreTests BlockIDDecodingTests.swift
[274/382] Compiling CaptureCoreTests BlockIDGotoPickerIndexTests.swift
[275/382] Compiling CaptureCoreTests BlockIDPickerIndexTests.swift
[276/382] Compiling CaptureCoreTests CaptureTogglePresentationTests.swift
[277/382] Compiling CaptureCoreTests CaptureTransferPresentationTests.swift
[278/382] Compiling CaptureCoreTests CaptureRelatedModelsTests.swift
[279/382] Compiling CaptureCoreTests CaptureRelationCancelTests.swift
[280/382] Compiling CaptureCoreTests DependencyPickerPresentationTests.swift
[281/382] Compiling CaptureCoreTests EventTimeRailTests.swift
[282/382] Compiling CaptureCoreTests CaptureAgendaPresentationTests.swift
[283/382] Compiling CaptureCoreTests CaptureAgendaRefreshFilterTests.swift
[284/382] Compiling CaptureCoreTests CaptureAgendaRefreshStateTests.swift
[285/382] Compiling CaptureCoreTests BlockIDRulesTests.swift
[286/382] Compiling CaptureCoreTests BobEnvironmentTests.swift
[287/382] Compiling CaptureCoreTests BobExecutableResolverTests.swift
[288/382] Compiling CaptureCoreTests CaptureAgendaCalendarTests.swift
[289/382] Compiling CaptureCoreTests CaptureAgendaFitPlannerTests.swift
[290/382] Compiling CaptureCoreTests CaptureAgendaHoldTests.swift
[291/382] Compiling RefsCoreTests RefsSectionsTests.swift
[292/382] Compiling RefsCoreTests RefsLinksTests.swift
[293/382] Compiling CaptureCoreTests CompletionRowContentTests.swift
[294/382] Compiling CaptureCoreTests DependencyDecodingTests.swift
[295/382] Compiling CaptureCoreTests SnoozeWakeListTests.swift
[296/382] Compiling CaptureCoreTests SnoozeWakeNoticePolicyTests.swift
[297/382] Compiling CaptureCoreTests CapturePlanBudgetPresentationTests.swift
[298/382] Compiling CaptureCoreTests CapturePomodoroAdjustPresentationTests.swift
[299/382] Compiling CaptureCoreTests CapturePomodoroBlockPresentationTests.swift
[300/382] Compiling CaptureCoreTests CapturePomodoroShiftPresentationTests.swift
[301/382] Compiling CaptureCoreTests CapturePomodoroSplitPresentationTests.swift
[302/382] Compiling CaptureCoreTests CapturePomodoroStartPresentationTests.swift
[303/382] Compiling CaptureCoreTests CapturePomodoroMergePresentationTests.swift
[304/382] Compiling CaptureCoreTests CapturePomodoroPastPresentationTests.swift
[305/382] Compiling CaptureCoreTests CapturePomodoroResetPresentationTests.swift
[305/382] Linking refs-rank
[307/382] Compiling RefsCoreTests RefsImageMetricsTests.swift
[308/382] Compiling RefsCoreTests RefsInspectorTests.swift
[309/382] Compiling RefsCoreTests RefsHighlightsTabsTests.swift
[310/382] Compiling RefsCoreTests RefsCopyTests.swift
[311/382] Compiling RefsCoreTests RefsDecodingTests.swift
[312/382] Compiling RefsCoreTests HighlightsSaveScanTests.swift
[313/382] Compiling RefsCoreTests RefsFetchingTests.swift
[314/382] Compiling RefsCoreTests RefsTodayLinkThemeTests.swift
[315/382] Compiling RefsCoreTests RefsRankingTests.swift
[316/382] Compiling RefsCoreTests RefsQuoteUnderlineTests.swift
[317/382] Compiling RefsCoreTests RefsTodayLinkSuggestionTests.swift
[318/382] Compiling RefsCoreTests RefsWatcherRelevanceTests.swift
[319/382] Compiling RefsCoreTests RefsScanTests.swift
[320/382] Compiling RefsCoreTests RefsRenameTests.swift
[321/382] Compiling RefsCoreTests RefsPickerScopeTests.swift
[322/382] Compiling RefsCoreTests RefsPanelGeometryTests.swift
[323/382] Compiling RefsCoreTests RefsTodayTests.swift
[324/382] Compiling RefsCoreTests RefsNewestTests.swift
[325/382] Compiling RefsCoreTests RefsScanReceiptTests.swift
[326/382] Compiling RefsCoreTests RefsTodayLinkTests.swift
[327/383] Wrapping AST for RefsCoreTests for debugging
[329/383] Compiling CaptureCoreTests CaptureInboxRouteDecodingTests.swift
[330/383] Compiling CaptureCoreTests CaptureInboxRouteStateTests.swift
[331/383] Compiling CaptureCoreTests CaptureLineCaseToggleTests.swift
[332/383] Compiling CaptureCoreTests CaptureRelationSuccessorDecodingTests.swift
[333/383] Compiling CaptureCoreTests CaptureRelationSuccessorPresentationTests.swift
[334/383] Compiling CaptureCoreTests SnoozeWakeReceiptTests.swift
[335/383] Compiling CaptureCoreTests TaskCompletePickerPresentationTests.swift
[336/383] Compiling CaptureCoreTests SnoozeWakeNoticePresentationTests.swift
[337/383] Compiling CaptureCoreTests SnoozeWakeProcessClientTests.swift
[338/383] Compiling CaptureCoreTests TaskLinkPickerPresentationTests.swift
[339/383] Compiling CaptureCoreTests WalkAttentionClientTests.swift
[340/383] Compiling CaptureCoreTests CaptureRelationshipCopyTests.swift
[341/383] Compiling CaptureCoreTests CaptureRelationshipPresentationTests.swift
[342/383] Compiling CaptureCoreTests PomodoroThemeSwatchesTests.swift
[343/383] Compiling CaptureCoreTests ProjectTaskMovePickerPresentationTests.swift
[344/383] Compiling CaptureCoreTests CaptureMoveChoiceTests.swift
[345/383] Compiling CaptureCoreTests CaptureNoteGotoScopeStateTests.swift
[346/383] Compiling CaptureCoreTests CaptureNotebookPresentationTests.swift
[347/383] Compiling CaptureCoreTests NoteGotoSnapshotStoreTests.swift
[348/383] Compiling CaptureCoreTests ParentTaskPickerPresentationTests.swift
[349/383] Compiling CaptureCoreTests CaptureMergeInDecodingTests.swift
[350/383] Compiling CaptureCoreTests CaptureMergeInPresentationTests.swift
[351/383] Compiling CaptureCoreTests CaptureModelTests.swift
[352/383] Compiling CaptureCoreTests NoteGotoPickerPresentationTests.swift
[353/383] Compiling CaptureCoreTests NoteGotoRecentPresentationTests.swift
[354/383] Compiling CaptureCoreTests CaptureOfferCloseDecodingTests.swift
[355/383] Compiling CaptureCoreTests CaptureOpenHintPresentationTests.swift
[356/383] Compiling CaptureCoreTests CaptureOpenPlanTests.swift
[357/383] Compiling CaptureCoreTests CapturePomodoroClosePresentationTests.swift
[358/383] Compiling CaptureCoreTests CapturePomodoroLineTokensTests.swift
[359/383] Compiling CaptureCoreTests CapturePomodoroLinkPresentationTests.swift
[360/383] Compiling CaptureCoreTests CaptureWordMotionTests.swift
[361/383] Compiling CaptureCoreTests CaptureWorkLogCompletionTests.swift
[362/383] Compiling CaptureCoreTests CaptureAgendaHomesTests.swift
[363/383] Compiling CaptureCoreTests CaptureAgendaInlineTextTests.swift
[364/383] Compiling CaptureCoreTests CaptureAgendaModelsTests.swift
[365/383] Compiling CaptureCoreTests PullInLinkStateTests.swift
[366/383] Compiling CaptureCoreTests SimilarTasksBandEditsTests.swift
[367/383] Compiling CaptureCoreTests ActiveTaskPickerPresentationTests.swift
[368/383] Compiling CaptureCoreTests AliasTipLedgerStoreTests.swift
[369/383] Compiling CaptureCoreTests AliasTipPolicyTests.swift
[370/383] Compiling CaptureCoreTests GcalNotePresentationTests.swift
[371/383] Compiling CaptureCoreTests GcalNoteSessionTests.swift
[372/383] Compiling CaptureCoreTests BobMacCaptureLaunchContextTests.swift
[373/383] Compiling CaptureCoreTests BobProcessClientTests.swift
[374/383] Compiling CaptureCoreTests CanceledDraftStashStoreTests.swift
[375/384] Wrapping AST for CaptureCoreTests for debugging
[376/384] /tmp/bob-mac-capture-s0.2-athena-verify-1795980100/.build/x86_64-pc-linux-gnu/debug/BobMacCapturePackageDiscoveredTests.derived/all-discovered-tests.swift
[377/384] Write sources
[379/388] Compiling BobMacCapturePackageDiscoveredTests all-discovered-tests.swift
[380/388] Compiling BobMacCapturePackageDiscoveredTests RefsCoreTests.swift
[381/388] Emitting module BobMacCapturePackageDiscoveredTests
[382/388] Compiling BobMacCapturePackageDiscoveredTests CaptureCoreTests.swift
[383/389] /tmp/bob-mac-capture-s0.2-athena-verify-1795980100/.build/x86_64-pc-linux-gnu/debug/BobMacCapturePackageTests.derived/runner.swift
[384/389] Write sources
[385/389] Wrapping AST for BobMacCapturePackageDiscoveredTests for debugging
[387/391] Emitting module BobMacCapturePackageTests
[388/391] Compiling BobMacCapturePackageTests runner.swift
[389/392] Wrapping AST for BobMacCapturePackageTests for debugging
[390/392] Write Objects.LinkFileList
[391/392] Linking BobMacCapturePackageTests.xctest
Build complete! (68.03s)
[0/1] Planning build
Building for debugging...
[0/5] Write swift-version--413BBEA0737331CC.txt
Build complete! (0.43s)
Test Suite 'All tests' started at 2026-11-29 14:22:37.310
Test Suite 'debug.xctest' started at 2026-11-29 14:22:37.312
Test Suite 'ActiveTaskPickerPresentationTests' started at 2026-11-29 14:22:37.312
Test Case 'ActiveTaskPickerPresentationTests.testReadyCandidateShowsNoBadgeAndNoBetAccessibilityLabel' started at 2026-11-29 14:22:37.312
Test Case 'ActiveTaskPickerPresentationTests.testReadyCandidateShowsNoBadgeAndNoBetAccessibilityLabel' passed (0.002 seconds)
Test Suite 'ActiveTaskPickerPresentationTests' passed at 2026-11-29 14:22:37.313
	 Executed 1 test, with 0 failures (0 unexpected) in 0.002 (0.002) seconds
Test Suite 'AliasTipLedgerStoreTests' started at 2026-11-29 14:22:37.313
Test Case 'AliasTipLedgerStoreTests.testCorruptBlobRecoversToEmpty' started at 2026-11-29 14:22:37.313
Test Case 'AliasTipLedgerStoreTests.testCorruptBlobRecoversToEmpty' passed (0.102 seconds)
Test Case 'AliasTipLedgerStoreTests.testEmptyLedgerLoadsFresh' started at 2026-11-29 14:22:37.416
Test Case 'AliasTipLedgerStoreTests.testEmptyLedgerLoadsFresh' passed (0.001 seconds)
Test Case 'AliasTipLedgerStoreTests.testOlderLedgerWithoutDroppedMapLoads' started at 2026-11-29 14:22:37.416
Test Case 'AliasTipLedgerStoreTests.testOlderLedgerWithoutDroppedMapLoads' passed (0.001 seconds)
Test Case 'AliasTipLedgerStoreTests.testResetClearsTheLedger' started at 2026-11-29 14:22:37.418
Test Case 'AliasTipLedgerStoreTests.testResetClearsTheLedger' passed (0.003 seconds)
Test Case 'AliasTipLedgerStoreTests.testRoundTripPersistsAsJSONString' started at 2026-11-29 14:22:37.421
Test Case 'AliasTipLedgerStoreTests.testRoundTripPersistsAsJSONString' passed (0.001 seconds)
Test Case 'AliasTipLedgerStoreTests.testStoreQueriesReflectRecordedChances' started at 2026-11-29 14:22:37.422
Test Case 'AliasTipLedgerStoreTests.testStoreQueriesReflectRecordedChances' passed (0.001 seconds)
Test Case 'AliasTipLedgerStoreTests.testStoreRecordsIneligibleSigils' started at 2026-11-29 14:22:37.423
Test Case 'AliasTipLedgerStoreTests.testStoreRecordsIneligibleSigils' passed (0.001 seconds)
Test Case 'AliasTipLedgerStoreTests.testStoreWithdrawalIsIdempotentForOneCredit' started at 2026-11-29 14:22:37.424
Test Case 'AliasTipLedgerStoreTests.testStoreWithdrawalIsIdempotentForOneCredit' passed (0.001 seconds)
Test Case 'AliasTipLedgerStoreTests.testStoreWithdrawsHits' started at 2026-11-29 14:22:37.425
Test Case 'AliasTipLedgerStoreTests.testStoreWithdrawsHits' passed (0.001 seconds)
Test Case 'AliasTipLedgerStoreTests.testUnknownVersionResetsToEmpty' started at 2026-11-29 14:22:37.426
Test Case 'AliasTipLedgerStoreTests.testUnknownVersionResetsToEmpty' passed (0.001 seconds)
Test Case 'AliasTipLedgerStoreTests.testWeekBucketsTrackHitsMissesShown' started at 2026-11-29 14:22:37.426
Test Case 'AliasTipLedgerStoreTests.testWeekBucketsTrackHitsMissesShown' passed (0.0 seconds)
Test Case 'AliasTipLedgerStoreTests.testWeekRolloverKeepsTwelveNewestWeeks' started at 2026-11-29 14:22:37.427
Test Case 'AliasTipLedgerStoreTests.testWeekRolloverKeepsTwelveNewestWeeks' passed (0.001 seconds)
Test Suite 'AliasTipLedgerStoreTests' passed at 2026-11-29 14:22:37.428
	 Executed 12 tests, with 0 failures (0 unexpected) in 0.114 (0.114) seconds
Test Suite 'AliasTipPolicyTests' started at 2026-11-29 14:22:37.428
Test Case 'AliasTipPolicyTests.testDroppedTipCountsAsMissNotShown' started at 2026-11-29 14:22:37.428
Test Case 'AliasTipPolicyTests.testDroppedTipCountsAsMissNotShown' passed (0.0 seconds)
Test Case 'AliasTipPolicyTests.testFirstThreeMissesAreDue' started at 2026-11-29 14:22:37.428
Test Case 'AliasTipPolicyTests.testFirstThreeMissesAreDue' passed (0.0 seconds)
Test Case 'AliasTipPolicyTests.testFluencyEntryAtSeventyFivePercent' started at 2026-11-29 14:22:37.428
Test Case 'AliasTipPolicyTests.testFluencyEntryAtSeventyFivePercent' passed (0.0 seconds)
Test Case 'AliasTipPolicyTests.testFluencyHysteresisExitAndLapseRestartsAtFour' started at 2026-11-29 14:22:37.428
Test Case 'AliasTipPolicyTests.testFluencyHysteresisExitAndLapseRestartsAtFour' passed (0.0 seconds)
Test Case 'AliasTipPolicyTests.testFluencyNeedsFourChances' started at 2026-11-29 14:22:37.429
Test Case 'AliasTipPolicyTests.testFluencyNeedsFourChances' passed (0.0 seconds)
Test Case 'AliasTipPolicyTests.testHitWithdrawalCanDropBelowFluency' started at 2026-11-29 14:22:37.429
Test Case 'AliasTipPolicyTests.testHitWithdrawalCanDropBelowFluency' passed (0.0 seconds)
Test Case 'AliasTipPolicyTests.testHitWithdrawalRemovesNewestHit' started at 2026-11-29 14:22:37.429
Test Case 'AliasTipPolicyTests.testHitWithdrawalRemovesNewestHit' passed (0.0 seconds)
Test Case 'AliasTipPolicyTests.testHitWithdrawalUsesTheCreditedISOWeek' started at 2026-11-29 14:22:37.429
Test Case 'AliasTipPolicyTests.testHitWithdrawalUsesTheCreditedISOWeek' passed (0.002 seconds)
Test Case 'AliasTipPolicyTests.testIneligibleCountsPerSigil' started at 2026-11-29 14:22:37.432
Test Case 'AliasTipPolicyTests.testIneligibleCountsPerSigil' passed (0.0 seconds)
Test Case 'AliasTipPolicyTests.testRepeatedHitWithdrawalDoesNotSubtractAnotherCredit' started at 2026-11-29 14:22:37.432
Test Case 'AliasTipPolicyTests.testRepeatedHitWithdrawalDoesNotSubtractAnotherCredit' passed (0.0 seconds)
Test Case 'AliasTipPolicyTests.testSessionAllowsOneTipPerSession' started at 2026-11-29 14:22:37.432
Test Case 'AliasTipPolicyTests.testSessionAllowsOneTipPerSession' passed (0.0 seconds)
Test Case 'AliasTipPolicyTests.testSessionEscapedLessonStaysSilent' started at 2026-11-29 14:22:37.432
Test Case 'AliasTipPolicyTests.testSessionEscapedLessonStaysSilent' passed (0.0 seconds)
Test Case 'AliasTipPolicyTests.testShownTipIncrementsWeeklyShown' started at 2026-11-29 14:22:37.432
Test Case 'AliasTipPolicyTests.testShownTipIncrementsWeeklyShown' passed (0.0 seconds)
Test Case 'AliasTipPolicyTests.testSpacedGapDoublesTwoFourEight' started at 2026-11-29 14:22:37.432
Test Case 'AliasTipPolicyTests.testSpacedGapDoublesTwoFourEight' passed (0.0 seconds)
Test Case 'AliasTipPolicyTests.testWithdrawalDoesNotRecreatePrunedWeekHistory' started at 2026-11-29 14:22:37.433
Test Case 'AliasTipPolicyTests.testWithdrawalDoesNotRecreatePrunedWeekHistory' passed (0.001 seconds)
Test Suite 'AliasTipPolicyTests' passed at 2026-11-29 14:22:37.433
	 Executed 15 tests, with 0 failures (0 unexpected) in 0.006 (0.006) seconds
Test Suite 'BlockIDDecodingTests' started at 2026-11-29 14:22:37.433
Test Case 'BlockIDDecodingTests.testCandidatesWithoutLineOrPomodoroDecodeAsNil' started at 2026-11-29 14:22:37.433
Test Case 'BlockIDDecodingTests.testCandidatesWithoutLineOrPomodoroDecodeAsNil' passed (0.0 seconds)
Test Case 'BlockIDDecodingTests.testCompletionContextMapsTaskBlockIDAndRejectsUnknown' started at 2026-11-29 14:22:37.434
Test Case 'BlockIDDecodingTests.testCompletionContextMapsTaskBlockIDAndRejectsUnknown' passed (0.0 seconds)
Test Case 'BlockIDDecodingTests.testEmptyBlockIDObjectDecodesToDocumentedDefaults' started at 2026-11-29 14:22:37.434
Test Case 'BlockIDDecodingTests.testEmptyBlockIDObjectDecodesToDocumentedDefaults' passed (0.0 seconds)
Test Case 'BlockIDDecodingTests.testLinkCandidatesCarryLinePomodoroSectionAndDepth' started at 2026-11-29 14:22:37.434
Test Case 'BlockIDDecodingTests.testLinkCandidatesCarryLinePomodoroSectionAndDepth' passed (0.001 seconds)
Test Case 'BlockIDDecodingTests.testLinkFilteredResponseKeepsCaretReplacement' started at 2026-11-29 14:22:37.435
Test Case 'BlockIDDecodingTests.testLinkFilteredResponseKeepsCaretReplacement' passed (0.0 seconds)
Test Case 'BlockIDDecodingTests.testLinkFullResponseDecodesIntentCandidatesAndUsedIDs' started at 2026-11-29 14:22:37.435
Test Case 'BlockIDDecodingTests.testLinkFullResponseDecodesIntentCandidatesAndUsedIDs' passed (0.0 seconds)
Test Case 'BlockIDDecodingTests.testLinkUsedEntriesDistinguishTasksAnchorsAndDone' started at 2026-11-29 14:22:37.436
Test Case 'BlockIDDecodingTests.testLinkUsedEntriesDistinguishTasksAnchorsAndDone' passed (0.0 seconds)
Test Case 'BlockIDDecodingTests.testMissingBlockIDDecodesAsNil' started at 2026-11-29 14:22:37.436
Test Case 'BlockIDDecodingTests.testMissingBlockIDDecodesAsNil' passed (0.0 seconds)
Test Case 'BlockIDDecodingTests.testMissingNoteResponseIsNotAnError' started at 2026-11-29 14:22:37.436
Test Case 'BlockIDDecodingTests.testMissingNoteResponseIsNotAnError' passed (0.1 seconds)
Test Case 'BlockIDDecodingTests.testNewCaretResponseDecodesBodySuggestionsAndCaretGrammar' started at 2026-11-29 14:22:37.537
Test Case 'BlockIDDecodingTests.testNewCaretResponseDecodesBodySuggestionsAndCaretGrammar' passed (0.0 seconds)
Test Case 'BlockIDDecodingTests.testNewColonResponseUsesColonGrammarAndNewIntent' started at 2026-11-29 14:22:37.537
Test Case 'BlockIDDecodingTests.testNewColonResponseUsesColonGrammarAndNewIntent' passed (0.0 seconds)
Test Case 'BlockIDDecodingTests.testProjectNoteResponseHasEmptyUsedList' started at 2026-11-29 14:22:37.537
Test Case 'BlockIDDecodingTests.testProjectNoteResponseHasEmptyUsedList' passed (0.0 seconds)
Test Case 'BlockIDDecodingTests.testProjectTaskResponseDecodesNewIntentScopeAndPrjUsed' started at 2026-11-29 14:22:37.537
Test Case 'BlockIDDecodingTests.testProjectTaskResponseDecodesNewIntentScopeAndPrjUsed' passed (0.0 seconds)
Test Case 'BlockIDDecodingTests.testUnknownExplicitIntentIsUnsupportedButMissingIntentDefaultsToLink' started at 2026-11-29 14:22:37.538
Test Case 'BlockIDDecodingTests.testUnknownExplicitIntentIsUnsupportedButMissingIntentDefaultsToLink' passed (0.0 seconds)
Test Suite 'BlockIDDecodingTests' passed at 2026-11-29 14:22:37.538
	 Executed 14 tests, with 0 failures (0 unexpected) in 0.104 (0.104) seconds
Test Suite 'BlockIDGotoPickerIndexTests' started at 2026-11-29 14:22:37.538
Test Case 'BlockIDGotoPickerIndexTests.testArchivedRankedWithLivingRowsInOneOrder' started at 2026-11-29 14:22:37.538
Test Case 'BlockIDGotoPickerIndexTests.testArchivedRankedWithLivingRowsInOneOrder' passed (0.001 seconds)
Test Case 'BlockIDGotoPickerIndexTests.testArchivedSectionAppearsOnlyWithNonEmptyFilter' started at 2026-11-29 14:22:37.539
Test Case 'BlockIDGotoPickerIndexTests.testArchivedSectionAppearsOnlyWithNonEmptyFilter' passed (0.001 seconds)
Test Case 'BlockIDGotoPickerIndexTests.testBrowseHidesNewIDTakenNextFreeSuggestionAndUsedRows' started at 2026-11-29 14:22:37.539
Test Case 'BlockIDGotoPickerIndexTests.testBrowseHidesNewIDTakenNextFreeSuggestionAndUsedRows' passed (0.101 seconds)
Test Case 'BlockIDGotoPickerIndexTests.testEmptyFilterListsLivingRowsInBobOrderWithNoArchivedSection' started at 2026-11-29 14:22:37.640
Test Case 'BlockIDGotoPickerIndexTests.testEmptyFilterListsLivingRowsInBobOrderWithNoArchivedSection' passed (0.0 seconds)
Test Case 'BlockIDGotoPickerIndexTests.testEmptyNoteKeepsNewIDEmptyState' started at 2026-11-29 14:22:37.640
Test Case 'BlockIDGotoPickerIndexTests.testEmptyNoteKeepsNewIDEmptyState' passed (0.0 seconds)
Test Case 'BlockIDGotoPickerIndexTests.testExactMatchPreselectsFirst' started at 2026-11-29 14:22:37.641
Test Case 'BlockIDGotoPickerIndexTests.testExactMatchPreselectsFirst' passed (0.0 seconds)
Test Case 'BlockIDGotoPickerIndexTests.testIsGotoBrowseTracksEligibility' started at 2026-11-29 14:22:37.641
Test Case 'BlockIDGotoPickerIndexTests.testIsGotoBrowseTracksEligibility' passed (0.0 seconds)
Test Case 'BlockIDGotoPickerIndexTests.testMissingNoteKeepsNoteMissingEmptyState' started at 2026-11-29 14:22:37.641
Test Case 'BlockIDGotoPickerIndexTests.testMissingNoteKeepsNoteMissingEmptyState' passed (0.0 seconds)
Test Case 'BlockIDGotoPickerIndexTests.testNoMatchYieldsOneNonSelectableInfoRow' started at 2026-11-29 14:22:37.641
Test Case 'BlockIDGotoPickerIndexTests.testNoMatchYieldsOneNonSelectableInfoRow' passed (0.0 seconds)
Test Case 'BlockIDGotoPickerIndexTests.testNonTaskRowUsesAnchorGlyphAndKindLabel' started at 2026-11-29 14:22:37.642
Test Case 'BlockIDGotoPickerIndexTests.testNonTaskRowUsesAnchorGlyphAndKindLabel' passed (0.0 seconds)
Test Case 'BlockIDGotoPickerIndexTests.testOldBobWithoutGotoKeepsTodaysComposer' started at 2026-11-29 14:22:37.642
Test Case 'BlockIDGotoPickerIndexTests.testOldBobWithoutGotoKeepsTodaysComposer' passed (0.0 seconds)
Test Case 'BlockIDGotoPickerIndexTests.testRowsCarryDestinationInsertionAndQuietLine' started at 2026-11-29 14:22:37.642
Test Case 'BlockIDGotoPickerIndexTests.testRowsCarryDestinationInsertionAndQuietLine' passed (0.0 seconds)
Test Suite 'BlockIDGotoPickerIndexTests' passed at 2026-11-29 14:22:37.643
	 Executed 12 tests, with 0 failures (0 unexpected) in 0.105 (0.105) seconds
Test Suite 'BlockIDPickerIndexTests' started at 2026-11-29 14:22:37.643
Test Case 'BlockIDPickerIndexTests.testAvailabilityIsExactCaseSensitiveAndGrammarDriven' started at 2026-11-29 14:22:37.643
Test Case 'BlockIDPickerIndexTests.testAvailabilityIsExactCaseSensitiveAndGrammarDriven' passed (0.0 seconds)
Test Case 'BlockIDPickerIndexTests.testBlockIDTeachingLinesNameTheAtSeal' started at 2026-11-29 14:22:37.643
Test Case 'BlockIDPickerIndexTests.testBlockIDTeachingLinesNameTheAtSeal' passed (0.0 seconds)
Test Case 'BlockIDPickerIndexTests.testFixtureLinkFilteredAddsNewIDRowForUnmatchedValidToken' started at 2026-11-29 14:22:37.643
Test Case 'BlockIDPickerIndexTests.testFixtureLinkFilteredAddsNewIDRowForUnmatchedValidToken' passed (0.002 seconds)
Test Case 'BlockIDPickerIndexTests.testFixtureLinkFullGroupsByNoteHeadings' started at 2026-11-29 14:22:37.645
Test Case 'BlockIDPickerIndexTests.testFixtureLinkFullGroupsByNoteHeadings' passed (0.001 seconds)
Test Case 'BlockIDPickerIndexTests.testLinkCurrentAndPlannedChipsAndMissingPomodoroSummary' started at 2026-11-29 14:22:37.646
Test Case 'BlockIDPickerIndexTests.testLinkCurrentAndPlannedChipsAndMissingPomodoroSummary' passed (0.0 seconds)
Test Case 'BlockIDPickerIndexTests.testLinkEmptyStatesForNoTasksMissingNoteAndNoMatches' started at 2026-11-29 14:22:37.647
Test Case 'BlockIDPickerIndexTests.testLinkEmptyStatesForNoTasksMissingNoteAndNoMatches' passed (0.0 seconds)
Test Case 'BlockIDPickerIndexTests.testLinkExactBlockIDMatchIsPinnedFirst' started at 2026-11-29 14:22:37.647
Test Case 'BlockIDPickerIndexTests.testLinkExactBlockIDMatchIsPinnedFirst' passed (0.101 seconds)
Test Case 'BlockIDPickerIndexTests.testLinkFilteredAvailableTokenAppendsNewIDRow' started at 2026-11-29 14:22:37.748
Test Case 'BlockIDPickerIndexTests.testLinkFilteredAvailableTokenAppendsNewIDRow' passed (0.0 seconds)
Test Case 'BlockIDPickerIndexTests.testLinkFilteredExactCandidateHasNoTrailingRow' started at 2026-11-29 14:22:37.748
Test Case 'BlockIDPickerIndexTests.testLinkFilteredExactCandidateHasNoTrailingRow' passed (0.0 seconds)
Test Case 'BlockIDPickerIndexTests.testLinkFilteredInvalidTokenHasNoTrailingRow' started at 2026-11-29 14:22:37.748
Test Case 'BlockIDPickerIndexTests.testLinkFilteredInvalidTokenHasNoTrailingRow' passed (0.0 seconds)
Test Case 'BlockIDPickerIndexTests.testLinkFilteredRankingCountTextAndFixedBudget' started at 2026-11-29 14:22:37.749
Test Case 'BlockIDPickerIndexTests.testLinkFilteredRankingCountTextAndFixedBudget' passed (0.001 seconds)
Test Case 'BlockIDPickerIndexTests.testLinkFilteredTakenTokenShowsNonSelectableUsedStatus' started at 2026-11-29 14:22:37.749
Test Case 'BlockIDPickerIndexTests.testLinkFilteredTakenTokenShowsNonSelectableUsedStatus' passed (0.0 seconds)
Test Case 'BlockIDPickerIndexTests.testLinkFilteredWithoutFieldHasNoTrailingRow' started at 2026-11-29 14:22:37.750
Test Case 'BlockIDPickerIndexTests.testLinkFilteredWithoutFieldHasNoTrailingRow' passed (0.0 seconds)
Test Case 'BlockIDPickerIndexTests.testLinkGroupedSectionsHeadersCountsAndBudget' started at 2026-11-29 14:22:37.750
Test Case 'BlockIDPickerIndexTests.testLinkGroupedSectionsHeadersCountsAndBudget' passed (0.001 seconds)
Test Case 'BlockIDPickerIndexTests.testLinkMultiTokenANDWithNoMatchesShowsEmptyState' started at 2026-11-29 14:22:37.751
Test Case 'BlockIDPickerIndexTests.testLinkMultiTokenANDWithNoMatchesShowsEmptyState' passed (0.0 seconds)
Test Case 'BlockIDPickerIndexTests.testLinkRowsCarryGlyphDepthChipLocatorDetailAndInsertion' started at 2026-11-29 14:22:37.751
Test Case 'BlockIDPickerIndexTests.testLinkRowsCarryGlyphDepthChipLocatorDetailAndInsertion' passed (0.0 seconds)
Test Case 'BlockIDPickerIndexTests.testNewIDAvailableTypedIDWithFilteredSuggestionsAndInfo' started at 2026-11-29 14:22:37.751
Test Case 'BlockIDPickerIndexTests.testNewIDAvailableTypedIDWithFilteredSuggestionsAndInfo' passed (0.001 seconds)
Test Case 'BlockIDPickerIndexTests.testNewIDEmptyFieldShowsAllSuggestionsWithFixedBudget' started at 2026-11-29 14:22:37.752
Test Case 'BlockIDPickerIndexTests.testNewIDEmptyFieldShowsAllSuggestionsWithFixedBudget' passed (0.0 seconds)
Test Case 'BlockIDPickerIndexTests.testNewIDEmptyStateNamesGrammarCountsAndMissingBody' started at 2026-11-29 14:22:37.752
Test Case 'BlockIDPickerIndexTests.testNewIDEmptyStateNamesGrammarCountsAndMissingBody' passed (0.0 seconds)
Test Case 'BlockIDPickerIndexTests.testNewIDInfoRowsTakeTopFiveAndExcludeExactConflict' started at 2026-11-29 14:22:37.752
Test Case 'BlockIDPickerIndexTests.testNewIDInfoRowsTakeTopFiveAndExcludeExactConflict' passed (0.0 seconds)
Test Case 'BlockIDPickerIndexTests.testNewIDInvalidSeedShowsDescriptionStatus' started at 2026-11-29 14:22:37.753
Test Case 'BlockIDPickerIndexTests.testNewIDInvalidSeedShowsDescriptionStatus' passed (0.0 seconds)
Test Case 'BlockIDPickerIndexTests.testNewIDSuggestionFilteringExcludesEqualAndRequiresMatch' started at 2026-11-29 14:22:37.753
Test Case 'BlockIDPickerIndexTests.testNewIDSuggestionFilteringExcludesEqualAndRequiresMatch' passed (0.001 seconds)
Test Case 'BlockIDPickerIndexTests.testNewIDTakenShowsStatusPlusNextFreeAlternative' started at 2026-11-29 14:22:37.754
Test Case 'BlockIDPickerIndexTests.testNewIDTakenShowsStatusPlusNextFreeAlternative' passed (0.001 seconds)
Test Case 'BlockIDPickerIndexTests.testNotebookDestinationUsesNotebookOutcomeForNewID' started at 2026-11-29 14:22:37.754
Test Case 'BlockIDPickerIndexTests.testNotebookDestinationUsesNotebookOutcomeForNewID' passed (0.0 seconds)
Test Case 'BlockIDPickerIndexTests.testProjectNoteColonMarkerNamesTheChoiceThatFollows' started at 2026-11-29 14:22:37.755
Test Case 'BlockIDPickerIndexTests.testProjectNoteColonMarkerNamesTheChoiceThatFollows' passed (0.0 seconds)
Test Case 'BlockIDPickerIndexTests.testProjectNoteIsUncheckedWithoutInfoRows' started at 2026-11-29 14:22:37.755
Test Case 'BlockIDPickerIndexTests.testProjectNoteIsUncheckedWithoutInfoRows' passed (0.0 seconds)
Test Case 'BlockIDPickerIndexTests.testProjectNoteScopeIsOnlyTheSealedBlockIDPicker' started at 2026-11-29 14:22:37.755
Test Case 'BlockIDPickerIndexTests.testProjectNoteScopeIsOnlyTheSealedBlockIDPicker' passed (0.0 seconds)
Test Case 'BlockIDPickerIndexTests.testProjectTaskCaretScopeNamesPlainTaskOutcome' started at 2026-11-29 14:22:37.755
Test Case 'BlockIDPickerIndexTests.testProjectTaskCaretScopeNamesPlainTaskOutcome' passed (0.0 seconds)
Test Case 'BlockIDPickerIndexTests.testProjectTaskScopeDropsRouteAndNamesLinkedOutcome' started at 2026-11-29 14:22:37.755
Test Case 'BlockIDPickerIndexTests.testProjectTaskScopeDropsRouteAndNamesLinkedOutcome' passed (0.0 seconds)
Test Case 'BlockIDPickerIndexTests.testUnknownIntentNeverShowsTaskLinkCandidates' started at 2026-11-29 14:22:37.756
Test Case 'BlockIDPickerIndexTests.testUnknownIntentNeverShowsTaskLinkCandidates' passed (0.0 seconds)
Test Suite 'BlockIDPickerIndexTests' passed at 2026-11-29 14:22:37.756
	 Executed 30 tests, with 0 failures (0 unexpected) in 0.113 (0.113) seconds
Test Suite 'BlockIDRulesTests' started at 2026-11-29 14:22:37.756
Test Case 'BlockIDRulesTests.testBothBobGrammarsCompile' started at 2026-11-29 14:22:37.756
Test Case 'BlockIDRulesTests.testBothBobGrammarsCompile' passed (0.0 seconds)
Test Case 'BlockIDRulesTests.testCaretGrammarRejectsUnderscore' started at 2026-11-29 14:22:37.756
Test Case 'BlockIDRulesTests.testCaretGrammarRejectsUnderscore' passed (0.0 seconds)
Test Case 'BlockIDRulesTests.testColonGrammarRejectsUnderscore' started at 2026-11-29 14:22:37.756
Test Case 'BlockIDRulesTests.testColonGrammarRejectsUnderscore' passed (0.0 seconds)
Test Case 'BlockIDRulesTests.testIsValidRequiresNonEmptyAllAllowed' started at 2026-11-29 14:22:37.756
Test Case 'BlockIDRulesTests.testIsValidRequiresNonEmptyAllAllowed' passed (0.0 seconds)
Test Case 'BlockIDRulesTests.testMissingOrUnparsablePatternReturnsNil' started at 2026-11-29 14:22:37.757
Test Case 'BlockIDRulesTests.testMissingOrUnparsablePatternReturnsNil' passed (0.0 seconds)
Test Case 'BlockIDRulesTests.testNextFreeVariantFindsFirstFreeSuffix' started at 2026-11-29 14:22:37.757
Test Case 'BlockIDRulesTests.testNextFreeVariantFindsFirstFreeSuffix' passed (0.0 seconds)
Test Case 'BlockIDRulesTests.testNextFreeVariantMembershipIsExactAndCaseSensitive' started at 2026-11-29 14:22:37.757
Test Case 'BlockIDRulesTests.testNextFreeVariantMembershipIsExactAndCaseSensitive' passed (0.0 seconds)
Test Case 'BlockIDRulesTests.testNextFreeVariantReturnsNilWhenDashIsDisallowed' started at 2026-11-29 14:22:37.757
Test Case 'BlockIDRulesTests.testNextFreeVariantReturnsNilWhenDashIsDisallowed' passed (0.0 seconds)
Test Case 'BlockIDRulesTests.testNextFreeVariantReturnsNilWhenEverySuffixIsTaken' started at 2026-11-29 14:22:37.757
Test Case 'BlockIDRulesTests.testNextFreeVariantReturnsNilWhenEverySuffixIsTaken' passed (0.0 seconds)
Test Case 'BlockIDRulesTests.testRulesHonorWhateverRegexBobSends' started at 2026-11-29 14:22:37.757
Test Case 'BlockIDRulesTests.testRulesHonorWhateverRegexBobSends' passed (0.0 seconds)
Test Case 'BlockIDRulesTests.testTypeThroughReturnsNilWithoutForwardAllowedPrefixExtension' started at 2026-11-29 14:22:37.758
Test Case 'BlockIDRulesTests.testTypeThroughReturnsNilWithoutForwardAllowedPrefixExtension' passed (0.0 seconds)
Test Case 'BlockIDRulesTests.testTypeThroughSplitFromEmptyOldCommitsBeforeFirstDisallowedCharacter' started at 2026-11-29 14:22:37.758
Test Case 'BlockIDRulesTests.testTypeThroughSplitFromEmptyOldCommitsBeforeFirstDisallowedCharacter' passed (0.1 seconds)
Test Case 'BlockIDRulesTests.testTypeThroughSplitKeepsRemainderAfterFirstDisallowedCharacter' started at 2026-11-29 14:22:37.858
Test Case 'BlockIDRulesTests.testTypeThroughSplitKeepsRemainderAfterFirstDisallowedCharacter' passed (0.1 seconds)
Test Case 'BlockIDRulesTests.testTypeThroughSplitsOnSpaceHashEqualsAndPlus' started at 2026-11-29 14:22:37.959
Test Case 'BlockIDRulesTests.testTypeThroughSplitsOnSpaceHashEqualsAndPlus' passed (0.0 seconds)
Test Suite 'BlockIDRulesTests' passed at 2026-11-29 14:22:37.959
	 Executed 14 tests, with 0 failures (0 unexpected) in 0.203 (0.203) seconds
Test Suite 'BobEnvironmentTests' started at 2026-11-29 14:22:37.959
Test Case 'BobEnvironmentTests.testBuildsMinimalGuiSafeEnvironment' started at 2026-11-29 14:22:37.959
Test Case 'BobEnvironmentTests.testBuildsMinimalGuiSafeEnvironment' passed (0.0 seconds)
Test Case 'BobEnvironmentTests.testPathSeesLocalBinBeforeCargoBin' started at 2026-11-29 14:22:37.959
Test Case 'BobEnvironmentTests.testPathSeesLocalBinBeforeCargoBin' passed (0.0 seconds)
Test Case 'BobEnvironmentTests.testPreservesTheBobConfigAndTemplateShelfOverridesBobReads' started at 2026-11-29 14:22:37.959
Test Case 'BobEnvironmentTests.testPreservesTheBobConfigAndTemplateShelfOverridesBobReads' passed (0.0 seconds)
Test Suite 'BobEnvironmentTests' passed at 2026-11-29 14:22:37.959
	 Executed 3 tests, with 0 failures (0 unexpected) in 0.0 (0.0) seconds
Test Suite 'BobExecutableResolverTests' started at 2026-11-29 14:22:37.959
Test Case 'BobExecutableResolverTests.testFallsBackThroughGuiSafeCandidates' started at 2026-11-29 14:22:37.959
Test Case 'BobExecutableResolverTests.testFallsBackThroughGuiSafeCandidates' passed (0.001 seconds)
Test Case 'BobExecutableResolverTests.testRejectsRelativeOverride' started at 2026-11-29 14:22:37.960
Test Case 'BobExecutableResolverTests.testRejectsRelativeOverride' passed (0.0 seconds)
Test Case 'BobExecutableResolverTests.testUsesExecutableOverrideBeforeCandidates' started at 2026-11-29 14:22:37.960
Test Case 'BobExecutableResolverTests.testUsesExecutableOverrideBeforeCandidates' passed (0.0 seconds)
Test Suite 'BobExecutableResolverTests' passed at 2026-11-29 14:22:37.960
	 Executed 3 tests, with 0 failures (0 unexpected) in 0.001 (0.001) seconds
Test Suite 'BobMacCaptureLaunchContextTests' started at 2026-11-29 14:22:37.960
Test Case 'BobMacCaptureLaunchContextTests.testInstallRestartArgumentIsRecognizedExactly' started at 2026-11-29 14:22:37.960
Test Case 'BobMacCaptureLaunchContextTests.testInstallRestartArgumentIsRecognizedExactly' passed (0.0 seconds)
Test Case 'BobMacCaptureLaunchContextTests.testUnrelatedPrefixSuffixEmptyAndOrdinaryArgumentsDoNotOptIn' started at 2026-11-29 14:22:37.961
Test Case 'BobMacCaptureLaunchContextTests.testUnrelatedPrefixSuffixEmptyAndOrdinaryArgumentsDoNotOptIn' passed (0.0 seconds)
Test Suite 'BobMacCaptureLaunchContextTests' passed at 2026-11-29 14:22:37.961
	 Executed 2 tests, with 0 failures (0 unexpected) in 0.0 (0.0) seconds
Test Suite 'BobProcessClientTests' started at 2026-11-29 14:22:37.961
Test Case 'BobProcessClientTests.testAssignCaptureTaskIDDecodesJSONFailureOnNonZeroExit' started at 2026-11-29 14:22:37.961
Test Case 'BobProcessClientTests.testAssignCaptureTaskIDDecodesJSONFailureOnNonZeroExit' passed (0.008 seconds)
Test Case 'BobProcessClientTests.testAssignCaptureTaskIDRunsDedicatedCommandAndDecodesSuccess' started at 2026-11-29 14:22:37.968
Test Case 'BobProcessClientTests.testAssignCaptureTaskIDRunsDedicatedCommandAndDecodesSuccess' passed (0.016 seconds)
Test Case 'BobProcessClientTests.testAssignDependencyTaskIDUsesNotePathAndDecodesReplacement' started at 2026-11-29 14:22:37.985
Test Case 'BobProcessClientTests.testAssignDependencyTaskIDUsesNotePathAndDecodesReplacement' passed (0.115 seconds)
Test Case 'BobProcessClientTests.testAssignPomodoroNameDecodesJSONFailureOnNonZeroExit' started at 2026-11-29 14:22:38.100
Test Case 'BobProcessClientTests.testAssignPomodoroNameDecodesJSONFailureOnNonZeroExit' passed (0.005 seconds)
Test Case 'BobProcessClientTests.testAssignPomodoroNameDecodesThemeNotConfiguredWarnings' started at 2026-11-29 14:22:38.105
Test Case 'BobProcessClientTests.testAssignPomodoroNameDecodesThemeNotConfiguredWarnings' passed (0.005 seconds)
Test Case 'BobProcessClientTests.testAssignPomodoroNameRunsDedicatedCommandAndDecodesSuccess' started at 2026-11-29 14:22:38.110
Test Case 'BobProcessClientTests.testAssignPomodoroNameRunsDedicatedCommandAndDecodesSuccess' passed (0.017 seconds)
Test Case 'BobProcessClientTests.testCancellationTerminatesProcess' started at 2026-11-29 14:22:38.127
Test Case 'BobProcessClientTests.testCancellationTerminatesProcess' passed (5.005 seconds)
Test Case 'BobProcessClientTests.testCaptureAddsExpectedPastWindowsOnlyWhenProvided' started at 2026-11-29 14:22:43.132
Test Case 'BobProcessClientTests.testCaptureAddsExpectedPastWindowsOnlyWhenProvided' passed (0.118 seconds)
Test Case 'BobProcessClientTests.testCaptureAgendaFailureThrowsProcessFailed' started at 2026-11-29 14:22:43.250
Test Case 'BobProcessClientTests.testCaptureAgendaFailureThrowsProcessFailed' passed (0.009 seconds)
Test Case 'BobProcessClientTests.testCaptureAgendaIdenticalBytesReturnsUnchanged' started at 2026-11-29 14:22:43.259
Test Case 'BobProcessClientTests.testCaptureAgendaIdenticalBytesReturnsUnchanged' passed (0.049 seconds)
Test Case 'BobProcessClientTests.testCaptureAgendaRecordsArgvAndDecodesSnapshot' started at 2026-11-29 14:22:43.308
Test Case 'BobProcessClientTests.testCaptureAgendaRecordsArgvAndDecodesSnapshot' passed (0.015 seconds)
Test Case 'BobProcessClientTests.testCaptureAgendaSchemaMismatchThrows' started at 2026-11-29 14:22:43.323
Test Case 'BobProcessClientTests.testCaptureAgendaSchemaMismatchThrows' passed (0.004 seconds)
Test Case 'BobProcessClientTests.testCaptureAgendaUnsupportedOptionMapsOldBob' started at 2026-11-29 14:22:43.328
Test Case 'BobProcessClientTests.testCaptureAgendaUnsupportedOptionMapsOldBob' passed (0.11 seconds)
Test Case 'BobProcessClientTests.testCaptureAgendaWithoutTasksFlagServesLegacyPayload' started at 2026-11-29 14:22:43.438
Test Case 'BobProcessClientTests.testCaptureAgendaWithoutTasksFlagServesLegacyPayload' passed (0.114 seconds)
Test Case 'BobProcessClientTests.testCaptureCompleteAllTasksDecodesLaterBatchItemAsOneArgvElement' started at 2026-11-29 14:22:43.551
Test Case 'BobProcessClientTests.testCaptureCompleteAllTasksDecodesLaterBatchItemAsOneArgvElement' passed (0.018 seconds)
Test Case 'BobProcessClientTests.testCaptureCompleteArchivedNotesUnsupportedOptionMapsOldBob' started at 2026-11-29 14:22:43.570
Test Case 'BobProcessClientTests.testCaptureCompleteArchivedNotesUnsupportedOptionMapsOldBob' passed (0.006 seconds)
Test Case 'BobProcessClientTests.testCaptureCompleteClosedTasksUnsupportedOptionMapsOldBob' started at 2026-11-29 14:22:43.576
Test Case 'BobProcessClientTests.testCaptureCompleteClosedTasksUnsupportedOptionMapsOldBob' passed (0.035 seconds)
Test Case 'BobProcessClientTests.testCaptureCompleteDecodesDependencyContext' started at 2026-11-29 14:22:43.611
Test Case 'BobProcessClientTests.testCaptureCompleteDecodesDependencyContext' passed (0.127 seconds)
Test Case 'BobProcessClientTests.testCaptureCompleteDecodesVaultAndScopedParentTaskPickers' started at 2026-11-29 14:22:43.738
Test Case 'BobProcessClientTests.testCaptureCompleteDecodesVaultAndScopedParentTaskPickers' passed (0.08 seconds)
Test Case 'BobProcessClientTests.testCaptureCompleteDecodesVaultSizedTaskLinkResponse' started at 2026-11-29 14:22:43.818
Test Case 'BobProcessClientTests.testCaptureCompleteDecodesVaultSizedTaskLinkResponse' passed (0.05 seconds)
Test Case 'BobProcessClientTests.testCaptureCompleteKeepsNameReplacementBeforeStartSuffix' started at 2026-11-29 14:22:43.868
Test Case 'BobProcessClientTests.testCaptureCompleteKeepsNameReplacementBeforeStartSuffix' passed (0.126 seconds)
Test Case 'BobProcessClientTests.testCaptureCompleteLinksOnlyLeavesGrammarLiteral' started at 2026-11-29 14:22:43.994
Test Case 'BobProcessClientTests.testCaptureCompleteLinksOnlyLeavesGrammarLiteral' passed (0.01 seconds)
Test Case 'BobProcessClientTests.testCaptureCompleteLinksOnlySameNoteNeedsSourceNote' started at 2026-11-29 14:22:44.004
Test Case 'BobProcessClientTests.testCaptureCompleteLinksOnlySameNoteNeedsSourceNote' passed (0.01 seconds)
Test Case 'BobProcessClientTests.testCaptureCompleteLinksOnlySendsFlagsAndDecodesNoteField' started at 2026-11-29 14:22:44.014
Test Case 'BobProcessClientTests.testCaptureCompleteLinksOnlySendsFlagsAndDecodesNoteField' passed (0.017 seconds)
Test Case 'BobProcessClientTests.testCaptureCompleteLinksOnlySendsSourceNote' started at 2026-11-29 14:22:44.031
Test Case 'BobProcessClientTests.testCaptureCompleteLinksOnlySendsSourceNote' passed (0.015 seconds)
Test Case 'BobProcessClientTests.testCaptureCompleteLinksOnlyUnsupportedOptionMapsOldBob' started at 2026-11-29 14:22:44.046
Test Case 'BobProcessClientTests.testCaptureCompleteLinksOnlyUnsupportedOptionMapsOldBob' passed (0.01 seconds)
Test Case 'BobProcessClientTests.testCaptureCompleteOffersNoCandidatesForAdjustment' started at 2026-11-29 14:22:44.056
Test Case 'BobProcessClientTests.testCaptureCompleteOffersNoCandidatesForAdjustment' passed (0.011 seconds)
Test Case 'BobProcessClientTests.testCaptureCompleteOffersNoCandidatesForShift' started at 2026-11-29 14:22:44.067
Test Case 'BobProcessClientTests.testCaptureCompleteOffersNoCandidatesForShift' passed (0.014 seconds)
Test Case 'BobProcessClientTests.testCaptureCompleteOffersNoCandidatesForStart' started at 2026-11-29 14:22:44.082
Test Case 'BobProcessClientTests.testCaptureCompleteOffersNoCandidatesForStart' passed (0.034 seconds)
Test Case 'BobProcessClientTests.testCaptureCompleteOffersTasksOnPlusSideAndBlockIDOnAuthoredCaretId' started at 2026-11-29 14:22:44.115
Test Case 'BobProcessClientTests.testCaptureCompleteOffersTasksOnPlusSideAndBlockIDOnAuthoredCaretId' passed (0.14 seconds)
Test Case 'BobProcessClientTests.testCaptureCompleteOptionallyIncludesArchivedNotes' started at 2026-11-29 14:22:44.256
Test Case 'BobProcessClientTests.testCaptureCompleteOptionallyIncludesArchivedNotes' passed (0.038 seconds)
Test Case 'BobProcessClientTests.testCaptureCompleteOptionallyIncludesClosedTasks' started at 2026-11-29 14:22:44.294
Test Case 'BobProcessClientTests.testCaptureCompleteOptionallyIncludesClosedTasks' passed (0.017 seconds)
Test Case 'BobProcessClientTests.testCaptureCompletePomodoroNameContextDecodesNamedAndNameableRows' started at 2026-11-29 14:22:44.311
Test Case 'BobProcessClientTests.testCaptureCompletePomodoroNameContextDecodesNamedAndNameableRows' passed (0.012 seconds)
Test Case 'BobProcessClientTests.testCaptureCompleteRunsBatchDraftAsOneArgvElement' started at 2026-11-29 14:22:44.323
Test Case 'BobProcessClientTests.testCaptureCompleteRunsBatchDraftAsOneArgvElement' passed (0.016 seconds)
Test Case 'BobProcessClientTests.testCaptureCompleteRunsCursorAwareEndpoint' started at 2026-11-29 14:22:44.338
Test Case 'BobProcessClientTests.testCaptureCompleteRunsCursorAwareEndpoint' passed (0.015 seconds)
Test Case 'BobProcessClientTests.testCaptureCompleteStartNameChainDraftScopesToToken' started at 2026-11-29 14:22:44.353
Test Case 'BobProcessClientTests.testCaptureCompleteStartNameChainDraftScopesToToken' passed (0.012 seconds)
Test Case 'BobProcessClientTests.testCaptureCompleteStartNameContextDecodesRowsAndNextUp' started at 2026-11-29 14:22:44.365
Test Case 'BobProcessClientTests.testCaptureCompleteStartNameContextDecodesRowsAndNextUp' passed (0.013 seconds)
Test Case 'BobProcessClientTests.testCaptureCompleteStartNameRunningVariantTrailsRunningRow' started at 2026-11-29 14:22:44.378
Test Case 'BobProcessClientTests.testCaptureCompleteStartNameRunningVariantTrailsRunningRow' passed (0.012 seconds)
Test Case 'BobProcessClientTests.testCaptureCompleteTaskBlockIDMarkerCompletesRouteAndAuthoredID' started at 2026-11-29 14:22:44.390
Test Case 'BobProcessClientTests.testCaptureCompleteTaskBlockIDMarkerCompletesRouteAndAuthoredID' passed (0.072 seconds)
Test Case 'BobProcessClientTests.testCaptureCompleteTaskLinksNeedsLinksOnly' started at 2026-11-29 14:22:44.462
Test Case 'BobProcessClientTests.testCaptureCompleteTaskLinksNeedsLinksOnly' passed (0.016 seconds)
Test Case 'BobProcessClientTests.testCaptureCompleteTaskLinksSendsFlagAndDecodesTaskRows' started at 2026-11-29 14:22:44.478
Test Case 'BobProcessClientTests.testCaptureCompleteTaskLinksSendsFlagAndDecodesTaskRows' passed (0.015 seconds)
Test Case 'BobProcessClientTests.testCaptureCompleteTaskLinksUnsupportedOptionMapsOldBobAndKeepsLinks' started at 2026-11-29 14:22:44.493
Test Case 'BobProcessClientTests.testCaptureCompleteTaskLinksUnsupportedOptionMapsOldBobAndKeepsLinks' passed (0.022 seconds)
Test Case 'BobProcessClientTests.testCaptureEmptyStdoutWithNonZeroExitThrowsProcessFailed' started at 2026-11-29 14:22:44.515
Test Case 'BobProcessClientTests.testCaptureEmptyStdoutWithNonZeroExitThrowsProcessFailed' passed (0.004 seconds)
Test Case 'BobProcessClientTests.testCaptureFailureDecodesActionableErrorDespiteNonZeroExit' started at 2026-11-29 14:22:44.519
Test Case 'BobProcessClientTests.testCaptureFailureDecodesActionableErrorDespiteNonZeroExit' passed (0.004 seconds)
Test Case 'BobProcessClientTests.testCaptureMalformedJSONWithZeroExitProducesMalformedJSONError' started at 2026-11-29 14:22:44.523
Test Case 'BobProcessClientTests.testCaptureMalformedJSONWithZeroExitProducesMalformedJSONError' passed (0.005 seconds)
Test Case 'BobProcessClientTests.testCaptureParseAliasLaneDraftsAdvertiseCompletionNeeds' started at 2026-11-29 14:22:44.528
Test Case 'BobProcessClientTests.testCaptureParseAliasLaneDraftsAdvertiseCompletionNeeds' passed (0.128 seconds)
Test Case 'BobProcessClientTests.testCaptureParseDecodesPlusSubBulletAndCaretIdOnlyMarkers' started at 2026-11-29 14:22:44.657
Test Case 'BobProcessClientTests.testCaptureParseDecodesPlusSubBulletAndCaretIdOnlyMarkers' passed (0.023 seconds)
Test Case 'BobProcessClientTests.testCaptureParseDecodesPomodoroAdjustSpec' started at 2026-11-29 14:22:44.680
Test Case 'BobProcessClientTests.testCaptureParseDecodesPomodoroAdjustSpec' passed (0.012 seconds)
Test Case 'BobProcessClientTests.testCaptureParseDecodesPomodoroShiftSpec' started at 2026-11-29 14:22:44.692
Test Case 'BobProcessClientTests.testCaptureParseDecodesPomodoroShiftSpec' passed (0.029 seconds)
Test Case 'BobProcessClientTests.testCaptureParseDecodesPomodoroStartSuffix' started at 2026-11-29 14:22:44.721
Test Case 'BobProcessClientTests.testCaptureParseDecodesPomodoroStartSuffix' passed (0.011 seconds)
Test Case 'BobProcessClientTests.testCaptureParseDecodesTaskBlockIDMarker' started at 2026-11-29 14:22:44.732
Test Case 'BobProcessClientTests.testCaptureParseDecodesTaskBlockIDMarker' passed (0.011 seconds)
Test Case 'BobProcessClientTests.testCaptureParseDecodesWholeItemStart' started at 2026-11-29 14:22:44.743
Test Case 'BobProcessClientTests.testCaptureParseDecodesWholeItemStart' passed (0.091 seconds)
Test Case 'BobProcessClientTests.testCaptureParseLonePlusStaysAdjustmentAndProseNeedsParent' started at 2026-11-29 14:22:44.834
Test Case 'BobProcessClientTests.testCaptureParseLonePlusStaysAdjustmentAndProseNeedsParent' passed (0.105 seconds)
Test Case 'BobProcessClientTests.testCaptureParseRunsBatchDraftAsOneArgvElementAndDecodesItems' started at 2026-11-29 14:22:44.939
Test Case 'BobProcessClientTests.testCaptureParseRunsBatchDraftAsOneArgvElementAndDecodesItems' passed (0.016 seconds)
Test Case 'BobProcessClientTests.testCaptureParseRunsDirectArgvAndDecodesJSON' started at 2026-11-29 14:22:44.955
Test Case 'BobProcessClientTests.testCaptureParseRunsDirectArgvAndDecodesJSON' passed (0.014 seconds)
Test Case 'BobProcessClientTests.testCaptureParseRunsMultilineDraftAsOneArgvElementAndDecodesSubBullets' started at 2026-11-29 14:22:44.969
Test Case 'BobProcessClientTests.testCaptureParseRunsMultilineDraftAsOneArgvElementAndDecodesSubBullets' passed (0.014 seconds)
Test Case 'BobProcessClientTests.testCaptureParseSurfacesInvalidAdjustMagnitudeAsDiagnostic' started at 2026-11-29 14:22:44.984
Test Case 'BobProcessClientTests.testCaptureParseSurfacesInvalidAdjustMagnitudeAsDiagnostic' passed (0.012 seconds)
Test Case 'BobProcessClientTests.testCaptureParseSurfacesInvalidStartSuffixAsDiagnostic' started at 2026-11-29 14:22:44.996
Test Case 'BobProcessClientTests.testCaptureParseSurfacesInvalidStartSuffixAsDiagnostic' passed (0.017 seconds)
Test Case 'BobProcessClientTests.testCapturePomodorosIncludeCompletedRecordsAllFlag' started at 2026-11-29 14:22:45.013
Test Case 'BobProcessClientTests.testCapturePomodorosIncludeCompletedRecordsAllFlag' passed (0.118 seconds)
Test Case 'BobProcessClientTests.testCapturePomodorosRecordsArgvWithoutAllByDefault' started at 2026-11-29 14:22:45.131
Test Case 'BobProcessClientTests.testCapturePomodorosRecordsArgvWithoutAllByDefault' passed (0.015 seconds)
Test Case 'BobProcessClientTests.testCapturePreviewDecodesBatchCapturesFromOneProcess' started at 2026-11-29 14:22:45.146
Test Case 'BobProcessClientTests.testCapturePreviewDecodesBatchCapturesFromOneProcess' passed (0.017 seconds)
Test Case 'BobProcessClientTests.testCapturePreviewRunsDryRunWithoutSuppressingClipboard' started at 2026-11-29 14:22:45.163
Test Case 'BobProcessClientTests.testCapturePreviewRunsDryRunWithoutSuppressingClipboard' passed (0.019 seconds)
Test Case 'BobProcessClientTests.testCaptureRelatedUnsupportedCommandIsRememberedForThisBobIdentity' started at 2026-11-29 14:22:45.182
Test Case 'BobProcessClientTests.testCaptureRelatedUnsupportedCommandIsRememberedForThisBobIdentity' passed (0.015 seconds)
Test Case 'BobProcessClientTests.testCaptureRelatedUsesItsOwnJSONCommandAndDraftArgument' started at 2026-11-29 14:22:45.197
Test Case 'BobProcessClientTests.testCaptureRelatedUsesItsOwnJSONCommandAndDraftArgument' passed (0.017 seconds)
Test Case 'BobProcessClientTests.testCaptureRewriteDecodesSeparatorToggleFixture' started at 2026-11-29 14:22:45.214
Test Case 'BobProcessClientTests.testCaptureRewriteDecodesSeparatorToggleFixture' passed (0.012 seconds)
Test Case 'BobProcessClientTests.testCaptureRewriteRejectsWrongSchemaVersion' started at 2026-11-29 14:22:45.226
Test Case 'BobProcessClientTests.testCaptureRewriteRejectsWrongSchemaVersion' passed (0.004 seconds)
Test Case 'BobProcessClientTests.testCaptureRewriteRunsCursorAwareEndpoint' started at 2026-11-29 14:22:45.231
Test Case 'BobProcessClientTests.testCaptureRewriteRunsCursorAwareEndpoint' passed (0.015 seconds)
Test Case 'BobProcessClientTests.testCaptureSubmitDecodesAuthoredIdOnlyAndSubBulletModes' started at 2026-11-29 14:22:45.245
Test Case 'BobProcessClientTests.testCaptureSubmitDecodesAuthoredIdOnlyAndSubBulletModes' passed (0.03 seconds)
Test Case 'BobProcessClientTests.testCaptureSubmitDecodesBatchCapturesFromOneProcess' started at 2026-11-29 14:22:45.276
Test Case 'BobProcessClientTests.testCaptureSubmitDecodesBatchCapturesFromOneProcess' passed (0.015 seconds)
Test Case 'BobProcessClientTests.testCaptureSubmitDecodesOrdinaryTaskWithBlockID' started at 2026-11-29 14:22:45.291
Test Case 'BobProcessClientTests.testCaptureSubmitDecodesOrdinaryTaskWithBlockID' passed (0.012 seconds)
Test Case 'BobProcessClientTests.testCaptureSubmitDecodesRenderedSubBulletsForMultilineDraft' started at 2026-11-29 14:22:45.303
Test Case 'BobProcessClientTests.testCaptureSubmitDecodesRenderedSubBulletsForMultilineDraft' passed (0.012 seconds)
Test Case 'BobProcessClientTests.testCaptureSubmitDecodesSingleClipPayloadAsSuccess' started at 2026-11-29 14:22:45.315
Test Case 'BobProcessClientTests.testCaptureSubmitDecodesSingleClipPayloadAsSuccess' passed (0.006 seconds)
Test Case 'BobProcessClientTests.testCaptureSubmitDecodesSuccessResponse' started at 2026-11-29 14:22:45.320
Test Case 'BobProcessClientTests.testCaptureSubmitDecodesSuccessResponse' passed (0.017 seconds)
Test Case 'BobProcessClientTests.testCloseAliasProbeDoesNotCancelAnEditorRewrite' started at 2026-11-29 14:22:45.337
Test Case 'BobProcessClientTests.testCloseAliasProbeDoesNotCancelAnEditorRewrite' passed (0.049 seconds)
Test Case 'BobProcessClientTests.testDecodeReportEmptyStdoutWithExitTwoThrowsProcessFailed' started at 2026-11-29 14:22:45.386
Test Case 'BobProcessClientTests.testDecodeReportEmptyStdoutWithExitTwoThrowsProcessFailed' passed (0.004 seconds)
Test Case 'BobProcessClientTests.testDecodeReportEmptyStdoutWithZeroExitThrowsEmptyStdout' started at 2026-11-29 14:22:45.391
Test Case 'BobProcessClientTests.testDecodeReportEmptyStdoutWithZeroExitThrowsEmptyStdout' passed (0.104 seconds)
Test Case 'BobProcessClientTests.testDecodeReportGarbageWithZeroExitThrowsMalformedJSON' started at 2026-11-29 14:22:45.495
Test Case 'BobProcessClientTests.testDecodeReportGarbageWithZeroExitThrowsMalformedJSON' passed (0.005 seconds)
Test Case 'BobProcessClientTests.testDecodeReportNonJSONWithNonZeroExitThrowsProcessFailed' started at 2026-11-29 14:22:45.500
Test Case 'BobProcessClientTests.testDecodeReportNonJSONWithNonZeroExitThrowsProcessFailed' passed (0.005 seconds)
Test Case 'BobProcessClientTests.testDecodeReportReturnsReportOnNonZeroExit' started at 2026-11-29 14:22:45.505
Test Case 'BobProcessClientTests.testDecodeReportReturnsReportOnNonZeroExit' passed (0.005 seconds)
Test Case 'BobProcessClientTests.testDecodeReportReturnsValueOnExitZero' started at 2026-11-29 14:22:45.510
Test Case 'BobProcessClientTests.testDecodeReportReturnsValueOnExitZero' passed (0.006 seconds)
Test Case 'BobProcessClientTests.testDecodeReportSchemaMismatchThrows' started at 2026-11-29 14:22:45.516
Test Case 'BobProcessClientTests.testDecodeReportSchemaMismatchThrows' passed (0.005 seconds)
Test Case 'BobProcessClientTests.testDecodeReportTimeoutPropagates' started at 2026-11-29 14:22:45.521
Test Case 'BobProcessClientTests.testDecodeReportTimeoutPropagates' passed (0.4 seconds)
Test Case 'BobProcessClientTests.testLivePreviewDecodesBareShiftDefaultingToOneUnit' started at 2026-11-29 14:22:45.922
Test Case 'BobProcessClientTests.testLivePreviewDecodesBareShiftDefaultingToOneUnit' passed (0.039 seconds)
Test Case 'BobProcessClientTests.testLivePreviewDecodesBatchCapturesFromOneProcess' started at 2026-11-29 14:22:45.960
Test Case 'BobProcessClientTests.testLivePreviewDecodesBatchCapturesFromOneProcess' passed (0.019 seconds)
Test Case 'BobProcessClientTests.testLivePreviewDecodesCountedRestartOverride' started at 2026-11-29 14:22:45.979
Test Case 'BobProcessClientTests.testLivePreviewDecodesCountedRestartOverride' passed (0.016 seconds)
Test Case 'BobProcessClientTests.testLivePreviewDecodesMixedDraftAdjustBatchFromOneProcess' started at 2026-11-29 14:22:45.996
Test Case 'BobProcessClientTests.testLivePreviewDecodesMixedDraftAdjustBatchFromOneProcess' passed (0.017 seconds)
Test Case 'BobProcessClientTests.testLivePreviewDecodesMixedDraftShiftBatchFromOneProcess' started at 2026-11-29 14:22:46.013
Test Case 'BobProcessClientTests.testLivePreviewDecodesMixedDraftShiftBatchFromOneProcess' passed (0.018 seconds)
Test Case 'BobProcessClientTests.testLivePreviewDecodesPomodoroAdjustFromDryRunJSON' started at 2026-11-29 14:22:46.031
Test Case 'BobProcessClientTests.testLivePreviewDecodesPomodoroAdjustFromDryRunJSON' passed (0.017 seconds)
Test Case 'BobProcessClientTests.testLivePreviewDecodesPomodoroShiftFromDryRunJSON' started at 2026-11-29 14:22:46.048
Test Case 'BobProcessClientTests.testLivePreviewDecodesPomodoroShiftFromDryRunJSON' passed (0.017 seconds)
Test Case 'BobProcessClientTests.testLivePreviewDecodesPomodoroStartFromDryRunJSON' started at 2026-11-29 14:22:46.064
Test Case 'BobProcessClientTests.testLivePreviewDecodesPomodoroStartFromDryRunJSON' passed (0.015 seconds)
Test Case 'BobProcessClientTests.testLivePreviewDecodesRenderedSubBulletsForMultilineDraft' started at 2026-11-29 14:22:46.080
Test Case 'BobProcessClientTests.testLivePreviewDecodesRenderedSubBulletsForMultilineDraft' passed (0.012 seconds)
Test Case 'BobProcessClientTests.testLivePreviewDecodesStartSwitchBatchFromOneProcess' started at 2026-11-29 14:22:46.092
Test Case 'BobProcessClientTests.testLivePreviewDecodesStartSwitchBatchFromOneProcess' passed (0.015 seconds)
Test Case 'BobProcessClientTests.testLivePreviewDecodesTimedStartWithOffsetUnits' started at 2026-11-29 14:22:46.107
Test Case 'BobProcessClientTests.testLivePreviewDecodesTimedStartWithOffsetUnits' passed (0.012 seconds)
Test Case 'BobProcessClientTests.testLivePreviewDecodesWholeItemStartFromDryRunJSON' started at 2026-11-29 14:22:46.120
Test Case 'BobProcessClientTests.testLivePreviewDecodesWholeItemStartFromDryRunJSON' passed (0.017 seconds)
Test Case 'BobProcessClientTests.testLivePreviewDefaultsToNoClipAndPrioritySeed' started at 2026-11-29 14:22:46.137
Test Case 'BobProcessClientTests.testLivePreviewDefaultsToNoClipAndPrioritySeed' passed (0.016 seconds)
Test Case 'BobProcessClientTests.testLivePreviewOmitsNoClipOnlyWithClipEvidence' started at 2026-11-29 14:22:46.153
Test Case 'BobProcessClientTests.testLivePreviewOmitsNoClipOnlyWithClipEvidence' passed (0.131 seconds)
Test Case 'BobProcessClientTests.testLivePreviewSurfacesInvalidAdjustMagnitudeAsActionableFailure' started at 2026-11-29 14:22:46.284
Test Case 'BobProcessClientTests.testLivePreviewSurfacesInvalidAdjustMagnitudeAsActionableFailure' passed (0.114 seconds)
Test Case 'BobProcessClientTests.testLivePreviewSurfacesInvalidShiftMagnitudeAsActionableFailure' started at 2026-11-29 14:22:46.398
Test Case 'BobProcessClientTests.testLivePreviewSurfacesInvalidShiftMagnitudeAsActionableFailure' passed (0.013 seconds)
Test Case 'BobProcessClientTests.testLivePreviewSurfacesStartConflictAsActionableFailure' started at 2026-11-29 14:22:46.410
Test Case 'BobProcessClientTests.testLivePreviewSurfacesStartConflictAsActionableFailure' passed (0.012 seconds)
Test Case 'BobProcessClientTests.testMalformedJSONProducesActionableErrorWithoutInputText' started at 2026-11-29 14:22:46.423
Test Case 'BobProcessClientTests.testMalformedJSONProducesActionableErrorWithoutInputText' passed (0.005 seconds)
Test Case 'BobProcessClientTests.testNamedStartWhileRunningSwapsInDestination' started at 2026-11-29 14:22:46.427
Test Case 'BobProcessClientTests.testNamedStartWhileRunningSwapsInDestination' passed (0.015 seconds)
Test Case 'BobProcessClientTests.testNewCaptureRelatedCallCancelsThePreviousRelatedLaneProcess' started at 2026-11-29 14:22:46.443
Test Case 'BobProcessClientTests.testNewCaptureRelatedCallCancelsThePreviousRelatedLaneProcess' passed (0.437 seconds)
Test Case 'BobProcessClientTests.testPercentListenReferencePassesUnchangedToNoClipPreview' started at 2026-11-29 14:22:46.880
Test Case 'BobProcessClientTests.testPercentListenReferencePassesUnchangedToNoClipPreview' passed (0.025 seconds)
Test Case 'BobProcessClientTests.testPercentListenReferenceWithFileUnderRouteSubmitsAsOneDraft' started at 2026-11-29 14:22:46.906
Test Case 'BobProcessClientTests.testPercentListenReferenceWithFileUnderRouteSubmitsAsOneDraft' passed (0.02 seconds)
Test Case 'BobProcessClientTests.testPomodoroThemesDecodesConfiguredThemesCatalog' started at 2026-11-29 14:22:46.926
Test Case 'BobProcessClientTests.testPomodoroThemesDecodesConfiguredThemesCatalog' passed (0.004 seconds)
Test Case 'BobProcessClientTests.testPomodoroThemesUsesBobQueryAndDecodesRecentHueMetadata' started at 2026-11-29 14:22:46.931
Test Case 'BobProcessClientTests.testPomodoroThemesUsesBobQueryAndDecodesRecentHueMetadata' passed (0.009 seconds)
Test Case 'BobProcessClientTests.testRefreshDefaultsToTheSystemClockWhenNoTimeIsInjected' started at 2026-11-29 14:22:46.940
Test Case 'BobProcessClientTests.testRefreshDefaultsToTheSystemClockWhenNoTimeIsInjected' passed (0.012 seconds)
Test Case 'BobProcessClientTests.testRefreshKeepsLastGoodTargetCacheOnFailure' started at 2026-11-29 14:22:46.952
Test Case 'BobProcessClientTests.testRefreshKeepsLastGoodTargetCacheOnFailure' passed (0.015 seconds)
Test Case 'BobProcessClientTests.testRefreshUsesInjectedClockAndPreservesItAcrossFailure' started at 2026-11-29 14:22:46.967
Test Case 'BobProcessClientTests.testRefreshUsesInjectedClockAndPreservesItAcrossFailure' passed (0.015 seconds)
Test Case 'BobProcessClientTests.testRepeatedTimeoutRacesResumeTheContinuationExactlyOnce' started at 2026-11-29 14:22:46.982
Test Case 'BobProcessClientTests.testRepeatedTimeoutRacesResumeTheContinuationExactlyOnce' passed (0.502 seconds)
Test Case 'BobProcessClientTests.testRunCompletesNormallyWhenFasterThanTheTimeout' started at 2026-11-29 14:22:47.484
Test Case 'BobProcessClientTests.testRunCompletesNormallyWhenFasterThanTheTimeout' passed (0.016 seconds)
Test Case 'BobProcessClientTests.testRunDrainsLargeStdoutAndStderrWithoutDeadlock' started at 2026-11-29 14:22:47.500
Test Case 'BobProcessClientTests.testRunDrainsLargeStdoutAndStderrWithoutDeadlock' passed (0.014 seconds)
Test Case 'BobProcessClientTests.testRunTerminatesAndThrowsTimedOutWhenProcessOutlivesTheTimeout' started at 2026-11-29 14:22:47.514
Test Case 'BobProcessClientTests.testRunTerminatesAndThrowsTimedOutWhenProcessOutlivesTheTimeout' passed (0.401 seconds)
Test Case 'BobProcessClientTests.testSetPomodoroThemeHiddenWritesThroughBobWithClientIdentity' started at 2026-11-29 14:22:47.915
Test Case 'BobProcessClientTests.testSetPomodoroThemeHiddenWritesThroughBobWithClientIdentity' passed (0.034 seconds)
Test Case 'BobProcessClientTests.testSnoozeWakeAcceptsDeferredAndSkippedSettlements' started at 2026-11-29 14:22:47.949
Test Case 'BobProcessClientTests.testSnoozeWakeAcceptsDeferredAndSkippedSettlements' passed (0.024 seconds)
Test Case 'BobProcessClientTests.testSnoozeWakeLaneDoesNotCancelAgendaOrCaptureReads' started at 2026-11-29 14:22:47.973
Test Case 'BobProcessClientTests.testSnoozeWakeLaneDoesNotCancelAgendaOrCaptureReads' passed (0.255 seconds)
Test Case 'BobProcessClientTests.testSnoozeWakeOldBobRejectionIsPreciseAndCached' started at 2026-11-29 14:22:48.227
Test Case 'BobProcessClientTests.testSnoozeWakeOldBobRejectionIsPreciseAndCached' passed (0.015 seconds)
Test Case 'BobProcessClientTests.testSnoozeWakeRejectsSchemaMismatchAndMalformedOutput' started at 2026-11-29 14:22:48.242
Test Case 'BobProcessClientTests.testSnoozeWakeRejectsSchemaMismatchAndMalformedOutput' passed (0.011 seconds)
Test Case 'BobProcessClientTests.testSnoozeWakeUnsupportedVerdictPinnedToLaunchingExecutable' started at 2026-11-29 14:22:48.253
Test Case 'BobProcessClientTests.testSnoozeWakeUnsupportedVerdictPinnedToLaunchingExecutable' passed (0.03 seconds)
Test Case 'BobProcessClientTests.testSnoozeWakeUsesExactArgvAndDecodesOnlySchedulerFields' started at 2026-11-29 14:22:48.283
Test Case 'BobProcessClientTests.testSnoozeWakeUsesExactArgvAndDecodesOnlySchedulerFields' passed (0.013 seconds)
Test Case 'BobProcessClientTests.testTerminationIgnoresProcessThatHasNotLaunched' started at 2026-11-29 14:22:48.296
Test Case 'BobProcessClientTests.testTerminationIgnoresProcessThatHasNotLaunched' passed (0.0 seconds)
Test Case 'BobProcessClientTests.testWildcardCloseDraftPassesUnchangedToPreviewAndSubmit' started at 2026-11-29 14:22:48.297
Test Case 'BobProcessClientTests.testWildcardCloseDraftPassesUnchangedToPreviewAndSubmit' passed (0.033 seconds)
Test Suite 'BobProcessClientTests' passed at 2026-11-29 14:22:48.329
	 Executed 122 tests, with 0 failures (0 unexpected) in 10.367 (10.367) seconds
Test Suite 'CanceledDraftStashStoreTests' started at 2026-11-29 14:22:48.329
Test Case 'CanceledDraftStashStoreTests.testDefaultFileURLUsesLiteralBundleIdentifier' started at 2026-11-29 14:22:48.329
Test Case 'CanceledDraftStashStoreTests.testDefaultFileURLUsesLiteralBundleIdentifier' passed (0.0 seconds)
Test Case 'CanceledDraftStashStoreTests.testDuplicateTextsRoundTripAsDistinctEntries' started at 2026-11-29 14:22:48.330
Test Case 'CanceledDraftStashStoreTests.testDuplicateTextsRoundTripAsDistinctEntries' passed (0.001 seconds)
Test Case 'CanceledDraftStashStoreTests.testFirstSaveCreatesDirectory0700AndFile0600' started at 2026-11-29 14:22:48.331
Test Case 'CanceledDraftStashStoreTests.testFirstSaveCreatesDirectory0700AndFile0600' passed (0.0 seconds)
Test Case 'CanceledDraftStashStoreTests.testLoadOnMissingFileReturnsEmptyWithoutCreatingAnything' started at 2026-11-29 14:22:48.331
Test Case 'CanceledDraftStashStoreTests.testLoadOnMissingFileReturnsEmptyWithoutCreatingAnything' passed (0.0 seconds)
Test Case 'CanceledDraftStashStoreTests.testMalformedJSONIsQuarantinedAndReportsOneError' started at 2026-11-29 14:22:48.331
Test Case 'CanceledDraftStashStoreTests.testMalformedJSONIsQuarantinedAndReportsOneError' passed (0.0 seconds)
Test Case 'CanceledDraftStashStoreTests.testRoundTripsUnicodeTextIdsDatesAndNewestFirstOrder' started at 2026-11-29 14:22:48.331
Test Case 'CanceledDraftStashStoreTests.testRoundTripsUnicodeTextIdsDatesAndNewestFirstOrder' passed (0.0 seconds)
Test Case 'CanceledDraftStashStoreTests.testSaveEmptyDeletesStashAndQuarantineFiles' started at 2026-11-29 14:22:48.332
Test Case 'CanceledDraftStashStoreTests.testSaveEmptyDeletesStashAndQuarantineFiles' passed (0.0 seconds)
Test Case 'CanceledDraftStashStoreTests.testSavingOverExistingFileReplacesContentsAndKeeps0600' started at 2026-11-29 14:22:48.332
Test Case 'CanceledDraftStashStoreTests.testSavingOverExistingFileReplacesContentsAndKeeps0600' passed (0.0 seconds)
Test Case 'CanceledDraftStashStoreTests.testUnsupportedSchemaVersionIsQuarantined' started at 2026-11-29 14:22:48.332
Test Case 'CanceledDraftStashStoreTests.testUnsupportedSchemaVersionIsQuarantined' passed (0.0 seconds)
Test Case 'CanceledDraftStashStoreTests.testUnwritableParentReportsErrorWithoutTrapping' started at 2026-11-29 14:22:48.333
Test Case 'CanceledDraftStashStoreTests.testUnwritableParentReportsErrorWithoutTrapping' passed (0.0 seconds)
Test Suite 'CanceledDraftStashStoreTests' passed at 2026-11-29 14:22:48.333
	 Executed 10 tests, with 0 failures (0 unexpected) in 0.004 (0.004) seconds
Test Suite 'CaptureAgendaBoundaryRefreshTests' started at 2026-11-29 14:22:48.333
Test Case 'CaptureAgendaBoundaryRefreshTests.testEarliestUnfiredChoosesSnoozeThenCalendarBoundary' started at 2026-11-29 14:22:48.333
Test Case 'CaptureAgendaBoundaryRefreshTests.testEarliestUnfiredChoosesSnoozeThenCalendarBoundary' passed (0.0 seconds)
Test Case 'CaptureAgendaBoundaryRefreshTests.testFutureBoundarySleepsUntilBoundary' started at 2026-11-29 14:22:48.333
Test Case 'CaptureAgendaBoundaryRefreshTests.testFutureBoundarySleepsUntilBoundary' passed (0.0 seconds)
Test Case 'CaptureAgendaBoundaryRefreshTests.testNewBoundaryRearmsAfterPreviousBoundaryFired' started at 2026-11-29 14:22:48.333
Test Case 'CaptureAgendaBoundaryRefreshTests.testNewBoundaryRearmsAfterPreviousBoundaryFired' passed (0.0 seconds)
Test Case 'CaptureAgendaBoundaryRefreshTests.testPastBoundaryFiresImmediately' started at 2026-11-29 14:22:48.333
Test Case 'CaptureAgendaBoundaryRefreshTests.testPastBoundaryFiresImmediately' passed (0.0 seconds)
Test Case 'CaptureAgendaBoundaryRefreshTests.testRepeatedPastBoundaryDoesNotFireAgain' started at 2026-11-29 14:22:48.333
Test Case 'CaptureAgendaBoundaryRefreshTests.testRepeatedPastBoundaryDoesNotFireAgain' passed (0.0 seconds)
Test Suite 'CaptureAgendaBoundaryRefreshTests' passed at 2026-11-29 14:22:48.333
	 Executed 5 tests, with 0 failures (0 unexpected) in 0.0 (0.0) seconds
Test Suite 'CaptureAgendaBufferTests' started at 2026-11-29 14:22:48.333
Test Case 'CaptureAgendaBufferTests.testBufferLabelsMatchBobSpelling' started at 2026-11-29 14:22:48.333
Test Case 'CaptureAgendaBufferTests.testBufferLabelsMatchBobSpelling' passed (0.0 seconds)
Test Case 'CaptureAgendaBufferTests.testBufferPartLabels' started at 2026-11-29 14:22:48.333
Test Case 'CaptureAgendaBufferTests.testBufferPartLabels' passed (0.0 seconds)
Test Case 'CaptureAgendaBufferTests.testBufferSpokenText' started at 2026-11-29 14:22:48.333
Test Case 'CaptureAgendaBufferTests.testBufferSpokenText' passed (0.0 seconds)
Test Case 'CaptureAgendaBufferTests.testBufferedFixtureDecodesBuffers' started at 2026-11-29 14:22:48.333
Test Case 'CaptureAgendaBufferTests.testBufferedFixtureDecodesBuffers' passed (0.001 seconds)
Test Case 'CaptureAgendaBufferTests.testBufferedRowCarriesCapsuleLabelAndHoldText' started at 2026-11-29 14:22:48.335
Test Case 'CaptureAgendaBufferTests.testBufferedRowCarriesCapsuleLabelAndHoldText' passed (0.001 seconds)
Test Case 'CaptureAgendaBufferTests.testCalendarConflictRowUsesBufferPart' started at 2026-11-29 14:22:48.335
Test Case 'CaptureAgendaBufferTests.testCalendarConflictRowUsesBufferPart' passed (0.0 seconds)
Test Case 'CaptureAgendaBufferTests.testEventRunAndConflictBuffersDecode' started at 2026-11-29 14:22:48.335
Test Case 'CaptureAgendaBufferTests.testEventRunAndConflictBuffersDecode' passed (0.001 seconds)
Test Case 'CaptureAgendaBufferTests.testEventRunCaptionAppendsBufferLabels' started at 2026-11-29 14:22:48.336
Test Case 'CaptureAgendaBufferTests.testEventRunCaptionAppendsBufferLabels' passed (0.0 seconds)
Test Case 'CaptureAgendaBufferTests.testFirstGapUsesBufferedStarts' started at 2026-11-29 14:22:48.336
Test Case 'CaptureAgendaBufferTests.testFirstGapUsesBufferedStarts' passed (0.0 seconds)
Test Case 'CaptureAgendaBufferTests.testMalformedBufferDecodesAsNil' started at 2026-11-29 14:22:48.337
Test Case 'CaptureAgendaBufferTests.testMalformedBufferDecodesAsNil' passed (0.0 seconds)
Test Case 'CaptureAgendaBufferTests.testMalformedBufferPartDecodesAsNil' started at 2026-11-29 14:22:48.337
Test Case 'CaptureAgendaBufferTests.testMalformedBufferPartDecodesAsNil' passed (0.0 seconds)
Test Case 'CaptureAgendaBufferTests.testMalformedCaptureBuffersDecodeAsNil' started at 2026-11-29 14:22:48.337
Test Case 'CaptureAgendaBufferTests.testMalformedCaptureBuffersDecodeAsNil' passed (0.0 seconds)
Test Case 'CaptureAgendaBufferTests.testMeetTimeChipAppendsBufferLabel' started at 2026-11-29 14:22:48.337
Test Case 'CaptureAgendaBufferTests.testMeetTimeChipAppendsBufferLabel' passed (0.0 seconds)
Test Case 'CaptureAgendaBufferTests.testPreviewConflictHeadlineUsesBufferPart' started at 2026-11-29 14:22:48.337
Test Case 'CaptureAgendaBufferTests.testPreviewConflictHeadlineUsesBufferPart' passed (0.0 seconds)
Test Case 'CaptureAgendaBufferTests.testRailWingsLightWhileBufferInProgress' started at 2026-11-29 14:22:48.337
Test Case 'CaptureAgendaBufferTests.testRailWingsLightWhileBufferInProgress' passed (0.001 seconds)
Test Case 'CaptureAgendaBufferTests.testRailWingsSpanBufferedRanges' started at 2026-11-29 14:22:48.338
Test Case 'CaptureAgendaBufferTests.testRailWingsSpanBufferedRanges' passed (0.0 seconds)
Test Case 'CaptureAgendaBufferTests.testRailWithoutBufferHasNoWings' started at 2026-11-29 14:22:48.338
Test Case 'CaptureAgendaBufferTests.testRailWithoutBufferHasNoWings' passed (0.0 seconds)
Test Case 'CaptureAgendaBufferTests.testUnbufferedAgendaRowsDecodeBufferAsNil' started at 2026-11-29 14:22:48.338
Test Case 'CaptureAgendaBufferTests.testUnbufferedAgendaRowsDecodeBufferAsNil' passed (0.001 seconds)
Test Case 'CaptureAgendaBufferTests.testUnbufferedRowHasNoCapsule' started at 2026-11-29 14:22:48.339
Test Case 'CaptureAgendaBufferTests.testUnbufferedRowHasNoCapsule' passed (0.0 seconds)
Test Suite 'CaptureAgendaBufferTests' passed at 2026-11-29 14:22:48.339
	 Executed 19 tests, with 0 failures (0 unexpected) in 0.006 (0.006) seconds
Test Suite 'CaptureAgendaCalendarPlannerTests' started at 2026-11-29 14:22:48.339
Test Case 'CaptureAgendaCalendarPlannerTests.testBandNeverHidesUnderPressure' started at 2026-11-29 14:22:48.339
Test Case 'CaptureAgendaCalendarPlannerTests.testBandNeverHidesUnderPressure' passed (0.003 seconds)
Test Case 'CaptureAgendaCalendarPlannerTests.testCalendarFollowsTitleRowsWhenNothingRuns' started at 2026-11-29 14:22:48.342
Test Case 'CaptureAgendaCalendarPlannerTests.testCalendarFollowsTitleRowsWhenNothingRuns' passed (0.0 seconds)
Test Case 'CaptureAgendaCalendarPlannerTests.testCalendarSitsBetweenNowAndNextGroups' started at 2026-11-29 14:22:48.342
Test Case 'CaptureAgendaCalendarPlannerTests.testCalendarSitsBetweenNowAndNextGroups' passed (0.001 seconds)
Test Case 'CaptureAgendaCalendarPlannerTests.testEarlierExpansionRevealsEndedRows' started at 2026-11-29 14:22:48.343
Test Case 'CaptureAgendaCalendarPlannerTests.testEarlierExpansionRevealsEndedRows' passed (0.001 seconds)
Test Case 'CaptureAgendaCalendarPlannerTests.testExpandedBandPinsAtFull' started at 2026-11-29 14:22:48.343
Test Case 'CaptureAgendaCalendarPlannerTests.testExpandedBandPinsAtFull' passed (0.001 seconds)
Test Case 'CaptureAgendaCalendarPlannerTests.testLadderFoldsBandAfterLaterOneRowBeforeStrip' started at 2026-11-29 14:22:48.345
Test Case 'CaptureAgendaCalendarPlannerTests.testLadderFoldsBandAfterLaterOneRowBeforeStrip' passed (0.0 seconds)
Test Case 'CaptureAgendaCalendarPlannerTests.testLadderFoldsBandToOneRowAfterNextBeforeNow' started at 2026-11-29 14:22:48.345
Test Case 'CaptureAgendaCalendarPlannerTests.testLadderFoldsBandToOneRowAfterNextBeforeNow' passed (0.0 seconds)
Test Case 'CaptureAgendaCalendarPlannerTests.testLadderOmitsBandStepsWithoutEvents' started at 2026-11-29 14:22:48.345
Test Case 'CaptureAgendaCalendarPlannerTests.testLadderOmitsBandStepsWithoutEvents' passed (0.0 seconds)
Test Suite 'CaptureAgendaCalendarPlannerTests' passed at 2026-11-29 14:22:48.346
	 Executed 8 tests, with 0 failures (0 unexpected) in 0.007 (0.007) seconds
Test Suite 'CaptureAgendaCalendarTests' started at 2026-11-29 14:22:48.346
Test Case 'CaptureAgendaCalendarTests.testClearBandKeepsAllDayRowWhenEveryTimedEventEnded' started at 2026-11-29 14:22:48.346
Test Case 'CaptureAgendaCalendarTests.testClearBandKeepsAllDayRowWhenEveryTimedEventEnded' passed (0.0 seconds)
Test Case 'CaptureAgendaCalendarTests.testClearBandKeepsAllDayRowWhenOnlyAllDayEventsRemain' started at 2026-11-29 14:22:48.346
Test Case 'CaptureAgendaCalendarTests.testClearBandKeepsAllDayRowWhenOnlyAllDayEventsRemain' passed (0.0 seconds)
Test Case 'CaptureAgendaCalendarTests.testClearBandWhenEveryEventEnded' started at 2026-11-29 14:22:48.347
Test Case 'CaptureAgendaCalendarTests.testClearBandWhenEveryEventEnded' passed (0.0 seconds)
Test Case 'CaptureAgendaCalendarTests.testEndedRowsHideBehindEarlierChip' started at 2026-11-29 14:22:48.347
Test Case 'CaptureAgendaCalendarTests.testEndedRowsHideBehindEarlierChip' passed (0.0 seconds)
Test Case 'CaptureAgendaCalendarTests.testFixtureBuildsBandAfterNowGroups' started at 2026-11-29 14:22:48.347
Test Case 'CaptureAgendaCalendarTests.testFixtureBuildsBandAfterNowGroups' passed (0.002 seconds)
Test Case 'CaptureAgendaCalendarTests.testFixtureFullRowsOrder' started at 2026-11-29 14:22:48.349
Test Case 'CaptureAgendaCalendarTests.testFixtureFullRowsOrder' passed (0.001 seconds)
Test Case 'CaptureAgendaCalendarTests.testGapRowTextWithAndWithoutFit' started at 2026-11-29 14:22:48.350
Test Case 'CaptureAgendaCalendarTests.testGapRowTextWithAndWithoutFit' passed (0.001 seconds)
Test Case 'CaptureAgendaCalendarTests.testMeetItemWithEventShowsTimeChip' started at 2026-11-29 14:22:48.351
Test Case 'CaptureAgendaCalendarTests.testMeetItemWithEventShowsTimeChip' passed (0.001 seconds)
Test Case 'CaptureAgendaCalendarTests.testNoBandWithoutEvents' started at 2026-11-29 14:22:48.351
Test Case 'CaptureAgendaCalendarTests.testNoBandWithoutEvents' passed (0.0 seconds)
Test Case 'CaptureAgendaCalendarTests.testNonMeetItemKeepsBoldSpan' started at 2026-11-29 14:22:48.352
Test Case 'CaptureAgendaCalendarTests.testNonMeetItemKeepsBoldSpan' passed (0.0 seconds)
Test Case 'CaptureAgendaCalendarTests.testNowCardShowsFutureStartAndOffClockSession' started at 2026-11-29 14:22:48.352
Test Case 'CaptureAgendaCalendarTests.testNowCardShowsFutureStartAndOffClockSession' passed (0.001 seconds)
Test Case 'CaptureAgendaCalendarTests.testStampShowsWeekdayFromAnotherDay' started at 2026-11-29 14:22:48.353
Test Case 'CaptureAgendaCalendarTests.testStampShowsWeekdayFromAnotherDay' passed (0.001 seconds)
Test Suite 'CaptureAgendaCalendarTests' passed at 2026-11-29 14:22:48.354
	 Executed 12 tests, with 0 failures (0 unexpected) in 0.008 (0.008) seconds
Test Suite 'CaptureAgendaFitPlannerTests' started at 2026-11-29 14:22:48.354
Test Case 'CaptureAgendaFitPlannerTests.testAcceptanceFixturesFitBothBudgets' started at 2026-11-29 14:22:48.354
Test Case 'CaptureAgendaFitPlannerTests.testAcceptanceFixturesFitBothBudgets' passed (0.072 seconds)
Test Case 'CaptureAgendaFitPlannerTests.testBudgetRowStaysOutsideFoldingAndContentCounts' started at 2026-11-29 14:22:48.426
Test Case 'CaptureAgendaFitPlannerTests.testBudgetRowStaysOutsideFoldingAndContentCounts' passed (0.032 seconds)
Test Case 'CaptureAgendaFitPlannerTests.testDuplicatesStayOneLineAtEveryLevel' started at 2026-11-29 14:22:48.457
Test Case 'CaptureAgendaFitPlannerTests.testDuplicatesStayOneLineAtEveryLevel' passed (0.001 seconds)
Test Case 'CaptureAgendaFitPlannerTests.testEmptyBudgetRowPrecedesThePlannedPomodoroLine' started at 2026-11-29 14:22:48.458
Test Case 'CaptureAgendaFitPlannerTests.testEmptyBudgetRowPrecedesThePlannedPomodoroLine' passed (0.0 seconds)
Test Case 'CaptureAgendaFitPlannerTests.testEmptyDaysRenderOneStateLine' started at 2026-11-29 14:22:48.458
Test Case 'CaptureAgendaFitPlannerTests.testEmptyDaysRenderOneStateLine' passed (0.0 seconds)
Test Case 'CaptureAgendaFitPlannerTests.testEverythingFullFitsAHugeBudget' started at 2026-11-29 14:22:48.459
Test Case 'CaptureAgendaFitPlannerTests.testEverythingFullFitsAHugeBudget' passed (0.001 seconds)
Test Case 'CaptureAgendaFitPlannerTests.testExpandedGroupsPinAtFullAndOverflow' started at 2026-11-29 14:22:48.460
Test Case 'CaptureAgendaFitPlannerTests.testExpandedGroupsPinAtFullAndOverflow' passed (0.102 seconds)
Test Case 'CaptureAgendaFitPlannerTests.testExpandedStripKeepsOneRowGroups' started at 2026-11-29 14:22:48.561
Test Case 'CaptureAgendaFitPlannerTests.testExpandedStripKeepsOneRowGroups' passed (0.01 seconds)
Test Case 'CaptureAgendaFitPlannerTests.testExpandedTasksStayFullInsideFoldedGroups' started at 2026-11-29 14:22:48.571
Test Case 'CaptureAgendaFitPlannerTests.testExpandedTasksStayFullInsideFoldedGroups' passed (0.003 seconds)
Test Case 'CaptureAgendaFitPlannerTests.testFirstFoldHitsTheFarthestLaterGroup' started at 2026-11-29 14:22:48.574
Test Case 'CaptureAgendaFitPlannerTests.testFirstFoldHitsTheFarthestLaterGroup' passed (0.001 seconds)
Test Case 'CaptureAgendaFitPlannerTests.testGroupsWithNothingToFoldAreSkipped' started at 2026-11-29 14:22:48.575
Test Case 'CaptureAgendaFitPlannerTests.testGroupsWithNothingToFoldAreSkipped' passed (0.001 seconds)
Test Case 'CaptureAgendaFitPlannerTests.testHeadlineRowOrdersUnderTitleAndStaysOutsideFolding' started at 2026-11-29 14:22:48.576
Test Case 'CaptureAgendaFitPlannerTests.testHeadlineRowOrdersUnderTitleAndStaysOutsideFolding' passed (0.005 seconds)
Test Case 'CaptureAgendaFitPlannerTests.testHeavyDayKeepsNowAndNextDetailed' started at 2026-11-29 14:22:48.581
Test Case 'CaptureAgendaFitPlannerTests.testHeavyDayKeepsNowAndNextDetailed' passed (0.036 seconds)
Test Case 'CaptureAgendaFitPlannerTests.testIdenticalInputsPlanIdentically' started at 2026-11-29 14:22:48.617
Test Case 'CaptureAgendaFitPlannerTests.testIdenticalInputsPlanIdentically' passed (0.002 seconds)
Test Case 'CaptureAgendaFitPlannerTests.testLadderOrderIsNoLogsOneLineOneRowStrip' started at 2026-11-29 14:22:48.618
Test Case 'CaptureAgendaFitPlannerTests.testLadderOrderIsNoLogsOneLineOneRowStrip' passed (0.102 seconds)
Test Case 'CaptureAgendaFitPlannerTests.testLaterFoldsToTheStripBeforeNowOrNextFold' started at 2026-11-29 14:22:48.721
Test Case 'CaptureAgendaFitPlannerTests.testLaterFoldsToTheStripBeforeNowOrNextFold' passed (0.012 seconds)
Test Case 'CaptureAgendaFitPlannerTests.testStripFallsBackToFullStripHeight' started at 2026-11-29 14:22:48.733
Test Case 'CaptureAgendaFitPlannerTests.testStripFallsBackToFullStripHeight' passed (0.002 seconds)
Test Suite 'CaptureAgendaFitPlannerTests' passed at 2026-11-29 14:22:48.734
	 Executed 17 tests, with 0 failures (0 unexpected) in 0.38 (0.38) seconds
Test Suite 'CaptureAgendaHoldTests' started at 2026-11-29 14:22:48.734
Test Case 'CaptureAgendaHoldTests.testEveryReleasePathEndsHold' started at 2026-11-29 14:22:48.734
Test Case 'CaptureAgendaHoldTests.testEveryReleasePathEndsHold' passed (0.0 seconds)
Test Case 'CaptureAgendaHoldTests.testFirstKeystrokeStartsHold' started at 2026-11-29 14:22:48.735
Test Case 'CaptureAgendaHoldTests.testFirstKeystrokeStartsHold' passed (0.0 seconds)
Test Case 'CaptureAgendaHoldTests.testHoldConstantsMatchPlan' started at 2026-11-29 14:22:48.735
Test Case 'CaptureAgendaHoldTests.testHoldConstantsMatchPlan' passed (0.0 seconds)
Test Case 'CaptureAgendaHoldTests.testIdleIgnoresReleaseEvents' started at 2026-11-29 14:22:48.735
Test Case 'CaptureAgendaHoldTests.testIdleIgnoresReleaseEvents' passed (0.0 seconds)
Test Case 'CaptureAgendaHoldTests.testRepeatKeystrokeKeepsHold' started at 2026-11-29 14:22:48.735
Test Case 'CaptureAgendaHoldTests.testRepeatKeystrokeKeepsHold' passed (0.0 seconds)
Test Suite 'CaptureAgendaHoldTests' passed at 2026-11-29 14:22:48.735
	 Executed 5 tests, with 0 failures (0 unexpected) in 0.001 (0.001) seconds
Test Suite 'CaptureAgendaHomesTests' started at 2026-11-29 14:22:48.735
Test Case 'CaptureAgendaHomesTests.testExistingAgendaFixtureStillDecodesWithoutHomes' started at 2026-11-29 14:22:48.735
Test Case 'CaptureAgendaHomesTests.testExistingAgendaFixtureStillDecodesWithoutHomes' passed (0.0 seconds)
Test Case 'CaptureAgendaHomesTests.testHomesFixtureDecodesNamedUnnamedUnlinkedAndParts' started at 2026-11-29 14:22:48.735
Test Case 'CaptureAgendaHomesTests.testHomesFixtureDecodesNamedUnnamedUnlinkedAndParts' passed (0.0 seconds)
Test Case 'CaptureAgendaHomesTests.testLegacyPayloadOmitsHomesAndKeepsUntitled' started at 2026-11-29 14:22:48.736
Test Case 'CaptureAgendaHomesTests.testLegacyPayloadOmitsHomesAndKeepsUntitled' passed (0.0 seconds)
Test Case 'CaptureAgendaHomesTests.testPresentationUsesDerivedLabelChipAndSpokenFor' started at 2026-11-29 14:22:48.736
Test Case 'CaptureAgendaHomesTests.testPresentationUsesDerivedLabelChipAndSpokenFor' passed (0.001 seconds)
Test Case 'CaptureAgendaHomesTests.testUnknownHomesEnumsDecodeToOtherAndHuePaletteIsPinned' started at 2026-11-29 14:22:48.737
Test Case 'CaptureAgendaHomesTests.testUnknownHomesEnumsDecodeToOtherAndHuePaletteIsPinned' passed (0.0 seconds)
Test Suite 'CaptureAgendaHomesTests' passed at 2026-11-29 14:22:48.737
	 Executed 5 tests, with 0 failures (0 unexpected) in 0.002 (0.002) seconds
Test Suite 'CaptureAgendaInlineTextTests' started at 2026-11-29 14:22:48.737
Test Case 'CaptureAgendaInlineTextTests.testCodeAndLinkMatchTaskDisplayText' started at 2026-11-29 14:22:48.737
Test Case 'CaptureAgendaInlineTextTests.testCodeAndLinkMatchTaskDisplayText' passed (0.0 seconds)
Test Case 'CaptureAgendaInlineTextTests.testFieldKeepsBrackets' started at 2026-11-29 14:22:48.737
Test Case 'CaptureAgendaInlineTextTests.testFieldKeepsBrackets' passed (0.0 seconds)
Test Case 'CaptureAgendaInlineTextTests.testIconLinkInsideCodeSpanIsPreserved' started at 2026-11-29 14:22:48.737
Test Case 'CaptureAgendaInlineTextTests.testIconLinkInsideCodeSpanIsPreserved' passed (0.0 seconds)
Test Case 'CaptureAgendaInlineTextTests.testIconLinksRenderAsTheirLabel' started at 2026-11-29 14:22:48.738
Test Case 'CaptureAgendaInlineTextTests.testIconLinksRenderAsTheirLabel' passed (0.001 seconds)
Test Case 'CaptureAgendaInlineTextTests.testInlineTable' started at 2026-11-29 14:22:48.738
Test Case 'CaptureAgendaInlineTextTests.testInlineTable' passed (0.001 seconds)
Test Case 'CaptureAgendaInlineTextTests.testKeepSourceLinkRendersAsLabelInTaskDisplayText' started at 2026-11-29 14:22:48.739
Test Case 'CaptureAgendaInlineTextTests.testKeepSourceLinkRendersAsLabelInTaskDisplayText' passed (0.0 seconds)
Test Case 'CaptureAgendaInlineTextTests.testMalformedAndForeignLinksStayLiteral' started at 2026-11-29 14:22:48.739
Test Case 'CaptureAgendaInlineTextTests.testMalformedAndForeignLinksStayLiteral' passed (0.001 seconds)
Test Case 'CaptureAgendaInlineTextTests.testOnlyTrailingBlockIDIsHidden' started at 2026-11-29 14:22:48.740
Test Case 'CaptureAgendaInlineTextTests.testOnlyTrailingBlockIDIsHidden' passed (0.0 seconds)
Test Case 'CaptureAgendaInlineTextTests.testProjectingIconLinksLeavesUnrelatedText' started at 2026-11-29 14:22:48.741
Test Case 'CaptureAgendaInlineTextTests.testProjectingIconLinksLeavesUnrelatedText' passed (0.0 seconds)
Test Case 'CaptureAgendaInlineTextTests.testSegmentsTileOnMixedInput' started at 2026-11-29 14:22:48.741
Test Case 'CaptureAgendaInlineTextTests.testSegmentsTileOnMixedInput' passed (0.0 seconds)
Test Case 'CaptureAgendaInlineTextTests.testSingleStarNextToDoubleStarStaysLiteral' started at 2026-11-29 14:22:48.741
Test Case 'CaptureAgendaInlineTextTests.testSingleStarNextToDoubleStarStaysLiteral' passed (0.0 seconds)
Test Case 'CaptureAgendaInlineTextTests.testStrongNeedsNonSpaceInside' started at 2026-11-29 14:22:48.741
Test Case 'CaptureAgendaInlineTextTests.testStrongNeedsNonSpaceInside' passed (0.0 seconds)
Test Case 'CaptureAgendaInlineTextTests.testTagStopsAtBoundary' started at 2026-11-29 14:22:48.741
Test Case 'CaptureAgendaInlineTextTests.testTagStopsAtBoundary' passed (0.0 seconds)
Test Case 'CaptureAgendaInlineTextTests.testUnmatchedDelimitersStayLiteral' started at 2026-11-29 14:22:48.741
Test Case 'CaptureAgendaInlineTextTests.testUnmatchedDelimitersStayLiteral' passed (0.001 seconds)
Test Suite 'CaptureAgendaInlineTextTests' passed at 2026-11-29 14:22:48.742
	 Executed 14 tests, with 0 failures (0 unexpected) in 0.005 (0.005) seconds
Test Suite 'CaptureAgendaModelsTests' started at 2026-11-29 14:22:48.742
Test Case 'CaptureAgendaModelsTests.testCurrentFixtureCarriesRolesNumbersAndBlocks' started at 2026-11-29 14:22:48.742
Test Case 'CaptureAgendaModelsTests.testCurrentFixtureCarriesRolesNumbersAndBlocks' passed (0.0 seconds)
Test Case 'CaptureAgendaModelsTests.testEmptyAndMissingNoteFixturesDecode' started at 2026-11-29 14:22:48.742
Test Case 'CaptureAgendaModelsTests.testEmptyAndMissingNoteFixturesDecode' passed (0.102 seconds)
Test Case 'CaptureAgendaModelsTests.testEventsBlockDecodesOffClockFlagsAndSummary' started at 2026-11-29 14:22:48.845
Test Case 'CaptureAgendaModelsTests.testEventsBlockDecodesOffClockFlagsAndSummary' passed (0.001 seconds)
Test Case 'CaptureAgendaModelsTests.testEveryAgendaFixtureDecodes' started at 2026-11-29 14:22:48.846
Test Case 'CaptureAgendaModelsTests.testEveryAgendaFixtureDecodes' passed (0.009 seconds)
Test Case 'CaptureAgendaModelsTests.testHeadlineDecodesPresentAbsentNullAndBlank' started at 2026-11-29 14:22:48.855
Test Case 'CaptureAgendaModelsTests.testHeadlineDecodesPresentAbsentNullAndBlank' passed (0.001 seconds)
Test Case 'CaptureAgendaModelsTests.testLegacyOffClockKeysDecodeAndNewKeysTakePrecedence' started at 2026-11-29 14:22:48.856
Test Case 'CaptureAgendaModelsTests.testLegacyOffClockKeysDecodeAndNewKeysTakePrecedence' passed (0.0 seconds)
Test Case 'CaptureAgendaModelsTests.testLegacyPayloadWithoutTasksFieldsDecodesWithEmptyItems' started at 2026-11-29 14:22:48.856
Test Case 'CaptureAgendaModelsTests.testLegacyPayloadWithoutTasksFieldsDecodesWithEmptyItems' passed (0.0 seconds)
Test Case 'CaptureAgendaModelsTests.testMissingAndNullSnoozedDecodeAsNoFeature' started at 2026-11-29 14:22:48.857
Test Case 'CaptureAgendaModelsTests.testMissingAndNullSnoozedDecodeAsNoFeature' passed (0.007 seconds)
Test Case 'CaptureAgendaModelsTests.testMissingFieldsDecodeToDefaults' started at 2026-11-29 14:22:48.863
Test Case 'CaptureAgendaModelsTests.testMissingFieldsDecodeToDefaults' passed (0.0 seconds)
Test Case 'CaptureAgendaModelsTests.testOlderPayloadsDecodeWithoutEvents' started at 2026-11-29 14:22:48.864
Test Case 'CaptureAgendaModelsTests.testOlderPayloadsDecodeWithoutEvents' passed (0.001 seconds)
Test Case 'CaptureAgendaModelsTests.testPlanBudgetDecodesCountsCapsAndOverStateAndToleratesAbsence' started at 2026-11-29 14:22:48.864
Test Case 'CaptureAgendaModelsTests.testPlanBudgetDecodesCountsCapsAndOverStateAndToleratesAbsence' passed (0.0 seconds)
Test Case 'CaptureAgendaModelsTests.testRottenLogDecodesAndUnknownStaysOther' started at 2026-11-29 14:22:48.864
Test Case 'CaptureAgendaModelsTests.testRottenLogDecodesAndUnknownStaysOther' passed (0.0 seconds)
Test Case 'CaptureAgendaModelsTests.testSnoozedFixturesDecodeRowsNotesAndWakeInstant' started at 2026-11-29 14:22:48.865
Test Case 'CaptureAgendaModelsTests.testSnoozedFixturesDecodeRowsNotesAndWakeInstant' passed (0.001 seconds)
Test Case 'CaptureAgendaModelsTests.testSnoozedHistoryDecodesWakeProvenanceOnItems' started at 2026-11-29 14:22:48.865
Test Case 'CaptureAgendaModelsTests.testSnoozedHistoryDecodesWakeProvenanceOnItems' passed (0.0 seconds)
Test Case 'CaptureAgendaModelsTests.testSnoozedPastDayDecodesEmptyWithLedgerIntact' started at 2026-11-29 14:22:48.866
Test Case 'CaptureAgendaModelsTests.testSnoozedPastDayDecodesEmptyWithLedgerIntact' passed (0.0 seconds)
Test Case 'CaptureAgendaModelsTests.testSnoozedUnknownStateAndMissingTimesDecodeTolerantly' started at 2026-11-29 14:22:48.866
Test Case 'CaptureAgendaModelsTests.testSnoozedUnknownStateAndMissingTimesDecodeTolerantly' passed (0.1 seconds)
Test Case 'CaptureAgendaModelsTests.testUnknownEnumValuesDecodeToOther' started at 2026-11-29 14:22:48.966
Test Case 'CaptureAgendaModelsTests.testUnknownEnumValuesDecodeToOther' passed (0.0 seconds)
Test Case 'CaptureAgendaModelsTests.testUnknownEventEnumsDecodeToOther' started at 2026-11-29 14:22:48.966
Test Case 'CaptureAgendaModelsTests.testUnknownEventEnumsDecodeToOther' passed (0.0 seconds)
Test Case 'CaptureAgendaModelsTests.testWarningsSlugAndSelectableDecode' started at 2026-11-29 14:22:48.967
Test Case 'CaptureAgendaModelsTests.testWarningsSlugAndSelectableDecode' passed (0.001 seconds)
Test Case 'CaptureAgendaModelsTests.testYesterdayFixtureMovesOnlyTheDate' started at 2026-11-29 14:22:48.967
Test Case 'CaptureAgendaModelsTests.testYesterdayFixtureMovesOnlyTheDate' passed (0.0 seconds)
Test Suite 'CaptureAgendaModelsTests' passed at 2026-11-29 14:22:48.968
	 Executed 20 tests, with 0 failures (0 unexpected) in 0.225 (0.225) seconds
Test Suite 'CaptureAgendaPresentationTests' started at 2026-11-29 14:22:48.968
Test Case 'CaptureAgendaPresentationTests.testAgendaPomodoroDecodesStartToken' started at 2026-11-29 14:22:48.968
Test Case 'CaptureAgendaPresentationTests.testAgendaPomodoroDecodesStartToken' passed (0.0 seconds)
Test Case 'CaptureAgendaPresentationTests.testBudgetRowUsesSavedCountsWithoutProposalDetails' started at 2026-11-29 14:22:48.968
Test Case 'CaptureAgendaPresentationTests.testBudgetRowUsesSavedCountsWithoutProposalDetails' passed (0.0 seconds)
Test Case 'CaptureAgendaPresentationTests.testBudgetRowsRepublishOverStateChangesAndKeyCountsAndCaps' started at 2026-11-29 14:22:48.968
Test Case 'CaptureAgendaPresentationTests.testBudgetRowsRepublishOverStateChangesAndKeyCountsAndCaps' passed (0.0 seconds)
Test Case 'CaptureAgendaPresentationTests.testBudgetUnavailableWarningKeepsTheReadableEmptyAgendaState' started at 2026-11-29 14:22:48.968
Test Case 'CaptureAgendaPresentationTests.testBudgetUnavailableWarningKeepsTheReadableEmptyAgendaState' passed (0.0 seconds)
Test Case 'CaptureAgendaPresentationTests.testCalendarFixtureRowsProjectBadgesAndPreserveMetadata' started at 2026-11-29 14:22:48.969
Test Case 'CaptureAgendaPresentationTests.testCalendarFixtureRowsProjectBadgesAndPreserveMetadata' passed (0.102 seconds)
Test Case 'CaptureAgendaPresentationTests.testCompletedEntriesNeverBecomeGroups' started at 2026-11-29 14:22:49.070
Test Case 'CaptureAgendaPresentationTests.testCompletedEntriesNeverBecomeGroups' passed (0.001 seconds)
Test Case 'CaptureAgendaPresentationTests.testCountdownJoinsTheCurrentTrailing' started at 2026-11-29 14:22:49.071
Test Case 'CaptureAgendaPresentationTests.testCountdownJoinsTheCurrentTrailing' passed (0.0 seconds)
Test Case 'CaptureAgendaPresentationTests.testCountdownTable' started at 2026-11-29 14:22:49.071
Test Case 'CaptureAgendaPresentationTests.testCountdownTable' passed (0.001 seconds)
Test Case 'CaptureAgendaPresentationTests.testCurrentFixtureBuildsFourGroups' started at 2026-11-29 14:22:49.072
Test Case 'CaptureAgendaPresentationTests.testCurrentFixtureBuildsFourGroups' passed (0.002 seconds)
Test Case 'CaptureAgendaPresentationTests.testDateMismatchShowsLoading' started at 2026-11-29 14:22:49.074
Test Case 'CaptureAgendaPresentationTests.testDateMismatchShowsLoading' passed (0.0 seconds)
Test Case 'CaptureAgendaPresentationTests.testDoneTasksRenderOneStruckLine' started at 2026-11-29 14:22:49.074
Test Case 'CaptureAgendaPresentationTests.testDoneTasksRenderOneStruckLine' passed (0.001 seconds)
Test Case 'CaptureAgendaPresentationTests.testEmptyAgendaStates' started at 2026-11-29 14:22:49.074
Test Case 'CaptureAgendaPresentationTests.testEmptyAgendaStates' passed (0.0 seconds)
Test Case 'CaptureAgendaPresentationTests.testEmptyGroupsExplainThemselves' started at 2026-11-29 14:22:49.075
Test Case 'CaptureAgendaPresentationTests.testEmptyGroupsExplainThemselves' passed (0.0 seconds)
Test Case 'CaptureAgendaPresentationTests.testEmptyLedgerShowsZeroBudgetMeters' started at 2026-11-29 14:22:49.075
Test Case 'CaptureAgendaPresentationTests.testEmptyLedgerShowsZeroBudgetMeters' passed (0.0 seconds)
Test Case 'CaptureAgendaPresentationTests.testFoldedHeaderKeepsTimeAndChipsNotesSeparately' started at 2026-11-29 14:22:49.075
Test Case 'CaptureAgendaPresentationTests.testFoldedHeaderKeepsTimeAndChipsNotesSeparately' passed (0.0 seconds)
Test Case 'CaptureAgendaPresentationTests.testFoldedLaterHeaderKeepsHintDimmed' started at 2026-11-29 14:22:49.076
Test Case 'CaptureAgendaPresentationTests.testFoldedLaterHeaderKeepsHintDimmed' passed (0.0 seconds)
Test Case 'CaptureAgendaPresentationTests.testGroupAccessibilityLabels' started at 2026-11-29 14:22:49.076
Test Case 'CaptureAgendaPresentationTests.testGroupAccessibilityLabels' passed (0.0 seconds)
Test Case 'CaptureAgendaPresentationTests.testGroupOrderIsCurrentNextLater' started at 2026-11-29 14:22:49.076
Test Case 'CaptureAgendaPresentationTests.testGroupOrderIsCurrentNextLater' passed (0.0 seconds)
Test Case 'CaptureAgendaPresentationTests.testHeaderTrailings' started at 2026-11-29 14:22:49.077
Test Case 'CaptureAgendaPresentationTests.testHeaderTrailings' passed (0.0 seconds)
Test Case 'CaptureAgendaPresentationTests.testHeadlineFixtureBuildsVerbatimRow' started at 2026-11-29 14:22:49.077
Test Case 'CaptureAgendaPresentationTests.testHeadlineFixtureBuildsVerbatimRow' passed (0.002 seconds)
Test Case 'CaptureAgendaPresentationTests.testHeadlineRowBuildsOnlyForSameDaySnapshot' started at 2026-11-29 14:22:49.079
Test Case 'CaptureAgendaPresentationTests.testHeadlineRowBuildsOnlyForSameDaySnapshot' passed (0.001 seconds)
Test Case 'CaptureAgendaPresentationTests.testHeadlineRowStaysOnStaleAndShowsWithNoOpen' started at 2026-11-29 14:22:49.080
Test Case 'CaptureAgendaPresentationTests.testHeadlineRowStaysOnStaleAndShowsWithNoOpen' passed (0.0 seconds)
Test Case 'CaptureAgendaPresentationTests.testKeepSourceLinkOnDuplicateAndCompletedTasks' started at 2026-11-29 14:22:49.080
Test Case 'CaptureAgendaPresentationTests.testKeepSourceLinkOnDuplicateAndCompletedTasks' passed (0.001 seconds)
Test Case 'CaptureAgendaPresentationTests.testKeepSourceLinksCollapseInNowNextAndLater' started at 2026-11-29 14:22:49.081
Test Case 'CaptureAgendaPresentationTests.testKeepSourceLinksCollapseInNowNextAndLater' passed (0.002 seconds)
Test Case 'CaptureAgendaPresentationTests.testLaterHeaderUsesStartTokenAndDimsHint' started at 2026-11-29 14:22:49.083
Test Case 'CaptureAgendaPresentationTests.testLaterHeaderUsesStartTokenAndDimsHint' passed (0.001 seconds)
Test Case 'CaptureAgendaPresentationTests.testLegacyAgendaFixtureKeepsItsCurrentRowsWithoutBudget' started at 2026-11-29 14:22:49.083
Test Case 'CaptureAgendaPresentationTests.testLegacyAgendaFixtureKeepsItsCurrentRowsWithoutBudget' passed (0.002 seconds)
Test Case 'CaptureAgendaPresentationTests.testLightbulbFixtureProjectsKeepLinks' started at 2026-11-29 14:22:49.085
Test Case 'CaptureAgendaPresentationTests.testLightbulbFixtureProjectsKeepLinks' passed (0.002 seconds)
Test Case 'CaptureAgendaPresentationTests.testLiveCountdownFollowsCurrentEndsAt' started at 2026-11-29 14:22:49.087
Test Case 'CaptureAgendaPresentationTests.testLiveCountdownFollowsCurrentEndsAt' passed (0.001 seconds)
Test Case 'CaptureAgendaPresentationTests.testLoadingFactoryShowsQuietLine' started at 2026-11-29 14:22:49.087
Test Case 'CaptureAgendaPresentationTests.testLoadingFactoryShowsQuietLine' passed (0.0 seconds)
Test Case 'CaptureAgendaPresentationTests.testLogChipsOrderWorkScheduleThenRotten' started at 2026-11-29 14:22:49.088
Test Case 'CaptureAgendaPresentationTests.testLogChipsOrderWorkScheduleThenRotten' passed (0.0 seconds)
Test Case 'CaptureAgendaPresentationTests.testLogSubtreesFoldIntoChips' started at 2026-11-29 14:22:49.088
Test Case 'CaptureAgendaPresentationTests.testLogSubtreesFoldIntoChips' passed (0.001 seconds)
Test Case 'CaptureAgendaPresentationTests.testMarkerCaptionsAppearOnCurrentOnly' started at 2026-11-29 14:22:49.088
Test Case 'CaptureAgendaPresentationTests.testMarkerCaptionsAppearOnCurrentOnly' passed (0.001 seconds)
Test Case 'CaptureAgendaPresentationTests.testMultipleTimedEntriesAddAWarningRow' started at 2026-11-29 14:22:49.089
Test Case 'CaptureAgendaPresentationTests.testMultipleTimedEntriesAddAWarningRow' passed (0.001 seconds)
Test Case 'CaptureAgendaPresentationTests.testMultipleTimedFixtureWarns' started at 2026-11-29 14:22:49.090
Test Case 'CaptureAgendaPresentationTests.testMultipleTimedFixtureWarns' passed (0.001 seconds)
Test Case 'CaptureAgendaPresentationTests.testNilIndexOmitsPositionalNumber' started at 2026-11-29 14:22:49.091
Test Case 'CaptureAgendaPresentationTests.testNilIndexOmitsPositionalNumber' passed (0.0 seconds)
Test Case 'CaptureAgendaPresentationTests.testNothingRunningFixtureHasNoCountdown' started at 2026-11-29 14:22:49.091
Test Case 'CaptureAgendaPresentationTests.testNothingRunningFixtureHasNoCountdown' passed (0.001 seconds)
Test Case 'CaptureAgendaPresentationTests.testOneLineRowOmitsZeroHiddenChip' started at 2026-11-29 14:22:49.092
Test Case 'CaptureAgendaPresentationTests.testOneLineRowOmitsZeroHiddenChip' passed (0.0 seconds)
Test Case 'CaptureAgendaPresentationTests.testOneRowProjectsCalendarIconBeforeTruncation' started at 2026-11-29 14:22:49.092
Test Case 'CaptureAgendaPresentationTests.testOneRowProjectsCalendarIconBeforeTruncation' passed (0.0 seconds)
Test Case 'CaptureAgendaPresentationTests.testOneRowProjectsIconLinksBeforeTruncation' started at 2026-11-29 14:22:49.093
Test Case 'CaptureAgendaPresentationTests.testOneRowProjectsIconLinksBeforeTruncation' passed (0.0 seconds)
Test Case 'CaptureAgendaPresentationTests.testPomodoroEntryDecodesStartToken' started at 2026-11-29 14:22:49.093
Test Case 'CaptureAgendaPresentationTests.testPomodoroEntryDecodesStartToken' passed (0.0 seconds)
Test Case 'CaptureAgendaPresentationTests.testPomodoroTypeColorsUseTypeWordingForVoiceOver' started at 2026-11-29 14:22:49.094
Test Case 'CaptureAgendaPresentationTests.testPomodoroTypeColorsUseTypeWordingForVoiceOver' passed (0.0 seconds)
Test Case 'CaptureAgendaPresentationTests.testRepeatsFoldToADuplicateLine' started at 2026-11-29 14:22:49.094
Test Case 'CaptureAgendaPresentationTests.testRepeatsFoldToADuplicateLine' passed (0.001 seconds)
Test Case 'CaptureAgendaPresentationTests.testResolvedTaskRendersHeadlineNotesAndChildren' started at 2026-11-29 14:22:49.094
Test Case 'CaptureAgendaPresentationTests.testResolvedTaskRendersHeadlineNotesAndChildren' passed (0.0 seconds)
Test Case 'CaptureAgendaPresentationTests.testRetiredLinesDifferBetweenNowAndLater' started at 2026-11-29 14:22:49.095
Test Case 'CaptureAgendaPresentationTests.testRetiredLinesDifferBetweenNowAndLater' passed (0.0 seconds)
Test Case 'CaptureAgendaPresentationTests.testRottenLogRendersHeaderEntriesAndChip' started at 2026-11-29 14:22:49.095
Test Case 'CaptureAgendaPresentationTests.testRottenLogRendersHeaderEntriesAndChip' passed (0.001 seconds)
Test Case 'CaptureAgendaPresentationTests.testRowKeysCarryKindTextDepthLimitAndAccessory' started at 2026-11-29 14:22:49.096
Test Case 'CaptureAgendaPresentationTests.testRowKeysCarryKindTextDepthLimitAndAccessory' passed (0.0 seconds)
Test Case 'CaptureAgendaPresentationTests.testStaleMarksTitleRow' started at 2026-11-29 14:22:49.096
Test Case 'CaptureAgendaPresentationTests.testStaleMarksTitleRow' passed (0.001 seconds)
Test Case 'CaptureAgendaPresentationTests.testStaleWithoutSummaryShowsSuffixAlone' started at 2026-11-29 14:22:49.097
Test Case 'CaptureAgendaPresentationTests.testStaleWithoutSummaryShowsSuffixAlone' passed (0.0 seconds)
Test Case 'CaptureAgendaPresentationTests.testSummaryTable' started at 2026-11-29 14:22:49.097
Test Case 'CaptureAgendaPresentationTests.testSummaryTable' passed (0.0 seconds)
Test Case 'CaptureAgendaPresentationTests.testTitleRowCarriesDateAndSummary' started at 2026-11-29 14:22:49.098
Test Case 'CaptureAgendaPresentationTests.testTitleRowCarriesDateAndSummary' passed (0.0 seconds)
Test Case 'CaptureAgendaPresentationTests.testTitleRowNotesWhenNothingRunning' started at 2026-11-29 14:22:49.098
Test Case 'CaptureAgendaPresentationTests.testTitleRowNotesWhenNothingRunning' passed (0.0 seconds)
Test Case 'CaptureAgendaPresentationTests.testTitleShowsOffClockChipAfterWorkedSummary' started at 2026-11-29 14:22:49.098
Test Case 'CaptureAgendaPresentationTests.testTitleShowsOffClockChipAfterWorkedSummary' passed (0.0 seconds)
Test Case 'CaptureAgendaPresentationTests.testUnknownLogKindFoldsToGenericHeaderWithoutChip' started at 2026-11-29 14:22:49.099
Test Case 'CaptureAgendaPresentationTests.testUnknownLogKindFoldsToGenericHeaderWithoutChip' passed (0.0 seconds)
Test Case 'CaptureAgendaPresentationTests.testUnresolvedItemsRenderWarningRows' started at 2026-11-29 14:22:49.099
Test Case 'CaptureAgendaPresentationTests.testUnresolvedItemsRenderWarningRows' passed (0.0 seconds)
Test Suite 'CaptureAgendaPresentationTests' passed at 2026-11-29 14:22:49.099
	 Executed 54 tests, with 0 failures (0 unexpected) in 0.131 (0.131) seconds
Test Suite 'CaptureAgendaRefreshFilterTests' started at 2026-11-29 14:22:49.099
Test Case 'CaptureAgendaRefreshFilterTests.testRelevanceTable' started at 2026-11-29 14:22:49.099
Test Case 'CaptureAgendaRefreshFilterTests.testRelevanceTable' passed (0.0 seconds)
Test Case 'CaptureAgendaRefreshFilterTests.testVaultRootWithTrailingSlash' started at 2026-11-29 14:22:49.100
Test Case 'CaptureAgendaRefreshFilterTests.testVaultRootWithTrailingSlash' passed (0.0 seconds)
Test Suite 'CaptureAgendaRefreshFilterTests' passed at 2026-11-29 14:22:49.100
	 Executed 2 tests, with 0 failures (0 unexpected) in 0.001 (0.001) seconds
Test Suite 'CaptureAgendaRefreshStateTests' started at 2026-11-29 14:22:49.100
Test Case 'CaptureAgendaRefreshStateTests.testBeginDuringRefreshQueuesExactlyOneFollowUp' started at 2026-11-29 14:22:49.100
Test Case 'CaptureAgendaRefreshStateTests.testBeginDuringRefreshQueuesExactlyOneFollowUp' passed (0.0 seconds)
Test Case 'CaptureAgendaRefreshStateTests.testDateGuardTable' started at 2026-11-29 14:22:49.100
Test Case 'CaptureAgendaRefreshStateTests.testDateGuardTable' passed (0.001 seconds)
Test Case 'CaptureAgendaRefreshStateTests.testEndWithCurrentGenerationCompletes' started at 2026-11-29 14:22:49.101
Test Case 'CaptureAgendaRefreshStateTests.testEndWithCurrentGenerationCompletes' passed (0.0 seconds)
Test Case 'CaptureAgendaRefreshStateTests.testEndWithStaleGenerationDiscardsWithoutTouchingFlags' started at 2026-11-29 14:22:49.101
Test Case 'CaptureAgendaRefreshStateTests.testEndWithStaleGenerationDiscardsWithoutTouchingFlags' passed (0.0 seconds)
Test Case 'CaptureAgendaRefreshStateTests.testFirstBeginStartsRefresh' started at 2026-11-29 14:22:49.101
Test Case 'CaptureAgendaRefreshStateTests.testFirstBeginStartsRefresh' passed (0.0 seconds)
Test Case 'CaptureAgendaRefreshStateTests.testInvalidateInFlightKeepsBytesAndCapability' started at 2026-11-29 14:22:49.101
Test Case 'CaptureAgendaRefreshStateTests.testInvalidateInFlightKeepsBytesAndCapability' passed (0.0 seconds)
Test Case 'CaptureAgendaRefreshStateTests.testMissingDateIsNeverCurrent' started at 2026-11-29 14:22:49.101
Test Case 'CaptureAgendaRefreshStateTests.testMissingDateIsNeverCurrent' passed (0.0 seconds)
Test Case 'CaptureAgendaRefreshStateTests.testResetClearsBytesAndCapability' started at 2026-11-29 14:22:49.101
Test Case 'CaptureAgendaRefreshStateTests.testResetClearsBytesAndCapability' passed (0.0 seconds)
Test Suite 'CaptureAgendaRefreshStateTests' passed at 2026-11-29 14:22:49.101
	 Executed 8 tests, with 0 failures (0 unexpected) in 0.001 (0.001) seconds
Test Suite 'CaptureAgendaSnoozedTests' started at 2026-11-29 14:22:49.102
Test Case 'CaptureAgendaSnoozedTests.testAsleepCountdownAging' started at 2026-11-29 14:22:49.102
Test Case 'CaptureAgendaSnoozedTests.testAsleepCountdownAging' passed (0.003 seconds)
Test Case 'CaptureAgendaSnoozedTests.testBandRendersAfterStrip' started at 2026-11-29 14:22:49.104
Test Case 'CaptureAgendaSnoozedTests.testBandRendersAfterStrip' passed (0.005 seconds)
Test Case 'CaptureAgendaSnoozedTests.testBlockedOnlySummaryOmitsNextWake' started at 2026-11-29 14:22:49.109
Test Case 'CaptureAgendaSnoozedTests.testBlockedOnlySummaryOmitsNextWake' passed (0.001 seconds)
Test Case 'CaptureAgendaSnoozedTests.testBudgetAppendsSeparateAlarmCount' started at 2026-11-29 14:22:49.110
Test Case 'CaptureAgendaSnoozedTests.testBudgetAppendsSeparateAlarmCount' passed (0.001 seconds)
Test Case 'CaptureAgendaSnoozedTests.testExpandedSnoozedPinsAtFull' started at 2026-11-29 14:22:49.111
Test Case 'CaptureAgendaSnoozedTests.testExpandedSnoozedPinsAtFull' passed (0.002 seconds)
Test Case 'CaptureAgendaSnoozedTests.testFutureWokeNeverAccents' started at 2026-11-29 14:22:49.113
Test Case 'CaptureAgendaSnoozedTests.testFutureWokeNeverAccents' passed (0.001 seconds)
Test Case 'CaptureAgendaSnoozedTests.testInvalidTargetStaysNeutral' started at 2026-11-29 14:22:49.114
Test Case 'CaptureAgendaSnoozedTests.testInvalidTargetStaysNeutral' passed (0.001 seconds)
Test Case 'CaptureAgendaSnoozedTests.testMalformedWokeNeverAccents' started at 2026-11-29 14:22:49.115
Test Case 'CaptureAgendaSnoozedTests.testMalformedWokeNeverAccents' passed (0.001 seconds)
Test Case 'CaptureAgendaSnoozedTests.testMinuteRepaintRunsForSnoozeWithoutPomodoroCountdown' started at 2026-11-29 14:22:49.116
Test Case 'CaptureAgendaSnoozedTests.testMinuteRepaintRunsForSnoozeWithoutPomodoroCountdown' passed (0.001 seconds)
Test Case 'CaptureAgendaSnoozedTests.testNullableTimesStayNeutral' started at 2026-11-29 14:22:49.117
Test Case 'CaptureAgendaSnoozedTests.testNullableTimesStayNeutral' passed (0.001 seconds)
Test Case 'CaptureAgendaSnoozedTests.testOldBobWithoutSnoozedHasNoBand' started at 2026-11-29 14:22:49.117
Test Case 'CaptureAgendaSnoozedTests.testOldBobWithoutSnoozedHasNoBand' passed (0.002 seconds)
Test Case 'CaptureAgendaSnoozedTests.testPriorDaySnapshotHidesBand' started at 2026-11-29 14:22:49.119
Test Case 'CaptureAgendaSnoozedTests.testPriorDaySnapshotHidesBand' passed (0.001 seconds)
Test Case 'CaptureAgendaSnoozedTests.testSnoozeFoldsFirstBeforeGroups' started at 2026-11-29 14:22:49.120
Test Case 'CaptureAgendaSnoozedTests.testSnoozeFoldsFirstBeforeGroups' passed (0.002 seconds)
Test Case 'CaptureAgendaSnoozedTests.testSnoozedFixtureBuildsBandWithThreeRows' started at 2026-11-29 14:22:49.122
Test Case 'CaptureAgendaSnoozedTests.testSnoozedFixtureBuildsBandWithThreeRows' passed (0.002 seconds)
Test Case 'CaptureAgendaSnoozedTests.testSnoozedOnlySnapshotShowsBandWithoutBudgetOrGroups' started at 2026-11-29 14:22:49.124
Test Case 'CaptureAgendaSnoozedTests.testSnoozedOnlySnapshotShowsBandWithoutBudgetOrGroups' passed (0.001 seconds)
Test Case 'CaptureAgendaSnoozedTests.testSnoozedOnlyWithoutBudgetHasBandButNoCap' started at 2026-11-29 14:22:49.125
Test Case 'CaptureAgendaSnoozedTests.testSnoozedOnlyWithoutBudgetHasBandButNoCap' passed (0.001 seconds)
Test Case 'CaptureAgendaSnoozedTests.testSummaryPersistsAtTinyBudgets' started at 2026-11-29 14:22:49.126
Test Case 'CaptureAgendaSnoozedTests.testSummaryPersistsAtTinyBudgets' passed (0.002 seconds)
Test Case 'CaptureAgendaSnoozedTests.testSummaryShowsCountAndNextTime' started at 2026-11-29 14:22:49.128
Test Case 'CaptureAgendaSnoozedTests.testSummaryShowsCountAndNextTime' passed (0.001 seconds)
Test Case 'CaptureAgendaSnoozedTests.testUnknownStateStaysNeutral' started at 2026-11-29 14:22:49.129
Test Case 'CaptureAgendaSnoozedTests.testUnknownStateStaysNeutral' passed (0.001 seconds)
Test Case 'CaptureAgendaSnoozedTests.testWokeAccentAppearsInsideSixtyMinutes' started at 2026-11-29 14:22:49.130
Test Case 'CaptureAgendaSnoozedTests.testWokeAccentAppearsInsideSixtyMinutes' passed (0.001 seconds)
Test Case 'CaptureAgendaSnoozedTests.testWokeAccentExpiresAtSixtyMinutes' started at 2026-11-29 14:22:49.131
Test Case 'CaptureAgendaSnoozedTests.testWokeAccentExpiresAtSixtyMinutes' passed (0.001 seconds)
Test Case 'CaptureAgendaSnoozedTests.testWokeAccentJustBeforeExpiry' started at 2026-11-29 14:22:49.131
Test Case 'CaptureAgendaSnoozedTests.testWokeAccentJustBeforeExpiry' passed (0.001 seconds)
Test Case 'CaptureAgendaSnoozedTests.testWokeAccentSurvivesOneLineFold' started at 2026-11-29 14:22:49.132
Test Case 'CaptureAgendaSnoozedTests.testWokeAccentSurvivesOneLineFold' passed (0.001 seconds)
Test Suite 'CaptureAgendaSnoozedTests' passed at 2026-11-29 14:22:49.133
	 Executed 23 tests, with 0 failures (0 unexpected) in 0.031 (0.031) seconds
Test Suite 'CaptureAgendaVisibilityTests' started at 2026-11-29 14:22:49.133
Test Case 'CaptureAgendaVisibilityTests.testEachConditionHidesTheAgenda' started at 2026-11-29 14:22:49.133
Test Case 'CaptureAgendaVisibilityTests.testEachConditionHidesTheAgenda' passed (0.0 seconds)
Test Case 'CaptureAgendaVisibilityTests.testVisibleOnlyWhenEveryConditionHolds' started at 2026-11-29 14:22:49.133
Test Case 'CaptureAgendaVisibilityTests.testVisibleOnlyWhenEveryConditionHolds' passed (0.0 seconds)
Test Suite 'CaptureAgendaVisibilityTests' passed at 2026-11-29 14:22:49.133
	 Executed 2 tests, with 0 failures (0 unexpected) in 0.0 (0.0) seconds
Test Suite 'CaptureAliasTipDecodingTests' started at 2026-11-29 14:22:49.133
Test Case 'CaptureAliasTipDecodingTests.testAbsentKeyMarksLegacyBob' started at 2026-11-29 14:22:49.133
Test Case 'CaptureAliasTipDecodingTests.testAbsentKeyMarksLegacyBob' passed (0.0 seconds)
Test Case 'CaptureAliasTipDecodingTests.testAliasObjectDecodes' started at 2026-11-29 14:22:49.133
Test Case 'CaptureAliasTipDecodingTests.testAliasObjectDecodes' passed (0.1 seconds)
Test Case 'CaptureAliasTipDecodingTests.testExplicitNullMarksTipCapableBob' started at 2026-11-29 14:22:49.234
Test Case 'CaptureAliasTipDecodingTests.testExplicitNullMarksTipCapableBob' passed (0.0 seconds)
Test Case 'CaptureAliasTipDecodingTests.testExplicitNullRoundTripsThroughEncoder' started at 2026-11-29 14:22:49.234
Test Case 'CaptureAliasTipDecodingTests.testExplicitNullRoundTripsThroughEncoder' passed (0.001 seconds)
Test Case 'CaptureAliasTipDecodingTests.testHashItemStartRewriteFixtureDecodes' started at 2026-11-29 14:22:49.235
Test Case 'CaptureAliasTipDecodingTests.testHashItemStartRewriteFixtureDecodes' passed (0.0 seconds)
Test Case 'CaptureAliasTipDecodingTests.testHashItemStartTipFixtureDecodes' started at 2026-11-29 14:22:49.235
Test Case 'CaptureAliasTipDecodingTests.testHashItemStartTipFixtureDecodes' passed (0.0 seconds)
Test Case 'CaptureAliasTipDecodingTests.testLessonHosts' started at 2026-11-29 14:22:49.235
Test Case 'CaptureAliasTipDecodingTests.testLessonHosts' passed (0.0 seconds)
Test Case 'CaptureAliasTipDecodingTests.testTipObjectDecodesWithWherePhrase' started at 2026-11-29 14:22:49.235
Test Case 'CaptureAliasTipDecodingTests.testTipObjectDecodesWithWherePhrase' passed (0.1 seconds)
Test Case 'CaptureAliasTipDecodingTests.testTipWithoutWhereDecodesNilPhrase' started at 2026-11-29 14:22:49.336
Test Case 'CaptureAliasTipDecodingTests.testTipWithoutWhereDecodesNilPhrase' passed (0.1 seconds)
Test Case 'CaptureAliasTipDecodingTests.testUnknownTipIDDecodesAndMapsToNilLesson' started at 2026-11-29 14:22:49.436
Test Case 'CaptureAliasTipDecodingTests.testUnknownTipIDDecodesAndMapsToNilLesson' passed (0.0 seconds)
Test Suite 'CaptureAliasTipDecodingTests' passed at 2026-11-29 14:22:49.436
	 Executed 10 tests, with 0 failures (0 unexpected) in 0.303 (0.303) seconds
Test Suite 'CaptureAliasTipPresentationTests' started at 2026-11-29 14:22:49.436
Test Case 'CaptureAliasTipPresentationTests.testAccessibilitySentenceWithPhrase' started at 2026-11-29 14:22:49.436
Test Case 'CaptureAliasTipPresentationTests.testAccessibilitySentenceWithPhrase' passed (0.0 seconds)
Test Case 'CaptureAliasTipPresentationTests.testAccessibilitySentenceWithoutPhrase' started at 2026-11-29 14:22:49.437
Test Case 'CaptureAliasTipPresentationTests.testAccessibilitySentenceWithoutPhrase' passed (0.0 seconds)
Test Case 'CaptureAliasTipPresentationTests.testGlyphNamesCoverEveryWireCharacter' started at 2026-11-29 14:22:49.437
Test Case 'CaptureAliasTipPresentationTests.testGlyphNamesCoverEveryWireCharacter' passed (0.0 seconds)
Test Case 'CaptureAliasTipPresentationTests.testKeyShowsFirstKeyOnly' started at 2026-11-29 14:22:49.437
Test Case 'CaptureAliasTipPresentationTests.testKeyShowsFirstKeyOnly' passed (0.0 seconds)
Test Case 'CaptureAliasTipPresentationTests.testLeadAndHelpText' started at 2026-11-29 14:22:49.437
Test Case 'CaptureAliasTipPresentationTests.testLeadAndHelpText' passed (0.0 seconds)
Test Case 'CaptureAliasTipPresentationTests.testUnknownGlyphFallsBackToText' started at 2026-11-29 14:22:49.437
Test Case 'CaptureAliasTipPresentationTests.testUnknownGlyphFallsBackToText' passed (0.0 seconds)
Test Suite 'CaptureAliasTipPresentationTests' passed at 2026-11-29 14:22:49.437
	 Executed 6 tests, with 0 failures (0 unexpected) in 0.001 (0.001) seconds
Test Suite 'CaptureCaretGotoDecodingTests' started at 2026-11-29 14:22:49.437
Test Case 'CaptureCaretGotoDecodingTests.testFoundCaretGotoAndSharedRowDecode' started at 2026-11-29 14:22:49.437
Test Case 'CaptureCaretGotoDecodingTests.testFoundCaretGotoAndSharedRowDecode' passed (0.0 seconds)
Test Case 'CaptureCaretGotoDecodingTests.testMalformedOptionalGotoDoesNotDiscardParse' started at 2026-11-29 14:22:49.437
Test Case 'CaptureCaretGotoDecodingTests.testMalformedOptionalGotoDoesNotDiscardParse' passed (0.0 seconds)
Test Case 'CaptureCaretGotoDecodingTests.testOlderParseWithoutGotoAndUnknownStatusDecodeTolerantly' started at 2026-11-29 14:22:49.438
Test Case 'CaptureCaretGotoDecodingTests.testOlderParseWithoutGotoAndUnknownStatusDecodeTolerantly' passed (0.0 seconds)
Test Suite 'CaptureCaretGotoDecodingTests' passed at 2026-11-29 14:22:49.438
	 Executed 3 tests, with 0 failures (0 unexpected) in 0.001 (0.001) seconds
Test Suite 'CaptureClipPresentationTests' started at 2026-11-29 14:22:49.438
Test Case 'CaptureClipPresentationTests.testAttachmentHeadersCountFilesAndImages' started at 2026-11-29 14:22:49.438
Test Case 'CaptureClipPresentationTests.testAttachmentHeadersCountFilesAndImages' passed (0.001 seconds)
Test Case 'CaptureClipPresentationTests.testAttachmentHeadersCountVideosFromBobsKind' started at 2026-11-29 14:22:49.439
Test Case 'CaptureClipPresentationTests.testAttachmentHeadersCountVideosFromBobsKind' passed (0.001 seconds)
Test Case 'CaptureClipPresentationTests.testBatchItemsEachCarryTheirOwnClip' started at 2026-11-29 14:22:49.439
Test Case 'CaptureClipPresentationTests.testBatchItemsEachCarryTheirOwnClip' passed (0.0 seconds)
Test Case 'CaptureClipPresentationTests.testCommandHistoryShowsProviderWithoutAges' started at 2026-11-29 14:22:49.440
Test Case 'CaptureClipPresentationTests.testCommandHistoryShowsProviderWithoutAges' passed (0.001 seconds)
Test Case 'CaptureClipPresentationTests.testHistoryAttachmentEntryKeepsItsRows' started at 2026-11-29 14:22:49.440
Test Case 'CaptureClipPresentationTests.testHistoryAttachmentEntryKeepsItsRows' passed (0.1 seconds)
Test Case 'CaptureClipPresentationTests.testHistoryEntriesKeepBoundariesAndDividers' started at 2026-11-29 14:22:49.541
Test Case 'CaptureClipPresentationTests.testHistoryEntriesKeepBoundariesAndDividers' passed (0.001 seconds)
Test Case 'CaptureClipPresentationTests.testHistoryHeaderShowsProviderAndAges' started at 2026-11-29 14:22:49.542
Test Case 'CaptureClipPresentationTests.testHistoryHeaderShowsProviderAndAges' passed (0.101 seconds)
Test Case 'CaptureClipPresentationTests.testHumanBytesMatchesBobsOneDecimalBinaryUnits' started at 2026-11-29 14:22:49.642
Test Case 'CaptureClipPresentationTests.testHumanBytesMatchesBobsOneDecimalBinaryUnits' passed (0.0 seconds)
Test Case 'CaptureClipPresentationTests.testInlineAndLinesHeadersCarryBobsExactLines' started at 2026-11-29 14:22:49.643
Test Case 'CaptureClipPresentationTests.testInlineAndLinesHeadersCarryBobsExactLines' passed (0.001 seconds)
Test Case 'CaptureClipPresentationTests.testMalformedHistoryKeepsTodaysStrings' started at 2026-11-29 14:22:49.643
Test Case 'CaptureClipPresentationTests.testMalformedHistoryKeepsTodaysStrings' passed (0.0 seconds)
Test Case 'CaptureClipPresentationTests.testNilWithoutClip' started at 2026-11-29 14:22:49.644
Test Case 'CaptureClipPresentationTests.testNilWithoutClip' passed (0.0 seconds)
Test Case 'CaptureClipPresentationTests.testNotReadShowsAQuietPlaceholder' started at 2026-11-29 14:22:49.644
Test Case 'CaptureClipPresentationTests.testNotReadShowsAQuietPlaceholder' passed (0.0 seconds)
Test Case 'CaptureClipPresentationTests.testOldBobAttachmentJSONOmitsSizeBytes' started at 2026-11-29 14:22:49.644
Test Case 'CaptureClipPresentationTests.testOldBobAttachmentJSONOmitsSizeBytes' passed (0.0 seconds)
Test Case 'CaptureClipPresentationTests.testReportsClipDirectiveFollowsBobsSpans' started at 2026-11-29 14:22:49.645
Test Case 'CaptureClipPresentationTests.testReportsClipDirectiveFollowsBobsSpans' passed (0.001 seconds)
Test Case 'CaptureClipPresentationTests.testSnippetHeaderNamesTheDestination' started at 2026-11-29 14:22:49.645
Test Case 'CaptureClipPresentationTests.testSnippetHeaderNamesTheDestination' passed (0.0 seconds)
Test Case 'CaptureClipPresentationTests.testUnknownStructuredAttachmentWarningRendersBobsMessage' started at 2026-11-29 14:22:49.646
Test Case 'CaptureClipPresentationTests.testUnknownStructuredAttachmentWarningRendersBobsMessage' passed (0.0 seconds)
Test Case 'CaptureClipPresentationTests.testVideoDurationBadgeAndAccessibility' started at 2026-11-29 14:22:49.646
Test Case 'CaptureClipPresentationTests.testVideoDurationBadgeAndAccessibility' passed (0.0 seconds)
Test Suite 'CaptureClipPresentationTests' passed at 2026-11-29 14:22:49.646
	 Executed 17 tests, with 0 failures (0 unexpected) in 0.208 (0.208) seconds
Test Suite 'CaptureCloseTaskCommaAssistTests' started at 2026-11-29 14:22:49.646
Test Case 'CaptureCloseTaskCommaAssistTests.testDeclinesAfterCommaAndZero' started at 2026-11-29 14:22:49.646
Test Case 'CaptureCloseTaskCommaAssistTests.testDeclinesAfterCommaAndZero' passed (0.0 seconds)
Test Case 'CaptureCloseTaskCommaAssistTests.testDeclinesFirstDigitOfGroup' started at 2026-11-29 14:22:49.646
Test Case 'CaptureCloseTaskCommaAssistTests.testDeclinesFirstDigitOfGroup' passed (0.0 seconds)
Test Case 'CaptureCloseTaskCommaAssistTests.testDeclinesStaleSnapshotAndSelection' started at 2026-11-29 14:22:49.646
Test Case 'CaptureCloseTaskCommaAssistTests.testDeclinesStaleSnapshotAndSelection' passed (0.0 seconds)
Test Case 'CaptureCloseTaskCommaAssistTests.testDeclinesWithTenOrMoreLinks' started at 2026-11-29 14:22:49.646
Test Case 'CaptureCloseTaskCommaAssistTests.testDeclinesWithTenOrMoreLinks' passed (0.0 seconds)
Test Case 'CaptureCloseTaskCommaAssistTests.testDeclinesWithoutKnownCount' started at 2026-11-29 14:22:49.647
Test Case 'CaptureCloseTaskCommaAssistTests.testDeclinesWithoutKnownCount' passed (0.0 seconds)
Test Case 'CaptureCloseTaskCommaAssistTests.testDeclinesWithoutListSpan' started at 2026-11-29 14:22:49.647
Test Case 'CaptureCloseTaskCommaAssistTests.testDeclinesWithoutListSpan' passed (0.0 seconds)
Test Case 'CaptureCloseTaskCommaAssistTests.testDeclinesZeroAndNonDigits' started at 2026-11-29 14:22:49.647
Test Case 'CaptureCloseTaskCommaAssistTests.testDeclinesZeroAndNonDigits' passed (0.0 seconds)
Test Case 'CaptureCloseTaskCommaAssistTests.testExistingSnapshotsWithoutItemsKeepTheRunningGate' started at 2026-11-29 14:22:49.647
Test Case 'CaptureCloseTaskCommaAssistTests.testExistingSnapshotsWithoutItemsKeepTheRunningGate' passed (0.0 seconds)
Test Case 'CaptureCloseTaskCommaAssistTests.testInsertsCommaAfterCompleteNumber' started at 2026-11-29 14:22:49.647
Test Case 'CaptureCloseTaskCommaAssistTests.testInsertsCommaAfterCompleteNumber' passed (0.0 seconds)
Test Case 'CaptureCloseTaskCommaAssistTests.testInsertsCommaAfterInProgressNumber' started at 2026-11-29 14:22:49.647
Test Case 'CaptureCloseTaskCommaAssistTests.testInsertsCommaAfterInProgressNumber' passed (0.0 seconds)
Test Case 'CaptureCloseTaskCommaAssistTests.testInsertsCommaAfterParkNumber' started at 2026-11-29 14:22:49.647
Test Case 'CaptureCloseTaskCommaAssistTests.testInsertsCommaAfterParkNumber' passed (0.0 seconds)
Test Case 'CaptureCloseTaskCommaAssistTests.testInsertsCommaAtEndOfParkSpan' started at 2026-11-29 14:22:49.647
Test Case 'CaptureCloseTaskCommaAssistTests.testInsertsCommaAtEndOfParkSpan' passed (0.0 seconds)
Test Case 'CaptureCloseTaskCommaAssistTests.testInsertsCommaInDropSpan' started at 2026-11-29 14:22:49.647
Test Case 'CaptureCloseTaskCommaAssistTests.testInsertsCommaInDropSpan' passed (0.0 seconds)
Test Case 'CaptureCloseTaskCommaAssistTests.testInsertsCommaInLinkClose' started at 2026-11-29 14:22:49.648
Test Case 'CaptureCloseTaskCommaAssistTests.testInsertsCommaInLinkClose' passed (0.0 seconds)
Test Case 'CaptureCloseTaskCommaAssistTests.testInsertsCommaInMiddleOfList' started at 2026-11-29 14:22:49.648
Test Case 'CaptureCloseTaskCommaAssistTests.testInsertsCommaInMiddleOfList' passed (0.0 seconds)
Test Case 'CaptureCloseTaskCommaAssistTests.testInsertsCommaInNewTaskLinkClose' started at 2026-11-29 14:22:49.648
Test Case 'CaptureCloseTaskCommaAssistTests.testInsertsCommaInNewTaskLinkClose' passed (0.0 seconds)
Test Case 'CaptureCloseTaskCommaAssistTests.testInsertsCommaInsideCompleteSpan' started at 2026-11-29 14:22:49.648
Test Case 'CaptureCloseTaskCommaAssistTests.testInsertsCommaInsideCompleteSpan' passed (0.0 seconds)
Test Case 'CaptureCloseTaskCommaAssistTests.testInsertsCommaWithMultilineOffsets' started at 2026-11-29 14:22:49.648
Test Case 'CaptureCloseTaskCommaAssistTests.testInsertsCommaWithMultilineOffsets' passed (0.0 seconds)
Test Case 'CaptureCloseTaskCommaAssistTests.testInsertsPastCloseListsWithTheOpenEntryBound' started at 2026-11-29 14:22:49.648
Test Case 'CaptureCloseTaskCommaAssistTests.testInsertsPastCloseListsWithTheOpenEntryBound' passed (0.0 seconds)
Test Case 'CaptureCloseTaskCommaAssistTests.testIsArmed' started at 2026-11-29 14:22:49.648
Test Case 'CaptureCloseTaskCommaAssistTests.testIsArmed' passed (0.0 seconds)
Test Case 'CaptureCloseTaskCommaAssistTests.testMultibytePrefixConvertsUTF16CaretToUTF8' started at 2026-11-29 14:22:49.648
Test Case 'CaptureCloseTaskCommaAssistTests.testMultibytePrefixConvertsUTF16CaretToUTF8' passed (0.0 seconds)
Test Case 'CaptureCloseTaskCommaAssistTests.testPastBlockAndWorkLogNumbersAreNotCloseLists' started at 2026-11-29 14:22:49.648
Test Case 'CaptureCloseTaskCommaAssistTests.testPastBlockAndWorkLogNumbersAreNotCloseLists' passed (0.0 seconds)
Test Case 'CaptureCloseTaskCommaAssistTests.testPastCloseListsDeclineWhenTheirBoundIsUnknownOrMultiDigit' started at 2026-11-29 14:22:49.649
Test Case 'CaptureCloseTaskCommaAssistTests.testPastCloseListsDeclineWhenTheirBoundIsUnknownOrMultiDigit' passed (0.0 seconds)
Test Case 'CaptureCloseTaskCommaAssistTests.testRoutesMixedDraftListsByTheirOwningItem' started at 2026-11-29 14:22:49.649
Test Case 'CaptureCloseTaskCommaAssistTests.testRoutesMixedDraftListsByTheirOwningItem' passed (0.0 seconds)
Test Case 'CaptureCloseTaskCommaAssistTests.testSizedCloseNeverSplitsSizeDigitsButKeepsSelectionAssist' started at 2026-11-29 14:22:49.649
Test Case 'CaptureCloseTaskCommaAssistTests.testSizedCloseNeverSplitsSizeDigitsButKeepsSelectionAssist' passed (0.0 seconds)
Test Case 'CaptureCloseTaskCommaAssistTests.testSnapshotInitUsesCaptureParseItemRangesAndFallback' started at 2026-11-29 14:22:49.649
Test Case 'CaptureCloseTaskCommaAssistTests.testSnapshotInitUsesCaptureParseItemRangesAndFallback' passed (0.001 seconds)
Test Suite 'CaptureCloseTaskCommaAssistTests' passed at 2026-11-29 14:22:49.650
	 Executed 26 tests, with 0 failures (0 unexpected) in 0.004 (0.004) seconds
Test Suite 'CaptureCompletionMenuTests' started at 2026-11-29 14:22:49.650
Test Case 'CaptureCompletionMenuTests.testDisabledReasonAndRefusedConsumeAcceptance' started at 2026-11-29 14:22:49.650
Test Case 'CaptureCompletionMenuTests.testDisabledReasonAndRefusedConsumeAcceptance' passed (0.0 seconds)
Test Case 'CaptureCompletionMenuTests.testDrawerMenuHonorsNoneAndOtherwiseSelectsTheBestFirstRow' started at 2026-11-29 14:22:49.650
Test Case 'CaptureCompletionMenuTests.testDrawerMenuHonorsNoneAndOtherwiseSelectsTheBestFirstRow' passed (0.0 seconds)
Test Case 'CaptureCompletionMenuTests.testEmptyCandidateListStaysUnselected' started at 2026-11-29 14:22:49.650
Test Case 'CaptureCompletionMenuTests.testEmptyCandidateListStaysUnselected' passed (0.0 seconds)
Test Case 'CaptureCompletionMenuTests.testEmptyQueryPomodoroSuggestionWinsOverFirstRow' started at 2026-11-29 14:22:49.650
Test Case 'CaptureCompletionMenuTests.testEmptyQueryPomodoroSuggestionWinsOverFirstRow' passed (0.0 seconds)
Test Case 'CaptureCompletionMenuTests.testNoneOpensWithoutASelectedRow' started at 2026-11-29 14:22:49.650
Test Case 'CaptureCompletionMenuTests.testNoneOpensWithoutASelectedRow' passed (0.0 seconds)
Test Case 'CaptureCompletionMenuTests.testNoneWinsOverAPomodoroSuggestion' started at 2026-11-29 14:22:49.650
Test Case 'CaptureCompletionMenuTests.testNoneWinsOverAPomodoroSuggestion' passed (0.0 seconds)
Test Case 'CaptureCompletionMenuTests.testOmittedInitialSelectionSelectsTheFirstRow' started at 2026-11-29 14:22:49.650
Test Case 'CaptureCompletionMenuTests.testOmittedInitialSelectionSelectsTheFirstRow' passed (0.0 seconds)
Test Case 'CaptureCompletionMenuTests.testPastSegmentPickerKeepsBobsTimelineOrder' started at 2026-11-29 14:22:49.650
Test Case 'CaptureCompletionMenuTests.testPastSegmentPickerKeepsBobsTimelineOrder' passed (0.0 seconds)
Test Case 'CaptureCompletionMenuTests.testUnselectedFooterHintMatchesTheParentMenuCopy' started at 2026-11-29 14:22:49.651
Test Case 'CaptureCompletionMenuTests.testUnselectedFooterHintMatchesTheParentMenuCopy' passed (0.1 seconds)
Test Suite 'CaptureCompletionMenuTests' passed at 2026-11-29 14:22:49.751
	 Executed 9 tests, with 0 failures (0 unexpected) in 0.101 (0.101) seconds
Test Suite 'CaptureDirectiveWireTests' started at 2026-11-29 14:22:49.751
Test Case 'CaptureDirectiveWireTests.testBareDirectiveMenuOpensWithoutSelectionAndKeepsBobsOrderAndCopy' started at 2026-11-29 14:22:49.751
Test Case 'CaptureDirectiveWireTests.testBareDirectiveMenuOpensWithoutSelectionAndKeepsBobsOrderAndCopy' passed (0.001 seconds)
Test Case 'CaptureDirectiveWireTests.testBareHashOpensTheTypeMenuWithoutSelectionButTypedHashDoesNot' started at 2026-11-29 14:22:49.752
Test Case 'CaptureDirectiveWireTests.testBareHashOpensTheTypeMenuWithoutSelectionButTypedHashDoesNot' passed (0.0 seconds)
Test Case 'CaptureDirectiveWireTests.testBareSigilsParseAsIncompleteMarkersWithoutADirective' started at 2026-11-29 14:22:49.752
Test Case 'CaptureDirectiveWireTests.testBareSigilsParseAsIncompleteMarkersWithoutADirective' passed (0.0 seconds)
Test Case 'CaptureDirectiveWireTests.testCompletionGrammarStaysObservableWhenMissingLowerOrHigher' started at 2026-11-29 14:22:49.752
Test Case 'CaptureDirectiveWireTests.testCompletionGrammarStaysObservableWhenMissingLowerOrHigher' passed (0.0 seconds)
Test Case 'CaptureDirectiveWireTests.testCurrentWireModelsRoundTripThroughCodable' started at 2026-11-29 14:22:49.753
Test Case 'CaptureDirectiveWireTests.testCurrentWireModelsRoundTripThroughCodable' passed (0.002 seconds)
Test Case 'CaptureDirectiveWireTests.testDirectiveCompletionRangesAreUTF8OffsetsPastMultibyteText' started at 2026-11-29 14:22:49.755
Test Case 'CaptureDirectiveWireTests.testDirectiveCompletionRangesAreUTF8OffsetsPastMultibyteText' passed (0.0 seconds)
Test Case 'CaptureDirectiveWireTests.testDirectiveRowsDecodeWithoutTaskOrRouteFields' started at 2026-11-29 14:22:49.755
Test Case 'CaptureDirectiveWireTests.testDirectiveRowsDecodeWithoutTaskOrRouteFields' passed (0.0 seconds)
Test Case 'CaptureDirectiveWireTests.testDirectiveSpanRangesAreUTF8OffsetsPastMultibyteText' started at 2026-11-29 14:22:49.756
Test Case 'CaptureDirectiveWireTests.testDirectiveSpanRangesAreUTF8OffsetsPastMultibyteText' passed (0.0 seconds)
Test Case 'CaptureDirectiveWireTests.testDisabledDirectiveRowsCarryBobsReasonAndAnEmptyReplacement' started at 2026-11-29 14:22:49.756
Test Case 'CaptureDirectiveWireTests.testDisabledDirectiveRowsCarryBobsReasonAndAnEmptyReplacement' passed (0.001 seconds)
Test Case 'CaptureDirectiveWireTests.testEscapedAndLiteralPercentProduceNoDirectiveSpans' started at 2026-11-29 14:22:49.757
Test Case 'CaptureDirectiveWireTests.testEscapedAndLiteralPercentProduceNoDirectiveSpans' passed (0.0 seconds)
Test Case 'CaptureDirectiveWireTests.testGlobalDestinationDecodesWithoutModeOrBlockID' started at 2026-11-29 14:22:49.757
Test Case 'CaptureDirectiveWireTests.testGlobalDestinationDecodesWithoutModeOrBlockID' passed (0.0 seconds)
Test Case 'CaptureDirectiveWireTests.testGlobalDestinationIsRouteOnly' started at 2026-11-29 14:22:49.757
Test Case 'CaptureDirectiveWireTests.testGlobalDestinationIsRouteOnly' passed (0.0 seconds)
Test Case 'CaptureDirectiveWireTests.testGlobalRouteCaptureDecodesBatchWithRouteOnlyDestination' started at 2026-11-29 14:22:49.757
Test Case 'CaptureDirectiveWireTests.testGlobalRouteCaptureDecodesBatchWithRouteOnlyDestination' passed (0.001 seconds)
Test Case 'CaptureDirectiveWireTests.testGlobalRouteClipCombinesRouteAndDirectiveSpans' started at 2026-11-29 14:22:49.758
Test Case 'CaptureDirectiveWireTests.testGlobalRouteClipCombinesRouteAndDirectiveSpans' passed (0.0 seconds)
Test Case 'CaptureDirectiveWireTests.testIncompleteMarkerRefusalsKeepBobsCodesAndCopy' started at 2026-11-29 14:22:49.758
Test Case 'CaptureDirectiveWireTests.testIncompleteMarkerRefusalsKeepBobsCodesAndCopy' passed (0.0 seconds)
Test Case 'CaptureDirectiveWireTests.testLaterBatchItemDirectiveSpanIsTopLevel' started at 2026-11-29 14:22:49.759
Test Case 'CaptureDirectiveWireTests.testLaterBatchItemDirectiveSpanIsTopLevel' passed (0.0 seconds)
Test Case 'CaptureDirectiveWireTests.testListenRowIsDisabledUntilACommandIsConfigured' started at 2026-11-29 14:22:49.759
Test Case 'CaptureDirectiveWireTests.testListenRowIsDisabledUntilACommandIsConfigured' passed (0.001 seconds)
Test Case 'CaptureDirectiveWireTests.testNamedDirectivesDecodeTheirNameAndCount' started at 2026-11-29 14:22:49.760
Test Case 'CaptureDirectiveWireTests.testNamedDirectivesDecodeTheirNameAndCount' passed (0.001 seconds)
Test Case 'CaptureDirectiveWireTests.testNonDirectivePercentSitesReportNoContext' started at 2026-11-29 14:22:49.761
Test Case 'CaptureDirectiveWireTests.testNonDirectivePercentSitesReportNoContext' passed (0.0 seconds)
Test Case 'CaptureDirectiveWireTests.testParseGrammarStaysObservableWhenMissingLowerOrHigher' started at 2026-11-29 14:22:49.761
Test Case 'CaptureDirectiveWireTests.testParseGrammarStaysObservableWhenMissingLowerOrHigher' passed (0.0 seconds)
Test Case 'CaptureDirectiveWireTests.testPomodoroNoteRefusalExplainsTheMissingPomodoro' started at 2026-11-29 14:22:49.761
Test Case 'CaptureDirectiveWireTests.testPomodoroNoteRefusalExplainsTheMissingPomodoro' passed (0.0 seconds)
Test Case 'CaptureDirectiveWireTests.testRealBobDirectiveFixturesMeetGrammarGate' started at 2026-11-29 14:22:49.761
Test Case 'CaptureDirectiveWireTests.testRealBobDirectiveFixturesMeetGrammarGate' passed (0.006 seconds)
Test Case 'CaptureDirectiveWireTests.testTemplateCaptureDecodesRowsWithoutTemplateHeader' started at 2026-11-29 14:22:49.767
Test Case 'CaptureDirectiveWireTests.testTemplateCaptureDecodesRowsWithoutTemplateHeader' passed (0.001 seconds)
Test Case 'CaptureDirectiveWireTests.testTemplateMetadataUsesDirectiveRangeAndLine' started at 2026-11-29 14:22:49.768
Test Case 'CaptureDirectiveWireTests.testTemplateMetadataUsesDirectiveRangeAndLine' passed (0.001 seconds)
Test Case 'CaptureDirectiveWireTests.testTemplateWithoutRowsAndWithClipKeepBobsRefusals' started at 2026-11-29 14:22:49.769
Test Case 'CaptureDirectiveWireTests.testTemplateWithoutRowsAndWithClipKeepBobsRefusals' passed (0.001 seconds)
Test Case 'CaptureDirectiveWireTests.testTypedDirectivePrefixKeepsTheDefaultSelection' started at 2026-11-29 14:22:49.770
Test Case 'CaptureDirectiveWireTests.testTypedDirectivePrefixKeepsTheDefaultSelection' passed (0.001 seconds)
Test Case 'CaptureDirectiveWireTests.testUnknownDirectiveKeepsItsSpanWithoutAName' started at 2026-11-29 14:22:49.771
Test Case 'CaptureDirectiveWireTests.testUnknownDirectiveKeepsItsSpanWithoutAName' passed (0.101 seconds)
Test Case 'CaptureDirectiveWireTests.testUnknownInitialSelectionKeepsTheDefaultSelection' started at 2026-11-29 14:22:49.871
Test Case 'CaptureDirectiveWireTests.testUnknownInitialSelectionKeepsTheDefaultSelection' passed (0.0 seconds)
Test Suite 'CaptureDirectiveWireTests' passed at 2026-11-29 14:22:49.872
	 Executed 28 tests, with 0 failures (0 unexpected) in 0.12 (0.12) seconds
Test Suite 'CaptureDrawerAnnotationTests' started at 2026-11-29 14:22:49.872
Test Case 'CaptureDrawerAnnotationTests.testAnnotationDecodesFullAndPartialPayloads' started at 2026-11-29 14:22:49.872
Test Case 'CaptureDrawerAnnotationTests.testAnnotationDecodesFullAndPartialPayloads' passed (0.001 seconds)
Test Case 'CaptureDrawerAnnotationTests.testDrawerHeaderBranchIsKeyedOnlyOnTheAnnotation' started at 2026-11-29 14:22:49.872
Test Case 'CaptureDrawerAnnotationTests.testDrawerHeaderBranchIsKeyedOnlyOnTheAnnotation' passed (0.0 seconds)
Test Case 'CaptureDrawerAnnotationTests.testDrawerMarkersAndVerbatimUnicodeTitles' started at 2026-11-29 14:22:49.872
Test Case 'CaptureDrawerAnnotationTests.testDrawerMarkersAndVerbatimUnicodeTitles' passed (0.001 seconds)
Test Case 'CaptureDrawerAnnotationTests.testGeneratedDrawerFixturesReachTaskAndPomodoroRowsWithoutChangingRows' started at 2026-11-29 14:22:49.873
Test Case 'CaptureDrawerAnnotationTests.testGeneratedDrawerFixturesReachTaskAndPomodoroRowsWithoutChangingRows' passed (0.01 seconds)
Test Case 'CaptureDrawerAnnotationTests.testMalformedAnnotationDoesNotDiscardItsLine' started at 2026-11-29 14:22:49.882
Test Case 'CaptureDrawerAnnotationTests.testMalformedAnnotationDoesNotDiscardItsLine' passed (0.0 seconds)
Test Case 'CaptureDrawerAnnotationTests.testSummaryMarkerIsOptionalTolerantAndUnknownSafe' started at 2026-11-29 14:22:49.883
Test Case 'CaptureDrawerAnnotationTests.testSummaryMarkerIsOptionalTolerantAndUnknownSafe' passed (0.0 seconds)
Test Case 'CaptureDrawerAnnotationTests.testTransferAndMergeInDrawerLabelsPreserveVerbatimCase' started at 2026-11-29 14:22:49.883
Test Case 'CaptureDrawerAnnotationTests.testTransferAndMergeInDrawerLabelsPreserveVerbatimCase' passed (0.004 seconds)
Test Suite 'CaptureDrawerAnnotationTests' passed at 2026-11-29 14:22:49.887
	 Executed 7 tests, with 0 failures (0 unexpected) in 0.015 (0.015) seconds
Test Suite 'CaptureDrawerTextSpanTests' started at 2026-11-29 14:22:49.887
Test Case 'CaptureDrawerTextSpanTests.testDrawerSpansPreserveBobUtf8RangesAndCaretEdges' started at 2026-11-29 14:22:49.887
Test Case 'CaptureDrawerTextSpanTests.testDrawerSpansPreserveBobUtf8RangesAndCaretEdges' passed (0.0 seconds)
Test Case 'CaptureDrawerTextSpanTests.testEmptySkeletonIgnoresUnrelatedSpans' started at 2026-11-29 14:22:49.887
Test Case 'CaptureDrawerTextSpanTests.testEmptySkeletonIgnoresUnrelatedSpans' passed (0.0 seconds)
Test Case 'CaptureDrawerTextSpanTests.testEmptySkeletonNeedsTwoMarkersAndAPlaceholderAroundTheCaret' started at 2026-11-29 14:22:49.887
Test Case 'CaptureDrawerTextSpanTests.testEmptySkeletonNeedsTwoMarkersAndAPlaceholderAroundTheCaret' passed (0.0 seconds)
Test Case 'CaptureDrawerTextSpanTests.testEmptySkeletonRejectsMisplacedCaret' started at 2026-11-29 14:22:49.887
Test Case 'CaptureDrawerTextSpanTests.testEmptySkeletonRejectsMisplacedCaret' passed (0.0 seconds)
Test Case 'CaptureDrawerTextSpanTests.testEmptySkeletonRejectsMissingPlaceholder' started at 2026-11-29 14:22:49.888
Test Case 'CaptureDrawerTextSpanTests.testEmptySkeletonRejectsMissingPlaceholder' passed (0.0 seconds)
Test Case 'CaptureDrawerTextSpanTests.testEmptySkeletonRejectsNonemptyTitle' started at 2026-11-29 14:22:49.888
Test Case 'CaptureDrawerTextSpanTests.testEmptySkeletonRejectsNonemptyTitle' passed (0.0 seconds)
Test Suite 'CaptureDrawerTextSpanTests' passed at 2026-11-29 14:22:49.888
	 Executed 6 tests, with 0 failures (0 unexpected) in 0.001 (0.001) seconds
Test Suite 'CaptureEditWriteTests' started at 2026-11-29 14:22:49.888
Test Case 'CaptureEditWriteTests.testBurstIncludingSeparator' started at 2026-11-29 14:22:49.888
Test Case 'CaptureEditWriteTests.testBurstIncludingSeparator' passed (0.0 seconds)
Test Case 'CaptureEditWriteTests.testInPlaceReplacement' started at 2026-11-29 14:22:49.888
Test Case 'CaptureEditWriteTests.testInPlaceReplacement' passed (0.0 seconds)
Test Case 'CaptureEditWriteTests.testInsertionIntoEmptyDraft' started at 2026-11-29 14:22:49.888
Test Case 'CaptureEditWriteTests.testInsertionIntoEmptyDraft' passed (0.0 seconds)
Test Case 'CaptureEditWriteTests.testMultiBytePrefixUsesUTF8Offsets' started at 2026-11-29 14:22:49.888
Test Case 'CaptureEditWriteTests.testMultiBytePrefixUsesUTF8Offsets' passed (0.0 seconds)
Test Case 'CaptureEditWriteTests.testPeriodAliasRewriteWritesTheCaretSeparator' started at 2026-11-29 14:22:49.888
Test Case 'CaptureEditWriteTests.testPeriodAliasRewriteWritesTheCaretSeparator' passed (0.0 seconds)
Test Case 'CaptureEditWriteTests.testPureDeletionWritesNothing' started at 2026-11-29 14:22:49.888
Test Case 'CaptureEditWriteTests.testPureDeletionWritesNothing' passed (0.0 seconds)
Test Case 'CaptureEditWriteTests.testSeparatorMembership' started at 2026-11-29 14:22:49.888
Test Case 'CaptureEditWriteTests.testSeparatorMembership' passed (0.0 seconds)
Test Case 'CaptureEditWriteTests.testTypedParentTaskAliasPlusCountsAsWritten' started at 2026-11-29 14:22:49.888
Test Case 'CaptureEditWriteTests.testTypedParentTaskAliasPlusCountsAsWritten' passed (0.0 seconds)
Test Case 'CaptureEditWriteTests.testTypedSeparator' started at 2026-11-29 14:22:49.889
Test Case 'CaptureEditWriteTests.testTypedSeparator' passed (0.0 seconds)
Test Case 'CaptureEditWriteTests.testUnchangedDraftWritesNothing' started at 2026-11-29 14:22:49.889
Test Case 'CaptureEditWriteTests.testUnchangedDraftWritesNothing' passed (0.1 seconds)
Test Suite 'CaptureEditWriteTests' passed at 2026-11-29 14:22:49.989
	 Executed 10 tests, with 0 failures (0 unexpected) in 0.101 (0.101) seconds
Test Suite 'CaptureEqualsGestureTests' started at 2026-11-29 14:22:49.989
Test Case 'CaptureEqualsGestureTests.testEarlierSecondNeverQualifies' started at 2026-11-29 14:22:49.989
Test Case 'CaptureEqualsGestureTests.testEarlierSecondNeverQualifies' passed (0.0 seconds)
Test Case 'CaptureEqualsGestureTests.testFastSecondAtTheWindowBoundary' started at 2026-11-29 14:22:49.989
Test Case 'CaptureEqualsGestureTests.testFastSecondAtTheWindowBoundary' passed (0.1 seconds)
Test Case 'CaptureEqualsGestureTests.testRepeatsNeverQualify' started at 2026-11-29 14:22:50.089
Test Case 'CaptureEqualsGestureTests.testRepeatsNeverQualify' passed (0.0 seconds)
Test Case 'CaptureEqualsGestureTests.testSynthesizedZeroTimestampsNeverQualify' started at 2026-11-29 14:22:50.090
Test Case 'CaptureEqualsGestureTests.testSynthesizedZeroTimestampsNeverQualify' passed (0.0 seconds)
Test Case 'CaptureEqualsGestureTests.testWindowIs350Milliseconds' started at 2026-11-29 14:22:50.090
Test Case 'CaptureEqualsGestureTests.testWindowIs350Milliseconds' passed (0.0 seconds)
Test Suite 'CaptureEqualsGestureTests' passed at 2026-11-29 14:22:50.090
	 Executed 5 tests, with 0 failures (0 unexpected) in 0.101 (0.101) seconds
Test Suite 'CaptureGmailDecodingTests' started at 2026-11-29 14:22:50.090
Test Case 'CaptureGmailDecodingTests.testDryRunFixtureReportsPerItemGmailPreviewLine' started at 2026-11-29 14:22:50.090
Test Case 'CaptureGmailDecodingTests.testDryRunFixtureReportsPerItemGmailPreviewLine' passed (0.001 seconds)
Test Case 'CaptureGmailDecodingTests.testGmailPeekRunsOnItsOwnLaneAndDecodesJSON' started at 2026-11-29 14:22:50.091
Test Case 'CaptureGmailDecodingTests.testGmailPeekRunsOnItsOwnLaneAndDecodesJSON' passed (0.022 seconds)
Test Case 'CaptureGmailDecodingTests.testGmailPeekUnsupportedCommandIsRememberedForThisBobIdentity' started at 2026-11-29 14:22:50.113
Test Case 'CaptureGmailDecodingTests.testGmailPeekUnsupportedCommandIsRememberedForThisBobIdentity' passed (0.018 seconds)
Test Case 'CaptureGmailDecodingTests.testGmailUrlPaintsExactlyLikeRefUrl' started at 2026-11-29 14:22:50.131
Test Case 'CaptureGmailDecodingTests.testGmailUrlPaintsExactlyLikeRefUrl' passed (0.0 seconds)
Test Case 'CaptureGmailDecodingTests.testKnownSpanKeepsThreadKeyTitleAndVerdict' started at 2026-11-29 14:22:50.131
Test Case 'CaptureGmailDecodingTests.testKnownSpanKeepsThreadKeyTitleAndVerdict' passed (0.001 seconds)
Test Case 'CaptureGmailDecodingTests.testOlderDryRunWithoutGmailDecodesAsEmpty' started at 2026-11-29 14:22:50.132
Test Case 'CaptureGmailDecodingTests.testOlderDryRunWithoutGmailDecodesAsEmpty' passed (0.0 seconds)
Test Case 'CaptureGmailDecodingTests.testOlderSpanWithoutGmailFieldsDecodesAsNil' started at 2026-11-29 14:22:50.132
Test Case 'CaptureGmailDecodingTests.testOlderSpanWithoutGmailFieldsDecodesAsNil' passed (0.0 seconds)
Test Case 'CaptureGmailDecodingTests.testParseFixtureReportsGmailUrlSpanWithThreadKeyAndVerdict' started at 2026-11-29 14:22:50.132
Test Case 'CaptureGmailDecodingTests.testParseFixtureReportsGmailUrlSpanWithThreadKeyAndVerdict' passed (0.0 seconds)
Test Case 'CaptureGmailDecodingTests.testPeekResolvedFixtureDecodesSubjectSenderAndMessage' started at 2026-11-29 14:22:50.133
Test Case 'CaptureGmailDecodingTests.testPeekResolvedFixtureDecodesSubjectSenderAndMessage' passed (0.0 seconds)
Test Case 'CaptureGmailDecodingTests.testPeekUnresolvableFixtureKeepsOfflineLine' started at 2026-11-29 14:22:50.133
Test Case 'CaptureGmailDecodingTests.testPeekUnresolvableFixtureKeepsOfflineLine' passed (0.0 seconds)
Test Case 'CaptureGmailDecodingTests.testUnsupportedPeekFailureMatchesClapSpelling' started at 2026-11-29 14:22:50.133
Test Case 'CaptureGmailDecodingTests.testUnsupportedPeekFailureMatchesClapSpelling' passed (0.0 seconds)
Test Suite 'CaptureGmailDecodingTests' passed at 2026-11-29 14:22:50.133
	 Executed 11 tests, with 0 failures (0 unexpected) in 0.043 (0.043) seconds
Test Suite 'CaptureGrammarGateTests' started at 2026-11-29 14:22:50.133
Test Case 'CaptureGrammarGateTests.testBlockedMessageIsThePrescribedCopy' started at 2026-11-29 14:22:50.133
Test Case 'CaptureGrammarGateTests.testBlockedMessageIsThePrescribedCopy' passed (0.0 seconds)
Test Case 'CaptureGrammarGateTests.testGrammarFiveSplitAndMergeModesKeepBobNeeds' started at 2026-11-29 14:22:50.134
Test Case 'CaptureGrammarGateTests.testGrammarFiveSplitAndMergeModesKeepBobNeeds' passed (0.0 seconds)
Test Case 'CaptureGrammarGateTests.testMinimumAndHigherRevisionsAreCompatible' started at 2026-11-29 14:22:50.134
Test Case 'CaptureGrammarGateTests.testMinimumAndHigherRevisionsAreCompatible' passed (0.0 seconds)
Test Case 'CaptureGrammarGateTests.testMissingAndLowerRevisionsAreIncompatible' started at 2026-11-29 14:22:50.134
Test Case 'CaptureGrammarGateTests.testMissingAndLowerRevisionsAreIncompatible' passed (0.0 seconds)
Test Suite 'CaptureGrammarGateTests' passed at 2026-11-29 14:22:50.134
	 Executed 4 tests, with 0 failures (0 unexpected) in 0.001 (0.001) seconds
Test Suite 'CaptureInboxRouteClientTests' started at 2026-11-29 14:22:50.134
Test Case 'CaptureInboxRouteClientTests.testAnswersEmitRepeatedFlagsBeforeDelimiter' started at 2026-11-29 14:22:50.134
Test Case 'CaptureInboxRouteClientTests.testAnswersEmitRepeatedFlagsBeforeDelimiter' passed (0.011 seconds)
Test Case 'CaptureInboxRouteClientTests.testAnswersWithoutCapabilityThrow' started at 2026-11-29 14:22:50.145
Test Case 'CaptureInboxRouteClientTests.testAnswersWithoutCapabilityThrow' passed (0.001 seconds)
Test Case 'CaptureInboxRouteClientTests.testEmptyKeyThrows' started at 2026-11-29 14:22:50.145
Test Case 'CaptureInboxRouteClientTests.testEmptyKeyThrows' passed (0.001 seconds)
Test Case 'CaptureInboxRouteClientTests.testExactGuardRejectionRetriesOnceAndCachesByIdentity' started at 2026-11-29 14:22:50.146
Test Case 'CaptureInboxRouteClientTests.testExactGuardRejectionRetriesOnceAndCachesByIdentity' passed (0.027 seconds)
Test Case 'CaptureInboxRouteClientTests.testExecutableReplacementInvalidatesCachedGuardRejection' started at 2026-11-29 14:22:50.173
Test Case 'CaptureInboxRouteClientTests.testExecutableReplacementInvalidatesCachedGuardRejection' passed (0.122 seconds)
Test Case 'CaptureInboxRouteClientTests.testRememberedCapabilitySendsGuardWithoutPreviewFlag' started at 2026-11-29 14:22:50.295
Test Case 'CaptureInboxRouteClientTests.testRememberedCapabilitySendsGuardWithoutPreviewFlag' passed (0.037 seconds)
Test Case 'CaptureInboxRouteClientTests.testRequireGuardWithCapabilitySendsGuardFlag' started at 2026-11-29 14:22:50.332
Test Case 'CaptureInboxRouteClientTests.testRequireGuardWithCapabilitySendsGuardFlag' passed (0.009 seconds)
Test Case 'CaptureInboxRouteClientTests.testRequireGuardWithoutCapabilitySendsNoGuardFlag' started at 2026-11-29 14:22:50.341
Test Case 'CaptureInboxRouteClientTests.testRequireGuardWithoutCapabilitySendsNoGuardFlag' passed (0.009 seconds)
Test Case 'CaptureInboxRouteClientTests.testStructuredRefusalsAreNeverRetried' started at 2026-11-29 14:22:50.350
Test Case 'CaptureInboxRouteClientTests.testStructuredRefusalsAreNeverRetried' passed (0.024 seconds)
Test Suite 'CaptureInboxRouteClientTests' passed at 2026-11-29 14:22:50.374
	 Executed 9 tests, with 0 failures (0 unexpected) in 0.24 (0.24) seconds
Test Suite 'CaptureInboxRouteDecodingTests' started at 2026-11-29 14:22:50.374
Test Case 'CaptureInboxRouteDecodingTests.testChoiceRequiredRefusalCarriesCandidatesAndDestinations' started at 2026-11-29 14:22:50.374
Test Case 'CaptureInboxRouteDecodingTests.testChoiceRequiredRefusalCarriesCandidatesAndDestinations' passed (0.001 seconds)
Test Case 'CaptureInboxRouteDecodingTests.testKeptSuccessDecodesKeepAnswer' started at 2026-11-29 14:22:50.375
Test Case 'CaptureInboxRouteDecodingTests.testKeptSuccessDecodesKeepAnswer' passed (0.001 seconds)
Test Case 'CaptureInboxRouteDecodingTests.testMalformedCandidateRowDegradesThatRowButKeepsTheCapture' started at 2026-11-29 14:22:50.375
Test Case 'CaptureInboxRouteDecodingTests.testMalformedCandidateRowDegradesThatRowButKeepsTheCapture' passed (0.0 seconds)
Test Case 'CaptureInboxRouteDecodingTests.testMalformedInboxRouteDegradesToNil' started at 2026-11-29 14:22:50.376
Test Case 'CaptureInboxRouteDecodingTests.testMalformedInboxRouteDegradesToNil' passed (0.0 seconds)
Test Case 'CaptureInboxRouteDecodingTests.testMovedSuccessDecodesAnswerAndLanding' started at 2026-11-29 14:22:50.376
Test Case 'CaptureInboxRouteDecodingTests.testMovedSuccessDecodesAnswerAndLanding' passed (0.001 seconds)
Test Case 'CaptureInboxRouteDecodingTests.testOldBobWithoutInboxRouteDecodesAsNil' started at 2026-11-29 14:22:50.376
Test Case 'CaptureInboxRouteDecodingTests.testOldBobWithoutInboxRouteDecodesAsNil' passed (0.0 seconds)
Test Case 'CaptureInboxRouteDecodingTests.testPreviewWithOneCandidateDecodesDestinations' started at 2026-11-29 14:22:50.376
Test Case 'CaptureInboxRouteDecodingTests.testPreviewWithOneCandidateDecodesDestinations' passed (0.0 seconds)
Test Case 'CaptureInboxRouteDecodingTests.testPreviewWithTwoCandidatesNumbersByNotePath' started at 2026-11-29 14:22:50.377
Test Case 'CaptureInboxRouteDecodingTests.testPreviewWithTwoCandidatesNumbersByNotePath' passed (0.101 seconds)
Test Case 'CaptureInboxRouteDecodingTests.testPullInPlusRouteDraftCarriesBothPayloads' started at 2026-11-29 14:22:50.478
Test Case 'CaptureInboxRouteDecodingTests.testPullInPlusRouteDraftCarriesBothPayloads' passed (0.002 seconds)
Test Case 'CaptureInboxRouteDecodingTests.testRefusedRefusalNamesCandidateDestinationAndMessage' started at 2026-11-29 14:22:50.480
Test Case 'CaptureInboxRouteDecodingTests.testRefusedRefusalNamesCandidateDestinationAndMessage' passed (0.0 seconds)
Test Case 'CaptureInboxRouteDecodingTests.testStaleErrorCarriesCandidateList' started at 2026-11-29 14:22:50.480
Test Case 'CaptureInboxRouteDecodingTests.testStaleErrorCarriesCandidateList' passed (0.0 seconds)
Test Suite 'CaptureInboxRouteDecodingTests' passed at 2026-11-29 14:22:50.480
	 Executed 11 tests, with 0 failures (0 unexpected) in 0.106 (0.106) seconds
Test Suite 'CaptureInboxRouteStateTests' started at 2026-11-29 14:22:50.480
Test Case 'CaptureInboxRouteStateTests.testAnswerMoveAndKeepAdvanceCursor' started at 2026-11-29 14:22:50.480
Test Case 'CaptureInboxRouteStateTests.testAnswerMoveAndKeepAdvanceCursor' passed (0.0 seconds)
Test Case 'CaptureInboxRouteStateTests.testAnswersForSubmitOmitsUnanswered' started at 2026-11-29 14:22:50.480
Test Case 'CaptureInboxRouteStateTests.testAnswersForSubmitOmitsUnanswered' passed (0.1 seconds)
Test Case 'CaptureInboxRouteStateTests.testContextLineAndRefusal' started at 2026-11-29 14:22:50.581
Test Case 'CaptureInboxRouteStateTests.testContextLineAndRefusal' passed (0.0 seconds)
Test Case 'CaptureInboxRouteStateTests.testFilterMatchesLabelRouteAndRelativePath' started at 2026-11-29 14:22:50.581
Test Case 'CaptureInboxRouteStateTests.testFilterMatchesLabelRouteAndRelativePath' passed (0.002 seconds)
Test Case 'CaptureInboxRouteStateTests.testGoBackKeepsAnswers' started at 2026-11-29 14:22:50.583
Test Case 'CaptureInboxRouteStateTests.testGoBackKeepsAnswers' passed (0.0 seconds)
Test Case 'CaptureInboxRouteStateTests.testHighlightWrapsAroundFilteredRows' started at 2026-11-29 14:22:50.583
Test Case 'CaptureInboxRouteStateTests.testHighlightWrapsAroundFilteredRows' passed (0.0 seconds)
Test Case 'CaptureInboxRouteStateTests.testInitialHighlightPrefersPreviousAnswerThenLastUsedThenFirst' started at 2026-11-29 14:22:50.583
Test Case 'CaptureInboxRouteStateTests.testInitialHighlightPrefersPreviousAnswerThenLastUsedThenFirst' passed (0.002 seconds)
Test Case 'CaptureInboxRouteStateTests.testPreviewSummary' started at 2026-11-29 14:22:50.585
Test Case 'CaptureInboxRouteStateTests.testPreviewSummary' passed (0.0 seconds)
Test Case 'CaptureInboxRouteStateTests.testReopenAtRefusedKeyShowsMessageAndKeepsAnswers' started at 2026-11-29 14:22:50.585
Test Case 'CaptureInboxRouteStateTests.testReopenAtRefusedKeyShowsMessageAndKeepsAnswers' passed (0.0 seconds)
Test Case 'CaptureInboxRouteStateTests.testReseedKeepsSurvivingAnswers' started at 2026-11-29 14:22:50.585
Test Case 'CaptureInboxRouteStateTests.testReseedKeepsSurvivingAnswers' passed (0.0 seconds)
Test Case 'CaptureInboxRouteStateTests.testRowTextAndDetail' started at 2026-11-29 14:22:50.585
Test Case 'CaptureInboxRouteStateTests.testRowTextAndDetail' passed (0.0 seconds)
Test Case 'CaptureInboxRouteStateTests.testSuccessNoticeSuffix' started at 2026-11-29 14:22:50.585
Test Case 'CaptureInboxRouteStateTests.testSuccessNoticeSuffix' passed (0.0 seconds)
Test Suite 'CaptureInboxRouteStateTests' passed at 2026-11-29 14:22:50.586
	 Executed 12 tests, with 0 failures (0 unexpected) in 0.106 (0.106) seconds
Test Suite 'CaptureLineCaseToggleTests' started at 2026-11-29 14:22:50.586
Test Case 'CaptureLineCaseToggleTests.testCRLFTerminatorStaysByteIdentical' started at 2026-11-29 14:22:50.586
Test Case 'CaptureLineCaseToggleTests.testCRLFTerminatorStaysByteIdentical' passed (0.0 seconds)
Test Case 'CaptureLineCaseToggleTests.testCaptureSyntaxLineIsUppercasedLiterally' started at 2026-11-29 14:22:50.586
Test Case 'CaptureLineCaseToggleTests.testCaptureSyntaxLineIsUppercasedLiterally' passed (0.0 seconds)
Test Case 'CaptureLineCaseToggleTests.testEmojiAndSurrogatePairsStayIntactWithCaretMapping' started at 2026-11-29 14:22:50.586
Test Case 'CaptureLineCaseToggleTests.testEmojiAndSurrogatePairsStayIntactWithCaretMapping' passed (0.0 seconds)
Test Case 'CaptureLineCaseToggleTests.testEszettLengthGrowthMapsCaretAtEndAndAfterPrefix' started at 2026-11-29 14:22:50.586
Test Case 'CaptureLineCaseToggleTests.testEszettLengthGrowthMapsCaretAtEndAndAfterPrefix' passed (0.0 seconds)
Test Case 'CaptureLineCaseToggleTests.testLowercaseLineWithMidCaretBecomesUpper' started at 2026-11-29 14:22:50.586
Test Case 'CaptureLineCaseToggleTests.testLowercaseLineWithMidCaretBecomesUpper' passed (0.0 seconds)
Test Case 'CaptureLineCaseToggleTests.testMixedLineUppercasesThenLowercasesOnSecondApplication' started at 2026-11-29 14:22:50.586
Test Case 'CaptureLineCaseToggleTests.testMixedLineUppercasesThenLowercasesOnSecondApplication' passed (0.0 seconds)
Test Case 'CaptureLineCaseToggleTests.testOnlyCaretsLineChangesInMultilineDraft' started at 2026-11-29 14:22:50.587
Test Case 'CaptureLineCaseToggleTests.testOnlyCaretsLineChangesInMultilineDraft' passed (0.0 seconds)
Test Case 'CaptureLineCaseToggleTests.testOutOfBoundsRangesGiveNil' started at 2026-11-29 14:22:50.587
Test Case 'CaptureLineCaseToggleTests.testOutOfBoundsRangesGiveNil' passed (0.0 seconds)
Test Case 'CaptureLineCaseToggleTests.testSelectionEndingAtLineStartExcludesThatLine' started at 2026-11-29 14:22:50.587
Test Case 'CaptureLineCaseToggleTests.testSelectionEndingAtLineStartExcludesThatLine' passed (0.0 seconds)
Test Case 'CaptureLineCaseToggleTests.testTwoLineSelectionUsesOneDirectionAndRemapsSelection' started at 2026-11-29 14:22:50.587
Test Case 'CaptureLineCaseToggleTests.testTwoLineSelectionUsesOneDirectionAndRemapsSelection' passed (0.0 seconds)
Test Case 'CaptureLineCaseToggleTests.testUncasedSpansGiveNil' started at 2026-11-29 14:22:50.587
Test Case 'CaptureLineCaseToggleTests.testUncasedSpansGiveNil' passed (0.0 seconds)
Test Case 'CaptureLineCaseToggleTests.testUpperLineBecomesLower' started at 2026-11-29 14:22:50.587
Test Case 'CaptureLineCaseToggleTests.testUpperLineBecomesLower' passed (0.0 seconds)
Test Suite 'CaptureLineCaseToggleTests' passed at 2026-11-29 14:22:50.587
	 Executed 12 tests, with 0 failures (0 unexpected) in 0.001 (0.001) seconds
Test Suite 'CaptureLinkGuardPresentationTests' started at 2026-11-29 14:22:50.587
Test Case 'CaptureLinkGuardPresentationTests.testCommittedLinkGuardUsesNotLinkedHeadline' started at 2026-11-29 14:22:50.587
Test Case 'CaptureLinkGuardPresentationTests.testCommittedLinkGuardUsesNotLinkedHeadline' passed (0.001 seconds)
Test Case 'CaptureLinkGuardPresentationTests.testInitReturnsNilForASuccessfulToggle' started at 2026-11-29 14:22:50.588
Test Case 'CaptureLinkGuardPresentationTests.testInitReturnsNilForASuccessfulToggle' passed (0.0 seconds)
Test Case 'CaptureLinkGuardPresentationTests.testInitReturnsNilWithoutLinkGuard' started at 2026-11-29 14:22:50.588
Test Case 'CaptureLinkGuardPresentationTests.testInitReturnsNilWithoutLinkGuard' passed (0.001 seconds)
Test Case 'CaptureLinkGuardPresentationTests.testLinkGuardKindShowsWouldNotLinkOnDryRunWithBobDetailVerbatim' started at 2026-11-29 14:22:50.589
Test Case 'CaptureLinkGuardPresentationTests.testLinkGuardKindShowsWouldNotLinkOnDryRunWithBobDetailVerbatim' passed (0.0 seconds)
Test Case 'CaptureLinkGuardPresentationTests.testTaskToggleWithoutToggleDirectionPresentsTheGuard' started at 2026-11-29 14:22:50.589
Test Case 'CaptureLinkGuardPresentationTests.testTaskToggleWithoutToggleDirectionPresentsTheGuard' passed (0.0 seconds)
Test Suite 'CaptureLinkGuardPresentationTests' passed at 2026-11-29 14:22:50.590
	 Executed 5 tests, with 0 failures (0 unexpected) in 0.002 (0.002) seconds
Test Suite 'CaptureListTests' started at 2026-11-29 14:22:50.590
Test Case 'CaptureListTests.testAListThatAlreadyHasBulletsNeverStartsAnother' started at 2026-11-29 14:22:50.590
Test Case 'CaptureListTests.testAListThatAlreadyHasBulletsNeverStartsAnother' passed (0.001 seconds)
Test Case 'CaptureListTests.testAPlaceholderRowBelowTheHeaderIsNotDoubled' started at 2026-11-29 14:22:50.590
Test Case 'CaptureListTests.testAPlaceholderRowBelowTheHeaderIsNotDoubled' passed (0.0 seconds)
Test Case 'CaptureListTests.testBatchWithoutListsGetsNoCapsuleAndKeepsEveryDivider' started at 2026-11-29 14:22:50.591
Test Case 'CaptureListTests.testBatchWithoutListsGetsNoCapsuleAndKeepsEveryDivider' passed (0.002 seconds)
Test Case 'CaptureListTests.testCaretSigilSpliceWritesACaretID' started at 2026-11-29 14:22:50.592
Test Case 'CaptureListTests.testCaretSigilSpliceWritesACaretID' passed (0.101 seconds)
Test Case 'CaptureListTests.testIndexWithoutAMarkerLineNeverCaptionsAnOwner' started at 2026-11-29 14:22:50.693
Test Case 'CaptureListTests.testIndexWithoutAMarkerLineNeverCaptionsAnOwner' passed (0.101 seconds)
Test Case 'CaptureListTests.testInsertedAnnouncementNamesTheOwnerOnlyAcrossLines' started at 2026-11-29 14:22:50.794
Test Case 'CaptureListTests.testInsertedAnnouncementNamesTheOwnerOnlyAcrossLines' passed (0.101 seconds)
Test Case 'CaptureListTests.testListContextDecodesTolerantly' started at 2026-11-29 14:22:50.894
Test Case 'CaptureListTests.testListContextDecodesTolerantly' passed (0.1 seconds)
Test Case 'CaptureListTests.testListHeaderParseReportsTheListItemNeed' started at 2026-11-29 14:22:50.994
Test Case 'CaptureListTests.testListHeaderParseReportsTheListItemNeed' passed (0.0 seconds)
Test Case 'CaptureListTests.testListItemNeedIsACalmStatusNotAnError' started at 2026-11-29 14:22:50.995
Test Case 'CaptureListTests.testListItemNeedIsACalmStatusNotAnError' passed (0.0 seconds)
Test Case 'CaptureListTests.testListResultsDecodeTheListObject' started at 2026-11-29 14:22:50.995
Test Case 'CaptureListTests.testListResultsDecodeTheListObject' passed (0.001 seconds)
Test Case 'CaptureListTests.testMalformedSpliceNeverBreaksTheField' started at 2026-11-29 14:22:50.996
Test Case 'CaptureListTests.testMalformedSpliceNeverBreaksTheField' passed (0.0 seconds)
Test Case 'CaptureListTests.testMarkerLineCountsDraftLines' started at 2026-11-29 14:22:50.996
Test Case 'CaptureListTests.testMarkerLineCountsDraftLines' passed (0.0 seconds)
Test Case 'CaptureListTests.testNestedPromptDecodesOwnerLineAndSplice' started at 2026-11-29 14:22:50.996
Test Case 'CaptureListTests.testNestedPromptDecodesOwnerLineAndSplice' passed (0.0 seconds)
Test Case 'CaptureListTests.testNestedPromptNamesTheOwnerInTheHeaderAndTheDetailStrip' started at 2026-11-29 14:22:50.996
Test Case 'CaptureListTests.testNestedPromptNamesTheOwnerInTheHeaderAndTheDetailStrip' passed (0.0 seconds)
Test Case 'CaptureListTests.testNestedSpliceAgreesWithTheAcceptedDraftBobParses' started at 2026-11-29 14:22:50.997
Test Case 'CaptureListTests.testNestedSpliceAgreesWithTheAcceptedDraftBobParses' passed (0.0 seconds)
Test Case 'CaptureListTests.testNestedSpliceMovesTheIDOntoTheOwnerLineAndKeepsTheCaretWhereTyping' started at 2026-11-29 14:22:50.997
Test Case 'CaptureListTests.testNestedSpliceMovesTheIDOntoTheOwnerLineAndKeepsTheCaretWhereTyping' passed (0.0 seconds)
Test Case 'CaptureListTests.testNewlineAtANotePullHeaderStartsAList' started at 2026-11-29 14:22:50.997
Test Case 'CaptureListTests.testNewlineAtANotePullHeaderStartsAList' passed (0.0 seconds)
Test Case 'CaptureListTests.testNewlineAtTheEndOfALoneHeaderStartsTheFirstBullet' started at 2026-11-29 14:22:50.997
Test Case 'CaptureListTests.testNewlineAtTheEndOfALoneHeaderStartsTheFirstBullet' passed (0.0 seconds)
Test Case 'CaptureListTests.testNewlineKeepsBeingBareAwayFromTheHeaderEnd' started at 2026-11-29 14:22:50.997
Test Case 'CaptureListTests.testNewlineKeepsBeingBareAwayFromTheHeaderEnd' passed (0.1 seconds)
Test Case 'CaptureListTests.testOwnerCaptionAppearsOnlyWhenTheOwnerIsOnAnotherLine' started at 2026-11-29 14:22:51.098
Test Case 'CaptureListTests.testOwnerCaptionAppearsOnlyWhenTheOwnerIsOnAnotherLine' passed (0.001 seconds)
Test Case 'CaptureListTests.testOwnerCaptionTruncatesLongBodies' started at 2026-11-29 14:22:51.098
Test Case 'CaptureListTests.testOwnerCaptionTruncatesLongBodies' passed (0.0 seconds)
Test Case 'CaptureListTests.testPartialQuotedSectionCoversTheOpeningQuote' started at 2026-11-29 14:22:51.098
Test Case 'CaptureListTests.testPartialQuotedSectionCoversTheOpeningQuote' passed (0.0 seconds)
Test Case 'CaptureListTests.testPartialQuotedSectionOpensWithBulletsBelow' started at 2026-11-29 14:22:51.099
Test Case 'CaptureListTests.testPartialQuotedSectionOpensWithBulletsBelow' passed (0.0 seconds)
Test Case 'CaptureListTests.testProjectNoteNestedPromptSplicesOntoTheOwnerBullet' started at 2026-11-29 14:22:51.099
Test Case 'CaptureListTests.testProjectNoteNestedPromptSplicesOntoTheOwnerBullet' passed (0.0 seconds)
Test Case 'CaptureListTests.testProjectNoteSameLinePromptKeepsTheOrdinaryInsertion' started at 2026-11-29 14:22:51.099
Test Case 'CaptureListTests.testProjectNoteSameLinePromptKeepsTheOrdinaryInsertion' passed (0.0 seconds)
Test Case 'CaptureListTests.testPromptWithoutSpliceDecodesNil' started at 2026-11-29 14:22:51.100
Test Case 'CaptureListTests.testPromptWithoutSpliceDecodesNil' passed (0.0 seconds)
Test Case 'CaptureListTests.testSameLinePromptKeepsTheTaskTitleAndNoOwnerHeader' started at 2026-11-29 14:22:51.100
Test Case 'CaptureListTests.testSameLinePromptKeepsTheTaskTitleAndNoOwnerHeader' passed (0.201 seconds)
Test Case 'CaptureListTests.testSameLinePromptSpliceIsTheOrdinaryInsertion' started at 2026-11-29 14:22:51.300
Test Case 'CaptureListTests.testSameLinePromptSpliceIsTheOrdinaryInsertion' passed (0.0 seconds)
Test Case 'CaptureListTests.testSameLineSpliceInsertsAtTheCaret' started at 2026-11-29 14:22:51.301
Test Case 'CaptureListTests.testSameLineSpliceInsertsAtTheCaret' passed (0.0 seconds)
Test Case 'CaptureListTests.testSectionListNamesNotesAndTheSection' started at 2026-11-29 14:22:51.301
Test Case 'CaptureListTests.testSectionListNamesNotesAndTheSection' passed (0.001 seconds)
Test Case 'CaptureListTests.testSectionMenuInsertsTheSlugThatResolvesBack' started at 2026-11-29 14:22:51.302
Test Case 'CaptureListTests.testSectionMenuInsertsTheSlugThatResolvesBack' passed (0.0 seconds)
Test Case 'CaptureListTests.testSectionMenuOpensOnAHeaderThatAlreadyHasBullets' started at 2026-11-29 14:22:51.302
Test Case 'CaptureListTests.testSectionMenuOpensOnAHeaderThatAlreadyHasBullets' passed (0.0 seconds)
Test Case 'CaptureListTests.testSectionNeedIsACalmStatusNotAnError' started at 2026-11-29 14:22:51.302
Test Case 'CaptureListTests.testSectionNeedIsACalmStatusNotAnError' passed (0.0 seconds)
Test Case 'CaptureListTests.testSingleBulletListUsesTheSingularNoun' started at 2026-11-29 14:22:51.302
Test Case 'CaptureListTests.testSingleBulletListUsesTheSingularNoun' passed (0.001 seconds)
Test Case 'CaptureListTests.testSpliceHandlesMultibyteText' started at 2026-11-29 14:22:51.303
Test Case 'CaptureListTests.testSpliceHandlesMultibyteText' passed (0.0 seconds)
Test Case 'CaptureListTests.testSpliceRefusesAStaleDraft' started at 2026-11-29 14:22:51.304
Test Case 'CaptureListTests.testSpliceRefusesAStaleDraft' passed (0.0 seconds)
Test Case 'CaptureListTests.testSpliceReplacesTheOwnersExistingID' started at 2026-11-29 14:22:51.304
Test Case 'CaptureListTests.testSpliceReplacesTheOwnersExistingID' passed (0.0 seconds)
Test Case 'CaptureListTests.testTaskListStacksUnderOneCapsule' started at 2026-11-29 14:22:51.304
Test Case 'CaptureListTests.testTaskListStacksUnderOneCapsule' passed (0.0 seconds)
Test Case 'CaptureListTests.testTrailingSpacesAfterTheHeaderStillStartTheFirstBullet' started at 2026-11-29 14:22:51.304
Test Case 'CaptureListTests.testTrailingSpacesAfterTheHeaderStillStartTheFirstBullet' passed (0.0 seconds)
Test Case 'CaptureListTests.testTwoListsInOneBatchGetTheirOwnCapsules' started at 2026-11-29 14:22:51.305
Test Case 'CaptureListTests.testTwoListsInOneBatchGetTheirOwnCapsules' passed (0.001 seconds)
Test Case 'CaptureListTests.testTypeThroughRemainderLandsAfterTheNestedLineText' started at 2026-11-29 14:22:51.305
Test Case 'CaptureListTests.testTypeThroughRemainderLandsAfterTheNestedLineText' passed (0.1 seconds)
Test Case 'CaptureListTests.testUnterminatedSectionReportsTheSectionNeed' started at 2026-11-29 14:22:51.406
Test Case 'CaptureListTests.testUnterminatedSectionReportsTheSectionNeed' passed (0.0 seconds)
Test Suite 'CaptureListTests' passed at 2026-11-29 14:22:51.406
	 Executed 42 tests, with 0 failures (0 unexpected) in 0.816 (0.816) seconds
Test Suite 'CaptureMailCloseTests' started at 2026-11-29 14:22:51.406
Test Case 'CaptureMailCloseTests.testFailureDecodesMailClose' started at 2026-11-29 14:22:51.406
Test Case 'CaptureMailCloseTests.testFailureDecodesMailClose' passed (0.0 seconds)
Test Case 'CaptureMailCloseTests.testFailureWithoutMailCloseDecodesAsNil' started at 2026-11-29 14:22:51.406
Test Case 'CaptureMailCloseTests.testFailureWithoutMailCloseDecodesAsNil' passed (0.0 seconds)
Test Case 'CaptureMailCloseTests.testMalformedMailCloseDegradesToNil' started at 2026-11-29 14:22:51.407
Test Case 'CaptureMailCloseTests.testMalformedMailCloseDegradesToNil' passed (0.1 seconds)
Test Case 'CaptureMailCloseTests.testSuccessDecodesMailClose' started at 2026-11-29 14:22:51.507
Test Case 'CaptureMailCloseTests.testSuccessDecodesMailClose' passed (0.001 seconds)
Test Case 'CaptureMailCloseTests.testSuccessWithoutMailCloseDecodesAsNil' started at 2026-11-29 14:22:51.507
Test Case 'CaptureMailCloseTests.testSuccessWithoutMailCloseDecodesAsNil' passed (0.0 seconds)
Test Suite 'CaptureMailCloseTests' passed at 2026-11-29 14:22:51.508
	 Executed 5 tests, with 0 failures (0 unexpected) in 0.102 (0.102) seconds
Test Suite 'CaptureMergeInDecodingTests' started at 2026-11-29 14:22:51.508
Test Case 'CaptureMergeInDecodingTests.testBlockedTargetSuppressesOffers' started at 2026-11-29 14:22:51.508
Test Case 'CaptureMergeInDecodingTests.testBlockedTargetSuppressesOffers' passed (0.001 seconds)
Test Case 'CaptureMergeInDecodingTests.testBulkItemsCarryPerItemMergeIn' started at 2026-11-29 14:22:51.509
Test Case 'CaptureMergeInDecodingTests.testBulkItemsCarryPerItemMergeIn' passed (0.001 seconds)
Test Case 'CaptureMergeInDecodingTests.testCompleteMergesReuseTransferDescriptorAndMarkCreated' started at 2026-11-29 14:22:51.510
Test Case 'CaptureMergeInDecodingTests.testCompleteMergesReuseTransferDescriptorAndMarkCreated' passed (0.003 seconds)
Test Case 'CaptureMergeInDecodingTests.testCompleteOneDecodesArrowSourceOrderAndOffsets' started at 2026-11-29 14:22:51.513
Test Case 'CaptureMergeInDecodingTests.testCompleteOneDecodesArrowSourceOrderAndOffsets' passed (0.0 seconds)
Test Case 'CaptureMergeInDecodingTests.testCompleteTwoAndFivePreserveSourceOrder' started at 2026-11-29 14:22:51.513
Test Case 'CaptureMergeInDecodingTests.testCompleteTwoAndFivePreserveSourceOrder' passed (0.001 seconds)
Test Case 'CaptureMergeInDecodingTests.testCompletionSlotDecodesMergeInDetail' started at 2026-11-29 14:22:51.514
Test Case 'CaptureMergeInDecodingTests.testCompletionSlotDecodesMergeInDetail' passed (0.001 seconds)
Test Case 'CaptureMergeInDecodingTests.testDependentConsequencesAndOffersDecode' started at 2026-11-29 14:22:51.515
Test Case 'CaptureMergeInDecodingTests.testDependentConsequencesAndOffersDecode' passed (0.001 seconds)
Test Case 'CaptureMergeInDecodingTests.testDuplicateLongUnicodeAndTitleOnlySourcesDecode' started at 2026-11-29 14:22:51.516
Test Case 'CaptureMergeInDecodingTests.testDuplicateLongUnicodeAndTitleOnlySourcesDecode' passed (0.102 seconds)
Test Case 'CaptureMergeInDecodingTests.testDuplicateParseDiagnosticHasNoMergeIn' started at 2026-11-29 14:22:51.618
Test Case 'CaptureMergeInDecodingTests.testDuplicateParseDiagnosticHasNoMergeIn' passed (0.0 seconds)
Test Case 'CaptureMergeInDecodingTests.testMalformedAdditiveMetadataDegradesGracefully' started at 2026-11-29 14:22:51.619
Test Case 'CaptureMergeInDecodingTests.testMalformedAdditiveMetadataDegradesGracefully' passed (0.001 seconds)
Test Case 'CaptureMergeInDecodingTests.testMissingMergeInKeysDecodeAsNil' started at 2026-11-29 14:22:51.620
Test Case 'CaptureMergeInDecodingTests.testMissingMergeInKeysDecodeAsNil' passed (0.0 seconds)
Test Case 'CaptureMergeInDecodingTests.testOriginsArePreservedForBothArrows' started at 2026-11-29 14:22:51.620
Test Case 'CaptureMergeInDecodingTests.testOriginsArePreservedForBothArrows' passed (0.002 seconds)
Test Case 'CaptureMergeInDecodingTests.testPendingClausesKeepTaskModeWithMergeInNeed' started at 2026-11-29 14:22:51.622
Test Case 'CaptureMergeInDecodingTests.testPendingClausesKeepTaskModeWithMergeInNeed' passed (0.001 seconds)
Test Case 'CaptureMergeInDecodingTests.testPendingErrorRowCarriesSourceError' started at 2026-11-29 14:22:51.623
Test Case 'CaptureMergeInDecodingTests.testPendingErrorRowCarriesSourceError' passed (0.001 seconds)
Test Case 'CaptureMergeInDecodingTests.testPendingSecondSourceReportsMergeableRow' started at 2026-11-29 14:22:51.623
Test Case 'CaptureMergeInDecodingTests.testPendingSecondSourceReportsMergeableRow' passed (0.0 seconds)
Test Case 'CaptureMergeInDecodingTests.testPendingUnmergeableRowCarriesClosedCode' started at 2026-11-29 14:22:51.624
Test Case 'CaptureMergeInDecodingTests.testPendingUnmergeableRowCarriesClosedCode' passed (0.0 seconds)
Test Case 'CaptureMergeInDecodingTests.testRefusalsCarryCodesWithoutPending' started at 2026-11-29 14:22:51.624
Test Case 'CaptureMergeInDecodingTests.testRefusalsCarryCodesWithoutPending' passed (0.0 seconds)
Test Case 'CaptureMergeInDecodingTests.testRelatedMarksMergeInSourcesAsLinked' started at 2026-11-29 14:22:51.624
Test Case 'CaptureMergeInDecodingTests.testRelatedMarksMergeInSourcesAsLinked' passed (0.001 seconds)
Test Case 'CaptureMergeInDecodingTests.testRewriteDiagnosticsCarryExactByteRanges' started at 2026-11-29 14:22:51.625
Test Case 'CaptureMergeInDecodingTests.testRewriteDiagnosticsCarryExactByteRanges' passed (0.001 seconds)
Test Case 'CaptureMergeInDecodingTests.testTaskBlockRolesMarkMergeTargetAndSource' started at 2026-11-29 14:22:51.625
Test Case 'CaptureMergeInDecodingTests.testTaskBlockRolesMarkMergeTargetAndSource' passed (0.001 seconds)
Test Case 'CaptureMergeInDecodingTests.testTaskListBulkWritesEachTarget' started at 2026-11-29 14:22:51.626
Test Case 'CaptureMergeInDecodingTests.testTaskListBulkWritesEachTarget' passed (0.001 seconds)
Test Case 'CaptureMergeInDecodingTests.testUnicodeOffsetsAreUTF8Bytes' started at 2026-11-29 14:22:51.627
Test Case 'CaptureMergeInDecodingTests.testUnicodeOffsetsAreUTF8Bytes' passed (0.0 seconds)
Test Case 'CaptureMergeInDecodingTests.testUnknownRelatedLinkKindSurvives' started at 2026-11-29 14:22:51.628
Test Case 'CaptureMergeInDecodingTests.testUnknownRelatedLinkKindSurvives' passed (0.1 seconds)
Test Suite 'CaptureMergeInDecodingTests' passed at 2026-11-29 14:22:51.728
	 Executed 23 tests, with 0 failures (0 unexpected) in 0.22 (0.22) seconds
Test Suite 'CaptureMergeInPresentationTests' started at 2026-11-29 14:22:51.728
Test Case 'CaptureMergeInPresentationTests.testBlockedTargetKeepsBandAndStatus' started at 2026-11-29 14:22:51.728
Test Case 'CaptureMergeInPresentationTests.testBlockedTargetKeepsBandAndStatus' passed (0.001 seconds)
Test Case 'CaptureMergeInPresentationTests.testConsequencesDeduplicateByKindAndKeys' started at 2026-11-29 14:22:51.729
Test Case 'CaptureMergeInPresentationTests.testConsequencesDeduplicateByKindAndKeys' passed (0.01 seconds)
Test Case 'CaptureMergeInPresentationTests.testPendingAccessibilityNamesOptionalTargetWithoutSpeakingGlyph' started at 2026-11-29 14:22:51.739
Test Case 'CaptureMergeInPresentationTests.testPendingAccessibilityNamesOptionalTargetWithoutSpeakingGlyph' passed (0.0 seconds)
Test Case 'CaptureMergeInPresentationTests.testPendingShowsPromptAndResolvedSourcesWithoutSubmit' started at 2026-11-29 14:22:51.739
Test Case 'CaptureMergeInPresentationTests.testPendingShowsPromptAndResolvedSourcesWithoutSubmit' passed (0.0 seconds)
Test Case 'CaptureMergeInPresentationTests.testPendingSourceErrorStaysVisible' started at 2026-11-29 14:22:51.740
Test Case 'CaptureMergeInPresentationTests.testPendingSourceErrorStaysVisible' passed (0.0 seconds)
Test Case 'CaptureMergeInPresentationTests.testRefusalKeepsBobMessageAndRewriteButtons' started at 2026-11-29 14:22:51.740
Test Case 'CaptureMergeInPresentationTests.testRefusalKeepsBobMessageAndRewriteButtons' passed (0.0 seconds)
Test Case 'CaptureMergeInPresentationTests.testSettledAnnouncementHandlesTitleOnlyAndFallbackRows' started at 2026-11-29 14:22:51.740
Test Case 'CaptureMergeInPresentationTests.testSettledAnnouncementHandlesTitleOnlyAndFallbackRows' passed (0.004 seconds)
Test Case 'CaptureMergeInPresentationTests.testSettledAnnouncementUsesIdentityAndPluralSourceDetails' started at 2026-11-29 14:22:51.744
Test Case 'CaptureMergeInPresentationTests.testSettledAnnouncementUsesIdentityAndPluralSourceDetails' passed (0.001 seconds)
Test Case 'CaptureMergeInPresentationTests.testSingleSourceSingularCopy' started at 2026-11-29 14:22:51.745
Test Case 'CaptureMergeInPresentationTests.testSingleSourceSingularCopy' passed (0.0 seconds)
Test Case 'CaptureMergeInPresentationTests.testStableIdentityKeepsDuplicateTitlesDistinct' started at 2026-11-29 14:22:51.745
Test Case 'CaptureMergeInPresentationTests.testStableIdentityKeepsDuplicateTitlesDistinct' passed (0.0 seconds)
Test Case 'CaptureMergeInPresentationTests.testTransferKindNeverBuildsMergeInBand' started at 2026-11-29 14:22:51.745
Test Case 'CaptureMergeInPresentationTests.testTransferKindNeverBuildsMergeInBand' passed (0.0 seconds)
Test Case 'CaptureMergeInPresentationTests.testTwoAndFiveSourcePluralCopyAndDisclosure' started at 2026-11-29 14:22:51.746
Test Case 'CaptureMergeInPresentationTests.testTwoAndFiveSourcePluralCopyAndDisclosure' passed (0.101 seconds)
Test Suite 'CaptureMergeInPresentationTests' passed at 2026-11-29 14:22:51.847
	 Executed 12 tests, with 0 failures (0 unexpected) in 0.119 (0.119) seconds
Test Suite 'CaptureModelTests' started at 2026-11-29 14:22:51.847
Test Case 'CaptureModelTests.testAttributedStringUtf8OffsetRoundTripsCollapsedCaret' started at 2026-11-29 14:22:51.847
Test Case 'CaptureModelTests.testAttributedStringUtf8OffsetRoundTripsCollapsedCaret' passed (0.002 seconds)
Test Case 'CaptureModelTests.testBlockLineReasonDecodesTolerantly' started at 2026-11-29 14:22:51.849
Test Case 'CaptureModelTests.testBlockLineReasonDecodesTolerantly' passed (0.0 seconds)
Test Case 'CaptureModelTests.testBoundedProcessTextPreservesUtf8Boundary' started at 2026-11-29 14:22:51.849
Test Case 'CaptureModelTests.testBoundedProcessTextPreservesUtf8Boundary' passed (0.1 seconds)
Test Case 'CaptureModelTests.testCaptureClipRequiresStatusAndReadMode' started at 2026-11-29 14:22:51.950
Test Case 'CaptureModelTests.testCaptureClipRequiresStatusAndReadMode' passed (0.0 seconds)
Test Case 'CaptureModelTests.testCaptureCommandDecodesPomodoroAdjustSummary' started at 2026-11-29 14:22:51.950
Test Case 'CaptureModelTests.testCaptureCommandDecodesPomodoroAdjustSummary' passed (0.0 seconds)
Test Case 'CaptureModelTests.testCaptureCommandDecodesPomodoroShiftSummary' started at 2026-11-29 14:22:51.950
Test Case 'CaptureModelTests.testCaptureCommandDecodesPomodoroShiftSummary' passed (0.0 seconds)
Test Case 'CaptureModelTests.testCaptureCommandDecodesPomodoroStartSummary' started at 2026-11-29 14:22:51.951
Test Case 'CaptureModelTests.testCaptureCommandDecodesPomodoroStartSummary' passed (0.0 seconds)
Test Case 'CaptureModelTests.testCaptureCommandDecodesThemeNotConfiguredWarning' started at 2026-11-29 14:22:51.951
Test Case 'CaptureModelTests.testCaptureCommandDecodesThemeNotConfiguredWarning' passed (0.0 seconds)
Test Case 'CaptureModelTests.testCaptureCommandDecodesWholeItemStartTasks' started at 2026-11-29 14:22:51.951
Test Case 'CaptureModelTests.testCaptureCommandDecodesWholeItemStartTasks' passed (0.0 seconds)
Test Case 'CaptureModelTests.testCaptureCommandOmitsPomodoroAdjustForOlderBobBinaries' started at 2026-11-29 14:22:51.951
Test Case 'CaptureModelTests.testCaptureCommandOmitsPomodoroAdjustForOlderBobBinaries' passed (0.0 seconds)
Test Case 'CaptureModelTests.testCaptureCommandOmitsPomodoroShiftForOlderBobBinaries' started at 2026-11-29 14:22:51.951
Test Case 'CaptureModelTests.testCaptureCommandOmitsPomodoroShiftForOlderBobBinaries' passed (0.1 seconds)
Test Case 'CaptureModelTests.testCaptureCommandOmitsPomodoroStartForOlderBobBinaries' started at 2026-11-29 14:22:52.052
Test Case 'CaptureModelTests.testCaptureCommandOmitsPomodoroStartForOlderBobBinaries' passed (0.0 seconds)
Test Case 'CaptureModelTests.testCaptureCommandOmitsStartTasksForLinkStartsAndOlderBob' started at 2026-11-29 14:22:52.052
Test Case 'CaptureModelTests.testCaptureCommandOmitsStartTasksForLinkStartsAndOlderBob' passed (0.0 seconds)
Test Case 'CaptureModelTests.testCaptureCommandResponseDecodesAttachmentClips' started at 2026-11-29 14:22:52.052
Test Case 'CaptureModelTests.testCaptureCommandResponseDecodesAttachmentClips' passed (0.001 seconds)
Test Case 'CaptureModelTests.testCaptureCommandResponseDecodesCurrentDryRunShape' started at 2026-11-29 14:22:52.053
Test Case 'CaptureModelTests.testCaptureCommandResponseDecodesCurrentDryRunShape' passed (0.0 seconds)
Test Case 'CaptureModelTests.testCaptureCommandResponseDecodesDroppedDependenciesFromBob' started at 2026-11-29 14:22:52.053
Test Case 'CaptureModelTests.testCaptureCommandResponseDecodesDroppedDependenciesFromBob' passed (0.0 seconds)
Test Case 'CaptureModelTests.testCaptureCommandResponseDecodesEnsureNextAdditiveFields' started at 2026-11-29 14:22:52.054
Test Case 'CaptureModelTests.testCaptureCommandResponseDecodesEnsureNextAdditiveFields' passed (0.1 seconds)
Test Case 'CaptureModelTests.testCaptureCommandResponseDecodesGlobalDestinationSummary' started at 2026-11-29 14:22:52.154
Test Case 'CaptureModelTests.testCaptureCommandResponseDecodesGlobalDestinationSummary' passed (0.0 seconds)
Test Case 'CaptureModelTests.testCaptureCommandResponseDecodesHistoryClipEntries' started at 2026-11-29 14:22:52.154
Test Case 'CaptureModelTests.testCaptureCommandResponseDecodesHistoryClipEntries' passed (0.0 seconds)
Test Case 'CaptureModelTests.testCaptureCommandResponseDecodesHistoryClipWithAttachmentEntry' started at 2026-11-29 14:22:52.154
Test Case 'CaptureModelTests.testCaptureCommandResponseDecodesHistoryClipWithAttachmentEntry' passed (0.0 seconds)
Test Case 'CaptureModelTests.testCaptureCommandResponseDecodesInlineClip' started at 2026-11-29 14:22:52.155
Test Case 'CaptureModelTests.testCaptureCommandResponseDecodesInlineClip' passed (0.0 seconds)
Test Case 'CaptureModelTests.testCaptureCommandResponseDecodesLinesClips' started at 2026-11-29 14:22:52.155
Test Case 'CaptureModelTests.testCaptureCommandResponseDecodesLinesClips' passed (0.0 seconds)
Test Case 'CaptureModelTests.testCaptureCommandResponseDecodesLinkGuardWithDropRefused' started at 2026-11-29 14:22:52.155
Test Case 'CaptureModelTests.testCaptureCommandResponseDecodesLinkGuardWithDropRefused' passed (0.0 seconds)
Test Case 'CaptureModelTests.testCaptureCommandResponseDecodesNamedEnsureNextCreationFields' started at 2026-11-29 14:22:52.156
Test Case 'CaptureModelTests.testCaptureCommandResponseDecodesNamedEnsureNextCreationFields' passed (0.0 seconds)
Test Case 'CaptureModelTests.testCaptureCommandResponseDecodesNotReadClipWithoutModeOrCollections' started at 2026-11-29 14:22:52.156
Test Case 'CaptureModelTests.testCaptureCommandResponseDecodesNotReadClipWithoutModeOrCollections' passed (0.0 seconds)
Test Case 'CaptureModelTests.testCaptureCommandResponseDecodesOrderedMultiCaptureArray' started at 2026-11-29 14:22:52.156
Test Case 'CaptureModelTests.testCaptureCommandResponseDecodesOrderedMultiCaptureArray' passed (0.1 seconds)
Test Case 'CaptureModelTests.testCaptureCommandResponseDecodesOrdinaryTaskWithBlockID' started at 2026-11-29 14:22:52.257
Test Case 'CaptureModelTests.testCaptureCommandResponseDecodesOrdinaryTaskWithBlockID' passed (0.0 seconds)
Test Case 'CaptureModelTests.testCaptureCommandResponseDecodesPerItemClipsInBatch' started at 2026-11-29 14:22:52.257
Test Case 'CaptureModelTests.testCaptureCommandResponseDecodesPerItemClipsInBatch' passed (0.001 seconds)
Test Case 'CaptureModelTests.testCaptureCommandResponseDecodesPomodoroLinkFieldsAsNilForOlderBob' started at 2026-11-29 14:22:52.258
Test Case 'CaptureModelTests.testCaptureCommandResponseDecodesPomodoroLinkFieldsAsNilForOlderBob' passed (0.0 seconds)
Test Case 'CaptureModelTests.testCaptureCommandResponseDecodesPomodoroLinkSuccessFields' started at 2026-11-29 14:22:52.258
Test Case 'CaptureModelTests.testCaptureCommandResponseDecodesPomodoroLinkSuccessFields' passed (0.0 seconds)
Test Case 'CaptureModelTests.testCaptureCommandResponseDecodesRealFailureShape' started at 2026-11-29 14:22:52.258
Test Case 'CaptureModelTests.testCaptureCommandResponseDecodesRealFailureShape' passed (0.0 seconds)
Test Case 'CaptureModelTests.testCaptureCommandResponseDecodesRealSuccessShapeWithNoSchemaVersion' started at 2026-11-29 14:22:52.258
Test Case 'CaptureModelTests.testCaptureCommandResponseDecodesRealSuccessShapeWithNoSchemaVersion' passed (0.1 seconds)
Test Case 'CaptureModelTests.testCaptureCommandResponseDecodesRenderedNestedSubBulletsWhenPresent' started at 2026-11-29 14:22:52.359
Test Case 'CaptureModelTests.testCaptureCommandResponseDecodesRenderedNestedSubBulletsWhenPresent' passed (0.0 seconds)
Test Case 'CaptureModelTests.testCaptureCommandResponseDecodesSeveralDroppedDependencies' started at 2026-11-29 14:22:52.359
Test Case 'CaptureModelTests.testCaptureCommandResponseDecodesSeveralDroppedDependencies' passed (0.0 seconds)
Test Case 'CaptureModelTests.testCaptureCommandResponseDecodesSnippetClips' started at 2026-11-29 14:22:52.359
Test Case 'CaptureModelTests.testCaptureCommandResponseDecodesSnippetClips' passed (0.0 seconds)
Test Case 'CaptureModelTests.testCaptureCommandResponseDecodesSubBulletSuccess' started at 2026-11-29 14:22:52.360
Test Case 'CaptureModelTests.testCaptureCommandResponseDecodesSubBulletSuccess' passed (0.0 seconds)
Test Case 'CaptureModelTests.testCaptureCommandResponseDecodesTaskToggleAdditiveFieldsAsNilWhenAbsent' started at 2026-11-29 14:22:52.360
Test Case 'CaptureModelTests.testCaptureCommandResponseDecodesTaskToggleAdditiveFieldsAsNilWhenAbsent' passed (0.1 seconds)
Test Case 'CaptureModelTests.testCaptureCommandResponseDecodesTaskToggleSuccessAdditiveFields' started at 2026-11-29 14:22:52.460
Test Case 'CaptureModelTests.testCaptureCommandResponseDecodesTaskToggleSuccessAdditiveFields' passed (0.0 seconds)
Test Case 'CaptureModelTests.testCaptureCommandResponseDecodesUnknownAdditiveTopLevelKeys' started at 2026-11-29 14:22:52.460
Test Case 'CaptureModelTests.testCaptureCommandResponseDecodesUnknownAdditiveTopLevelKeys' passed (0.0 seconds)
Test Case 'CaptureModelTests.testCaptureCommandResponseDecodesVideoAttachmentsAndSizeBytes' started at 2026-11-29 14:22:52.461
Test Case 'CaptureModelTests.testCaptureCommandResponseDecodesVideoAttachmentsAndSizeBytes' passed (0.0 seconds)
Test Case 'CaptureModelTests.testCaptureCommandSuccessNormalizesOrderedMultiCaptureArray' started at 2026-11-29 14:22:52.461
Test Case 'CaptureModelTests.testCaptureCommandSuccessNormalizesOrderedMultiCaptureArray' passed (0.0 seconds)
Test Case 'CaptureModelTests.testCaptureDiagnosticDecodesAllRangeShapesTolerantly' started at 2026-11-29 14:22:52.461
Test Case 'CaptureModelTests.testCaptureDiagnosticDecodesAllRangeShapesTolerantly' passed (0.0 seconds)
Test Case 'CaptureModelTests.testCapturePomodoroNameResponseDecodesThemeNotConfiguredWarnings' started at 2026-11-29 14:22:52.461
Test Case 'CaptureModelTests.testCapturePomodoroNameResponseDecodesThemeNotConfiguredWarnings' passed (0.0 seconds)
Test Case 'CaptureModelTests.testCapturePomodoroNameResponseDecodesVersionedSuccessAndFailure' started at 2026-11-29 14:22:52.462
Test Case 'CaptureModelTests.testCapturePomodoroNameResponseDecodesVersionedSuccessAndFailure' passed (0.0 seconds)
Test Case 'CaptureModelTests.testCaptureRewriteResponseDecodesFullPayload' started at 2026-11-29 14:22:52.462
Test Case 'CaptureModelTests.testCaptureRewriteResponseDecodesFullPayload' passed (0.0 seconds)
Test Case 'CaptureModelTests.testCaptureRewriteResponseDecodesMinimalNoopPayload' started at 2026-11-29 14:22:52.462
Test Case 'CaptureModelTests.testCaptureRewriteResponseDecodesMinimalNoopPayload' passed (0.0 seconds)
Test Case 'CaptureModelTests.testCaptureRewriteResponseDecodesSeparatorTogglePayload' started at 2026-11-29 14:22:52.462
Test Case 'CaptureModelTests.testCaptureRewriteResponseDecodesSeparatorTogglePayload' passed (0.0 seconds)
Test Case 'CaptureModelTests.testCaptureSuccessDecodesDrawerObject' started at 2026-11-29 14:22:52.462
Test Case 'CaptureModelTests.testCaptureSuccessDecodesDrawerObject' passed (0.001 seconds)
Test Case 'CaptureModelTests.testCaptureTargetsResponseDecodesCurrentBobCliShape' started at 2026-11-29 14:22:52.463
Test Case 'CaptureModelTests.testCaptureTargetsResponseDecodesCurrentBobCliShape' passed (0.0 seconds)
Test Case 'CaptureModelTests.testCaptureTaskIDResponseDecodesVersionedSuccessAndFailure' started at 2026-11-29 14:22:52.463
Test Case 'CaptureModelTests.testCaptureTaskIDResponseDecodesVersionedSuccessAndFailure' passed (0.0 seconds)
Test Case 'CaptureModelTests.testCaptureTaskIDResponseDecodesWikilinkReplacement' started at 2026-11-29 14:22:52.463
Test Case 'CaptureModelTests.testCaptureTaskIDResponseDecodesWikilinkReplacement' passed (0.0 seconds)
Test Case 'CaptureModelTests.testClipRefusalsDecodeAsFailuresWithBobCopy' started at 2026-11-29 14:22:52.463
Test Case 'CaptureModelTests.testClipRefusalsDecodeAsFailuresWithBobCopy' passed (0.0 seconds)
Test Case 'CaptureModelTests.testCloseSuccessorJSONDecodesTolerantly' started at 2026-11-29 14:22:52.464
Test Case 'CaptureModelTests.testCloseSuccessorJSONDecodesTolerantly' passed (0.101 seconds)
Test Case 'CaptureModelTests.testCompletionCandidateDecodesThemeHistoryAndBobHueRefs' started at 2026-11-29 14:22:52.564
Test Case 'CaptureModelTests.testCompletionCandidateDecodesThemeHistoryAndBobHueRefs' passed (0.0 seconds)
Test Case 'CaptureModelTests.testCompletionResponseDecodesActiveTaskCandidatesWithPomodoro' started at 2026-11-29 14:22:52.565
Test Case 'CaptureModelTests.testCompletionResponseDecodesActiveTaskCandidatesWithPomodoro' passed (0.0 seconds)
Test Case 'CaptureModelTests.testCompletionResponseDecodesCandidatesWithoutPomodoroForOlderBob' started at 2026-11-29 14:22:52.565
Test Case 'CaptureModelTests.testCompletionResponseDecodesCandidatesWithoutPomodoroForOlderBob' passed (0.1 seconds)
Test Case 'CaptureModelTests.testCompletionResponseDecodesDrawerRowsAndTarget' started at 2026-11-29 14:22:52.665
Test Case 'CaptureModelTests.testCompletionResponseDecodesDrawerRowsAndTarget' passed (0.0 seconds)
Test Case 'CaptureModelTests.testCompletionResponseDecodesMissingCandidatesAsEmpty' started at 2026-11-29 14:22:52.666
Test Case 'CaptureModelTests.testCompletionResponseDecodesMissingCandidatesAsEmpty' passed (0.0 seconds)
Test Case 'CaptureModelTests.testCompletionResponseDecodesParentTaskPickerDescriptor' started at 2026-11-29 14:22:52.666
Test Case 'CaptureModelTests.testCompletionResponseDecodesParentTaskPickerDescriptor' passed (0.0 seconds)
Test Case 'CaptureModelTests.testCompletionResponseDecodesPomodoroNameCandidatesIncludingAbsentAdditiveFields' started at 2026-11-29 14:22:52.666
Test Case 'CaptureModelTests.testCompletionResponseDecodesPomodoroNameCandidatesIncludingAbsentAdditiveFields' passed (0.0 seconds)
Test Case 'CaptureModelTests.testCompletionResponseDecodesRouteAndTaskCandidates' started at 2026-11-29 14:22:52.666
Test Case 'CaptureModelTests.testCompletionResponseDecodesRouteAndTaskCandidates' passed (0.0 seconds)
Test Case 'CaptureModelTests.testCompletionResponseDecodesScopedPickerAndOmitsDescriptorForOlderBob' started at 2026-11-29 14:22:52.666
Test Case 'CaptureModelTests.testCompletionResponseDecodesScopedPickerAndOmitsDescriptorForOlderBob' passed (0.0 seconds)
Test Case 'CaptureModelTests.testCompletionResponseDecodesWikilinkHeadingAndBlockMetadata' started at 2026-11-29 14:22:52.667
Test Case 'CaptureModelTests.testCompletionResponseDecodesWikilinkHeadingAndBlockMetadata' passed (0.0 seconds)
Test Case 'CaptureModelTests.testCompletionResponseDecodesWikilinkMetadataWarningsAndCursorAfter' started at 2026-11-29 14:22:52.667
Test Case 'CaptureModelTests.testCompletionResponseDecodesWikilinkMetadataWarningsAndCursorAfter' passed (0.0 seconds)
Test Case 'CaptureModelTests.testCompletionResponseDecodesWikilinkTaskMetadata' started at 2026-11-29 14:22:52.667
Test Case 'CaptureModelTests.testCompletionResponseDecodesWikilinkTaskMetadata' passed (0.0 seconds)
Test Case 'CaptureModelTests.testDirectiveRefusalsDecodeMachineReadableCodes' started at 2026-11-29 14:22:52.667
Test Case 'CaptureModelTests.testDirectiveRefusalsDecodeMachineReadableCodes' passed (0.0 seconds)
Test Case 'CaptureModelTests.testDrawerTargetAndRowFieldsAreOptionalForOlderBob' started at 2026-11-29 14:22:52.667
Test Case 'CaptureModelTests.testDrawerTargetAndRowFieldsAreOptionalForOlderBob' passed (0.0 seconds)
Test Case 'CaptureModelTests.testMalformedMultiCaptureArrayFailsDecode' started at 2026-11-29 14:22:52.668
Test Case 'CaptureModelTests.testMalformedMultiCaptureArrayFailsDecode' passed (0.0 seconds)
Test Case 'CaptureModelTests.testMalformedTemplateObjectDoesNotFailCaptureParseDecoding' started at 2026-11-29 14:22:52.668
Test Case 'CaptureModelTests.testMalformedTemplateObjectDoesNotFailCaptureParseDecoding' passed (0.0 seconds)
Test Case 'CaptureModelTests.testObsidianOpenURLReturnsNilForEmptyPath' started at 2026-11-29 14:22:52.668
Test Case 'CaptureModelTests.testObsidianOpenURLReturnsNilForEmptyPath' passed (0.0 seconds)
Test Case 'CaptureModelTests.testObsidianOpenURLRoundTripsAbsolutePath' started at 2026-11-29 14:22:52.668
Test Case 'CaptureModelTests.testObsidianOpenURLRoundTripsAbsolutePath' passed (0.0 seconds)
Test Case 'CaptureModelTests.testOlderCapturePayloadKeepsTemplateFieldsAbsent' started at 2026-11-29 14:22:52.668
Test Case 'CaptureModelTests.testOlderCapturePayloadKeepsTemplateFieldsAbsent' passed (0.0 seconds)
Test Case 'CaptureModelTests.testParseResponseDecodesArrayPairDiagnosticRanges' started at 2026-11-29 14:22:52.668
Test Case 'CaptureModelTests.testParseResponseDecodesArrayPairDiagnosticRanges' passed (0.0 seconds)
Test Case 'CaptureModelTests.testParseResponseDecodesBareGlobalDestinationNeedingRoute' started at 2026-11-29 14:22:52.669
Test Case 'CaptureModelTests.testParseResponseDecodesBareGlobalDestinationNeedingRoute' passed (0.0 seconds)
Test Case 'CaptureModelTests.testParseResponseDecodesBatchItemsWhenPresent' started at 2026-11-29 14:22:52.669
Test Case 'CaptureModelTests.testParseResponseDecodesBatchItemsWhenPresent' passed (0.0 seconds)
Test Case 'CaptureModelTests.testParseResponseDecodesEmptySubBulletsArray' started at 2026-11-29 14:22:52.669
Test Case 'CaptureModelTests.testParseResponseDecodesEmptySubBulletsArray' passed (0.1 seconds)
Test Case 'CaptureModelTests.testParseResponseDecodesMissingCollectionsAsEmpty' started at 2026-11-29 14:22:52.769
Test Case 'CaptureModelTests.testParseResponseDecodesMissingCollectionsAsEmpty' passed (0.0 seconds)
Test Case 'CaptureModelTests.testParseResponseDecodesMixedDraftAdjustItem' started at 2026-11-29 14:22:52.769
Test Case 'CaptureModelTests.testParseResponseDecodesMixedDraftAdjustItem' passed (0.0 seconds)
Test Case 'CaptureModelTests.testParseResponseDecodesMixedDraftShiftItem' started at 2026-11-29 14:22:52.769
Test Case 'CaptureModelTests.testParseResponseDecodesMixedDraftShiftItem' passed (0.0 seconds)
Test Case 'CaptureModelTests.testParseResponseDecodesPomodoroAdjustSpec' started at 2026-11-29 14:22:52.770
Test Case 'CaptureModelTests.testParseResponseDecodesPomodoroAdjustSpec' passed (0.0 seconds)
Test Case 'CaptureModelTests.testParseResponseDecodesPomodoroShiftSpec' started at 2026-11-29 14:22:52.770
Test Case 'CaptureModelTests.testParseResponseDecodesPomodoroShiftSpec' passed (0.0 seconds)
Test Case 'CaptureModelTests.testParseResponseDecodesPomodoroStartSuffix' started at 2026-11-29 14:22:52.770
Test Case 'CaptureModelTests.testParseResponseDecodesPomodoroStartSuffix' passed (0.0 seconds)
Test Case 'CaptureModelTests.testParseResponseDecodesRouteOnlyGlobalDestination' started at 2026-11-29 14:22:52.770
Test Case 'CaptureModelTests.testParseResponseDecodesRouteOnlyGlobalDestination' passed (0.0 seconds)
Test Case 'CaptureModelTests.testParseResponseDecodesSubBulletDepthsBeyondTwo' started at 2026-11-29 14:22:52.770
Test Case 'CaptureModelTests.testParseResponseDecodesSubBulletDepthsBeyondTwo' passed (0.1 seconds)
Test Case 'CaptureModelTests.testParseResponseDecodesSubBulletsAndDepthsWhenPresent' started at 2026-11-29 14:22:52.871
Test Case 'CaptureModelTests.testParseResponseDecodesSubBulletsAndDepthsWhenPresent' passed (0.0 seconds)
Test Case 'CaptureModelTests.testParseResponseDecodesTaskBlockIDMarkerAdditions' started at 2026-11-29 14:22:52.871
Test Case 'CaptureModelTests.testParseResponseDecodesTaskBlockIDMarkerAdditions' passed (0.0 seconds)
Test Case 'CaptureModelTests.testParseResponseDecodesUnknownAdditiveKeys' started at 2026-11-29 14:22:52.871
Test Case 'CaptureModelTests.testParseResponseDecodesUnknownAdditiveKeys' passed (0.0 seconds)
Test Case 'CaptureModelTests.testParseResponseDecodesWholeItemStart' started at 2026-11-29 14:22:52.871
Test Case 'CaptureModelTests.testParseResponseDecodesWholeItemStart' passed (0.0 seconds)
Test Case 'CaptureModelTests.testParseResponseIgnoresMismatchedSubBulletDepthsSafely' started at 2026-11-29 14:22:52.871
Test Case 'CaptureModelTests.testParseResponseIgnoresMismatchedSubBulletDepthsSafely' passed (0.0 seconds)
Test Case 'CaptureModelTests.testParseResponseIgnoresNonPositiveSubBulletDepthsSafely' started at 2026-11-29 14:22:52.871
Test Case 'CaptureModelTests.testParseResponseIgnoresNonPositiveSubBulletDepthsSafely' passed (0.0 seconds)
Test Case 'CaptureModelTests.testParseResponseOmitsPomodoroAdjustForOlderBobBinaries' started at 2026-11-29 14:22:52.872
Test Case 'CaptureModelTests.testParseResponseOmitsPomodoroAdjustForOlderBobBinaries' passed (0.0 seconds)
Test Case 'CaptureModelTests.testParseResponseOmitsPomodoroShiftForOlderBobBinaries' started at 2026-11-29 14:22:52.872
Test Case 'CaptureModelTests.testParseResponseOmitsPomodoroShiftForOlderBobBinaries' passed (0.0 seconds)
Test Case 'CaptureModelTests.testParseResponseOmitsPomodoroStartForOlderMarkers' started at 2026-11-29 14:22:52.872
Test Case 'CaptureModelTests.testParseResponseOmitsPomodoroStartForOlderMarkers' passed (0.0 seconds)
Test Case 'CaptureModelTests.testParseResponseSurfacesInvalidAdjustMagnitudeAsDiagnostic' started at 2026-11-29 14:22:52.872
Test Case 'CaptureModelTests.testParseResponseSurfacesInvalidAdjustMagnitudeAsDiagnostic' passed (0.0 seconds)
Test Case 'CaptureModelTests.testParseResponseSynthesizesDepthOneForOlderSubBulletResponses' started at 2026-11-29 14:22:52.872
Test Case 'CaptureModelTests.testParseResponseSynthesizesDepthOneForOlderSubBulletResponses' passed (0.0 seconds)
Test Case 'CaptureModelTests.testPomodoroBlocksAbsentKeyDecodesAsEmpty' started at 2026-11-29 14:22:52.872
Test Case 'CaptureModelTests.testPomodoroBlocksAbsentKeyDecodesAsEmpty' passed (0.0 seconds)
Test Case 'CaptureModelTests.testPomodoroBlocksDecodeAdjustFixture' started at 2026-11-29 14:22:52.873
Test Case 'CaptureModelTests.testPomodoroBlocksDecodeAdjustFixture' passed (0.001 seconds)
Test Case 'CaptureModelTests.testPomodoroBlocksDecodeChainFixture' started at 2026-11-29 14:22:52.873
Test Case 'CaptureModelTests.testPomodoroBlocksDecodeChainFixture' passed (0.001 seconds)
Test Case 'CaptureModelTests.testPomodoroBlocksDecodeCloseFixture' started at 2026-11-29 14:22:52.874
Test Case 'CaptureModelTests.testPomodoroBlocksDecodeCloseFixture' passed (0.0 seconds)
Test Case 'CaptureModelTests.testPomodoroBlocksDecodeCreatedNamedStartFixture' started at 2026-11-29 14:22:52.874
Test Case 'CaptureModelTests.testPomodoroBlocksDecodeCreatedNamedStartFixture' passed (0.0 seconds)
Test Case 'CaptureModelTests.testPomodoroBlocksDecodeShiftFixture' started at 2026-11-29 14:22:52.875
Test Case 'CaptureModelTests.testPomodoroBlocksDecodeShiftFixture' passed (0.0 seconds)
Test Case 'CaptureModelTests.testPomodoroBlocksDecodeStartFixture' started at 2026-11-29 14:22:52.875
Test Case 'CaptureModelTests.testPomodoroBlocksDecodeStartFixture' passed (0.0 seconds)
Test Case 'CaptureModelTests.testPomodoroBlocksMalformedValueDecodesAsEmpty' started at 2026-11-29 14:22:52.875
Test Case 'CaptureModelTests.testPomodoroBlocksMalformedValueDecodesAsEmpty' passed (0.1 seconds)
Test Case 'CaptureModelTests.testPomodoroBlocksUnknownStatusAndChangeDegrade' started at 2026-11-29 14:22:52.976
Test Case 'CaptureModelTests.testPomodoroBlocksUnknownStatusAndChangeDegrade' passed (0.001 seconds)
Test Case 'CaptureModelTests.testPreviewBlockLinesIsJustTheTaskLineForAPlainCapture' started at 2026-11-29 14:22:52.976
Test Case 'CaptureModelTests.testPreviewBlockLinesIsJustTheTaskLineForAPlainCapture' passed (0.0 seconds)
Test Case 'CaptureModelTests.testPreviewBlockLinesOmitsClipForNoClipLivePreview' started at 2026-11-29 14:22:52.976
Test Case 'CaptureModelTests.testPreviewBlockLinesOmitsClipForNoClipLivePreview' passed (0.0 seconds)
Test Case 'CaptureModelTests.testPreviewBlockLinesOrderAuthoredChildrenClipThenScheduleLog' started at 2026-11-29 14:22:52.976
Test Case 'CaptureModelTests.testPreviewBlockLinesOrderAuthoredChildrenClipThenScheduleLog' passed (0.001 seconds)
Test Case 'CaptureModelTests.testProjectNoteDecodesTaskLinksTolerantly' started at 2026-11-29 14:22:52.977
Test Case 'CaptureModelTests.testProjectNoteDecodesTaskLinksTolerantly' passed (0.001 seconds)
Test Case 'CaptureModelTests.testSparsePomodoroStartSummaryStillDecodes' started at 2026-11-29 14:22:52.978
Test Case 'CaptureModelTests.testSparsePomodoroStartSummaryStillDecodes' passed (0.0 seconds)
Test Case 'CaptureModelTests.testSuccessorJSONDecodesTolerantly' started at 2026-11-29 14:22:52.978
Test Case 'CaptureModelTests.testSuccessorJSONDecodesTolerantly' passed (0.001 seconds)
Test Case 'CaptureModelTests.testTaskBlocksAbsentKeyDecodesAsEmpty' started at 2026-11-29 14:22:52.979
Test Case 'CaptureModelTests.testTaskBlocksAbsentKeyDecodesAsEmpty' passed (0.0 seconds)
Test Case 'CaptureModelTests.testTaskBlocksDecodeChildrenFixture' started at 2026-11-29 14:22:52.979
Test Case 'CaptureModelTests.testTaskBlocksDecodeChildrenFixture' passed (0.0 seconds)
Test Case 'CaptureModelTests.testTaskBlocksDecodeLongFixture' started at 2026-11-29 14:22:52.979
Test Case 'CaptureModelTests.testTaskBlocksDecodeLongFixture' passed (0.0 seconds)
Test Case 'CaptureModelTests.testTaskBlocksDecodeSectionFixture' started at 2026-11-29 14:22:52.980
Test Case 'CaptureModelTests.testTaskBlocksDecodeSectionFixture' passed (0.001 seconds)
Test Case 'CaptureModelTests.testTaskBlocksDecodeSubBulletFixture' started at 2026-11-29 14:22:52.980
Test Case 'CaptureModelTests.testTaskBlocksDecodeSubBulletFixture' passed (0.0 seconds)
Test Case 'CaptureModelTests.testTaskBlocksMalformedValueDecodesAsEmpty' started at 2026-11-29 14:22:52.981
Test Case 'CaptureModelTests.testTaskBlocksMalformedValueDecodesAsEmpty' passed (0.0 seconds)
Test Case 'CaptureModelTests.testTaskCompleteDecodesNewTextAndLedgerNames' started at 2026-11-29 14:22:52.981
Test Case 'CaptureModelTests.testTaskCompleteDecodesNewTextAndLedgerNames' passed (0.001 seconds)
Test Case 'CaptureModelTests.testTaskCompleteDecodesTolerantly' started at 2026-11-29 14:22:52.982
Test Case 'CaptureModelTests.testTaskCompleteDecodesTolerantly' passed (0.001 seconds)
Test Case 'CaptureModelTests.testTaskIDSuccessDecodesParentReplacementAndOmitsForOlderBob' started at 2026-11-29 14:22:52.982
Test Case 'CaptureModelTests.testTaskIDSuccessDecodesParentReplacementAndOmitsForOlderBob' passed (0.0 seconds)
Test Case 'CaptureModelTests.testTemplateExecutionFixturesDecodeSummaryAndOneRowLegacyShape' started at 2026-11-29 14:22:52.982
Test Case 'CaptureModelTests.testTemplateExecutionFixturesDecodeSummaryAndOneRowLegacyShape' passed (0.001 seconds)
Test Case 'CaptureModelTests.testTemplateParseFixtureDecodesRangesRowsFieldsAndSlotSpans' started at 2026-11-29 14:22:52.983
Test Case 'CaptureModelTests.testTemplateParseFixtureDecodesRangesRowsFieldsAndSlotSpans' passed (0.0 seconds)
Test Case 'CaptureModelTests.testTemplateParseStateFixturesDecodeNoRowsAndArityError' started at 2026-11-29 14:22:52.984
Test Case 'CaptureModelTests.testTemplateParseStateFixturesDecodeNoRowsAndArityError' passed (0.0 seconds)
Test Case 'CaptureModelTests.testThemesResponseDecodesConfiguredThemesAndOmitsForOlderBob' started at 2026-11-29 14:22:52.984
Test Case 'CaptureModelTests.testThemesResponseDecodesConfiguredThemesAndOmitsForOlderBob' passed (0.0 seconds)
Test Case 'CaptureModelTests.testUtf16RangeRoundTripsEmojiMarker' started at 2026-11-29 14:22:52.984
Test Case 'CaptureModelTests.testUtf16RangeRoundTripsEmojiMarker' passed (0.0 seconds)
Test Case 'CaptureModelTests.testValidatedSpanRangesRejectMalformedUtf8AndOverlaps' started at 2026-11-29 14:22:52.984
Test Case 'CaptureModelTests.testValidatedSpanRangesRejectMalformedUtf8AndOverlaps' passed (0.0 seconds)
Test Suite 'CaptureModelTests' passed at 2026-11-29 14:22:52.984
	 Executed 125 tests, with 0 failures (0 unexpected) in 1.136 (1.136) seconds
Test Suite 'CaptureMoveChoiceTests' started at 2026-11-29 14:22:52.985
Test Case 'CaptureMoveChoiceTests.testAnswersUseBobChoicesAndAdvancePastLockedRows' started at 2026-11-29 14:22:52.985
Test Case 'CaptureMoveChoiceTests.testAnswersUseBobChoicesAndAdvancePastLockedRows' passed (0.0 seconds)
Test Case 'CaptureMoveChoiceTests.testCaptureRefusalDecodesMoveChoiceAndOldBobOmitsIt' started at 2026-11-29 14:22:52.985
Test Case 'CaptureMoveChoiceTests.testCaptureRefusalDecodesMoveChoiceAndOldBobOmitsIt' passed (0.0 seconds)
Test Case 'CaptureMoveChoiceTests.testCaptureSuccessDecodesBobMoveChoiceSlotAndRows' started at 2026-11-29 14:22:52.985
Test Case 'CaptureMoveChoiceTests.testCaptureSuccessDecodesBobMoveChoiceSlotAndRows' passed (0.001 seconds)
Test Case 'CaptureMoveChoiceTests.testChoiceGhostRequiresExactDraftAndUTF8Anchor' started at 2026-11-29 14:22:52.986
Test Case 'CaptureMoveChoiceTests.testChoiceGhostRequiresExactDraftAndUTF8Anchor' passed (0.0 seconds)
Test Case 'CaptureMoveChoiceTests.testFilterSelectAllRetainsExplicitLinkAndSerializesInParentOrder' started at 2026-11-29 14:22:52.986
Test Case 'CaptureMoveChoiceTests.testFilterSelectAllRetainsExplicitLinkAndSerializesInParentOrder' passed (0.0 seconds)
Test Case 'CaptureMoveChoiceTests.testLeaveIsDefaultAndHighlightNeverSelects' started at 2026-11-29 14:22:52.987
Test Case 'CaptureMoveChoiceTests.testLeaveIsDefaultAndHighlightNeverSelects' passed (0.0 seconds)
Test Case 'CaptureMoveChoiceTests.testMalformedMoveChoiceDegradesWithoutFailingCapture' started at 2026-11-29 14:22:52.987
Test Case 'CaptureMoveChoiceTests.testMalformedMoveChoiceDegradesWithoutFailingCapture' passed (0.0 seconds)
Test Case 'CaptureMoveChoiceTests.testMoveAndLinkCountOnlyCountsChoicesThatAddALink' started at 2026-11-29 14:22:52.987
Test Case 'CaptureMoveChoiceTests.testMoveAndLinkCountOnlyCountsChoicesThatAddALink' passed (0.0 seconds)
Test Case 'CaptureMoveChoiceTests.testRealBobAnsweredFixturesAndNotification' started at 2026-11-29 14:22:52.987
Test Case 'CaptureMoveChoiceTests.testRealBobAnsweredFixturesAndNotification' passed (0.002 seconds)
Test Case 'CaptureMoveChoiceTests.testReseedKeepsSurvivingKeysAndNameRequiresColonEvenWhenHeld' started at 2026-11-29 14:22:52.989
Test Case 'CaptureMoveChoiceTests.testReseedKeepsSurvivingKeysAndNameRequiresColonEvenWhenHeld' passed (0.0 seconds)
Test Case 'CaptureMoveChoiceTests.testSectionsRetainFirstOccurrenceAndPresentationCopy' started at 2026-11-29 14:22:52.989
Test Case 'CaptureMoveChoiceTests.testSectionsRetainFirstOccurrenceAndPresentationCopy' passed (0.0 seconds)
Test Case 'CaptureMoveChoiceTests.testToggleSelectAllAndClearRespectDisabledRows' started at 2026-11-29 14:22:52.989
Test Case 'CaptureMoveChoiceTests.testToggleSelectAllAndClearRespectDisabledRows' passed (0.0 seconds)
Test Suite 'CaptureMoveChoiceTests' passed at 2026-11-29 14:22:52.989
	 Executed 12 tests, with 0 failures (0 unexpected) in 0.004 (0.004) seconds
Test Suite 'CaptureNoteGotoScopeStateTests' started at 2026-11-29 14:22:52.989
Test Case 'CaptureNoteGotoScopeStateTests.testChipSnapshotKeepsAppliedAndDesiredScopeProvenance' started at 2026-11-29 14:22:52.989
Test Case 'CaptureNoteGotoScopeStateTests.testChipSnapshotKeepsAppliedAndDesiredScopeProvenance' passed (0.0 seconds)
Test Case 'CaptureNoteGotoScopeStateTests.testLatestFailureRestoresTheAppliedSnapshotScope' started at 2026-11-29 14:22:52.989
Test Case 'CaptureNoteGotoScopeStateTests.testLatestFailureRestoresTheAppliedSnapshotScope' passed (0.0 seconds)
Test Case 'CaptureNoteGotoScopeStateTests.testLatestToggleAppliesScopeAndCandidatesTogether' started at 2026-11-29 14:22:52.989
Test Case 'CaptureNoteGotoScopeStateTests.testLatestToggleAppliesScopeAndCandidatesTogether' passed (0.0 seconds)
Test Case 'CaptureNoteGotoScopeStateTests.testNewIdenticalDraftSessionRejectsOldResponse' started at 2026-11-29 14:22:52.989
Test Case 'CaptureNoteGotoScopeStateTests.testNewIdenticalDraftSessionRejectsOldResponse' passed (0.0 seconds)
Test Suite 'CaptureNoteGotoScopeStateTests' passed at 2026-11-29 14:22:52.990
	 Executed 4 tests, with 0 failures (0 unexpected) in 0.0 (0.0) seconds
Test Suite 'CaptureNotebookPresentationTests' started at 2026-11-29 14:22:52.990
Test Case 'CaptureNotebookPresentationTests.testConsecutiveNotebookNotesGroupByRouteAndSplitAtOtherKinds' started at 2026-11-29 14:22:52.990
Test Case 'CaptureNotebookPresentationTests.testConsecutiveNotebookNotesGroupByRouteAndSplitAtOtherKinds' passed (0.001 seconds)
Test Case 'CaptureNotebookPresentationTests.testCreateFilePairsToItsNotebookItemByPathAndAction' started at 2026-11-29 14:22:52.990
Test Case 'CaptureNotebookPresentationTests.testCreateFilePairsToItsNotebookItemByPathAndAction' passed (0.001 seconds)
Test Case 'CaptureNotebookPresentationTests.testCreationParentOmitsMissingShortAndBlankMetadata' started at 2026-11-29 14:22:52.991
Test Case 'CaptureNotebookPresentationTests.testCreationParentOmitsMissingShortAndBlankMetadata' passed (0.0 seconds)
Test Case 'CaptureNotebookPresentationTests.testCreationParentUsesPenultimateBreadcrumbComponent' started at 2026-11-29 14:22:52.991
Test Case 'CaptureNotebookPresentationTests.testCreationParentUsesPenultimateBreadcrumbComponent' passed (0.101 seconds)
Test Case 'CaptureNotebookPresentationTests.testGroupedNotesPreserveExistingNewAndTopDestinations' started at 2026-11-29 14:22:53.092
Test Case 'CaptureNotebookPresentationTests.testGroupedNotesPreserveExistingNewAndTopDestinations' passed (0.001 seconds)
Test Case 'CaptureNotebookPresentationTests.testGroupedNotesSplitOnMissingMetadataRouteChangeAndSeparatedOccurrences' started at 2026-11-29 14:22:53.093
Test Case 'CaptureNotebookPresentationTests.testGroupedNotesSplitOnMissingMetadataRouteChangeAndSeparatedOccurrences' passed (0.0 seconds)
Test Case 'CaptureNotebookPresentationTests.testMalformedOptionalNotebookMetadataAndCandidateRoleAreIgnored' started at 2026-11-29 14:22:53.093
Test Case 'CaptureNotebookPresentationTests.testMalformedOptionalNotebookMetadataAndCandidateRoleAreIgnored' passed (0.0 seconds)
Test Case 'CaptureNotebookPresentationTests.testNestedCreationHeadlineNotificationAndFilePairing' started at 2026-11-29 14:22:53.093
Test Case 'CaptureNotebookPresentationTests.testNestedCreationHeadlineNotificationAndFilePairing' passed (0.0 seconds)
Test Case 'CaptureNotebookPresentationTests.testNotebookMetadataDrivesSectionAndChildNoteCopy' started at 2026-11-29 14:22:53.094
Test Case 'CaptureNotebookPresentationTests.testNotebookMetadataDrivesSectionAndChildNoteCopy' passed (0.001 seconds)
Test Case 'CaptureNotebookPresentationTests.testNotebookNotificationsUseNotebookCopyForSingleAndBatchItems' started at 2026-11-29 14:22:53.094
Test Case 'CaptureNotebookPresentationTests.testNotebookNotificationsUseNotebookCopyForSingleAndBatchItems' passed (0.001 seconds)
Test Case 'CaptureNotebookPresentationTests.testNotebookRouteAndParentCompletionMetadataDecode' started at 2026-11-29 14:22:53.095
Test Case 'CaptureNotebookPresentationTests.testNotebookRouteAndParentCompletionMetadataDecode' passed (0.001 seconds)
Test Case 'CaptureNotebookPresentationTests.testNotebookSectionEditorHelpUsesBobSpanMetadataAndBounds' started at 2026-11-29 14:22:53.096
Test Case 'CaptureNotebookPresentationTests.testNotebookSectionEditorHelpUsesBobSpanMetadataAndBounds' passed (0.1 seconds)
Test Suite 'CaptureNotebookPresentationTests' passed at 2026-11-29 14:22:53.196
	 Executed 12 tests, with 0 failures (0 unexpected) in 0.207 (0.207) seconds
Test Suite 'CaptureOfferCloseDecodingTests' started at 2026-11-29 14:22:53.197
Test Case 'CaptureOfferCloseDecodingTests.testLegacyBobPayloadWithoutCloseStillDecodes' started at 2026-11-29 14:22:53.197
Test Case 'CaptureOfferCloseDecodingTests.testLegacyBobPayloadWithoutCloseStillDecodes' passed (0.001 seconds)
Test Case 'CaptureOfferCloseDecodingTests.testMalformedAdditionsDegradeWithoutDroppingTheCapture' started at 2026-11-29 14:22:53.197
Test Case 'CaptureOfferCloseDecodingTests.testMalformedAdditionsDegradeWithoutDroppingTheCapture' passed (0.102 seconds)
Test Case 'CaptureOfferCloseDecodingTests.testOfferCloseRefusalPayloadsRetainTheirCurrentOffers' started at 2026-11-29 14:22:53.300
Test Case 'CaptureOfferCloseDecodingTests.testOfferCloseRefusalPayloadsRetainTheirCurrentOffers' passed (0.001 seconds)
Test Case 'CaptureOfferCloseDecodingTests.testRealBobPreviewAndWriteFixturesDecodeOfferCloseFields' started at 2026-11-29 14:22:53.301
Test Case 'CaptureOfferCloseDecodingTests.testRealBobPreviewAndWriteFixturesDecodeOfferCloseFields' passed (0.001 seconds)
Test Suite 'CaptureOfferCloseDecodingTests' passed at 2026-11-29 14:22:53.302
	 Executed 4 tests, with 0 failures (0 unexpected) in 0.105 (0.105) seconds
Test Suite 'CaptureOpenHintPresentationTests' started at 2026-11-29 14:22:53.302
Test Case 'CaptureOpenHintPresentationTests.testCapsVisibleRowsAndReportsOverflow' started at 2026-11-29 14:22:53.302
Test Case 'CaptureOpenHintPresentationTests.testCapsVisibleRowsAndReportsOverflow' passed (0.0 seconds)
Test Case 'CaptureOpenHintPresentationTests.testEmptyLabelFallsBackAndOtherRolesUseDocSymbol' started at 2026-11-29 14:22:53.302
Test Case 'CaptureOpenHintPresentationTests.testEmptyLabelFallsBackAndOtherRolesUseDocSymbol' passed (0.0 seconds)
Test Case 'CaptureOpenHintPresentationTests.testEmptyPlanIsUnavailable' started at 2026-11-29 14:22:53.302
Test Case 'CaptureOpenHintPresentationTests.testEmptyPlanIsUnavailable' passed (0.0 seconds)
Test Case 'CaptureOpenHintPresentationTests.testMissingPlanIsAvailableWithGenericCopyAndNoRows' started at 2026-11-29 14:22:53.302
Test Case 'CaptureOpenHintPresentationTests.testMissingPlanIsAvailableWithGenericCopyAndNoRows' passed (0.0 seconds)
Test Case 'CaptureOpenHintPresentationTests.testNoteAndDayRowsAndAccessibilityMatchTheExample' started at 2026-11-29 14:22:53.302
Test Case 'CaptureOpenHintPresentationTests.testNoteAndDayRowsAndAccessibilityMatchTheExample' passed (0.0 seconds)
Test Suite 'CaptureOpenHintPresentationTests' passed at 2026-11-29 14:22:53.302
	 Executed 5 tests, with 0 failures (0 unexpected) in 0.001 (0.001) seconds
Test Suite 'CaptureOpenPlanTests' started at 2026-11-29 14:22:53.302
Test Case 'CaptureOpenPlanTests.testBobNotesAreDeduplicatedAndNotificationPayloadRoundTrips' started at 2026-11-29 14:22:53.302
Test Case 'CaptureOpenPlanTests.testBobNotesAreDeduplicatedAndNotificationPayloadRoundTrips' passed (0.0 seconds)
Test Case 'CaptureOpenPlanTests.testCaptureSuccessDistinguishesMissingAndEmptyOpenNotes' started at 2026-11-29 14:22:53.303
Test Case 'CaptureOpenPlanTests.testCaptureSuccessDistinguishesMissingAndEmptyOpenNotes' passed (0.0 seconds)
Test Case 'CaptureOpenPlanTests.testCaptureSuccessDropsOnlyMalformedOpenNoteEntries' started at 2026-11-29 14:22:53.303
Test Case 'CaptureOpenPlanTests.testCaptureSuccessDropsOnlyMalformedOpenNoteEntries' passed (0.0 seconds)
Test Case 'CaptureOpenPlanTests.testDecodesBobOpenNotesAndDropsBadEntriesAndOptionalValues' started at 2026-11-29 14:22:53.303
Test Case 'CaptureOpenPlanTests.testDecodesBobOpenNotesAndDropsBadEntriesAndOptionalValues' passed (0.0 seconds)
Test Case 'CaptureOpenPlanTests.testDecodesRealBobLinkedTaskOpenNotesFixture' started at 2026-11-29 14:22:53.303
Test Case 'CaptureOpenPlanTests.testDecodesRealBobLinkedTaskOpenNotesFixture' passed (0.0 seconds)
Test Case 'CaptureOpenPlanTests.testLegacyDayFileLabelIsToday' started at 2026-11-29 14:22:53.304
Test Case 'CaptureOpenPlanTests.testLegacyDayFileLabelIsToday' passed (0.0 seconds)
Test Case 'CaptureOpenPlanTests.testLegacyPlanDeduplicatesCaptureTargetsInOrder' started at 2026-11-29 14:22:53.304
Test Case 'CaptureOpenPlanTests.testLegacyPlanDeduplicatesCaptureTargetsInOrder' passed (0.0 seconds)
Test Case 'CaptureOpenPlanTests.testOpenNotesURLEncodesHashInPath' started at 2026-11-29 14:22:53.304
Test Case 'CaptureOpenPlanTests.testOpenNotesURLEncodesHashInPath' passed (0.0 seconds)
Test Case 'CaptureOpenPlanTests.testOpenNotesURLEncodesValuesAndIncludesLineRefAndBlock' started at 2026-11-29 14:22:53.304
Test Case 'CaptureOpenPlanTests.testOpenNotesURLEncodesValuesAndIncludesLineRefAndBlock' passed (0.1 seconds)
Test Case 'CaptureOpenPlanTests.testOpenNotesURLTruncatesToEightAndReportsTotal' started at 2026-11-29 14:22:53.405
Test Case 'CaptureOpenPlanTests.testOpenNotesURLTruncatesToEightAndReportsTotal' passed (0.0 seconds)
Test Suite 'CaptureOpenPlanTests' passed at 2026-11-29 14:22:53.405
	 Executed 10 tests, with 0 failures (0 unexpected) in 0.102 (0.102) seconds
Test Suite 'CapturePanelPlacementTests' started at 2026-11-29 14:22:53.405
Test Case 'CapturePanelPlacementTests.testCachesPerVisibleFrame' started at 2026-11-29 14:22:53.405
Test Case 'CapturePanelPlacementTests.testCachesPerVisibleFrame' passed (0.0 seconds)
Test Case 'CapturePanelPlacementTests.testInvalidateForgetsCachedTop' started at 2026-11-29 14:22:53.405
Test Case 'CapturePanelPlacementTests.testInvalidateForgetsCachedTop' passed (0.0 seconds)
Test Case 'CapturePanelPlacementTests.testOriginYPreservesTopEdge' started at 2026-11-29 14:22:53.405
Test Case 'CapturePanelPlacementTests.testOriginYPreservesTopEdge' passed (0.0 seconds)
Test Case 'CapturePanelPlacementTests.testStoresProvidedTop' started at 2026-11-29 14:22:53.405
Test Case 'CapturePanelPlacementTests.testStoresProvidedTop' passed (0.0 seconds)
Test Suite 'CapturePanelPlacementTests' passed at 2026-11-29 14:22:53.405
	 Executed 4 tests, with 0 failures (0 unexpected) in 0.0 (0.0) seconds
Test Suite 'CapturePickerHelpersTests' started at 2026-11-29 14:22:53.405
Test Case 'CapturePickerHelpersTests.testAcceleratorsMatchTheStashAlphabetAndRespectEntryCount' started at 2026-11-29 14:22:53.405
Test Case 'CapturePickerHelpersTests.testAcceleratorsMatchTheStashAlphabetAndRespectEntryCount' passed (0.0 seconds)
Test Case 'CapturePickerHelpersTests.testRelativeAgeUsesStashWordingAndVoiceOverExpansion' started at 2026-11-29 14:22:53.405
Test Case 'CapturePickerHelpersTests.testRelativeAgeUsesStashWordingAndVoiceOverExpansion' passed (0.0 seconds)
Test Case 'CapturePickerHelpersTests.testSelectionClampsAndWrapsInBothDirections' started at 2026-11-29 14:22:53.405
Test Case 'CapturePickerHelpersTests.testSelectionClampsAndWrapsInBothDirections' passed (0.0 seconds)
Test Suite 'CapturePickerHelpersTests' passed at 2026-11-29 14:22:53.406
	 Executed 3 tests, with 0 failures (0 unexpected) in 0.0 (0.0) seconds
Test Suite 'CapturePickerPresentationTests' started at 2026-11-29 14:22:53.406
Test Case 'CapturePickerPresentationTests.testAccessibilityLabel' started at 2026-11-29 14:22:53.406
Test Case 'CapturePickerPresentationTests.testAccessibilityLabel' passed (0.004 seconds)
Test Case 'CapturePickerPresentationTests.testBobSurfacesBobRoute' started at 2026-11-29 14:22:53.409
Test Case 'CapturePickerPresentationTests.testBobSurfacesBobRoute' passed (0.104 seconds)
Test Case 'CapturePickerPresentationTests.testCoalescedMergesNonzeroAndSparsePositions' started at 2026-11-29 14:22:53.513
Test Case 'CapturePickerPresentationTests.testCoalescedMergesNonzeroAndSparsePositions' passed (0.0 seconds)
Test Case 'CapturePickerPresentationTests.testConsecutiveBeatsScatteredEndToEnd' started at 2026-11-29 14:22:53.513
Test Case 'CapturePickerPresentationTests.testConsecutiveBeatsScatteredEndToEnd' passed (0.005 seconds)
Test Case 'CapturePickerPresentationTests.testDirectTextMatchOutranksPomodoroNameMatch' started at 2026-11-29 14:22:53.518
Test Case 'CapturePickerPresentationTests.testDirectTextMatchOutranksPomodoroNameMatch' passed (0.005 seconds)
Test Case 'CapturePickerPresentationTests.testDuplicateNamesStaySeparateAndCurrentEntryFormatsTime' started at 2026-11-29 14:22:53.523
Test Case 'CapturePickerPresentationTests.testDuplicateNamesStaySeparateAndCurrentEntryFormatsTime' passed (0.005 seconds)
Test Case 'CapturePickerPresentationTests.testDuplicateReplacementDedupe' started at 2026-11-29 14:22:53.528
Test Case 'CapturePickerPresentationTests.testDuplicateReplacementDedupe' passed (0.005 seconds)
Test Case 'CapturePickerPresentationTests.testFilteredPomodoroChips' started at 2026-11-29 14:22:53.533
Test Case 'CapturePickerPresentationTests.testFilteredPomodoroChips' passed (0.01 seconds)
Test Case 'CapturePickerPresentationTests.testFixRanksBoundaryAboveMidWord' started at 2026-11-29 14:22:53.543
Test Case 'CapturePickerPresentationTests.testFixRanksBoundaryAboveMidWord' passed (0.005 seconds)
Test Case 'CapturePickerPresentationTests.testGroupedRowsFollowBobOrder' started at 2026-11-29 14:22:53.548
Test Case 'CapturePickerPresentationTests.testGroupedRowsFollowBobOrder' passed (0.005 seconds)
Test Case 'CapturePickerPresentationTests.testGroupedRowsOmitPomodoroChip' started at 2026-11-29 14:22:53.552
Test Case 'CapturePickerPresentationTests.testGroupedRowsOmitPomodoroChip' passed (0.005 seconds)
Test Case 'CapturePickerPresentationTests.testGroupedSectionOrderTitlesOrdinalsAndCounts' started at 2026-11-29 14:22:53.557
Test Case 'CapturePickerPresentationTests.testGroupedSectionOrderTitlesOrdinalsAndCounts' passed (0.005 seconds)
Test Case 'CapturePickerPresentationTests.testGroupedVisibleRowBudgetClamps' started at 2026-11-29 14:22:53.562
Test Case 'CapturePickerPresentationTests.testGroupedVisibleRowBudgetClamps' passed (0.005 seconds)
Test Case 'CapturePickerPresentationTests.testHighlightRangesMapIntoTextAndLocator' started at 2026-11-29 14:22:53.567
Test Case 'CapturePickerPresentationTests.testHighlightRangesMapIntoTextAndLocator' passed (0.11 seconds)
Test Case 'CapturePickerPresentationTests.testLaterSurfacesLaterTasks' started at 2026-11-29 14:22:53.677
Test Case 'CapturePickerPresentationTests.testLaterSurfacesLaterTasks' passed (0.004 seconds)
Test Case 'CapturePickerPresentationTests.testLeadingCaretIsIgnored' started at 2026-11-29 14:22:53.681
Test Case 'CapturePickerPresentationTests.testLeadingCaretIsIgnored' passed (0.006 seconds)
Test Case 'CapturePickerPresentationTests.testMultiTokenANDIsOrderIndependent' started at 2026-11-29 14:22:53.687
Test Case 'CapturePickerPresentationTests.testMultiTokenANDIsOrderIndependent' passed (0.01 seconds)
Test Case 'CapturePickerPresentationTests.testNavigationFirstLastAndResolvedSelection' started at 2026-11-29 14:22:53.697
Test Case 'CapturePickerPresentationTests.testNavigationFirstLastAndResolvedSelection' passed (0.005 seconds)
Test Case 'CapturePickerPresentationTests.testNavigationNextPreviousWrap' started at 2026-11-29 14:22:53.702
Test Case 'CapturePickerPresentationTests.testNavigationNextPreviousWrap' passed (0.005 seconds)
Test Case 'CapturePickerPresentationTests.testNavigationPageClamps' started at 2026-11-29 14:22:53.706
Test Case 'CapturePickerPresentationTests.testNavigationPageClamps' passed (0.005 seconds)
Test Case 'CapturePickerPresentationTests.testNoActiveTasksEmptyState' started at 2026-11-29 14:22:53.711
Test Case 'CapturePickerPresentationTests.testNoActiveTasksEmptyState' passed (0.0 seconds)
Test Case 'CapturePickerPresentationTests.testNoMatchesEmptyState' started at 2026-11-29 14:22:53.711
Test Case 'CapturePickerPresentationTests.testNoMatchesEmptyState' passed (0.005 seconds)
Test Case 'CapturePickerPresentationTests.testNoteScopeTokenKeepsRouteAndCaption' started at 2026-11-29 14:22:53.716
Test Case 'CapturePickerPresentationTests.testNoteScopeTokenKeepsRouteAndCaption' passed (0.0 seconds)
Test Case 'CapturePickerPresentationTests.testPomodoroSummaries' started at 2026-11-29 14:22:53.716
Test Case 'CapturePickerPresentationTests.testPomodoroSummaries' passed (0.005 seconds)
Test Case 'CapturePickerPresentationTests.testProjectTaskScopeTokenHasNoRouteAndCaptionFollowsMarker' started at 2026-11-29 14:22:53.721
Test Case 'CapturePickerPresentationTests.testProjectTaskScopeTokenHasNoRouteAndCaptionFollowsMarker' passed (0.0 seconds)
Test Case 'CapturePickerPresentationTests.testRowIdentityInsertionAndBobIndex' started at 2026-11-29 14:22:53.721
Test Case 'CapturePickerPresentationTests.testRowIdentityInsertionAndBobIndex' passed (0.005 seconds)
Test Case 'CapturePickerPresentationTests.testSectionOnlyMatchesTieInBobOrder' started at 2026-11-29 14:22:53.726
Test Case 'CapturePickerPresentationTests.testSectionOnlyMatchesTieInBobOrder' passed (0.006 seconds)
Test Case 'CapturePickerPresentationTests.testTaskStatusDisplayNames' started at 2026-11-29 14:22:53.732
Test Case 'CapturePickerPresentationTests.testTaskStatusDisplayNames' passed (0.0 seconds)
Test Case 'CapturePickerPresentationTests.testTaskStatusFallsBackToNameSymbolOrOther' started at 2026-11-29 14:22:53.732
Test Case 'CapturePickerPresentationTests.testTaskStatusFallsBackToNameSymbolOrOther' passed (0.0 seconds)
Test Case 'CapturePickerPresentationTests.testTaskStatusMapsBobSymbols' started at 2026-11-29 14:22:53.732
Test Case 'CapturePickerPresentationTests.testTaskStatusMapsBobSymbols' passed (0.0 seconds)
Test Case 'CapturePickerPresentationTests.testTimeRangeFormatting' started at 2026-11-29 14:22:53.732
Test Case 'CapturePickerPresentationTests.testTimeRangeFormatting' passed (0.0 seconds)
Test Case 'CapturePickerPresentationTests.testUnnamedPlaceholderAndOtherBucket' started at 2026-11-29 14:22:53.732
Test Case 'CapturePickerPresentationTests.testUnnamedPlaceholderAndOtherBucket' passed (0.004 seconds)
Test Suite 'CapturePickerPresentationTests' passed at 2026-11-29 14:22:53.737
	 Executed 32 tests, with 0 failures (0 unexpected) in 0.331 (0.331) seconds
Test Suite 'CapturePlaceMenuPresentationTests' started at 2026-11-29 14:22:53.737
Test Case 'CapturePlaceMenuPresentationTests.testBareBulletHashNeedsSectionAndExistingSectionAllowsNestedNotes' started at 2026-11-29 14:22:53.737
Test Case 'CapturePlaceMenuPresentationTests.testBareBulletHashNeedsSectionAndExistingSectionAllowsNestedNotes' passed (0.0 seconds)
Test Case 'CapturePlaceMenuPresentationTests.testBulletDrawerTypedQueryUsesBobRowsAndContinuation' started at 2026-11-29 14:22:53.737
Test Case 'CapturePlaceMenuPresentationTests.testBulletDrawerTypedQueryUsesBobRowsAndContinuation' passed (0.001 seconds)
Test Case 'CapturePlaceMenuPresentationTests.testEmptyNotebookBulletMenuKeepsBobHintWithoutInventingRows' started at 2026-11-29 14:22:53.738
Test Case 'CapturePlaceMenuPresentationTests.testEmptyNotebookBulletMenuKeepsBobHintWithoutInventingRows' passed (0.0 seconds)
Test Case 'CapturePlaceMenuPresentationTests.testEmptyNotebookMenuUsesBobHintAndKeepsUnknownMenuValues' started at 2026-11-29 14:22:53.738
Test Case 'CapturePlaceMenuPresentationTests.testEmptyNotebookMenuUsesBobHintAndKeepsUnknownMenuValues' passed (0.0 seconds)
Test Case 'CapturePlaceMenuPresentationTests.testEmptyQueryOpensWithOnThisTaskAndRecentGroupsAndNothingSelected' started at 2026-11-29 14:22:53.738
Test Case 'CapturePlaceMenuPresentationTests.testEmptyQueryOpensWithOnThisTaskAndRecentGroupsAndNothingSelected' passed (0.0 seconds)
Test Case 'CapturePlaceMenuPresentationTests.testFooterShowsBobsConsequenceForTheSelectedRow' started at 2026-11-29 14:22:53.739
Test Case 'CapturePlaceMenuPresentationTests.testFooterShowsBobsConsequenceForTheSelectedRow' passed (0.0 seconds)
Test Case 'CapturePlaceMenuPresentationTests.testGluedEmptyNotebookOmitsPlaceMenuChrome' started at 2026-11-29 14:22:53.739
Test Case 'CapturePlaceMenuPresentationTests.testGluedEmptyNotebookOmitsPlaceMenuChrome' passed (0.0 seconds)
Test Case 'CapturePlaceMenuPresentationTests.testGluedNotebookRowOmitsBulletContinuation' started at 2026-11-29 14:22:53.740
Test Case 'CapturePlaceMenuPresentationTests.testGluedNotebookRowOmitsBulletContinuation' passed (0.0 seconds)
Test Case 'CapturePlaceMenuPresentationTests.testHeaderCaptionSkipsPartsBobLeftOut' started at 2026-11-29 14:22:53.740
Test Case 'CapturePlaceMenuPresentationTests.testHeaderCaptionSkipsPartsBobLeftOut' passed (0.0 seconds)
Test Case 'CapturePlaceMenuPresentationTests.testMissingTargetReturnsNoRowsAndStillNamesTheTask' started at 2026-11-29 14:22:53.740
Test Case 'CapturePlaceMenuPresentationTests.testMissingTargetReturnsNoRowsAndStillNamesTheTask' passed (0.0 seconds)
Test Case 'CapturePlaceMenuPresentationTests.testNotebookCreateAndDraftRowsKeepBobOrderAndIdentity' started at 2026-11-29 14:22:53.740
Test Case 'CapturePlaceMenuPresentationTests.testNotebookCreateAndDraftRowsKeepBobOrderAndIdentity' passed (0.0 seconds)
Test Case 'CapturePlaceMenuPresentationTests.testNotebookCreateRowUsesBobsLabelAndPrefix' started at 2026-11-29 14:22:53.741
Test Case 'CapturePlaceMenuPresentationTests.testNotebookCreateRowUsesBobsLabelAndPrefix' passed (0.0 seconds)
Test Case 'CapturePlaceMenuPresentationTests.testNotebookMenuUsesBobsChromeGroupsAndEmptyHint' started at 2026-11-29 14:22:53.741
Test Case 'CapturePlaceMenuPresentationTests.testNotebookMenuUsesBobsChromeGroupsAndEmptyHint' passed (0.0 seconds)
Test Case 'CapturePlaceMenuPresentationTests.testNotebookNearMissAndRefusedRowsStayUnselected' started at 2026-11-29 14:22:53.741
Test Case 'CapturePlaceMenuPresentationTests.testNotebookNearMissAndRefusedRowsStayUnselected' passed (0.0 seconds)
Test Case 'CapturePlaceMenuPresentationTests.testOldCompletionPayloadStillDecodesWithoutPlaceMenuAndKeepsDrawerFallback' started at 2026-11-29 14:22:53.742
Test Case 'CapturePlaceMenuPresentationTests.testOldCompletionPayloadStillDecodesWithoutPlaceMenuAndKeepsDrawerFallback' passed (0.0 seconds)
Test Case 'CapturePlaceMenuPresentationTests.testPlainTaskOffersRecentDrawers' started at 2026-11-29 14:22:53.742
Test Case 'CapturePlaceMenuPresentationTests.testPlainTaskOffersRecentDrawers' passed (0.0 seconds)
Test Case 'CapturePlaceMenuPresentationTests.testProjectTaskUsesH2DrawersAndBobConsequence' started at 2026-11-29 14:22:53.742
Test Case 'CapturePlaceMenuPresentationTests.testProjectTaskUsesH2DrawersAndBobConsequence' passed (0.0 seconds)
Test Case 'CapturePlaceMenuPresentationTests.testQueryTextDropsTheGluedHashAndLiteralQuote' started at 2026-11-29 14:22:53.743
Test Case 'CapturePlaceMenuPresentationTests.testQueryTextDropsTheGluedHashAndLiteralQuote' passed (0.0 seconds)
Test Case 'CapturePlaceMenuPresentationTests.testRawBobRowsAndCountsRenderWithoutSwiftInference' started at 2026-11-29 14:22:53.743
Test Case 'CapturePlaceMenuPresentationTests.testRawBobRowsAndCountsRenderWithoutSwiftInference' passed (0.0 seconds)
Test Case 'CapturePlaceMenuPresentationTests.testRefusedRowBeforeAnEnabledRowStaysVisibleAndDoesNotBecomeTheSelection' started at 2026-11-29 14:22:53.743
Test Case 'CapturePlaceMenuPresentationTests.testRefusedRowBeforeAnEnabledRowStaysVisibleAndDoesNotBecomeTheSelection' passed (0.0 seconds)
Test Case 'CapturePlaceMenuPresentationTests.testRefusedRowShowsBobsReasonIsDisabledAndFooterRepeatsIt' started at 2026-11-29 14:22:53.743
Test Case 'CapturePlaceMenuPresentationTests.testRefusedRowShowsBobsReasonIsDisabledAndFooterRepeatsIt' passed (0.0 seconds)
Test Case 'CapturePlaceMenuPresentationTests.testRowIndexIsTheCandidateIndexForSelection' started at 2026-11-29 14:22:53.744
Test Case 'CapturePlaceMenuPresentationTests.testRowIndexIsTheCandidateIndexForSelection' passed (0.0 seconds)
Test Case 'CapturePlaceMenuPresentationTests.testTypedQueryEmphasizesTheMatchedPrefix' started at 2026-11-29 14:22:53.744
Test Case 'CapturePlaceMenuPresentationTests.testTypedQueryEmphasizesTheMatchedPrefix' passed (0.1 seconds)
Test Case 'CapturePlaceMenuPresentationTests.testTypedQueryPlacesTheMatchingRecentRowBeforeTheNewRow' started at 2026-11-29 14:22:53.845
Test Case 'CapturePlaceMenuPresentationTests.testTypedQueryPlacesTheMatchingRecentRowBeforeTheNewRow' passed (0.001 seconds)
Test Case 'CapturePlaceMenuPresentationTests.testTypedQueryWithNoMatchOffersOnlyTheNewRow' started at 2026-11-29 14:22:53.845
Test Case 'CapturePlaceMenuPresentationTests.testTypedQueryWithNoMatchOffersOnlyTheNewRow' passed (0.0 seconds)
Test Case 'CapturePlaceMenuPresentationTests.testUnknownGroupFallsBackToTheTaskGroup' started at 2026-11-29 14:22:53.845
Test Case 'CapturePlaceMenuPresentationTests.testUnknownGroupFallsBackToTheTaskGroup' passed (0.0 seconds)
Test Case 'CapturePlaceMenuPresentationTests.testUnknownPlaceMenuGroupAndSpanValuesStayDecodableAndVisible' started at 2026-11-29 14:22:53.846
Test Case 'CapturePlaceMenuPresentationTests.testUnknownPlaceMenuGroupAndSpanValuesStayDecodableAndVisible' passed (0.0 seconds)
Test Suite 'CapturePlaceMenuPresentationTests' passed at 2026-11-29 14:22:53.846
	 Executed 27 tests, with 0 failures (0 unexpected) in 0.109 (0.109) seconds
Test Suite 'CapturePlanBudgetPresentationTests' started at 2026-11-29 14:22:53.846
Test Case 'CapturePlanBudgetPresentationTests.testBudgetWithoutThemesMeterDecodesAndRendersLinks' started at 2026-11-29 14:22:53.846
Test Case 'CapturePlanBudgetPresentationTests.testBudgetWithoutThemesMeterDecodesAndRendersLinks' passed (0.0 seconds)
Test Case 'CapturePlanBudgetPresentationTests.testCompletionCreateRowIgnoresOlderBobPlanThemes' started at 2026-11-29 14:22:53.846
Test Case 'CapturePlanBudgetPresentationTests.testCompletionCreateRowIgnoresOlderBobPlanThemes' passed (0.0 seconds)
Test Case 'CapturePlanBudgetPresentationTests.testCreatedRoleRendersNewPomodoroRow' started at 2026-11-29 14:22:53.847
Test Case 'CapturePlanBudgetPresentationTests.testCreatedRoleRendersNewPomodoroRow' passed (0.0 seconds)
Test Case 'CapturePlanBudgetPresentationTests.testCurrentRoleRendersRunningRowWithEnDashRange' started at 2026-11-29 14:22:53.847
Test Case 'CapturePlanBudgetPresentationTests.testCurrentRoleRendersRunningRowWithEnDashRange' passed (0.0 seconds)
Test Case 'CapturePlanBudgetPresentationTests.testCurrentRoleWithoutRangeRendersBareRunningRow' started at 2026-11-29 14:22:53.847
Test Case 'CapturePlanBudgetPresentationTests.testCurrentRoleWithoutRangeRendersBareRunningRow' passed (0.0 seconds)
Test Case 'CapturePlanBudgetPresentationTests.testInitReturnsNilWithoutPlanBudget' started at 2026-11-29 14:22:53.847
Test Case 'CapturePlanBudgetPresentationTests.testInitReturnsNilWithoutPlanBudget' passed (0.0 seconds)
Test Case 'CapturePlanBudgetPresentationTests.testLinkCapBudgetShowsTodayBadgeAndWarning' started at 2026-11-29 14:22:53.847
Test Case 'CapturePlanBudgetPresentationTests.testLinkCapBudgetShowsTodayBadgeAndWarning' passed (0.0 seconds)
Test Case 'CapturePlanBudgetPresentationTests.testMissingDestinationRendersNoRow' started at 2026-11-29 14:22:53.847
Test Case 'CapturePlanBudgetPresentationTests.testMissingDestinationRendersNoRow' passed (0.0 seconds)
Test Case 'CapturePlanBudgetPresentationTests.testMissingRoleFallsBackToBareName' started at 2026-11-29 14:22:53.847
Test Case 'CapturePlanBudgetPresentationTests.testMissingRoleFallsBackToBareName' passed (0.0 seconds)
Test Case 'CapturePlanBudgetPresentationTests.testNamedRoleRendersNamedRow' started at 2026-11-29 14:22:53.847
Test Case 'CapturePlanBudgetPresentationTests.testNamedRoleRendersNamedRow' passed (0.0 seconds)
Test Case 'CapturePlanBudgetPresentationTests.testNextUpRoleRendersNextUpRow' started at 2026-11-29 14:22:53.847
Test Case 'CapturePlanBudgetPresentationTests.testNextUpRoleRendersNextUpRow' passed (0.0 seconds)
Test Case 'CapturePlanBudgetPresentationTests.testOlderBobTypeCapBudgetRendersOnlyTheTodayBadge' started at 2026-11-29 14:22:53.847
Test Case 'CapturePlanBudgetPresentationTests.testOlderBobTypeCapBudgetRendersOnlyTheTodayBadge' passed (0.0 seconds)
Test Case 'CapturePlanBudgetPresentationTests.testOlderFailureWithoutCodeDecodesAsNil' started at 2026-11-29 14:22:53.848
Test Case 'CapturePlanBudgetPresentationTests.testOlderFailureWithoutCodeDecodesAsNil' passed (0.0 seconds)
Test Case 'CapturePlanBudgetPresentationTests.testPomodoroStartNameAgainFixtureShowsNoCapBadge' started at 2026-11-29 14:22:53.848
Test Case 'CapturePlanBudgetPresentationTests.testPomodoroStartNameAgainFixtureShowsNoCapBadge' passed (0.0 seconds)
Test Case 'CapturePlanBudgetPresentationTests.testPomodoroStartNameRowsHaveNoCapBadge' started at 2026-11-29 14:22:53.848
Test Case 'CapturePlanBudgetPresentationTests.testPomodoroStartNameRowsHaveNoCapBadge' passed (0.0 seconds)
Test Case 'CapturePlanBudgetPresentationTests.testQuietBudgetRendersNoWarnings' started at 2026-11-29 14:22:53.848
Test Case 'CapturePlanBudgetPresentationTests.testQuietBudgetRendersNoWarnings' passed (0.0 seconds)
Test Case 'CapturePlanBudgetPresentationTests.testStrictRefusalFixtureDecodesCode' started at 2026-11-29 14:22:53.849
Test Case 'CapturePlanBudgetPresentationTests.testStrictRefusalFixtureDecodesCode' passed (0.0 seconds)
Test Case 'CapturePlanBudgetPresentationTests.testUnknownRoleFallsBackToBareName' started at 2026-11-29 14:22:53.849
Test Case 'CapturePlanBudgetPresentationTests.testUnknownRoleFallsBackToBareName' passed (0.0 seconds)
Test Suite 'CapturePlanBudgetPresentationTests' passed at 2026-11-29 14:22:53.849
	 Executed 18 tests, with 0 failures (0 unexpected) in 0.003 (0.003) seconds
Test Suite 'CapturePomodoroAdjustPresentationTests' started at 2026-11-29 14:22:53.849
Test Case 'CapturePomodoroAdjustPresentationTests.testClampedSubtractionReportsRequestedVersusApplied' started at 2026-11-29 14:22:53.849
Test Case 'CapturePomodoroAdjustPresentationTests.testClampedSubtractionReportsRequestedVersusApplied' passed (0.0 seconds)
Test Case 'CapturePomodoroAdjustPresentationTests.testCommittedCaptureUsesAdjustedVerb' started at 2026-11-29 14:22:53.849
Test Case 'CapturePomodoroAdjustPresentationTests.testCommittedCaptureUsesAdjustedVerb' passed (0.0 seconds)
Test Case 'CapturePomodoroAdjustPresentationTests.testDryRunPreviewUsesWouldAdjustWithBeforeAfterTiming' started at 2026-11-29 14:22:53.849
Test Case 'CapturePomodoroAdjustPresentationTests.testDryRunPreviewUsesWouldAdjustWithBeforeAfterTiming' passed (0.0 seconds)
Test Case 'CapturePomodoroAdjustPresentationTests.testInitReturnsNilWithoutAdjustSummary' started at 2026-11-29 14:22:53.849
Test Case 'CapturePomodoroAdjustPresentationTests.testInitReturnsNilWithoutAdjustSummary' passed (0.0 seconds)
Test Case 'CapturePomodoroAdjustPresentationTests.testUnnamedTargetFallsBackToCurrentSession' started at 2026-11-29 14:22:53.850
Test Case 'CapturePomodoroAdjustPresentationTests.testUnnamedTargetFallsBackToCurrentSession' passed (0.0 seconds)
Test Suite 'CapturePomodoroAdjustPresentationTests' passed at 2026-11-29 14:22:53.850
	 Executed 5 tests, with 0 failures (0 unexpected) in 0.001 (0.001) seconds
Test Suite 'CapturePomodoroBlockPresentationTests' started at 2026-11-29 14:22:53.850
Test Case 'CapturePomodoroBlockPresentationTests.testAccessibilityAnnouncesCreatedBadgeAndAddedLines' started at 2026-11-29 14:22:53.850
Test Case 'CapturePomodoroBlockPresentationTests.testAccessibilityAnnouncesCreatedBadgeAndAddedLines' passed (0.0 seconds)
Test Case 'CapturePomodoroBlockPresentationTests.testAccessibilityFallsBackToUnnamed' started at 2026-11-29 14:22:53.850
Test Case 'CapturePomodoroBlockPresentationTests.testAccessibilityFallsBackToUnnamed' passed (0.0 seconds)
Test Case 'CapturePomodoroBlockPresentationTests.testAccessibilityNamesPomodoroStatusLineAndChanges' started at 2026-11-29 14:22:53.850
Test Case 'CapturePomodoroBlockPresentationTests.testAccessibilityNamesPomodoroStatusLineAndChanges' passed (0.001 seconds)
Test Case 'CapturePomodoroBlockPresentationTests.testAdjustRowsStripIndentationAndMarkHeadline' started at 2026-11-29 14:22:53.851
Test Case 'CapturePomodoroBlockPresentationTests.testAdjustRowsStripIndentationAndMarkHeadline' passed (0.0 seconds)
Test Case 'CapturePomodoroBlockPresentationTests.testBlankDepthZeroLineIsNotAHeadline' started at 2026-11-29 14:22:53.851
Test Case 'CapturePomodoroBlockPresentationTests.testBlankDepthZeroLineIsNotAHeadline' passed (0.0 seconds)
Test Case 'CapturePomodoroBlockPresentationTests.testCompletedCaptionAndGlyph' started at 2026-11-29 14:22:53.852
Test Case 'CapturePomodoroBlockPresentationTests.testCompletedCaptionAndGlyph' passed (0.001 seconds)
Test Case 'CapturePomodoroBlockPresentationTests.testCoversIgnoresRemovedLines' started at 2026-11-29 14:22:53.852
Test Case 'CapturePomodoroBlockPresentationTests.testCoversIgnoresRemovedLines' passed (0.0 seconds)
Test Case 'CapturePomodoroBlockPresentationTests.testCoversIsFalseForPomodoroTaskInARouteNote' started at 2026-11-29 14:22:53.853
Test Case 'CapturePomodoroBlockPresentationTests.testCoversIsFalseForPomodoroTaskInARouteNote' passed (0.0 seconds)
Test Case 'CapturePomodoroBlockPresentationTests.testCoversIsFalseWithoutBlocks' started at 2026-11-29 14:22:53.853
Test Case 'CapturePomodoroBlockPresentationTests.testCoversIsFalseWithoutBlocks' passed (0.0 seconds)
Test Case 'CapturePomodoroBlockPresentationTests.testCoversIsTrueForAdjustAndShift' started at 2026-11-29 14:22:53.853
Test Case 'CapturePomodoroBlockPresentationTests.testCoversIsTrueForAdjustAndShift' passed (0.0 seconds)
Test Case 'CapturePomodoroBlockPresentationTests.testCreatedBadgeReadsCreatedOnceCommitted' started at 2026-11-29 14:22:53.854
Test Case 'CapturePomodoroBlockPresentationTests.testCreatedBadgeReadsCreatedOnceCommitted' passed (0.0 seconds)
Test Case 'CapturePomodoroBlockPresentationTests.testDepthClampsToMaxDepth' started at 2026-11-29 14:22:53.854
Test Case 'CapturePomodoroBlockPresentationTests.testDepthClampsToMaxDepth' passed (0.0 seconds)
Test Case 'CapturePomodoroBlockPresentationTests.testKeepMovingBlockLineHasItsOwnBadgeAndVoiceOver' started at 2026-11-29 14:22:53.854
Test Case 'CapturePomodoroBlockPresentationTests.testKeepMovingBlockLineHasItsOwnBadgeAndVoiceOver' passed (0.0 seconds)
Test Case 'CapturePomodoroBlockPresentationTests.testQueuedCaptionGlyphAndNewBadge' started at 2026-11-29 14:22:53.855
Test Case 'CapturePomodoroBlockPresentationTests.testQueuedCaptionGlyphAndNewBadge' passed (0.101 seconds)
Test Case 'CapturePomodoroBlockPresentationTests.testRemovedRunningSessionUsesRemovedCaptionAndRedSymbol' started at 2026-11-29 14:22:53.955
Test Case 'CapturePomodoroBlockPresentationTests.testRemovedRunningSessionUsesRemovedCaptionAndRedSymbol' passed (0.0 seconds)
Test Case 'CapturePomodoroBlockPresentationTests.testRunningCaptionAndGlyph' started at 2026-11-29 14:22:53.955
Test Case 'CapturePomodoroBlockPresentationTests.testRunningCaptionAndGlyph' passed (0.0 seconds)
Test Case 'CapturePomodoroBlockPresentationTests.testUnblockedSuccessorLineMarksRowAndVoiceOver' started at 2026-11-29 14:22:53.956
Test Case 'CapturePomodoroBlockPresentationTests.testUnblockedSuccessorLineMarksRowAndVoiceOver' passed (0.0 seconds)
Test Case 'CapturePomodoroBlockPresentationTests.testUnknownStatusFallsBackToNeutralCaption' started at 2026-11-29 14:22:53.956
Test Case 'CapturePomodoroBlockPresentationTests.testUnknownStatusFallsBackToNeutralCaption' passed (0.0 seconds)
Test Suite 'CapturePomodoroBlockPresentationTests' passed at 2026-11-29 14:22:53.956
	 Executed 18 tests, with 0 failures (0 unexpected) in 0.107 (0.107) seconds
Test Suite 'CapturePomodoroClosePresentationTests' started at 2026-11-29 14:22:53.956
Test Case 'CapturePomodoroClosePresentationTests.testBadgeFallsBackAboveFifty' started at 2026-11-29 14:22:53.956
Test Case 'CapturePomodoroClosePresentationTests.testBadgeFallsBackAboveFifty' passed (0.001 seconds)
Test Case 'CapturePomodoroClosePresentationTests.testBareXSelectionPreviewShowsWildcardOutcomes' started at 2026-11-29 14:22:53.957
Test Case 'CapturePomodoroClosePresentationTests.testBareXSelectionPreviewShowsWildcardOutcomes' passed (0.001 seconds)
Test Case 'CapturePomodoroClosePresentationTests.testBareXWildcardIntentDecodesRawAndSpans' started at 2026-11-29 14:22:53.959
Test Case 'CapturePomodoroClosePresentationTests.testBareXWildcardIntentDecodesRawAndSpans' passed (0.101 seconds)
Test Case 'CapturePomodoroClosePresentationTests.testCarriedCloseAppendsSuccessorAfterCarriedLinks' started at 2026-11-29 14:22:54.059
Test Case 'CapturePomodoroClosePresentationTests.testCarriedCloseAppendsSuccessorAfterCarriedLinks' passed (0.001 seconds)
Test Case 'CapturePomodoroClosePresentationTests.testClosePresentationOmitsThemeNotConfiguredWarnings' started at 2026-11-29 14:22:54.061
Test Case 'CapturePomodoroClosePresentationTests.testClosePresentationOmitsThemeNotConfiguredWarnings' passed (0.0 seconds)
Test Case 'CapturePomodoroClosePresentationTests.testCloseWithoutSuccessorsHasNoUnblockedRows' started at 2026-11-29 14:22:54.061
Test Case 'CapturePomodoroClosePresentationTests.testCloseWithoutSuccessorsHasNoUnblockedRows' passed (0.001 seconds)
Test Case 'CapturePomodoroClosePresentationTests.testCreatedContinuationWithoutPlacedLastOmitsTheCaption' started at 2026-11-29 14:22:54.062
Test Case 'CapturePomodoroClosePresentationTests.testCreatedContinuationWithoutPlacedLastOmitsTheCaption' passed (0.0 seconds)
Test Case 'CapturePomodoroClosePresentationTests.testDryRunPreviewUsesWouldCloseStatus' started at 2026-11-29 14:22:54.062
Test Case 'CapturePomodoroClosePresentationTests.testDryRunPreviewUsesWouldCloseStatus' passed (0.001 seconds)
Test Case 'CapturePomodoroClosePresentationTests.testDuplicateTypedAndHandwrittenEntriesBothAppear' started at 2026-11-29 14:22:54.063
Test Case 'CapturePomodoroClosePresentationTests.testDuplicateTypedAndHandwrittenEntriesBothAppear' passed (0.0 seconds)
Test Case 'CapturePomodoroClosePresentationTests.testEmbeddedAndMentionedRoles' started at 2026-11-29 14:22:54.063
Test Case 'CapturePomodoroClosePresentationTests.testEmbeddedAndMentionedRoles' passed (0.0 seconds)
Test Case 'CapturePomodoroClosePresentationTests.testEmptyCloseShowsEmptyStateAndNoNotesOrNext' started at 2026-11-29 14:22:54.063
Test Case 'CapturePomodoroClosePresentationTests.testEmptyCloseShowsEmptyStateAndNoNotesOrNext' passed (0.0 seconds)
Test Case 'CapturePomodoroClosePresentationTests.testEveryCloseFixtureDecodes' started at 2026-11-29 14:22:54.064
Test Case 'CapturePomodoroClosePresentationTests.testEveryCloseFixtureDecodes' passed (0.005 seconds)
Test Case 'CapturePomodoroClosePresentationTests.testExistingNextSessionNamesLine' started at 2026-11-29 14:22:54.069
Test Case 'CapturePomodoroClosePresentationTests.testExistingNextSessionNamesLine' passed (0.0 seconds)
Test Case 'CapturePomodoroClosePresentationTests.testHintTokensTeachInlineForm' started at 2026-11-29 14:22:54.069
Test Case 'CapturePomodoroClosePresentationTests.testHintTokensTeachInlineForm' passed (0.0 seconds)
Test Case 'CapturePomodoroClosePresentationTests.testInlineEntryParseChainSplitsCloseAndStart' started at 2026-11-29 14:22:54.070
Test Case 'CapturePomodoroClosePresentationTests.testInlineEntryParseChainSplitsCloseAndStart' passed (0.0 seconds)
Test Case 'CapturePomodoroClosePresentationTests.testInlineEntryParseDecodesExplicitIndexSpan' started at 2026-11-29 14:22:54.070
Test Case 'CapturePomodoroClosePresentationTests.testInlineEntryParseDecodesExplicitIndexSpan' passed (0.0 seconds)
Test Case 'CapturePomodoroClosePresentationTests.testInlineEntryParseDecodesLogWithDefaultIndex' started at 2026-11-29 14:22:54.070
Test Case 'CapturePomodoroClosePresentationTests.testInlineEntryParseDecodesLogWithDefaultIndex' passed (0.0 seconds)
Test Case 'CapturePomodoroClosePresentationTests.testInlineEntryParseIncompleteNeedsLogText' started at 2026-11-29 14:22:54.070
Test Case 'CapturePomodoroClosePresentationTests.testInlineEntryParseIncompleteNeedsLogText' passed (0.0 seconds)
Test Case 'CapturePomodoroClosePresentationTests.testLinkCloseDroppedDependencyChipSitsOnTheLinkRow' started at 2026-11-29 14:22:54.070
Test Case 'CapturePomodoroClosePresentationTests.testLinkCloseDroppedDependencyChipSitsOnTheLinkRow' passed (0.001 seconds)
Test Case 'CapturePomodoroClosePresentationTests.testLinkCloseHintUsesTheReportedSuffixSpelling' started at 2026-11-29 14:22:54.071
Test Case 'CapturePomodoroClosePresentationTests.testLinkCloseHintUsesTheReportedSuffixSpelling' passed (0.0 seconds)
Test Case 'CapturePomodoroClosePresentationTests.testLogIndexChipKeepsWikilinkSpansInEntryText' started at 2026-11-29 14:22:54.071
Test Case 'CapturePomodoroClosePresentationTests.testLogIndexChipKeepsWikilinkSpansInEntryText' passed (0.0 seconds)
Test Case 'CapturePomodoroClosePresentationTests.testLogParseChainSplitsCloseAndStart' started at 2026-11-29 14:22:54.071
Test Case 'CapturePomodoroClosePresentationTests.testLogParseChainSplitsCloseAndStart' passed (0.0 seconds)
Test Case 'CapturePomodoroClosePresentationTests.testLogParseIncompleteNeedsLogTextWithPlaceholder' started at 2026-11-29 14:22:54.072
Test Case 'CapturePomodoroClosePresentationTests.testLogParseIncompleteNeedsLogTextWithPlaceholder' passed (0.0 seconds)
Test Case 'CapturePomodoroClosePresentationTests.testLogParseSpecDecodesEntriesAndIndexSpan' started at 2026-11-29 14:22:54.072
Test Case 'CapturePomodoroClosePresentationTests.testLogParseSpecDecodesEntriesAndIndexSpan' passed (0.0 seconds)
Test Case 'CapturePomodoroClosePresentationTests.testMergedCloseShowsClosedNameAndShedTypes' started at 2026-11-29 14:22:54.072
Test Case 'CapturePomodoroClosePresentationTests.testMergedCloseShowsClosedNameAndShedTypes' passed (0.0 seconds)
Test Case 'CapturePomodoroClosePresentationTests.testMissingIndexDecodesAsNilWhileNumberedStays' started at 2026-11-29 14:22:54.073
Test Case 'CapturePomodoroClosePresentationTests.testMissingIndexDecodesAsNilWhileNumberedStays' passed (0.0 seconds)
Test Case 'CapturePomodoroClosePresentationTests.testMissingWildcardFlagsDecodeAsFalseAndEmptyLineupStillHasSelection' started at 2026-11-29 14:22:54.073
Test Case 'CapturePomodoroClosePresentationTests.testMissingWildcardFlagsDecodeAsFalseAndEmptyLineupStillHasSelection' passed (0.001 seconds)
Test Case 'CapturePomodoroClosePresentationTests.testMixedNumberingParseSurfacesBobDiagnostic' started at 2026-11-29 14:22:54.074
Test Case 'CapturePomodoroClosePresentationTests.testMixedNumberingParseSurfacesBobDiagnostic' passed (0.0 seconds)
Test Case 'CapturePomodoroClosePresentationTests.testMixedWildcardExceptionPreviewUsesResolvedRows' started at 2026-11-29 14:22:54.074
Test Case 'CapturePomodoroClosePresentationTests.testMixedWildcardExceptionPreviewUsesResolvedRows' passed (0.001 seconds)
Test Case 'CapturePomodoroClosePresentationTests.testNumberedRowsNeverOverflow' started at 2026-11-29 14:22:54.075
Test Case 'CapturePomodoroClosePresentationTests.testNumberedRowsNeverOverflow' passed (0.0 seconds)
Test Case 'CapturePomodoroClosePresentationTests.testOlderBobCaptureWithoutCloseSummaryRemainsCompatible' started at 2026-11-29 14:22:54.076
Test Case 'CapturePomodoroClosePresentationTests.testOlderBobCaptureWithoutCloseSummaryRemainsCompatible' passed (0.0 seconds)
Test Case 'CapturePomodoroClosePresentationTests.testOlderBobWithoutDetailsDecodesAsEmpty' started at 2026-11-29 14:22:54.076
Test Case 'CapturePomodoroClosePresentationTests.testOlderBobWithoutDetailsDecodesAsEmpty' passed (0.0 seconds)
Test Case 'CapturePomodoroClosePresentationTests.testOlderBobWithoutDropKeepsTodayCard' started at 2026-11-29 14:22:54.076
Test Case 'CapturePomodoroClosePresentationTests.testOlderBobWithoutDropKeepsTodayCard' passed (0.0 seconds)
Test Case 'CapturePomodoroClosePresentationTests.testOlderBobWithoutLogDecodesAsEmpty' started at 2026-11-29 14:22:54.076
Test Case 'CapturePomodoroClosePresentationTests.testOlderBobWithoutLogDecodesAsEmpty' passed (0.0 seconds)
Test Case 'CapturePomodoroClosePresentationTests.testOlderBobWithoutSelectionFieldsKeepsTodayCard' started at 2026-11-29 14:22:54.077
Test Case 'CapturePomodoroClosePresentationTests.testOlderBobWithoutSelectionFieldsKeepsTodayCard' passed (0.0 seconds)
Test Case 'CapturePomodoroClosePresentationTests.testParkedCloseSummaryGroupsAndRows' started at 2026-11-29 14:22:54.077
Test Case 'CapturePomodoroClosePresentationTests.testParkedCloseSummaryGroupsAndRows' passed (0.001 seconds)
Test Case 'CapturePomodoroClosePresentationTests.testParseDropSpecDecodesDropListAndSpan' started at 2026-11-29 14:22:54.078
Test Case 'CapturePomodoroClosePresentationTests.testParseDropSpecDecodesDropListAndSpan' passed (0.0 seconds)
Test Case 'CapturePomodoroClosePresentationTests.testParseIncompleteNeedsCloseTaskWithPlaceholder' started at 2026-11-29 14:22:54.078
Test Case 'CapturePomodoroClosePresentationTests.testParseIncompleteNeedsCloseTaskWithPlaceholder' passed (0.0 seconds)
Test Case 'CapturePomodoroClosePresentationTests.testParseInvalidCloseReportsDiagnostic' started at 2026-11-29 14:22:54.078
Test Case 'CapturePomodoroClosePresentationTests.testParseInvalidCloseReportsDiagnostic' passed (0.0 seconds)
Test Case 'CapturePomodoroClosePresentationTests.testParseParkSpecDecodesListsAndSpans' started at 2026-11-29 14:22:54.079
Test Case 'CapturePomodoroClosePresentationTests.testParseParkSpecDecodesListsAndSpans' passed (0.0 seconds)
Test Case 'CapturePomodoroClosePresentationTests.testParseSelectSpecDecodesLists' started at 2026-11-29 14:22:54.079
Test Case 'CapturePomodoroClosePresentationTests.testParseSelectSpecDecodesLists' passed (0.0 seconds)
Test Case 'CapturePomodoroClosePresentationTests.testParseSpecDecodesRawCloseToken' started at 2026-11-29 14:22:54.079
Test Case 'CapturePomodoroClosePresentationTests.testParseSpecDecodesRawCloseToken' passed (0.0 seconds)
Test Case 'CapturePomodoroClosePresentationTests.testPendingLogTextIsEscapeFree' started at 2026-11-29 14:22:54.079
Test Case 'CapturePomodoroClosePresentationTests.testPendingLogTextIsEscapeFree' passed (0.0 seconds)
Test Case 'CapturePomodoroClosePresentationTests.testPendingTextNamesSeparator' started at 2026-11-29 14:22:54.079
Test Case 'CapturePomodoroClosePresentationTests.testPendingTextNamesSeparator' passed (0.0 seconds)
Test Case 'CapturePomodoroClosePresentationTests.testPlacedLastMeetContinuationNamesLast' started at 2026-11-29 14:22:54.079
Test Case 'CapturePomodoroClosePresentationTests.testPlacedLastMeetContinuationNamesLast' passed (0.0 seconds)
Test Case 'CapturePomodoroClosePresentationTests.testPlainCloseWithLineupShowsTeachingHint' started at 2026-11-29 14:22:54.080
Test Case 'CapturePomodoroClosePresentationTests.testPlainCloseWithLineupShowsTeachingHint' passed (0.001 seconds)
Test Case 'CapturePomodoroClosePresentationTests.testPositionalParseResolvesLexicalIndicesWithoutIndexSpans' started at 2026-11-29 14:22:54.080
Test Case 'CapturePomodoroClosePresentationTests.testPositionalParseResolvesLexicalIndicesWithoutIndexSpans' passed (0.0 seconds)
Test Case 'CapturePomodoroClosePresentationTests.testPositionalPreviewShowsEachEntryOnItsOwnRow' started at 2026-11-29 14:22:54.081
Test Case 'CapturePomodoroClosePresentationTests.testPositionalPreviewShowsEachEntryOnItsOwnRow' passed (0.001 seconds)
Test Case 'CapturePomodoroClosePresentationTests.testRealBobDropNowCloseMapsDroppedOutcomeAndStaysStatusCaption' started at 2026-11-29 14:22:54.082
Test Case 'CapturePomodoroClosePresentationTests.testRealBobDropNowCloseMapsDroppedOutcomeAndStaysStatusCaption' passed (0.001 seconds)
Test Case 'CapturePomodoroClosePresentationTests.testRealBobLinkCloseKeepsTitleAndTagsLinkedRow' started at 2026-11-29 14:22:54.083
Test Case 'CapturePomodoroClosePresentationTests.testRealBobLinkCloseKeepsTitleAndTagsLinkedRow' passed (0.0 seconds)
Test Case 'CapturePomodoroClosePresentationTests.testRealBobLogCaptureDecodesTypedWorkLog' started at 2026-11-29 14:22:54.083
Test Case 'CapturePomodoroClosePresentationTests.testRealBobLogCaptureDecodesTypedWorkLog' passed (0.001 seconds)
Test Case 'CapturePomodoroClosePresentationTests.testRealBobMovedCloseReportsMovedSource' started at 2026-11-29 14:22:54.084
Test Case 'CapturePomodoroClosePresentationTests.testRealBobMovedCloseReportsMovedSource' passed (0.0 seconds)
Test Case 'CapturePomodoroClosePresentationTests.testRealBobNewTaskCloseTagsNewRow' started at 2026-11-29 14:22:54.085
Test Case 'CapturePomodoroClosePresentationTests.testRealBobNewTaskCloseTagsNewRow' passed (0.0 seconds)
Test Case 'CapturePomodoroClosePresentationTests.testRealBobSizedCloseShowsShorterAndLongerRanges' started at 2026-11-29 14:22:54.085
Test Case 'CapturePomodoroClosePresentationTests.testRealBobSizedCloseShowsShorterAndLongerRanges' passed (0.101 seconds)
Test Case 'CapturePomodoroClosePresentationTests.testRealBobWorkedClosePresentsSessionTimingTasksAndNext' started at 2026-11-29 14:22:54.186
Test Case 'CapturePomodoroClosePresentationTests.testRealBobWorkedClosePresentsSessionTimingTasksAndNext' passed (0.101 seconds)
Test Case 'CapturePomodoroClosePresentationTests.testRepeatedTypedEntriesSubtractByOccurrenceCount' started at 2026-11-29 14:22:54.287
Test Case 'CapturePomodoroClosePresentationTests.testRepeatedTypedEntriesSubtractByOccurrenceCount' passed (0.0 seconds)
Test Case 'CapturePomodoroClosePresentationTests.testRetiredEqualsCloseExplainsTheBareXRewrite' started at 2026-11-29 14:22:54.288
Test Case 'CapturePomodoroClosePresentationTests.testRetiredEqualsCloseExplainsTheBareXRewrite' passed (0.0 seconds)
Test Case 'CapturePomodoroClosePresentationTests.testSelectCompleteCloseStrikesRowAndCountsCompleted' started at 2026-11-29 14:22:54.288
Test Case 'CapturePomodoroClosePresentationTests.testSelectCompleteCloseStrikesRowAndCountsCompleted' passed (0.001 seconds)
Test Case 'CapturePomodoroClosePresentationTests.testSelectNoneCloseShowsInProgressNone' started at 2026-11-29 14:22:54.289
Test Case 'CapturePomodoroClosePresentationTests.testSelectNoneCloseShowsInProgressNone' passed (0.001 seconds)
Test Case 'CapturePomodoroClosePresentationTests.testSelectWorkedCloseBadgesDimmingSummaryAndHint' started at 2026-11-29 14:22:54.290
Test Case 'CapturePomodoroClosePresentationTests.testSelectWorkedCloseBadgesDimmingSummaryAndHint' passed (0.001 seconds)
Test Case 'CapturePomodoroClosePresentationTests.testSingleRowHintUsesSingularWording' started at 2026-11-29 14:22:54.290
Test Case 'CapturePomodoroClosePresentationTests.testSingleRowHintUsesSingularWording' passed (0.0 seconds)
Test Case 'CapturePomodoroClosePresentationTests.testSizedCloseAccessibilityUsesBlocksAndDelta' started at 2026-11-29 14:22:54.291
Test Case 'CapturePomodoroClosePresentationTests.testSizedCloseAccessibilityUsesBlocksAndDelta' passed (0.001 seconds)
Test Case 'CapturePomodoroClosePresentationTests.testSizedCloseEqualSizeKeepsDurationWithoutArrow' started at 2026-11-29 14:22:54.292
Test Case 'CapturePomodoroClosePresentationTests.testSizedCloseEqualSizeKeepsDurationWithoutArrow' passed (0.001 seconds)
Test Case 'CapturePomodoroClosePresentationTests.testSizedCloseRoundUpChipReadsClosedAt' started at 2026-11-29 14:22:54.293
Test Case 'CapturePomodoroClosePresentationTests.testSizedCloseRoundUpChipReadsClosedAt' passed (0.002 seconds)
Test Case 'CapturePomodoroClosePresentationTests.testSizedRefusalKeepsBothLinesAndLeavesDraft' started at 2026-11-29 14:22:54.295
Test Case 'CapturePomodoroClosePresentationTests.testSizedRefusalKeepsBothLinesAndLeavesDraft' passed (0.101 seconds)
Test Case 'CapturePomodoroClosePresentationTests.testSparseCloseSummaryStillDecodes' started at 2026-11-29 14:22:54.396
Test Case 'CapturePomodoroClosePresentationTests.testSparseCloseSummaryStillDecodes' passed (0.001 seconds)
Test Case 'CapturePomodoroClosePresentationTests.testStampedWorkLogAndTypedWorkLogDecodeAsUnstampedPreviews' started at 2026-11-29 14:22:54.397
Test Case 'CapturePomodoroClosePresentationTests.testStampedWorkLogAndTypedWorkLogDecodeAsUnstampedPreviews' passed (0.001 seconds)
Test Case 'CapturePomodoroClosePresentationTests.testStarOnlyCloseDefersUnlistedLikeOrdinary' started at 2026-11-29 14:22:54.397
Test Case 'CapturePomodoroClosePresentationTests.testStarOnlyCloseDefersUnlistedLikeOrdinary' passed (0.001 seconds)
Test Case 'CapturePomodoroClosePresentationTests.testStrippedFallbackConsumesOneEntryPerTypedEntry' started at 2026-11-29 14:22:54.398
Test Case 'CapturePomodoroClosePresentationTests.testStrippedFallbackConsumesOneEntryPerTypedEntry' passed (0.0 seconds)
Test Case 'CapturePomodoroClosePresentationTests.testStrippedWorkLogStampVectors' started at 2026-11-29 14:22:54.399
Test Case 'CapturePomodoroClosePresentationTests.testStrippedWorkLogStampVectors' passed (0.0 seconds)
Test Case 'CapturePomodoroClosePresentationTests.testSuccessorsCloseLinksIntoCreatedContinuation' started at 2026-11-29 14:22:54.399
Test Case 'CapturePomodoroClosePresentationTests.testSuccessorsCloseLinksIntoCreatedContinuation' passed (0.001 seconds)
Test Case 'CapturePomodoroClosePresentationTests.testTaskRowDisplayTitleHidesWikilinkAndCodeMarkup' started at 2026-11-29 14:22:54.400
Test Case 'CapturePomodoroClosePresentationTests.testTaskRowDisplayTitleHidesWikilinkAndCodeMarkup' passed (0.0 seconds)
Test Case 'CapturePomodoroClosePresentationTests.testTaskRowsTruncateAfterSixWithOverflowCount' started at 2026-11-29 14:22:54.400
Test Case 'CapturePomodoroClosePresentationTests.testTaskRowsTruncateAfterSixWithOverflowCount' passed (0.0 seconds)
Test Case 'CapturePomodoroClosePresentationTests.testTimingTones' started at 2026-11-29 14:22:54.400
Test Case 'CapturePomodoroClosePresentationTests.testTimingTones' passed (0.004 seconds)
Test Case 'CapturePomodoroClosePresentationTests.testTrailingNowTagIsAnOrdinaryTagError' started at 2026-11-29 14:22:54.404
Test Case 'CapturePomodoroClosePresentationTests.testTrailingNowTagIsAnOrdinaryTagError' passed (0.0 seconds)
Test Case 'CapturePomodoroClosePresentationTests.testTwoLinkHintAvoidsOutOfRangeDrop' started at 2026-11-29 14:22:54.404
Test Case 'CapturePomodoroClosePresentationTests.testTwoLinkHintAvoidsOutOfRangeDrop' passed (0.0 seconds)
Test Case 'CapturePomodoroClosePresentationTests.testTypedDetailsRenderUncappedAlignedAndMissingAsEmpty' started at 2026-11-29 14:22:54.404
Test Case 'CapturePomodoroClosePresentationTests.testTypedDetailsRenderUncappedAlignedAndMissingAsEmpty' passed (0.0 seconds)
Test Case 'CapturePomodoroClosePresentationTests.testTypedEntriesRenderFirstAndUncapped' started at 2026-11-29 14:22:54.405
Test Case 'CapturePomodoroClosePresentationTests.testTypedEntriesRenderFirstAndUncapped' passed (0.0 seconds)
Test Case 'CapturePomodoroClosePresentationTests.testUnknownRoleDegradesToNeutralRow' started at 2026-11-29 14:22:54.405
Test Case 'CapturePomodoroClosePresentationTests.testUnknownRoleDegradesToNeutralRow' passed (0.0 seconds)
Test Case 'CapturePomodoroClosePresentationTests.testUnnamedSessionFallsBackToSession' started at 2026-11-29 14:22:54.405
Test Case 'CapturePomodoroClosePresentationTests.testUnnamedSessionFallsBackToSession' passed (0.001 seconds)
Test Case 'CapturePomodoroClosePresentationTests.testUnresolvedParseOmitsIndicesWithoutIndexSpans' started at 2026-11-29 14:22:54.406
Test Case 'CapturePomodoroClosePresentationTests.testUnresolvedParseOmitsIndicesWithoutIndexSpans' passed (0.001 seconds)
Test Case 'CapturePomodoroClosePresentationTests.testUnresolvedRowKeepsWarningAndBlockLinkLocator' started at 2026-11-29 14:22:54.407
Test Case 'CapturePomodoroClosePresentationTests.testUnresolvedRowKeepsWarningAndBlockLinkLocator' passed (0.0 seconds)
Test Case 'CapturePomodoroClosePresentationTests.testUnsizedAndOldBobCloseStillRenders' started at 2026-11-29 14:22:54.407
Test Case 'CapturePomodoroClosePresentationTests.testUnsizedAndOldBobCloseStillRenders' passed (0.002 seconds)
Test Case 'CapturePomodoroClosePresentationTests.testWorkLogPreviewsStripDatePrefixAndCapAtTwo' started at 2026-11-29 14:22:54.410
Test Case 'CapturePomodoroClosePresentationTests.testWorkLogPreviewsStripDatePrefixAndCapAtTwo' passed (0.0 seconds)
Test Suite 'CapturePomodoroClosePresentationTests' passed at 2026-11-29 14:22:54.410
	 Executed 84 tests, with 0 failures (0 unexpected) in 0.453 (0.453) seconds
Test Suite 'CapturePomodoroLineTokensTests' started at 2026-11-29 14:22:54.410
Test Case 'CapturePomodoroLineTokensTests.testBareBlockLinkWithoutTarget' started at 2026-11-29 14:22:54.410
Test Case 'CapturePomodoroLineTokensTests.testBareBlockLinkWithoutTarget' passed (0.0 seconds)
Test Case 'CapturePomodoroLineTokensTests.testBareNoteLinkInsideProse' started at 2026-11-29 14:22:54.410
Test Case 'CapturePomodoroLineTokensTests.testBareNoteLinkInsideProse' passed (0.0 seconds)
Test Case 'CapturePomodoroLineTokensTests.testBoldTokenizesDelimitersAsSyntax' started at 2026-11-29 14:22:54.410
Test Case 'CapturePomodoroLineTokensTests.testBoldTokenizesDelimitersAsSyntax' passed (0.0 seconds)
Test Case 'CapturePomodoroLineTokensTests.testCompletedHeadlineTokenizesCheckboxSymbol' started at 2026-11-29 14:22:54.410
Test Case 'CapturePomodoroLineTokensTests.testCompletedHeadlineTokenizesCheckboxSymbol' passed (0.0 seconds)
Test Case 'CapturePomodoroLineTokensTests.testConcatenationInvariantOverEveryFixtureLine' started at 2026-11-29 14:22:54.411
Test Case 'CapturePomodoroLineTokensTests.testConcatenationInvariantOverEveryFixtureLine' passed (0.004 seconds)
Test Case 'CapturePomodoroLineTokensTests.testDeferredSuffixTokenizesAsSyntax' started at 2026-11-29 14:22:54.414
Test Case 'CapturePomodoroLineTokensTests.testDeferredSuffixTokenizesAsSyntax' passed (0.0 seconds)
Test Case 'CapturePomodoroLineTokensTests.testDroppedLinkMarksTildeAsSyntax' started at 2026-11-29 14:22:54.414
Test Case 'CapturePomodoroLineTokensTests.testDroppedLinkMarksTildeAsSyntax' passed (0.0 seconds)
Test Case 'CapturePomodoroLineTokensTests.testEmbedLinkKeepsBangInDelimiter' started at 2026-11-29 14:22:54.415
Test Case 'CapturePomodoroLineTokensTests.testEmbedLinkKeepsBangInDelimiter' passed (0.0 seconds)
Test Case 'CapturePomodoroLineTokensTests.testHeadingAndAliasLinks' started at 2026-11-29 14:22:54.415
Test Case 'CapturePomodoroLineTokensTests.testHeadingAndAliasLinks' passed (0.0 seconds)
Test Case 'CapturePomodoroLineTokensTests.testInlineCodeTokenizesDelimitersAsSyntax' started at 2026-11-29 14:22:54.415
Test Case 'CapturePomodoroLineTokensTests.testInlineCodeTokenizesDelimitersAsSyntax' passed (0.0 seconds)
Test Case 'CapturePomodoroLineTokensTests.testInlineFieldTokenizesInBodyLines' started at 2026-11-29 14:22:54.415
Test Case 'CapturePomodoroLineTokensTests.testInlineFieldTokenizesInBodyLines' passed (0.0 seconds)
Test Case 'CapturePomodoroLineTokensTests.testLegacyHeadlineFallsBackToTextAfterCheckbox' started at 2026-11-29 14:22:54.415
Test Case 'CapturePomodoroLineTokensTests.testLegacyHeadlineFallsBackToTextAfterCheckbox' passed (0.0 seconds)
Test Case 'CapturePomodoroLineTokensTests.testNonListHeadlineStaysPlainText' started at 2026-11-29 14:22:54.416
Test Case 'CapturePomodoroLineTokensTests.testNonListHeadlineStaysPlainText' passed (0.0 seconds)
Test Case 'CapturePomodoroLineTokensTests.testOffClockHeadlineTokenizesDurationKeyAsAField' started at 2026-11-29 14:22:54.416
Test Case 'CapturePomodoroLineTokensTests.testOffClockHeadlineTokenizesDurationKeyAsAField' passed (0.0 seconds)
Test Case 'CapturePomodoroLineTokensTests.testPlaceholderHeadlineTokenizes' started at 2026-11-29 14:22:54.416
Test Case 'CapturePomodoroLineTokensTests.testPlaceholderHeadlineTokenizes' passed (0.1 seconds)
Test Case 'CapturePomodoroLineTokensTests.testPlainTaskLinkTokenizes' started at 2026-11-29 14:22:54.516
Test Case 'CapturePomodoroLineTokensTests.testPlainTaskLinkTokenizes' passed (0.0 seconds)
Test Case 'CapturePomodoroLineTokensTests.testPomodoroTokenizeLeavesTaskRolesUntouched' started at 2026-11-29 14:22:54.516
Test Case 'CapturePomodoroLineTokensTests.testPomodoroTokenizeLeavesTaskRolesUntouched' passed (0.0 seconds)
Test Case 'CapturePomodoroLineTokensTests.testRunningHeadlineTokenizes' started at 2026-11-29 14:22:54.517
Test Case 'CapturePomodoroLineTokensTests.testRunningHeadlineTokenizes' passed (0.101 seconds)
Test Case 'CapturePomodoroLineTokensTests.testStruckLinkMarksInnerTokens' started at 2026-11-29 14:22:54.618
Test Case 'CapturePomodoroLineTokensTests.testStruckLinkMarksInnerTokens' passed (0.0 seconds)
Test Case 'CapturePomodoroLineTokensTests.testTaskDigitsOnlyHashIsNotATag' started at 2026-11-29 14:22:54.618
Test Case 'CapturePomodoroLineTokensTests.testTaskDigitsOnlyHashIsNotATag' passed (0.0 seconds)
Test Case 'CapturePomodoroLineTokensTests.testTaskDoneCheckboxAndSlashTag' started at 2026-11-29 14:22:54.618
Test Case 'CapturePomodoroLineTokensTests.testTaskDoneCheckboxAndSlashTag' passed (0.0 seconds)
Test Case 'CapturePomodoroLineTokensTests.testTaskFieldWikilinkCodeAndBold' started at 2026-11-29 14:22:54.618
Test Case 'CapturePomodoroLineTokensTests.testTaskFieldWikilinkCodeAndBold' passed (0.0 seconds)
Test Case 'CapturePomodoroLineTokensTests.testTaskHeadlineWithCheckboxTagFieldAndBlockID' started at 2026-11-29 14:22:54.619
Test Case 'CapturePomodoroLineTokensTests.testTaskHeadlineWithCheckboxTagFieldAndBlockID' passed (0.0 seconds)
Test Case 'CapturePomodoroLineTokensTests.testTaskMidLineCaretIsNotABlockID' started at 2026-11-29 14:22:54.619
Test Case 'CapturePomodoroLineTokensTests.testTaskMidLineCaretIsNotABlockID' passed (0.0 seconds)
Test Case 'CapturePomodoroLineTokensTests.testTaskMidWordHashIsNotATag' started at 2026-11-29 14:22:54.619
Test Case 'CapturePomodoroLineTokensTests.testTaskMidWordHashIsNotATag' passed (0.0 seconds)
Test Case 'CapturePomodoroLineTokensTests.testTaskNumberedMarkers' started at 2026-11-29 14:22:54.620
Test Case 'CapturePomodoroLineTokensTests.testTaskNumberedMarkers' passed (0.0 seconds)
Test Case 'CapturePomodoroLineTokensTests.testTaskRowInvariantOverEveryFixtureLine' started at 2026-11-29 14:22:54.620
Test Case 'CapturePomodoroLineTokensTests.testTaskRowInvariantOverEveryFixtureLine' passed (0.012 seconds)
Test Case 'CapturePomodoroLineTokensTests.testTaskStruckTextPreservesStrikeFlags' started at 2026-11-29 14:22:54.632
Test Case 'CapturePomodoroLineTokensTests.testTaskStruckTextPreservesStrikeFlags' passed (0.0 seconds)
Test Case 'CapturePomodoroLineTokensTests.testTaskStruckTextWithTagPreservesStrikeFlags' started at 2026-11-29 14:22:54.632
Test Case 'CapturePomodoroLineTokensTests.testTaskStruckTextWithTagPreservesStrikeFlags' passed (0.0 seconds)
Test Case 'CapturePomodoroLineTokensTests.testTaskUnclosedStrikeReachingBlockIDSplitsStruck' started at 2026-11-29 14:22:54.633
Test Case 'CapturePomodoroLineTokensTests.testTaskUnclosedStrikeReachingBlockIDSplitsStruck' passed (0.0 seconds)
Test Case 'CapturePomodoroLineTokensTests.testTomatoLinkKeepsEmojiAsText' started at 2026-11-29 14:22:54.633
Test Case 'CapturePomodoroLineTokensTests.testTomatoLinkKeepsEmojiAsText' passed (0.0 seconds)
Test Case 'CapturePomodoroLineTokensTests.testUnrecognizedHeadlineTailFallsBackToText' started at 2026-11-29 14:22:54.633
Test Case 'CapturePomodoroLineTokensTests.testUnrecognizedHeadlineTailFallsBackToText' passed (0.0 seconds)
Test Suite 'CapturePomodoroLineTokensTests' passed at 2026-11-29 14:22:54.633
	 Executed 32 tests, with 0 failures (0 unexpected) in 0.223 (0.223) seconds
Test Suite 'CapturePomodoroLinkPresentationTests' started at 2026-11-29 14:22:54.633
Test Case 'CapturePomodoroLinkPresentationTests.testAlreadyCurrentWithStartStillWritesTheDayFile' started at 2026-11-29 14:22:54.634
Test Case 'CapturePomodoroLinkPresentationTests.testAlreadyCurrentWithStartStillWritesTheDayFile' passed (0.1 seconds)
Test Case 'CapturePomodoroLinkPresentationTests.testAlreadyCurrentWithoutStartIsANoOpLink' started at 2026-11-29 14:22:54.734
Test Case 'CapturePomodoroLinkPresentationTests.testAlreadyCurrentWithoutStartIsANoOpLink' passed (0.0 seconds)
Test Case 'CapturePomodoroLinkPresentationTests.testCommittedAlreadyCurrentUsesLinkTense' started at 2026-11-29 14:22:54.734
Test Case 'CapturePomodoroLinkPresentationTests.testCommittedAlreadyCurrentUsesLinkTense' passed (0.0 seconds)
Test Case 'CapturePomodoroLinkPresentationTests.testDroppedDependencyChipNamesThePrerequisiteText' started at 2026-11-29 14:22:54.734
Test Case 'CapturePomodoroLinkPresentationTests.testDroppedDependencyChipNamesThePrerequisiteText' passed (0.001 seconds)
Test Case 'CapturePomodoroLinkPresentationTests.testInProgressTaskStaysInProgress' started at 2026-11-29 14:22:54.735
Test Case 'CapturePomodoroLinkPresentationTests.testInProgressTaskStaysInProgress' passed (0.0 seconds)
Test Case 'CapturePomodoroLinkPresentationTests.testInitReturnsNilForANonLinkCapture' started at 2026-11-29 14:22:54.735
Test Case 'CapturePomodoroLinkPresentationTests.testInitReturnsNilForANonLinkCapture' passed (0.0 seconds)
Test Case 'CapturePomodoroLinkPresentationTests.testLinkedWithStatusChangeUsesLinkActionAndNamesDestination' started at 2026-11-29 14:22:54.735
Test Case 'CapturePomodoroLinkPresentationTests.testLinkedWithStatusChangeUsesLinkActionAndNamesDestination' passed (0.0 seconds)
Test Case 'CapturePomodoroLinkPresentationTests.testMergedDestinationReportsAddedPomodoroTypes' started at 2026-11-29 14:22:54.735
Test Case 'CapturePomodoroLinkPresentationTests.testMergedDestinationReportsAddedPomodoroTypes' passed (0.0 seconds)
Test Case 'CapturePomodoroLinkPresentationTests.testMovedWithCreatedDestinationAndStart' started at 2026-11-29 14:22:54.736
Test Case 'CapturePomodoroLinkPresentationTests.testMovedWithCreatedDestinationAndStart' passed (0.0 seconds)
Test Case 'CapturePomodoroLinkPresentationTests.testMovedWithoutCreatedDestinationOmitsCreatedNote' started at 2026-11-29 14:22:54.736
Test Case 'CapturePomodoroLinkPresentationTests.testMovedWithoutCreatedDestinationOmitsCreatedNote' passed (0.0 seconds)
Test Case 'CapturePomodoroLinkPresentationTests.testSeveralDroppedDependenciesCollapseToACountChip' started at 2026-11-29 14:22:54.736
Test Case 'CapturePomodoroLinkPresentationTests.testSeveralDroppedDependenciesCollapseToACountChip' passed (0.0 seconds)
Test Suite 'CapturePomodoroLinkPresentationTests' passed at 2026-11-29 14:22:54.737
	 Executed 11 tests, with 0 failures (0 unexpected) in 0.103 (0.103) seconds
Test Suite 'CapturePomodoroMergePresentationTests' started at 2026-11-29 14:22:54.737
Test Case 'CapturePomodoroMergePresentationTests.testImpliedMergeMarksCurrentAndNextAndTeachesTheSpelling' started at 2026-11-29 14:22:54.737
Test Case 'CapturePomodoroMergePresentationTests.testImpliedMergeMarksCurrentAndNextAndTeachesTheSpelling' passed (0.001 seconds)
Test Case 'CapturePomodoroMergePresentationTests.testMergePreviewUsesBobNamesAbsorbedRowsAndDuplicateCounts' started at 2026-11-29 14:22:54.737
Test Case 'CapturePomodoroMergePresentationTests.testMergePreviewUsesBobNamesAbsorbedRowsAndDuplicateCounts' passed (0.0 seconds)
Test Case 'CapturePomodoroMergePresentationTests.testMissingExplicitTeachesOnlyTheNameHint' started at 2026-11-29 14:22:54.738
Test Case 'CapturePomodoroMergePresentationTests.testMissingExplicitTeachesOnlyTheNameHint' passed (0.0 seconds)
Test Case 'CapturePomodoroMergePresentationTests.testNamedDestinationKeepsImpliedSourceWithoutNameHint' started at 2026-11-29 14:22:54.738
Test Case 'CapturePomodoroMergePresentationTests.testNamedDestinationKeepsImpliedSourceWithoutNameHint' passed (0.0 seconds)
Test Case 'CapturePomodoroMergePresentationTests.testOlderBobHasNoMergePresentation' started at 2026-11-29 14:22:54.738
Test Case 'CapturePomodoroMergePresentationTests.testOlderBobHasNoMergePresentation' passed (0.0 seconds)
Test Suite 'CapturePomodoroMergePresentationTests' passed at 2026-11-29 14:22:54.738
	 Executed 5 tests, with 0 failures (0 unexpected) in 0.002 (0.002) seconds
Test Suite 'CapturePomodoroPastPresentationTests' started at 2026-11-29 14:22:54.738
Test Case 'CapturePomodoroPastPresentationTests.testCalendarTrimFlagsCalendar' started at 2026-11-29 14:22:54.738
Test Case 'CapturePomodoroPastPresentationTests.testCalendarTrimFlagsCalendar' passed (0.001 seconds)
Test Case 'CapturePomodoroPastPresentationTests.testCompletionReplacesOnlyName' started at 2026-11-29 14:22:54.740
Test Case 'CapturePomodoroPastPresentationTests.testCompletionReplacesOnlyName' passed (0.0 seconds)
Test Case 'CapturePomodoroPastPresentationTests.testMalformedPastMetadataDegradesSafely' started at 2026-11-29 14:22:54.740
Test Case 'CapturePomodoroPastPresentationTests.testMalformedPastMetadataDegradesSafely' passed (0.0 seconds)
Test Case 'CapturePomodoroPastPresentationTests.testMidnightEndRendersFaithfullyInMemberOrder' started at 2026-11-29 14:22:54.740
Test Case 'CapturePomodoroPastPresentationTests.testMidnightEndRendersFaithfullyInMemberOrder' passed (0.001 seconds)
Test Case 'CapturePomodoroPastPresentationTests.testNextBoundaryFromExactBoundarySleepsFullInterval' started at 2026-11-29 14:22:54.741
Test Case 'CapturePomodoroPastPresentationTests.testNextBoundaryFromExactBoundarySleepsFullInterval' passed (0.0 seconds)
Test Case 'CapturePomodoroPastPresentationTests.testNextBoundaryFromMidInterval' started at 2026-11-29 14:22:54.741
Test Case 'CapturePomodoroPastPresentationTests.testNextBoundaryFromMidInterval' passed (0.0 seconds)
Test Case 'CapturePomodoroPastPresentationTests.testOlderPayloadWithoutPastStillDecodes' started at 2026-11-29 14:22:54.741
Test Case 'CapturePomodoroPastPresentationTests.testOlderPayloadWithoutPastStillDecodes' passed (0.0 seconds)
Test Case 'CapturePomodoroPastPresentationTests.testOrdinaryCloseDoesNotGroupWithPast' started at 2026-11-29 14:22:54.742
Test Case 'CapturePomodoroPastPresentationTests.testOrdinaryCloseDoesNotGroupWithPast' passed (0.001 seconds)
Test Case 'CapturePomodoroPastPresentationTests.testParseRepairSpansDistinguishFromCloseComplete' started at 2026-11-29 14:22:54.742
Test Case 'CapturePomodoroPastPresentationTests.testParseRepairSpansDistinguishFromCloseComplete' passed (0.0 seconds)
Test Case 'CapturePomodoroPastPresentationTests.testParseSingleDecodesPast' started at 2026-11-29 14:22:54.742
Test Case 'CapturePomodoroPastPresentationTests.testParseSingleDecodesPast' passed (0.101 seconds)
Test Case 'CapturePomodoroPastPresentationTests.testParseStackPreservesTypedOrderAndOffsets' started at 2026-11-29 14:22:54.843
Test Case 'CapturePomodoroPastPresentationTests.testParseStackPreservesTypedOrderAndOffsets' passed (0.0 seconds)
Test Case 'CapturePomodoroPastPresentationTests.testRefusalDecodesAsFailure' started at 2026-11-29 14:22:54.843
Test Case 'CapturePomodoroPastPresentationTests.testRefusalDecodesAsFailure' passed (0.0 seconds)
Test Case 'CapturePomodoroPastPresentationTests.testRepairStackShowsOneDedupedTrim' started at 2026-11-29 14:22:54.844
Test Case 'CapturePomodoroPastPresentationTests.testRepairStackShowsOneDedupedTrim' passed (0.001 seconds)
Test Case 'CapturePomodoroPastPresentationTests.testSegmentCompletionDecodesBobAuthoredRowFields' started at 2026-11-29 14:22:54.845
Test Case 'CapturePomodoroPastPresentationTests.testSegmentCompletionDecodesBobAuthoredRowFields' passed (0.0 seconds)
Test Case 'CapturePomodoroPastPresentationTests.testSegmentPlacementAndCutDetailsAppearOnPastCard' started at 2026-11-29 14:22:54.845
Test Case 'CapturePomodoroPastPresentationTests.testSegmentPlacementAndCutDetailsAppearOnPastCard' passed (0.001 seconds)
Test Case 'CapturePomodoroPastPresentationTests.testSeparatedStacksNeverMerge' started at 2026-11-29 14:22:54.846
Test Case 'CapturePomodoroPastPresentationTests.testSeparatedStacksNeverMerge' passed (0.001 seconds)
Test Case 'CapturePomodoroPastPresentationTests.testShouldArmOnlyForVisiblePast' started at 2026-11-29 14:22:54.847
Test Case 'CapturePomodoroPastPresentationTests.testShouldArmOnlyForVisiblePast' passed (0.0 seconds)
Test Case 'CapturePomodoroPastPresentationTests.testSuccessSingleDecodesPastAndOmitsTopLevelClose' started at 2026-11-29 14:22:54.847
Test Case 'CapturePomodoroPastPresentationTests.testSuccessSingleDecodesPastAndOmitsTopLevelClose' passed (0.0 seconds)
Test Case 'CapturePomodoroPastPresentationTests.testSuccessorOffersFlowThroughHelpers' started at 2026-11-29 14:22:54.848
Test Case 'CapturePomodoroPastPresentationTests.testSuccessorOffersFlowThroughHelpers' passed (0.0 seconds)
Test Case 'CapturePomodoroPastPresentationTests.testTaskEffectsWorkLogAndContinuation' started at 2026-11-29 14:22:54.848
Test Case 'CapturePomodoroPastPresentationTests.testTaskEffectsWorkLogAndContinuation' passed (0.001 seconds)
Test Case 'CapturePomodoroPastPresentationTests.testTwoMemberStackGroupsTogether' started at 2026-11-29 14:22:54.849
Test Case 'CapturePomodoroPastPresentationTests.testTwoMemberStackGroupsTogether' passed (0.001 seconds)
Test Suite 'CapturePomodoroPastPresentationTests' passed at 2026-11-29 14:22:54.850
	 Executed 21 tests, with 0 failures (0 unexpected) in 0.111 (0.111) seconds
Test Suite 'CapturePomodoroResetPresentationTests' started at 2026-11-29 14:22:54.850
Test Case 'CapturePomodoroResetPresentationTests.testDryRunResetUsesWouldVerb' started at 2026-11-29 14:22:54.850
Test Case 'CapturePomodoroResetPresentationTests.testDryRunResetUsesWouldVerb' passed (0.0 seconds)
Test Case 'CapturePomodoroResetPresentationTests.testLinkResetKeepsViaText' started at 2026-11-29 14:22:54.850
Test Case 'CapturePomodoroResetPresentationTests.testLinkResetKeepsViaText' passed (0.0 seconds)
Test Case 'CapturePomodoroResetPresentationTests.testOldBobCloseWithoutResetDecodesWithNilReset' started at 2026-11-29 14:22:54.850
Test Case 'CapturePomodoroResetPresentationTests.testOldBobCloseWithoutResetDecodesWithNilReset' passed (0.101 seconds)
Test Case 'CapturePomodoroResetPresentationTests.testRealBobResetPresentsTitleDestinationAndStatus' started at 2026-11-29 14:22:54.951
Test Case 'CapturePomodoroResetPresentationTests.testRealBobResetPresentsTitleDestinationAndStatus' passed (0.001 seconds)
Test Suite 'CapturePomodoroResetPresentationTests' passed at 2026-11-29 14:22:54.952
	 Executed 4 tests, with 0 failures (0 unexpected) in 0.102 (0.102) seconds
Test Suite 'CapturePomodoroShiftPresentationTests' started at 2026-11-29 14:22:54.952
Test Case 'CapturePomodoroShiftPresentationTests.testCommittedCaptureUsesShiftedVerb' started at 2026-11-29 14:22:54.952
Test Case 'CapturePomodoroShiftPresentationTests.testCommittedCaptureUsesShiftedVerb' passed (0.0 seconds)
Test Case 'CapturePomodoroShiftPresentationTests.testDryRunPreviewUsesWouldShiftWithBeforeAfterTiming' started at 2026-11-29 14:22:54.952
Test Case 'CapturePomodoroShiftPresentationTests.testDryRunPreviewUsesWouldShiftWithBeforeAfterTiming' passed (0.0 seconds)
Test Case 'CapturePomodoroShiftPresentationTests.testEarlierShiftUsesBackwardChevron' started at 2026-11-29 14:22:54.952
Test Case 'CapturePomodoroShiftPresentationTests.testEarlierShiftUsesBackwardChevron' passed (0.0 seconds)
Test Case 'CapturePomodoroShiftPresentationTests.testInitReturnsNilWithoutShiftSummary' started at 2026-11-29 14:22:54.953
Test Case 'CapturePomodoroShiftPresentationTests.testInitReturnsNilWithoutShiftSummary' passed (0.0 seconds)
Test Case 'CapturePomodoroShiftPresentationTests.testUnnamedTargetFallsBackToCurrentSession' started at 2026-11-29 14:22:54.953
Test Case 'CapturePomodoroShiftPresentationTests.testUnnamedTargetFallsBackToCurrentSession' passed (0.0 seconds)
Test Suite 'CapturePomodoroShiftPresentationTests' passed at 2026-11-29 14:22:54.953
	 Executed 5 tests, with 0 failures (0 unexpected) in 0.001 (0.001) seconds
Test Suite 'CapturePomodoroSplitPresentationTests' started at 2026-11-29 14:22:54.953
Test Case 'CapturePomodoroSplitPresentationTests.testOlderBobHasNoSplitPresentation' started at 2026-11-29 14:22:54.953
Test Case 'CapturePomodoroSplitPresentationTests.testOlderBobHasNoSplitPresentation' passed (0.0 seconds)
Test Case 'CapturePomodoroSplitPresentationTests.testSplitPreviewUsesBobNamesCreatedRowsAndLinkCounts' started at 2026-11-29 14:22:54.953
Test Case 'CapturePomodoroSplitPresentationTests.testSplitPreviewUsesBobNamesCreatedRowsAndLinkCounts' passed (0.001 seconds)
Test Suite 'CapturePomodoroSplitPresentationTests' passed at 2026-11-29 14:22:54.954
	 Executed 2 tests, with 0 failures (0 unexpected) in 0.001 (0.001) seconds
Test Suite 'CapturePomodoroStartPresentationTests' started at 2026-11-29 14:22:54.954
Test Case 'CapturePomodoroStartPresentationTests.testBadgeFallsBackToCapsuleAboveFifty' started at 2026-11-29 14:22:54.954
Test Case 'CapturePomodoroStartPresentationTests.testBadgeFallsBackToCapsuleAboveFifty' passed (0.0 seconds)
Test Case 'CapturePomodoroStartPresentationTests.testBareEmptyStartKeepsNameHint' started at 2026-11-29 14:22:54.954
Test Case 'CapturePomodoroStartPresentationTests.testBareEmptyStartKeepsNameHint' passed (0.0 seconds)
Test Case 'CapturePomodoroStartPresentationTests.testBareStartTeachesDropAndHashNameAndJoinsAccessibilitySummary' started at 2026-11-29 14:22:54.955
Test Case 'CapturePomodoroStartPresentationTests.testBareStartTeachesDropAndHashNameAndJoinsAccessibilitySummary' passed (0.0 seconds)
Test Case 'CapturePomodoroStartPresentationTests.testCommittedCaptureUsesStartedVerb' started at 2026-11-29 14:22:54.955
Test Case 'CapturePomodoroStartPresentationTests.testCommittedCaptureUsesStartedVerb' passed (0.1 seconds)
Test Case 'CapturePomodoroStartPresentationTests.testCommittedDropReadsDroppedVerb' started at 2026-11-29 14:22:55.055
Test Case 'CapturePomodoroStartPresentationTests.testCommittedDropReadsDroppedVerb' passed (0.001 seconds)
Test Case 'CapturePomodoroStartPresentationTests.testCreatedCommitShowsCreatedBadge' started at 2026-11-29 14:22:55.056
Test Case 'CapturePomodoroStartPresentationTests.testCreatedCommitShowsCreatedBadge' passed (0.0 seconds)
Test Case 'CapturePomodoroStartPresentationTests.testCreatedDryRunShowsNewBadgeAndNewSessionBody' started at 2026-11-29 14:22:55.057
Test Case 'CapturePomodoroStartPresentationTests.testCreatedDryRunShowsNewBadgeAndNewSessionBody' passed (0.0 seconds)
Test Case 'CapturePomodoroStartPresentationTests.testDropAllFixtureSummarizesNothingLeftQueued' started at 2026-11-29 14:22:55.057
Test Case 'CapturePomodoroStartPresentationTests.testDropAllFixtureSummarizesNothingLeftQueued' passed (0.0 seconds)
Test Case 'CapturePomodoroStartPresentationTests.testDropFixtureMergesKeptAndDroppedInLineupOrder' started at 2026-11-29 14:22:55.057
Test Case 'CapturePomodoroStartPresentationTests.testDropFixtureMergesKeptAndDroppedInLineupOrder' passed (0.0 seconds)
Test Case 'CapturePomodoroStartPresentationTests.testDropParseFixturesDecodeModesSpansAndNeeds' started at 2026-11-29 14:22:55.058
Test Case 'CapturePomodoroStartPresentationTests.testDropParseFixturesDecodeModesSpansAndNeeds' passed (0.001 seconds)
Test Case 'CapturePomodoroStartPresentationTests.testDryRunPreviewUsesWouldStartWithExistingEntry' started at 2026-11-29 14:22:55.059
Test Case 'CapturePomodoroStartPresentationTests.testDryRunPreviewUsesWouldStartWithExistingEntry' passed (0.0 seconds)
Test Case 'CapturePomodoroStartPresentationTests.testEventConflictsDecodeForAdjustAndShift' started at 2026-11-29 14:22:55.059
Test Case 'CapturePomodoroStartPresentationTests.testEventConflictsDecodeForAdjustAndShift' passed (0.0 seconds)
Test Case 'CapturePomodoroStartPresentationTests.testEventRunAndConflictDecodeIntoCalendarPreview' started at 2026-11-29 14:22:55.059
Test Case 'CapturePomodoroStartPresentationTests.testEventRunAndConflictDecodeIntoCalendarPreview' passed (0.0 seconds)
Test Case 'CapturePomodoroStartPresentationTests.testEveryStartFixtureDecodes' started at 2026-11-29 14:22:55.059
Test Case 'CapturePomodoroStartPresentationTests.testEveryStartFixtureDecodes' passed (0.005 seconds)
Test Case 'CapturePomodoroStartPresentationTests.testExistingNamedStartTeachesDropOnly' started at 2026-11-29 14:22:55.064
Test Case 'CapturePomodoroStartPresentationTests.testExistingNamedStartTeachesDropOnly' passed (0.0 seconds)
Test Case 'CapturePomodoroStartPresentationTests.testInitReturnsNilWithoutStartSummary' started at 2026-11-29 14:22:55.064
Test Case 'CapturePomodoroStartPresentationTests.testInitReturnsNilWithoutStartSummary' passed (0.0 seconds)
Test Case 'CapturePomodoroStartPresentationTests.testLeftoverStartActionDecodesAsPlainStart' started at 2026-11-29 14:22:55.064
Test Case 'CapturePomodoroStartPresentationTests.testLeftoverStartActionDecodesAsPlainStart' passed (0.0 seconds)
Test Case 'CapturePomodoroStartPresentationTests.testLinkStartWithoutTasksKeepsEmptyLineup' started at 2026-11-29 14:22:55.065
Test Case 'CapturePomodoroStartPresentationTests.testLinkStartWithoutTasksKeepsEmptyLineup' passed (0.0 seconds)
Test Case 'CapturePomodoroStartPresentationTests.testMixedClockStructuredWarningAppearsInStartPreview' started at 2026-11-29 14:22:55.065
Test Case 'CapturePomodoroStartPresentationTests.testMixedClockStructuredWarningAppearsInStartPreview' passed (0.0 seconds)
Test Case 'CapturePomodoroStartPresentationTests.testNamedCreatedEntryReportsCreatedState' started at 2026-11-29 14:22:55.065
Test Case 'CapturePomodoroStartPresentationTests.testNamedCreatedEntryReportsCreatedState' passed (0.0 seconds)
Test Case 'CapturePomodoroStartPresentationTests.testNamedDropFixtureShowsSummaryWithoutHint' started at 2026-11-29 14:22:55.065
Test Case 'CapturePomodoroStartPresentationTests.testNamedDropFixtureShowsSummaryWithoutHint' passed (0.0 seconds)
Test Case 'CapturePomodoroStartPresentationTests.testNamedIncompleteFixtureParsesNameSpans' started at 2026-11-29 14:22:55.066
Test Case 'CapturePomodoroStartPresentationTests.testNamedIncompleteFixtureParsesNameSpans' passed (0.0 seconds)
Test Case 'CapturePomodoroStartPresentationTests.testNamedSwapFixtureTakesOverRunningLedger' started at 2026-11-29 14:22:55.066
Test Case 'CapturePomodoroStartPresentationTests.testNamedSwapFixtureTakesOverRunningLedger' passed (0.0 seconds)
Test Case 'CapturePomodoroStartPresentationTests.testNewOffClockKeysTakePrecedenceOverLegacyKeys' started at 2026-11-29 14:22:55.066
Test Case 'CapturePomodoroStartPresentationTests.testNewOffClockKeysTakePrecedenceOverLegacyKeys' passed (0.0 seconds)
Test Case 'CapturePomodoroStartPresentationTests.testNumberedRowsNeverHideUnderMore' started at 2026-11-29 14:22:55.066
Test Case 'CapturePomodoroStartPresentationTests.testNumberedRowsNeverHideUnderMore' passed (0.001 seconds)
Test Case 'CapturePomodoroStartPresentationTests.testOlderBobWithoutOverdueOrCloseFirstStillGetsBanner' started at 2026-11-29 14:22:55.067
Test Case 'CapturePomodoroStartPresentationTests.testOlderBobWithoutOverdueOrCloseFirstStillGetsBanner' passed (0.0 seconds)
Test Case 'CapturePomodoroStartPresentationTests.testOlderBobWithoutOverrideDecodesAsPlainStart' started at 2026-11-29 14:22:55.067
Test Case 'CapturePomodoroStartPresentationTests.testOlderBobWithoutOverrideDecodesAsPlainStart' passed (0.0 seconds)
Test Case 'CapturePomodoroStartPresentationTests.testOverrideOverdueFixtureNamesStillOpenPastEnd' started at 2026-11-29 14:22:55.067
Test Case 'CapturePomodoroStartPresentationTests.testOverrideOverdueFixtureNamesStillOpenPastEnd' passed (0.0 seconds)
Test Case 'CapturePomodoroStartPresentationTests.testOverrideRestartCommitUsesRestartedVerb' started at 2026-11-29 14:22:55.068
Test Case 'CapturePomodoroStartPresentationTests.testOverrideRestartCommitUsesRestartedVerb' passed (0.0 seconds)
Test Case 'CapturePomodoroStartPresentationTests.testOverrideRestartFixtureRewordsCardFooterAndNotification' started at 2026-11-29 14:22:55.068
Test Case 'CapturePomodoroStartPresentationTests.testOverrideRestartFixtureRewordsCardFooterAndNotification' passed (0.0 seconds)
Test Case 'CapturePomodoroStartPresentationTests.testOverrideSwapFreshCreatedFixtureShowsNewBadge' started at 2026-11-29 14:22:55.068
Test Case 'CapturePomodoroStartPresentationTests.testOverrideSwapFreshCreatedFixtureShowsNewBadge' passed (0.0 seconds)
Test Case 'CapturePomodoroStartPresentationTests.testOverrideSwapKeptFixtureTakesOverLedger' started at 2026-11-29 14:22:55.069
Test Case 'CapturePomodoroStartPresentationTests.testOverrideSwapKeptFixtureTakesOverLedger' passed (0.0 seconds)
Test Case 'CapturePomodoroStartPresentationTests.testOverrideUnnamedFixtureShowsDerivedLabel' started at 2026-11-29 14:22:55.069
Test Case 'CapturePomodoroStartPresentationTests.testOverrideUnnamedFixtureShowsDerivedLabel' passed (0.0 seconds)
Test Case 'CapturePomodoroStartPresentationTests.testOverrideUnnamedWithNullChipDoesNotUseHomesLabelAsRestartName' started at 2026-11-29 14:22:55.069
Test Case 'CapturePomodoroStartPresentationTests.testOverrideUnnamedWithNullChipDoesNotUseHomesLabelAsRestartName' passed (0.0 seconds)
Test Case 'CapturePomodoroStartPresentationTests.testOverrideUnnamedWithoutHomesFallsBackToSession' started at 2026-11-29 14:22:55.070
Test Case 'CapturePomodoroStartPresentationTests.testOverrideUnnamedWithoutHomesFallsBackToSession' passed (0.0 seconds)
Test Case 'CapturePomodoroStartPresentationTests.testPlainStartHasNoOverrideBanner' started at 2026-11-29 14:22:55.070
Test Case 'CapturePomodoroStartPresentationTests.testPlainStartHasNoOverrideBanner' passed (0.0 seconds)
Test Case 'CapturePomodoroStartPresentationTests.testQueuedTaskRowsMapStatusGlyphsAndLocators' started at 2026-11-29 14:22:55.070
Test Case 'CapturePomodoroStartPresentationTests.testQueuedTaskRowsMapStatusGlyphsAndLocators' passed (0.0 seconds)
Test Case 'CapturePomodoroStartPresentationTests.testRetiredDoubleEqualsParseFixtureTeachesRewrite' started at 2026-11-29 14:22:55.071
Test Case 'CapturePomodoroStartPresentationTests.testRetiredDoubleEqualsParseFixtureTeachesRewrite' passed (0.0 seconds)
Test Case 'CapturePomodoroStartPresentationTests.testSessionStartCardTitleAndFooterAction' started at 2026-11-29 14:22:55.071
Test Case 'CapturePomodoroStartPresentationTests.testSessionStartCardTitleAndFooterAction' passed (0.0 seconds)
Test Case 'CapturePomodoroStartPresentationTests.testSessionStartGateRequiresWholeItemKind' started at 2026-11-29 14:22:55.071
Test Case 'CapturePomodoroStartPresentationTests.testSessionStartGateRequiresWholeItemKind' passed (0.0 seconds)
Test Case 'CapturePomodoroStartPresentationTests.testSingleQueuedTaskUsesSingularNotificationBody' started at 2026-11-29 14:22:55.071
Test Case 'CapturePomodoroStartPresentationTests.testSingleQueuedTaskUsesSingularNotificationBody' passed (0.0 seconds)
Test Case 'CapturePomodoroStartPresentationTests.testSingleRowHintDropsIt' started at 2026-11-29 14:22:55.071
Test Case 'CapturePomodoroStartPresentationTests.testSingleRowHintDropsIt' passed (0.0 seconds)
Test Case 'CapturePomodoroStartPresentationTests.testStartsDuringEventWarningStripsMarkAndSpeaks' started at 2026-11-29 14:22:55.072
Test Case 'CapturePomodoroStartPresentationTests.testStartsDuringEventWarningStripsMarkAndSpeaks' passed (0.0 seconds)
Test Case 'CapturePomodoroStartPresentationTests.testSwapUsesDerivedNameOnlyForTheDisplacedAndDemotedSessions' started at 2026-11-29 14:22:55.072
Test Case 'CapturePomodoroStartPresentationTests.testSwapUsesDerivedNameOnlyForTheDisplacedAndDemotedSessions' passed (0.0 seconds)
Test Case 'CapturePomodoroStartPresentationTests.testTaskRowDisplayTitleHidesWikilinkAndCodeMarkup' started at 2026-11-29 14:22:55.072
Test Case 'CapturePomodoroStartPresentationTests.testTaskRowDisplayTitleHidesWikilinkAndCodeMarkup' passed (0.0 seconds)
Test Case 'CapturePomodoroStartPresentationTests.testTaskRowOverflowCountsBeyondCloseCardCap' started at 2026-11-29 14:22:55.072
Test Case 'CapturePomodoroStartPresentationTests.testTaskRowOverflowCountsBeyondCloseCardCap' passed (0.0 seconds)
Test Case 'CapturePomodoroStartPresentationTests.testUnknownOverrideActionDecodesAsPlainStart' started at 2026-11-29 14:22:55.073
Test Case 'CapturePomodoroStartPresentationTests.testUnknownOverrideActionDecodesAsPlainStart' passed (0.0 seconds)
Test Case 'CapturePomodoroStartPresentationTests.testUnnamedEmptyStartReadsNextSessionAndNothingQueued' started at 2026-11-29 14:22:55.073
Test Case 'CapturePomodoroStartPresentationTests.testUnnamedEmptyStartReadsNextSessionAndNothingQueued' passed (0.0 seconds)
Test Case 'CapturePomodoroStartPresentationTests.testUnnumberedRowsRenderWithoutBadges' started at 2026-11-29 14:22:55.073
Test Case 'CapturePomodoroStartPresentationTests.testUnnumberedRowsRenderWithoutBadges' passed (0.0 seconds)
Test Suite 'CapturePomodoroStartPresentationTests' passed at 2026-11-29 14:22:55.073
	 Executed 49 tests, with 0 failures (0 unexpected) in 0.119 (0.119) seconds
Test Suite 'CapturePomodorosTests' started at 2026-11-29 14:22:55.073
Test Case 'CapturePomodorosTests.testCurrentThreeDecodesCount' started at 2026-11-29 14:22:55.073
Test Case 'CapturePomodorosTests.testCurrentThreeDecodesCount' passed (0.0 seconds)
Test Case 'CapturePomodorosTests.testCurrentTwelveDecodesFullCount' started at 2026-11-29 14:22:55.074
Test Case 'CapturePomodorosTests.testCurrentTwelveDecodesFullCount' passed (0.0 seconds)
Test Case 'CapturePomodorosTests.testLegacyPayloadWithoutDayFileRefOrStateDecodesDefaults' started at 2026-11-29 14:22:55.074
Test Case 'CapturePomodorosTests.testLegacyPayloadWithoutDayFileRefOrStateDecodesDefaults' passed (0.0 seconds)
Test Case 'CapturePomodorosTests.testLegacyResponseWithoutCountDecodesNil' started at 2026-11-29 14:22:55.074
Test Case 'CapturePomodorosTests.testLegacyResponseWithoutCountDecodesNil' passed (0.0 seconds)
Test Case 'CapturePomodorosTests.testNoneRunningDecodesNilCount' started at 2026-11-29 14:22:55.074
Test Case 'CapturePomodorosTests.testNoneRunningDecodesNilCount' passed (0.0 seconds)
Test Case 'CapturePomodorosTests.testUnknownStateDecodesAsOther' started at 2026-11-29 14:22:55.074
Test Case 'CapturePomodorosTests.testUnknownStateDecodesAsOther' passed (0.0 seconds)
Test Suite 'CapturePomodorosTests' passed at 2026-11-29 14:22:55.074
	 Executed 6 tests, with 0 failures (0 unexpected) in 0.001 (0.001) seconds
Test Suite 'CaptureProjectNoteMovePresentationTests' started at 2026-11-29 14:22:55.074
Test Case 'CaptureProjectNoteMovePresentationTests.testBandPluralizesAndSkipsBlankDetails' started at 2026-11-29 14:22:55.074
Test Case 'CaptureProjectNoteMovePresentationTests.testBandPluralizesAndSkipsBlankDetails' passed (0.0 seconds)
Test Case 'CaptureProjectNoteMovePresentationTests.testBandWithoutSummaryStillRendersWithBareParent' started at 2026-11-29 14:22:55.074
Test Case 'CaptureProjectNoteMovePresentationTests.testBandWithoutSummaryStillRendersWithBareParent' passed (0.0 seconds)
Test Case 'CaptureProjectNoteMovePresentationTests.testGhostAnchorsAfterEachMoveBullet' started at 2026-11-29 14:22:55.075
Test Case 'CaptureProjectNoteMovePresentationTests.testGhostAnchorsAfterEachMoveBullet' passed (0.0 seconds)
Test Case 'CaptureProjectNoteMovePresentationTests.testGhostHandlesMultibyteDraftsByByteOffsets' started at 2026-11-29 14:22:55.075
Test Case 'CaptureProjectNoteMovePresentationTests.testGhostHandlesMultibyteDraftsByByteOffsets' passed (0.0 seconds)
Test Case 'CaptureProjectNoteMovePresentationTests.testGhostRangeCheckSkipsOnlyTheEditedBullet' started at 2026-11-29 14:22:55.075
Test Case 'CaptureProjectNoteMovePresentationTests.testGhostRangeCheckSkipsOnlyTheEditedBullet' passed (0.0 seconds)
Test Case 'CaptureProjectNoteMovePresentationTests.testGhostSkipsMalformedRanges' started at 2026-11-29 14:22:55.075
Test Case 'CaptureProjectNoteMovePresentationTests.testGhostSkipsMalformedRanges' passed (0.0 seconds)
Test Case 'CaptureProjectNoteMovePresentationTests.testGhostStalePreviewHidesEveryBullet' started at 2026-11-29 14:22:55.075
Test Case 'CaptureProjectNoteMovePresentationTests.testGhostStalePreviewHidesEveryBullet' passed (0.1 seconds)
Test Case 'CaptureProjectNoteMovePresentationTests.testGhostStalenessHidesOnAnyDraftMismatch' started at 2026-11-29 14:22:55.175
Test Case 'CaptureProjectNoteMovePresentationTests.testGhostStalenessHidesOnAnyDraftMismatch' passed (0.0 seconds)
Test Case 'CaptureProjectNoteMovePresentationTests.testHintHidesWhenMovesExist' started at 2026-11-29 14:22:55.176
Test Case 'CaptureProjectNoteMovePresentationTests.testHintHidesWhenMovesExist' passed (0.0 seconds)
Test Case 'CaptureProjectNoteMovePresentationTests.testMV17FixtureDecodesMoveHintWithoutMoves' started at 2026-11-29 14:22:55.176
Test Case 'CaptureProjectNoteMovePresentationTests.testMV17FixtureDecodesMoveHintWithoutMoves' passed (0.101 seconds)
Test Case 'CaptureProjectNoteMovePresentationTests.testMV1FixtureDecodesOneMoveWithSummaryAndRepair' started at 2026-11-29 14:22:55.277
Test Case 'CaptureProjectNoteMovePresentationTests.testMV1FixtureDecodesOneMoveWithSummaryAndRepair' passed (0.001 seconds)
Test Case 'CaptureProjectNoteMovePresentationTests.testMV4FixtureDecodesColonMoveWithNextDetail' started at 2026-11-29 14:22:55.278
Test Case 'CaptureProjectNoteMovePresentationTests.testMV4FixtureDecodesColonMoveWithNextDetail' passed (0.0 seconds)
Test Case 'CaptureProjectNoteMovePresentationTests.testMV5FixtureDecodesOfferMovedFrom' started at 2026-11-29 14:22:55.278
Test Case 'CaptureProjectNoteMovePresentationTests.testMV5FixtureDecodesOfferMovedFrom' passed (0.0 seconds)
Test Case 'CaptureProjectNoteMovePresentationTests.testOlderBobWithoutMoveKeysDecodesTolerantly' started at 2026-11-29 14:22:55.279
Test Case 'CaptureProjectNoteMovePresentationTests.testOlderBobWithoutMoveKeysDecodesTolerantly' passed (0.0 seconds)
Test Case 'CaptureProjectNoteMovePresentationTests.testStatusGlyphs' started at 2026-11-29 14:22:55.279
Test Case 'CaptureProjectNoteMovePresentationTests.testStatusGlyphs' passed (0.0 seconds)
Test Suite 'CaptureProjectNoteMovePresentationTests' passed at 2026-11-29 14:22:55.279
	 Executed 15 tests, with 0 failures (0 unexpected) in 0.205 (0.205) seconds
Test Suite 'CaptureProjectNotePresentationTests' started at 2026-11-29 14:22:55.279
Test Case 'CaptureProjectNotePresentationTests.testAuthoredColonPlusPickedOfferCountsBothLinks' started at 2026-11-29 14:22:55.279
Test Case 'CaptureProjectNotePresentationTests.testAuthoredColonPlusPickedOfferCountsBothLinks' passed (0.0 seconds)
Test Case 'CaptureProjectNotePresentationTests.testEmptyLinksAndMissingNoteYieldNil' started at 2026-11-29 14:22:55.279
Test Case 'CaptureProjectNotePresentationTests.testEmptyLinksAndMissingNoteYieldNil' passed (0.0 seconds)
Test Case 'CaptureProjectNotePresentationTests.testEmptyProjectOffersShowMessageOnlyWithoutLinkGuard' started at 2026-11-29 14:22:55.279
Test Case 'CaptureProjectNotePresentationTests.testEmptyProjectOffersShowMessageOnlyWithoutLinkGuard' passed (0.0 seconds)
Test Case 'CaptureProjectNotePresentationTests.testFixtureDecodesTwoTaskLinks' started at 2026-11-29 14:22:55.280
Test Case 'CaptureProjectNotePresentationTests.testFixtureDecodesTwoTaskLinks' passed (0.0 seconds)
Test Case 'CaptureProjectNotePresentationTests.testOfferFixtureDecodesProjectSuccessors' started at 2026-11-29 14:22:55.280
Test Case 'CaptureProjectNotePresentationTests.testOfferFixtureDecodesProjectSuccessors' passed (0.0 seconds)
Test Case 'CaptureProjectNotePresentationTests.testOneLinkIntoExistingPomodoroUsesSingular' started at 2026-11-29 14:22:55.280
Test Case 'CaptureProjectNotePresentationTests.testOneLinkIntoExistingPomodoroUsesSingular' passed (0.0 seconds)
Test Case 'CaptureProjectNotePresentationTests.testPickedOnlyOfferCountsItsLinkOnce' started at 2026-11-29 14:22:55.280
Test Case 'CaptureProjectNotePresentationTests.testPickedOnlyOfferCountsItsLinkOnce' passed (0.0 seconds)
Test Case 'CaptureProjectNotePresentationTests.testTwoLinksIntoNewNamedPomodoro' started at 2026-11-29 14:22:55.280
Test Case 'CaptureProjectNotePresentationTests.testTwoLinksIntoNewNamedPomodoro' passed (0.0 seconds)
Test Case 'CaptureProjectNotePresentationTests.testUnnamedPomodoroFallsBackToToday' started at 2026-11-29 14:22:55.280
Test Case 'CaptureProjectNotePresentationTests.testUnnamedPomodoroFallsBackToToday' passed (0.0 seconds)
Test Case 'CaptureProjectNotePresentationTests.testUnselectedOffersAddNoLinkedCount' started at 2026-11-29 14:22:55.281
Test Case 'CaptureProjectNotePresentationTests.testUnselectedOffersAddNoLinkedCount' passed (0.0 seconds)
Test Suite 'CaptureProjectNotePresentationTests' passed at 2026-11-29 14:22:55.281
	 Executed 10 tests, with 0 failures (0 unexpected) in 0.002 (0.002) seconds
Test Suite 'CapturePullInClientTests' started at 2026-11-29 14:22:55.281
Test Case 'CapturePullInClientTests.testBlankCancelReasonOmitsEqualsAndDuplicateVerdictKeysAreRejected' started at 2026-11-29 14:22:55.281
Test Case 'CapturePullInClientTests.testBlankCancelReasonOmitsEqualsAndDuplicateVerdictKeysAreRejected' passed (0.01 seconds)
Test Case 'CapturePullInClientTests.testCarryAndPullConflictsWithExplicitNoPullAndProofExpiresWithBobIdentity' started at 2026-11-29 14:22:55.291
Test Case 'CapturePullInClientTests.testCarryAndPullConflictsWithExplicitNoPullAndProofExpiresWithBobIdentity' passed (0.009 seconds)
Test Case 'CapturePullInClientTests.testEmptyMetRequirementSubmissionStillSendsReqChoice' started at 2026-11-29 14:22:55.300
Test Case 'CapturePullInClientTests.testEmptyMetRequirementSubmissionStillSendsReqChoice' passed (0.018 seconds)
Test Case 'CapturePullInClientTests.testExactOldRefuseOverrideRejectionRetriesOnceAndCachesByExecutableIdentity' started at 2026-11-29 14:22:55.318
Test Case 'CapturePullInClientTests.testExactOldRefuseOverrideRejectionRetriesOnceAndCachesByExecutableIdentity' passed (0.026 seconds)
Test Case 'CapturePullInClientTests.testExecutableReplacementInvalidatesCachedGuardRejection' started at 2026-11-29 14:22:55.344
Test Case 'CapturePullInClientTests.testExecutableReplacementInvalidatesCachedGuardRejection' passed (0.047 seconds)
Test Case 'CapturePullInClientTests.testExplicitKeysAndNoneStayBeforeDelimiterAndPreserveDraftAndSeed' started at 2026-11-29 14:22:55.391
Test Case 'CapturePullInClientTests.testExplicitKeysAndNoneStayBeforeDelimiterAndPreserveDraftAndSeed' passed (0.016 seconds)
Test Case 'CapturePullInClientTests.testExplicitSelectionRequiresMatchingCapabilityAdvertisement' started at 2026-11-29 14:22:55.407
Test Case 'CapturePullInClientTests.testExplicitSelectionRequiresMatchingCapabilityAdvertisement' passed (0.0 seconds)
Test Case 'CapturePullInClientTests.testGuardFlagKnownUnsupportedLooksUpIdentityOnceFlagsAreCached' started at 2026-11-29 14:22:55.408
Test Case 'CapturePullInClientTests.testGuardFlagKnownUnsupportedLooksUpIdentityOnceFlagsAreCached' passed (0.015 seconds)
Test Case 'CapturePullInClientTests.testGuardFlagKnownUnsupportedSkipsIdentityLookupWhenEmpty' started at 2026-11-29 14:22:55.423
Test Case 'CapturePullInClientTests.testGuardFlagKnownUnsupportedSkipsIdentityLookupWhenEmpty' passed (0.0 seconds)
Test Case 'CapturePullInClientTests.testJumpOfferRequiresAdvertisedJumpCapabilityAndPinsArgvOrder' started at 2026-11-29 14:22:55.423
Test Case 'CapturePullInClientTests.testJumpOfferRequiresAdvertisedJumpCapabilityAndPinsArgvOrder' passed (0.109 seconds)
Test Case 'CapturePullInClientTests.testMoveAnswerPrecedesPullInAndRequiresCapability' started at 2026-11-29 14:22:55.531
Test Case 'CapturePullInClientTests.testMoveAnswerPrecedesPullInAndRequiresCapability' passed (0.018 seconds)
Test Case 'CapturePullInClientTests.testOfferVerdictsRequireAdvertisedCloseCapability' started at 2026-11-29 14:22:55.549
Test Case 'CapturePullInClientTests.testOfferVerdictsRequireAdvertisedCloseCapability' passed (0.01 seconds)
Test Case 'CapturePullInClientTests.testRefuseOverrideIsPassedOnlyWhenRequested' started at 2026-11-29 14:22:55.559
Test Case 'CapturePullInClientTests.testRefuseOverrideIsPassedOnlyWhenRequested' passed (0.017 seconds)
Test Case 'CapturePullInClientTests.testRequirePullInChoiceWithCapabilitySendsGuardFlag' started at 2026-11-29 14:22:55.576
Test Case 'CapturePullInClientTests.testRequirePullInChoiceWithCapabilitySendsGuardFlag' passed (0.009 seconds)
Test Case 'CapturePullInClientTests.testRequirePullInChoiceWithoutCapabilitySendsNoGuardFlag' started at 2026-11-29 14:22:55.585
Test Case 'CapturePullInClientTests.testRequirePullInChoiceWithoutCapabilitySendsNoGuardFlag' passed (0.009 seconds)
Test Case 'CapturePullInClientTests.testRequirementSubmissionUsesPreviewProvedCapabilityAndOneCaptureCall' started at 2026-11-29 14:22:55.594
Test Case 'CapturePullInClientTests.testRequirementSubmissionUsesPreviewProvedCapabilityAndOneCaptureCall' passed (0.026 seconds)
Test Case 'CapturePullInClientTests.testStructuredRefusalStaleKeyAndUnrelatedErrorsAreNeverRetried' started at 2026-11-29 14:22:55.620
Test Case 'CapturePullInClientTests.testStructuredRefusalStaleKeyAndUnrelatedErrorsAreNeverRetried' passed (0.024 seconds)
Test Suite 'CapturePullInClientTests' passed at 2026-11-29 14:22:55.644
	 Executed 17 tests, with 0 failures (0 unexpected) in 0.363 (0.363) seconds
Test Suite 'CapturePullInDecodingTests' started at 2026-11-29 14:22:55.644
Test Case 'CapturePullInDecodingTests.testBatchPullInAndOffersDecodeFromBothCloseForms' started at 2026-11-29 14:22:55.644
Test Case 'CapturePullInDecodingTests.testBatchPullInAndOffersDecodeFromBothCloseForms' passed (0.001 seconds)
Test Case 'CapturePullInDecodingTests.testFailureRefusalKeepsTopLevelOffersAndUnknownStrings' started at 2026-11-29 14:22:55.645
Test Case 'CapturePullInDecodingTests.testFailureRefusalKeepsTopLevelOffersAndUnknownStrings' passed (0.0 seconds)
Test Case 'CapturePullInDecodingTests.testJumpCapabilityAndLandingDecodeWithLostFallback' started at 2026-11-29 14:22:55.645
Test Case 'CapturePullInDecodingTests.testJumpCapabilityAndLandingDecodeWithLostFallback' passed (0.0 seconds)
Test Case 'CapturePullInDecodingTests.testKeepMovingArraysDecodeOnBothCloseSurfacesAndNestedRelationCompletes' started at 2026-11-29 14:22:55.645
Test Case 'CapturePullInDecodingTests.testKeepMovingArraysDecodeOnBothCloseSurfacesAndNestedRelationCompletes' passed (0.0 seconds)
Test Case 'CapturePullInDecodingTests.testLegacyAndZeroOfferCapabilitiesRemainDistinct' started at 2026-11-29 14:22:55.646
Test Case 'CapturePullInDecodingTests.testLegacyAndZeroOfferCapabilitiesRemainDistinct' passed (0.0 seconds)
Test Case 'CapturePullInDecodingTests.testNewWireFieldsEncodeAndDecodeWithoutChangingOpaqueKeys' started at 2026-11-29 14:22:55.646
Test Case 'CapturePullInDecodingTests.testNewWireFieldsEncodeAndDecodeWithoutChangingOpaqueKeys' passed (0.0 seconds)
Test Case 'CapturePullInDecodingTests.testNotePullNotificationNamesSelectedTasksAndDestinations' started at 2026-11-29 14:22:55.646
Test Case 'CapturePullInDecodingTests.testNotePullNotificationNamesSelectedTasksAndDestinations' passed (0.0 seconds)
Test Case 'CapturePullInDecodingTests.testNotePullOfferSourceSurvivesMovesAndIsOptional' started at 2026-11-29 14:22:55.646
Test Case 'CapturePullInDecodingTests.testNotePullOfferSourceSurvivesMovesAndIsOptional' passed (0.001 seconds)
Test Case 'CapturePullInDecodingTests.testRealBobKeepMovingFixturesDecodeForTaskAndPomodoroClose' started at 2026-11-29 14:22:55.647
Test Case 'CapturePullInDecodingTests.testRealBobKeepMovingFixturesDecodeForTaskAndPomodoroClose' passed (0.001 seconds)
Test Case 'CapturePullInDecodingTests.testRealBobNotePullFixturesDecodeAndRender' started at 2026-11-29 14:22:55.648
Test Case 'CapturePullInDecodingTests.testRealBobNotePullFixturesDecodeAndRender' passed (0.001 seconds)
Test Suite 'CapturePullInDecodingTests' passed at 2026-11-29 14:22:55.649
	 Executed 10 tests, with 0 failures (0 unexpected) in 0.005 (0.005) seconds
Test Suite 'CapturePullInOutcomesTests' started at 2026-11-29 14:22:55.649
Test Case 'CapturePullInOutcomesTests.testApprovedPrimaryAndSkipLabels' started at 2026-11-29 14:22:55.649
Test Case 'CapturePullInOutcomesTests.testApprovedPrimaryAndSkipLabels' passed (0.0 seconds)
Test Case 'CapturePullInOutcomesTests.testArgvSelectionUsesBobOrderAndDisablesFallbackForVerdicts' started at 2026-11-29 14:22:55.649
Test Case 'CapturePullInOutcomesTests.testArgvSelectionUsesBobOrderAndDisablesFallbackForVerdicts' passed (0.1 seconds)
Test Case 'CapturePullInOutcomesTests.testBobDescriptorProvidesEligibilityAndConsequenceCopy' started at 2026-11-29 14:22:55.749
Test Case 'CapturePullInOutcomesTests.testBobDescriptorProvidesEligibilityAndConsequenceCopy' passed (0.0 seconds)
Test Case 'CapturePullInOutcomesTests.testBulkMarksSkipRowsWithVerdicts' started at 2026-11-29 14:22:55.749
Test Case 'CapturePullInOutcomesTests.testBulkMarksSkipRowsWithVerdicts' passed (0.0 seconds)
Test Case 'CapturePullInOutcomesTests.testCopyEscStateAndReseedPreserveSurvivingChoices' started at 2026-11-29 14:22:55.750
Test Case 'CapturePullInOutcomesTests.testCopyEscStateAndReseedPreserveSurvivingChoices' passed (0.0 seconds)
Test Case 'CapturePullInOutcomesTests.testFallbackMarksAndVerdictsAreMutuallyExclusive' started at 2026-11-29 14:22:55.750
Test Case 'CapturePullInOutcomesTests.testFallbackMarksAndVerdictsAreMutuallyExclusive' passed (0.0 seconds)
Test Case 'CapturePullInOutcomesTests.testJumpPinSuppressesFallbackAndArmsJumpOnlyCommit' started at 2026-11-29 14:22:55.750
Test Case 'CapturePullInOutcomesTests.testJumpPinSuppressesFallbackAndArmsJumpOnlyCommit' passed (0.0 seconds)
Test Case 'CapturePullInOutcomesTests.testJumpPinSurvivesEscDiscardAndRefreshDropsLostPin' started at 2026-11-29 14:22:55.750
Test Case 'CapturePullInOutcomesTests.testJumpPinSurvivesEscDiscardAndRefreshDropsLostPin' passed (0.0 seconds)
Test Case 'CapturePullInOutcomesTests.testJumpPinTogglesMovesAndClearsWithoutMovingHighlight' started at 2026-11-29 14:22:55.751
Test Case 'CapturePullInOutcomesTests.testJumpPinTogglesMovesAndClearsWithoutMovingHighlight' passed (0.0 seconds)
Test Case 'CapturePullInOutcomesTests.testJumpSummaryTruncatesLongLabels' started at 2026-11-29 14:22:55.751
Test Case 'CapturePullInOutcomesTests.testJumpSummaryTruncatesLongLabels' passed (0.0 seconds)
Test Case 'CapturePullInOutcomesTests.testPrimaryLabelHonorsExplicitPickCount' started at 2026-11-29 14:22:55.751
Test Case 'CapturePullInOutcomesTests.testPrimaryLabelHonorsExplicitPickCount' passed (0.0 seconds)
Test Case 'CapturePullInOutcomesTests.testRefreshPreservesChoicesAndUpdatesDescriptors' started at 2026-11-29 14:22:55.751
Test Case 'CapturePullInOutcomesTests.testRefreshPreservesChoicesAndUpdatesDescriptors' passed (0.0 seconds)
Test Case 'CapturePullInOutcomesTests.testSameVerdictTogglesBackToLeaveAndIneligibleRowsStayUnchanged' started at 2026-11-29 14:22:55.751
Test Case 'CapturePullInOutcomesTests.testSameVerdictTogglesBackToLeaveAndIneligibleRowsStayUnchanged' passed (0.0 seconds)
Test Case 'CapturePullInOutcomesTests.testSetAdvancesReplaceAdvancesAndClearStaysOnTheRow' started at 2026-11-29 14:22:55.751
Test Case 'CapturePullInOutcomesTests.testSetAdvancesReplaceAdvancesAndClearStaysOnTheRow' passed (0.0 seconds)
Test Case 'CapturePullInOutcomesTests.testVisibleOrderStagingDiffersFromBobOrder' started at 2026-11-29 14:22:55.752
Test Case 'CapturePullInOutcomesTests.testVisibleOrderStagingDiffersFromBobOrder' passed (0.0 seconds)
Test Suite 'CapturePullInOutcomesTests' passed at 2026-11-29 14:22:55.752
	 Executed 15 tests, with 0 failures (0 unexpected) in 0.103 (0.103) seconds
Test Suite 'CapturePullInRequirementOutcomesTests' started at 2026-11-29 14:22:55.752
Test Case 'CapturePullInRequirementOutcomesTests.testAbsentIntermediateParentStillOverlaps' started at 2026-11-29 14:22:55.752
Test Case 'CapturePullInRequirementOutcomesTests.testAbsentIntermediateParentStillOverlaps' passed (0.0 seconds)
Test Case 'CapturePullInRequirementOutcomesTests.testAllDefaultCommitsAndReturnNeverPullsRequirement' started at 2026-11-29 14:22:55.752
Test Case 'CapturePullInRequirementOutcomesTests.testAllDefaultCommitsAndReturnNeverPullsRequirement' passed (0.0 seconds)
Test Case 'CapturePullInRequirementOutcomesTests.testComponentWiseAncestryAndDisjointOwners' started at 2026-11-29 14:22:55.752
Test Case 'CapturePullInRequirementOutcomesTests.testComponentWiseAncestryAndDisjointOwners' passed (0.0 seconds)
Test Case 'CapturePullInRequirementOutcomesTests.testDuplicateLabelsStayDistinctAndLegacyOfferOnlyUnchanged' started at 2026-11-29 14:22:55.753
Test Case 'CapturePullInRequirementOutcomesTests.testDuplicateLabelsStayDistinctAndLegacyOfferOnlyUnchanged' passed (0.1 seconds)
Test Case 'CapturePullInRequirementOutcomesTests.testFoldRetainsStagedDescendantsAndMetUnfolds' started at 2026-11-29 14:22:55.853
Test Case 'CapturePullInRequirementOutcomesTests.testFoldRetainsStagedDescendantsAndMetUnfolds' passed (0.001 seconds)
Test Case 'CapturePullInRequirementOutcomesTests.testHiddenDescendantPinStaysValidAndEscArmsOnlyForStructural' started at 2026-11-29 14:22:55.853
Test Case 'CapturePullInRequirementOutcomesTests.testHiddenDescendantPinStaysValidAndEscArmsOnlyForStructural' passed (0.0 seconds)
Test Case 'CapturePullInRequirementOutcomesTests.testMarkAllSkipsRequirementsAndSummaryExcludesFolded' started at 2026-11-29 14:22:55.854
Test Case 'CapturePullInRequirementOutcomesTests.testMarkAllSkipsRequirementsAndSummaryExcludesFolded' passed (0.1 seconds)
Test Case 'CapturePullInRequirementOutcomesTests.testOverlapRefusesInEitherOrderAndRetainsFirst' started at 2026-11-29 14:22:55.954
Test Case 'CapturePullInRequirementOutcomesTests.testOverlapRefusesInEitherOrderAndRetainsFirst' passed (0.0 seconds)
Test Case 'CapturePullInRequirementOutcomesTests.testRefreshPreservesSurvivorsAndRevalidatesBranches' started at 2026-11-29 14:22:55.955
Test Case 'CapturePullInRequirementOutcomesTests.testRefreshPreservesSurvivorsAndRevalidatesBranches' passed (0.0 seconds)
Test Case 'CapturePullInRequirementOutcomesTests.testRepeatingVerdictReturnsToMetAndAnotherReplaces' started at 2026-11-29 14:22:55.955
Test Case 'CapturePullInRequirementOutcomesTests.testRepeatingVerdictReturnsToMetAndAnotherReplaces' passed (0.0 seconds)
Test Case 'CapturePullInRequirementOutcomesTests.testShiftReturnDowngradesCarryPulledAndSelectsNoPullIns' started at 2026-11-29 14:22:55.955
Test Case 'CapturePullInRequirementOutcomesTests.testShiftReturnDowngradesCarryPulledAndSelectsNoPullIns' passed (0.0 seconds)
Test Suite 'CapturePullInRequirementOutcomesTests' passed at 2026-11-29 14:22:55.956
	 Executed 11 tests, with 0 failures (0 unexpected) in 0.204 (0.204) seconds
Test Suite 'CaptureRecordPreviewTests' started at 2026-11-29 14:22:55.956
Test Case 'CaptureRecordPreviewTests.testAlbumDestinationUsesOwnerTrail' started at 2026-11-29 14:22:55.956
Test Case 'CaptureRecordPreviewTests.testAlbumDestinationUsesOwnerTrail' passed (0.001 seconds)
Test Case 'CaptureRecordPreviewTests.testAlbumIndexChangeAddsNoCard' started at 2026-11-29 14:22:55.957
Test Case 'CaptureRecordPreviewTests.testAlbumIndexChangeAddsNoCard' passed (0.0 seconds)
Test Case 'CaptureRecordPreviewTests.testBlankSpacerRuleKeepsChangedEmptyText' started at 2026-11-29 14:22:55.957
Test Case 'CaptureRecordPreviewTests.testBlankSpacerRuleKeepsChangedEmptyText' passed (0.0 seconds)
Test Case 'CaptureRecordPreviewTests.testChangedLinesEmptyWhenEveryLineIsUnchanged' started at 2026-11-29 14:22:55.957
Test Case 'CaptureRecordPreviewTests.testChangedLinesEmptyWhenEveryLineIsUnchanged' passed (0.1 seconds)
Test Case 'CaptureRecordPreviewTests.testChangedLinesNilWhenOlderBobOmitsKey' started at 2026-11-29 14:22:56.058
Test Case 'CaptureRecordPreviewTests.testChangedLinesNilWhenOlderBobOmitsKey' passed (0.0 seconds)
Test Case 'CaptureRecordPreviewTests.testChangedPropertiesFilterDisplayDifferences' started at 2026-11-29 14:22:56.058
Test Case 'CaptureRecordPreviewTests.testChangedPropertiesFilterDisplayDifferences' passed (0.0 seconds)
Test Case 'CaptureRecordPreviewTests.testExplicitEmptyOptionalHasNoValueOrDisplay' started at 2026-11-29 14:22:56.058
Test Case 'CaptureRecordPreviewTests.testExplicitEmptyOptionalHasNoValueOrDisplay' passed (0.001 seconds)
Test Case 'CaptureRecordPreviewTests.testHeadlineWithoutAlbumKeepsPath' started at 2026-11-29 14:22:56.059
Test Case 'CaptureRecordPreviewTests.testHeadlineWithoutAlbumKeepsPath' passed (0.0 seconds)
Test Case 'CaptureRecordPreviewTests.testInvalidRefusalCarriesFieldCodeAndMessage' started at 2026-11-29 14:22:56.059
Test Case 'CaptureRecordPreviewTests.testInvalidRefusalCarriesFieldCodeAndMessage' passed (0.0 seconds)
Test Case 'CaptureRecordPreviewTests.testLegacyResponseWithoutRecordKeysStillDecodes' started at 2026-11-29 14:22:56.060
Test Case 'CaptureRecordPreviewTests.testLegacyResponseWithoutRecordKeysStillDecodes' passed (0.0 seconds)
Test Case 'CaptureRecordPreviewTests.testLiveUpdateChangedLinesRequiresReadyMatchingDraft' started at 2026-11-29 14:22:56.060
Test Case 'CaptureRecordPreviewTests.testLiveUpdateChangedLinesRequiresReadyMatchingDraft' passed (0.0 seconds)
Test Case 'CaptureRecordPreviewTests.testMalformedAdditivePayloadsCannotBreakLegacyResponse' started at 2026-11-29 14:22:56.060
Test Case 'CaptureRecordPreviewTests.testMalformedAdditivePayloadsCannotBreakLegacyResponse' passed (0.0 seconds)
Test Case 'CaptureRecordPreviewTests.testMalformedFileRowIsDroppedWhileSiblingsSurvive' started at 2026-11-29 14:22:56.061
Test Case 'CaptureRecordPreviewTests.testMalformedFileRowIsDroppedWhileSiblingsSurvive' passed (0.0 seconds)
Test Case 'CaptureRecordPreviewTests.testMissingRefusalDecodesWithoutCode' started at 2026-11-29 14:22:56.061
Test Case 'CaptureRecordPreviewTests.testMissingRefusalDecodesWithoutCode' passed (0.0 seconds)
Test Case 'CaptureRecordPreviewTests.testMixedBatchKeepsItemOrderAndOmitsTaskSummary' started at 2026-11-29 14:22:56.061
Test Case 'CaptureRecordPreviewTests.testMixedBatchKeepsItemOrderAndOmitsTaskSummary' passed (0.001 seconds)
Test Case 'CaptureRecordPreviewTests.testNoteCountText' started at 2026-11-29 14:22:56.062
Test Case 'CaptureRecordPreviewTests.testNoteCountText' passed (0.0 seconds)
Test Case 'CaptureRecordPreviewTests.testNotificationTitleAndBodyMirrorPanelCopy' started at 2026-11-29 14:22:56.062
Test Case 'CaptureRecordPreviewTests.testNotificationTitleAndBodyMirrorPanelCopy' passed (0.001 seconds)
Test Case 'CaptureRecordPreviewTests.testPairIndexedKeepsItemOrder' started at 2026-11-29 14:22:56.063
Test Case 'CaptureRecordPreviewTests.testPairIndexedKeepsItemOrder' passed (0.001 seconds)
Test Case 'CaptureRecordPreviewTests.testPodcastWithoutNotes' started at 2026-11-29 14:22:56.064
Test Case 'CaptureRecordPreviewTests.testPodcastWithoutNotes' passed (0.001 seconds)
Test Case 'CaptureRecordPreviewTests.testPreviewChangedLinesFallbackKeepsWhitespaceOnlyDiff' started at 2026-11-29 14:22:56.064
Test Case 'CaptureRecordPreviewTests.testPreviewChangedLinesFallbackKeepsWhitespaceOnlyDiff' passed (0.0 seconds)
Test Case 'CaptureRecordPreviewTests.testPreviewChangedLinesForUpdateFixtureSkipsBlank' started at 2026-11-29 14:22:56.064
Test Case 'CaptureRecordPreviewTests.testPreviewChangedLinesForUpdateFixtureSkipsBlank' passed (0.001 seconds)
Test Case 'CaptureRecordPreviewTests.testPreviewChangedLinesOlderBob' started at 2026-11-29 14:22:56.065
Test Case 'CaptureRecordPreviewTests.testPreviewChangedLinesOlderBob' passed (0.0 seconds)
Test Case 'CaptureRecordPreviewTests.testPreviewChangedLinesSkipsBlankSpacersKeepsHeading' started at 2026-11-29 14:22:56.065
Test Case 'CaptureRecordPreviewTests.testPreviewChangedLinesSkipsBlankSpacersKeepsHeading' passed (0.0 seconds)
Test Case 'CaptureRecordPreviewTests.testRefusalPresentationFromMissingFixture' started at 2026-11-29 14:22:56.066
Test Case 'CaptureRecordPreviewTests.testRefusalPresentationFromMissingFixture' passed (0.0 seconds)
Test Case 'CaptureRecordPreviewTests.testRefusalPresentationNilWithoutStructuredPayload' started at 2026-11-29 14:22:56.066
Test Case 'CaptureRecordPreviewTests.testRefusalPresentationNilWithoutStructuredPayload' passed (0.0 seconds)
Test Case 'CaptureRecordPreviewTests.testRefusalPresentationUsesParseLabels' started at 2026-11-29 14:22:56.066
Test Case 'CaptureRecordPreviewTests.testRefusalPresentationUsesParseLabels' passed (0.0 seconds)
Test Case 'CaptureRecordPreviewTests.testResolvedDisplayFallsBackToCanonicalValue' started at 2026-11-29 14:22:56.066
Test Case 'CaptureRecordPreviewTests.testResolvedDisplayFallsBackToCanonicalValue' passed (0.1 seconds)
Test Case 'CaptureRecordPreviewTests.testRestaurantCommitMatchesDryRun' started at 2026-11-29 14:22:56.167
Test Case 'CaptureRecordPreviewTests.testRestaurantCommitMatchesDryRun' passed (0.001 seconds)
Test Case 'CaptureRecordPreviewTests.testRestaurantDryRunDecodesNoteFileAndSummary' started at 2026-11-29 14:22:56.168
Test Case 'CaptureRecordPreviewTests.testRestaurantDryRunDecodesNoteFileAndSummary' passed (0.0 seconds)
Test Case 'CaptureRecordPreviewTests.testRestaurantHeadlineAndDetail' started at 2026-11-29 14:22:56.168
Test Case 'CaptureRecordPreviewTests.testRestaurantHeadlineAndDetail' passed (0.0 seconds)
Test Case 'CaptureRecordPreviewTests.testRestaurantMarkdownIsPreservedExactly' started at 2026-11-29 14:22:56.168
Test Case 'CaptureRecordPreviewTests.testRestaurantMarkdownIsPreservedExactly' passed (0.0 seconds)
Test Case 'CaptureRecordPreviewTests.testSamePathCreateAndUpdatePairSeparately' started at 2026-11-29 14:22:56.169
Test Case 'CaptureRecordPreviewTests.testSamePathCreateAndUpdatePairSeparately' passed (0.0 seconds)
Test Case 'CaptureRecordPreviewTests.testTwoRecordsPairInOrder' started at 2026-11-29 14:22:56.169
Test Case 'CaptureRecordPreviewTests.testTwoRecordsPairInOrder' passed (0.001 seconds)
Test Case 'CaptureRecordPreviewTests.testUnrelatedFailureHasNoRecordRefusal' started at 2026-11-29 14:22:56.170
Test Case 'CaptureRecordPreviewTests.testUnrelatedFailureHasNoRecordRefusal' passed (0.0 seconds)
Test Case 'CaptureRecordPreviewTests.testUpdateDryRunPairsAndExtractsChangedLines' started at 2026-11-29 14:22:56.170
Test Case 'CaptureRecordPreviewTests.testUpdateDryRunPairsAndExtractsChangedLines' passed (0.1 seconds)
Test Suite 'CaptureRecordPreviewTests' passed at 2026-11-29 14:22:56.270
	 Executed 35 tests, with 0 failures (0 unexpected) in 0.314 (0.314) seconds
Test Suite 'CaptureRecordRevisitsTests' started at 2026-11-29 14:22:56.270
Test Case 'CaptureRecordRevisitsTests.testAddToSplicesBobsExplicitRange' started at 2026-11-29 14:22:56.270
Test Case 'CaptureRecordRevisitsTests.testAddToSplicesBobsExplicitRange' passed (0.0 seconds)
Test Case 'CaptureRecordRevisitsTests.testPolicyKeepsRecordNoteMode' started at 2026-11-29 14:22:56.270
Test Case 'CaptureRecordRevisitsTests.testPolicyKeepsRecordNoteMode' passed (0.001 seconds)
Test Case 'CaptureRecordRevisitsTests.testRecordPresentationCopy' started at 2026-11-29 14:22:56.271
Test Case 'CaptureRecordRevisitsTests.testRecordPresentationCopy' passed (0.0 seconds)
Test Case 'CaptureRecordRevisitsTests.testRecordRelatedDecodesScopeStatusFieldsAndAddTo' started at 2026-11-29 14:22:56.271
Test Case 'CaptureRecordRevisitsTests.testRecordRelatedDecodesScopeStatusFieldsAndAddTo' passed (0.0 seconds)
Test Case 'CaptureRecordRevisitsTests.testRecordTargetFieldsDecodeAndRenderStatusPlusFields' started at 2026-11-29 14:22:56.272
Test Case 'CaptureRecordRevisitsTests.testRecordTargetFieldsDecodeAndRenderStatusPlusFields' passed (0.0 seconds)
Test Case 'CaptureRecordRevisitsTests.testRecordTargetWithoutFieldsKeepsStatusOnly' started at 2026-11-29 14:22:56.272
Test Case 'CaptureRecordRevisitsTests.testRecordTargetWithoutFieldsKeepsStatusOnly' passed (0.0 seconds)
Test Case 'CaptureRecordRevisitsTests.testUnchangedUpdateRowKeepsSingleValue' started at 2026-11-29 14:22:56.272
Test Case 'CaptureRecordRevisitsTests.testUnchangedUpdateRowKeepsSingleValue' passed (0.0 seconds)
Test Case 'CaptureRecordRevisitsTests.testUpdateFieldDecodesBeforeAndRowShowsChange' started at 2026-11-29 14:22:56.273
Test Case 'CaptureRecordRevisitsTests.testUpdateFieldDecodesBeforeAndRowShowsChange' passed (0.0 seconds)
Test Case 'CaptureRecordRevisitsTests.testUpdatePresentationNotesLabel' started at 2026-11-29 14:22:56.273
Test Case 'CaptureRecordRevisitsTests.testUpdatePresentationNotesLabel' passed (0.0 seconds)
Test Suite 'CaptureRecordRevisitsTests' passed at 2026-11-29 14:22:56.273
	 Executed 9 tests, with 0 failures (0 unexpected) in 0.003 (0.003) seconds
Test Suite 'CaptureRecordTests' started at 2026-11-29 14:22:56.273
Test Case 'CaptureRecordTests.testBareAlbumRefusalCarriesOneKeyRewrite' started at 2026-11-29 14:22:56.273
Test Case 'CaptureRecordTests.testBareAlbumRefusalCarriesOneKeyRewrite' passed (0.0 seconds)
Test Case 'CaptureRecordTests.testBareAlbumRefusalIgnoresOtherDiagnostics' started at 2026-11-29 14:22:56.273
Test Case 'CaptureRecordTests.testBareAlbumRefusalIgnoresOtherDiagnostics' passed (0.101 seconds)
Test Case 'CaptureRecordTests.testCaptureCompletePassesNamedFieldArgv' started at 2026-11-29 14:22:56.374
Test Case 'CaptureRecordTests.testCaptureCompletePassesNamedFieldArgv' passed (0.019 seconds)
Test Case 'CaptureRecordTests.testCaptureCompletePassesNextMissingArgv' started at 2026-11-29 14:22:56.393
Test Case 'CaptureRecordTests.testCaptureCompletePassesNextMissingArgv' passed (0.017 seconds)
Test Case 'CaptureRecordTests.testCaptureCompleteUnsupportedNextMissingMapsOldBob' started at 2026-11-29 14:22:56.410
Test Case 'CaptureRecordTests.testCaptureCompleteUnsupportedNextMissingMapsOldBob' passed (0.006 seconds)
Test Case 'CaptureRecordTests.testCaptureCompleteUnsupportedRecordFieldMapsOldBob' started at 2026-11-29 14:22:56.416
Test Case 'CaptureRecordTests.testCaptureCompleteUnsupportedRecordFieldMapsOldBob' passed (0.005 seconds)
Test Case 'CaptureRecordTests.testCategoryManyHasAtLeastSevenValues' started at 2026-11-29 14:22:56.421
Test Case 'CaptureRecordTests.testCategoryManyHasAtLeastSevenValues' passed (0.0 seconds)
Test Case 'CaptureRecordTests.testCompletionFieldRowsCarryFlags' started at 2026-11-29 14:22:56.422
Test Case 'CaptureRecordTests.testCompletionFieldRowsCarryFlags' passed (0.0 seconds)
Test Case 'CaptureRecordTests.testCompletionNamedFieldDecodesMetaAndEdit' started at 2026-11-29 14:22:56.422
Test Case 'CaptureRecordTests.testCompletionNamedFieldDecodesMetaAndEdit' passed (0.0 seconds)
Test Case 'CaptureRecordTests.testCompletionOldBobDecodesWithoutRecord' started at 2026-11-29 14:22:56.422
Test Case 'CaptureRecordTests.testCompletionOldBobDecodesWithoutRecord' passed (0.0 seconds)
Test Case 'CaptureRecordTests.testCompletionRouteRecordRow' started at 2026-11-29 14:22:56.422
Test Case 'CaptureRecordTests.testCompletionRouteRecordRow' passed (0.0 seconds)
Test Case 'CaptureRecordTests.testCompletionSectionCreateRow' started at 2026-11-29 14:22:56.423
Test Case 'CaptureRecordTests.testCompletionSectionCreateRow' passed (0.0 seconds)
Test Case 'CaptureRecordTests.testCompletionSurfaceAgreesWithRenderedContexts' started at 2026-11-29 14:22:56.423
Test Case 'CaptureRecordTests.testCompletionSurfaceAgreesWithRenderedContexts' passed (0.001 seconds)
Test Case 'CaptureRecordTests.testCompletionValueCaretRows' started at 2026-11-29 14:22:56.424
Test Case 'CaptureRecordTests.testCompletionValueCaretRows' passed (0.0 seconds)
Test Case 'CaptureRecordTests.testCurrentValueNamedEditKeepsTheTypedSpelling' started at 2026-11-29 14:22:56.424
Test Case 'CaptureRecordTests.testCurrentValueNamedEditKeepsTheTypedSpelling' passed (0.0 seconds)
Test Case 'CaptureRecordTests.testEditorListsOwnTheSlotWithoutARecordCompletionSnapshot' started at 2026-11-29 14:22:56.424
Test Case 'CaptureRecordTests.testEditorListsOwnTheSlotWithoutARecordCompletionSnapshot' passed (0.001 seconds)
Test Case 'CaptureRecordTests.testFieldMatchingFallsBackToRangeWhenSpanKeyIsAbsent' started at 2026-11-29 14:22:56.425
Test Case 'CaptureRecordTests.testFieldMatchingFallsBackToRangeWhenSpanKeyIsAbsent' passed (0.001 seconds)
Test Case 'CaptureRecordTests.testFocusDoesNotCarryAcrossItemsOfTheSameRecordType' started at 2026-11-29 14:22:56.426
Test Case 'CaptureRecordTests.testFocusDoesNotCarryAcrossItemsOfTheSameRecordType' passed (0.0 seconds)
Test Case 'CaptureRecordTests.testFocusFieldRemovalClearsKey' started at 2026-11-29 14:22:56.426
Test Case 'CaptureRecordTests.testFocusFieldRemovalClearsKey' passed (0.0 seconds)
Test Case 'CaptureRecordTests.testFocusRejectsStaleSequence' started at 2026-11-29 14:22:56.427
Test Case 'CaptureRecordTests.testFocusRejectsStaleSequence' passed (0.0 seconds)
Test Case 'CaptureRecordTests.testFocusStableAcrossRefresh' started at 2026-11-29 14:22:56.427
Test Case 'CaptureRecordTests.testFocusStableAcrossRefresh' passed (0.0 seconds)
Test Case 'CaptureRecordTests.testFooterMessageTreatsReadyAsOrdinaryHint' started at 2026-11-29 14:22:56.428
Test Case 'CaptureRecordTests.testFooterMessageTreatsReadyAsOrdinaryHint' passed (0.0 seconds)
Test Case 'CaptureRecordTests.testGeneratedRecordParseFixturesHaveDisjointSpans' started at 2026-11-29 14:22:56.428
Test Case 'CaptureRecordTests.testGeneratedRecordParseFixturesHaveDisjointSpans' passed (0.014 seconds)
Test Case 'CaptureRecordTests.testMixedIncompleteFixtureKeepsEachRecordScopedToItsItem' started at 2026-11-29 14:22:56.442
Test Case 'CaptureRecordTests.testMixedIncompleteFixtureKeepsEachRecordScopedToItsItem' passed (0.101 seconds)
Test Case 'CaptureRecordTests.testParseCompleteHasNoMissing' started at 2026-11-29 14:22:56.543
Test Case 'CaptureRecordTests.testParseCompleteHasNoMissing' passed (0.001 seconds)
Test Case 'CaptureRecordTests.testParseExplicitStem' started at 2026-11-29 14:22:56.543
Test Case 'CaptureRecordTests.testParseExplicitStem' passed (0.0 seconds)
Test Case 'CaptureRecordTests.testParseIncompleteDecodesRecord' started at 2026-11-29 14:22:56.543
Test Case 'CaptureRecordTests.testParseIncompleteDecodesRecord' passed (0.0 seconds)
Test Case 'CaptureRecordTests.testParseInvalidMarksField' started at 2026-11-29 14:22:56.544
Test Case 'CaptureRecordTests.testParseInvalidMarksField' passed (0.0 seconds)
Test Case 'CaptureRecordTests.testParseMixedItems' started at 2026-11-29 14:22:56.544
Test Case 'CaptureRecordTests.testParseMixedItems' passed (0.001 seconds)
Test Case 'CaptureRecordTests.testParseOldBobDecodesWithoutRecord' started at 2026-11-29 14:22:56.545
Test Case 'CaptureRecordTests.testParseOldBobDecodesWithoutRecord' passed (0.0 seconds)
Test Case 'CaptureRecordTests.testParseOptionalEmptyIsNone' started at 2026-11-29 14:22:56.545
Test Case 'CaptureRecordTests.testParseOptionalEmptyIsNone' passed (0.0 seconds)
Test Case 'CaptureRecordTests.testParseRecordCarriesAlbumIdentity' started at 2026-11-29 14:22:56.545
Test Case 'CaptureRecordTests.testParseRecordCarriesAlbumIdentity' passed (0.0 seconds)
Test Case 'CaptureRecordTests.testParseUnicodePreservesOffsets' started at 2026-11-29 14:22:56.546
Test Case 'CaptureRecordTests.testParseUnicodePreservesOffsets' passed (0.0 seconds)
Test Case 'CaptureRecordTests.testPresentationActiveOptionalExpandsRowsInSchemaOrder' started at 2026-11-29 14:22:56.546
Test Case 'CaptureRecordTests.testPresentationActiveOptionalExpandsRowsInSchemaOrder' passed (0.0 seconds)
Test Case 'CaptureRecordTests.testPresentationEmptyOptionalCaretExpandsMore' started at 2026-11-29 14:22:56.546
Test Case 'CaptureRecordTests.testPresentationEmptyOptionalCaretExpandsMore' passed (0.0 seconds)
Test Case 'CaptureRecordTests.testPresentationFirstMiddleLastIntents' started at 2026-11-29 14:22:56.547
Test Case 'CaptureRecordTests.testPresentationFirstMiddleLastIntents' passed (0.004 seconds)
Test Case 'CaptureRecordTests.testPresentationHeaderPathNotesAndFooterComeFromBob' started at 2026-11-29 14:22:56.551
Test Case 'CaptureRecordTests.testPresentationHeaderPathNotesAndFooterComeFromBob' passed (0.001 seconds)
Test Case 'CaptureRecordTests.testPresentationLeavingEmptyOptionalCaretFoldsMore' started at 2026-11-29 14:22:56.552
Test Case 'CaptureRecordTests.testPresentationLeavingEmptyOptionalCaretFoldsMore' passed (0.0 seconds)
Test Case 'CaptureRecordTests.testPresentationTabAndReturnIntents' started at 2026-11-29 14:22:56.552
Test Case 'CaptureRecordTests.testPresentationTabAndReturnIntents' passed (0.0 seconds)
Test Case 'CaptureRecordTests.testPresentationVisibleAndMore' started at 2026-11-29 14:22:56.552
Test Case 'CaptureRecordTests.testPresentationVisibleAndMore' passed (0.0 seconds)
Test Case 'CaptureRecordTests.testRecordAssistMapsCreateRouteWithoutNextMissingToTarget' started at 2026-11-29 14:22:56.553
Test Case 'CaptureRecordTests.testRecordAssistMapsCreateRouteWithoutNextMissingToTarget' passed (0.04 seconds)
Test Case 'CaptureRecordTests.testRecordMalformedOptionalMetadataDegrades' started at 2026-11-29 14:22:56.593
Test Case 'CaptureRecordTests.testRecordMalformedOptionalMetadataDegrades' passed (0.0 seconds)
Test Case 'CaptureRecordTests.testRecordMatchingUsesTheOwningItemNeverTheFirstRecordGlobally' started at 2026-11-29 14:22:56.593
Test Case 'CaptureRecordTests.testRecordMatchingUsesTheOwningItemNeverTheFirstRecordGlobally' passed (0.001 seconds)
Test Case 'CaptureRecordTests.testRecordUnknownStateAndKindStayNeutral' started at 2026-11-29 14:22:56.594
Test Case 'CaptureRecordTests.testRecordUnknownStateAndKindStayNeutral' passed (0.0 seconds)
Test Case 'CaptureRecordTests.testRecordValuePreservesScalars' started at 2026-11-29 14:22:56.594
Test Case 'CaptureRecordTests.testRecordValuePreservesScalars' passed (0.0 seconds)
Test Case 'CaptureRecordTests.testRouteAdornmentsUseOwningItemEmojiAndSkipMissingMetadata' started at 2026-11-29 14:22:56.594
Test Case 'CaptureRecordTests.testRouteAdornmentsUseOwningItemEmojiAndSkipMissingMetadata' passed (0.001 seconds)
Test Case 'CaptureRecordTests.testRouteCachePreservesRecordRow' started at 2026-11-29 14:22:56.595
Test Case 'CaptureRecordTests.testRouteCachePreservesRecordRow' passed (0.0 seconds)
Test Case 'CaptureRecordTests.testRowAccessibilityLabelAndStateSymbols' started at 2026-11-29 14:22:56.596
Test Case 'CaptureRecordTests.testRowAccessibilityLabelAndStateSymbols' passed (0.0 seconds)
Test Case 'CaptureRecordTests.testTargetsDecodeRecordMetadata' started at 2026-11-29 14:22:56.596
Test Case 'CaptureRecordTests.testTargetsDecodeRecordMetadata' passed (0.0 seconds)
Test Case 'CaptureRecordTests.testTargetsOldBobDecodesWithoutRecord' started at 2026-11-29 14:22:56.596
Test Case 'CaptureRecordTests.testTargetsOldBobDecodesWithoutRecord' passed (0.0 seconds)
Test Case 'CaptureRecordTests.testValueModePrefersDisplayOverChoiceCapsules' started at 2026-11-29 14:22:56.596
Test Case 'CaptureRecordTests.testValueModePrefersDisplayOverChoiceCapsules' passed (0.001 seconds)
Test Case 'CaptureRecordTests.testWrappingOriginRejectsMidCharacterAndWrapsLines' started at 2026-11-29 14:22:56.597
Test Case 'CaptureRecordTests.testWrappingOriginRejectsMidCharacterAndWrapsLines' passed (0.0 seconds)
Test Suite 'CaptureRecordTests' passed at 2026-11-29 14:22:56.597
	 Executed 52 tests, with 0 failures (0 unexpected) in 0.324 (0.324) seconds
Test Suite 'CaptureRefFileUnderTests' started at 2026-11-29 14:22:56.597
Test Case 'CaptureRefFileUnderTests.testAliasMatchesRankAfterPrefixRouteMatches' started at 2026-11-29 14:22:56.597
Test Case 'CaptureRefFileUnderTests.testAliasMatchesRankAfterPrefixRouteMatches' passed (0.0 seconds)
Test Case 'CaptureRefFileUnderTests.testAliasOwnerResolvesAnExactAlias' started at 2026-11-29 14:22:56.598
Test Case 'CaptureRefFileUnderTests.testAliasOwnerResolvesAnExactAlias' passed (0.0 seconds)
Test Case 'CaptureRefFileUnderTests.testAliasQueryFindsTheCanonicalTarget' started at 2026-11-29 14:22:56.598
Test Case 'CaptureRefFileUnderTests.testAliasQueryFindsTheCanonicalTarget' passed (0.0 seconds)
Test Case 'CaptureRefFileUnderTests.testAutoOpensForABareURLThatWillQueueUnderTheDefault' started at 2026-11-29 14:22:56.598
Test Case 'CaptureRefFileUnderTests.testAutoOpensForABareURLThatWillQueueUnderTheDefault' passed (0.0 seconds)
Test Case 'CaptureRefFileUnderTests.testAutoOpensForLegacyAndUnknownVerdicts' started at 2026-11-29 14:22:56.598
Test Case 'CaptureRefFileUnderTests.testAutoOpensForLegacyAndUnknownVerdicts' passed (0.0 seconds)
Test Case 'CaptureRefFileUnderTests.testDisplayNameShowsTheAlias' started at 2026-11-29 14:22:56.598
Test Case 'CaptureRefFileUnderTests.testDisplayNameShowsTheAlias' passed (0.0 seconds)
Test Case 'CaptureRefFileUnderTests.testEmptyQueryKeepsInputOrder' started at 2026-11-29 14:22:56.598
Test Case 'CaptureRefFileUnderTests.testEmptyQueryKeepsInputOrder' passed (0.0 seconds)
Test Case 'CaptureRefFileUnderTests.testFileUnderAllowsOnlyInboxAreasAndProjects' started at 2026-11-29 14:22:56.598
Test Case 'CaptureRefFileUnderTests.testFileUnderAllowsOnlyInboxAreasAndProjects' passed (0.0 seconds)
Test Case 'CaptureRefFileUnderTests.testInsertionAppendsTheCanonicalRoute' started at 2026-11-29 14:22:56.599
Test Case 'CaptureRefFileUnderTests.testInsertionAppendsTheCanonicalRoute' passed (0.0 seconds)
Test Case 'CaptureRefFileUnderTests.testLastUsedParentComesFirstThenMacInbox' started at 2026-11-29 14:22:56.599
Test Case 'CaptureRefFileUnderTests.testLastUsedParentComesFirstThenMacInbox' passed (0.0 seconds)
Test Case 'CaptureRefFileUnderTests.testMacInboxLeadsWithoutALastUsedParent' started at 2026-11-29 14:22:56.599
Test Case 'CaptureRefFileUnderTests.testMacInboxLeadsWithoutALastUsedParent' passed (0.0 seconds)
Test Case 'CaptureRefFileUnderTests.testMatchingIsCaseInsensitive' started at 2026-11-29 14:22:56.599
Test Case 'CaptureRefFileUnderTests.testMatchingIsCaseInsensitive' passed (0.0 seconds)
Test Case 'CaptureRefFileUnderTests.testMistypedRefParentDegradesToNil' started at 2026-11-29 14:22:56.599
Test Case 'CaptureRefFileUnderTests.testMistypedRefParentDegradesToNil' passed (0.0 seconds)
Test Case 'CaptureRefFileUnderTests.testNeverOpensForLibraryHits' started at 2026-11-29 14:22:56.599
Test Case 'CaptureRefFileUnderTests.testNeverOpensForLibraryHits' passed (0.0 seconds)
Test Case 'CaptureRefFileUnderTests.testNeverOpensForNonRefModesBatchesOrADismissedURL' started at 2026-11-29 14:22:56.600
Test Case 'CaptureRefFileUnderTests.testNeverOpensForNonRefModesBatchesOrADismissedURL' passed (0.0 seconds)
Test Case 'CaptureRefFileUnderTests.testNeverOpensWithoutADefaultParent' started at 2026-11-29 14:22:56.600
Test Case 'CaptureRefFileUnderTests.testNeverOpensWithoutADefaultParent' passed (0.0 seconds)
Test Case 'CaptureRefFileUnderTests.testRankedTargetsPreservesInputOrderInsideBuckets' started at 2026-11-29 14:22:56.600
Test Case 'CaptureRefFileUnderTests.testRankedTargetsPreservesInputOrderInsideBuckets' passed (0.0 seconds)
Test Case 'CaptureRefFileUnderTests.testSuppliedRankingRetainsRecordsForTypedRoutes' started at 2026-11-29 14:22:56.600
Test Case 'CaptureRefFileUnderTests.testSuppliedRankingRetainsRecordsForTypedRoutes' passed (0.0 seconds)
Test Case 'CaptureRefFileUnderTests.testTargetsWithAliasesDecode' started at 2026-11-29 14:22:56.600
Test Case 'CaptureRefFileUnderTests.testTargetsWithAliasesDecode' passed (0.0 seconds)
Test Case 'CaptureRefFileUnderTests.testTargetsWithoutAliasesDecodeAsEmpty' started at 2026-11-29 14:22:56.600
Test Case 'CaptureRefFileUnderTests.testTargetsWithoutAliasesDecodeAsEmpty' passed (0.0 seconds)
Test Case 'CaptureRefFileUnderTests.testUnknownLastUsedParentFallsBackToMacInbox' started at 2026-11-29 14:22:56.600
Test Case 'CaptureRefFileUnderTests.testUnknownLastUsedParentFallsBackToMacInbox' passed (0.0 seconds)
Test Suite 'CaptureRefFileUnderTests' passed at 2026-11-29 14:22:56.601
	 Executed 21 tests, with 0 failures (0 unexpected) in 0.003 (0.003) seconds
Test Suite 'CaptureRefPresentationTests' started at 2026-11-29 14:22:56.601
Test Case 'CaptureRefPresentationTests.testAbsentRefObjectDecodesAsNil' started at 2026-11-29 14:22:56.601
Test Case 'CaptureRefPresentationTests.testAbsentRefObjectDecodesAsNil' passed (0.0 seconds)
Test Case 'CaptureRefPresentationTests.testCaptureParseListenDirectiveFixtureKeepsSemanticFlagAndSpan' started at 2026-11-29 14:22:56.601
Test Case 'CaptureRefPresentationTests.testCaptureParseListenDirectiveFixtureKeepsSemanticFlagAndSpan' passed (0.0 seconds)
Test Case 'CaptureRefPresentationTests.testCaptureParseRefAliasFixtureKeepsTheLexicalToken' started at 2026-11-29 14:22:56.601
Test Case 'CaptureRefPresentationTests.testCaptureParseRefAliasFixtureKeepsTheLexicalToken' passed (0.0 seconds)
Test Case 'CaptureRefPresentationTests.testCaptureParseRefExplicitFixtureKeepsTheRouteToken' started at 2026-11-29 14:22:56.601
Test Case 'CaptureRefPresentationTests.testCaptureParseRefExplicitFixtureKeepsTheRouteToken' passed (0.1 seconds)
Test Case 'CaptureRefPresentationTests.testCaptureParseRefFixtureReportsRefModeAndSpan' started at 2026-11-29 14:22:56.702
Test Case 'CaptureRefPresentationTests.testCaptureParseRefFixtureReportsRefModeAndSpan' passed (0.0 seconds)
Test Case 'CaptureRefPresentationTests.testClippingPresentation' started at 2026-11-29 14:22:56.702
Test Case 'CaptureRefPresentationTests.testClippingPresentation' passed (0.1 seconds)
Test Case 'CaptureRefPresentationTests.testDuplicateBatchFixtureMarksTheRepeat' started at 2026-11-29 14:22:56.803
Test Case 'CaptureRefPresentationTests.testDuplicateBatchFixtureMarksTheRepeat' passed (0.001 seconds)
Test Case 'CaptureRefPresentationTests.testDuplicatePresentation' started at 2026-11-29 14:22:56.804
Test Case 'CaptureRefPresentationTests.testDuplicatePresentation' passed (0.0 seconds)
Test Case 'CaptureRefPresentationTests.testInIntakeFixtureRendersTheIntakeCard' started at 2026-11-29 14:22:56.804
Test Case 'CaptureRefPresentationTests.testInIntakeFixtureRendersTheIntakeCard' passed (0.001 seconds)
Test Case 'CaptureRefPresentationTests.testInIntakePresentation' started at 2026-11-29 14:22:56.805
Test Case 'CaptureRefPresentationTests.testInIntakePresentation' passed (0.0 seconds)
Test Case 'CaptureRefPresentationTests.testInLibraryFixtureRendersTheLibraryCard' started at 2026-11-29 14:22:56.805
Test Case 'CaptureRefPresentationTests.testInLibraryFixtureRendersTheLibraryCard' passed (0.0 seconds)
Test Case 'CaptureRefPresentationTests.testInLibraryPresentation' started at 2026-11-29 14:22:56.805
Test Case 'CaptureRefPresentationTests.testInLibraryPresentation' passed (0.0 seconds)
Test Case 'CaptureRefPresentationTests.testInitReturnsNilForNonRefKind' started at 2026-11-29 14:22:56.806
Test Case 'CaptureRefPresentationTests.testInitReturnsNilForNonRefKind' passed (0.0 seconds)
Test Case 'CaptureRefPresentationTests.testInitReturnsNilWhenRefObjectIsMissing' started at 2026-11-29 14:22:56.806
Test Case 'CaptureRefPresentationTests.testInitReturnsNilWhenRefObjectIsMissing' passed (0.0 seconds)
Test Case 'CaptureRefPresentationTests.testLegacyFixtureQueuesAFreshCopy' started at 2026-11-29 14:22:56.806
Test Case 'CaptureRefPresentationTests.testLegacyFixtureQueuesAFreshCopy' passed (0.0 seconds)
Test Case 'CaptureRefPresentationTests.testLegacyPresentation' started at 2026-11-29 14:22:56.806
Test Case 'CaptureRefPresentationTests.testLegacyPresentation' passed (0.0 seconds)
Test Case 'CaptureRefPresentationTests.testMalformedRefObjectDegradesToDefaults' started at 2026-11-29 14:22:56.807
Test Case 'CaptureRefPresentationTests.testMalformedRefObjectDegradesToDefaults' passed (0.0 seconds)
Test Case 'CaptureRefPresentationTests.testMistypedRefFieldDecodesAsNil' started at 2026-11-29 14:22:56.807
Test Case 'CaptureRefPresentationTests.testMistypedRefFieldDecodesAsNil' passed (0.0 seconds)
Test Case 'CaptureRefPresentationTests.testMixedBatchFixtureKeepsEachItemsOwnCard' started at 2026-11-29 14:22:56.807
Test Case 'CaptureRefPresentationTests.testMixedBatchFixtureKeepsEachItemsOwnCard' passed (0.001 seconds)
Test Case 'CaptureRefPresentationTests.testOlderParseWithoutRefParentDecodesAsNil' started at 2026-11-29 14:22:56.808
Test Case 'CaptureRefPresentationTests.testOlderParseWithoutRefParentDecodesAsNil' passed (0.0 seconds)
Test Case 'CaptureRefPresentationTests.testOnlyLinkCategoryIsUnderlined' started at 2026-11-29 14:22:56.808
Test Case 'CaptureRefPresentationTests.testOnlyLinkCategoryIsUnderlined' passed (0.0 seconds)
Test Case 'CaptureRefPresentationTests.testQueuedAliasFixtureResolvesToTheCanonicalRoute' started at 2026-11-29 14:22:56.808
Test Case 'CaptureRefPresentationTests.testQueuedAliasFixtureResolvesToTheCanonicalRoute' passed (0.1 seconds)
Test Case 'CaptureRefPresentationTests.testQueuedDryRunPresentation' started at 2026-11-29 14:22:56.908
Test Case 'CaptureRefPresentationTests.testQueuedDryRunPresentation' passed (0.0 seconds)
Test Case 'CaptureRefPresentationTests.testQueuedExplicitFixtureNamesTheChosenParent' started at 2026-11-29 14:22:56.909
Test Case 'CaptureRefPresentationTests.testQueuedExplicitFixtureNamesTheChosenParent' passed (0.0 seconds)
Test Case 'CaptureRefPresentationTests.testQueuedFixtureRendersTheQueuedCard' started at 2026-11-29 14:22:56.909
Test Case 'CaptureRefPresentationTests.testQueuedFixtureRendersTheQueuedCard' passed (0.0 seconds)
Test Case 'CaptureRefPresentationTests.testQueuedListenFixtureShowsRequestedAudioWithoutPromisingAvailability' started at 2026-11-29 14:22:56.909
Test Case 'CaptureRefPresentationTests.testQueuedListenFixtureShowsRequestedAudioWithoutPromisingAvailability' passed (0.0 seconds)
Test Case 'CaptureRefPresentationTests.testQueuedRealRunPresentation' started at 2026-11-29 14:22:56.910
Test Case 'CaptureRefPresentationTests.testQueuedRealRunPresentation' passed (0.001 seconds)
Test Case 'CaptureRefPresentationTests.testRefURLSpanMapsToLinkCategory' started at 2026-11-29 14:22:56.911
Test Case 'CaptureRefPresentationTests.testRefURLSpanMapsToLinkCategory' passed (0.0 seconds)
Test Case 'CaptureRefPresentationTests.testURLListFixtureQueuesOneItemPerLine' started at 2026-11-29 14:22:56.911
Test Case 'CaptureRefPresentationTests.testURLListFixtureQueuesOneItemPerLine' passed (0.001 seconds)
Test Case 'CaptureRefPresentationTests.testUnchangedListenFixtureShowsBobsAttachAudioHint' started at 2026-11-29 14:22:56.911
Test Case 'CaptureRefPresentationTests.testUnchangedListenFixtureShowsBobsAttachAudioHint' passed (0.0 seconds)
Test Case 'CaptureRefPresentationTests.testUnknownVerdictPresentation' started at 2026-11-29 14:22:56.912
Test Case 'CaptureRefPresentationTests.testUnknownVerdictPresentation' passed (0.0 seconds)
Test Suite 'CaptureRefPresentationTests' passed at 2026-11-29 14:22:56.912
	 Executed 31 tests, with 0 failures (0 unexpected) in 0.311 (0.311) seconds
Test Suite 'CaptureRelatedModelsTests' started at 2026-11-29 14:22:56.912
Test Case 'CaptureRelatedModelsTests.testLinkedAndClosedRowsDecodeWithNullableFields' started at 2026-11-29 14:22:56.912
Test Case 'CaptureRelatedModelsTests.testLinkedAndClosedRowsDecodeWithNullableFields' passed (0.001 seconds)
Test Case 'CaptureRelatedModelsTests.testRepresentativeBobContractDecodesAnchorsActionsAndReplacements' started at 2026-11-29 14:22:56.913
Test Case 'CaptureRelatedModelsTests.testRepresentativeBobContractDecodesAnchorsActionsAndReplacements' passed (0.001 seconds)
Test Case 'CaptureRelatedModelsTests.testUnknownBandsActionsAndAdditiveFieldsDecodeWithoutLosingValues' started at 2026-11-29 14:22:56.913
Test Case 'CaptureRelatedModelsTests.testUnknownBandsActionsAndAdditiveFieldsDecodeWithoutLosingValues' passed (0.0 seconds)
Test Suite 'CaptureRelatedModelsTests' passed at 2026-11-29 14:22:56.914
	 Executed 3 tests, with 0 failures (0 unexpected) in 0.001 (0.001) seconds
Test Suite 'CaptureRelationCancelTests' started at 2026-11-29 14:22:56.914
Test Case 'CaptureRelationCancelTests.testAlreadyClosedAndHintDecode' started at 2026-11-29 14:22:56.914
Test Case 'CaptureRelationCancelTests.testAlreadyClosedAndHintDecode' passed (0.001 seconds)
Test Case 'CaptureRelationCancelTests.testCaptureCancelRowsAndWarningRestyle' started at 2026-11-29 14:22:56.914
Test Case 'CaptureRelationCancelTests.testCaptureCancelRowsAndWarningRestyle' passed (0.002 seconds)
Test Case 'CaptureRelationCancelTests.testCompletionCancelFieldsDecode' started at 2026-11-29 14:22:56.916
Test Case 'CaptureRelationCancelTests.testCompletionCancelFieldsDecode' passed (0.0 seconds)
Test Case 'CaptureRelationCancelTests.testHideWarningStaysAmberBesideCancelRows' started at 2026-11-29 14:22:56.916
Test Case 'CaptureRelationCancelTests.testHideWarningStaysAmberBesideCancelRows' passed (0.0 seconds)
Test Case 'CaptureRelationCancelTests.testOldBobOmitsCancelFields' started at 2026-11-29 14:22:56.917
Test Case 'CaptureRelationCancelTests.testOldBobOmitsCancelFields' passed (0.001 seconds)
Test Case 'CaptureRelationCancelTests.testParseSpanCancelTint' started at 2026-11-29 14:22:56.917
Test Case 'CaptureRelationCancelTests.testParseSpanCancelTint' passed (0.0 seconds)
Test Case 'CaptureRelationCancelTests.testRealBobFixturesDecode' started at 2026-11-29 14:22:56.918
Test Case 'CaptureRelationCancelTests.testRealBobFixturesDecode' passed (0.004 seconds)
Test Case 'CaptureRelationCancelTests.testRelationLabelRowCapsuleBadge' started at 2026-11-29 14:22:56.921
Test Case 'CaptureRelationCancelTests.testRelationLabelRowCapsuleBadge' passed (0.0 seconds)
Test Case 'CaptureRelationCancelTests.testSlotAndDimmedSourcePerVerdict' started at 2026-11-29 14:22:56.921
Test Case 'CaptureRelationCancelTests.testSlotAndDimmedSourcePerVerdict' passed (0.0 seconds)
Test Case 'CaptureRelationCancelTests.testSubmitHintCountsCancels' started at 2026-11-29 14:22:56.922
Test Case 'CaptureRelationCancelTests.testSubmitHintCountsCancels' passed (0.0 seconds)
Test Suite 'CaptureRelationCancelTests' passed at 2026-11-29 14:22:56.922
	 Executed 10 tests, with 0 failures (0 unexpected) in 0.008 (0.008) seconds
Test Suite 'CaptureRelationCompleteTests' started at 2026-11-29 14:22:56.922
Test Case 'CaptureRelationCompleteTests.testAlreadyClosedAndHintDecode' started at 2026-11-29 14:22:56.922
Test Case 'CaptureRelationCompleteTests.testAlreadyClosedAndHintDecode' passed (0.001 seconds)
Test Case 'CaptureRelationCompleteTests.testCaptureCompleteRowsAndWarningRestyle' started at 2026-11-29 14:22:56.923
Test Case 'CaptureRelationCompleteTests.testCaptureCompleteRowsAndWarningRestyle' passed (0.001 seconds)
Test Case 'CaptureRelationCompleteTests.testCommitRowsUseCompletedTense' started at 2026-11-29 14:22:56.924
Test Case 'CaptureRelationCompleteTests.testCommitRowsUseCompletedTense' passed (0.001 seconds)
Test Case 'CaptureRelationCompleteTests.testCompletesAndCancelsStayExclusive' started at 2026-11-29 14:22:56.924
Test Case 'CaptureRelationCompleteTests.testCompletesAndCancelsStayExclusive' passed (0.0 seconds)
Test Case 'CaptureRelationCompleteTests.testCompletionCompleteFieldsDecode' started at 2026-11-29 14:22:56.925
Test Case 'CaptureRelationCompleteTests.testCompletionCompleteFieldsDecode' passed (0.0 seconds)
Test Case 'CaptureRelationCompleteTests.testOldBobOmitsCompleteFields' started at 2026-11-29 14:22:56.925
Test Case 'CaptureRelationCompleteTests.testOldBobOmitsCompleteFields' passed (0.0 seconds)
Test Case 'CaptureRelationCompleteTests.testParseSpanCompleteTint' started at 2026-11-29 14:22:56.925
Test Case 'CaptureRelationCompleteTests.testParseSpanCompleteTint' passed (0.0 seconds)
Test Case 'CaptureRelationCompleteTests.testRealBobFixturesDecode' started at 2026-11-29 14:22:56.926
Test Case 'CaptureRelationCompleteTests.testRealBobFixturesDecode' passed (0.103 seconds)
Test Case 'CaptureRelationCompleteTests.testRelationLabelRowCompletesCapsuleBadge' started at 2026-11-29 14:22:57.028
Test Case 'CaptureRelationCompleteTests.testRelationLabelRowCompletesCapsuleBadge' passed (0.0 seconds)
Test Case 'CaptureRelationCompleteTests.testSlotAndDimmedSourcePerVerdict' started at 2026-11-29 14:22:57.028
Test Case 'CaptureRelationCompleteTests.testSlotAndDimmedSourcePerVerdict' passed (0.0 seconds)
Test Case 'CaptureRelationCompleteTests.testSubmitHintCountsCompletesAndMixed' started at 2026-11-29 14:22:57.029
Test Case 'CaptureRelationCompleteTests.testSubmitHintCountsCompletesAndMixed' passed (0.1 seconds)
Test Suite 'CaptureRelationCompleteTests' passed at 2026-11-29 14:22:57.129
	 Executed 11 tests, with 0 failures (0 unexpected) in 0.207 (0.207) seconds
Test Suite 'CaptureRelationHeldPresentationTests' started at 2026-11-29 14:22:57.129
Test Case 'CaptureRelationHeldPresentationTests.testAlreadyPlannedIsSuppressed' started at 2026-11-29 14:22:57.129
Test Case 'CaptureRelationHeldPresentationTests.testAlreadyPlannedIsSuppressed' passed (0.001 seconds)
Test Case 'CaptureRelationHeldPresentationTests.testBlockedWireDecodesFromActualJson' started at 2026-11-29 14:22:57.130
Test Case 'CaptureRelationHeldPresentationTests.testBlockedWireDecodesFromActualJson' passed (0.001 seconds)
Test Case 'CaptureRelationHeldPresentationTests.testBlockedWirePrecedenceScheduledThenProjectThenCount' started at 2026-11-29 14:22:57.130
Test Case 'CaptureRelationHeldPresentationTests.testBlockedWirePrecedenceScheduledThenProjectThenCount' passed (0.0 seconds)
Test Case 'CaptureRelationHeldPresentationTests.testEmptyWaitsForCarriesNoNotice' started at 2026-11-29 14:22:57.130
Test Case 'CaptureRelationHeldPresentationTests.testEmptyWaitsForCarriesNoNotice' passed (0.0 seconds)
Test Case 'CaptureRelationHeldPresentationTests.testHeldNoticesCoverEveryReportedReason' started at 2026-11-29 14:22:57.131
Test Case 'CaptureRelationHeldPresentationTests.testHeldNoticesCoverEveryReportedReason' passed (0.0 seconds)
Test Case 'CaptureRelationHeldPresentationTests.testShouldPresentHeldOnlyWithoutPicker' started at 2026-11-29 14:22:57.131
Test Case 'CaptureRelationHeldPresentationTests.testShouldPresentHeldOnlyWithoutPicker' passed (0.1 seconds)
Test Case 'CaptureRelationHeldPresentationTests.testUncertaintyNamesSingleLabelOrFallsBackToRelationLinks' started at 2026-11-29 14:22:57.231
Test Case 'CaptureRelationHeldPresentationTests.testUncertaintyNamesSingleLabelOrFallsBackToRelationLinks' passed (0.0 seconds)
Test Case 'CaptureRelationHeldPresentationTests.testWaitsForWithSeveralTargetsNamesFirstAndCount' started at 2026-11-29 14:22:57.231
Test Case 'CaptureRelationHeldPresentationTests.testWaitsForWithSeveralTargetsNamesFirstAndCount' passed (0.0 seconds)
Test Suite 'CaptureRelationHeldPresentationTests' passed at 2026-11-29 14:22:57.232
	 Executed 8 tests, with 0 failures (0 unexpected) in 0.103 (0.103) seconds
Test Suite 'CaptureRelationSuccessorDecodingTests' started at 2026-11-29 14:22:57.232
Test Case 'CaptureRelationSuccessorDecodingTests.testCaptureCompleteSuccessorEffectsPreserveInverseHintWithoutVerdict' started at 2026-11-29 14:22:57.232
Test Case 'CaptureRelationSuccessorDecodingTests.testCaptureCompleteSuccessorEffectsPreserveInverseHintWithoutVerdict' passed (0.001 seconds)
Test Case 'CaptureRelationSuccessorDecodingTests.testMalformedAndOlderRelationFieldsDegradeWithoutDroppingRows' started at 2026-11-29 14:22:57.232
Test Case 'CaptureRelationSuccessorDecodingTests.testMalformedAndOlderRelationFieldsDegradeWithoutDroppingRows' passed (0.0 seconds)
Test Case 'CaptureRelationSuccessorDecodingTests.testOffersSourceSpanAndTaskRoleAreTolerantAndUnknownValuesStayNeutral' started at 2026-11-29 14:22:57.233
Test Case 'CaptureRelationSuccessorDecodingTests.testOffersSourceSpanAndTaskRoleAreTolerantAndUnknownValuesStayNeutral' passed (0.0 seconds)
Test Case 'CaptureRelationSuccessorDecodingTests.testRealBobAuthoringFixturesCarryOffersCaveatsInverseAndSpans' started at 2026-11-29 14:22:57.233
Test Case 'CaptureRelationSuccessorDecodingTests.testRealBobAuthoringFixturesCarryOffersCaveatsInverseAndSpans' passed (0.001 seconds)
Test Case 'CaptureRelationSuccessorDecodingTests.testRealBobFixturesCoverRelationResultsAndChoiceOutcomes' started at 2026-11-29 14:22:57.234
Test Case 'CaptureRelationSuccessorDecodingTests.testRealBobFixturesCoverRelationResultsAndChoiceOutcomes' passed (0.004 seconds)
Test Case 'CaptureRelationSuccessorDecodingTests.testRelationRowsOffersHeldRowsAndBobCopyDecodeAdditively' started at 2026-11-29 14:22:57.238
Test Case 'CaptureRelationSuccessorDecodingTests.testRelationRowsOffersHeldRowsAndBobCopyDecodeAdditively' passed (0.0 seconds)
Test Suite 'CaptureRelationSuccessorDecodingTests' passed at 2026-11-29 14:22:57.238
	 Executed 6 tests, with 0 failures (0 unexpected) in 0.006 (0.006) seconds
Test Suite 'CaptureRelationSuccessorPresentationTests' started at 2026-11-29 14:22:57.238
Test Case 'CaptureRelationSuccessorPresentationTests.testExistingCloseEffectsKeepTheirVerdictsAndMutedRefusals' started at 2026-11-29 14:22:57.238
Test Case 'CaptureRelationSuccessorPresentationTests.testExistingCloseEffectsKeepTheirVerdictsAndMutedRefusals' passed (0.0 seconds)
Test Case 'CaptureRelationSuccessorPresentationTests.testInverseHintNeedsNoVerdictAndStaysMuted' started at 2026-11-29 14:22:57.238
Test Case 'CaptureRelationSuccessorPresentationTests.testInverseHintNeedsNoVerdictAndStaysMuted' passed (0.0 seconds)
Test Case 'CaptureRelationSuccessorPresentationTests.testOffersUseBobMessageAndCannotDimSource' started at 2026-11-29 14:22:57.238
Test Case 'CaptureRelationSuccessorPresentationTests.testOffersUseBobMessageAndCannotDimSource' passed (0.0 seconds)
Test Case 'CaptureRelationSuccessorPresentationTests.testReleasedSourceCaveatsAreAmberAndRemainBobAuthored' started at 2026-11-29 14:22:57.239
Test Case 'CaptureRelationSuccessorPresentationTests.testReleasedSourceCaveatsAreAmberAndRemainBobAuthored' passed (0.0 seconds)
Test Suite 'CaptureRelationSuccessorPresentationTests' passed at 2026-11-29 14:22:57.239
	 Executed 4 tests, with 0 failures (0 unexpected) in 0.0 (0.0) seconds
Test Suite 'CaptureRelationshipCopyTests' started at 2026-11-29 14:22:57.239
Test Case 'CaptureRelationshipCopyTests.testDependencyTargetHintVariants' started at 2026-11-29 14:22:57.239
Test Case 'CaptureRelationshipCopyTests.testDependencyTargetHintVariants' passed (0.0 seconds)
Test Case 'CaptureRelationshipCopyTests.testDependencyTargetNeedStatusIsCalmFallback' started at 2026-11-29 14:22:57.239
Test Case 'CaptureRelationshipCopyTests.testDependencyTargetNeedStatusIsCalmFallback' passed (0.0 seconds)
Test Case 'CaptureRelationshipCopyTests.testDisplayNamePrefersRememberedReplacementThenLocator' started at 2026-11-29 14:22:57.239
Test Case 'CaptureRelationshipCopyTests.testDisplayNamePrefersRememberedReplacementThenLocator' passed (0.0 seconds)
Test Case 'CaptureRelationshipCopyTests.testExistingOwnerFallsBackToTokenWhenTextMissing' started at 2026-11-29 14:22:57.239
Test Case 'CaptureRelationshipCopyTests.testExistingOwnerFallsBackToTokenWhenTextMissing' passed (0.0 seconds)
Test Case 'CaptureRelationshipCopyTests.testExistingOwnerHeaderUsesTextAndLocation' started at 2026-11-29 14:22:57.239
Test Case 'CaptureRelationshipCopyTests.testExistingOwnerHeaderUsesTextAndLocation' passed (0.0 seconds)
Test Case 'CaptureRelationshipCopyTests.testHintUsesParseMarkersAndNameMap' started at 2026-11-29 14:22:57.239
Test Case 'CaptureRelationshipCopyTests.testHintUsesParseMarkersAndNameMap' passed (0.1 seconds)
Test Case 'CaptureRelationshipCopyTests.testNamedListCountsTheRest' started at 2026-11-29 14:22:57.340
Test Case 'CaptureRelationshipCopyTests.testNamedListCountsTheRest' passed (0.0 seconds)
Test Case 'CaptureRelationshipCopyTests.testNewTaskOwnerQuotesTextAndOmitsSubtitle' started at 2026-11-29 14:22:57.340
Test Case 'CaptureRelationshipCopyTests.testNewTaskOwnerQuotesTextAndOmitsSubtitle' passed (0.0 seconds)
Test Case 'CaptureRelationshipCopyTests.testOwnerlessHeaderKeepsTitleAndTeachesNextStep' started at 2026-11-29 14:22:57.340
Test Case 'CaptureRelationshipCopyTests.testOwnerlessHeaderKeepsTitleAndTeachesNextStep' passed (0.1 seconds)
Test Case 'CaptureRelationshipCopyTests.testParentPickerOwnerModeTitles' started at 2026-11-29 14:22:57.440
Test Case 'CaptureRelationshipCopyTests.testParentPickerOwnerModeTitles' passed (0.0 seconds)
Test Case 'CaptureRelationshipCopyTests.testQuotedUsesCurlyQuotes' started at 2026-11-29 14:22:57.441
Test Case 'CaptureRelationshipCopyTests.testQuotedUsesCurlyQuotes' passed (0.0 seconds)
Test Suite 'CaptureRelationshipCopyTests' passed at 2026-11-29 14:22:57.441
	 Executed 11 tests, with 0 failures (0 unexpected) in 0.202 (0.202) seconds
Test Suite 'CaptureRelationshipPresentationTests' started at 2026-11-29 14:22:57.441
Test Case 'CaptureRelationshipPresentationTests.testAbsorbedPlainLinksRenderUnderDependencyRow' started at 2026-11-29 14:22:57.441
Test Case 'CaptureRelationshipPresentationTests.testAbsorbedPlainLinksRenderUnderDependencyRow' passed (0.001 seconds)
Test Case 'CaptureRelationshipPresentationTests.testAlreadyPresentRelationshipsAndUnchangedStatusUseCalmRows' started at 2026-11-29 14:22:57.442
Test Case 'CaptureRelationshipPresentationTests.testAlreadyPresentRelationshipsAndUnchangedStatusUseCalmRows' passed (0.002 seconds)
Test Case 'CaptureRelationshipPresentationTests.testExistingOwnerHeaderAndOwnerFirstTaskCard' started at 2026-11-29 14:22:57.444
Test Case 'CaptureRelationshipPresentationTests.testExistingOwnerHeaderAndOwnerFirstTaskCard' passed (0.0 seconds)
Test Case 'CaptureRelationshipPresentationTests.testMixedNotificationCountsBothDirections' started at 2026-11-29 14:22:57.445
Test Case 'CaptureRelationshipPresentationTests.testMixedNotificationCountsBothDirections' passed (0.001 seconds)
Test Case 'CaptureRelationshipPresentationTests.testNotificationUsesOwnerAndRelationshipAndConsumedLinkSummary' started at 2026-11-29 14:22:57.445
Test Case 'CaptureRelationshipPresentationTests.testNotificationUsesOwnerAndRelationshipAndConsumedLinkSummary' passed (0.0 seconds)
Test Case 'CaptureRelationshipPresentationTests.testOwnerFirstDoesNotReorderTransferRoleBlocks' started at 2026-11-29 14:22:57.446
Test Case 'CaptureRelationshipPresentationTests.testOwnerFirstDoesNotReorderTransferRoleBlocks' passed (0.1 seconds)
Test Case 'CaptureRelationshipPresentationTests.testOwnerHeaderShowsStatusTransitionAndSuppressesRawRelationshipRows' started at 2026-11-29 14:22:57.546
Test Case 'CaptureRelationshipPresentationTests.testOwnerHeaderShowsStatusTransitionAndSuppressesRawRelationshipRows' passed (0.002 seconds)
Test Case 'CaptureRelationshipPresentationTests.testPerPrerequisiteAlreadyPresentAndStatusArrow' started at 2026-11-29 14:22:57.548
Test Case 'CaptureRelationshipPresentationTests.testPerPrerequisiteAlreadyPresentAndStatusArrow' passed (0.0 seconds)
Test Case 'CaptureRelationshipPresentationTests.testRelationHideSuffixAppendsToNotification' started at 2026-11-29 14:22:57.548
Test Case 'CaptureRelationshipPresentationTests.testRelationHideSuffixAppendsToNotification' passed (0.001 seconds)
Test Case 'CaptureRelationshipPresentationTests.testRelationManagedLinesAreSuppressed' started at 2026-11-29 14:22:57.549
Test Case 'CaptureRelationshipPresentationTests.testRelationManagedLinesAreSuppressed' passed (0.001 seconds)
Test Case 'CaptureRelationshipPresentationTests.testRelationNotificationsCountSeparately' started at 2026-11-29 14:22:57.549
Test Case 'CaptureRelationshipPresentationTests.testRelationNotificationsCountSeparately' passed (0.001 seconds)
Test Case 'CaptureRelationshipPresentationTests.testRelationRowsForLXVectors' started at 2026-11-29 14:22:57.550
Test Case 'CaptureRelationshipPresentationTests.testRelationRowsForLXVectors' passed (0.001 seconds)
Test Case 'CaptureRelationshipPresentationTests.testRelationRowsNeverRenderStatusArrows' started at 2026-11-29 14:22:57.552
Test Case 'CaptureRelationshipPresentationTests.testRelationRowsNeverRenderStatusArrows' passed (0.001 seconds)
Test Case 'CaptureRelationshipPresentationTests.testRelationshipRowsCoverExistingNewAndSubBulletOwners' started at 2026-11-29 14:22:57.553
Test Case 'CaptureRelationshipPresentationTests.testRelationshipRowsCoverExistingNewAndSubBulletOwners' passed (0.002 seconds)
Test Case 'CaptureRelationshipPresentationTests.testSubsumedRelationRendersTieRowAndCountsNoLink' started at 2026-11-29 14:22:57.555
Test Case 'CaptureRelationshipPresentationTests.testSubsumedRelationRendersTieRowAndCountsNoLink' passed (0.0 seconds)
Test Case 'CaptureRelationshipPresentationTests.testUnchangedOwnerLineIsCoveredForTaskDependency' started at 2026-11-29 14:22:57.555
Test Case 'CaptureRelationshipPresentationTests.testUnchangedOwnerLineIsCoveredForTaskDependency' passed (0.0 seconds)
Test Suite 'CaptureRelationshipPresentationTests' passed at 2026-11-29 14:22:57.556
	 Executed 16 tests, with 0 failures (0 unexpected) in 0.115 (0.115) seconds
Test Suite 'CaptureRequirementCardDecodingTests' started at 2026-11-29 14:22:57.556
Test Case 'CaptureRequirementCardDecodingTests.testBatchRootMirrorMergesByOpaqueOwnerAndDeduplicatesRowsAndReceipts' started at 2026-11-29 14:22:57.556
Test Case 'CaptureRequirementCardDecodingTests.testBatchRootMirrorMergesByOpaqueOwnerAndDeduplicatesRowsAndReceipts' passed (0.004 seconds)
Test Case 'CaptureRequirementCardDecodingTests.testBobRequirementFixturesDecodeRowsReceiptsAndStaleRecovery' started at 2026-11-29 14:22:57.560
Test Case 'CaptureRequirementCardDecodingTests.testBobRequirementFixturesDecodeRowsReceiptsAndStaleRecovery' passed (0.002 seconds)
Test Case 'CaptureRequirementCardDecodingTests.testMalformedRequirementRowIsDroppedWithoutLosingSiblingOrTaskOffers' started at 2026-11-29 14:22:57.562
Test Case 'CaptureRequirementCardDecodingTests.testMalformedRequirementRowIsDroppedWithoutLosingSiblingOrTaskOffers' passed (0.002 seconds)
Test Suite 'CaptureRequirementCardDecodingTests' passed at 2026-11-29 14:22:57.565
	 Executed 3 tests, with 0 failures (0 unexpected) in 0.009 (0.009) seconds
Test Suite 'CaptureRequirementMarkTests' started at 2026-11-29 14:22:57.565
Test Case 'CaptureRequirementMarkTests.testAgendaStripsOnlyAnnotatedCheckboxesAndNamesStateAndDepth' started at 2026-11-29 14:22:57.565
Test Case 'CaptureRequirementMarkTests.testAgendaStripsOnlyAnnotatedCheckboxesAndNamesStateAndDepth' passed (0.001 seconds)
Test Case 'CaptureRequirementMarkTests.testAnnotationsDecodeOnBothLineKindsAndUnknownStateIsPending' started at 2026-11-29 14:22:57.565
Test Case 'CaptureRequirementMarkTests.testAnnotationsDecodeOnBothLineKindsAndUnknownStateIsPending' passed (0.0 seconds)
Test Case 'CaptureRequirementMarkTests.testMissingAndMalformedAnnotationsPreserveTheLine' started at 2026-11-29 14:22:57.566
Test Case 'CaptureRequirementMarkTests.testMissingAndMalformedAnnotationsPreserveTheLine' passed (0.1 seconds)
Test Case 'CaptureRequirementMarkTests.testPreviewKeepsVerbatimTokensAndUsesOnlyBobAnnotations' started at 2026-11-29 14:22:57.666
Test Case 'CaptureRequirementMarkTests.testPreviewKeepsVerbatimTokensAndUsesOnlyBobAnnotations' passed (0.003 seconds)
Test Case 'CaptureRequirementMarkTests.testSectionPreviewPropagatesRequirements' started at 2026-11-29 14:22:57.669
Test Case 'CaptureRequirementMarkTests.testSectionPreviewPropagatesRequirements' passed (0.0 seconds)
Test Case 'CaptureRequirementMarkTests.testStagedMarksAndStateTreatments' started at 2026-11-29 14:22:57.670
Test Case 'CaptureRequirementMarkTests.testStagedMarksAndStateTreatments' passed (0.0 seconds)
Test Suite 'CaptureRequirementMarkTests' passed at 2026-11-29 14:22:57.670
	 Executed 6 tests, with 0 failures (0 unexpected) in 0.105 (0.105) seconds
Test Suite 'CaptureRewriteResponseTests' started at 2026-11-29 14:22:57.670
Test Case 'CaptureRewriteResponseTests.testCoveringEditRejectsInvalidEditLists' started at 2026-11-29 14:22:57.670
Test Case 'CaptureRewriteResponseTests.testCoveringEditRejectsInvalidEditLists' passed (0.0 seconds)
Test Case 'CaptureRewriteResponseTests.testDrawerAstralReplyKeepsByteCursor' started at 2026-11-29 14:22:57.670
Test Case 'CaptureRewriteResponseTests.testDrawerAstralReplyKeepsByteCursor' passed (0.0 seconds)
Test Case 'CaptureRewriteResponseTests.testDrawerAutopairedReplyDecodesAsSingleInsertion' started at 2026-11-29 14:22:57.670
Test Case 'CaptureRewriteResponseTests.testDrawerAutopairedReplyDecodesAsSingleInsertion' passed (0.0 seconds)
Test Case 'CaptureRewriteResponseTests.testDrawerLiteralRepliesStayUnchanged' started at 2026-11-29 14:22:57.670
Test Case 'CaptureRewriteResponseTests.testDrawerLiteralRepliesStayUnchanged' passed (0.0 seconds)
Test Case 'CaptureRewriteResponseTests.testDrawerLoneStarReplyDecodesAsSingleInsertion' started at 2026-11-29 14:22:57.671
Test Case 'CaptureRewriteResponseTests.testDrawerLoneStarReplyDecodesAsSingleInsertion' passed (0.0 seconds)
Test Suite 'CaptureRewriteResponseTests' passed at 2026-11-29 14:22:57.671
	 Executed 5 tests, with 0 failures (0 unexpected) in 0.001 (0.001) seconds
Test Suite 'CaptureSavedTemplatesTests' started at 2026-11-29 14:22:57.671
Test Case 'CaptureSavedTemplatesTests.testBobProcessClientListsSavesDeletesAndClearsOnIndependentLanes' started at 2026-11-29 14:22:57.671
Test Case 'CaptureSavedTemplatesTests.testBobProcessClientListsSavesDeletesAndClearsOnIndependentLanes' passed (0.167 seconds)
Test Case 'CaptureSavedTemplatesTests.testCaptureTemplateSummaryDecodesSaveOutcomesAndOlderPayloads' started at 2026-11-29 14:22:57.838
Test Case 'CaptureSavedTemplatesTests.testCaptureTemplateSummaryDecodesSaveOutcomesAndOlderPayloads' passed (0.0 seconds)
Test Case 'CaptureSavedTemplatesTests.testFakeBobRoutesRecordedTemplateCaptureOutcomes' started at 2026-11-29 14:22:57.839
Test Case 'CaptureSavedTemplatesTests.testFakeBobRoutesRecordedTemplateCaptureOutcomes' passed (0.042 seconds)
Test Case 'CaptureSavedTemplatesTests.testModelsTolerateOlderAndMalformedAdditiveFields' started at 2026-11-29 14:22:57.881
Test Case 'CaptureSavedTemplatesTests.testModelsTolerateOlderAndMalformedAdditiveFields' passed (0.0 seconds)
Test Case 'CaptureSavedTemplatesTests.testPresentationBuildsSpanSegmentsMetadataDotsAndAccessibility' started at 2026-11-29 14:22:57.881
Test Case 'CaptureSavedTemplatesTests.testPresentationBuildsSpanSegmentsMetadataDotsAndAccessibility' passed (0.002 seconds)
Test Case 'CaptureSavedTemplatesTests.testPresentationUsesSingularAndPluralUseCountsAndCapsDots' started at 2026-11-29 14:22:57.883
Test Case 'CaptureSavedTemplatesTests.testPresentationUsesSingularAndPluralUseCountsAndCapsDots' passed (0.002 seconds)
Test Case 'CaptureSavedTemplatesTests.testRecordedCaptureSuccessFixturesCarrySavedAndNotSavedOutcomes' started at 2026-11-29 14:22:57.885
Test Case 'CaptureSavedTemplatesTests.testRecordedCaptureSuccessFixturesCarrySavedAndNotSavedOutcomes' passed (0.001 seconds)
Test Case 'CaptureSavedTemplatesTests.testRecordedListFixtureDecodesShelfAndPresentationFields' started at 2026-11-29 14:22:57.886
Test Case 'CaptureSavedTemplatesTests.testRecordedListFixtureDecodesShelfAndPresentationFields' passed (0.0 seconds)
Test Case 'CaptureSavedTemplatesTests.testRecordedSaveDeleteAndClearFixturesDecode' started at 2026-11-29 14:22:57.886
Test Case 'CaptureSavedTemplatesTests.testRecordedSaveDeleteAndClearFixturesDecode' passed (0.001 seconds)
Test Case 'CaptureSavedTemplatesTests.testSaveReturnsBobDefinitionRefusalFromJSONEvenWithNonzeroExit' started at 2026-11-29 14:22:57.887
Test Case 'CaptureSavedTemplatesTests.testSaveReturnsBobDefinitionRefusalFromJSONEvenWithNonzeroExit' passed (0.013 seconds)
Test Case 'CaptureSavedTemplatesTests.testSavedTemplatesRequiresSchemaVersionOne' started at 2026-11-29 14:22:57.900
Test Case 'CaptureSavedTemplatesTests.testSavedTemplatesRequiresSchemaVersionOne' passed (0.005 seconds)
Test Case 'CaptureSavedTemplatesTests.testTemplateCommandsDoNotCancelSubmitOrPreviewLanes' started at 2026-11-29 14:22:57.905
Test Case 'CaptureSavedTemplatesTests.testTemplateCommandsDoNotCancelSubmitOrPreviewLanes' passed (0.22 seconds)
Test Case 'CaptureSavedTemplatesTests.testTemplateOriginIsIdentityGatedBySuccessfulList' started at 2026-11-29 14:22:58.126
Test Case 'CaptureSavedTemplatesTests.testTemplateOriginIsIdentityGatedBySuccessfulList' passed (0.07 seconds)
Test Case 'CaptureSavedTemplatesTests.testUnknownCaptureTemplatesCommandMapsToUnsupported' started at 2026-11-29 14:22:58.195
Test Case 'CaptureSavedTemplatesTests.testUnknownCaptureTemplatesCommandMapsToUnsupported' passed (0.01 seconds)
Test Suite 'CaptureSavedTemplatesTests' passed at 2026-11-29 14:22:58.205
	 Executed 14 tests, with 0 failures (0 unexpected) in 0.534 (0.534) seconds
Test Suite 'CaptureSnoozeWakePolicyTests' started at 2026-11-29 14:22:58.205
Test Case 'CaptureSnoozeWakePolicyTests.testArmsFiveSecondsAfterOffsetBearingBobInstant' started at 2026-11-29 14:22:58.205
Test Case 'CaptureSnoozeWakePolicyTests.testArmsFiveSecondsAfterOffsetBearingBobInstant' passed (0.001 seconds)
Test Case 'CaptureSnoozeWakePolicyTests.testChangedAgendaWithoutDueWorkCancelsRetry' started at 2026-11-29 14:22:58.207
Test Case 'CaptureSnoozeWakePolicyTests.testChangedAgendaWithoutDueWorkCancelsRetry' passed (0.001 seconds)
Test Case 'CaptureSnoozeWakePolicyTests.testDayRolloverClearsAttemptDeadlineAndRejectsYesterdaySnapshot' started at 2026-11-29 14:22:58.208
Test Case 'CaptureSnoozeWakePolicyTests.testDayRolloverClearsAttemptDeadlineAndRejectsYesterdaySnapshot' passed (0.001 seconds)
Test Case 'CaptureSnoozeWakePolicyTests.testDuplicateSnapshotsKeepSameTargetOnSixtySecondRetryDeadline' started at 2026-11-29 14:22:58.208
Test Case 'CaptureSnoozeWakePolicyTests.testDuplicateSnapshotsKeepSameTargetOnSixtySecondRetryDeadline' passed (0.001 seconds)
Test Case 'CaptureSnoozeWakePolicyTests.testForwardClockJumpHonorsExpiredRetry' started at 2026-11-29 14:22:58.209
Test Case 'CaptureSnoozeWakePolicyTests.testForwardClockJumpHonorsExpiredRetry' passed (0.001 seconds)
Test Case 'CaptureSnoozeWakePolicyTests.testFreshSameTargetWorkRearmsAfterRetirement' started at 2026-11-29 14:22:58.210
Test Case 'CaptureSnoozeWakePolicyTests.testFreshSameTargetWorkRearmsAfterRetirement' passed (0.002 seconds)
Test Case 'CaptureSnoozeWakePolicyTests.testLifecycleCallbacksBeforeSixtySecondsKeepRetryFloor' started at 2026-11-29 14:22:58.212
Test Case 'CaptureSnoozeWakePolicyTests.testLifecycleCallbacksBeforeSixtySecondsKeepRetryFloor' passed (0.001 seconds)
Test Case 'CaptureSnoozeWakePolicyTests.testNullWakeSettlementDisarmsUntilAgendaAdvertisesAnotherTarget' started at 2026-11-29 14:22:58.212
Test Case 'CaptureSnoozeWakePolicyTests.testNullWakeSettlementDisarmsUntilAgendaAdvertisesAnotherTarget' passed (0.001 seconds)
Test Case 'CaptureSnoozeWakePolicyTests.testOldDayNullAndInvalidInstantsDisarm' started at 2026-11-29 14:22:58.213
Test Case 'CaptureSnoozeWakePolicyTests.testOldDayNullAndInvalidInstantsDisarm' passed (0.0 seconds)
Test Case 'CaptureSnoozeWakePolicyTests.testOverdueTargetOnLaunchIsImmediatelyEligible' started at 2026-11-29 14:22:58.214
Test Case 'CaptureSnoozeWakePolicyTests.testOverdueTargetOnLaunchIsImmediatelyEligible' passed (0.0 seconds)
Test Case 'CaptureSnoozeWakePolicyTests.testRetimeAndDropReplacePendingDeadline' started at 2026-11-29 14:22:58.214
Test Case 'CaptureSnoozeWakePolicyTests.testRetimeAndDropReplacePendingDeadline' passed (0.001 seconds)
Test Case 'CaptureSnoozeWakePolicyTests.testSameTargetRowChangePreservesRetryFloor' started at 2026-11-29 14:22:58.215
Test Case 'CaptureSnoozeWakePolicyTests.testSameTargetRowChangePreservesRetryFloor' passed (0.001 seconds)
Test Case 'CaptureSnoozeWakePolicyTests.testSettledFutureSurvivesReappliedSnapshot' started at 2026-11-29 14:22:58.216
Test Case 'CaptureSnoozeWakePolicyTests.testSettledFutureSurvivesReappliedSnapshot' passed (0.001 seconds)
Test Case 'CaptureSnoozeWakePolicyTests.testSettledNullSurvivesReappliedSnapshot' started at 2026-11-29 14:22:58.217
Test Case 'CaptureSnoozeWakePolicyTests.testSettledNullSurvivesReappliedSnapshot' passed (0.0 seconds)
Test Case 'CaptureSnoozeWakePolicyTests.testUnrelatedAgendaChangePreservesRetryDeadline' started at 2026-11-29 14:22:58.217
Test Case 'CaptureSnoozeWakePolicyTests.testUnrelatedAgendaChangePreservesRetryDeadline' passed (0.0 seconds)
Test Case 'CaptureSnoozeWakePolicyTests.testUnsupportedCapabilityResetsForRecheck' started at 2026-11-29 14:22:58.218
Test Case 'CaptureSnoozeWakePolicyTests.testUnsupportedCapabilityResetsForRecheck' passed (0.001 seconds)
Test Suite 'CaptureSnoozeWakePolicyTests' passed at 2026-11-29 14:22:58.218
	 Executed 16 tests, with 0 failures (0 unexpected) in 0.013 (0.013) seconds
Test Suite 'CaptureSubBulletPresentationTests' started at 2026-11-29 14:22:58.218
Test Case 'CaptureSubBulletPresentationTests.testDrawerObjectProvidesTitleAndCreationState' started at 2026-11-29 14:22:58.218
Test Case 'CaptureSubBulletPresentationTests.testDrawerObjectProvidesTitleAndCreationState' passed (0.0 seconds)
Test Case 'CaptureSubBulletPresentationTests.testDrawerSubBulletNamesItsDrawer' started at 2026-11-29 14:22:58.219
Test Case 'CaptureSubBulletPresentationTests.testDrawerSubBulletNamesItsDrawer' passed (0.0 seconds)
Test Case 'CaptureSubBulletPresentationTests.testNewDrawerObjectAddsTheCapsuleAndTheRetypeRowTravelsWithIt' started at 2026-11-29 14:22:58.219
Test Case 'CaptureSubBulletPresentationTests.testNewDrawerObjectAddsTheCapsuleAndTheRetypeRowTravelsWithIt' passed (0.0 seconds)
Test Case 'CaptureSubBulletPresentationTests.testOtherKindsYieldNil' started at 2026-11-29 14:22:58.219
Test Case 'CaptureSubBulletPresentationTests.testOtherKindsYieldNil' passed (0.0 seconds)
Test Case 'CaptureSubBulletPresentationTests.testParentWithoutBlockIDFallsBackToTask' started at 2026-11-29 14:22:58.219
Test Case 'CaptureSubBulletPresentationTests.testParentWithoutBlockIDFallsBackToTask' passed (0.0 seconds)
Test Case 'CaptureSubBulletPresentationTests.testPlainSubBulletNamesItsParent' started at 2026-11-29 14:22:58.220
Test Case 'CaptureSubBulletPresentationTests.testPlainSubBulletNamesItsParent' passed (0.0 seconds)
Test Case 'CaptureSubBulletPresentationTests.testRealBobDrawerCaptureNamesExistingAndNewDrawers' started at 2026-11-29 14:22:58.220
Test Case 'CaptureSubBulletPresentationTests.testRealBobDrawerCaptureNamesExistingAndNewDrawers' passed (0.001 seconds)
Test Case 'CaptureSubBulletPresentationTests.testRealBobMultiNoteCaptureShowsCountAndDrawerCapsules' started at 2026-11-29 14:22:58.221
Test Case 'CaptureSubBulletPresentationTests.testRealBobMultiNoteCaptureShowsCountAndDrawerCapsules' passed (0.0 seconds)
Test Suite 'CaptureSubBulletPresentationTests' passed at 2026-11-29 14:22:58.221
	 Executed 8 tests, with 0 failures (0 unexpected) in 0.002 (0.002) seconds
Test Suite 'CaptureSuccessorOfferRowsTests' started at 2026-11-29 14:22:58.221
Test Case 'CaptureSuccessorOfferRowsTests.testAllPullInOfferRowsCollectOnceAndLeaveRequirementsAside' started at 2026-11-29 14:22:58.221
Test Case 'CaptureSuccessorOfferRowsTests.testAllPullInOfferRowsCollectOnceAndLeaveRequirementsAside' passed (0.0 seconds)
Test Case 'CaptureSuccessorOfferRowsTests.testBatchRootMirrorDoesNotDoubleCountNormalizedCaptureRows' started at 2026-11-29 14:22:58.221
Test Case 'CaptureSuccessorOfferRowsTests.testBatchRootMirrorDoesNotDoubleCountNormalizedCaptureRows' passed (0.0 seconds)
Test Case 'CaptureSuccessorOfferRowsTests.testMixedFixtureKeepsRequirementRowsOutOfUnblockedCollectors' started at 2026-11-29 14:22:58.222
Test Case 'CaptureSuccessorOfferRowsTests.testMixedFixtureKeepsRequirementRowsOutOfUnblockedCollectors' passed (0.001 seconds)
Test Case 'CaptureSuccessorOfferRowsTests.testOlderBobHasEmptyRelationArraysAndNoCheckState' started at 2026-11-29 14:22:58.222
Test Case 'CaptureSuccessorOfferRowsTests.testOlderBobHasEmptyRelationArraysAndNoCheckState' passed (0.0 seconds)
Test Case 'CaptureSuccessorOfferRowsTests.testRelationOffersHeldRowsAndCheckStateCoverEveryPayloadLocation' started at 2026-11-29 14:22:58.222
Test Case 'CaptureSuccessorOfferRowsTests.testRelationOffersHeldRowsAndCheckStateCoverEveryPayloadLocation' passed (0.0 seconds)
Test Case 'CaptureSuccessorOfferRowsTests.testRowsAreEmptyWithoutAnyClose' started at 2026-11-29 14:22:58.223
Test Case 'CaptureSuccessorOfferRowsTests.testRowsAreEmptyWithoutAnyClose' passed (0.0 seconds)
Test Case 'CaptureSuccessorOfferRowsTests.testRowsFollowTaskCompletePomodoroCloseRelationOrderAndSkipNilClose' started at 2026-11-29 14:22:58.223
Test Case 'CaptureSuccessorOfferRowsTests.testRowsFollowTaskCompletePomodoroCloseRelationOrderAndSkipNilClose' passed (0.0 seconds)
Test Suite 'CaptureSuccessorOfferRowsTests' passed at 2026-11-29 14:22:58.223
	 Executed 7 tests, with 0 failures (0 unexpected) in 0.002 (0.002) seconds
Test Suite 'CaptureSuccessorPresentationTests' started at 2026-11-29 14:22:58.223
Test Case 'CaptureSuccessorPresentationTests.testLinkedRowCapsuleForCreatedContinuation' started at 2026-11-29 14:22:58.223
Test Case 'CaptureSuccessorPresentationTests.testLinkedRowCapsuleForCreatedContinuation' passed (0.0 seconds)
Test Case 'CaptureSuccessorPresentationTests.testLinkedRowCapsuleForUnnamedEntry' started at 2026-11-29 14:22:58.223
Test Case 'CaptureSuccessorPresentationTests.testLinkedRowCapsuleForUnnamedEntry' passed (0.0 seconds)
Test Case 'CaptureSuccessorPresentationTests.testLinkedRowCaptionNamesMintedID' started at 2026-11-29 14:22:58.223
Test Case 'CaptureSuccessorPresentationTests.testLinkedRowCaptionNamesMintedID' passed (0.0 seconds)
Test Case 'CaptureSuccessorPresentationTests.testLinkedRowCarriesCapsuleAndNoCaptionWithoutMint' started at 2026-11-29 14:22:58.223
Test Case 'CaptureSuccessorPresentationTests.testLinkedRowCarriesCapsuleAndNoCaptionWithoutMint' passed (0.0 seconds)
Test Case 'CaptureSuccessorPresentationTests.testNotificationLineCountsRelationWithDependencyOffers' started at 2026-11-29 14:22:58.223
Test Case 'CaptureSuccessorPresentationTests.testNotificationLineCountsRelationWithDependencyOffers' passed (0.0 seconds)
Test Case 'CaptureSuccessorPresentationTests.testNotificationLineDedupesDuplicateRelationKeysOnce' started at 2026-11-29 14:22:58.223
Test Case 'CaptureSuccessorPresentationTests.testNotificationLineDedupesDuplicateRelationKeysOnce' passed (0.0 seconds)
Test Case 'CaptureSuccessorPresentationTests.testNotificationLineFallsBackWhenRelationMetadataMissing' started at 2026-11-29 14:22:58.224
Test Case 'CaptureSuccessorPresentationTests.testNotificationLineFallsBackWhenRelationMetadataMissing' passed (0.0 seconds)
Test Case 'CaptureSuccessorPresentationTests.testNotificationLineForBreaker' started at 2026-11-29 14:22:58.224
Test Case 'CaptureSuccessorPresentationTests.testNotificationLineForBreaker' passed (0.0 seconds)
Test Case 'CaptureSuccessorPresentationTests.testNotificationLineForCreatedContinuation' started at 2026-11-29 14:22:58.224
Test Case 'CaptureSuccessorPresentationTests.testNotificationLineForCreatedContinuation' passed (0.0 seconds)
Test Case 'CaptureSuccessorPresentationTests.testNotificationLineForOneLinked' started at 2026-11-29 14:22:58.224
Test Case 'CaptureSuccessorPresentationTests.testNotificationLineForOneLinked' passed (0.0 seconds)
Test Case 'CaptureSuccessorPresentationTests.testNotificationLineForRelationOnlyUsesJoinsLinkCopy' started at 2026-11-29 14:22:58.224
Test Case 'CaptureSuccessorPresentationTests.testNotificationLineForRelationOnlyUsesJoinsLinkCopy' passed (0.0 seconds)
Test Case 'CaptureSuccessorPresentationTests.testNotificationLineForSeveralEntries' started at 2026-11-29 14:22:58.224
Test Case 'CaptureSuccessorPresentationTests.testNotificationLineForSeveralEntries' passed (0.0 seconds)
Test Case 'CaptureSuccessorPresentationTests.testNotificationLineForSeveralLinkedOneEntry' started at 2026-11-29 14:22:58.224
Test Case 'CaptureSuccessorPresentationTests.testNotificationLineForSeveralLinkedOneEntry' passed (0.0 seconds)
Test Case 'CaptureSuccessorPresentationTests.testNotificationLineKeepsOldBodyForRecoveredOnly' started at 2026-11-29 14:22:58.224
Test Case 'CaptureSuccessorPresentationTests.testNotificationLineKeepsOldBodyForRecoveredOnly' passed (0.0 seconds)
Test Case 'CaptureSuccessorPresentationTests.testNotificationLineNamesSelectedKeepMovingOffer' started at 2026-11-29 14:22:58.224
Test Case 'CaptureSuccessorPresentationTests.testNotificationLineNamesSelectedKeepMovingOffer' passed (0.0 seconds)
Test Case 'CaptureSuccessorPresentationTests.testNotificationLineSeparatesKeepMovingFromOtherSelectedOffers' started at 2026-11-29 14:22:58.224
Test Case 'CaptureSuccessorPresentationTests.testNotificationLineSeparatesKeepMovingFromOtherSelectedOffers' passed (0.0 seconds)
Test Case 'CaptureSuccessorPresentationTests.testOfferRowIsNumberedNotPresentedAsLinkedAndSuccessReportsPulledIn' started at 2026-11-29 14:22:58.224
Test Case 'CaptureSuccessorPresentationTests.testOfferRowIsNumberedNotPresentedAsLinkedAndSuccessReportsPulledIn' passed (0.0 seconds)
Test Case 'CaptureSuccessorPresentationTests.testRecoveredLine' started at 2026-11-29 14:22:58.224
Test Case 'CaptureSuccessorPresentationTests.testRecoveredLine' passed (0.0 seconds)
Test Case 'CaptureSuccessorPresentationTests.testRecoveredRowCarriesReasonCaption' started at 2026-11-29 14:22:58.225
Test Case 'CaptureSuccessorPresentationTests.testRecoveredRowCarriesReasonCaption' passed (0.0 seconds)
Test Case 'CaptureSuccessorPresentationTests.testRecoveredRowReasonTexts' started at 2026-11-29 14:22:58.225
Test Case 'CaptureSuccessorPresentationTests.testRecoveredRowReasonTexts' passed (0.0 seconds)
Test Case 'CaptureSuccessorPresentationTests.testShortMonthDay' started at 2026-11-29 14:22:58.225
Test Case 'CaptureSuccessorPresentationTests.testShortMonthDay' passed (0.0 seconds)
Test Case 'CaptureSuccessorPresentationTests.testStillBlockedCaptions' started at 2026-11-29 14:22:58.225
Test Case 'CaptureSuccessorPresentationTests.testStillBlockedCaptions' passed (0.0 seconds)
Test Case 'CaptureSuccessorPresentationTests.testTruncation' started at 2026-11-29 14:22:58.225
Test Case 'CaptureSuccessorPresentationTests.testTruncation' passed (0.0 seconds)
Test Suite 'CaptureSuccessorPresentationTests' passed at 2026-11-29 14:22:58.225
	 Executed 23 tests, with 0 failures (0 unexpected) in 0.002 (0.002) seconds
Test Suite 'CaptureTaskBlockPresentationTests' started at 2026-11-29 14:22:58.225
Test Case 'CaptureTaskBlockPresentationTests.testAccessibilityAnnouncesCreatedBadge' started at 2026-11-29 14:22:58.225
Test Case 'CaptureTaskBlockPresentationTests.testAccessibilityAnnouncesCreatedBadge' passed (0.0 seconds)
Test Case 'CaptureTaskBlockPresentationTests.testAccessibilityCoversEveryRow' started at 2026-11-29 14:22:58.225
Test Case 'CaptureTaskBlockPresentationTests.testAccessibilityCoversEveryRow' passed (0.004 seconds)
Test Case 'CaptureTaskBlockPresentationTests.testBlockWithoutChangesNeverFolds' started at 2026-11-29 14:22:58.230
Test Case 'CaptureTaskBlockPresentationTests.testBlockWithoutChangesNeverFolds' passed (0.001 seconds)
Test Case 'CaptureTaskBlockPresentationTests.testBlocksAtOrBelowThresholdNeverFold' started at 2026-11-29 14:22:58.231
Test Case 'CaptureTaskBlockPresentationTests.testBlocksAtOrBelowThresholdNeverFold' passed (0.001 seconds)
Test Case 'CaptureTaskBlockPresentationTests.testCoversIgnoresRemovedLines' started at 2026-11-29 14:22:58.232
Test Case 'CaptureTaskBlockPresentationTests.testCoversIgnoresRemovedLines' passed (0.0 seconds)
Test Case 'CaptureTaskBlockPresentationTests.testCoversIsFalseWhenRelativeTargetsDiffer' started at 2026-11-29 14:22:58.232
Test Case 'CaptureTaskBlockPresentationTests.testCoversIsFalseWhenRelativeTargetsDiffer' passed (0.0 seconds)
Test Case 'CaptureTaskBlockPresentationTests.testCoversIsFalseWithoutBlocks' started at 2026-11-29 14:22:58.233
Test Case 'CaptureTaskBlockPresentationTests.testCoversIsFalseWithoutBlocks' passed (0.0 seconds)
Test Case 'CaptureTaskBlockPresentationTests.testCoversIsTrueForEveryFixtureItem' started at 2026-11-29 14:22:58.233
Test Case 'CaptureTaskBlockPresentationTests.testCoversIsTrueForEveryFixtureItem' passed (0.001 seconds)
Test Case 'CaptureTaskBlockPresentationTests.testCoversMatchesReadClipLinesInsideTheBlock' started at 2026-11-29 14:22:58.234
Test Case 'CaptureTaskBlockPresentationTests.testCoversMatchesReadClipLinesInsideTheBlock' passed (0.0 seconds)
Test Case 'CaptureTaskBlockPresentationTests.testCoversNeedsADistinctRowPerDuplicateBullet' started at 2026-11-29 14:22:58.234
Test Case 'CaptureTaskBlockPresentationTests.testCoversNeedsADistinctRowPerDuplicateBullet' passed (0.0 seconds)
Test Case 'CaptureTaskBlockPresentationTests.testCreatedBadgeReadsNewOnDryRunAndCreatedOnceCommitted' started at 2026-11-29 14:22:58.234
Test Case 'CaptureTaskBlockPresentationTests.testCreatedBadgeReadsNewOnDryRunAndCreatedOnceCommitted' passed (0.0 seconds)
Test Case 'CaptureTaskBlockPresentationTests.testCreatedMergeTargetOwnsTheVerbatimTaskPreviewOnce' started at 2026-11-29 14:22:58.234
Test Case 'CaptureTaskBlockPresentationTests.testCreatedMergeTargetOwnsTheVerbatimTaskPreviewOnce' passed (0.0 seconds)
Test Case 'CaptureTaskBlockPresentationTests.testDepthClampsToMaxDepth' started at 2026-11-29 14:22:58.235
Test Case 'CaptureTaskBlockPresentationTests.testDepthClampsToMaxDepth' passed (0.0 seconds)
Test Case 'CaptureTaskBlockPresentationTests.testExpandingAFoldInlinesItsRows' started at 2026-11-29 14:22:58.235
Test Case 'CaptureTaskBlockPresentationTests.testExpandingAFoldInlinesItsRows' passed (0.004 seconds)
Test Case 'CaptureTaskBlockPresentationTests.testInProgressCaptionAndStatus' started at 2026-11-29 14:22:58.239
Test Case 'CaptureTaskBlockPresentationTests.testInProgressCaptionAndStatus' passed (0.001 seconds)
Test Case 'CaptureTaskBlockPresentationTests.testKeepMovingTaskBlockLineHasItsOwnBadgeAndVoiceOver' started at 2026-11-29 14:22:58.240
Test Case 'CaptureTaskBlockPresentationTests.testKeepMovingTaskBlockLineHasItsOwnBadgeAndVoiceOver' passed (0.0 seconds)
Test Case 'CaptureTaskBlockPresentationTests.testLongFixtureFoldsItsWorkLogTail' started at 2026-11-29 14:22:58.240
Test Case 'CaptureTaskBlockPresentationTests.testLongFixtureFoldsItsWorkLogTail' passed (0.004 seconds)
Test Case 'CaptureTaskBlockPresentationTests.testMergeOriginFoldingPreservesAuthoredAndUnmatchedRows' started at 2026-11-29 14:22:58.245
Test Case 'CaptureTaskBlockPresentationTests.testMergeOriginFoldingPreservesAuthoredAndUnmatchedRows' passed (0.001 seconds)
Test Case 'CaptureTaskBlockPresentationTests.testMergeSourceFoldsEveryRemovedRunAndShowAllExpandsThem' started at 2026-11-29 14:22:58.245
Test Case 'CaptureTaskBlockPresentationTests.testMergeSourceFoldsEveryRemovedRunAndShowAllExpandsThem' passed (0.001 seconds)
Test Case 'CaptureTaskBlockPresentationTests.testMergeTargetsFoldContiguousOriginsByIdentityForBothArrows' started at 2026-11-29 14:22:58.246
Test Case 'CaptureTaskBlockPresentationTests.testMergeTargetsFoldContiguousOriginsByIdentityForBothArrows' passed (0.002 seconds)
Test Case 'CaptureTaskBlockPresentationTests.testRowsStripIndentationMarkHeadlineAndTokenize' started at 2026-11-29 14:22:58.248
Test Case 'CaptureTaskBlockPresentationTests.testRowsStripIndentationMarkHeadlineAndTokenize' passed (0.001 seconds)
Test Case 'CaptureTaskBlockPresentationTests.testSectionPresentationUsesSectionCaptionHeadingAndCreatedBadge' started at 2026-11-29 14:22:58.249
Test Case 'CaptureTaskBlockPresentationTests.testSectionPresentationUsesSectionCaptionHeadingAndCreatedBadge' passed (0.0 seconds)
Test Case 'CaptureTaskBlockPresentationTests.testShortQuietRunsNeverFold' started at 2026-11-29 14:22:58.249
Test Case 'CaptureTaskBlockPresentationTests.testShortQuietRunsNeverFold' passed (0.001 seconds)
Test Case 'CaptureTaskBlockPresentationTests.testStatusNameFallsBackToDisplayName' started at 2026-11-29 14:22:58.250
Test Case 'CaptureTaskBlockPresentationTests.testStatusNameFallsBackToDisplayName' passed (0.0 seconds)
Test Case 'CaptureTaskBlockPresentationTests.testStatusPerSymbol' started at 2026-11-29 14:22:58.250
Test Case 'CaptureTaskBlockPresentationTests.testStatusPerSymbol' passed (0.0 seconds)
Test Case 'CaptureTaskBlockPresentationTests.testTransferRoleCapsulesAndMoveOriginCaption' started at 2026-11-29 14:22:58.251
Test Case 'CaptureTaskBlockPresentationTests.testTransferRoleCapsulesAndMoveOriginCaption' passed (0.001 seconds)
Test Case 'CaptureTaskBlockPresentationTests.testUnknownSymbolKeepsItsStatusName' started at 2026-11-29 14:22:58.252
Test Case 'CaptureTaskBlockPresentationTests.testUnknownSymbolKeepsItsStatusName' passed (0.0 seconds)
Test Suite 'CaptureTaskBlockPresentationTests' passed at 2026-11-29 14:22:58.252
	 Executed 27 tests, with 0 failures (0 unexpected) in 0.027 (0.027) seconds
Test Suite 'CaptureTaskCompletePresentationTests' started at 2026-11-29 14:22:58.252
Test Case 'CaptureTaskCompletePresentationTests.testAlreadyDoneReadsNothingToChange' started at 2026-11-29 14:22:58.252
Test Case 'CaptureTaskCompletePresentationTests.testAlreadyDoneReadsNothingToChange' passed (0.0 seconds)
Test Case 'CaptureTaskCompletePresentationTests.testBatchFixtureDecodesBothItems' started at 2026-11-29 14:22:58.252
Test Case 'CaptureTaskCompletePresentationTests.testBatchFixtureDecodesBothItems' passed (0.001 seconds)
Test Case 'CaptureTaskCompletePresentationTests.testBreakerFixtureReportsNoLinks' started at 2026-11-29 14:22:58.253
Test Case 'CaptureTaskCompletePresentationTests.testBreakerFixtureReportsNoLinks' passed (0.001 seconds)
Test Case 'CaptureTaskCompletePresentationTests.testCleanTextFromBobFallsBackWithoutText' started at 2026-11-29 14:22:58.254
Test Case 'CaptureTaskCompletePresentationTests.testCleanTextFromBobFallsBackWithoutText' passed (0.0 seconds)
Test Case 'CaptureTaskCompletePresentationTests.testDedupeFixtureReportsDroppedDuplicate' started at 2026-11-29 14:22:58.254
Test Case 'CaptureTaskCompletePresentationTests.testDedupeFixtureReportsDroppedDuplicate' passed (0.001 seconds)
Test Case 'CaptureTaskCompletePresentationTests.testDryRunTenseUsesWouldCompleteAndStrikes' started at 2026-11-29 14:22:58.255
Test Case 'CaptureTaskCompletePresentationTests.testDryRunTenseUsesWouldCompleteAndStrikes' passed (0.001 seconds)
Test Case 'CaptureTaskCompletePresentationTests.testEmptyBlockIDLocatorsOmitCaret' started at 2026-11-29 14:22:58.256
Test Case 'CaptureTaskCompletePresentationTests.testEmptyBlockIDLocatorsOmitCaret' passed (0.0 seconds)
Test Case 'CaptureTaskCompletePresentationTests.testInitReturnsNilForANonCompleteCapture' started at 2026-11-29 14:22:58.256
Test Case 'CaptureTaskCompletePresentationTests.testInitReturnsNilForANonCompleteCapture' passed (0.0 seconds)
Test Case 'CaptureTaskCompletePresentationTests.testInitReturnsNilWhenTaskCompleteObjectIsMissing' started at 2026-11-29 14:22:58.256
Test Case 'CaptureTaskCompletePresentationTests.testInitReturnsNilWhenTaskCompleteObjectIsMissing' passed (0.0 seconds)
Test Case 'CaptureTaskCompletePresentationTests.testMalformedTaskCompleteNeverFailsTheCaptureDecode' started at 2026-11-29 14:22:58.256
Test Case 'CaptureTaskCompletePresentationTests.testMalformedTaskCompleteNeverFailsTheCaptureDecode' passed (0.0 seconds)
Test Case 'CaptureTaskCompletePresentationTests.testMoveFixtureLedgerNamesSourceAndDestination' started at 2026-11-29 14:22:58.256
Test Case 'CaptureTaskCompletePresentationTests.testMoveFixtureLedgerNamesSourceAndDestination' passed (0.001 seconds)
Test Case 'CaptureTaskCompletePresentationTests.testNamelessEntryFallsBackToLineNumber' started at 2026-11-29 14:22:58.257
Test Case 'CaptureTaskCompletePresentationTests.testNamelessEntryFallsBackToLineNumber' passed (0.1 seconds)
Test Case 'CaptureTaskCompletePresentationTests.testNotPlannedFixtureKeepsOldNotificationBody' started at 2026-11-29 14:22:58.358
Test Case 'CaptureTaskCompletePresentationTests.testNotPlannedFixtureKeepsOldNotificationBody' passed (0.001 seconds)
Test Case 'CaptureTaskCompletePresentationTests.testStrikeFixtureHeadlineTransitionAndDestination' started at 2026-11-29 14:22:58.359
Test Case 'CaptureTaskCompletePresentationTests.testStrikeFixtureHeadlineTransitionAndDestination' passed (0.001 seconds)
Test Case 'CaptureTaskCompletePresentationTests.testStrikeUnderCompletedEntryNamesCompleted' started at 2026-11-29 14:22:58.359
Test Case 'CaptureTaskCompletePresentationTests.testStrikeUnderCompletedEntryNamesCompleted' passed (0.001 seconds)
Test Case 'CaptureTaskCompletePresentationTests.testSubtasksAndLeftOpenRows' started at 2026-11-29 14:22:58.360
Test Case 'CaptureTaskCompletePresentationTests.testSubtasksAndLeftOpenRows' passed (0.0 seconds)
Test Case 'CaptureTaskCompletePresentationTests.testSuccessorsFixtureLinksMintedAndStillBlocked' started at 2026-11-29 14:22:58.361
Test Case 'CaptureTaskCompletePresentationTests.testSuccessorsFixtureLinksMintedAndStillBlocked' passed (0.002 seconds)
Test Case 'CaptureTaskCompletePresentationTests.testUnblockedRowsCarryTransitionAndLocator' started at 2026-11-29 14:22:58.363
Test Case 'CaptureTaskCompletePresentationTests.testUnblockedRowsCarryTransitionAndLocator' passed (0.0 seconds)
Test Suite 'CaptureTaskCompletePresentationTests' passed at 2026-11-29 14:22:58.363
	 Executed 18 tests, with 0 failures (0 unexpected) in 0.111 (0.111) seconds
Test Suite 'CaptureTaskGotoScopeStateTests' started at 2026-11-29 14:22:58.363
Test Case 'CaptureTaskGotoScopeStateTests.testChipSnapshotKeepsAppliedAndDesiredScopeProvenance' started at 2026-11-29 14:22:58.363
Test Case 'CaptureTaskGotoScopeStateTests.testChipSnapshotKeepsAppliedAndDesiredScopeProvenance' passed (0.0 seconds)
Test Case 'CaptureTaskGotoScopeStateTests.testLatestFailureRestoresTheAppliedSnapshotScope' started at 2026-11-29 14:22:58.363
Test Case 'CaptureTaskGotoScopeStateTests.testLatestFailureRestoresTheAppliedSnapshotScope' passed (0.1 seconds)
Test Case 'CaptureTaskGotoScopeStateTests.testLatestToggleAppliesScopeAndCandidatesTogether' started at 2026-11-29 14:22:58.464
Test Case 'CaptureTaskGotoScopeStateTests.testLatestToggleAppliesScopeAndCandidatesTogether' passed (0.0 seconds)
Test Case 'CaptureTaskGotoScopeStateTests.testNewIdenticalDraftSessionRejectsOldResponse' started at 2026-11-29 14:22:58.464
Test Case 'CaptureTaskGotoScopeStateTests.testNewIdenticalDraftSessionRejectsOldResponse' passed (0.0 seconds)
Test Suite 'CaptureTaskGotoScopeStateTests' passed at 2026-11-29 14:22:58.464
	 Executed 4 tests, with 0 failures (0 unexpected) in 0.101 (0.101) seconds
Test Suite 'CaptureTaskThemeTests' started at 2026-11-29 14:22:58.464
Test Case 'CaptureTaskThemeTests.testCaptureDecodesTaskThemeSetAndCleared' started at 2026-11-29 14:22:58.464
Test Case 'CaptureTaskThemeTests.testCaptureDecodesTaskThemeSetAndCleared' passed (0.101 seconds)
Test Case 'CaptureTaskThemeTests.testCaptureOmitsTaskThemeForOlderBob' started at 2026-11-29 14:22:58.565
Test Case 'CaptureTaskThemeTests.testCaptureOmitsTaskThemeForOlderBob' passed (0.0 seconds)
Test Case 'CaptureTaskThemeTests.testCompletionResponseDecodesThemeSuggestionAndSuggestedRow' started at 2026-11-29 14:22:58.565
Test Case 'CaptureTaskThemeTests.testCompletionResponseDecodesThemeSuggestionAndSuggestedRow' passed (0.0 seconds)
Test Case 'CaptureTaskThemeTests.testCompletionResponseOmitsThemeSuggestionForOlderBob' started at 2026-11-29 14:22:58.566
Test Case 'CaptureTaskThemeTests.testCompletionResponseOmitsThemeSuggestionForOlderBob' passed (0.0 seconds)
Test Case 'CaptureTaskThemeTests.testLinkAndTogglePresentationsIncludeTaskThemeLine' started at 2026-11-29 14:22:58.566
Test Case 'CaptureTaskThemeTests.testLinkAndTogglePresentationsIncludeTaskThemeLine' passed (0.001 seconds)
Test Case 'CaptureTaskThemeTests.testLinkDestinationDecodesPlacedType' started at 2026-11-29 14:22:58.567
Test Case 'CaptureTaskThemeTests.testLinkDestinationDecodesPlacedType' passed (0.0 seconds)
Test Case 'CaptureTaskThemeTests.testLinkDestinationOmitsPlacedTypeForOlderBob' started at 2026-11-29 14:22:58.567
Test Case 'CaptureTaskThemeTests.testLinkDestinationOmitsPlacedTypeForOlderBob' passed (0.0 seconds)
Test Case 'CaptureTaskThemeTests.testLinkPresentationOmitsPlacedTypeLabelForOlderBob' started at 2026-11-29 14:22:58.567
Test Case 'CaptureTaskThemeTests.testLinkPresentationOmitsPlacedTypeLabelForOlderBob' passed (0.0 seconds)
Test Case 'CaptureTaskThemeTests.testLinkPresentationRendersPlacedTypeLabel' started at 2026-11-29 14:22:58.567
Test Case 'CaptureTaskThemeTests.testLinkPresentationRendersPlacedTypeLabel' passed (0.0 seconds)
Test Case 'CaptureTaskThemeTests.testSuggestedRowFallsBackToLabelWithoutDot' started at 2026-11-29 14:22:58.568
Test Case 'CaptureTaskThemeTests.testSuggestedRowFallsBackToLabelWithoutDot' passed (0.0 seconds)
Test Case 'CaptureTaskThemeTests.testSuggestedRowRendersReasonInSecondarySlot' started at 2026-11-29 14:22:58.568
Test Case 'CaptureTaskThemeTests.testSuggestedRowRendersReasonInSecondarySlot' passed (0.0 seconds)
Test Case 'CaptureTaskThemeTests.testTaskThemeInheritedPhraseCoversSources' started at 2026-11-29 14:22:58.568
Test Case 'CaptureTaskThemeTests.testTaskThemeInheritedPhraseCoversSources' passed (0.0 seconds)
Test Case 'CaptureTaskThemeTests.testTaskThemeLineSetAndCleared' started at 2026-11-29 14:22:58.569
Test Case 'CaptureTaskThemeTests.testTaskThemeLineSetAndCleared' passed (0.0 seconds)
Test Suite 'CaptureTaskThemeTests' passed at 2026-11-29 14:22:58.569
	 Executed 13 tests, with 0 failures (0 unexpected) in 0.104 (0.104) seconds
Test Suite 'CaptureTaskTypeTests' started at 2026-11-29 14:22:58.569
Test Case 'CaptureTaskTypeTests.testBareHashIsAnIncompleteTaskTypeAndRetiredIsProse' started at 2026-11-29 14:22:58.569
Test Case 'CaptureTaskTypeTests.testBareHashIsAnIncompleteTaskTypeAndRetiredIsProse' passed (0.001 seconds)
Test Case 'CaptureTaskTypeTests.testCaptureSetKeptClearedAndExisting' started at 2026-11-29 14:22:58.570
Test Case 'CaptureTaskTypeTests.testCaptureSetKeptClearedAndExisting' passed (0.002 seconds)
Test Case 'CaptureTaskTypeTests.testEmptyCompletionDecodesConfiguredOrderAndKeepRow' started at 2026-11-29 14:22:58.572
Test Case 'CaptureTaskTypeTests.testEmptyCompletionDecodesConfiguredOrderAndKeepRow' passed (0.001 seconds)
Test Case 'CaptureTaskTypeTests.testExistingCurrentCompletionDecodesCurrentKeepAndInheritedClear' started at 2026-11-29 14:22:58.573
Test Case 'CaptureTaskTypeTests.testExistingCurrentCompletionDecodesCurrentKeepAndInheritedClear' passed (0.001 seconds)
Test Case 'CaptureTaskTypeTests.testFooterSetClearKeepAndRefused' started at 2026-11-29 14:22:58.573
Test Case 'CaptureTaskTypeTests.testFooterSetClearKeepAndRefused' passed (0.001 seconds)
Test Case 'CaptureTaskTypeTests.testHeaderCoversSubjectSources' started at 2026-11-29 14:22:58.574
Test Case 'CaptureTaskTypeTests.testHeaderCoversSubjectSources' passed (0.001 seconds)
Test Case 'CaptureTaskTypeTests.testHiddenExactKeepsFIXWhileEmptyHidesIt' started at 2026-11-29 14:22:58.575
Test Case 'CaptureTaskTypeTests.testHiddenExactKeepsFIXWhileEmptyHidesIt' passed (0.001 seconds)
Test Case 'CaptureTaskTypeTests.testHistoryCompletionUsesHistoryOrigin' started at 2026-11-29 14:22:58.576
Test Case 'CaptureTaskTypeTests.testHistoryCompletionUsesHistoryOrigin' passed (0.0 seconds)
Test Case 'CaptureTaskTypeTests.testKeptCopyUsesSourceLabel' started at 2026-11-29 14:22:58.576
Test Case 'CaptureTaskTypeTests.testKeptCopyUsesSourceLabel' passed (0.0 seconds)
Test Case 'CaptureTaskTypeTests.testLeadPreviewAppearsInRowFooterAndVoiceOver' started at 2026-11-29 14:22:58.577
Test Case 'CaptureTaskTypeTests.testLeadPreviewAppearsInRowFooterAndVoiceOver' passed (0.0 seconds)
Test Case 'CaptureTaskTypeTests.testLeadingChildSecondLineAndSeparateMarkerFixtures' started at 2026-11-29 14:22:58.577
Test Case 'CaptureTaskTypeTests.testLeadingChildSecondLineAndSeparateMarkerFixtures' passed (0.002 seconds)
Test Case 'CaptureTaskTypeTests.testLinkPresentationIncludesRelocationLine' started at 2026-11-29 14:22:58.579
Test Case 'CaptureTaskTypeTests.testLinkPresentationIncludesRelocationLine' passed (0.0 seconds)
Test Case 'CaptureTaskTypeTests.testOlderCaptureOmitsRelocation' started at 2026-11-29 14:22:58.580
Test Case 'CaptureTaskTypeTests.testOlderCaptureOmitsRelocation' passed (0.0 seconds)
Test Case 'CaptureTaskTypeTests.testOlderCompletionOmitsTaskTypeFields' started at 2026-11-29 14:22:58.580
Test Case 'CaptureTaskTypeTests.testOlderCompletionOmitsTaskTypeFields' passed (0.0 seconds)
Test Case 'CaptureTaskTypeTests.testParseEmptyAndLiteralAndUnicodeAndMidline' started at 2026-11-29 14:22:58.580
Test Case 'CaptureTaskTypeTests.testParseEmptyAndLiteralAndUnicodeAndMidline' passed (0.001 seconds)
Test Case 'CaptureTaskTypeTests.testPinnedExemptHiddenAndCurrentBadges' started at 2026-11-29 14:22:58.581
Test Case 'CaptureTaskTypeTests.testPinnedExemptHiddenAndCurrentBadges' passed (0.0 seconds)
Test Case 'CaptureTaskTypeTests.testRelocationCopyCoversEveryOutcomeAndUnknown' started at 2026-11-29 14:22:58.581
Test Case 'CaptureTaskTypeTests.testRelocationCopyCoversEveryOutcomeAndUnknown' passed (0.0 seconds)
Test Case 'CaptureTaskTypeTests.testRelocationFixturesDecodeOutcomes' started at 2026-11-29 14:22:58.581
Test Case 'CaptureTaskTypeTests.testRelocationFixturesDecodeOutcomes' passed (0.003 seconds)
Test Case 'CaptureTaskTypeTests.testRelocationFixturesRejectCreatedUnchangedLie' started at 2026-11-29 14:22:58.584
Test Case 'CaptureTaskTypeTests.testRelocationFixturesRejectCreatedUnchangedLie' passed (0.002 seconds)
Test Case 'CaptureTaskTypeTests.testRowContentUsesTaskTypeCategory' started at 2026-11-29 14:22:58.586
Test Case 'CaptureTaskTypeTests.testRowContentUsesTaskTypeCategory' passed (0.0 seconds)
Test Case 'CaptureTaskTypeTests.testRowsPreserveOrderBadgesUsageAndQuotedQuery' started at 2026-11-29 14:22:58.586
Test Case 'CaptureTaskTypeTests.testRowsPreserveOrderBadgesUsageAndQuotedQuery' passed (0.002 seconds)
Test Case 'CaptureTaskTypeTests.testTaskTypeLeadDecodesAndMalformedLeadIsIgnored' started at 2026-11-29 14:22:58.588
Test Case 'CaptureTaskTypeTests.testTaskTypeLeadDecodesAndMalformedLeadIsIgnored' passed (0.001 seconds)
Test Case 'CaptureTaskTypeTests.testTypeMarkerInsideTaskWikilinkOwnsTheCaret' started at 2026-11-29 14:22:58.588
Test Case 'CaptureTaskTypeTests.testTypeMarkerInsideTaskWikilinkOwnsTheCaret' passed (0.001 seconds)
Test Case 'CaptureTaskTypeTests.testTypedUnknownCompletionDecodesWarningAndSimilarity' started at 2026-11-29 14:22:58.589
Test Case 'CaptureTaskTypeTests.testTypedUnknownCompletionDecodesWarningAndSimilarity' passed (0.0 seconds)
Test Case 'CaptureTaskTypeTests.testUnselectedMenuShowsTheStaticKeyHint' started at 2026-11-29 14:22:58.589
Test Case 'CaptureTaskTypeTests.testUnselectedMenuShowsTheStaticKeyHint' passed (0.001 seconds)
Test Case 'CaptureTaskTypeTests.testUsageCaptionAndHideOverride' started at 2026-11-29 14:22:58.590
Test Case 'CaptureTaskTypeTests.testUsageCaptionAndHideOverride' passed (0.0 seconds)
Test Suite 'CaptureTaskTypeTests' passed at 2026-11-29 14:22:58.590
	 Executed 26 tests, with 0 failures (0 unexpected) in 0.021 (0.021) seconds
Test Suite 'CaptureTodayPomodoroGotoTests' started at 2026-11-29 14:22:58.590
Test Case 'CaptureTodayPomodoroGotoTests.testCurrentEntryLandsOnItsLineAndRef' started at 2026-11-29 14:22:58.590
Test Case 'CaptureTodayPomodoroGotoTests.testCurrentEntryLandsOnItsLineAndRef' passed (0.0 seconds)
Test Case 'CaptureTodayPomodoroGotoTests.testDayFileWithSpaceIsPercentEncoded' started at 2026-11-29 14:22:58.591
Test Case 'CaptureTodayPomodoroGotoTests.testDayFileWithSpaceIsPercentEncoded' passed (0.0 seconds)
Test Case 'CaptureTodayPomodoroGotoTests.testEmptyDayFileRefuses' started at 2026-11-29 14:22:58.591
Test Case 'CaptureTodayPomodoroGotoTests.testEmptyDayFileRefuses' passed (0.0 seconds)
Test Case 'CaptureTodayPomodoroGotoTests.testEmptyListLandsOnNoteTopWithoutRef' started at 2026-11-29 14:22:58.591
Test Case 'CaptureTodayPomodoroGotoTests.testEmptyListLandsOnNoteTopWithoutRef' passed (0.0 seconds)
Test Case 'CaptureTodayPomodoroGotoTests.testInvalidRefBuildsLineOnlyURL' started at 2026-11-29 14:22:58.591
Test Case 'CaptureTodayPomodoroGotoTests.testInvalidRefBuildsLineOnlyURL' passed (0.0 seconds)
Test Case 'CaptureTodayPomodoroGotoTests.testMissingDayFileRefuses' started at 2026-11-29 14:22:58.591
Test Case 'CaptureTodayPomodoroGotoTests.testMissingDayFileRefuses' passed (0.0 seconds)
Test Case 'CaptureTodayPomodoroGotoTests.testMissingRefBuildsLineOnlyURL' started at 2026-11-29 14:22:58.592
Test Case 'CaptureTodayPomodoroGotoTests.testMissingRefBuildsLineOnlyURL' passed (0.0 seconds)
Test Case 'CaptureTodayPomodoroGotoTests.testNoneRunningLandsOnFirstOpenEntry' started at 2026-11-29 14:22:58.592
Test Case 'CaptureTodayPomodoroGotoTests.testNoneRunningLandsOnFirstOpenEntry' passed (0.0 seconds)
Test Case 'CaptureTodayPomodoroGotoTests.testOnlyCompletedEntriesLandOnLastCompleted' started at 2026-11-29 14:22:58.592
Test Case 'CaptureTodayPomodoroGotoTests.testOnlyCompletedEntriesLandOnLastCompleted' passed (0.0 seconds)
Test Case 'CaptureTodayPomodoroGotoTests.testRelativeDayFileRefuses' started at 2026-11-29 14:22:58.592
Test Case 'CaptureTodayPomodoroGotoTests.testRelativeDayFileRefuses' passed (0.0 seconds)
Test Suite 'CaptureTodayPomodoroGotoTests' passed at 2026-11-29 14:22:58.592
	 Executed 10 tests, with 0 failures (0 unexpected) in 0.002 (0.002) seconds
Test Suite 'CaptureTogglePresentationTests' started at 2026-11-29 14:22:58.593
Test Case 'CaptureTogglePresentationTests.testEnsureNextCombinedStatusAndMoveUsesEnsureNextCopy' started at 2026-11-29 14:22:58.593
Test Case 'CaptureTogglePresentationTests.testEnsureNextCombinedStatusAndMoveUsesEnsureNextCopy' passed (0.0 seconds)
Test Case 'CaptureTogglePresentationTests.testEnsureNextDroppedDependenciesChipUsesTheCount' started at 2026-11-29 14:22:58.593
Test Case 'CaptureTogglePresentationTests.testEnsureNextDroppedDependenciesChipUsesTheCount' passed (0.001 seconds)
Test Case 'CaptureTogglePresentationTests.testEnsureNextDryRunUsesWouldEnsurePrefixButKeepsFooterVerbStable' started at 2026-11-29 14:22:58.594
Test Case 'CaptureTogglePresentationTests.testEnsureNextDryRunUsesWouldEnsurePrefixButKeepsFooterVerbStable' passed (0.0 seconds)
Test Case 'CaptureTogglePresentationTests.testEnsureNextMoveOnlyKeepsNextUnchanged' started at 2026-11-29 14:22:58.594
Test Case 'CaptureTogglePresentationTests.testEnsureNextMoveOnlyKeepsNextUnchanged' passed (0.0 seconds)
Test Case 'CaptureTogglePresentationTests.testEnsureNextNamedCreationIsVisibleInPreviewAndNotificationCopy' started at 2026-11-29 14:22:58.595
Test Case 'CaptureTogglePresentationTests.testEnsureNextNamedCreationIsVisibleInPreviewAndNotificationCopy' passed (0.0 seconds)
Test Case 'CaptureTogglePresentationTests.testEnsureNextNamedCreationWithoutStatusChangeUsesCreatedTitle' started at 2026-11-29 14:22:58.595
Test Case 'CaptureTogglePresentationTests.testEnsureNextNamedCreationWithoutStatusChangeUsesCreatedTitle' passed (0.001 seconds)
Test Case 'CaptureTogglePresentationTests.testEnsureNextNamedNoOpNamesTheDestination' started at 2026-11-29 14:22:58.596
Test Case 'CaptureTogglePresentationTests.testEnsureNextNamedNoOpNamesTheDestination' passed (0.001 seconds)
Test Case 'CaptureTogglePresentationTests.testEnsureNextNoOpReportsAlreadyNext' started at 2026-11-29 14:22:58.596
Test Case 'CaptureTogglePresentationTests.testEnsureNextNoOpReportsAlreadyNext' passed (0.0 seconds)
Test Case 'CaptureTogglePresentationTests.testEnsureNextStatusOnlyDoesNotOpenTheDayFile' started at 2026-11-29 14:22:58.597
Test Case 'CaptureTogglePresentationTests.testEnsureNextStatusOnlyDoesNotOpenTheDayFile' passed (0.0 seconds)
Test Case 'CaptureTogglePresentationTests.testEnsureNextUnnamedDestinationFallsBackToTimeRangeThenLine' started at 2026-11-29 14:22:58.597
Test Case 'CaptureTogglePresentationTests.testEnsureNextUnnamedDestinationFallsBackToTimeRangeThenLine' passed (0.001 seconds)
Test Case 'CaptureTogglePresentationTests.testExplicitToggleStillUsesSetNextAndCanPresentLinkDeletion' started at 2026-11-29 14:22:58.598
Test Case 'CaptureTogglePresentationTests.testExplicitToggleStillUsesSetNextAndCanPresentLinkDeletion' passed (0.0 seconds)
Test Case 'CaptureTogglePresentationTests.testInitReturnsNilForANonToggleCapture' started at 2026-11-29 14:22:58.598
Test Case 'CaptureTogglePresentationTests.testInitReturnsNilForANonToggleCapture' passed (0.1 seconds)
Test Case 'CaptureTogglePresentationTests.testLinkToggleDroppedDependencyChipLeadsTheChipRow' started at 2026-11-29 14:22:58.699
Test Case 'CaptureTogglePresentationTests.testLinkToggleDroppedDependencyChipLeadsTheChipRow' passed (0.001 seconds)
Test Case 'CaptureTogglePresentationTests.testMarkerFallsBackToUnknownBracketWhenStatusSymbolIsAbsent' started at 2026-11-29 14:22:58.699
Test Case 'CaptureTogglePresentationTests.testMarkerFallsBackToUnknownBracketWhenStatusSymbolIsAbsent' passed (0.0 seconds)
Test Case 'CaptureTogglePresentationTests.testNextDirectionAlreadyLinkedStillShowsAddedLineButChipsAlreadyLinked' started at 2026-11-29 14:22:58.700
Test Case 'CaptureTogglePresentationTests.testNextDirectionAlreadyLinkedStillShowsAddedLineButChipsAlreadyLinked' passed (0.0 seconds)
Test Case 'CaptureTogglePresentationTests.testNextDirectionInsertsFreshLinkWithNoChips' started at 2026-11-29 14:22:58.700
Test Case 'CaptureTogglePresentationTests.testNextDirectionInsertsFreshLinkWithNoChips' passed (0.0 seconds)
Test Case 'CaptureTogglePresentationTests.testNextDirectionUnderDryRunUsesWouldSetPrefixButKeepsFooterVerbStable' started at 2026-11-29 14:22:58.701
Test Case 'CaptureTogglePresentationTests.testNextDirectionUnderDryRunUsesWouldSetPrefixButKeepsFooterVerbStable' passed (0.0 seconds)
Test Case 'CaptureTogglePresentationTests.testNextDirectionWithLaterDuplicateCleanupReportsRemovedLinks' started at 2026-11-29 14:22:58.701
Test Case 'CaptureTogglePresentationTests.testNextDirectionWithLaterDuplicateCleanupReportsRemovedLinks' passed (0.0 seconds)
Test Case 'CaptureTogglePresentationTests.testNextDirectionWithNamedPomodoroAddsUnderSuffixToDayFileLabel' started at 2026-11-29 14:22:58.702
Test Case 'CaptureTogglePresentationTests.testNextDirectionWithNamedPomodoroAddsUnderSuffixToDayFileLabel' passed (0.0 seconds)
Test Case 'CaptureTogglePresentationTests.testNextDirectionWithPullForwardAndScheduleLogAddsBothChipsInOrder' started at 2026-11-29 14:22:58.702
Test Case 'CaptureTogglePresentationTests.testNextDirectionWithPullForwardAndScheduleLogAddsBothChipsInOrder' passed (0.0 seconds)
Test Case 'CaptureTogglePresentationTests.testOpenDirectionAlwaysReportsRemovedLinksEvenWhenZero' started at 2026-11-29 14:22:58.702
Test Case 'CaptureTogglePresentationTests.testOpenDirectionAlwaysReportsRemovedLinksEvenWhenZero' passed (0.001 seconds)
Test Case 'CaptureTogglePresentationTests.testOpenDirectionWithRemovalsMarksDayFileChanged' started at 2026-11-29 14:22:58.703
Test Case 'CaptureTogglePresentationTests.testOpenDirectionWithRemovalsMarksDayFileChanged' passed (0.0 seconds)
Test Case 'CaptureTogglePresentationTests.testOpenDirectionWithUnusedPomodoroSelectorAddsChipNamingIt' started at 2026-11-29 14:22:58.703
Test Case 'CaptureTogglePresentationTests.testOpenDirectionWithUnusedPomodoroSelectorAddsChipNamingIt' passed (0.0 seconds)
Test Case 'CaptureTogglePresentationTests.testOpenDirectionWithUnusedPomodoroSelectorAndNoNameFallsBackToGenericChip' started at 2026-11-29 14:22:58.704
Test Case 'CaptureTogglePresentationTests.testOpenDirectionWithUnusedPomodoroSelectorAndNoNameFallsBackToGenericChip' passed (0.0 seconds)
Test Case 'CaptureTogglePresentationTests.testRealBobLinkToggleSetsNext' started at 2026-11-29 14:22:58.704
Test Case 'CaptureTogglePresentationTests.testRealBobLinkToggleSetsNext' passed (0.001 seconds)
Test Case 'CaptureTogglePresentationTests.testRealBobUnlinkToggleStaysNext' started at 2026-11-29 14:22:58.705
Test Case 'CaptureTogglePresentationTests.testRealBobUnlinkToggleStaysNext' passed (0.101 seconds)
Test Case 'CaptureTogglePresentationTests.testRelativeDayFileLabelFallsBackToAbsolutePathWhenPrefixesDoNotShareARoot' started at 2026-11-29 14:22:58.806
Test Case 'CaptureTogglePresentationTests.testRelativeDayFileLabelFallsBackToAbsolutePathWhenPrefixesDoNotShareARoot' passed (0.0 seconds)
Test Case 'CaptureTogglePresentationTests.testTaskPreviewTextRemovesCheckboxInlineFieldsAndTrailingBlockID' started at 2026-11-29 14:22:58.806
Test Case 'CaptureTogglePresentationTests.testTaskPreviewTextRemovesCheckboxInlineFieldsAndTrailingBlockID' passed (0.0 seconds)
Test Suite 'CaptureTogglePresentationTests' passed at 2026-11-29 14:22:58.806
	 Executed 28 tests, with 0 failures (0 unexpected) in 0.214 (0.214) seconds
Test Suite 'CaptureTransferPresentationTests' started at 2026-11-29 14:22:58.806
Test Case 'CaptureTransferPresentationTests.testDrawerAndSectionDestinationsCarryCreatedState' started at 2026-11-29 14:22:58.806
Test Case 'CaptureTransferPresentationTests.testDrawerAndSectionDestinationsCarryCreatedState' passed (0.001 seconds)
Test Case 'CaptureTransferPresentationTests.testEnrichedMergeFixtureShowsBobConsequencesAndHandoffOffers' started at 2026-11-29 14:22:58.807
Test Case 'CaptureTransferPresentationTests.testEnrichedMergeFixtureShowsBobConsequencesAndHandoffOffers' passed (0.001 seconds)
Test Case 'CaptureTransferPresentationTests.testIncompleteTransferDestinationRequestsCompletion' started at 2026-11-29 14:22:58.808
Test Case 'CaptureTransferPresentationTests.testIncompleteTransferDestinationRequestsCompletion' passed (0.0 seconds)
Test Case 'CaptureTransferPresentationTests.testMalformedMergeOfferRowsAreDroppedIndividually' started at 2026-11-29 14:22:58.808
Test Case 'CaptureTransferPresentationTests.testMalformedMergeOfferRowsAreDroppedIndividually' passed (0.003 seconds)
Test Case 'CaptureTransferPresentationTests.testMergeSourceDetailUsesCopiedNoteCount' started at 2026-11-29 14:22:58.811
Test Case 'CaptureTransferPresentationTests.testMergeSourceDetailUsesCopiedNoteCount' passed (0.001 seconds)
Test Case 'CaptureTransferPresentationTests.testMoveFixtureShowsStatusDestinationSectionAndRepairs' started at 2026-11-29 14:22:58.812
Test Case 'CaptureTransferPresentationTests.testMoveFixtureShowsStatusDestinationSectionAndRepairs' passed (0.001 seconds)
Test Case 'CaptureTransferPresentationTests.testMoveRenameDetailFlagFollowsBlockIDs' started at 2026-11-29 14:22:58.812
Test Case 'CaptureTransferPresentationTests.testMoveRenameDetailFlagFollowsBlockIDs' passed (0.001 seconds)
Test Case 'CaptureTransferPresentationTests.testMoveRowsOmitSameStatusTransitionText' started at 2026-11-29 14:22:58.814
Test Case 'CaptureTransferPresentationTests.testMoveRowsOmitSameStatusTransitionText' passed (0.001 seconds)
Test Case 'CaptureTransferPresentationTests.testNonTransferResponseHasNoTransferPresentation' started at 2026-11-29 14:22:58.814
Test Case 'CaptureTransferPresentationTests.testNonTransferResponseHasNoTransferPresentation' passed (0.0 seconds)
Test Case 'CaptureTransferPresentationTests.testOlderBobUsesStyledMessageAndOmitsMissingConsequences' started at 2026-11-29 14:22:58.815
Test Case 'CaptureTransferPresentationTests.testOlderBobUsesStyledMessageAndOmitsMissingConsequences' passed (0.001 seconds)
Test Case 'CaptureTransferPresentationTests.testPendingFixturesDecodeResolvedAndUnresolvedSourcesAndActiveForms' started at 2026-11-29 14:22:58.816
Test Case 'CaptureTransferPresentationTests.testPendingFixturesDecodeResolvedAndUnresolvedSourcesAndActiveForms' passed (0.001 seconds)
Test Case 'CaptureTransferPresentationTests.testRecordedBobTransferSpansUseRouteAndVerbStyles' started at 2026-11-29 14:22:58.818
Test Case 'CaptureTransferPresentationTests.testRecordedBobTransferSpansUseRouteAndVerbStyles' passed (0.0 seconds)
Test Case 'CaptureTransferPresentationTests.testScreenshotMergeFixtureBuildsDraftOrderedCardRows' started at 2026-11-29 14:22:58.818
Test Case 'CaptureTransferPresentationTests.testScreenshotMergeFixtureBuildsDraftOrderedCardRows' passed (0.0 seconds)
Test Case 'CaptureTransferPresentationTests.testSectionBlocksDecodeAndDropMalformedRows' started at 2026-11-29 14:22:58.819
Test Case 'CaptureTransferPresentationTests.testSectionBlocksDecodeAndDropMalformedRows' passed (0.001 seconds)
Test Case 'CaptureTransferPresentationTests.testSectionMergeCopyNamesPathAndSectionWithoutQuotingFileName' started at 2026-11-29 14:22:58.820
Test Case 'CaptureTransferPresentationTests.testSectionMergeCopyNamesPathAndSectionWithoutQuotingFileName' passed (0.101 seconds)
Test Case 'CaptureTransferPresentationTests.testTitledMergeCopyIsUnchanged' started at 2026-11-29 14:22:58.920
Test Case 'CaptureTransferPresentationTests.testTitledMergeCopyIsUnchanged' passed (0.001 seconds)
Test Case 'CaptureTransferPresentationTests.testTransferLandingTaskRolesAndMoveOriginsDecode' started at 2026-11-29 14:22:58.921
Test Case 'CaptureTransferPresentationTests.testTransferLandingTaskRolesAndMoveOriginsDecode' passed (0.001 seconds)
Test Case 'CaptureTransferPresentationTests.testTransferRefusalPresentationUsesBobMessageAndCode' started at 2026-11-29 14:22:58.922
Test Case 'CaptureTransferPresentationTests.testTransferRefusalPresentationUsesBobMessageAndCode' passed (0.0 seconds)
Test Case 'CaptureTransferPresentationTests.testUnchangedMergeUsesMutedAlreadyMergedState' started at 2026-11-29 14:22:58.922
Test Case 'CaptureTransferPresentationTests.testUnchangedMergeUsesMutedAlreadyMergedState' passed (0.001 seconds)
Test Suite 'CaptureTransferPresentationTests' passed at 2026-11-29 14:22:58.923
	 Executed 19 tests, with 0 failures (0 unexpected) in 0.117 (0.117) seconds
Test Suite 'CaptureTypeAheadHoldTests' started at 2026-11-29 14:22:58.923
Test Case 'CaptureTypeAheadHoldTests.testBuffersInOrderAndOnlyFinishesMatchingGeneration' started at 2026-11-29 14:22:58.923
Test Case 'CaptureTypeAheadHoldTests.testBuffersInOrderAndOnlyFinishesMatchingGeneration' passed (0.0 seconds)
Test Case 'CaptureTypeAheadHoldTests.testDeadlineIncludesTheKeyThatArrivesAtTheBoundary' started at 2026-11-29 14:22:58.923
Test Case 'CaptureTypeAheadHoldTests.testDeadlineIncludesTheKeyThatArrivesAtTheBoundary' passed (0.0 seconds)
Test Case 'CaptureTypeAheadHoldTests.testKeyBeyondCapacityEndsHoldWithTheWholeOrderedQueue' started at 2026-11-29 14:22:58.923
Test Case 'CaptureTypeAheadHoldTests.testKeyBeyondCapacityEndsHoldWithTheWholeOrderedQueue' passed (0.0 seconds)
Test Case 'CaptureTypeAheadHoldTests.testTimerExpiryReturnsBufferedKeysAndEmptyHoldsCanEnd' started at 2026-11-29 14:22:58.924
Test Case 'CaptureTypeAheadHoldTests.testTimerExpiryReturnsBufferedKeysAndEmptyHoldsCanEnd' passed (0.0 seconds)
Test Suite 'CaptureTypeAheadHoldTests' passed at 2026-11-29 14:22:58.924
	 Executed 4 tests, with 0 failures (0 unexpected) in 0.001 (0.001) seconds
Test Suite 'CaptureUnconfiguredThemePresentationTests' started at 2026-11-29 14:22:58.924
Test Case 'CaptureUnconfiguredThemePresentationTests.testNameItSuggestionsKeepConfiguredVisibleRowsInConfigOrder' started at 2026-11-29 14:22:58.924
Test Case 'CaptureUnconfiguredThemePresentationTests.testNameItSuggestionsKeepConfiguredVisibleRowsInConfigOrder' passed (0.0 seconds)
Test Case 'CaptureUnconfiguredThemePresentationTests.testNameItWarningsSkipConfiguredPrefixes' started at 2026-11-29 14:22:58.924
Test Case 'CaptureUnconfiguredThemePresentationTests.testNameItWarningsSkipConfiguredPrefixes' passed (0.0 seconds)
Test Case 'CaptureUnconfiguredThemePresentationTests.testSnackWarnsEvenWithCaretAtEnd' started at 2026-11-29 14:22:58.924
Test Case 'CaptureUnconfiguredThemePresentationTests.testSnackWarnsEvenWithCaretAtEnd' passed (0.0 seconds)
Test Case 'CaptureUnconfiguredThemePresentationTests.testSpokenColorNamesConfigAndUnconfigured' started at 2026-11-29 14:22:58.925
Test Case 'CaptureUnconfiguredThemePresentationTests.testSpokenColorNamesConfigAndUnconfigured' passed (0.0 seconds)
Test Case 'CaptureUnconfiguredThemePresentationTests.testVisibleWarningsHoldBackConfiguredPrefixesWhileCaretIsAtEnd' started at 2026-11-29 14:22:58.925
Test Case 'CaptureUnconfiguredThemePresentationTests.testVisibleWarningsHoldBackConfiguredPrefixesWhileCaretIsAtEnd' passed (0.0 seconds)
Test Suite 'CaptureUnconfiguredThemePresentationTests' passed at 2026-11-29 14:22:58.925
	 Executed 5 tests, with 0 failures (0 unexpected) in 0.001 (0.001) seconds
Test Suite 'CaptureWordMotionTests' started at 2026-11-29 14:22:58.925
Test Case 'CaptureWordMotionTests.testBigWordBackwardAcrossCaptureSigils' started at 2026-11-29 14:22:58.925
Test Case 'CaptureWordMotionTests.testBigWordBackwardAcrossCaptureSigils' passed (0.0 seconds)
Test Case 'CaptureWordMotionTests.testBigWordForwardAcrossCaptureSigils' started at 2026-11-29 14:22:58.925
Test Case 'CaptureWordMotionTests.testBigWordForwardAcrossCaptureSigils' passed (0.0 seconds)
Test Case 'CaptureWordMotionTests.testBracketsArePunctuationWords' started at 2026-11-29 14:22:58.925
Test Case 'CaptureWordMotionTests.testBracketsArePunctuationWords' passed (0.0 seconds)
Test Case 'CaptureWordMotionTests.testCJKAndHiraganaAreSeparateClasses' started at 2026-11-29 14:22:58.925
Test Case 'CaptureWordMotionTests.testCJKAndHiraganaAreSeparateClasses' passed (0.0 seconds)
Test Case 'CaptureWordMotionTests.testCRLFCountsAsOneCharacter' started at 2026-11-29 14:22:58.926
Test Case 'CaptureWordMotionTests.testCRLFCountsAsOneCharacter' passed (0.0 seconds)
Test Case 'CaptureWordMotionTests.testCombiningMarkStaysWithBaseUnderscoreIsKeyword' started at 2026-11-29 14:22:58.926
Test Case 'CaptureWordMotionTests.testCombiningMarkStaysWithBaseUnderscoreIsKeyword' passed (0.0 seconds)
Test Case 'CaptureWordMotionTests.testEmojiIsItsOwnWord' started at 2026-11-29 14:22:58.926
Test Case 'CaptureWordMotionTests.testEmojiIsItsOwnWord' passed (0.0 seconds)
Test Case 'CaptureWordMotionTests.testEmptyLineIsAStop' started at 2026-11-29 14:22:58.926
Test Case 'CaptureWordMotionTests.testEmptyLineIsAStop' passed (0.0 seconds)
Test Case 'CaptureWordMotionTests.testInvalidInputReturnsNil' started at 2026-11-29 14:22:58.926
Test Case 'CaptureWordMotionTests.testInvalidInputReturnsNil' passed (0.0 seconds)
Test Case 'CaptureWordMotionTests.testSelectionCollapsesFromItsMovingEdge' started at 2026-11-29 14:22:58.926
Test Case 'CaptureWordMotionTests.testSelectionCollapsesFromItsMovingEdge' passed (0.0 seconds)
Test Case 'CaptureWordMotionTests.testSmallWordBackwardSplitsSigils' started at 2026-11-29 14:22:58.926
Test Case 'CaptureWordMotionTests.testSmallWordBackwardSplitsSigils' passed (0.1 seconds)
Test Case 'CaptureWordMotionTests.testSmallWordForwardSplitsSigils' started at 2026-11-29 14:22:59.027
Test Case 'CaptureWordMotionTests.testSmallWordForwardSplitsSigils' passed (0.0 seconds)
Test Case 'CaptureWordMotionTests.testSpacesOnlyLineIsNotAStop' started at 2026-11-29 14:22:59.027
Test Case 'CaptureWordMotionTests.testSpacesOnlyLineIsNotAStop' passed (0.0 seconds)
Test Case 'CaptureWordMotionTests.testTrailingNewlineAndEdges' started at 2026-11-29 14:22:59.027
Test Case 'CaptureWordMotionTests.testTrailingNewlineAndEdges' passed (0.0 seconds)
Test Suite 'CaptureWordMotionTests' passed at 2026-11-29 14:22:59.027
	 Executed 14 tests, with 0 failures (0 unexpected) in 0.102 (0.102) seconds
Test Suite 'CaptureWorkLogCompletionTests' started at 2026-11-29 14:22:59.027
Test Case 'CaptureWorkLogCompletionTests.testCloseLogSummarySpanStaysNeutral' started at 2026-11-29 14:22:59.027
Test Case 'CaptureWorkLogCompletionTests.testCloseLogSummarySpanStaysNeutral' passed (0.0 seconds)
Test Case 'CaptureWorkLogCompletionTests.testWorkLogCandidateWithoutUsageDecodesAdditively' started at 2026-11-29 14:22:59.027
Test Case 'CaptureWorkLogCompletionTests.testWorkLogCandidateWithoutUsageDecodesAdditively' passed (0.0 seconds)
Test Case 'CaptureWorkLogCompletionTests.testWorkLogFixtureDecodesContextWithoutSelection' started at 2026-11-29 14:22:59.028
Test Case 'CaptureWorkLogCompletionTests.testWorkLogFixtureDecodesContextWithoutSelection' passed (0.0 seconds)
Test Case 'CaptureWorkLogCompletionTests.testWorkLogRowWithoutStampShowsCountOnly' started at 2026-11-29 14:22:59.028
Test Case 'CaptureWorkLogCompletionTests.testWorkLogRowWithoutStampShowsCountOnly' passed (0.0 seconds)
Test Case 'CaptureWorkLogCompletionTests.testWorkLogRowsRenderNeutralHistoryWithCountAndAge' started at 2026-11-29 14:22:59.028
Test Case 'CaptureWorkLogCompletionTests.testWorkLogRowsRenderNeutralHistoryWithCountAndAge' passed (0.001 seconds)
Test Suite 'CaptureWorkLogCompletionTests' passed at 2026-11-29 14:22:59.029
	 Executed 5 tests, with 0 failures (0 unexpected) in 0.001 (0.001) seconds
Test Suite 'CompletionRowContentTests' started at 2026-11-29 14:22:59.029
Test Case 'CompletionRowContentTests.testActiveTaskCurrentPomodoroBadgeNamesNowAndTimeRange' started at 2026-11-29 14:22:59.029
Test Case 'CompletionRowContentTests.testActiveTaskCurrentPomodoroBadgeNamesNowAndTimeRange' passed (0.0 seconds)
Test Case 'CompletionRowContentTests.testActiveTaskInProgressRowUsesDistinctGlyphAndTint' started at 2026-11-29 14:22:59.029
Test Case 'CompletionRowContentTests.testActiveTaskInProgressRowUsesDistinctGlyphAndTint' passed (0.0 seconds)
Test Case 'CompletionRowContentTests.testActiveTaskQueuedNextRowShowsTaskTextRouteBlockAndPomodoroBadge' started at 2026-11-29 14:22:59.029
Test Case 'CompletionRowContentTests.testActiveTaskQueuedNextRowShowsTaskTextRouteBlockAndPomodoroBadge' passed (0.0 seconds)
Test Case 'CompletionRowContentTests.testActiveTaskRowCarriesNoNowBadge' started at 2026-11-29 14:22:59.029
Test Case 'CompletionRowContentTests.testActiveTaskRowCarriesNoNowBadge' passed (0.0 seconds)
Test Case 'CompletionRowContentTests.testActiveTaskUnnamedPlaceholderBadgeReadsPlanned' started at 2026-11-29 14:22:59.029
Test Case 'CompletionRowContentTests.testActiveTaskUnnamedPlaceholderBadgeReadsPlanned' passed (0.0 seconds)
Test Case 'CompletionRowContentTests.testActiveTaskWithoutNowOmitsNowBadge' started at 2026-11-29 14:22:59.029
Test Case 'CompletionRowContentTests.testActiveTaskWithoutNowOmitsNowBadge' passed (0.0 seconds)
Test Case 'CompletionRowContentTests.testCompletionContextParsesAllWireValuesAndRejectsUnknown' started at 2026-11-29 14:22:59.030
Test Case 'CompletionRowContentTests.testCompletionContextParsesAllWireValuesAndRejectsUnknown' passed (0.0 seconds)
Test Case 'CompletionRowContentTests.testDependencyPlainLinkRowsShowReplacementBadges' started at 2026-11-29 14:22:59.030
Test Case 'CompletionRowContentTests.testDependencyPlainLinkRowsShowReplacementBadges' passed (0.0 seconds)
Test Case 'CompletionRowContentTests.testDirectiveAndTemplateSlotSpansMapToSemanticCategories' started at 2026-11-29 14:22:59.030
Test Case 'CompletionRowContentTests.testDirectiveAndTemplateSlotSpansMapToSemanticCategories' passed (0.0 seconds)
Test Case 'CompletionRowContentTests.testDirectiveRowShowsTokenNameSummaryDetailAndDisabledReason' started at 2026-11-29 14:22:59.030
Test Case 'CompletionRowContentTests.testDirectiveRowShowsTokenNameSummaryDetailAndDisabledReason' passed (0.0 seconds)
Test Case 'CompletionRowContentTests.testDrawerContextMarksNewAndRefusedRows' started at 2026-11-29 14:22:59.030
Test Case 'CompletionRowContentTests.testDrawerContextMarksNewAndRefusedRows' passed (0.0 seconds)
Test Case 'CompletionRowContentTests.testDrawerContextShowsTitleAndBobDetailNotASwiftCount' started at 2026-11-29 14:22:59.030
Test Case 'CompletionRowContentTests.testDrawerContextShowsTitleAndBobDetailNotASwiftCount' passed (0.0 seconds)
Test Case 'CompletionRowContentTests.testDrawerContextWithoutDetailShowsNoCountAtAll' started at 2026-11-29 14:22:59.030
Test Case 'CompletionRowContentTests.testDrawerContextWithoutDetailShowsNoCountAtAll' passed (0.0 seconds)
Test Case 'CompletionRowContentTests.testDrawerSpanTakesTheSectionColorFamilyAndTheRetiredSpanIsNeutral' started at 2026-11-29 14:22:59.030
Test Case 'CompletionRowContentTests.testDrawerSpanTakesTheSectionColorFamilyAndTheRetiredSpanIsNeutral' passed (0.0 seconds)
Test Case 'CompletionRowContentTests.testEmptyQueryProducesNoMatchRange' started at 2026-11-29 14:22:59.030
Test Case 'CompletionRowContentTests.testEmptyQueryProducesNoMatchRange' passed (0.0 seconds)
Test Case 'CompletionRowContentTests.testEnabledDirectiveRowOmitsDisabledStyling' started at 2026-11-29 14:22:59.030
Test Case 'CompletionRowContentTests.testEnabledDirectiveRowOmitsDisabledStyling' passed (0.0 seconds)
Test Case 'CompletionRowContentTests.testHiddenGhostHintReadsTypeHiddenFromRecent' started at 2026-11-29 14:22:59.031
Test Case 'CompletionRowContentTests.testHiddenGhostHintReadsTypeHiddenFromRecent' passed (0.0 seconds)
Test Case 'CompletionRowContentTests.testHistoryRowDoesNotAddUnconfiguredCreateBadge' started at 2026-11-29 14:22:59.031
Test Case 'CompletionRowContentTests.testHistoryRowDoesNotAddUnconfiguredCreateBadge' passed (0.1 seconds)
Test Case 'CompletionRowContentTests.testHistoryRowWithoutUsageReadsYourTypeNeverUsed' started at 2026-11-29 14:22:59.131
Test Case 'CompletionRowContentTests.testHistoryRowWithoutUsageReadsYourTypeNeverUsed' passed (0.0 seconds)
Test Case 'CompletionRowContentTests.testMatchRangeIsCaseInsensitive' started at 2026-11-29 14:22:59.131
Test Case 'CompletionRowContentTests.testMatchRangeIsCaseInsensitive' passed (0.0 seconds)
Test Case 'CompletionRowContentTests.testMergeInSpansUseArrowAndRouteColorFamilies' started at 2026-11-29 14:22:59.131
Test Case 'CompletionRowContentTests.testMergeInSpansUseArrowAndRouteColorFamilies' passed (0.0 seconds)
Test Case 'CompletionRowContentTests.testMiddleTruncatedPathCollapsesDirectoryEntirelyWhenBudgetIsTiny' started at 2026-11-29 14:22:59.131
Test Case 'CompletionRowContentTests.testMiddleTruncatedPathCollapsesDirectoryEntirelyWhenBudgetIsTiny' passed (0.0 seconds)
Test Case 'CompletionRowContentTests.testMiddleTruncatedPathHandlesDegenerateTinyBudget' started at 2026-11-29 14:22:59.132
Test Case 'CompletionRowContentTests.testMiddleTruncatedPathHandlesDegenerateTinyBudget' passed (0.0 seconds)
Test Case 'CompletionRowContentTests.testMiddleTruncatedPathPreservesBasenameAndCollapsesDirectory' started at 2026-11-29 14:22:59.132
Test Case 'CompletionRowContentTests.testMiddleTruncatedPathPreservesBasenameAndCollapsesDirectory' passed (0.0 seconds)
Test Case 'CompletionRowContentTests.testMiddleTruncatedPathReturnsInputUnchangedWhenWithinBudget' started at 2026-11-29 14:22:59.132
Test Case 'CompletionRowContentTests.testMiddleTruncatedPathReturnsInputUnchangedWhenWithinBudget' passed (0.0 seconds)
Test Case 'CompletionRowContentTests.testMiddleTruncatedPathShowsOneDirectoryCharacterWhenBudgetAllowsExactlyOne' started at 2026-11-29 14:22:59.132
Test Case 'CompletionRowContentTests.testMiddleTruncatedPathShowsOneDirectoryCharacterWhenBudgetAllowsExactlyOne' passed (0.0 seconds)
Test Case 'CompletionRowContentTests.testMiddleTruncatedPathTruncatesBasenameItselfWhenLongerThanBudget' started at 2026-11-29 14:22:59.132
Test Case 'CompletionRowContentTests.testMiddleTruncatedPathTruncatesBasenameItselfWhenLongerThanBudget' passed (0.0 seconds)
Test Case 'CompletionRowContentTests.testMiddleTruncatedPathWithoutSlashFallsBackToPlainMiddleTruncation' started at 2026-11-29 14:22:59.132
Test Case 'CompletionRowContentTests.testMiddleTruncatedPathWithoutSlashFallsBackToPlainMiddleTruncation' passed (0.0 seconds)
Test Case 'CompletionRowContentTests.testNamedStartSpansReadAsTwoTones' started at 2026-11-29 14:22:59.132
Test Case 'CompletionRowContentTests.testNamedStartSpansReadAsTwoTones' passed (0.0 seconds)
Test Case 'CompletionRowContentTests.testNotebookSectionBulletFallbackKeepsSectionAndCreateSemantics' started at 2026-11-29 14:22:59.132
Test Case 'CompletionRowContentTests.testNotebookSectionBulletFallbackKeepsSectionAndCreateSemantics' passed (0.0 seconds)
Test Case 'CompletionRowContentTests.testOrdinaryTasksKeepTheirPickerSymbols' started at 2026-11-29 14:22:59.133
Test Case 'CompletionRowContentTests.testOrdinaryTasksKeepTheirPickerSymbols' passed (0.0 seconds)
Test Case 'CompletionRowContentTests.testOverrideCompleteFixtureDecodesKeepsLedgerAndRunning' started at 2026-11-29 14:22:59.133
Test Case 'CompletionRowContentTests.testOverrideCompleteFixtureDecodesKeepsLedgerAndRunning' passed (0.001 seconds)
Test Case 'CompletionRowContentTests.testOverrideCompleteFreshFixtureDecodesFreshLedger' started at 2026-11-29 14:22:59.133
Test Case 'CompletionRowContentTests.testOverrideCompleteFreshFixtureDecodesFreshLedger' passed (0.0 seconds)
Test Case 'CompletionRowContentTests.testPastSegmentRowsKeepBobsSuffixAndResolvedTimelineDetails' started at 2026-11-29 14:22:59.134
Test Case 'CompletionRowContentTests.testPastSegmentRowsKeepBobsSuffixAndResolvedTimelineDetails' passed (0.0 seconds)
Test Case 'CompletionRowContentTests.testPomodoroBlockIDContextUsesItsOwnLabel' started at 2026-11-29 14:22:59.134
Test Case 'CompletionRowContentTests.testPomodoroBlockIDContextUsesItsOwnLabel' passed (0.1 seconds)
Test Case 'CompletionRowContentTests.testPomodoroNameCreationRowUsesTimerPlusAndCreateAffordance' started at 2026-11-29 14:22:59.234
Test Case 'CompletionRowContentTests.testPomodoroNameCreationRowUsesTimerPlusAndCreateAffordance' passed (0.0 seconds)
Test Case 'CompletionRowContentTests.testPomodoroNameNameableRowUsesPriorityCategoryAndNameItBadge' started at 2026-11-29 14:22:59.235
Test Case 'CompletionRowContentTests.testPomodoroNameNameableRowUsesPriorityCategoryAndNameItBadge' passed (0.0 seconds)
Test Case 'CompletionRowContentTests.testPomodoroNameNamedRowIgnoresAbsentCreatesPomodoro' started at 2026-11-29 14:22:59.235
Test Case 'CompletionRowContentTests.testPomodoroNameNamedRowIgnoresAbsentCreatesPomodoro' passed (0.0 seconds)
Test Case 'CompletionRowContentTests.testPomodoroNameSelectableRowShowsNameTimeAndCurrentDuplicateBadges' started at 2026-11-29 14:22:59.235
Test Case 'CompletionRowContentTests.testPomodoroNameSelectableRowShowsNameTimeAndCurrentDuplicateBadges' passed (0.0 seconds)
Test Case 'CompletionRowContentTests.testPomodoroNameUnnamedTimedRowUsesTimeRangeAsPrimary' started at 2026-11-29 14:22:59.235
Test Case 'CompletionRowContentTests.testPomodoroNameUnnamedTimedRowUsesTimeRangeAsPrimary' passed (0.0 seconds)
Test Case 'CompletionRowContentTests.testPomodoroStartNameAgainRowNamesCompletedSessionWithEnDashRange' started at 2026-11-29 14:22:59.235
Test Case 'CompletionRowContentTests.testPomodoroStartNameAgainRowNamesCompletedSessionWithEnDashRange' passed (0.0 seconds)
Test Case 'CompletionRowContentTests.testPomodoroStartNameItRowKeepsPriorityAndNameItBadge' started at 2026-11-29 14:22:59.235
Test Case 'CompletionRowContentTests.testPomodoroStartNameItRowKeepsPriorityAndNameItBadge' passed (0.0 seconds)
Test Case 'CompletionRowContentTests.testPomodoroStartNameNewRowCreatesAndStarts' started at 2026-11-29 14:22:59.235
Test Case 'CompletionRowContentTests.testPomodoroStartNameNewRowCreatesAndStarts' passed (0.0 seconds)
Test Case 'CompletionRowContentTests.testPomodoroStartNameNextUpRowLeadsWithNextAndSingularLink' started at 2026-11-29 14:22:59.235
Test Case 'CompletionRowContentTests.testPomodoroStartNameNextUpRowLeadsWithNextAndSingularLink' passed (0.0 seconds)
Test Case 'CompletionRowContentTests.testPomodoroStartNameOpenRowUnderFreshOverrideKeepsDiscoveryText' started at 2026-11-29 14:22:59.236
Test Case 'CompletionRowContentTests.testPomodoroStartNameOpenRowUnderFreshOverrideKeepsDiscoveryText' passed (0.0 seconds)
Test Case 'CompletionRowContentTests.testPomodoroStartNameOpenRowUnderKeepsOverrideTakesOverLedger' started at 2026-11-29 14:22:59.236
Test Case 'CompletionRowContentTests.testPomodoroStartNameOpenRowUnderKeepsOverrideTakesOverLedger' passed (0.0 seconds)
Test Case 'CompletionRowContentTests.testPomodoroStartNameOpenRowWithoutRunningKeepsDiscoveryText' started at 2026-11-29 14:22:59.236
Test Case 'CompletionRowContentTests.testPomodoroStartNameOpenRowWithoutRunningKeepsDiscoveryText' passed (0.0 seconds)
Test Case 'CompletionRowContentTests.testPomodoroStartNamePlannedRowUsesPluralLinks' started at 2026-11-29 14:22:59.236
Test Case 'CompletionRowContentTests.testPomodoroStartNamePlannedRowUsesPluralLinks' passed (0.0 seconds)
Test Case 'CompletionRowContentTests.testPomodoroStartNameRunningRowTeachesOverrideRestart' started at 2026-11-29 14:22:59.236
Test Case 'CompletionRowContentTests.testPomodoroStartNameRunningRowTeachesOverrideRestart' passed (0.0 seconds)
Test Case 'CompletionRowContentTests.testPomodoroStartNameRunningRowUnderFreshOverrideRestarts' started at 2026-11-29 14:22:59.236
Test Case 'CompletionRowContentTests.testPomodoroStartNameRunningRowUnderFreshOverrideRestarts' passed (0.0 seconds)
Test Case 'CompletionRowContentTests.testPomodoroStartNameRunningRowUnderKeepsOverrideTeachesSwap' started at 2026-11-29 14:22:59.236
Test Case 'CompletionRowContentTests.testPomodoroStartNameRunningRowUnderKeepsOverrideTeachesSwap' passed (0.0 seconds)
Test Case 'CompletionRowContentTests.testProjectNoteModifierOnOrdinaryBlockIDsIsAbsent' started at 2026-11-29 14:22:59.236
Test Case 'CompletionRowContentTests.testProjectNoteModifierOnOrdinaryBlockIDsIsAbsent' passed (0.0 seconds)
Test Case 'CompletionRowContentTests.testProjectNoteSpanModifierDecodesTolerantly' started at 2026-11-29 14:22:59.236
Test Case 'CompletionRowContentTests.testProjectNoteSpanModifierDecodesTolerantly' passed (0.0 seconds)
Test Case 'CompletionRowContentTests.testProjectNoteSpansPaintTheManilaChipPalette' started at 2026-11-29 14:22:59.237
Test Case 'CompletionRowContentTests.testProjectNoteSpansPaintTheManilaChipPalette' passed (0.0 seconds)
Test Case 'CompletionRowContentTests.testProjectTaskBlockIDContextUsesBlockIDLabel' started at 2026-11-29 14:22:59.237
Test Case 'CompletionRowContentTests.testProjectTaskBlockIDContextUsesBlockIDLabel' passed (0.1 seconds)
Test Case 'CompletionRowContentTests.testRecentPomodoroThemeShowsBobHueAndCanRenderHiddenUndoState' started at 2026-11-29 14:22:59.337
Test Case 'CompletionRowContentTests.testRecentPomodoroThemeShowsBobHueAndCanRenderHiddenUndoState' passed (0.001 seconds)
Test Case 'CompletionRowContentTests.testRecordFieldRowsSurfaceRequiredDefaultAndListBadges' started at 2026-11-29 14:22:59.338
Test Case 'CompletionRowContentTests.testRecordFieldRowsSurfaceRequiredDefaultAndListBadges' passed (0.001 seconds)
Test Case 'CompletionRowContentTests.testRecordSpansMapToRecordSemanticCategoriesAndUnknownStaysNeutral' started at 2026-11-29 14:22:59.339
Test Case 'CompletionRowContentTests.testRecordSpansMapToRecordSemanticCategoriesAndUnknownStaysNeutral' passed (0.0 seconds)
Test Case 'CompletionRowContentTests.testRecordTargetRowsShowTitleStatusAndRoute' started at 2026-11-29 14:22:59.339
Test Case 'CompletionRowContentTests.testRecordTargetRowsShowTitleStatusAndRoute' passed (0.001 seconds)
Test Case 'CompletionRowContentTests.testRecordValueRowsUseDisplayText' started at 2026-11-29 14:22:59.339
Test Case 'CompletionRowContentTests.testRecordValueRowsUseDisplayText' passed (0.0 seconds)
Test Case 'CompletionRowContentTests.testRefTaskKindDrawsTheBookSymbolInEveryTaskPicker' started at 2026-11-29 14:22:59.340
Test Case 'CompletionRowContentTests.testRefTaskKindDrawsTheBookSymbolInEveryTaskPicker' passed (0.0 seconds)
Test Case 'CompletionRowContentTests.testRefTaskKindLeavesNonTaskPickersAlone' started at 2026-11-29 14:22:59.340
Test Case 'CompletionRowContentTests.testRefTaskKindLeavesNonTaskPickersAlone' passed (0.0 seconds)
Test Case 'CompletionRowContentTests.testRelationLabelRowUsesMatchCount' started at 2026-11-29 14:22:59.340
Test Case 'CompletionRowContentTests.testRelationLabelRowUsesMatchCount' passed (0.0 seconds)
Test Case 'CompletionRowContentTests.testRelationLabelSuccessorCandidateGetsOffersCapsule' started at 2026-11-29 14:22:59.340
Test Case 'CompletionRowContentTests.testRelationLabelSuccessorCandidateGetsOffersCapsule' passed (0.1 seconds)
Test Case 'CompletionRowContentTests.testRelationSuccessorOfferSpanUsesItsOwnItalicTint' started at 2026-11-29 14:22:59.440
Test Case 'CompletionRowContentTests.testRelationSuccessorOfferSpanUsesItsOwnItalicTint' passed (0.1 seconds)
Test Case 'CompletionRowContentTests.testRelationTieRowsShowTieBadges' started at 2026-11-29 14:22:59.541
Test Case 'CompletionRowContentTests.testRelationTieRowsShowTieBadges' passed (0.0 seconds)
Test Case 'CompletionRowContentTests.testRelationToRowShowsAlreadyLinkedAndPrerequisiteBadges' started at 2026-11-29 14:22:59.541
Test Case 'CompletionRowContentTests.testRelationToRowShowsAlreadyLinkedAndPrerequisiteBadges' passed (0.0 seconds)
Test Case 'CompletionRowContentTests.testRequirementMarkerHasItsOwnSemanticCategory' started at 2026-11-29 14:22:59.541
Test Case 'CompletionRowContentTests.testRequirementMarkerHasItsOwnSemanticCategory' passed (0.0 seconds)
Test Case 'CompletionRowContentTests.testRetiredNowTagContextFallsBackToNeutral' started at 2026-11-29 14:22:59.541
Test Case 'CompletionRowContentTests.testRetiredNowTagContextFallsBackToNeutral' passed (0.0 seconds)
Test Case 'CompletionRowContentTests.testRouteContextOmitsSecondaryWhenLabelMatchesPrimary' started at 2026-11-29 14:22:59.541
Test Case 'CompletionRowContentTests.testRouteContextOmitsSecondaryWhenLabelMatchesPrimary' passed (0.0 seconds)
Test Case 'CompletionRowContentTests.testRouteContextPrefersRouteAsPrimaryAndSurfacesLabelKindStatusAsSecondaryBadges' started at 2026-11-29 14:22:59.542
Test Case 'CompletionRowContentTests.testRouteContextPrefersRouteAsPrimaryAndSurfacesLabelKindStatusAsSecondaryBadges' passed (0.0 seconds)
Test Case 'CompletionRowContentTests.testRouteContextShowsTheMatchedAliasBesideTheCanonicalRoute' started at 2026-11-29 14:22:59.542
Test Case 'CompletionRowContentTests.testRouteContextShowsTheMatchedAliasBesideTheCanonicalRoute' passed (0.0 seconds)
Test Case 'CompletionRowContentTests.testRouteRecordRowsWithAlbumShowTitleOwnerAndSummary' started at 2026-11-29 14:22:59.542
Test Case 'CompletionRowContentTests.testRouteRecordRowsWithAlbumShowTitleOwnerAndSummary' passed (0.0 seconds)
Test Case 'CompletionRowContentTests.testRouteRecordRowsWithoutAlbumKeepLegacyLayout' started at 2026-11-29 14:22:59.542
Test Case 'CompletionRowContentTests.testRouteRecordRowsWithoutAlbumKeepLegacyLayout' passed (0.0 seconds)
Test Case 'CompletionRowContentTests.testRunningStartNameFixtureCarriesOverride' started at 2026-11-29 14:22:59.542
Test Case 'CompletionRowContentTests.testRunningStartNameFixtureCarriesOverride' passed (0.001 seconds)
Test Case 'CompletionRowContentTests.testSectionContextShowsTitleAndHeadingLevelBadge' started at 2026-11-29 14:22:59.543
Test Case 'CompletionRowContentTests.testSectionContextShowsTitleAndHeadingLevelBadge' passed (0.0 seconds)
Test Case 'CompletionRowContentTests.testSpanKindCategoriesCoverExistingCaptureMarkerAndWikilinkKinds' started at 2026-11-29 14:22:59.543
Test Case 'CompletionRowContentTests.testSpanKindCategoriesCoverExistingCaptureMarkerAndWikilinkKinds' passed (0.0 seconds)
Test Case 'CompletionRowContentTests.testSplitAndMergeContextsPresentBobPomodoroCandidates' started at 2026-11-29 14:22:59.543
Test Case 'CompletionRowContentTests.testSplitAndMergeContextsPresentBobPomodoroCandidates' passed (0.0 seconds)
Test Case 'CompletionRowContentTests.testTaskContextMissingBlockIDUsesAddIDPresentation' started at 2026-11-29 14:22:59.544
Test Case 'CompletionRowContentTests.testTaskContextMissingBlockIDUsesAddIDPresentation' passed (0.0 seconds)
Test Case 'CompletionRowContentTests.testTaskContextShowsTextSectionStatusAndBlockBadges' started at 2026-11-29 14:22:59.544
Test Case 'CompletionRowContentTests.testTaskContextShowsTextSectionStatusAndBlockBadges' passed (0.0 seconds)
Test Case 'CompletionRowContentTests.testTaskKindDecodesAdditivelyFromBobJSON' started at 2026-11-29 14:22:59.544
Test Case 'CompletionRowContentTests.testTaskKindDecodesAdditivelyFromBobJSON' passed (0.0 seconds)
Test Case 'CompletionRowContentTests.testTaskKindDefaultsToNilForOlderBob' started at 2026-11-29 14:22:59.544
Test Case 'CompletionRowContentTests.testTaskKindDefaultsToNilForOlderBob' passed (0.0 seconds)
Test Case 'CompletionRowContentTests.testTaskParentContextShowsParentTaskLabel' started at 2026-11-29 14:22:59.545
Test Case 'CompletionRowContentTests.testTaskParentContextShowsParentTaskLabel' passed (0.0 seconds)
Test Case 'CompletionRowContentTests.testUnconfiguredCreateRowAddsNotInYourTypesBadge' started at 2026-11-29 14:22:59.545
Test Case 'CompletionRowContentTests.testUnconfiguredCreateRowAddsNotInYourTypesBadge' passed (0.0 seconds)
Test Case 'CompletionRowContentTests.testUnknownContextFallsBackToNeutralCategoryAndReplacementText' started at 2026-11-29 14:22:59.545
Test Case 'CompletionRowContentTests.testUnknownContextFallsBackToNeutralCategoryAndReplacementText' passed (0.0 seconds)
Test Case 'CompletionRowContentTests.testUnknownProjectNoteModifierGetsNoRecoloringAndUnknownKindsStayNeutral' started at 2026-11-29 14:22:59.545
Test Case 'CompletionRowContentTests.testUnknownProjectNoteModifierGetsNoRecoloringAndUnknownKindsStayNeutral' passed (0.0 seconds)
Test Case 'CompletionRowContentTests.testUnnamedFreshOverrideCompleteFixtureDecodesHomesAndStatus' started at 2026-11-29 14:22:59.545
Test Case 'CompletionRowContentTests.testUnnamedFreshOverrideCompleteFixtureDecodesHomesAndStatus' passed (0.0 seconds)
Test Case 'CompletionRowContentTests.testUnnamedOverrideCompleteFixtureDecodesHomesAndKeepsLedgerStatus' started at 2026-11-29 14:22:59.546
Test Case 'CompletionRowContentTests.testUnnamedOverrideCompleteFixtureDecodesHomesAndKeepsLedgerStatus' passed (0.0 seconds)
Test Case 'CompletionRowContentTests.testWikilinkBlockContextShowsBlockIDAndPreviewBadge' started at 2026-11-29 14:22:59.546
Test Case 'CompletionRowContentTests.testWikilinkBlockContextShowsBlockIDAndPreviewBadge' passed (0.0 seconds)
Test Case 'CompletionRowContentTests.testWikilinkHeadingContextShowsHeadingTextAndLevelBadge' started at 2026-11-29 14:22:59.546
Test Case 'CompletionRowContentTests.testWikilinkHeadingContextShowsHeadingTextAndLevelBadge' passed (0.0 seconds)
Test Case 'CompletionRowContentTests.testWikilinkNoteContextFallsBackToNameWithoutAlias' started at 2026-11-29 14:22:59.546
Test Case 'CompletionRowContentTests.testWikilinkNoteContextFallsBackToNameWithoutAlias' passed (0.0 seconds)
Test Case 'CompletionRowContentTests.testWikilinkNoteContextPrefersAliasAsPrimaryAndFlagsAliasBadge' started at 2026-11-29 14:22:59.547
Test Case 'CompletionRowContentTests.testWikilinkNoteContextPrefersAliasAsPrimaryAndFlagsAliasBadge' passed (0.0 seconds)
Test Suite 'CompletionRowContentTests' passed at 2026-11-29 14:22:59.547
	 Executed 92 tests, with 0 failures (0 unexpected) in 0.517 (0.517) seconds
Test Suite 'DependencyDecodingTests' started at 2026-11-29 14:22:59.547
Test Case 'DependencyDecodingTests.testBlockedTaskCandidateAndPickerSourceDecode' started at 2026-11-29 14:22:59.547
Test Case 'DependencyDecodingTests.testBlockedTaskCandidateAndPickerSourceDecode' passed (0.0 seconds)
Test Case 'DependencyDecodingTests.testBlockedTaskContextAndSpans' started at 2026-11-29 14:22:59.547
Test Case 'DependencyDecodingTests.testBlockedTaskContextAndSpans' passed (0.0 seconds)
Test Case 'DependencyDecodingTests.testBlockedTaskIDReplacementDecodes' started at 2026-11-29 14:22:59.547
Test Case 'DependencyDecodingTests.testBlockedTaskIDReplacementDecodes' passed (0.0 seconds)
Test Case 'DependencyDecodingTests.testBlockedTaskNeedStatus' started at 2026-11-29 14:22:59.548
Test Case 'DependencyDecodingTests.testBlockedTaskNeedStatus' passed (0.0 seconds)
Test Case 'DependencyDecodingTests.testCaptureHideWarningAndHidesDecode' started at 2026-11-29 14:22:59.548
Test Case 'DependencyDecodingTests.testCaptureHideWarningAndHidesDecode' passed (0.101 seconds)
Test Case 'DependencyDecodingTests.testCapturePreviewDecodesBlockedUpdatesConsumptionAndRemovedSession' started at 2026-11-29 14:22:59.648
Test Case 'DependencyDecodingTests.testCapturePreviewDecodesBlockedUpdatesConsumptionAndRemovedSession' passed (0.001 seconds)
Test Case 'DependencyDecodingTests.testDependencyAndPlainLinkErrorDecodesCode' started at 2026-11-29 14:22:59.649
Test Case 'DependencyDecodingTests.testDependencyAndPlainLinkErrorDecodesCode' passed (0.1 seconds)
Test Case 'DependencyDecodingTests.testDependencyNeedStatus' started at 2026-11-29 14:22:59.750
Test Case 'DependencyDecodingTests.testDependencyNeedStatus' passed (0.0 seconds)
Test Case 'DependencyDecodingTests.testDependencySourceStrings' started at 2026-11-29 14:22:59.750
Test Case 'DependencyDecodingTests.testDependencySourceStrings' passed (0.0 seconds)
Test Case 'DependencyDecodingTests.testDependencySpansHighlight' started at 2026-11-29 14:22:59.750
Test Case 'DependencyDecodingTests.testDependencySpansHighlight' passed (0.0 seconds)
Test Case 'DependencyDecodingTests.testDependencyUpdateDecodes' started at 2026-11-29 14:22:59.750
Test Case 'DependencyDecodingTests.testDependencyUpdateDecodes' passed (0.0 seconds)
Test Case 'DependencyDecodingTests.testDependencyUpdateHeadlineForExistingDependent' started at 2026-11-29 14:22:59.750
Test Case 'DependencyDecodingTests.testDependencyUpdateHeadlineForExistingDependent' passed (0.0 seconds)
Test Case 'DependencyDecodingTests.testDependencyUpdatesFallBackToLegacySingularSummary' started at 2026-11-29 14:22:59.750
Test Case 'DependencyDecodingTests.testDependencyUpdatesFallBackToLegacySingularSummary' passed (0.1 seconds)
Test Case 'DependencyDecodingTests.testExistingOwnerCompleteFixtureDecodesTextAndThisNote' started at 2026-11-29 14:22:59.851
Test Case 'DependencyDecodingTests.testExistingOwnerCompleteFixtureDecodesTextAndThisNote' passed (0.001 seconds)
Test Case 'DependencyDecodingTests.testParseTargetFixtureDecodesRelationshipMarkers' started at 2026-11-29 14:22:59.852
Test Case 'DependencyDecodingTests.testParseTargetFixtureDecodesRelationshipMarkers' passed (0.0 seconds)
Test Case 'DependencyDecodingTests.testPlainLinkDecodesOnDependencyCandidates' started at 2026-11-29 14:22:59.853
Test Case 'DependencyDecodingTests.testPlainLinkDecodesOnDependencyCandidates' passed (0.001 seconds)
Test Case 'DependencyDecodingTests.testPrerequisiteAlreadyPresentAndPreviousStatusDecodeAdditively' started at 2026-11-29 14:22:59.854
Test Case 'DependencyDecodingTests.testPrerequisiteAlreadyPresentAndPreviousStatusDecodeAdditively' passed (0.0 seconds)
Test Case 'DependencyDecodingTests.testRealBobBlockedTaskFixturesDecode' started at 2026-11-29 14:22:59.854
Test Case 'DependencyDecodingTests.testRealBobBlockedTaskFixturesDecode' passed (0.004 seconds)
Test Case 'DependencyDecodingTests.testRelationCandidateAndPickerSourceDecode' started at 2026-11-29 14:22:59.858
Test Case 'DependencyDecodingTests.testRelationCandidateAndPickerSourceDecode' passed (0.0 seconds)
Test Case 'DependencyDecodingTests.testRelationCompletionFixtureDecodesOwnerAndFlags' started at 2026-11-29 14:22:59.858
Test Case 'DependencyDecodingTests.testRelationCompletionFixtureDecodesOwnerAndFlags' passed (0.003 seconds)
Test Case 'DependencyDecodingTests.testRelationGrammarDecodesTolerantly' started at 2026-11-29 14:22:59.861
Test Case 'DependencyDecodingTests.testRelationGrammarDecodesTolerantly' passed (0.101 seconds)
Test Case 'DependencyDecodingTests.testRelationLabelCandidateCountAndTypedDecode' started at 2026-11-29 14:22:59.962
Test Case 'DependencyDecodingTests.testRelationLabelCandidateCountAndTypedDecode' passed (0.001 seconds)
Test Case 'DependencyDecodingTests.testRelationLabelVocabularyFieldsDecode' started at 2026-11-29 14:22:59.962
Test Case 'DependencyDecodingTests.testRelationLabelVocabularyFieldsDecode' passed (0.001 seconds)
Test Case 'DependencyDecodingTests.testRelationLabelsListDecode' started at 2026-11-29 14:22:59.963
Test Case 'DependencyDecodingTests.testRelationLabelsListDecode' passed (0.001 seconds)
Test Case 'DependencyDecodingTests.testRelationNeedStatusAndSpans' started at 2026-11-29 14:22:59.964
Test Case 'DependencyDecodingTests.testRelationNeedStatusAndSpans' passed (0.0 seconds)
Test Case 'DependencyDecodingTests.testRelationParseAndTaskIDFixturesDecode' started at 2026-11-29 14:22:59.964
Test Case 'DependencyDecodingTests.testRelationParseAndTaskIDFixturesDecode' passed (0.001 seconds)
Test Case 'DependencyDecodingTests.testRelationParseMarkersDecodeRangesAndHidden' started at 2026-11-29 14:22:59.965
Test Case 'DependencyDecodingTests.testRelationParseMarkersDecodeRangesAndHidden' passed (0.001 seconds)
Test Case 'DependencyDecodingTests.testRelationRenameDryRunDecodes' started at 2026-11-29 14:22:59.966
Test Case 'DependencyDecodingTests.testRelationRenameDryRunDecodes' passed (0.002 seconds)
Test Case 'DependencyDecodingTests.testRelationUpdatesDecodeTolerantly' started at 2026-11-29 14:22:59.968
Test Case 'DependencyDecodingTests.testRelationUpdatesDecodeTolerantly' passed (0.001 seconds)
Test Case 'DependencyDecodingTests.testSubsumedRelationAndAbsorbedLinksDecode' started at 2026-11-29 14:22:59.968
Test Case 'DependencyDecodingTests.testSubsumedRelationAndAbsorbedLinksDecode' passed (0.001 seconds)
Test Case 'DependencyDecodingTests.testTaskIDNotePathSuccess' started at 2026-11-29 14:22:59.970
Test Case 'DependencyDecodingTests.testTaskIDNotePathSuccess' passed (0.1 seconds)
Test Case 'DependencyDecodingTests.testTaskIDRouteSuccessStillDecodes' started at 2026-11-29 14:23:00.070
Test Case 'DependencyDecodingTests.testTaskIDRouteSuccessStillDecodes' passed (0.0 seconds)
Test Case 'DependencyDecodingTests.testTieFieldsDecodeInBothDirections' started at 2026-11-29 14:23:00.071
Test Case 'DependencyDecodingTests.testTieFieldsDecodeInBothDirections' passed (0.002 seconds)
Test Suite 'DependencyDecodingTests' passed at 2026-11-29 14:23:00.073
	 Executed 33 tests, with 0 failures (0 unexpected) in 0.526 (0.526) seconds
Test Suite 'DependencyPickerPresentationTests' started at 2026-11-29 14:23:00.073
Test Case 'DependencyPickerPresentationTests.testActionLines' started at 2026-11-29 14:23:00.073
Test Case 'DependencyPickerPresentationTests.testActionLines' passed (0.002 seconds)
Test Case 'DependencyPickerPresentationTests.testAlreadyDependencyDuplicateKeyDedupes' started at 2026-11-29 14:23:00.075
Test Case 'DependencyPickerPresentationTests.testAlreadyDependencyDuplicateKeyDedupes' passed (0.002 seconds)
Test Case 'DependencyPickerPresentationTests.testBlocksDirectionUsesStarCopyAndAlreadyBlockedState' started at 2026-11-29 14:23:00.077
Test Case 'DependencyPickerPresentationTests.testBlocksDirectionUsesStarCopyAndAlreadyBlockedState' passed (0.001 seconds)
Test Case 'DependencyPickerPresentationTests.testBlocksOwnerlessHeader' started at 2026-11-29 14:23:00.078
Test Case 'DependencyPickerPresentationTests.testBlocksOwnerlessHeader' passed (0.0 seconds)
Test Case 'DependencyPickerPresentationTests.testCompletedHistoryIsSeparate' started at 2026-11-29 14:23:00.079
Test Case 'DependencyPickerPresentationTests.testCompletedHistoryIsSeparate' passed (0.002 seconds)
Test Case 'DependencyPickerPresentationTests.testDecodingDefaultsWhenKeysAbsent' started at 2026-11-29 14:23:00.081
Test Case 'DependencyPickerPresentationTests.testDecodingDefaultsWhenKeysAbsent' passed (0.1 seconds)
Test Case 'DependencyPickerPresentationTests.testDecodingReadsDependencyFields' started at 2026-11-29 14:23:00.181
Test Case 'DependencyPickerPresentationTests.testDecodingReadsDependencyFields' passed (0.001 seconds)
Test Case 'DependencyPickerPresentationTests.testDependencyContextRawValue' started at 2026-11-29 14:23:00.182
Test Case 'DependencyPickerPresentationTests.testDependencyContextRawValue' passed (0.0 seconds)
Test Case 'DependencyPickerPresentationTests.testDependencyInlineRowReadsAsPrerequisite' started at 2026-11-29 14:23:00.182
Test Case 'DependencyPickerPresentationTests.testDependencyInlineRowReadsAsPrerequisite' passed (0.0 seconds)
Test Case 'DependencyPickerPresentationTests.testDependencyOwnerDecodes' started at 2026-11-29 14:23:00.182
Test Case 'DependencyPickerPresentationTests.testDependencyOwnerDecodes' passed (0.0 seconds)
Test Case 'DependencyPickerPresentationTests.testDependencyPlainLinkCapsulesAndSummaries' started at 2026-11-29 14:23:00.183
Test Case 'DependencyPickerPresentationTests.testDependencyPlainLinkCapsulesAndSummaries' passed (0.001 seconds)
Test Case 'DependencyPickerPresentationTests.testDependencyResponseToleratesOlderBob' started at 2026-11-29 14:23:00.183
Test Case 'DependencyPickerPresentationTests.testDependencyResponseToleratesOlderBob' passed (0.0 seconds)
Test Case 'DependencyPickerPresentationTests.testExistingOwnerHeader' started at 2026-11-29 14:23:00.184
Test Case 'DependencyPickerPresentationTests.testExistingOwnerHeader' passed (0.0 seconds)
Test Case 'DependencyPickerPresentationTests.testFilterMatchesLocator' started at 2026-11-29 14:23:00.184
Test Case 'DependencyPickerPresentationTests.testFilterMatchesLocator' passed (0.002 seconds)
Test Case 'DependencyPickerPresentationTests.testFilterNoMatches' started at 2026-11-29 14:23:00.185
Test Case 'DependencyPickerPresentationTests.testFilterNoMatches' passed (0.002 seconds)
Test Case 'DependencyPickerPresentationTests.testFilterRanksTextFirst' started at 2026-11-29 14:23:00.187
Test Case 'DependencyPickerPresentationTests.testFilterRanksTextFirst' passed (0.001 seconds)
Test Case 'DependencyPickerPresentationTests.testGroupedSectionsFollowBobOrder' started at 2026-11-29 14:23:00.188
Test Case 'DependencyPickerPresentationTests.testGroupedSectionsFollowBobOrder' passed (0.001 seconds)
Test Case 'DependencyPickerPresentationTests.testGuardedRowChangesNothing' started at 2026-11-29 14:23:00.190
Test Case 'DependencyPickerPresentationTests.testGuardedRowChangesNothing' passed (0.001 seconds)
Test Case 'DependencyPickerPresentationTests.testHiddenRowsSortLastWithinSection' started at 2026-11-29 14:23:00.191
Test Case 'DependencyPickerPresentationTests.testHiddenRowsSortLastWithinSection' passed (0.001 seconds)
Test Case 'DependencyPickerPresentationTests.testIDLessRowOpensExactPathFlow' started at 2026-11-29 14:23:00.192
Test Case 'DependencyPickerPresentationTests.testIDLessRowOpensExactPathFlow' passed (0.001 seconds)
Test Case 'DependencyPickerPresentationTests.testIdentifiedRowInsertsBobReplacement' started at 2026-11-29 14:23:00.193
Test Case 'DependencyPickerPresentationTests.testIdentifiedRowInsertsBobReplacement' passed (0.001 seconds)
Test Case 'DependencyPickerPresentationTests.testNewTaskOwnerHeaderQuotesText' started at 2026-11-29 14:23:00.195
Test Case 'DependencyPickerPresentationTests.testNewTaskOwnerHeaderQuotesText' passed (0.0 seconds)
Test Case 'DependencyPickerPresentationTests.testOwnerlessHeaderPromptsForDependent' started at 2026-11-29 14:23:00.195
Test Case 'DependencyPickerPresentationTests.testOwnerlessHeaderPromptsForDependent' passed (0.0 seconds)
Test Case 'DependencyPickerPresentationTests.testRelationHeadersQuoteOwnerAndTeachFlip' started at 2026-11-29 14:23:00.195
Test Case 'DependencyPickerPresentationTests.testRelationHeadersQuoteOwnerAndTeachFlip' passed (0.0 seconds)
Test Case 'DependencyPickerPresentationTests.testRelationRowsBadgeAlreadyLinkedAndArchived' started at 2026-11-29 14:23:00.195
Test Case 'DependencyPickerPresentationTests.testRelationRowsBadgeAlreadyLinkedAndArchived' passed (0.001 seconds)
Test Case 'DependencyPickerPresentationTests.testRelationTieCapsulesAndSummaries' started at 2026-11-29 14:23:00.196
Test Case 'DependencyPickerPresentationTests.testRelationTieCapsulesAndSummaries' passed (0.001 seconds)
Test Case 'DependencyPickerPresentationTests.testRelationTieKeepsAlreadyLinkedChipAndShowsTieInSummary' started at 2026-11-29 14:23:00.196
Test Case 'DependencyPickerPresentationTests.testRelationTieKeepsAlreadyLinkedChipAndShowsTieInSummary' passed (0.0 seconds)
Test Case 'DependencyPickerPresentationTests.testThisNoteGroupRendersFirst' started at 2026-11-29 14:23:00.197
Test Case 'DependencyPickerPresentationTests.testThisNoteGroupRendersFirst' passed (0.101 seconds)
Test Suite 'DependencyPickerPresentationTests' passed at 2026-11-29 14:23:00.297
	 Executed 28 tests, with 0 failures (0 unexpected) in 0.224 (0.224) seconds
Test Suite 'EventTimeRailTests' started at 2026-11-29 14:23:00.297
Test Case 'EventTimeRailTests.testBlankReasonsOmitLabels' started at 2026-11-29 14:23:00.297
Test Case 'EventTimeRailTests.testBlankReasonsOmitLabels' passed (0.001 seconds)
Test Case 'EventTimeRailTests.testBothWingsFromReportedBounds' started at 2026-11-29 14:23:00.298
Test Case 'EventTimeRailTests.testBothWingsFromReportedBounds' passed (0.0 seconds)
Test Case 'EventTimeRailTests.testClockAndAnswerStates' started at 2026-11-29 14:23:00.299
Test Case 'EventTimeRailTests.testClockAndAnswerStates' passed (0.1 seconds)
Test Case 'EventTimeRailTests.testClockParsesMidnightEdges' started at 2026-11-29 14:23:00.399
Test Case 'EventTimeRailTests.testClockParsesMidnightEdges' passed (0.0 seconds)
Test Case 'EventTimeRailTests.testContentFromStructuredEffectiveFields' started at 2026-11-29 14:23:00.399
Test Case 'EventTimeRailTests.testContentFromStructuredEffectiveFields' passed (0.1 seconds)
Test Case 'EventTimeRailTests.testDegenerateBoundsStayFinite' started at 2026-11-29 14:23:00.500
Test Case 'EventTimeRailTests.testDegenerateBoundsStayFinite' passed (0.0 seconds)
Test Case 'EventTimeRailTests.testMidnightClippingLabels' started at 2026-11-29 14:23:00.500
Test Case 'EventTimeRailTests.testMidnightClippingLabels' passed (0.0 seconds)
Test Case 'EventTimeRailTests.testMissingMeetingFallsBack' started at 2026-11-29 14:23:00.500
Test Case 'EventTimeRailTests.testMissingMeetingFallsBack' passed (0.0 seconds)
Test Case 'EventTimeRailTests.testMissingMeetingHasNoGeometry' started at 2026-11-29 14:23:00.500
Test Case 'EventTimeRailTests.testMissingMeetingHasNoGeometry' passed (0.0 seconds)
Test Case 'EventTimeRailTests.testMissingOccupiedMeansNoWings' started at 2026-11-29 14:23:00.500
Test Case 'EventTimeRailTests.testMissingOccupiedMeansNoWings' passed (0.0 seconds)
Test Case 'EventTimeRailTests.testMissingReasonsOmitLabels' started at 2026-11-29 14:23:00.501
Test Case 'EventTimeRailTests.testMissingReasonsOmitLabels' passed (0.0 seconds)
Test Case 'EventTimeRailTests.testSingleTrailingWing' started at 2026-11-29 14:23:00.501
Test Case 'EventTimeRailTests.testSingleTrailingWing' passed (0.0 seconds)
Test Case 'EventTimeRailTests.testUnknownHueDegradesNeutrally' started at 2026-11-29 14:23:00.501
Test Case 'EventTimeRailTests.testUnknownHueDegradesNeutrally' passed (0.0 seconds)
Test Case 'EventTimeRailTests.testViewMathNeverGoesNegativeOrNaN' started at 2026-11-29 14:23:00.501
Test Case 'EventTimeRailTests.testViewMathNeverGoesNegativeOrNaN' passed (0.0 seconds)
Test Case 'EventTimeRailTests.testWingsActivateAroundNow' started at 2026-11-29 14:23:00.501
Test Case 'EventTimeRailTests.testWingsActivateAroundNow' passed (0.0 seconds)
Test Case 'EventTimeRailTests.testZeroWingsWithoutBuffer' started at 2026-11-29 14:23:00.501
Test Case 'EventTimeRailTests.testZeroWingsWithoutBuffer' passed (0.0 seconds)
Test Suite 'EventTimeRailTests' passed at 2026-11-29 14:23:00.502
	 Executed 16 tests, with 0 failures (0 unexpected) in 0.204 (0.204) seconds
Test Suite 'FuzzyMatcherTests' started at 2026-11-29 14:23:00.502
Test Case 'FuzzyMatcherTests.testBoundaryStartBeatsMidWordMatch' started at 2026-11-29 14:23:00.502
Test Case 'FuzzyMatcherTests.testBoundaryStartBeatsMidWordMatch' passed (0.0 seconds)
Test Case 'FuzzyMatcherTests.testCaseAndDiacriticInsensitivity' started at 2026-11-29 14:23:00.502
Test Case 'FuzzyMatcherTests.testCaseAndDiacriticInsensitivity' passed (0.0 seconds)
Test Case 'FuzzyMatcherTests.testConsecutiveBeatsScattered' started at 2026-11-29 14:23:00.502
Test Case 'FuzzyMatcherTests.testConsecutiveBeatsScattered' passed (0.0 seconds)
Test Case 'FuzzyMatcherTests.testFoldingIsIdempotent' started at 2026-11-29 14:23:00.502
Test Case 'FuzzyMatcherTests.testFoldingIsIdempotent' passed (0.0 seconds)
Test Case 'FuzzyMatcherTests.testGapPenaltyGrowsWithSkippedCharacters' started at 2026-11-29 14:23:00.503
Test Case 'FuzzyMatcherTests.testGapPenaltyGrowsWithSkippedCharacters' passed (0.0 seconds)
Test Case 'FuzzyMatcherTests.testMatchAgreesWithOracleOnSeededRandomInputs' started at 2026-11-29 14:23:00.503
Test Case 'FuzzyMatcherTests.testMatchAgreesWithOracleOnSeededRandomInputs' passed (0.129 seconds)
Test Case 'FuzzyMatcherTests.testNoMatchReturnsNil' started at 2026-11-29 14:23:00.632
Test Case 'FuzzyMatcherTests.testNoMatchReturnsNil' passed (0.0 seconds)
Test Case 'FuzzyMatcherTests.testOnlyFirst256CharactersAreSearchable' started at 2026-11-29 14:23:00.632
Test Case 'FuzzyMatcherTests.testOnlyFirst256CharactersAreSearchable' passed (0.001 seconds)
Test Case 'FuzzyMatcherTests.testPositionsAreCorrectAndAscending' started at 2026-11-29 14:23:00.633
Test Case 'FuzzyMatcherTests.testPositionsAreCorrectAndAscending' passed (0.0 seconds)
Test Case 'FuzzyMatcherTests.testQuerySplitsOnWhitespaceAndFoldsTokens' started at 2026-11-29 14:23:00.633
Test Case 'FuzzyMatcherTests.testQuerySplitsOnWhitespaceAndFoldsTokens' passed (0.0 seconds)
Test Case 'FuzzyMatcherTests.testQueryStripsMultiByteRelationSigils' started at 2026-11-29 14:23:00.633
Test Case 'FuzzyMatcherTests.testQueryStripsMultiByteRelationSigils' passed (0.1 seconds)
Test Case 'FuzzyMatcherTests.testQueryStripsOneLeadingCaretFromFirstToken' started at 2026-11-29 14:23:00.733
Test Case 'FuzzyMatcherTests.testQueryStripsOneLeadingCaretFromFirstToken' passed (0.0 seconds)
Test Case 'FuzzyMatcherTests.testTiesPreferEarliestEndThenEarliestStart' started at 2026-11-29 14:23:00.734
Test Case 'FuzzyMatcherTests.testTiesPreferEarliestEndThenEarliestStart' passed (0.0 seconds)
Test Case 'FuzzyMatcherTests.testTokenMatchesRouteBlockID' started at 2026-11-29 14:23:00.734
Test Case 'FuzzyMatcherTests.testTokenMatchesRouteBlockID' passed (0.1 seconds)
Test Suite 'FuzzyMatcherTests' passed at 2026-11-29 14:23:00.834
	 Executed 14 tests, with 0 failures (0 unexpected) in 0.332 (0.332) seconds
Test Suite 'GcalNoteContractTests' started at 2026-11-29 14:23:00.834
Test Case 'GcalNoteContractTests.testClientUsesIsolatedOperationsAndPreservesWholeTextArgument' started at 2026-11-29 14:23:00.834
Test Case 'GcalNoteContractTests.testClientUsesIsolatedOperationsAndPreservesWholeTextArgument' passed (0.196 seconds)
Test Case 'GcalNoteContractTests.testExitTwoInvalidReportDecodesAndDoesNotBecomeUnsupported' started at 2026-11-29 14:23:01.030
Test Case 'GcalNoteContractTests.testExitTwoInvalidReportDecodesAndDoesNotBecomeUnsupported' passed (0.012 seconds)
Test Case 'GcalNoteContractTests.testFocusedFixturesCoverScopesInheritanceStatusesAndMutationOutcomes' started at 2026-11-29 14:23:01.042
Test Case 'GcalNoteContractTests.testFocusedFixturesCoverScopesInheritanceStatusesAndMutationOutcomes' passed (0.001 seconds)
Test Case 'GcalNoteContractTests.testFullBobFixturesDecodeDistinctShowAndWriteNotes' started at 2026-11-29 14:23:01.043
Test Case 'GcalNoteContractTests.testFullBobFixturesDecodeDistinctShowAndWriteNotes' passed (0.001 seconds)
Test Case 'GcalNoteContractTests.testMalformedEmptySchemaAndUnrelatedErrorsStayDistinct' started at 2026-11-29 14:23:01.043
Test Case 'GcalNoteContractTests.testMalformedEmptySchemaAndUnrelatedErrorsStayDistinct' passed (0.039 seconds)
Test Case 'GcalNoteContractTests.testMutationFixtureStoreSupportsClearAndUndoAsRestore' started at 2026-11-29 14:23:01.082
Test Case 'GcalNoteContractTests.testMutationFixtureStoreSupportsClearAndUndoAsRestore' passed (0.045 seconds)
Test Case 'GcalNoteContractTests.testOverlappingUTF8SpansValidateIndividuallyAndPaintBroadFirst' started at 2026-11-29 14:23:01.128
Test Case 'GcalNoteContractTests.testOverlappingUTF8SpansValidateIndividuallyAndPaintBroadFirst' passed (0.0 seconds)
Test Case 'GcalNoteContractTests.testPreviewReplacementAndMutationLaneIsolation' started at 2026-11-29 14:23:01.128
Test Case 'GcalNoteContractTests.testPreviewReplacementAndMutationLaneIsolation' passed (0.984 seconds)
Test Case 'GcalNoteContractTests.testSchemaMismatchIsVisibleAndUnknownAdditiveValuesStayNeutral' started at 2026-11-29 14:23:02.112
Test Case 'GcalNoteContractTests.testSchemaMismatchIsVisibleAndUnknownAdditiveValuesStayNeutral' passed (0.0 seconds)
Test Case 'GcalNoteContractTests.testUnsupportedCapabilityIsCachedPerBobIdentity' started at 2026-11-29 14:23:02.112
Test Case 'GcalNoteContractTests.testUnsupportedCapabilityIsCachedPerBobIdentity' passed (0.029 seconds)
Test Suite 'GcalNoteContractTests' passed at 2026-11-29 14:23:02.141
	 Executed 10 tests, with 0 failures (0 unexpected) in 1.307 (1.307) seconds
Test Suite 'GcalNotePresentationTests' started at 2026-11-29 14:23:02.141
Test Case 'GcalNotePresentationTests.testCleanShowPreviewIsCurrentWithoutSpans' started at 2026-11-29 14:23:02.141
Test Case 'GcalNotePresentationTests.testCleanShowPreviewIsCurrentWithoutSpans' passed (0.0 seconds)
Test Case 'GcalNotePresentationTests.testErrorsWithoutPreviewDoNotInventARow' started at 2026-11-29 14:23:02.142
Test Case 'GcalNotePresentationTests.testErrorsWithoutPreviewDoNotInventARow' passed (0.0 seconds)
Test Case 'GcalNotePresentationTests.testFooterAndIdentityCopy' started at 2026-11-29 14:23:02.142
Test Case 'GcalNotePresentationTests.testFooterAndIdentityCopy' passed (0.0 seconds)
Test Case 'GcalNotePresentationTests.testHighlightRolesAndUnknownStayNeutral' started at 2026-11-29 14:23:02.142
Test Case 'GcalNotePresentationTests.testHighlightRolesAndUnknownStayNeutral' passed (0.0 seconds)
Test Case 'GcalNotePresentationTests.testInvalidPreviewKeepsLastValidLandsAndReportsError' started at 2026-11-29 14:23:02.142
Test Case 'GcalNotePresentationTests.testInvalidPreviewKeepsLastValidLandsAndReportsError' passed (0.101 seconds)
Test Case 'GcalNotePresentationTests.testPaintOnlyMatchingInputText' started at 2026-11-29 14:23:02.243
Test Case 'GcalNotePresentationTests.testPaintOnlyMatchingInputText' passed (0.0 seconds)
Test Case 'GcalNotePresentationTests.testPendingPreviewDimsRetainedPreview' started at 2026-11-29 14:23:02.243
Test Case 'GcalNotePresentationTests.testPendingPreviewDimsRetainedPreview' passed (0.0 seconds)
Test Case 'GcalNotePresentationTests.testStatusBannerFallsBackToActionThenRawState' started at 2026-11-29 14:23:02.244
Test Case 'GcalNotePresentationTests.testStatusBannerFallsBackToActionThenRawState' passed (0.0 seconds)
Test Case 'GcalNotePresentationTests.testUnsafeErrorRangesAreIgnored' started at 2026-11-29 14:23:02.244
Test Case 'GcalNotePresentationTests.testUnsafeErrorRangesAreIgnored' passed (0.0 seconds)
Test Case 'GcalNotePresentationTests.testWaitingInvitationHasNoFabricatedTaskRow' started at 2026-11-29 14:23:02.244
Test Case 'GcalNotePresentationTests.testWaitingInvitationHasNoFabricatedTaskRow' passed (0.0 seconds)
Test Case 'GcalNotePresentationTests.testWriteStatusBannersUseActionAndHumanDetail' started at 2026-11-29 14:23:02.244
Test Case 'GcalNotePresentationTests.testWriteStatusBannersUseActionAndHumanDetail' passed (0.001 seconds)
Test Suite 'GcalNotePresentationTests' passed at 2026-11-29 14:23:02.245
	 Executed 11 tests, with 0 failures (0 unexpected) in 0.104 (0.104) seconds
Test Suite 'GcalNoteSessionTests' started at 2026-11-29 14:23:02.245
Test Case 'GcalNoteSessionTests.testAmbiguousURLShowsCandidatesWithoutChoosing' started at 2026-11-29 14:23:02.245
Test Case 'GcalNoteSessionTests.testAmbiguousURLShowsCandidatesWithoutChoosing' passed (0.121 seconds)
Test Case 'GcalNoteSessionTests.testClearSkipsInheritedSeriesWhenOccurrenceIsAbsent' started at 2026-11-29 14:23:02.366
Test Case 'GcalNoteSessionTests.testClearSkipsInheritedSeriesWhenOccurrenceIsAbsent' passed (0.271 seconds)
Test Case 'GcalNoteSessionTests.testClearUndoRestoresCanonicalText' started at 2026-11-29 14:23:02.638
Test Case 'GcalNoteSessionTests.testClearUndoRestoresCanonicalText' passed (0.141 seconds)
Test Case 'GcalNoteSessionTests.testEmptyListIsDistinctFromNoFilterMatches' started at 2026-11-29 14:23:02.779
Test Case 'GcalNoteSessionTests.testEmptyListIsDistinctFromNoFilterMatches' passed (0.02 seconds)
Test Case 'GcalNoteSessionTests.testEnterPickerListsAndFiltersLocallyWithoutSubmitting' started at 2026-11-29 14:23:02.799
Test Case 'GcalNoteSessionTests.testEnterPickerListsAndFiltersLocallyWithoutSubmitting' passed (0.042 seconds)
Test Case 'GcalNoteSessionTests.testFirstSaveUndoClearsTheNewNote' started at 2026-11-29 14:23:02.841
Test Case 'GcalNoteSessionTests.testFirstSaveUndoClearsTheNewNote' passed (0.282 seconds)
Test Case 'GcalNoteSessionTests.testInvalidPreviewPublishesEditingAtomically' started at 2026-11-29 14:23:03.123
Test Case 'GcalNoteSessionTests.testInvalidPreviewPublishesEditingAtomically' passed (0.061 seconds)
Test Case 'GcalNoteSessionTests.testModeExitRejectsLateListAndDropsUndo' started at 2026-11-29 14:23:03.183
Test Case 'GcalNoteSessionTests.testModeExitRejectsLateListAndDropsUndo' passed (0.4 seconds)
Test Case 'GcalNoteSessionTests.testOutOfOrderPreviewsKeepTheMatchingInput' started at 2026-11-29 14:23:03.584
Test Case 'GcalNoteSessionTests.testOutOfOrderPreviewsKeepTheMatchingInput' passed (1.525 seconds)
Test Case 'GcalNoteSessionTests.testOutOfOrderShowsDoNotReplaceTheCurrentEvent' started at 2026-11-29 14:23:05.109
Test Case 'GcalNoteSessionTests.testOutOfOrderShowsDoNotReplaceTheCurrentEvent' passed (1.306 seconds)
Test Case 'GcalNoteSessionTests.testRapidEditsDebounceToOnePreview' started at 2026-11-29 14:23:06.415
Test Case 'GcalNoteSessionTests.testRapidEditsDebounceToOnePreview' passed (0.323 seconds)
Test Case 'GcalNoteSessionTests.testRepeatSaveIsIgnoredWhileWriting' started at 2026-11-29 14:23:06.738
Test Case 'GcalNoteSessionTests.testRepeatSaveIsIgnoredWhileWriting' passed (1.329 seconds)
Test Case 'GcalNoteSessionTests.testRestoredCleanRecurringDraftPreviewsAndBlankScopeDoesNot' started at 2026-11-29 14:23:08.067
Test Case 'GcalNoteSessionTests.testRestoredCleanRecurringDraftPreviewsAndBlankScopeDoesNot' passed (0.303 seconds)
Test Case 'GcalNoteSessionTests.testSaveReturnsToPickerReloadsListAndUndoRestoresPriorText' started at 2026-11-29 14:23:08.370
Test Case 'GcalNoteSessionTests.testSaveReturnsToPickerReloadsListAndUndoRestoresPriorText' passed (0.161 seconds)
Test Case 'GcalNoteSessionTests.testSelectPreviewsLoadedScopeTextWithoutWriting' started at 2026-11-29 14:23:08.531
Test Case 'GcalNoteSessionTests.testSelectPreviewsLoadedScopeTextWithoutWriting' passed (0.101 seconds)
Test Case 'GcalNoteSessionTests.testSwitchingRecurringScopeKeepsSeparateDrafts' started at 2026-11-29 14:23:08.632
Test Case 'GcalNoteSessionTests.testSwitchingRecurringScopeKeepsSeparateDrafts' passed (0.322 seconds)
Test Case 'GcalNoteSessionTests.testSyncFailedIsSuccessWithWarningAndRefreshesAgenda' started at 2026-11-29 14:23:08.955
Test Case 'GcalNoteSessionTests.testSyncFailedIsSuccessWithWarningAndRefreshesAgenda' passed (0.121 seconds)
Test Case 'GcalNoteSessionTests.testTransportFailureKeepsDraftAndRetryReloadsBeforeWrite' started at 2026-11-29 14:23:09.076
Test Case 'GcalNoteSessionTests.testTransportFailureKeepsDraftAndRetryReloadsBeforeWrite' passed (0.303 seconds)
Test Case 'GcalNoteSessionTests.testUnchangedDoesNotReplaceUndoAndInvalidKeepsTheDraft' started at 2026-11-29 14:23:09.378
Test Case 'GcalNoteSessionTests.testUnchangedDoesNotReplaceUndoAndInvalidKeepsTheDraft' passed (0.604 seconds)
Test Case 'GcalNoteSessionTests.testUnsupportedAndReplacementBobResetsCapability' started at 2026-11-29 14:23:09.982
Test Case 'GcalNoteSessionTests.testUnsupportedAndReplacementBobResetsCapability' passed (0.041 seconds)
Test Case 'GcalNoteSessionTests.testUserEditedBlankSchedulesPreviewAndSaveSendsText' started at 2026-11-29 14:23:10.023
Test Case 'GcalNoteSessionTests.testUserEditedBlankSchedulesPreviewAndSaveSendsText' passed (0.222 seconds)
Test Case 'GcalNoteSessionTests.testWriteSurvivesUnrelatedReadsAndLeaveDoesNotCancelIt' started at 2026-11-29 14:23:10.244
Test Case 'GcalNoteSessionTests.testWriteSurvivesUnrelatedReadsAndLeaveDoesNotCancelIt' passed (1.106 seconds)
Test Suite 'GcalNoteSessionTests' passed at 2026-11-29 14:23:11.350
	 Executed 22 tests, with 0 failures (0 unexpected) in 9.105 (9.105) seconds
Test Suite 'LogRecallCatalogTests' started at 2026-11-29 14:23:11.350
Test Case 'LogRecallCatalogTests.testCancelFixtureDecodesThreePhrases' started at 2026-11-29 14:23:11.350
Test Case 'LogRecallCatalogTests.testCancelFixtureDecodesThreePhrases' passed (0.001 seconds)
Test Case 'LogRecallCatalogTests.testEmptyCatalogHasNoPhrases' started at 2026-11-29 14:23:11.351
Test Case 'LogRecallCatalogTests.testEmptyCatalogHasNoPhrases' passed (0.0 seconds)
Test Case 'LogRecallCatalogTests.testMissingOptionalFieldsDecodeWithDefaults' started at 2026-11-29 14:23:11.351
Test Case 'LogRecallCatalogTests.testMissingOptionalFieldsDecodeWithDefaults' passed (0.004 seconds)
Test Case 'LogRecallCatalogTests.testUnsupportedPatternMatchesOldBob' started at 2026-11-29 14:23:11.355
Test Case 'LogRecallCatalogTests.testUnsupportedPatternMatchesOldBob' passed (0.0 seconds)
Test Suite 'LogRecallCatalogTests' passed at 2026-11-29 14:23:11.355
	 Executed 4 tests, with 0 failures (0 unexpected) in 0.005 (0.005) seconds
Test Suite 'LogRecallClientTests' started at 2026-11-29 14:23:11.355
Test Case 'LogRecallClientTests.testLogHistoryFailureThrowsProcessFailed' started at 2026-11-29 14:23:11.355
Test Case 'LogRecallClientTests.testLogHistoryFailureThrowsProcessFailed' passed (0.012 seconds)
Test Case 'LogRecallClientTests.testLogHistoryMalformedJSONThrows' started at 2026-11-29 14:23:11.367
Test Case 'LogRecallClientTests.testLogHistoryMalformedJSONThrows' passed (0.006 seconds)
Test Case 'LogRecallClientTests.testLogHistoryRecordsArgvAndDecodesCancel' started at 2026-11-29 14:23:11.373
Test Case 'LogRecallClientTests.testLogHistoryRecordsArgvAndDecodesCancel' passed (0.017 seconds)
Test Case 'LogRecallClientTests.testLogHistorySchemaMismatchThrows' started at 2026-11-29 14:23:11.390
Test Case 'LogRecallClientTests.testLogHistorySchemaMismatchThrows' passed (0.005 seconds)
Test Case 'LogRecallClientTests.testLogHistoryUnsupportedMapsOldBobAndRemembers' started at 2026-11-29 14:23:11.395
Test Case 'LogRecallClientTests.testLogHistoryUnsupportedMapsOldBobAndRemembers' passed (0.011 seconds)
Test Suite 'LogRecallClientTests' passed at 2026-11-29 14:23:11.406
	 Executed 5 tests, with 0 failures (0 unexpected) in 0.051 (0.051) seconds
Test Suite 'LogRecallRankingTests' started at 2026-11-29 14:23:11.407
Test Case 'LogRecallRankingTests.testEmptyQueryPinsNewestThenFrecency' started at 2026-11-29 14:23:11.407
Test Case 'LogRecallRankingTests.testEmptyQueryPinsNewestThenFrecency' passed (0.001 seconds)
Test Case 'LogRecallRankingTests.testRankTiersAndNewestPin' started at 2026-11-29 14:23:11.407
Test Case 'LogRecallRankingTests.testRankTiersAndNewestPin' passed (0.001 seconds)
Test Case 'LogRecallRankingTests.testTiesBreakByKey' started at 2026-11-29 14:23:11.408
Test Case 'LogRecallRankingTests.testTiesBreakByKey' passed (0.0 seconds)
Test Case 'LogRecallRankingTests.testVectorsNormalize' started at 2026-11-29 14:23:11.408
Test Case 'LogRecallRankingTests.testVectorsNormalize' passed (0.001 seconds)
Test Case 'LogRecallRankingTests.testVectorsRank' started at 2026-11-29 14:23:11.409
Test Case 'LogRecallRankingTests.testVectorsRank' passed (0.0 seconds)
Test Case 'LogRecallRankingTests.testWordPrefixBoundary' started at 2026-11-29 14:23:11.409
Test Case 'LogRecallRankingTests.testWordPrefixBoundary' passed (0.0 seconds)
Test Suite 'LogRecallRankingTests' passed at 2026-11-29 14:23:11.409
	 Executed 6 tests, with 0 failures (0 unexpected) in 0.003 (0.003) seconds
Test Suite 'LogRecallStateTests' started at 2026-11-29 14:23:11.409
Test Case 'LogRecallStateTests.testBackgroundRefreshDefersWhileRecalling' started at 2026-11-29 14:23:11.409
Test Case 'LogRecallStateTests.testBackgroundRefreshDefersWhileRecalling' passed (0.0 seconds)
Test Case 'LogRecallStateTests.testCancelDayLastUsedKeepsDayAge' started at 2026-11-29 14:23:11.409
Test Case 'LogRecallStateTests.testCancelDayLastUsedKeepsDayAge' passed (0.001 seconds)
Test Case 'LogRecallStateTests.testCancelMinuteLastUsedRendersMinuteOrHourAge' started at 2026-11-29 14:23:11.410
Test Case 'LogRecallStateTests.testCancelMinuteLastUsedRendersMinuteOrHourAge' passed (0.001 seconds)
Test Case 'LogRecallStateTests.testClickSelectsWithoutCommitting' started at 2026-11-29 14:23:11.411
Test Case 'LogRecallStateTests.testClickSelectsWithoutCommitting' passed (0.0 seconds)
Test Case 'LogRecallStateTests.testDayAges' started at 2026-11-29 14:23:11.411
Test Case 'LogRecallStateTests.testDayAges' passed (0.001 seconds)
Test Case 'LogRecallStateTests.testEscRestoresDraftOnceThenReleases' started at 2026-11-29 14:23:11.412
Test Case 'LogRecallStateTests.testEscRestoresDraftOnceThenReleases' passed (0.0 seconds)
Test Case 'LogRecallStateTests.testHeaderCopy' started at 2026-11-29 14:23:11.412
Test Case 'LogRecallStateTests.testHeaderCopy' passed (0.0 seconds)
Test Case 'LogRecallStateTests.testMinuteAge' started at 2026-11-29 14:23:11.412
Test Case 'LogRecallStateTests.testMinuteAge' passed (0.001 seconds)
Test Case 'LogRecallStateTests.testMoveAboveTopRestoresDraft' started at 2026-11-29 14:23:11.413
Test Case 'LogRecallStateTests.testMoveAboveTopRestoresDraft' passed (0.0 seconds)
Test Case 'LogRecallStateTests.testMoveClampsAtBottomWithoutWrap' started at 2026-11-29 14:23:11.414
Test Case 'LogRecallStateTests.testMoveClampsAtBottomWithoutWrap' passed (0.0 seconds)
Test Case 'LogRecallStateTests.testNavigateEntersAtTopAndFills' started at 2026-11-29 14:23:11.414
Test Case 'LogRecallStateTests.testNavigateEntersAtTopAndFills' passed (0.0 seconds)
Test Case 'LogRecallStateTests.testOpenStartsInDraftWithNothingSelected' started at 2026-11-29 14:23:11.414
Test Case 'LogRecallStateTests.testOpenStartsInDraftWithNothingSelected' passed (0.0 seconds)
Test Case 'LogRecallStateTests.testStaleGenerationIsDropped' started at 2026-11-29 14:23:11.414
Test Case 'LogRecallStateTests.testStaleGenerationIsDropped' passed (0.0 seconds)
Test Case 'LogRecallStateTests.testTwoCharacterDraftRevealsBand' started at 2026-11-29 14:23:11.414
Test Case 'LogRecallStateTests.testTwoCharacterDraftRevealsBand' passed (0.0 seconds)
Test Case 'LogRecallStateTests.testTypingAdoptsShownTextAsDraft' started at 2026-11-29 14:23:11.414
Test Case 'LogRecallStateTests.testTypingAdoptsShownTextAsDraft' passed (0.0 seconds)
Test Suite 'LogRecallStateTests' passed at 2026-11-29 14:23:11.414
	 Executed 15 tests, with 0 failures (0 unexpected) in 0.005 (0.005) seconds
Test Suite 'MeetingNotesAgendaTests' started at 2026-11-29 14:23:11.414
Test Case 'MeetingNotesAgendaTests.testAbsentMeetingNotesStateOffersNoAction' started at 2026-11-29 14:23:11.414
Test Case 'MeetingNotesAgendaTests.testAbsentMeetingNotesStateOffersNoAction' passed (0.0 seconds)
Test Case 'MeetingNotesAgendaTests.testCancelledDashRowOffersNoAction' started at 2026-11-29 14:23:11.414
Test Case 'MeetingNotesAgendaTests.testCancelledDashRowOffersNoAction' passed (0.0 seconds)
Test Case 'MeetingNotesAgendaTests.testDoneXRowStillOffersNotesAction' started at 2026-11-29 14:23:11.415
Test Case 'MeetingNotesAgendaTests.testDoneXRowStillOffersNotesAction' passed (0.0 seconds)
Test Case 'MeetingNotesAgendaTests.testEndedDonePresentationStillOffersNotes' started at 2026-11-29 14:23:11.415
Test Case 'MeetingNotesAgendaTests.testEndedDonePresentationStillOffersNotes' passed (0.0 seconds)
Test Case 'MeetingNotesAgendaTests.testEndedStartedRowStillOffersNotesAction' started at 2026-11-29 14:23:11.415
Test Case 'MeetingNotesAgendaTests.testEndedStartedRowStillOffersNotesAction' passed (0.0 seconds)
Test Case 'MeetingNotesAgendaTests.testFiledRowOffersNoAction' started at 2026-11-29 14:23:11.415
Test Case 'MeetingNotesAgendaTests.testFiledRowOffersNoAction' passed (0.0 seconds)
Test Case 'MeetingNotesAgendaTests.testFutureRowOffersNoAction' started at 2026-11-29 14:23:11.415
Test Case 'MeetingNotesAgendaTests.testFutureRowOffersNoAction' passed (0.0 seconds)
Test Case 'MeetingNotesAgendaTests.testMeetingNotesPresentationFormats' started at 2026-11-29 14:23:11.415
Test Case 'MeetingNotesAgendaTests.testMeetingNotesPresentationFormats' passed (0.0 seconds)
Test Case 'MeetingNotesAgendaTests.testMissingBlockIDOffersNoAction' started at 2026-11-29 14:23:11.415
Test Case 'MeetingNotesAgendaTests.testMissingBlockIDOffersNoAction' passed (0.0 seconds)
Test Case 'MeetingNotesAgendaTests.testMissingTokenOffersNoAction' started at 2026-11-29 14:23:11.415
Test Case 'MeetingNotesAgendaTests.testMissingTokenOffersNoAction' passed (0.0 seconds)
Test Case 'MeetingNotesAgendaTests.testNewBobStartedRowOffersNotesAction' started at 2026-11-29 14:23:11.415
Test Case 'MeetingNotesAgendaTests.testNewBobStartedRowOffersNotesAction' passed (0.0 seconds)
Test Case 'MeetingNotesAgendaTests.testOldBobRowWithoutNewFieldsOffersNoAction' started at 2026-11-29 14:23:11.415
Test Case 'MeetingNotesAgendaTests.testOldBobRowWithoutNewFieldsOffersNoAction' passed (0.0 seconds)
Test Case 'MeetingNotesAgendaTests.testPresentationCarriesMeetingRefAndEligibility' started at 2026-11-29 14:23:11.416
Test Case 'MeetingNotesAgendaTests.testPresentationCarriesMeetingRefAndEligibility' passed (0.0 seconds)
Test Case 'MeetingNotesAgendaTests.testPresentationDropsActionForOldBob' started at 2026-11-29 14:23:11.416
Test Case 'MeetingNotesAgendaTests.testPresentationDropsActionForOldBob' passed (0.0 seconds)
Test Case 'MeetingNotesAgendaTests.testSamePathMeetingsKeepDistinctPresentationIdentities' started at 2026-11-29 14:23:11.416
Test Case 'MeetingNotesAgendaTests.testSamePathMeetingsKeepDistinctPresentationIdentities' passed (0.0 seconds)
Test Case 'MeetingNotesAgendaTests.testTimedContextKindOffersNoAction' started at 2026-11-29 14:23:11.416
Test Case 'MeetingNotesAgendaTests.testTimedContextKindOffersNoAction' passed (0.0 seconds)
Test Case 'MeetingNotesAgendaTests.testTranscriptDispositionReadsTranscriptNotShape' started at 2026-11-29 14:23:11.416
Test Case 'MeetingNotesAgendaTests.testTranscriptDispositionReadsTranscriptNotShape' passed (0.102 seconds)
Test Case 'MeetingNotesAgendaTests.testUnknownStateOffersNoAction' started at 2026-11-29 14:23:11.518
Test Case 'MeetingNotesAgendaTests.testUnknownStateOffersNoAction' passed (0.0 seconds)
Test Suite 'MeetingNotesAgendaTests' passed at 2026-11-29 14:23:11.518
	 Executed 18 tests, with 0 failures (0 unexpected) in 0.104 (0.104) seconds
Test Suite 'MeetingNotesContractTests' started at 2026-11-29 14:23:11.518
Test Case 'MeetingNotesContractTests.testAdditiveFieldsDecodeAndMalformedOrNewSchemasRefuse' started at 2026-11-29 14:23:11.518
Test Case 'MeetingNotesContractTests.testAdditiveFieldsDecodeAndMalformedOrNewSchemasRefuse' passed (0.0 seconds)
Test Case 'MeetingNotesContractTests.testChoiceErrorsUseMeetingCandidatesAndParentCandidatesSeparately' started at 2026-11-29 14:23:11.518
Test Case 'MeetingNotesContractTests.testChoiceErrorsUseMeetingCandidatesAndParentCandidatesSeparately' passed (0.001 seconds)
Test Case 'MeetingNotesContractTests.testClientUsesExactArgvAndKeepsEventAsOneOpaqueArgument' started at 2026-11-29 14:23:11.519
Test Case 'MeetingNotesContractTests.testClientUsesExactArgvAndKeepsEventAsOneOpaqueArgument' passed (0.096 seconds)
Test Case 'MeetingNotesContractTests.testFiledAndQueuedReceiptsKeepDistinctMetadata' started at 2026-11-29 14:23:11.615
Test Case 'MeetingNotesContractTests.testFiledAndQueuedReceiptsKeepDistinctMetadata' passed (0.001 seconds)
Test Case 'MeetingNotesContractTests.testListAndPreviewDecodeTheShippedWireShape' started at 2026-11-29 14:23:11.616
Test Case 'MeetingNotesContractTests.testListAndPreviewDecodeTheShippedWireShape' passed (0.0 seconds)
Test Case 'MeetingNotesContractTests.testOnlyTheExitTwoUnrecognizedMeetSignatureMeansUnsupported' started at 2026-11-29 14:23:11.616
Test Case 'MeetingNotesContractTests.testOnlyTheExitTwoUnrecognizedMeetSignatureMeansUnsupported' passed (0.0 seconds)
Test Case 'MeetingNotesContractTests.testStructuredExitTwoChoiceErrorDecodesButSchemaMismatchIsExplicit' started at 2026-11-29 14:23:11.616
Test Case 'MeetingNotesContractTests.testStructuredExitTwoChoiceErrorDecodesButSchemaMismatchIsExplicit' passed (0.025 seconds)
Test Case 'MeetingNotesContractTests.testUnsupportedCapabilityIsCachedByExecutableAndClearedOnRecheck' started at 2026-11-29 14:23:11.642
Test Case 'MeetingNotesContractTests.testUnsupportedCapabilityIsCachedByExecutableAndClearedOnRecheck' passed (0.047 seconds)
Test Suite 'MeetingNotesContractTests' passed at 2026-11-29 14:23:11.689
	 Executed 8 tests, with 0 failures (0 unexpected) in 0.171 (0.171) seconds
Test Suite 'MeetingNotesSessionTests' started at 2026-11-29 14:23:11.689
Test Case 'MeetingNotesSessionTests.testChangingStatusInvalidatesApprovalAndKeepsConfiguredDefaultInitially' started at 2026-11-29 14:23:11.689
Test Case 'MeetingNotesSessionTests.testChangingStatusInvalidatesApprovalAndKeepsConfiguredDefaultInitially' passed (0.031 seconds)
Test Case 'MeetingNotesSessionTests.testCloseDuringWriteDefersUntilReceiptIsObservable' started at 2026-11-29 14:23:11.720
Test Case 'MeetingNotesSessionTests.testCloseDuringWriteDefersUntilReceiptIsObservable' passed (0.031 seconds)
Test Case 'MeetingNotesSessionTests.testLateListCannotReplaceNewerChooserGeneration' started at 2026-11-29 14:23:11.751
Test Case 'MeetingNotesSessionTests.testLateListCannotReplaceNewerChooserGeneration' passed (0.261 seconds)
Test Case 'MeetingNotesSessionTests.testListAndPreviewSettleIndependentlyAndAutoMatchIsPinnedForOneWrite' started at 2026-11-29 14:23:12.013
Test Case 'MeetingNotesSessionTests.testListAndPreviewSettleIndependentlyAndAutoMatchIsPinnedForOneWrite' passed (0.203 seconds)
Test Case 'MeetingNotesSessionTests.testMissingEventIdentityOrNotesHashNeverEnablesReturn' started at 2026-11-29 14:23:12.215
Test Case 'MeetingNotesSessionTests.testMissingEventIdentityOrNotesHashNeverEnablesReturn' passed (0.022 seconds)
Test Case 'MeetingNotesSessionTests.testNoNotesShowsCalmRetryState' started at 2026-11-29 14:23:12.238
Test Case 'MeetingNotesSessionTests.testNoNotesShowsCalmRetryState' passed (0.011 seconds)
Test Case 'MeetingNotesSessionTests.testNotesChangedRepreviewsWithoutAutomaticallyFilingAgain' started at 2026-11-29 14:23:12.248
Test Case 'MeetingNotesSessionTests.testNotesChangedRepreviewsWithoutAutomaticallyFilingAgain' passed (0.021 seconds)
Test Case 'MeetingNotesSessionTests.testOutOfOrderPreviewCannotReplaceNewEventSelection' started at 2026-11-29 14:23:12.269
Test Case 'MeetingNotesSessionTests.testOutOfOrderPreviewCannotReplaceNewEventSelection' passed (0.263 seconds)
Test Case 'MeetingNotesSessionTests.testParentChoiceAndReplaceRequireFreshPreviewBeforeWriting' started at 2026-11-29 14:23:12.532
Test Case 'MeetingNotesSessionTests.testParentChoiceAndReplaceRequireFreshPreviewBeforeWriting' passed (0.042 seconds)
Test Case 'MeetingNotesSessionTests.testQueuedReceiptIsNotPresentedAsFiledOrOpenable' started at 2026-11-29 14:23:12.574
Test Case 'MeetingNotesSessionTests.testQueuedReceiptIsNotPresentedAsFiledOrOpenable' passed (0.021 seconds)
Test Case 'MeetingNotesSessionTests.testRowsWithoutEventReferencesCannotBeSelected' started at 2026-11-29 14:23:12.595
Test Case 'MeetingNotesSessionTests.testRowsWithoutEventReferencesCannotBeSelected' passed (0.021 seconds)
Test Case 'MeetingNotesSessionTests.testSamePathTokenlessRowCannotBeSelected' started at 2026-11-29 14:23:12.616
Test Case 'MeetingNotesSessionTests.testSamePathTokenlessRowCannotBeSelected' passed (0.011 seconds)
Test Case 'MeetingNotesSessionTests.testShowChooserKeepsCurrentListAndEscapeRestoresPreview' started at 2026-11-29 14:23:12.627
Test Case 'MeetingNotesSessionTests.testShowChooserKeepsCurrentListAndEscapeRestoresPreview' passed (0.011 seconds)
Test Suite 'MeetingNotesSessionTests' passed at 2026-11-29 14:23:12.638
	 Executed 13 tests, with 0 failures (0 unexpected) in 0.949 (0.949) seconds
Test Suite 'NoteGotoOpenLogStoreTests' started at 2026-11-29 14:23:12.638
Test Case 'NoteGotoOpenLogStoreTests.testAppendLoadsPrunesAndSavesAtomically' started at 2026-11-29 14:23:12.638
Test Case 'NoteGotoOpenLogStoreTests.testAppendLoadsPrunesAndSavesAtomically' passed (0.003 seconds)
Test Case 'NoteGotoOpenLogStoreTests.testDefaultFileURLUsesLiteralBundleIdentifier' started at 2026-11-29 14:23:12.641
Test Case 'NoteGotoOpenLogStoreTests.testDefaultFileURLUsesLiteralBundleIdentifier' passed (0.0 seconds)
Test Case 'NoteGotoOpenLogStoreTests.testFileUsesISO8601DatesAndVaultHashes' started at 2026-11-29 14:23:12.642
Test Case 'NoteGotoOpenLogStoreTests.testFileUsesISO8601DatesAndVaultHashes' passed (0.001 seconds)
Test Case 'NoteGotoOpenLogStoreTests.testFirstAppendCreatesDirectory0700AndFile0600' started at 2026-11-29 14:23:12.642
Test Case 'NoteGotoOpenLogStoreTests.testFirstAppendCreatesDirectory0700AndFile0600' passed (0.001 seconds)
Test Case 'NoteGotoOpenLogStoreTests.testLoadMissingReturnsEmptyWithoutCreatingAnything' started at 2026-11-29 14:23:12.643
Test Case 'NoteGotoOpenLogStoreTests.testLoadMissingReturnsEmptyWithoutCreatingAnything' passed (0.1 seconds)
Test Case 'NoteGotoOpenLogStoreTests.testMalformedJSONIsQuarantined' started at 2026-11-29 14:23:12.743
Test Case 'NoteGotoOpenLogStoreTests.testMalformedJSONIsQuarantined' passed (0.001 seconds)
Test Case 'NoteGotoOpenLogStoreTests.testPrunesEventsOlderThan365DaysThenKeepsNewest500' started at 2026-11-29 14:23:12.744
Test Case 'NoteGotoOpenLogStoreTests.testPrunesEventsOlderThan365DaysThenKeepsNewest500' passed (9.836 seconds)
Test Case 'NoteGotoOpenLogStoreTests.testResetDeletesFileAndQuarantine' started at 2026-11-29 14:23:22.579
Test Case 'NoteGotoOpenLogStoreTests.testResetDeletesFileAndQuarantine' passed (0.0 seconds)
Test Case 'NoteGotoOpenLogStoreTests.testVaultHashIsStableAndHexWithoutPath' started at 2026-11-29 14:23:22.580
Test Case 'NoteGotoOpenLogStoreTests.testVaultHashIsStableAndHexWithoutPath' passed (0.1 seconds)
Test Case 'NoteGotoOpenLogStoreTests.testWrongSchemaIsQuarantined' started at 2026-11-29 14:23:22.680
Test Case 'NoteGotoOpenLogStoreTests.testWrongSchemaIsQuarantined' passed (0.1 seconds)
Test Suite 'NoteGotoOpenLogStoreTests' passed at 2026-11-29 14:23:22.780
	 Executed 10 tests, with 0 failures (0 unexpected) in 10.142 (10.142) seconds
Test Suite 'NoteGotoPickerPresentationTests' started at 2026-11-29 14:23:22.780
Test Case 'NoteGotoPickerPresentationTests.testArchiveFixtureGroupsDoneArchivesOmitsRecentAndUsesArchiveCopy' started at 2026-11-29 14:23:22.781
Test Case 'NoteGotoPickerPresentationTests.testArchiveFixtureGroupsDoneArchivesOmitsRecentAndUsesArchiveCopy' passed (0.003 seconds)
Test Case 'NoteGotoPickerPresentationTests.testCaptionsAccessibilityAndLineLessOpenURL' started at 2026-11-29 14:23:22.783
Test Case 'NoteGotoPickerPresentationTests.testCaptionsAccessibilityAndLineLessOpenURL' passed (0.102 seconds)
Test Case 'NoteGotoPickerPresentationTests.testDailyQueryPreservesNewestFirstBobOrderingAndBasesAreViewRows' started at 2026-11-29 14:23:22.885
Test Case 'NoteGotoPickerPresentationTests.testDailyQueryPreservesNewestFirstBobOrderingAndBasesAreViewRows' passed (0.001 seconds)
Test Case 'NoteGotoPickerPresentationTests.testDecodesNoteGotoFixtureAndOldBobWithoutAdditiveFields' started at 2026-11-29 14:23:22.886
Test Case 'NoteGotoPickerPresentationTests.testDecodesNoteGotoFixtureAndOldBobWithoutAdditiveFields' passed (0.101 seconds)
Test Case 'NoteGotoPickerPresentationTests.testFilteredRankingUsesPrimaryFieldsThenPathRankAndBobOrder' started at 2026-11-29 14:23:22.986
Test Case 'NoteGotoPickerPresentationTests.testFilteredRankingUsesPrimaryFieldsThenPathRankAndBobOrder' passed (0.001 seconds)
Test Case 'NoteGotoPickerPresentationTests.testFilteredSearchUsesAndTermsAliasesAndPathHighlights' started at 2026-11-29 14:23:22.988
Test Case 'NoteGotoPickerPresentationTests.testFilteredSearchUsesAndTermsAliasesAndPathHighlights' passed (0.002 seconds)
Test Case 'NoteGotoPickerPresentationTests.testFourThousandRowsRemainAvailableWithoutAResultCap' started at 2026-11-29 14:23:22.989
Test Case 'NoteGotoPickerPresentationTests.testFourThousandRowsRemainAvailableWithoutAResultCap' passed (0.925 seconds)
Test Case 'NoteGotoPickerPresentationTests.testGroupedMapUsesBobOrderAndShowsSearchHintForUngroupedNotes' started at 2026-11-29 14:23:23.914
Test Case 'NoteGotoPickerPresentationTests.testGroupedMapUsesBobOrderAndShowsSearchHintForUngroupedNotes' passed (0.001 seconds)
Test Case 'NoteGotoPickerPresentationTests.testKindGlyphTableIncludesViewAndUnknownFallback' started at 2026-11-29 14:23:23.916
Test Case 'NoteGotoPickerPresentationTests.testKindGlyphTableIncludesViewAndUnknownFallback' passed (0.1 seconds)
Test Case 'NoteGotoPickerPresentationTests.testNotesFooterNamesOpenPeelArchiveToggleAndCancelActions' started at 2026-11-29 14:23:24.016
Test Case 'NoteGotoPickerPresentationTests.testNotesFooterNamesOpenPeelArchiveToggleAndCancelActions' passed (0.001 seconds)
Test Suite 'NoteGotoPickerPresentationTests' passed at 2026-11-29 14:23:24.017
	 Executed 10 tests, with 0 failures (0 unexpected) in 1.236 (1.236) seconds
Test Suite 'NoteGotoRecentPresentationTests' started at 2026-11-29 14:23:24.017
Test Case 'NoteGotoRecentPresentationTests.testFilteredViewIgnoresRecent' started at 2026-11-29 14:23:24.017
Test Case 'NoteGotoRecentPresentationTests.testFilteredViewIgnoresRecent' passed (0.001 seconds)
Test Case 'NoteGotoRecentPresentationTests.testHintCountUnchangedByRecent' started at 2026-11-29 14:23:24.017
Test Case 'NoteGotoRecentPresentationTests.testHintCountUnchangedByRecent' passed (0.003 seconds)
Test Case 'NoteGotoRecentPresentationTests.testRecentCapsAtEightNewestFirstSkipsMissingAndTodayDuplicates' started at 2026-11-29 14:23:24.020
Test Case 'NoteGotoRecentPresentationTests.testRecentCapsAtEightNewestFirstSkipsMissingAndTodayDuplicates' passed (0.002 seconds)
Test Case 'NoteGotoRecentPresentationTests.testRecentFirstWithoutToday' started at 2026-11-29 14:23:24.022
Test Case 'NoteGotoRecentPresentationTests.testRecentFirstWithoutToday' passed (0.001 seconds)
Test Case 'NoteGotoRecentPresentationTests.testRecentOmittedWhenEmpty' started at 2026-11-29 14:23:24.022
Test Case 'NoteGotoRecentPresentationTests.testRecentOmittedWhenEmpty' passed (0.0 seconds)
Test Case 'NoteGotoRecentPresentationTests.testRecentRowsReuseBobPresentationWithDistinctIDs' started at 2026-11-29 14:23:24.023
Test Case 'NoteGotoRecentPresentationTests.testRecentRowsReuseBobPresentationWithDistinctIDs' passed (0.0 seconds)
Test Case 'NoteGotoRecentPresentationTests.testRecentSitsAfterTodayBeforeInbox' started at 2026-11-29 14:23:24.023
Test Case 'NoteGotoRecentPresentationTests.testRecentSitsAfterTodayBeforeInbox' passed (0.001 seconds)
Test Suite 'NoteGotoRecentPresentationTests' passed at 2026-11-29 14:23:24.024
	 Executed 7 tests, with 0 failures (0 unexpected) in 0.007 (0.007) seconds
Test Suite 'NoteGotoSnapshotStoreTests' started at 2026-11-29 14:23:24.024
Test Case 'NoteGotoSnapshotStoreTests.testArchivedCatalogNeverReplacesTheWarmLivingSnapshot' started at 2026-11-29 14:23:24.024
Test Case 'NoteGotoSnapshotStoreTests.testArchivedCatalogNeverReplacesTheWarmLivingSnapshot' passed (0.0 seconds)
Test Case 'NoteGotoSnapshotStoreTests.testContentDiffDetectsReplacementVsIdenticalRows' started at 2026-11-29 14:23:24.024
Test Case 'NoteGotoSnapshotStoreTests.testContentDiffDetectsReplacementVsIdenticalRows' passed (0.0 seconds)
Test Case 'NoteGotoSnapshotStoreTests.testEmptyStoreRendersNothingAndNeedsRefresh' started at 2026-11-29 14:23:24.024
Test Case 'NoteGotoSnapshotStoreTests.testEmptyStoreRendersNothingAndNeedsRefresh' passed (0.0 seconds)
Test Case 'NoteGotoSnapshotStoreTests.testInvalidateEmptiesTheStore' started at 2026-11-29 14:23:24.024
Test Case 'NoteGotoSnapshotStoreTests.testInvalidateEmptiesTheStore' passed (0.0 seconds)
Test Case 'NoteGotoSnapshotStoreTests.testLoadingAndUnavailableStatesStayDistinct' started at 2026-11-29 14:23:24.025
Test Case 'NoteGotoSnapshotStoreTests.testLoadingAndUnavailableStatesStayDistinct' passed (0.0 seconds)
Test Case 'NoteGotoSnapshotStoreTests.testOtherBobIdentityNeverRendersAndAlwaysRefreshes' started at 2026-11-29 14:23:24.025
Test Case 'NoteGotoSnapshotStoreTests.testOtherBobIdentityNeverRendersAndAlwaysRefreshes' passed (0.0 seconds)
Test Case 'NoteGotoSnapshotStoreTests.testRelevanceIgnoresDotPathsAndNonNotes' started at 2026-11-29 14:23:24.025
Test Case 'NoteGotoSnapshotStoreTests.testRelevanceIgnoresDotPathsAndNonNotes' passed (0.0 seconds)
Test Case 'NoteGotoSnapshotStoreTests.testSelectionRetentionKeepsTheSameNotePath' started at 2026-11-29 14:23:24.025
Test Case 'NoteGotoSnapshotStoreTests.testSelectionRetentionKeepsTheSameNotePath' passed (0.0 seconds)
Test Case 'NoteGotoSnapshotStoreTests.testStoredSnapshotRendersForSameIdentityUntilStale' started at 2026-11-29 14:23:24.025
Test Case 'NoteGotoSnapshotStoreTests.testStoredSnapshotRendersForSameIdentityUntilStale' passed (0.0 seconds)
Test Suite 'NoteGotoSnapshotStoreTests' passed at 2026-11-29 14:23:24.025
	 Executed 9 tests, with 0 failures (0 unexpected) in 0.001 (0.001) seconds
Test Suite 'ParentTaskPickerPresentationTests' started at 2026-11-29 14:23:24.025
Test Case 'ParentTaskPickerPresentationTests.testBackendCommaContinuationMetadataDecodesFromBobFixtures' started at 2026-11-29 14:23:24.025
Test Case 'ParentTaskPickerPresentationTests.testBackendCommaContinuationMetadataDecodesFromBobFixtures' passed (0.001 seconds)
Test Case 'ParentTaskPickerPresentationTests.testBackendCommaRewriteFixturesCarryExpectedSingleEdit' started at 2026-11-29 14:23:24.026
Test Case 'ParentTaskPickerPresentationTests.testBackendCommaRewriteFixturesCarryExpectedSingleEdit' passed (0.0 seconds)
Test Case 'ParentTaskPickerPresentationTests.testBackendEmptyVaultFixtureUsesCaptureNoteEmptyState' started at 2026-11-29 14:23:24.026
Test Case 'ParentTaskPickerPresentationTests.testBackendEmptyVaultFixtureUsesCaptureNoteEmptyState' passed (0.0 seconds)
Test Case 'ParentTaskPickerPresentationTests.testBackendScopedFixtureKeepsDocumentOrderAndIDOnlyInsert' started at 2026-11-29 14:23:24.027
Test Case 'ParentTaskPickerPresentationTests.testBackendScopedFixtureKeepsDocumentOrderAndIDOnlyInsert' passed (0.001 seconds)
Test Case 'ParentTaskPickerPresentationTests.testBackendVaultFixtureMatchesUnfilteredPresentation' started at 2026-11-29 14:23:24.027
Test Case 'ParentTaskPickerPresentationTests.testBackendVaultFixtureMatchesUnfilteredPresentation' passed (0.002 seconds)
Test Case 'ParentTaskPickerPresentationTests.testDecodingDropsPullsForwardAndKeepsPlusReplacement' started at 2026-11-29 14:23:24.029
Test Case 'ParentTaskPickerPresentationTests.testDecodingDropsPullsForwardAndKeepsPlusReplacement' passed (0.0 seconds)
Test Case 'ParentTaskPickerPresentationTests.testDuplicateRouteRefKeysAreDropped' started at 2026-11-29 14:23:24.030
Test Case 'ParentTaskPickerPresentationTests.testDuplicateRouteRefKeysAreDropped' passed (0.103 seconds)
Test Case 'ParentTaskPickerPresentationTests.testFilterUsesLeadingPlusSigilAndCombinedRoutePlusID' started at 2026-11-29 14:23:24.132
Test Case 'ParentTaskPickerPresentationTests.testFilterUsesLeadingPlusSigilAndCombinedRoutePlusID' passed (0.003 seconds)
Test Case 'ParentTaskPickerPresentationTests.testIDLessActionLineUsesPlusMarker' started at 2026-11-29 14:23:24.135
Test Case 'ParentTaskPickerPresentationTests.testIDLessActionLineUsesPlusMarker' passed (0.002 seconds)
Test Case 'ParentTaskPickerPresentationTests.testIdentifiedActionLineInsertsPlusMarker' started at 2026-11-29 14:23:24.137
Test Case 'ParentTaskPickerPresentationTests.testIdentifiedActionLineInsertsPlusMarker' passed (0.002 seconds)
Test Case 'ParentTaskPickerPresentationTests.testMergeInRoleCarriesTargetTitleContinuationAndBobDetail' started at 2026-11-29 14:23:24.139
Test Case 'ParentTaskPickerPresentationTests.testMergeInRoleCarriesTargetTitleContinuationAndBobDetail' passed (0.0 seconds)
Test Case 'ParentTaskPickerPresentationTests.testNoMatchesEmptyState' started at 2026-11-29 14:23:24.139
Test Case 'ParentTaskPickerPresentationTests.testNoMatchesEmptyState' passed (0.002 seconds)
Test Case 'ParentTaskPickerPresentationTests.testNotebookParentCandidatesAreNoteRowsAndKeepIDLessAssignmentFlow' started at 2026-11-29 14:23:24.141
Test Case 'ParentTaskPickerPresentationTests.testNotebookParentCandidatesAreNoteRowsAndKeepIDLessAssignmentFlow' passed (0.001 seconds)
Test Case 'ParentTaskPickerPresentationTests.testOwnerModeChipAndHeader' started at 2026-11-29 14:23:24.142
Test Case 'ParentTaskPickerPresentationTests.testOwnerModeChipAndHeader' passed (0.0 seconds)
Test Case 'ParentTaskPickerPresentationTests.testOwnerModeDisabledRowAnnouncesAndDoesNotInsert' started at 2026-11-29 14:23:24.142
Test Case 'ParentTaskPickerPresentationTests.testOwnerModeDisabledRowAnnouncesAndDoesNotInsert' passed (0.0 seconds)
Test Case 'ParentTaskPickerPresentationTests.testOwnerModeFixtureDecodesRelationshipAndDisabledRows' started at 2026-11-29 14:23:24.142
Test Case 'ParentTaskPickerPresentationTests.testOwnerModeFixtureDecodesRelationshipAndDisabledRows' passed (0.001 seconds)
Test Case 'ParentTaskPickerPresentationTests.testParentTaskKeyHintsOmitShiftReturn' started at 2026-11-29 14:23:24.143
Test Case 'ParentTaskPickerPresentationTests.testParentTaskKeyHintsOmitShiftReturn' passed (0.0 seconds)
Test Case 'ParentTaskPickerPresentationTests.testProseTerminalVaultOmitsContinuationKeys' started at 2026-11-29 14:23:24.143
Test Case 'ParentTaskPickerPresentationTests.testProseTerminalVaultOmitsContinuationKeys' passed (0.0 seconds)
Test Case 'ParentTaskPickerPresentationTests.testScopedContextIsNotOperatorHandoff' started at 2026-11-29 14:23:24.143
Test Case 'ParentTaskPickerPresentationTests.testScopedContextIsNotOperatorHandoff' passed (0.0 seconds)
Test Case 'ParentTaskPickerPresentationTests.testScopedEmptyCatalogNamesTheNote' started at 2026-11-29 14:23:24.143
Test Case 'ParentTaskPickerPresentationTests.testScopedEmptyCatalogNamesTheNote' passed (0.0 seconds)
Test Case 'ParentTaskPickerPresentationTests.testScopedEmptyQueryKeepsDocumentOrderOneSection' started at 2026-11-29 14:23:24.144
Test Case 'ParentTaskPickerPresentationTests.testScopedEmptyQueryKeepsDocumentOrderOneSection' passed (0.001 seconds)
Test Case 'ParentTaskPickerPresentationTests.testScopedSourceStrings' started at 2026-11-29 14:23:24.144
Test Case 'ParentTaskPickerPresentationTests.testScopedSourceStrings' passed (0.0 seconds)
Test Case 'ParentTaskPickerPresentationTests.testSpacesAreANDTermsAndPreserveBobOrderOnTies' started at 2026-11-29 14:23:24.144
Test Case 'ParentTaskPickerPresentationTests.testSpacesAreANDTermsAndPreserveBobOrderOnTies' passed (0.002 seconds)
Test Case 'ParentTaskPickerPresentationTests.testStatusFieldMatchesAtHalfWeight' started at 2026-11-29 14:23:24.146
Test Case 'ParentTaskPickerPresentationTests.testStatusFieldMatchesAtHalfWeight' passed (0.103 seconds)
Test Case 'ParentTaskPickerPresentationTests.testTaskParentContextRawValue' started at 2026-11-29 14:23:24.249
Test Case 'ParentTaskPickerPresentationTests.testTaskParentContextRawValue' passed (0.0 seconds)
Test Case 'ParentTaskPickerPresentationTests.testTaskParentNeedStatus' started at 2026-11-29 14:23:24.250
Test Case 'ParentTaskPickerPresentationTests.testTaskParentNeedStatus' passed (0.0 seconds)
Test Case 'ParentTaskPickerPresentationTests.testVaultContextIsLonePlusOperator' started at 2026-11-29 14:23:24.250
Test Case 'ParentTaskPickerPresentationTests.testVaultContextIsLonePlusOperator' passed (0.0 seconds)
Test Case 'ParentTaskPickerPresentationTests.testVaultEmptyCatalogState' started at 2026-11-29 14:23:24.250
Test Case 'ParentTaskPickerPresentationTests.testVaultEmptyCatalogState' passed (0.0 seconds)
Test Case 'ParentTaskPickerPresentationTests.testVaultGroupedSectionOrderTitlesAndSubtitles' started at 2026-11-29 14:23:24.250
Test Case 'ParentTaskPickerPresentationTests.testVaultGroupedSectionOrderTitlesAndSubtitles' passed (0.002 seconds)
Test Case 'ParentTaskPickerPresentationTests.testVaultRowsUseRouteRefKeysAndPlusInsertions' started at 2026-11-29 14:23:24.252
Test Case 'ParentTaskPickerPresentationTests.testVaultRowsUseRouteRefKeysAndPlusInsertions' passed (0.002 seconds)
Test Case 'ParentTaskPickerPresentationTests.testVaultSourceStrings' started at 2026-11-29 14:23:24.254
Test Case 'ParentTaskPickerPresentationTests.testVaultSourceStrings' passed (0.0 seconds)
Test Suite 'ParentTaskPickerPresentationTests' passed at 2026-11-29 14:23:24.254
	 Executed 31 tests, with 0 failures (0 unexpected) in 0.229 (0.229) seconds
Test Suite 'PomodoroStartPickerStatusTests' started at 2026-11-29 14:23:24.254
Test Case 'PomodoroStartPickerStatusTests.testAbsentOverrideKeepsExistingStatus' started at 2026-11-29 14:23:24.254
Test Case 'PomodoroStartPickerStatusTests.testAbsentOverrideKeepsExistingStatus' passed (0.0 seconds)
Test Case 'PomodoroStartPickerStatusTests.testFreshLedgerReturnsRunningSessionToFirstFuture' started at 2026-11-29 14:23:24.254
Test Case 'PomodoroStartPickerStatusTests.testFreshLedgerReturnsRunningSessionToFirstFuture' passed (0.0 seconds)
Test Case 'PomodoroStartPickerStatusTests.testIdleKeepsExistingStatus' started at 2026-11-29 14:23:24.254
Test Case 'PomodoroStartPickerStatusTests.testIdleKeepsExistingStatus' passed (0.0 seconds)
Test Case 'PomodoroStartPickerStatusTests.testKeepsLedgerNamesRunningSessionAndRange' started at 2026-11-29 14:23:24.254
Test Case 'PomodoroStartPickerStatusTests.testKeepsLedgerNamesRunningSessionAndRange' passed (0.0 seconds)
Test Case 'PomodoroStartPickerStatusTests.testUnnamedFreshLedgerOverrideUsesVisibleHomesLabel' started at 2026-11-29 14:23:24.254
Test Case 'PomodoroStartPickerStatusTests.testUnnamedFreshLedgerOverrideUsesVisibleHomesLabel' passed (0.0 seconds)
Test Case 'PomodoroStartPickerStatusTests.testUnnamedKeptLedgerOverrideUsesVisibleHomesLabel' started at 2026-11-29 14:23:24.254
Test Case 'PomodoroStartPickerStatusTests.testUnnamedKeptLedgerOverrideUsesVisibleHomesLabel' passed (0.0 seconds)
Test Case 'PomodoroStartPickerStatusTests.testUnnamedRunningSessionOmitsName' started at 2026-11-29 14:23:24.255
Test Case 'PomodoroStartPickerStatusTests.testUnnamedRunningSessionOmitsName' passed (0.1 seconds)
Test Suite 'PomodoroStartPickerStatusTests' passed at 2026-11-29 14:23:24.355
	 Executed 7 tests, with 0 failures (0 unexpected) in 0.101 (0.101) seconds
Test Suite 'PomodoroThemeSwatchesTests' started at 2026-11-29 14:23:24.355
Test Case 'PomodoroThemeSwatchesTests.testAgendaEntryWithoutThemesDecodesEmpty' started at 2026-11-29 14:23:24.355
Test Case 'PomodoroThemeSwatchesTests.testAgendaEntryWithoutThemesDecodesEmpty' passed (0.0 seconds)
Test Case 'PomodoroThemeSwatchesTests.testBudgetDecodesAddedThemeRefs' started at 2026-11-29 14:23:24.355
Test Case 'PomodoroThemeSwatchesTests.testBudgetDecodesAddedThemeRefs' passed (0.0 seconds)
Test Case 'PomodoroThemeSwatchesTests.testDestinationSwatchesFollowAddedRefs' started at 2026-11-29 14:23:24.355
Test Case 'PomodoroThemeSwatchesTests.testDestinationSwatchesFollowAddedRefs' passed (0.0 seconds)
Test Case 'PomodoroThemeSwatchesTests.testExistingDestinationResolvesNeutralWithoutBobRefs' started at 2026-11-29 14:23:24.355
Test Case 'PomodoroThemeSwatchesTests.testExistingDestinationResolvesNeutralWithoutBobRefs' passed (0.0 seconds)
Test Case 'PomodoroThemeSwatchesTests.testHeaderRowCarriesThemeRefsAndHueWords' started at 2026-11-29 14:23:24.356
Test Case 'PomodoroThemeSwatchesTests.testHeaderRowCarriesThemeRefsAndHueWords' passed (0.0 seconds)
Test Case 'PomodoroThemeSwatchesTests.testHeaderRowWithoutRefsKeepsPlainLabel' started at 2026-11-29 14:23:24.356
Test Case 'PomodoroThemeSwatchesTests.testHeaderRowWithoutRefsKeepsPlainLabel' passed (0.0 seconds)
Test Case 'PomodoroThemeSwatchesTests.testOlderBudgetWithoutAddedRefsDecodesEmpty' started at 2026-11-29 14:23:24.356
Test Case 'PomodoroThemeSwatchesTests.testOlderBudgetWithoutAddedRefsDecodesEmpty' passed (0.0 seconds)
Test Case 'PomodoroThemeSwatchesTests.testPreviewSwatchesAreEmptyWithoutABudget' started at 2026-11-29 14:23:24.356
Test Case 'PomodoroThemeSwatchesTests.testPreviewSwatchesAreEmptyWithoutABudget' passed (0.1 seconds)
Test Case 'PomodoroThemeSwatchesTests.testSpanDecodesConfiguredFlag' started at 2026-11-29 14:23:24.456
Test Case 'PomodoroThemeSwatchesTests.testSpanDecodesConfiguredFlag' passed (0.0 seconds)
Test Case 'PomodoroThemeSwatchesTests.testSpanDecodesThemeRefs' started at 2026-11-29 14:23:24.457
Test Case 'PomodoroThemeSwatchesTests.testSpanDecodesThemeRefs' passed (0.0 seconds)
Test Case 'PomodoroThemeSwatchesTests.testSpanWithoutThemesDecodesEmpty' started at 2026-11-29 14:23:24.457
Test Case 'PomodoroThemeSwatchesTests.testSpanWithoutThemesDecodesEmpty' passed (0.1 seconds)
Test Case 'PomodoroThemeSwatchesTests.testSpokenColorsCallOutUnconfiguredAndConfigSources' started at 2026-11-29 14:23:24.557
Test Case 'PomodoroThemeSwatchesTests.testSpokenColorsCallOutUnconfiguredAndConfigSources' passed (0.0 seconds)
Test Case 'PomodoroThemeSwatchesTests.testSpokenColorsCallOutUnknownThemes' started at 2026-11-29 14:23:24.557
Test Case 'PomodoroThemeSwatchesTests.testSpokenColorsCallOutUnknownThemes' passed (0.0 seconds)
Test Case 'PomodoroThemeSwatchesTests.testSpokenColorsNameHuesAndMuted' started at 2026-11-29 14:23:24.557
Test Case 'PomodoroThemeSwatchesTests.testSpokenColorsNameHuesAndMuted' passed (0.0 seconds)
Test Case 'PomodoroThemeSwatchesTests.testSwatchesAreEmptyForBlankNames' started at 2026-11-29 14:23:24.557
Test Case 'PomodoroThemeSwatchesTests.testSwatchesAreEmptyForBlankNames' passed (0.0 seconds)
Test Case 'PomodoroThemeSwatchesTests.testSwatchesCarryUnconfiguredFlag' started at 2026-11-29 14:23:24.558
Test Case 'PomodoroThemeSwatchesTests.testSwatchesCarryUnconfiguredFlag' passed (0.0 seconds)
Test Case 'PomodoroThemeSwatchesTests.testSwatchesKeepFirstRefWhenKeysRepeat' started at 2026-11-29 14:23:24.558
Test Case 'PomodoroThemeSwatchesTests.testSwatchesKeepFirstRefWhenKeysRepeat' passed (0.0 seconds)
Test Case 'PomodoroThemeSwatchesTests.testSwatchesLeaveUnknownComponentsNeutral' started at 2026-11-29 14:23:24.558
Test Case 'PomodoroThemeSwatchesTests.testSwatchesLeaveUnknownComponentsNeutral' passed (0.0 seconds)
Test Case 'PomodoroThemeSwatchesTests.testSwatchesMatchKeysCaseInsensitively' started at 2026-11-29 14:23:24.558
Test Case 'PomodoroThemeSwatchesTests.testSwatchesMatchKeysCaseInsensitively' passed (0.0 seconds)
Test Case 'PomodoroThemeSwatchesTests.testSwatchesResolveComponentsInOrder' started at 2026-11-29 14:23:24.558
Test Case 'PomodoroThemeSwatchesTests.testSwatchesResolveComponentsInOrder' passed (0.0 seconds)
Test Suite 'PomodoroThemeSwatchesTests' passed at 2026-11-29 14:23:24.558
	 Executed 20 tests, with 0 failures (0 unexpected) in 0.203 (0.203) seconds
Test Suite 'ProjectTaskMovePickerPresentationTests' started at 2026-11-29 14:23:24.558
Test Case 'ProjectTaskMovePickerPresentationTests.testActionLineUsesConsequence' started at 2026-11-29 14:23:24.558
Test Case 'ProjectTaskMovePickerPresentationTests.testActionLineUsesConsequence' passed (0.002 seconds)
Test Case 'ProjectTaskMovePickerPresentationTests.testDescriptorDecodesDotAlias' started at 2026-11-29 14:23:24.560
Test Case 'ProjectTaskMovePickerPresentationTests.testDescriptorDecodesDotAlias' passed (0.0 seconds)
Test Case 'ProjectTaskMovePickerPresentationTests.testDescriptorDecodesMoveKindWithDestinationAndContinuation' started at 2026-11-29 14:23:24.560
Test Case 'ProjectTaskMovePickerPresentationTests.testDescriptorDecodesMoveKindWithDestinationAndContinuation' passed (0.0 seconds)
Test Case 'ProjectTaskMovePickerPresentationTests.testDisabledRowsAreDimmedAndHiddenRowsMuted' started at 2026-11-29 14:23:24.560
Test Case 'ProjectTaskMovePickerPresentationTests.testDisabledRowsAreDimmedAndHiddenRowsMuted' passed (0.001 seconds)
Test Case 'ProjectTaskMovePickerPresentationTests.testEmptyQueryKeepsDocumentOrderWithSectionGroups' started at 2026-11-29 14:23:24.562
Test Case 'ProjectTaskMovePickerPresentationTests.testEmptyQueryKeepsDocumentOrderWithSectionGroups' passed (0.001 seconds)
Test Case 'ProjectTaskMovePickerPresentationTests.testHeaderDecodesTolerantly' started at 2026-11-29 14:23:24.563
Test Case 'ProjectTaskMovePickerPresentationTests.testHeaderDecodesTolerantly' passed (0.0 seconds)
Test Case 'ProjectTaskMovePickerPresentationTests.testMoveContextTitleAndHeader' started at 2026-11-29 14:23:24.563
Test Case 'ProjectTaskMovePickerPresentationTests.testMoveContextTitleAndHeader' passed (0.0 seconds)
Test Case 'ProjectTaskMovePickerPresentationTests.testMoveKeyHints' started at 2026-11-29 14:23:24.564
Test Case 'ProjectTaskMovePickerPresentationTests.testMoveKeyHints' passed (0.0 seconds)
Test Case 'ProjectTaskMovePickerPresentationTests.testMoveNeedStatusText' started at 2026-11-29 14:23:24.564
Test Case 'ProjectTaskMovePickerPresentationTests.testMoveNeedStatusText' passed (0.0 seconds)
Test Case 'ProjectTaskMovePickerPresentationTests.testMoveRowContent' started at 2026-11-29 14:23:24.564
Test Case 'ProjectTaskMovePickerPresentationTests.testMoveRowContent' passed (0.0 seconds)
Test Case 'ProjectTaskMovePickerPresentationTests.testMoveSourceStrings' started at 2026-11-29 14:23:24.564
Test Case 'ProjectTaskMovePickerPresentationTests.testMoveSourceStrings' passed (0.0 seconds)
Test Case 'ProjectTaskMovePickerPresentationTests.testMoveSpanColours' started at 2026-11-29 14:23:24.564
Test Case 'ProjectTaskMovePickerPresentationTests.testMoveSpanColours' passed (0.0 seconds)
Test Case 'ProjectTaskMovePickerPresentationTests.testResponseDecodesMoveHeader' started at 2026-11-29 14:23:24.564
/tmp/bob-mac-capture-s0.2-athena-verify-1795980100/Tests/CaptureCoreTests/ProjectTaskMovePickerPresentationTests.swift:161: ProjectTaskMovePickerPresentationTests.testResponseDecodesMoveHeader : Test skipped - move-complete-mc1 fixture missing
Test Case 'ProjectTaskMovePickerPresentationTests.testResponseDecodesMoveHeader' skipped (0.0 seconds)
Test Case 'ProjectTaskMovePickerPresentationTests.testRowsUseRouteRefKeysAndPendingBlockID' started at 2026-11-29 14:23:24.565
Test Case 'ProjectTaskMovePickerPresentationTests.testRowsUseRouteRefKeysAndPendingBlockID' passed (0.001 seconds)
Test Suite 'ProjectTaskMovePickerPresentationTests' passed at 2026-11-29 14:23:24.566
	 Executed 14 tests, with 1 test skipped and 0 failures (0 unexpected) in 0.008 (0.008) seconds
Test Suite 'PullInLinkStateTests' started at 2026-11-29 14:23:24.566
Test Case 'PullInLinkStateTests.testAcceptEditInsertsBobsLinkOnlyForUsableRows' started at 2026-11-29 14:23:24.566
Test Case 'PullInLinkStateTests.testAcceptEditInsertsBobsLinkOnlyForUsableRows' passed (0.001 seconds)
Test Case 'PullInLinkStateTests.testAcceptFallsBackWhenCursorAfterIsUnusable' started at 2026-11-29 14:23:24.566
Test Case 'PullInLinkStateTests.testAcceptFallsBackWhenCursorAfterIsUnusable' passed (0.0 seconds)
Test Case 'PullInLinkStateTests.testAcceptInsertsAtBytesAndLandsCaret' started at 2026-11-29 14:23:24.567
Test Case 'PullInLinkStateTests.testAcceptInsertsAtBytesAndLandsCaret' passed (0.0 seconds)
Test Case 'PullInLinkStateTests.testAcceptRejectsEditedText' started at 2026-11-29 14:23:24.567
Test Case 'PullInLinkStateTests.testAcceptRejectsEditedText' passed (0.0 seconds)
Test Case 'PullInLinkStateTests.testAcceptRejectsRacedCaret' started at 2026-11-29 14:23:24.567
Test Case 'PullInLinkStateTests.testAcceptRejectsRacedCaret' passed (0.0 seconds)
Test Case 'PullInLinkStateTests.testAcceptRejectsSplitRange' started at 2026-11-29 14:23:24.567
Test Case 'PullInLinkStateTests.testAcceptRejectsSplitRange' passed (0.0 seconds)
Test Case 'PullInLinkStateTests.testAnIdentifiedRowWithoutALinkIsUnavailable' started at 2026-11-29 14:23:24.567
Test Case 'PullInLinkStateTests.testAnIdentifiedRowWithoutALinkIsUnavailable' passed (0.0 seconds)
Test Case 'PullInLinkStateTests.testBandHeightCountsHeaderRowsAndDetail' started at 2026-11-29 14:23:24.567
Test Case 'PullInLinkStateTests.testBandHeightCountsHeaderRowsAndDetail' passed (0.0 seconds)
Test Case 'PullInLinkStateTests.testBeginNameOpensStageAgainstTheLiveField' started at 2026-11-29 14:23:24.567
Test Case 'PullInLinkStateTests.testBeginNameOpensStageAgainstTheLiveField' passed (0.0 seconds)
Test Case 'PullInLinkStateTests.testCancelNameReturnsToTheListWithFilterAndSelectionIntact' started at 2026-11-29 14:23:24.568
Test Case 'PullInLinkStateTests.testCancelNameReturnsToTheListWithFilterAndSelectionIntact' passed (0.0 seconds)
Test Case 'PullInLinkStateTests.testCloseConsumesOnce' started at 2026-11-29 14:23:24.568
Test Case 'PullInLinkStateTests.testCloseConsumesOnce' passed (0.0 seconds)
Test Case 'PullInLinkStateTests.testClosedUntilBobReportsAField' started at 2026-11-29 14:23:24.568
Test Case 'PullInLinkStateTests.testClosedUntilBobReportsAField' passed (0.0 seconds)
Test Case 'PullInLinkStateTests.testEmptyFieldOpensBandWithZeroRows' started at 2026-11-29 14:23:24.568
Test Case 'PullInLinkStateTests.testEmptyFieldOpensBandWithZeroRows' passed (0.0 seconds)
Test Case 'PullInLinkStateTests.testHeaderCopy' started at 2026-11-29 14:23:24.568
Test Case 'PullInLinkStateTests.testHeaderCopy' passed (0.0 seconds)
Test Case 'PullInLinkStateTests.testLinkTokenFindsATaskReplacementThatStartsWithItsOpener' started at 2026-11-29 14:23:24.568
Test Case 'PullInLinkStateTests.testLinkTokenFindsATaskReplacementThatStartsWithItsOpener' passed (0.0 seconds)
Test Case 'PullInLinkStateTests.testMatchRangesMarkEveryQueryTermCaseInsensitively' started at 2026-11-29 14:23:24.568
Test Case 'PullInLinkStateTests.testMatchRangesMarkEveryQueryTermCaseInsensitively' passed (0.0 seconds)
Test Case 'PullInLinkStateTests.testMoveAboveTopClearsSelectionButKeepsBand' started at 2026-11-29 14:23:24.569
Test Case 'PullInLinkStateTests.testMoveAboveTopClearsSelectionButKeepsBand' passed (0.0 seconds)
Test Case 'PullInLinkStateTests.testMoveClampsAtBottomWithoutWrap' started at 2026-11-29 14:23:24.569
Test Case 'PullInLinkStateTests.testMoveClampsAtBottomWithoutWrap' passed (0.0 seconds)
Test Case 'PullInLinkStateTests.testNameStageSpliceNeverTouchesAChangedDraft' started at 2026-11-29 14:23:24.569
Test Case 'PullInLinkStateTests.testNameStageSpliceNeverTouchesAChangedDraft' passed (0.0 seconds)
Test Case 'PullInLinkStateTests.testNameStageValidatesEditsAndCyclesSuggestions' started at 2026-11-29 14:23:24.569
Test Case 'PullInLinkStateTests.testNameStageValidatesEditsAndCyclesSuggestions' passed (0.1 seconds)
Test Case 'PullInLinkStateTests.testNilContextClosesBand' started at 2026-11-29 14:23:24.670
Test Case 'PullInLinkStateTests.testNilContextClosesBand' passed (0.0 seconds)
Test Case 'PullInLinkStateTests.testOpensWithoutSelectionLeavesBandUnselected' started at 2026-11-29 14:23:24.670
Test Case 'PullInLinkStateTests.testOpensWithoutSelectionLeavesBandUnselected' passed (0.1 seconds)
Test Case 'PullInLinkStateTests.testPromptsOwnTaskIsDimmedByNotePathAndBlockID' started at 2026-11-29 14:23:24.770
Test Case 'PullInLinkStateTests.testPromptsOwnTaskIsDimmedByNotePathAndBlockID' passed (0.0 seconds)
Test Case 'PullInLinkStateTests.testQueryTextReadsReplacementToCursor' started at 2026-11-29 14:23:24.770
Test Case 'PullInLinkStateTests.testQueryTextReadsReplacementToCursor' passed (0.0 seconds)
Test Case 'PullInLinkStateTests.testReceiveOpensBandAndSelectsFirstRow' started at 2026-11-29 14:23:24.771
Test Case 'PullInLinkStateTests.testReceiveOpensBandAndSelectsFirstRow' passed (0.0 seconds)
Test Case 'PullInLinkStateTests.testSelectRejectsUnknownKeys' started at 2026-11-29 14:23:24.771
Test Case 'PullInLinkStateTests.testSelectRejectsUnknownKeys' passed (0.0 seconds)
Test Case 'PullInLinkStateTests.testStaleGenerationIsDropped' started at 2026-11-29 14:23:24.771
Test Case 'PullInLinkStateTests.testStaleGenerationIsDropped' passed (0.0 seconds)
Test Case 'PullInLinkStateTests.testTabAcceptsOnlyRowsThatInsertOrName' started at 2026-11-29 14:23:24.771
Test Case 'PullInLinkStateTests.testTabAcceptsOnlyRowsThatInsertOrName' passed (0.0 seconds)
Test Case 'PullInLinkStateTests.testTaskRowActionsFollowBobsFlags' started at 2026-11-29 14:23:24.772
Test Case 'PullInLinkStateTests.testTaskRowActionsFollowBobsFlags' passed (0.0 seconds)
Test Case 'PullInLinkStateTests.testTaskRowContentDimsAndLabelsTheSubject' started at 2026-11-29 14:23:24.772
Test Case 'PullInLinkStateTests.testTaskRowContentDimsAndLabelsTheSubject' passed (0.0 seconds)
Test Case 'PullInLinkStateTests.testTaskRowContentGroupsCapsulesBadgesAndLocator' started at 2026-11-29 14:23:24.772
Test Case 'PullInLinkStateTests.testTaskRowContentGroupsCapsulesBadgesAndLocator' passed (0.001 seconds)
Test Case 'PullInLinkStateTests.testTasksDetailLinesNameWhatReturnDoes' started at 2026-11-29 14:23:24.773
Test Case 'PullInLinkStateTests.testTasksDetailLinesNameWhatReturnDoes' passed (0.001 seconds)
Test Case 'PullInLinkStateTests.testTasksHeaderAndHeights' started at 2026-11-29 14:23:24.773
Test Case 'PullInLinkStateTests.testTasksHeaderAndHeights' passed (0.0 seconds)
Test Case 'PullInLinkStateTests.testTasksQueryDropsTheOpener' started at 2026-11-29 14:23:24.774
Test Case 'PullInLinkStateTests.testTasksQueryDropsTheOpener' passed (0.0 seconds)
Test Case 'PullInLinkStateTests.testTheNameStageOwnsTheBandUntilItEnds' started at 2026-11-29 14:23:24.774
Test Case 'PullInLinkStateTests.testTheNameStageOwnsTheBandUntilItEnds' passed (0.0 seconds)
Test Case 'PullInLinkStateTests.testWindowFollowsTheSelectionThroughLongTaskLists' started at 2026-11-29 14:23:24.774
Test Case 'PullInLinkStateTests.testWindowFollowsTheSelectionThroughLongTaskLists' passed (0.003 seconds)
Test Suite 'PullInLinkStateTests' passed at 2026-11-29 14:23:24.777
	 Executed 36 tests, with 0 failures (0 unexpected) in 0.211 (0.211) seconds
Test Suite 'SimilarTasksBandEditsTests' started at 2026-11-29 14:23:24.777
Test Case 'SimilarTasksBandEditsTests.testAnnouncements' started at 2026-11-29 14:23:24.777
Test Case 'SimilarTasksBandEditsTests.testAnnouncements' passed (0.0 seconds)
Test Case 'SimilarTasksBandEditsTests.testDiscardDeletesDiscardRange' started at 2026-11-29 14:23:24.777
Test Case 'SimilarTasksBandEditsTests.testDiscardDeletesDiscardRange' passed (0.0 seconds)
Test Case 'SimilarTasksBandEditsTests.testExplicitNoteReplacementReplacesRouteRange' started at 2026-11-29 14:23:24.777
Test Case 'SimilarTasksBandEditsTests.testExplicitNoteReplacementReplacesRouteRange' passed (0.0 seconds)
Test Case 'SimilarTasksBandEditsTests.testExplicitReplacementSplicesIDLessRow' started at 2026-11-29 14:23:24.777
Test Case 'SimilarTasksBandEditsTests.testExplicitReplacementSplicesIDLessRow' passed (0.0 seconds)
Test Case 'SimilarTasksBandEditsTests.testFocusedFooterHintNamesDefault' started at 2026-11-29 14:23:24.777
Test Case 'SimilarTasksBandEditsTests.testFocusedFooterHintNamesDefault' passed (0.0 seconds)
Test Case 'SimilarTasksBandEditsTests.testMissingReplacementReturnsNil' started at 2026-11-29 14:23:24.777
Test Case 'SimilarTasksBandEditsTests.testMissingReplacementReturnsNil' passed (0.0 seconds)
Test Case 'SimilarTasksBandEditsTests.testNoteAppendsWhenRouteRangeIsNull' started at 2026-11-29 14:23:24.778
Test Case 'SimilarTasksBandEditsTests.testNoteAppendsWhenRouteRangeIsNull' passed (0.0 seconds)
Test Case 'SimilarTasksBandEditsTests.testNoteReplacesRouteRange' started at 2026-11-29 14:23:24.778
Test Case 'SimilarTasksBandEditsTests.testNoteReplacesRouteRange' passed (0.0 seconds)
Test Case 'SimilarTasksBandEditsTests.testOpenNeverEdits' started at 2026-11-29 14:23:24.778
Test Case 'SimilarTasksBandEditsTests.testOpenNeverEdits' passed (0.0 seconds)
Test Case 'SimilarTasksBandEditsTests.testOrderedActionsFollowStripOrder' started at 2026-11-29 14:23:24.778
Test Case 'SimilarTasksBandEditsTests.testOrderedActionsFollowStripOrder' passed (0.0 seconds)
Test Case 'SimilarTasksBandEditsTests.testRelateAppendsAtMarker' started at 2026-11-29 14:23:24.778
Test Case 'SimilarTasksBandEditsTests.testRelateAppendsAtMarker' passed (0.0 seconds)
Test Suite 'SimilarTasksBandEditsTests' passed at 2026-11-29 14:23:24.778
	 Executed 11 tests, with 0 failures (0 unexpected) in 0.001 (0.001) seconds
Test Suite 'SimilarTasksBandPolicyTests' started at 2026-11-29 14:23:24.778
Test Case 'SimilarTasksBandPolicyTests.testBulkRowsAreOnePerItemNumberedAcrossDraftAndCappedAtFive' started at 2026-11-29 14:23:24.778
Test Case 'SimilarTasksBandPolicyTests.testBulkRowsAreOnePerItemNumberedAcrossDraftAndCappedAtFive' passed (0.0 seconds)
Test Case 'SimilarTasksBandPolicyTests.testHoldKeepsOnlyPreviouslyVisibleRowsAndLinkedTaskStaysInPlace' started at 2026-11-29 14:23:24.778
Test Case 'SimilarTasksBandPolicyTests.testHoldKeepsOnlyPreviouslyVisibleRowsAndLinkedTaskStaysInPlace' passed (0.0 seconds)
Test Case 'SimilarTasksBandPolicyTests.testModeAndEmptyCountGateKeepTheBandAbsent' started at 2026-11-29 14:23:24.779
Test Case 'SimilarTasksBandPolicyTests.testModeAndEmptyCountGateKeepTheBandAbsent' passed (0.0 seconds)
Test Case 'SimilarTasksBandPolicyTests.testPendingFreezesRowsAndFocusUntilTheSettledResponse' started at 2026-11-29 14:23:24.779
Test Case 'SimilarTasksBandPolicyTests.testPendingFreezesRowsAndFocusUntilTheSettledResponse' passed (0.0 seconds)
Test Case 'SimilarTasksBandPolicyTests.testPendingPreservesReveal' started at 2026-11-29 14:23:24.779
Test Case 'SimilarTasksBandPolicyTests.testPendingPreservesReveal' passed (0.0 seconds)
Test Case 'SimilarTasksBandPolicyTests.testReduceStoresTheParseItemCount' started at 2026-11-29 14:23:24.779
Test Case 'SimilarTasksBandPolicyTests.testReduceStoresTheParseItemCount' passed (0.0 seconds)
Test Case 'SimilarTasksBandPolicyTests.testRenderGateDropsTheBandWhenParseItemCountChanges' started at 2026-11-29 14:23:24.779
Test Case 'SimilarTasksBandPolicyTests.testRenderGateDropsTheBandWhenParseItemCountChanges' passed (0.0 seconds)
Test Case 'SimilarTasksBandPolicyTests.testRenderGateDropsTheBandWhenParseModeChanges' started at 2026-11-29 14:23:24.779
Test Case 'SimilarTasksBandPolicyTests.testRenderGateDropsTheBandWhenParseModeChanges' passed (0.0 seconds)
Test Case 'SimilarTasksBandPolicyTests.testRenderGateKeepsHeldRowsWhenParseIsEmpty' started at 2026-11-29 14:23:24.780
Test Case 'SimilarTasksBandPolicyTests.testRenderGateKeepsHeldRowsWhenParseIsEmpty' passed (0.0 seconds)
Test Case 'SimilarTasksBandPolicyTests.testRevealClampedToBobLimitAndDroppedWhenExhausted' started at 2026-11-29 14:23:24.780
Test Case 'SimilarTasksBandPolicyTests.testRevealClampedToBobLimitAndDroppedWhenExhausted' passed (0.0 seconds)
Test Case 'SimilarTasksBandPolicyTests.testRevealDropsWhenHiddenMatchesVanish' started at 2026-11-29 14:23:24.780
Test Case 'SimilarTasksBandPolicyTests.testRevealDropsWhenHiddenMatchesVanish' passed (0.0 seconds)
Test Case 'SimilarTasksBandPolicyTests.testRevealShowsNextHiddenMatchesUpToTheDraftCap' started at 2026-11-29 14:23:24.780
Test Case 'SimilarTasksBandPolicyTests.testRevealShowsNextHiddenMatchesUpToTheDraftCap' passed (0.0 seconds)
Test Case 'SimilarTasksBandPolicyTests.testSingleItemShowsTwoRowsAndCountsTheOverflow' started at 2026-11-29 14:23:24.780
Test Case 'SimilarTasksBandPolicyTests.testSingleItemShowsTwoRowsAndCountsTheOverflow' passed (0.0 seconds)
Test Case 'SimilarTasksBandPolicyTests.testSingleTaskInMixedBulkDraftUsesBulkLayoutFromBobParseCount' started at 2026-11-29 14:23:24.780
Test Case 'SimilarTasksBandPolicyTests.testSingleTaskInMixedBulkDraftUsesBulkLayoutFromBobParseCount' passed (0.0 seconds)
Test Suite 'SimilarTasksBandPolicyTests' passed at 2026-11-29 14:23:24.781
	 Executed 14 tests, with 0 failures (0 unexpected) in 0.002 (0.002) seconds
Test Suite 'SimilarTasksBandPresentationTests' started at 2026-11-29 14:23:24.781
Test Case 'SimilarTasksBandPresentationTests.testFoldBeforeScrollUsesFullHeightAndDoesNotOscillate' started at 2026-11-29 14:23:24.781
Test Case 'SimilarTasksBandPresentationTests.testFoldBeforeScrollUsesFullHeightAndDoesNotOscillate' passed (0.0 seconds)
Test Case 'SimilarTasksBandPresentationTests.testFoldedLineAndCommandHint' started at 2026-11-29 14:23:24.781
Test Case 'SimilarTasksBandPresentationTests.testFoldedLineAndCommandHint' passed (0.0 seconds)
Test Case 'SimilarTasksBandPresentationTests.testRowAccessibilityLabelJoinsTitleCapsuleRouteAndStatus' started at 2026-11-29 14:23:24.781
Test Case 'SimilarTasksBandPresentationTests.testRowAccessibilityLabelJoinsTitleCapsuleRouteAndStatus' passed (0.0 seconds)
Test Case 'SimilarTasksBandPresentationTests.testSettledAnnouncementNamesASingleRowAndCountsMany' started at 2026-11-29 14:23:24.781
Test Case 'SimilarTasksBandPresentationTests.testSettledAnnouncementNamesASingleRowAndCountsMany' passed (0.0 seconds)
Test Case 'SimilarTasksBandPresentationTests.testTitleRunsEmphasizeBobMatchedRanges' started at 2026-11-29 14:23:24.781
Test Case 'SimilarTasksBandPresentationTests.testTitleRunsEmphasizeBobMatchedRanges' passed (0.0 seconds)
Test Case 'SimilarTasksBandPresentationTests.testWarningAndClosedCapsulesAndLinkedHoldCapsules' started at 2026-11-29 14:23:24.781
Test Case 'SimilarTasksBandPresentationTests.testWarningAndClosedCapsulesAndLinkedHoldCapsules' passed (0.0 seconds)
Test Suite 'SimilarTasksBandPresentationTests' passed at 2026-11-29 14:23:24.781
	 Executed 6 tests, with 0 failures (0 unexpected) in 0.001 (0.001) seconds
Test Suite 'SnoozeWakeListTests' started at 2026-11-29 14:23:24.781
Test Case 'SnoozeWakeListTests.testAddDecodesUnknownStatusTolerantly' started at 2026-11-29 14:23:24.781
Test Case 'SnoozeWakeListTests.testAddDecodesUnknownStatusTolerantly' passed (0.001 seconds)
Test Case 'SnoozeWakeListTests.testDecodesSchema1ListWithCapabilities' started at 2026-11-29 14:23:24.782
Test Case 'SnoozeWakeListTests.testDecodesSchema1ListWithCapabilities' passed (0.001 seconds)
Test Case 'SnoozeWakeListTests.testDecodesSuccessfulAddResponse' started at 2026-11-29 14:23:24.783
Test Case 'SnoozeWakeListTests.testDecodesSuccessfulAddResponse' passed (0.0 seconds)
Test Case 'SnoozeWakeListTests.testIneligibleRowsStayIneligible' started at 2026-11-29 14:23:24.783
Test Case 'SnoozeWakeListTests.testIneligibleRowsStayIneligible' passed (0.0 seconds)
Test Case 'SnoozeWakeListTests.testMissingEligibilityIsNotPermission' started at 2026-11-29 14:23:24.783
Test Case 'SnoozeWakeListTests.testMissingEligibilityIsNotPermission' passed (0.0 seconds)
Test Case 'SnoozeWakeListTests.testOlderBobWithoutCapabilityDisablesOnlyNotice' started at 2026-11-29 14:23:24.783
Test Case 'SnoozeWakeListTests.testOlderBobWithoutCapabilityDisablesOnlyNotice' passed (0.0 seconds)
Test Case 'SnoozeWakeListTests.testOnlyAddedProvesAWrite' started at 2026-11-29 14:23:24.783
Test Case 'SnoozeWakeListTests.testOnlyAddedProvesAWrite' passed (0.0 seconds)
Test Case 'SnoozeWakeListTests.testUnknownRowFieldsDecodeTolerantly' started at 2026-11-29 14:23:24.784
Test Case 'SnoozeWakeListTests.testUnknownRowFieldsDecodeTolerantly' passed (0.0 seconds)
Test Suite 'SnoozeWakeListTests' passed at 2026-11-29 14:23:24.784
	 Executed 8 tests, with 0 failures (0 unexpected) in 0.002 (0.002) seconds
Test Suite 'SnoozeWakeNoticePolicyTests' started at 2026-11-29 14:23:24.784
Test Case 'SnoozeWakeNoticePolicyTests.testAbsentAgendaFieldsDoNotHold' started at 2026-11-29 14:23:24.784
Test Case 'SnoozeWakeNoticePolicyTests.testAbsentAgendaFieldsDoNotHold' passed (0.003 seconds)
Test Case 'SnoozeWakeNoticePolicyTests.testAnnouncementsDisabledDiscards' started at 2026-11-29 14:23:24.787
Test Case 'SnoozeWakeNoticePolicyTests.testAnnouncementsDisabledDiscards' passed (0.001 seconds)
Test Case 'SnoozeWakeNoticePolicyTests.testBufferedSpanNeverHoldsOutsideActualSpan' started at 2026-11-29 14:23:24.788
Test Case 'SnoozeWakeNoticePolicyTests.testBufferedSpanNeverHoldsOutsideActualSpan' passed (0.003 seconds)
Test Case 'SnoozeWakeNoticePolicyTests.testCancelledRowsNeverHold' started at 2026-11-29 14:23:24.791
Test Case 'SnoozeWakeNoticePolicyTests.testCancelledRowsNeverHold' passed (0.003 seconds)
Test Case 'SnoozeWakeNoticePolicyTests.testCombinedAwaySignalsReportAll' started at 2026-11-29 14:23:24.794
Test Case 'SnoozeWakeNoticePolicyTests.testCombinedAwaySignalsReportAll' passed (0.002 seconds)
Test Case 'SnoozeWakeNoticePolicyTests.testDSTWallTimesUseBobOffset' started at 2026-11-29 14:23:24.796
Test Case 'SnoozeWakeNoticePolicyTests.testDSTWallTimesUseBobOffset' passed (0.004 seconds)
Test Case 'SnoozeWakeNoticePolicyTests.testDifferingSystemZoneUsesBobOffset' started at 2026-11-29 14:23:24.799
Test Case 'SnoozeWakeNoticePolicyTests.testDifferingSystemZoneUsesBobOffset' passed (0.104 seconds)
Test Case 'SnoozeWakeNoticePolicyTests.testDistinctIDsQueueWithoutReplacing' started at 2026-11-29 14:23:24.903
Test Case 'SnoozeWakeNoticePolicyTests.testDistinctIDsQueueWithoutReplacing' passed (0.002 seconds)
Test Case 'SnoozeWakeNoticePolicyTests.testDuplicateIDsNeverReplay' started at 2026-11-29 14:23:24.906
Test Case 'SnoozeWakeNoticePolicyTests.testDuplicateIDsNeverReplay' passed (0.002 seconds)
Test Case 'SnoozeWakeNoticePolicyTests.testEachAwaySignalHoldsIndependently' started at 2026-11-29 14:23:24.907
Test Case 'SnoozeWakeNoticePolicyTests.testEachAwaySignalHoldsIndependently' passed (0.003 seconds)
Test Case 'SnoozeWakeNoticePolicyTests.testEmptyAndFailedVerificationDrop' started at 2026-11-29 14:23:24.910
Test Case 'SnoozeWakeNoticePolicyTests.testEmptyAndFailedVerificationDrop' passed (0.002 seconds)
Test Case 'SnoozeWakeNoticePolicyTests.testFourHourCutoff' started at 2026-11-29 14:23:24.913
Test Case 'SnoozeWakeNoticePolicyTests.testFourHourCutoff' passed (0.002 seconds)
Test Case 'SnoozeWakeNoticePolicyTests.testFutureDatedReceiptsNeverReplay' started at 2026-11-29 14:23:24.915
Test Case 'SnoozeWakeNoticePolicyTests.testFutureDatedReceiptsNeverReplay' passed (0.002 seconds)
Test Case 'SnoozeWakeNoticePolicyTests.testHoldTogglesApplyIndependently' started at 2026-11-29 14:23:24.916
Test Case 'SnoozeWakeNoticePolicyTests.testHoldTogglesApplyIndependently' passed (0.002 seconds)
Test Case 'SnoozeWakeNoticePolicyTests.testIdleThresholdBoundary' started at 2026-11-29 14:23:24.919
Test Case 'SnoozeWakeNoticePolicyTests.testIdleThresholdBoundary' passed (0.002 seconds)
Test Case 'SnoozeWakeNoticePolicyTests.testImmediateActiveDeliveryShows' started at 2026-11-29 14:23:24.921
Test Case 'SnoozeWakeNoticePolicyTests.testImmediateActiveDeliveryShows' passed (0.002 seconds)
Test Case 'SnoozeWakeNoticePolicyTests.testInvalidTimestampsDrop' started at 2026-11-29 14:23:24.923
Test Case 'SnoozeWakeNoticePolicyTests.testInvalidTimestampsDrop' passed (0.001 seconds)
Test Case 'SnoozeWakeNoticePolicyTests.testMeetingEndBoundaryIsExclusive' started at 2026-11-29 14:23:24.924
Test Case 'SnoozeWakeNoticePolicyTests.testMeetingEndBoundaryIsExclusive' passed (0.006 seconds)
Test Case 'SnoozeWakeNoticePolicyTests.testMidnightZoneSplitUsesBobDay' started at 2026-11-29 14:23:24.930
Test Case 'SnoozeWakeNoticePolicyTests.testMidnightZoneSplitUsesBobDay' passed (0.002 seconds)
Test Case 'SnoozeWakeNoticePolicyTests.testMissingListVaultNeverAnnounces' started at 2026-11-29 14:23:24.931
Test Case 'SnoozeWakeNoticePolicyTests.testMissingListVaultNeverAnnounces' passed (0.002 seconds)
Test Case 'SnoozeWakeNoticePolicyTests.testNextMeetingStartSchedulesReevaluation' started at 2026-11-29 14:23:24.933
Test Case 'SnoozeWakeNoticePolicyTests.testNextMeetingStartSchedulesReevaluation' passed (0.004 seconds)
Test Case 'SnoozeWakeNoticePolicyTests.testNoAgendaHoldsWithVisibleReason' started at 2026-11-29 14:23:24.937
Test Case 'SnoozeWakeNoticePolicyTests.testNoAgendaHoldsWithVisibleReason' passed (0.001 seconds)
Test Case 'SnoozeWakeNoticePolicyTests.testOffsetAndDSTInstantsMatchAcrossZones' started at 2026-11-29 14:23:24.938
Test Case 'SnoozeWakeNoticePolicyTests.testOffsetAndDSTInstantsMatchAcrossZones' passed (0.002 seconds)
Test Case 'SnoozeWakeNoticePolicyTests.testOverlappingMeetingsHoldPastFirstEnd' started at 2026-11-29 14:23:24.940
Test Case 'SnoozeWakeNoticePolicyTests.testOverlappingMeetingsHoldPastFirstEnd' passed (0.005 seconds)
Test Case 'SnoozeWakeNoticePolicyTests.testOverlappingMeetingsHoldUntilEarliestEnd' started at 2026-11-29 14:23:24.945
Test Case 'SnoozeWakeNoticePolicyTests.testOverlappingMeetingsHoldUntilEarliestEnd' passed (0.006 seconds)
Test Case 'SnoozeWakeNoticePolicyTests.testPartialVerificationShowsMatchingRows' started at 2026-11-29 14:23:24.950
Test Case 'SnoozeWakeNoticePolicyTests.testPartialVerificationShowsMatchingRows' passed (0.002 seconds)
Test Case 'SnoozeWakeNoticePolicyTests.testSecondHoldDuringVerificationSupersedesTimer' started at 2026-11-29 14:23:24.952
Test Case 'SnoozeWakeNoticePolicyTests.testSecondHoldDuringVerificationSupersedesTimer' passed (0.002 seconds)
Test Case 'SnoozeWakeNoticePolicyTests.testStalePhaseLabelIsNeverTrusted' started at 2026-11-29 14:23:24.954
Test Case 'SnoozeWakeNoticePolicyTests.testStalePhaseLabelIsNeverTrusted' passed (0.005 seconds)
Test Case 'SnoozeWakeNoticePolicyTests.testStaleReceiptDateNeverCombinesWithNewClock' started at 2026-11-29 14:23:24.959
Test Case 'SnoozeWakeNoticePolicyTests.testStaleReceiptDateNeverCombinesWithNewClock' passed (0.001 seconds)
Test Case 'SnoozeWakeNoticePolicyTests.testStaleSameDayAgendaStillSuppliesEvents' started at 2026-11-29 14:23:24.961
Test Case 'SnoozeWakeNoticePolicyTests.testStaleSameDayAgendaStillSuppliesEvents' passed (0.003 seconds)
Test Case 'SnoozeWakeNoticePolicyTests.testSymlinkedVaultResolves' started at 2026-11-29 14:23:24.963
Test Case 'SnoozeWakeNoticePolicyTests.testSymlinkedVaultResolves' passed (0.002 seconds)
Test Case 'SnoozeWakeNoticePolicyTests.testUnheldUnverifiedWorkVerifiesImmediately' started at 2026-11-29 14:23:24.965
Test Case 'SnoozeWakeNoticePolicyTests.testUnheldUnverifiedWorkVerifiesImmediately' passed (0.001 seconds)
Test Case 'SnoozeWakeNoticePolicyTests.testUnverifiedDefersDayVaultAndDuplicate' started at 2026-11-29 14:23:24.967
Test Case 'SnoozeWakeNoticePolicyTests.testUnverifiedDefersDayVaultAndDuplicate' passed (0.001 seconds)
Test Case 'SnoozeWakeNoticePolicyTests.testVaultMismatchAgainstListVault' started at 2026-11-29 14:23:24.968
Test Case 'SnoozeWakeNoticePolicyTests.testVaultMismatchAgainstListVault' passed (0.002 seconds)
Test Case 'SnoozeWakeNoticePolicyTests.testVaultMismatchDrops' started at 2026-11-29 14:23:24.970
Test Case 'SnoozeWakeNoticePolicyTests.testVaultMismatchDrops' passed (0.002 seconds)
Test Case 'SnoozeWakeNoticePolicyTests.testVerificationWithNoActionableRowsDrops' started at 2026-11-29 14:23:24.972
Test Case 'SnoozeWakeNoticePolicyTests.testVerificationWithNoActionableRowsDrops' passed (0.001 seconds)
Test Case 'SnoozeWakeNoticePolicyTests.testWrongChannelAndUnsupportedBobDrop' started at 2026-11-29 14:23:24.973
Test Case 'SnoozeWakeNoticePolicyTests.testWrongChannelAndUnsupportedBobDrop' passed (0.001 seconds)
Test Suite 'SnoozeWakeNoticePolicyTests' passed at 2026-11-29 14:23:24.974
	 Executed 37 tests, with 0 failures (0 unexpected) in 0.19 (0.19) seconds
Test Suite 'SnoozeWakeNoticePresentationTests' started at 2026-11-29 14:23:24.974
Test Case 'SnoozeWakeNoticePresentationTests.testAcknowledgementStoreIsBoundedAndDayScoped' started at 2026-11-29 14:23:24.974
Test Case 'SnoozeWakeNoticePresentationTests.testAcknowledgementStoreIsBoundedAndDayScoped' passed (0.0 seconds)
Test Case 'SnoozeWakeNoticePresentationTests.testActionTargetsFollowReceiptOrder' started at 2026-11-29 14:23:24.974
Test Case 'SnoozeWakeNoticePresentationTests.testActionTargetsFollowReceiptOrder' passed (0.001 seconds)
Test Case 'SnoozeWakeNoticePresentationTests.testBatchCopyShowsThreeTitlesPlusCount' started at 2026-11-29 14:23:24.975
Test Case 'SnoozeWakeNoticePresentationTests.testBatchCopyShowsThreeTitlesPlusCount' passed (0.001 seconds)
Test Case 'SnoozeWakeNoticePresentationTests.testEveryAcknowledgementTrigger' started at 2026-11-29 14:23:24.976
Test Case 'SnoozeWakeNoticePresentationTests.testEveryAcknowledgementTrigger' passed (0.0 seconds)
Test Case 'SnoozeWakeNoticePresentationTests.testIdentityLessRowsHaveNoActionTarget' started at 2026-11-29 14:23:24.976
Test Case 'SnoozeWakeNoticePresentationTests.testIdentityLessRowsHaveNoActionTarget' passed (0.001 seconds)
Test Case 'SnoozeWakeNoticePresentationTests.testOverCapUsesListBudgetNotReceiptTotals' started at 2026-11-29 14:23:24.976
Test Case 'SnoozeWakeNoticePresentationTests.testOverCapUsesListBudgetNotReceiptTotals' passed (0.001 seconds)
Test Case 'SnoozeWakeNoticePresentationTests.testPerBatchExpiryAndBeaconWindows' started at 2026-11-29 14:23:24.978
Test Case 'SnoozeWakeNoticePresentationTests.testPerBatchExpiryAndBeaconWindows' passed (0.002 seconds)
Test Case 'SnoozeWakeNoticePresentationTests.testSingleTaskCopyNamesTitle' started at 2026-11-29 14:23:24.979
Test Case 'SnoozeWakeNoticePresentationTests.testSingleTaskCopyNamesTitle' passed (0.001 seconds)
Test Case 'SnoozeWakeNoticePresentationTests.testStableRecordIDs' started at 2026-11-29 14:23:24.980
Test Case 'SnoozeWakeNoticePresentationTests.testStableRecordIDs' passed (0.001 seconds)
Test Suite 'SnoozeWakeNoticePresentationTests' passed at 2026-11-29 14:23:24.981
	 Executed 9 tests, with 0 failures (0 unexpected) in 0.007 (0.007) seconds
Test Suite 'SnoozeWakeProcessClientTests' started at 2026-11-29 14:23:24.981
Test Case 'SnoozeWakeProcessClientTests.testCoordinatorAndHUDReadsUseIsolatedNonCancellingLanes' started at 2026-11-29 14:23:24.981
Test Case 'SnoozeWakeProcessClientTests.testCoordinatorAndHUDReadsUseIsolatedNonCancellingLanes' passed (0.427 seconds)
Test Case 'SnoozeWakeProcessClientTests.testSnoozeAddCallsSerializeUntilThePriorWriterExits' started at 2026-11-29 14:23:25.407
Test Case 'SnoozeWakeProcessClientTests.testSnoozeAddCallsSerializeUntilThePriorWriterExits' passed (1.14 seconds)
Test Case 'SnoozeWakeProcessClientTests.testSnoozeAddContinuesWhenItsCallerIsCancelled' started at 2026-11-29 14:23:26.547
Test Case 'SnoozeWakeProcessClientTests.testSnoozeAddContinuesWhenItsCallerIsCancelled' passed (0.319 seconds)
Test Case 'SnoozeWakeProcessClientTests.testSnoozeAddDecodesBobRefusalFromStdout' started at 2026-11-29 14:23:26.867
Test Case 'SnoozeWakeProcessClientTests.testSnoozeAddDecodesBobRefusalFromStdout' passed (0.015 seconds)
Test Case 'SnoozeWakeProcessClientTests.testSnoozeAddMutationSurvivesAConcurrentRead' started at 2026-11-29 14:23:26.882
Test Case 'SnoozeWakeProcessClientTests.testSnoozeAddMutationSurvivesAConcurrentRead' passed (0.434 seconds)
Test Case 'SnoozeWakeProcessClientTests.testSnoozeAddUsesExactArgvAndConfirmsAdded' started at 2026-11-29 14:23:27.316
Test Case 'SnoozeWakeProcessClientTests.testSnoozeAddUsesExactArgvAndConfirmsAdded' passed (0.016 seconds)
Test Case 'SnoozeWakeProcessClientTests.testSnoozeListAndAddMapOldBobToUnsupported' started at 2026-11-29 14:23:27.332
Test Case 'SnoozeWakeProcessClientTests.testSnoozeListAndAddMapOldBobToUnsupported' passed (0.136 seconds)
Test Case 'SnoozeWakeProcessClientTests.testSnoozeListRejectsSchemaMismatchAndMalformedOutput' started at 2026-11-29 14:23:27.468
Test Case 'SnoozeWakeProcessClientTests.testSnoozeListRejectsSchemaMismatchAndMalformedOutput' passed (0.021 seconds)
Test Case 'SnoozeWakeProcessClientTests.testSnoozeListUsesExactArgvAndDecodesCapabilities' started at 2026-11-29 14:23:27.489
Test Case 'SnoozeWakeProcessClientTests.testSnoozeListUsesExactArgvAndDecodesCapabilities' passed (0.014 seconds)
Test Suite 'SnoozeWakeProcessClientTests' passed at 2026-11-29 14:23:27.503
	 Executed 9 tests, with 0 failures (0 unexpected) in 2.522 (2.522) seconds
Test Suite 'SnoozeWakeReceiptTests' started at 2026-11-29 14:23:27.503
Test Case 'SnoozeWakeReceiptTests.testDecodesRustShapedReceipt' started at 2026-11-29 14:23:27.503
Test Case 'SnoozeWakeReceiptTests.testDecodesRustShapedReceipt' passed (0.001 seconds)
Test Case 'SnoozeWakeReceiptTests.testDesktopAndOffChannelsDoNotPermitMacNotice' started at 2026-11-29 14:23:27.504
Test Case 'SnoozeWakeReceiptTests.testDesktopAndOffChannelsDoNotPermitMacNotice' passed (0.0 seconds)
Test Case 'SnoozeWakeReceiptTests.testMissingOrUnknownOwnershipIsNotPermission' started at 2026-11-29 14:23:27.504
Test Case 'SnoozeWakeReceiptTests.testMissingOrUnknownOwnershipIsNotPermission' passed (0.0 seconds)
Test Case 'SnoozeWakeReceiptTests.testReaderDoesNotAssumeMissingSchemaVersionIsOne' started at 2026-11-29 14:23:27.504
Test Case 'SnoozeWakeReceiptTests.testReaderDoesNotAssumeMissingSchemaVersionIsOne' passed (0.0 seconds)
Test Case 'SnoozeWakeReceiptTests.testReaderFallsBackToHomeLocalState' started at 2026-11-29 14:23:27.504
Test Case 'SnoozeWakeReceiptTests.testReaderFallsBackToHomeLocalState' passed (0.0 seconds)
Test Case 'SnoozeWakeReceiptTests.testReaderIgnoresEmptyXDGStateHome' started at 2026-11-29 14:23:27.505
Test Case 'SnoozeWakeReceiptTests.testReaderIgnoresEmptyXDGStateHome' passed (0.0 seconds)
Test Case 'SnoozeWakeReceiptTests.testReaderIgnoresSchemaMismatch' started at 2026-11-29 14:23:27.505
Test Case 'SnoozeWakeReceiptTests.testReaderIgnoresSchemaMismatch' passed (0.0 seconds)
Test Case 'SnoozeWakeReceiptTests.testReaderParityWithRustFields' started at 2026-11-29 14:23:27.505
Test Case 'SnoozeWakeReceiptTests.testReaderParityWithRustFields' passed (0.1 seconds)
Test Case 'SnoozeWakeReceiptTests.testReaderRejectsOversizedReceipt' started at 2026-11-29 14:23:27.605
Test Case 'SnoozeWakeReceiptTests.testReaderRejectsOversizedReceipt' passed (0.007 seconds)
Test Case 'SnoozeWakeReceiptTests.testReaderReportsMalformedJSONAsDiagnostic' started at 2026-11-29 14:23:27.612
Test Case 'SnoozeWakeReceiptTests.testReaderReportsMalformedJSONAsDiagnostic' passed (0.0 seconds)
Test Case 'SnoozeWakeReceiptTests.testReaderReportsUnreadableInputAsDiagnostic' started at 2026-11-29 14:23:27.612
Test Case 'SnoozeWakeReceiptTests.testReaderReportsUnreadableInputAsDiagnostic' passed (0.0 seconds)
Test Case 'SnoozeWakeReceiptTests.testReaderResolvesXDGStateHomeFirst' started at 2026-11-29 14:23:27.612
Test Case 'SnoozeWakeReceiptTests.testReaderResolvesXDGStateHomeFirst' passed (0.0 seconds)
Test Case 'SnoozeWakeReceiptTests.testReadsFractionalRFC3339WakeTimeFixture' started at 2026-11-29 14:23:27.612
Test Case 'SnoozeWakeReceiptTests.testReadsFractionalRFC3339WakeTimeFixture' passed (0.001 seconds)
Test Case 'SnoozeWakeReceiptTests.testUnknownKeysAndNullTasksDecodeTolerantly' started at 2026-11-29 14:23:27.613
Test Case 'SnoozeWakeReceiptTests.testUnknownKeysAndNullTasksDecodeTolerantly' passed (0.1 seconds)
Test Suite 'SnoozeWakeReceiptTests' passed at 2026-11-29 14:23:27.713
	 Executed 14 tests, with 0 failures (0 unexpected) in 0.21 (0.21) seconds
Test Suite 'TaskCompletePickerPresentationTests' started at 2026-11-29 14:23:27.713
Test Case 'TaskCompletePickerPresentationTests.testActionLines' started at 2026-11-29 14:23:27.713
Test Case 'TaskCompletePickerPresentationTests.testActionLines' passed (0.003 seconds)
Test Case 'TaskCompletePickerPresentationTests.testCompleteReplacementDecodes' started at 2026-11-29 14:23:27.716
Test Case 'TaskCompletePickerPresentationTests.testCompleteReplacementDecodes' passed (0.0 seconds)
Test Case 'TaskCompletePickerPresentationTests.testCompletedPomodoroSectionsCarryDoneCapsule' started at 2026-11-29 14:23:27.716
Test Case 'TaskCompletePickerPresentationTests.testCompletedPomodoroSectionsCarryDoneCapsule' passed (0.002 seconds)
Test Case 'TaskCompletePickerPresentationTests.testDecodingDefaultsWhenKeysAbsent' started at 2026-11-29 14:23:27.718
Test Case 'TaskCompletePickerPresentationTests.testDecodingDefaultsWhenKeysAbsent' passed (0.0 seconds)
Test Case 'TaskCompletePickerPresentationTests.testDecodingReadsTaskCompleteFields' started at 2026-11-29 14:23:27.718
Test Case 'TaskCompletePickerPresentationTests.testDecodingReadsTaskCompleteFields' passed (0.0 seconds)
Test Case 'TaskCompletePickerPresentationTests.testDisabledRowsShowReasonBadge' started at 2026-11-29 14:23:27.719
Test Case 'TaskCompletePickerPresentationTests.testDisabledRowsShowReasonBadge' passed (0.102 seconds)
Test Case 'TaskCompletePickerPresentationTests.testFilterNoMatches' started at 2026-11-29 14:23:27.821
Test Case 'TaskCompletePickerPresentationTests.testFilterNoMatches' passed (0.004 seconds)
Test Case 'TaskCompletePickerPresentationTests.testFilteredTodayAndAllSplit' started at 2026-11-29 14:23:27.825
Test Case 'TaskCompletePickerPresentationTests.testFilteredTodayAndAllSplit' passed (0.005 seconds)
Test Case 'TaskCompletePickerPresentationTests.testGroupedSectionsFollowBobOrder' started at 2026-11-29 14:23:27.830
Test Case 'TaskCompletePickerPresentationTests.testGroupedSectionsFollowBobOrder' passed (0.004 seconds)
Test Case 'TaskCompletePickerPresentationTests.testIDLessRowsUsePendingBlockID' started at 2026-11-29 14:23:27.834
Test Case 'TaskCompletePickerPresentationTests.testIDLessRowsUsePendingBlockID' passed (0.004 seconds)
Test Case 'TaskCompletePickerPresentationTests.testMostRecentWorkedFirstAndSessionsCapsule' started at 2026-11-29 14:23:27.838
Test Case 'TaskCompletePickerPresentationTests.testMostRecentWorkedFirstAndSessionsCapsule' passed (0.004 seconds)
Test Case 'TaskCompletePickerPresentationTests.testRowsKeyedByNotePathAndRef' started at 2026-11-29 14:23:27.842
Test Case 'TaskCompletePickerPresentationTests.testRowsKeyedByNotePathAndRef' passed (0.004 seconds)
Test Case 'TaskCompletePickerPresentationTests.testTaskCompleteContextRawValue' started at 2026-11-29 14:23:27.846
Test Case 'TaskCompletePickerPresentationTests.testTaskCompleteContextRawValue' passed (0.0 seconds)
Test Case 'TaskCompletePickerPresentationTests.testTaskCompleteDescriptorAndSource' started at 2026-11-29 14:23:27.846
Test Case 'TaskCompletePickerPresentationTests.testTaskCompleteDescriptorAndSource' passed (0.0 seconds)
Test Case 'TaskCompletePickerPresentationTests.testTaskCompleteInlineRowReadsAsComplete' started at 2026-11-29 14:23:27.846
Test Case 'TaskCompletePickerPresentationTests.testTaskCompleteInlineRowReadsAsComplete' passed (0.001 seconds)
Test Case 'TaskCompletePickerPresentationTests.testTwoWorkedPomodorosStayMostRecentFirst' started at 2026-11-29 14:23:27.847
Test Case 'TaskCompletePickerPresentationTests.testTwoWorkedPomodorosStayMostRecentFirst' passed (0.001 seconds)
Test Case 'TaskCompletePickerPresentationTests.testUnknownGroupOrRoleDegradesToNoteSections' started at 2026-11-29 14:23:27.848
Test Case 'TaskCompletePickerPresentationTests.testUnknownGroupOrRoleDegradesToNoteSections' passed (0.0 seconds)
Test Suite 'TaskCompletePickerPresentationTests' passed at 2026-11-29 14:23:27.848
	 Executed 17 tests, with 0 failures (0 unexpected) in 0.135 (0.135) seconds
Test Suite 'TaskDisplayTextTests' started at 2026-11-29 14:23:27.848
Test Case 'TaskDisplayTextTests.testAliasedWikilinkShowsAlias' started at 2026-11-29 14:23:27.848
Test Case 'TaskDisplayTextTests.testAliasedWikilinkShowsAlias' passed (0.0 seconds)
Test Case 'TaskDisplayTextTests.testCodeSpanHidesBackticks' started at 2026-11-29 14:23:27.849
Test Case 'TaskDisplayTextTests.testCodeSpanHidesBackticks' passed (0.1 seconds)
Test Case 'TaskDisplayTextTests.testCurlyQuotesAndBangStayPlain' started at 2026-11-29 14:23:27.949
Test Case 'TaskDisplayTextTests.testCurlyQuotesAndBangStayPlain' passed (0.0 seconds)
Test Case 'TaskDisplayTextTests.testEmptyCodePairStaysLiteral' started at 2026-11-29 14:23:27.949
Test Case 'TaskDisplayTextTests.testEmptyCodePairStaysLiteral' passed (0.0 seconds)
Test Case 'TaskDisplayTextTests.testFirstDelimiterWins' started at 2026-11-29 14:23:27.949
Test Case 'TaskDisplayTextTests.testFirstDelimiterWins' passed (0.0 seconds)
Test Case 'TaskDisplayTextTests.testMarkdownImageShowsAltAsLink' started at 2026-11-29 14:23:27.949
Test Case 'TaskDisplayTextTests.testMarkdownImageShowsAltAsLink' passed (0.0 seconds)
Test Case 'TaskDisplayTextTests.testMarkdownLinkBesideWikilink' started at 2026-11-29 14:23:27.950
Test Case 'TaskDisplayTextTests.testMarkdownLinkBesideWikilink' passed (0.0 seconds)
Test Case 'TaskDisplayTextTests.testMarkdownLinkInsideCodeStaysLiteral' started at 2026-11-29 14:23:27.950
Test Case 'TaskDisplayTextTests.testMarkdownLinkInsideCodeStaysLiteral' passed (0.0 seconds)
Test Case 'TaskDisplayTextTests.testMarkdownLinkShowsLabel' started at 2026-11-29 14:23:27.950
Test Case 'TaskDisplayTextTests.testMarkdownLinkShowsLabel' passed (0.0 seconds)
Test Case 'TaskDisplayTextTests.testMixedLineParsesBothKinds' started at 2026-11-29 14:23:27.950
Test Case 'TaskDisplayTextTests.testMixedLineParsesBothKinds' passed (0.0 seconds)
Test Case 'TaskDisplayTextTests.testNextBacktickClosesCodeSpan' started at 2026-11-29 14:23:27.950
Test Case 'TaskDisplayTextTests.testNextBacktickClosesCodeSpan' passed (0.0 seconds)
Test Case 'TaskDisplayTextTests.testTrulyUnmatchedSingleBacktickStaysLiteral' started at 2026-11-29 14:23:27.950
Test Case 'TaskDisplayTextTests.testTrulyUnmatchedSingleBacktickStaysLiteral' passed (0.0 seconds)
Test Case 'TaskDisplayTextTests.testUnaliasedWikilinkShowsTarget' started at 2026-11-29 14:23:27.950
Test Case 'TaskDisplayTextTests.testUnaliasedWikilinkShowsTarget' passed (0.0 seconds)
Test Case 'TaskDisplayTextTests.testUnmatchedMarkdownLinkStaysLiteral' started at 2026-11-29 14:23:27.951
Test Case 'TaskDisplayTextTests.testUnmatchedMarkdownLinkStaysLiteral' passed (0.0 seconds)
Test Case 'TaskDisplayTextTests.testUnmatchedWikilinkStaysLiteral' started at 2026-11-29 14:23:27.951
Test Case 'TaskDisplayTextTests.testUnmatchedWikilinkStaysLiteral' passed (0.0 seconds)
Test Case 'TaskDisplayTextTests.testWikilinkAliasUsesLastPipe' started at 2026-11-29 14:23:27.951
Test Case 'TaskDisplayTextTests.testWikilinkAliasUsesLastPipe' passed (0.0 seconds)
Test Suite 'TaskDisplayTextTests' passed at 2026-11-29 14:23:27.951
	 Executed 16 tests, with 0 failures (0 unexpected) in 0.103 (0.103) seconds
Test Suite 'TaskGotoPickerPresentationTests' started at 2026-11-29 14:23:27.951
Test Case 'TaskGotoPickerPresentationTests.testCompletedOnlyCandidatesGroupIntoSingleCompletedSection' started at 2026-11-29 14:23:27.951
Test Case 'TaskGotoPickerPresentationTests.testCompletedOnlyCandidatesGroupIntoSingleCompletedSection' passed (0.003 seconds)
Test Case 'TaskGotoPickerPresentationTests.testCompletedTasksTrailOpenRowsAndUseVaultPathKeys' started at 2026-11-29 14:23:27.954
Test Case 'TaskGotoPickerPresentationTests.testCompletedTasksTrailOpenRowsAndUseVaultPathKeys' passed (0.002 seconds)
Test Case 'TaskGotoPickerPresentationTests.testDecodesTaskGotoDestinationFieldsAndBuildsSelectableRows' started at 2026-11-29 14:23:27.956
Test Case 'TaskGotoPickerPresentationTests.testDecodesTaskGotoDestinationFieldsAndBuildsSelectableRows' passed (0.001 seconds)
Test Case 'TaskGotoPickerPresentationTests.testFilteredGoToMatchesKeepOpenTasksBeforeCompletedTasks' started at 2026-11-29 14:23:27.957
Test Case 'TaskGotoPickerPresentationTests.testFilteredGoToMatchesKeepOpenTasksBeforeCompletedTasks' passed (0.002 seconds)
Test Case 'TaskGotoPickerPresentationTests.testMissingTaskGotoDestinationDoesNotBecomeALinkOrBlockIDPrompt' started at 2026-11-29 14:23:27.959
Test Case 'TaskGotoPickerPresentationTests.testMissingTaskGotoDestinationDoesNotBecomeALinkOrBlockIDPrompt' passed (0.0 seconds)
Test Case 'TaskGotoPickerPresentationTests.testTaskGotoKeepsTheTaskLinkCatalogOrderAndQueryRanking' started at 2026-11-29 14:23:27.960
Test Case 'TaskGotoPickerPresentationTests.testTaskGotoKeepsTheTaskLinkCatalogOrderAndQueryRanking' passed (0.002 seconds)
Test Case 'TaskGotoPickerPresentationTests.testTaskGotoSourceNeedAndCompletionContextStrings' started at 2026-11-29 14:23:27.962
Test Case 'TaskGotoPickerPresentationTests.testTaskGotoSourceNeedAndCompletionContextStrings' passed (0.0 seconds)
Test Case 'TaskGotoPickerPresentationTests.testTaskGotoURLOmitsRefQueryItemWhenRefIsNil' started at 2026-11-29 14:23:27.963
Test Case 'TaskGotoPickerPresentationTests.testTaskGotoURLOmitsRefQueryItemWhenRefIsNil' passed (0.0 seconds)
Test Case 'TaskGotoPickerPresentationTests.testTaskGotoURLStillRejectsInvalidNonNilRef' started at 2026-11-29 14:23:27.963
Test Case 'TaskGotoPickerPresentationTests.testTaskGotoURLStillRejectsInvalidNonNilRef' passed (0.0 seconds)
Test Case 'TaskGotoPickerPresentationTests.testTaskGotoURLStrictlyEncodesAndValidatesProtocolParameters' started at 2026-11-29 14:23:27.963
Test Case 'TaskGotoPickerPresentationTests.testTaskGotoURLStrictlyEncodesAndValidatesProtocolParameters' passed (0.0 seconds)
Test Suite 'TaskGotoPickerPresentationTests' passed at 2026-11-29 14:23:27.963
	 Executed 10 tests, with 0 failures (0 unexpected) in 0.012 (0.012) seconds
Test Suite 'TaskLinkPickerPresentationTests' started at 2026-11-29 14:23:27.963
Test Case 'TaskLinkPickerPresentationTests.testBareColonShowsGroupedView' started at 2026-11-29 14:23:27.963
Test Case 'TaskLinkPickerPresentationTests.testBareColonShowsGroupedView' passed (0.003 seconds)
Test Case 'TaskLinkPickerPresentationTests.testDecodingDefaultsWhenKeysAbsent' started at 2026-11-29 14:23:27.967
Test Case 'TaskLinkPickerPresentationTests.testDecodingDefaultsWhenKeysAbsent' passed (0.0 seconds)
Test Case 'TaskLinkPickerPresentationTests.testDecodingReadsNewFields' started at 2026-11-29 14:23:27.967
Test Case 'TaskLinkPickerPresentationTests.testDecodingReadsNewFields' passed (0.001 seconds)
Test Case 'TaskLinkPickerPresentationTests.testDepthOnlyInNoteSections' started at 2026-11-29 14:23:27.967
Test Case 'TaskLinkPickerPresentationTests.testDepthOnlyInNoteSections' passed (0.007 seconds)
Test Case 'TaskLinkPickerPresentationTests.testDuplicateRouteRefDedupes' started at 2026-11-29 14:23:27.974
Test Case 'TaskLinkPickerPresentationTests.testDuplicateRouteRefDedupes' passed (0.004 seconds)
Test Case 'TaskLinkPickerPresentationTests.testFilteredChipOnlyWhenQueued' started at 2026-11-29 14:23:27.978
Test Case 'TaskLinkPickerPresentationTests.testFilteredChipOnlyWhenQueued' passed (0.004 seconds)
Test Case 'TaskLinkPickerPresentationTests.testFilteredHighlightsCoverTextRouteAndBlockID' started at 2026-11-29 14:23:27.982
Test Case 'TaskLinkPickerPresentationTests.testFilteredHighlightsCoverTextRouteAndBlockID' passed (0.105 seconds)
Test Case 'TaskLinkPickerPresentationTests.testFilteredRankingCaretSeparatorMatchesLikeColon' started at 2026-11-29 14:23:28.087
Test Case 'TaskLinkPickerPresentationTests.testFilteredRankingCaretSeparatorMatchesLikeColon' passed (0.007 seconds)
Test Case 'TaskLinkPickerPresentationTests.testFilteredRankingFlaky' started at 2026-11-29 14:23:28.094
Test Case 'TaskLinkPickerPresentationTests.testFilteredRankingFlaky' passed (0.004 seconds)
Test Case 'TaskLinkPickerPresentationTests.testFilteredRankingMultiTokenAND' started at 2026-11-29 14:23:28.098
Test Case 'TaskLinkPickerPresentationTests.testFilteredRankingMultiTokenAND' passed (0.105 seconds)
Test Case 'TaskLinkPickerPresentationTests.testFilteredRankingSaseDeep' started at 2026-11-29 14:23:28.203
Test Case 'TaskLinkPickerPresentationTests.testFilteredRankingSaseDeep' passed (0.004 seconds)
Test Case 'TaskLinkPickerPresentationTests.testFilteredRankingSubsequence' started at 2026-11-29 14:23:28.207
Test Case 'TaskLinkPickerPresentationTests.testFilteredRankingSubsequence' passed (0.004 seconds)
Test Case 'TaskLinkPickerPresentationTests.testFilteredTiesKeepBobOrder' started at 2026-11-29 14:23:28.211
Test Case 'TaskLinkPickerPresentationTests.testFilteredTiesKeepBobOrder' passed (0.004 seconds)
Test Case 'TaskLinkPickerPresentationTests.testFourIDLessRowsStayDistinct' started at 2026-11-29 14:23:28.215
Test Case 'TaskLinkPickerPresentationTests.testFourIDLessRowsStayDistinct' passed (0.004 seconds)
Test Case 'TaskLinkPickerPresentationTests.testFuzzyQuerySigils' started at 2026-11-29 14:23:28.219
Test Case 'TaskLinkPickerPresentationTests.testFuzzyQuerySigils' passed (0.0 seconds)
Test Case 'TaskLinkPickerPresentationTests.testGroupPrecedenceSurvivesShuffledInput' started at 2026-11-29 14:23:28.219
Test Case 'TaskLinkPickerPresentationTests.testGroupPrecedenceSurvivesShuffledInput' passed (0.103 seconds)
Test Case 'TaskLinkPickerPresentationTests.testGroupedRowsFollowBobOrderWithRouteRefKeys' started at 2026-11-29 14:23:28.322
Test Case 'TaskLinkPickerPresentationTests.testGroupedRowsFollowBobOrderWithRouteRefKeys' passed (0.002 seconds)
Test Case 'TaskLinkPickerPresentationTests.testGroupedRowsOmitPomodoroChip' started at 2026-11-29 14:23:28.324
Test Case 'TaskLinkPickerPresentationTests.testGroupedRowsOmitPomodoroChip' passed (0.002 seconds)
Test Case 'TaskLinkPickerPresentationTests.testGroupedSectionOrderTitlesAndSubtitles' started at 2026-11-29 14:23:28.326
Test Case 'TaskLinkPickerPresentationTests.testGroupedSectionOrderTitlesAndSubtitles' passed (0.002 seconds)
Test Case 'TaskLinkPickerPresentationTests.testGroupedVisibleRowBudgetClamps' started at 2026-11-29 14:23:28.328
Test Case 'TaskLinkPickerPresentationTests.testGroupedVisibleRowBudgetClamps' passed (0.002 seconds)
Test Case 'TaskLinkPickerPresentationTests.testIDLessActionLine' started at 2026-11-29 14:23:28.330
Test Case 'TaskLinkPickerPresentationTests.testIDLessActionLine' passed (0.002 seconds)
Test Case 'TaskLinkPickerPresentationTests.testIDLessActionLineWithoutSuggestions' started at 2026-11-29 14:23:28.331
Test Case 'TaskLinkPickerPresentationTests.testIDLessActionLineWithoutSuggestions' passed (0.1 seconds)
Test Case 'TaskLinkPickerPresentationTests.testIDLessLocatorShowsRoutePlusFirstSuggestion' started at 2026-11-29 14:23:28.432
Test Case 'TaskLinkPickerPresentationTests.testIDLessLocatorShowsRoutePlusFirstSuggestion' passed (0.004 seconds)
Test Case 'TaskLinkPickerPresentationTests.testIdentifiedActionLine' started at 2026-11-29 14:23:28.435
Test Case 'TaskLinkPickerPresentationTests.testIdentifiedActionLine' passed (0.004 seconds)
Test Case 'TaskLinkPickerPresentationTests.testMissingOrUnknownGroupFallsBackToNote' started at 2026-11-29 14:23:28.439
Test Case 'TaskLinkPickerPresentationTests.testMissingOrUnknownGroupFallsBackToNote' passed (0.104 seconds)
Test Case 'TaskLinkPickerPresentationTests.testNoMatchesEmptyState' started at 2026-11-29 14:23:28.543
Test Case 'TaskLinkPickerPresentationTests.testNoMatchesEmptyState' passed (0.004 seconds)
Test Case 'TaskLinkPickerPresentationTests.testNoMatchesEmptyStateUsesOpenTasks' started at 2026-11-29 14:23:28.547
Test Case 'TaskLinkPickerPresentationTests.testNoMatchesEmptyStateUsesOpenTasks' passed (0.004 seconds)
Test Case 'TaskLinkPickerPresentationTests.testNoNowBadgesAndPomodoroSummary' started at 2026-11-29 14:23:28.550
Test Case 'TaskLinkPickerPresentationTests.testNoNowBadgesAndPomodoroSummary' passed (0.004 seconds)
Test Case 'TaskLinkPickerPresentationTests.testScheduledTextAndPullForward' started at 2026-11-29 14:23:28.554
Test Case 'TaskLinkPickerPresentationTests.testScheduledTextAndPullForward' passed (0.004 seconds)
Test Case 'TaskLinkPickerPresentationTests.testScheduledTextFormatting' started at 2026-11-29 14:23:28.557
Test Case 'TaskLinkPickerPresentationTests.testScheduledTextFormatting' passed (0.0 seconds)
Test Case 'TaskLinkPickerPresentationTests.testSeedQueryWithLeadingColon' started at 2026-11-29 14:23:28.558
Test Case 'TaskLinkPickerPresentationTests.testSeedQueryWithLeadingColon' passed (0.007 seconds)
Test Case 'TaskLinkPickerPresentationTests.testTaskLinkContextRawValue' started at 2026-11-29 14:23:28.565
Test Case 'TaskLinkPickerPresentationTests.testTaskLinkContextRawValue' passed (0.0 seconds)
Test Case 'TaskLinkPickerPresentationTests.testTaskLinkInlineRowReadsAsTask' started at 2026-11-29 14:23:28.565
Test Case 'TaskLinkPickerPresentationTests.testTaskLinkInlineRowReadsAsTask' passed (0.001 seconds)
Test Case 'TaskLinkPickerPresentationTests.testTaskLinkKeyHints' started at 2026-11-29 14:23:28.566
Test Case 'TaskLinkPickerPresentationTests.testTaskLinkKeyHints' passed (0.1 seconds)
Test Case 'TaskLinkPickerPresentationTests.testTaskLinkNeedStatus' started at 2026-11-29 14:23:28.666
Test Case 'TaskLinkPickerPresentationTests.testTaskLinkNeedStatus' passed (0.0 seconds)
Test Case 'TaskLinkPickerPresentationTests.testTaskLinkSourceStrings' started at 2026-11-29 14:23:28.666
Test Case 'TaskLinkPickerPresentationTests.testTaskLinkSourceStrings' passed (0.0 seconds)
Test Suite 'TaskLinkPickerPresentationTests' passed at 2026-11-29 14:23:28.667
	 Executed 36 tests, with 0 failures (0 unexpected) in 0.703 (0.703) seconds
Test Suite 'WalkAttentionClientTests' started at 2026-11-29 14:23:28.667
Test Case 'WalkAttentionClientTests.testWalkAttentionFailureThrowsProcessFailed' started at 2026-11-29 14:23:28.667
Test Case 'WalkAttentionClientTests.testWalkAttentionFailureThrowsProcessFailed' passed (0.014 seconds)
Test Case 'WalkAttentionClientTests.testWalkAttentionIdenticalBytesReturnsUnchanged' started at 2026-11-29 14:23:28.681
Test Case 'WalkAttentionClientTests.testWalkAttentionIdenticalBytesReturnsUnchanged' passed (0.044 seconds)
Test Case 'WalkAttentionClientTests.testWalkAttentionMalformedJSONThrows' started at 2026-11-29 14:23:28.724
Test Case 'WalkAttentionClientTests.testWalkAttentionMalformedJSONThrows' passed (0.006 seconds)
Test Case 'WalkAttentionClientTests.testWalkAttentionRecordsArgvAndDecodesSnapshot' started at 2026-11-29 14:23:28.730
Test Case 'WalkAttentionClientTests.testWalkAttentionRecordsArgvAndDecodesSnapshot' passed (0.017 seconds)
Test Case 'WalkAttentionClientTests.testWalkAttentionSchemaMismatchThrows' started at 2026-11-29 14:23:28.747
Test Case 'WalkAttentionClientTests.testWalkAttentionSchemaMismatchThrows' passed (0.107 seconds)
Test Case 'WalkAttentionClientTests.testWalkAttentionUnsupportedMapsOldBob' started at 2026-11-29 14:23:28.854
Test Case 'WalkAttentionClientTests.testWalkAttentionUnsupportedMapsOldBob' passed (0.012 seconds)
Test Case 'WalkAttentionClientTests.testWalkAttentionUsesItsOwnLane' started at 2026-11-29 14:23:28.865
Test Case 'WalkAttentionClientTests.testWalkAttentionUsesItsOwnLane' passed (0.035 seconds)
Test Suite 'WalkAttentionClientTests' passed at 2026-11-29 14:23:28.900
	 Executed 7 tests, with 0 failures (0 unexpected) in 0.233 (0.233) seconds
Test Suite 'WalkAttentionDecodingTests' started at 2026-11-29 14:23:28.900
Test Case 'WalkAttentionDecodingTests.testAllFixtureDecodesThreeFamiliesInOrder' started at 2026-11-29 14:23:28.900
Test Case 'WalkAttentionDecodingTests.testAllFixtureDecodesThreeFamiliesInOrder' passed (0.0 seconds)
Test Case 'WalkAttentionDecodingTests.testBankUnavailableKeepsSiblings' started at 2026-11-29 14:23:28.901
Test Case 'WalkAttentionDecodingTests.testBankUnavailableKeepsSiblings' passed (0.0 seconds)
Test Case 'WalkAttentionDecodingTests.testClearFixtureHasNoAttention' started at 2026-11-29 14:23:28.901
Test Case 'WalkAttentionDecodingTests.testClearFixtureHasNoAttention' passed (0.0 seconds)
Test Case 'WalkAttentionDecodingTests.testLaneCountIsOptionalForOlderBobAndUsesItsOwnKey' started at 2026-11-29 14:23:28.901
Test Case 'WalkAttentionDecodingTests.testLaneCountIsOptionalForOlderBobAndUsesItsOwnKey' passed (0.0 seconds)
Test Case 'WalkAttentionDecodingTests.testMissingOptionalFieldsDecodeWithDefaults' started at 2026-11-29 14:23:28.901
Test Case 'WalkAttentionDecodingTests.testMissingOptionalFieldsDecodeWithDefaults' passed (0.0 seconds)
Test Case 'WalkAttentionDecodingTests.testReviewCountPrefersWalkAndFallsBackToCommitments' started at 2026-11-29 14:23:28.901
Test Case 'WalkAttentionDecodingTests.testReviewCountPrefersWalkAndFallsBackToCommitments' passed (0.0 seconds)
Test Case 'WalkAttentionDecodingTests.testUnknownFamilyDecodesThenPresentationIgnoresIt' started at 2026-11-29 14:23:28.901
Test Case 'WalkAttentionDecodingTests.testUnknownFamilyDecodesThenPresentationIgnoresIt' passed (0.0 seconds)
Test Suite 'WalkAttentionDecodingTests' passed at 2026-11-29 14:23:28.901
	 Executed 7 tests, with 0 failures (0 unexpected) in 0.001 (0.001) seconds
Test Suite 'WalkAttentionPresentationTests' started at 2026-11-29 14:23:28.901
Test Case 'WalkAttentionPresentationTests.testAccessibilityLabelJoinsLabels' started at 2026-11-29 14:23:28.901
Test Case 'WalkAttentionPresentationTests.testAccessibilityLabelJoinsLabels' passed (0.001 seconds)
Test Case 'WalkAttentionPresentationTests.testAttentionWithoutTierOrLabelIsDropped' started at 2026-11-29 14:23:28.902
Test Case 'WalkAttentionPresentationTests.testAttentionWithoutTierOrLabelIsDropped' passed (0.0 seconds)
Test Case 'WalkAttentionPresentationTests.testCalmAndUnavailableFamiliesAreFiltered' started at 2026-11-29 14:23:28.903
Test Case 'WalkAttentionPresentationTests.testCalmAndUnavailableFamiliesAreFiltered' passed (0.0 seconds)
Test Case 'WalkAttentionPresentationTests.testDateGuardEmptiesOtherDayAndNil' started at 2026-11-29 14:23:28.903
Test Case 'WalkAttentionPresentationTests.testDateGuardEmptiesOtherDayAndNil' passed (0.1 seconds)
Test Case 'WalkAttentionPresentationTests.testMarksAreInSelectorOrderWithCounts' started at 2026-11-29 14:23:29.003
Test Case 'WalkAttentionPresentationTests.testMarksAreInSelectorOrderWithCounts' passed (0.0 seconds)
Test Case 'WalkAttentionPresentationTests.testPostOnlyMarkCoexistsWithFixtureDailyHeadline' started at 2026-11-29 14:23:29.004
Test Case 'WalkAttentionPresentationTests.testPostOnlyMarkCoexistsWithFixtureDailyHeadline' passed (0.002 seconds)
Test Case 'WalkAttentionPresentationTests.testPostOnlyReportKeepsWalkLandingCountAndPresentation' started at 2026-11-29 14:23:29.005
Test Case 'WalkAttentionPresentationTests.testPostOnlyReportKeepsWalkLandingCountAndPresentation' passed (0.0 seconds)
Test Case 'WalkAttentionPresentationTests.testPresentationThreadsMarksIntoTitleRowInEveryState' started at 2026-11-29 14:23:29.006
Test Case 'WalkAttentionPresentationTests.testPresentationThreadsMarksIntoTitleRowInEveryState' passed (0.001 seconds)
Test Case 'WalkAttentionPresentationTests.testRottenOnlyReportKeepsWalkLandingCountAndPresentation' started at 2026-11-29 14:23:29.007
Test Case 'WalkAttentionPresentationTests.testRottenOnlyReportKeepsWalkLandingCountAndPresentation' passed (0.0 seconds)
Test Case 'WalkAttentionPresentationTests.testRowKeyChangesWhenMarksChange' started at 2026-11-29 14:23:29.007
Test Case 'WalkAttentionPresentationTests.testRowKeyChangesWhenMarksChange' passed (0.002 seconds)
Test Suite 'WalkAttentionPresentationTests' passed at 2026-11-29 14:23:29.010
	 Executed 10 tests, with 0 failures (0 unexpected) in 0.108 (0.108) seconds
Test Suite 'WalkAttentionRefreshPolicyTests' started at 2026-11-29 14:23:29.010
Test Case 'WalkAttentionRefreshPolicyTests.testDebounceIntervalsMatchNamedConstants' started at 2026-11-29 14:23:29.010
Test Case 'WalkAttentionRefreshPolicyTests.testDebounceIntervalsMatchNamedConstants' passed (0.0 seconds)
Test Case 'WalkAttentionRefreshPolicyTests.testShowPaintsCacheWhenFresh' started at 2026-11-29 14:23:29.010
Test Case 'WalkAttentionRefreshPolicyTests.testShowPaintsCacheWhenFresh' passed (0.0 seconds)
Test Case 'WalkAttentionRefreshPolicyTests.testShowRefreshesWhenDirtyNeverRefreshedOrStale' started at 2026-11-29 14:23:29.010
Test Case 'WalkAttentionRefreshPolicyTests.testShowRefreshesWhenDirtyNeverRefreshedOrStale' passed (0.0 seconds)
Test Case 'WalkAttentionRefreshPolicyTests.testSingleFlightReusesAgendaRefreshState' started at 2026-11-29 14:23:29.010
Test Case 'WalkAttentionRefreshPolicyTests.testSingleFlightReusesAgendaRefreshState' passed (0.0 seconds)
Test Case 'WalkAttentionRefreshPolicyTests.testWalksDateGuardOnSharedState' started at 2026-11-29 14:23:29.010
Test Case 'WalkAttentionRefreshPolicyTests.testWalksDateGuardOnSharedState' passed (0.0 seconds)
Test Suite 'WalkAttentionRefreshPolicyTests' passed at 2026-11-29 14:23:29.011
	 Executed 5 tests, with 0 failures (0 unexpected) in 0.001 (0.001) seconds
Test Suite 'WalkAttentionToneTests' started at 2026-11-29 14:23:29.011
Test Case 'WalkAttentionToneTests.testCoincidentHuesReuseWorkBadgeTone' started at 2026-11-29 14:23:29.011
Test Case 'WalkAttentionToneTests.testCoincidentHuesReuseWorkBadgeTone' passed (0.0 seconds)
Test Case 'WalkAttentionToneTests.testEveryTierMatchesTheContractTable' started at 2026-11-29 14:23:29.011
Test Case 'WalkAttentionToneTests.testEveryTierMatchesTheContractTable' passed (0.1 seconds)
Test Case 'WalkAttentionToneTests.testUnknownTierReturnsNil' started at 2026-11-29 14:23:29.111
Test Case 'WalkAttentionToneTests.testUnknownTierReturnsNil' passed (0.0 seconds)
Test Suite 'WalkAttentionToneTests' passed at 2026-11-29 14:23:29.111
	 Executed 3 tests, with 0 failures (0 unexpected) in 0.101 (0.101) seconds
Test Suite 'WikilinkTaskPickerPresentationTests' started at 2026-11-29 14:23:29.111
Test Case 'WikilinkTaskPickerPresentationTests.testActionLines' started at 2026-11-29 14:23:29.111
Test Case 'WikilinkTaskPickerPresentationTests.testActionLines' passed (0.003 seconds)
Test Case 'WikilinkTaskPickerPresentationTests.testDisabledRowHasNoInsertionAndBadge' started at 2026-11-29 14:23:29.115
Test Case 'WikilinkTaskPickerPresentationTests.testDisabledRowHasNoInsertionAndBadge' passed (0.003 seconds)
Test Case 'WikilinkTaskPickerPresentationTests.testFilteringRanksOpenBeforeCompletedAtEqualScore' started at 2026-11-29 14:23:29.118
Test Case 'WikilinkTaskPickerPresentationTests.testFilteringRanksOpenBeforeCompletedAtEqualScore' passed (0.004 seconds)
Test Case 'WikilinkTaskPickerPresentationTests.testGroupedOrderFollowsBobOrder' started at 2026-11-29 14:23:29.122
Test Case 'WikilinkTaskPickerPresentationTests.testGroupedOrderFollowsBobOrder' passed (0.003 seconds)
Test Case 'WikilinkTaskPickerPresentationTests.testHiddenSortsLastWithinSection' started at 2026-11-29 14:23:29.125
Test Case 'WikilinkTaskPickerPresentationTests.testHiddenSortsLastWithinSection' passed (0.003 seconds)
Test Case 'WikilinkTaskPickerPresentationTests.testLocatorUsesLinkTarget' started at 2026-11-29 14:23:29.128
Test Case 'WikilinkTaskPickerPresentationTests.testLocatorUsesLinkTarget' passed (0.003 seconds)
Test Case 'WikilinkTaskPickerPresentationTests.testSourcePresentation' started at 2026-11-29 14:23:29.131
Test Case 'WikilinkTaskPickerPresentationTests.testSourcePresentation' passed (0.0 seconds)
Test Suite 'WikilinkTaskPickerPresentationTests' passed at 2026-11-29 14:23:29.132
	 Executed 7 tests, with 0 failures (0 unexpected) in 0.02 (0.02) seconds
Test Suite 'WorkBadgeToneTests' started at 2026-11-29 14:23:29.132
Test Case 'WorkBadgeToneTests.testBoundaryVectorsAtCap100UseExactComparisons' started at 2026-11-29 14:23:29.132
Test Case 'WorkBadgeToneTests.testBoundaryVectorsAtCap100UseExactComparisons' passed (0.0 seconds)
Test Case 'WorkBadgeToneTests.testBoundaryVectorsAtCap15DoNotRoundPercentages' started at 2026-11-29 14:23:29.132
Test Case 'WorkBadgeToneTests.testBoundaryVectorsAtCap15DoNotRoundPercentages' passed (0.0 seconds)
Test Case 'WorkBadgeToneTests.testDefaultAndSmallCapsHitEveryBand' started at 2026-11-29 14:23:29.132
Test Case 'WorkBadgeToneTests.testDefaultAndSmallCapsHitEveryBand' passed (0.0 seconds)
Test Case 'WorkBadgeToneTests.testInvalidInputsAreUnavailable' started at 2026-11-29 14:23:29.132
Test Case 'WorkBadgeToneTests.testInvalidInputsAreUnavailable' passed (0.0 seconds)
Test Case 'WorkBadgeToneTests.testLightAndDarkPaletteIsPinnedForEveryTone' started at 2026-11-29 14:23:29.132
Test Case 'WorkBadgeToneTests.testLightAndDarkPaletteIsPinnedForEveryTone' passed (0.0 seconds)
Test Case 'WorkBadgeToneTests.testThirteenLinkCapBoundaries' started at 2026-11-29 14:23:29.133
Test Case 'WorkBadgeToneTests.testThirteenLinkCapBoundaries' passed (0.0 seconds)
Test Case 'WorkBadgeToneTests.testTodayBadgeHelpText' started at 2026-11-29 14:23:29.133
Test Case 'WorkBadgeToneTests.testTodayBadgeHelpText' passed (0.0 seconds)
Test Case 'WorkBadgeToneTests.testTodayBadgeSpokenTextBranches' started at 2026-11-29 14:23:29.133
Test Case 'WorkBadgeToneTests.testTodayBadgeSpokenTextBranches' passed (0.0 seconds)
Test Case 'WorkBadgeToneTests.testTodayBadgeTextAndTone' started at 2026-11-29 14:23:29.133
Test Case 'WorkBadgeToneTests.testTodayBadgeTextAndTone' passed (0.0 seconds)
Test Suite 'WorkBadgeToneTests' passed at 2026-11-29 14:23:29.133
	 Executed 9 tests, with 0 failures (0 unexpected) in 0.001 (0.001) seconds
Test Suite 'HighlightsSaveKeyTests' started at 2026-11-29 14:23:29.133
Test Case 'HighlightsSaveKeyTests.testOnlyPlainCommandSMatches' started at 2026-11-29 14:23:29.133
Test Case 'HighlightsSaveKeyTests.testOnlyPlainCommandSMatches' passed (0.0 seconds)
Test Suite 'HighlightsSaveKeyTests' passed at 2026-11-29 14:23:29.133
	 Executed 1 test, with 0 failures (0 unexpected) in 0.0 (0.0) seconds
Test Suite 'HighlightsSaveScanScopeTests' started at 2026-11-29 14:23:29.133
Test Case 'HighlightsSaveScanScopeTests.testLibraryDirectoriesAndOutsidePath' started at 2026-11-29 14:23:29.133
Test Case 'HighlightsSaveScanScopeTests.testLibraryDirectoriesAndOutsidePath' passed (0.0 seconds)
Test Case 'HighlightsSaveScanScopeTests.testSymlinkedRootResolvesAndParentEscapeIsOutside' started at 2026-11-29 14:23:29.134
Test Case 'HighlightsSaveScanScopeTests.testSymlinkedRootResolvesAndParentEscapeIsOutside' passed (0.001 seconds)
Test Suite 'HighlightsSaveScanScopeTests' passed at 2026-11-29 14:23:29.134
	 Executed 2 tests, with 0 failures (0 unexpected) in 0.001 (0.001) seconds
Test Suite 'HighlightsSaveScanTriggerTests' started at 2026-11-29 14:23:29.134
Test Case 'HighlightsSaveScanTriggerTests.testContinuousChangesFireAtCap' started at 2026-11-29 14:23:29.134
Test Case 'HighlightsSaveScanTriggerTests.testContinuousChangesFireAtCap' passed (0.001 seconds)
Test Case 'HighlightsSaveScanTriggerTests.testDisarmCancelsPendingCycle' started at 2026-11-29 14:23:29.136
Test Case 'HighlightsSaveScanTriggerTests.testDisarmCancelsPendingCycle' passed (0.0 seconds)
Test Case 'HighlightsSaveScanTriggerTests.testIncompleteBatchesAreRelevant' started at 2026-11-29 14:23:29.136
Test Case 'HighlightsSaveScanTriggerTests.testIncompleteBatchesAreRelevant' passed (0.0 seconds)
Test Case 'HighlightsSaveScanTriggerTests.testLibraryChangesWithoutKeypressNeverArmOrFire' started at 2026-11-29 14:23:29.136
Test Case 'HighlightsSaveScanTriggerTests.testLibraryChangesWithoutKeypressNeverArmOrFire' passed (0.0 seconds)
Test Case 'HighlightsSaveScanTriggerTests.testNoChangeUsesFallbackAndFiresExactlyOnce' started at 2026-11-29 14:23:29.136
Test Case 'HighlightsSaveScanTriggerTests.testNoChangeUsesFallbackAndFiresExactlyOnce' passed (0.0 seconds)
Test Case 'HighlightsSaveScanTriggerTests.testPathsBeforeArmingHiddenAndOutsideLibraryAreIgnored' started at 2026-11-29 14:23:29.136
Test Case 'HighlightsSaveScanTriggerTests.testPathsBeforeArmingHiddenAndOutsideLibraryAreIgnored' passed (0.0 seconds)
Test Case 'HighlightsSaveScanTriggerTests.testRelevantChangeUsesQuietPeriod' started at 2026-11-29 14:23:29.136
Test Case 'HighlightsSaveScanTriggerTests.testRelevantChangeUsesQuietPeriod' passed (0.0 seconds)
Test Case 'HighlightsSaveScanTriggerTests.testRepeatedSaveCoalescesAndExtendsOnlyFallback' started at 2026-11-29 14:23:29.137
Test Case 'HighlightsSaveScanTriggerTests.testRepeatedSaveCoalescesAndExtendsOnlyFallback' passed (0.0 seconds)
Test Suite 'HighlightsSaveScanTriggerTests' passed at 2026-11-29 14:23:29.137
	 Executed 8 tests, with 0 failures (0 unexpected) in 0.002 (0.002) seconds
Test Suite 'RefsArrivalsTests' started at 2026-11-29 14:23:29.137
Test Case 'RefsArrivalsTests.testEmptySeedEstablishesBaselineOnFirstNonEmptyObserve' started at 2026-11-29 14:23:29.137
Test Case 'RefsArrivalsTests.testEmptySeedEstablishesBaselineOnFirstNonEmptyObserve' passed (0.001 seconds)
Test Case 'RefsArrivalsTests.testLatestBatchWinsThenEarliestListingPositionAndUnlistedIDsAreIgnored' started at 2026-11-29 14:23:29.138
Test Case 'RefsArrivalsTests.testLatestBatchWinsThenEarliestListingPositionAndUnlistedIDsAreIgnored' passed (0.0 seconds)
Test Case 'RefsArrivalsTests.testMarkSeenDropsPendingAndNeverSeedsTheBaseline' started at 2026-11-29 14:23:29.138
Test Case 'RefsArrivalsTests.testMarkSeenDropsPendingAndNeverSeedsTheBaseline' passed (0.0 seconds)
Test Case 'RefsArrivalsTests.testQualificationUsesTheAddedWindowAndIgnoresNilAdded' started at 2026-11-29 14:23:29.138
Test Case 'RefsArrivalsTests.testQualificationUsesTheAddedWindowAndIgnoresNilAdded' passed (0.0 seconds)
Test Case 'RefsArrivalsTests.testSeededBaselineMakesNewIDsPendingAndRepeatedObserveIsNoOp' started at 2026-11-29 14:23:29.139
Test Case 'RefsArrivalsTests.testSeededBaselineMakesNewIDsPendingAndRepeatedObserveIsNoOp' passed (0.0 seconds)
Test Case 'RefsArrivalsTests.testVanishedThenReturnedIDIsNeverPending' started at 2026-11-29 14:23:29.139
Test Case 'RefsArrivalsTests.testVanishedThenReturnedIDIsNeverPending' passed (0.0 seconds)
Test Suite 'RefsArrivalsTests' passed at 2026-11-29 14:23:29.139
	 Executed 6 tests, with 0 failures (0 unexpected) in 0.002 (0.002) seconds
Test Suite 'RefsCodeTests' started at 2026-11-29 14:23:29.139
Test Case 'RefsCodeTests.testCodeCopyUsesExactPlainOrFencedPayload' started at 2026-11-29 14:23:29.139
Test Case 'RefsCodeTests.testCodeCopyUsesExactPlainOrFencedPayload' passed (0.002 seconds)
Test Case 'RefsCodeTests.testCodeEntrySeedShowsHiddenReasonWhenCatalogHasNoCode' started at 2026-11-29 14:23:29.141
Test Case 'RefsCodeTests.testCodeEntrySeedShowsHiddenReasonWhenCatalogHasNoCode' passed (0.001 seconds)
Test Case 'RefsCodeTests.testCodeEnvelopeDecodesSourceBlocksAndIgnoresFutureFields' started at 2026-11-29 14:23:29.141
Test Case 'RefsCodeTests.testCodeEnvelopeDecodesSourceBlocksAndIgnoresFutureFields' passed (0.0 seconds)
Test Case 'RefsCodeTests.testCodeEnvelopeSkipsMalformedBlocksButKeepsEnvelope' started at 2026-11-29 14:23:29.141
Test Case 'RefsCodeTests.testCodeEnvelopeSkipsMalformedBlocksButKeepsEnvelope' passed (0.0 seconds)
Test Case 'RefsCodeTests.testCodePickerScopeUsesCatalogIndexAndTracksWindowAndPageIndices' started at 2026-11-29 14:23:29.142
Test Case 'RefsCodeTests.testCodePickerScopeUsesCatalogIndexAndTracksWindowAndPageIndices' passed (0.001 seconds)
Test Case 'RefsCodeTests.testCodePickerSelectsPageAndSharesSectionedWindowRules' started at 2026-11-29 14:23:29.142
Test Case 'RefsCodeTests.testCodePickerSelectsPageAndSharesSectionedWindowRules' passed (0.001 seconds)
Test Case 'RefsCodeTests.testCopyCardQueuesCodeKeyUntilCatalogLoads' started at 2026-11-29 14:23:29.143
Test Case 'RefsCodeTests.testCopyCardQueuesCodeKeyUntilCatalogLoads' passed (0.001 seconds)
Test Case 'RefsCodeTests.testCopyCatalogAddsCAndMAndFormatsPageAwareSummary' started at 2026-11-29 14:23:29.143
Test Case 'RefsCodeTests.testCopyCatalogAddsCAndMAndFormatsPageAwareSummary' passed (0.0 seconds)
Test Case 'RefsCodeTests.testCopyCatalogExplainsUnavailableRowsAndKeepsMarkdownForNoCode' started at 2026-11-29 14:23:29.144
Test Case 'RefsCodeTests.testCopyCatalogExplainsUnavailableRowsAndKeepsMarkdownForNoCode' passed (0.001 seconds)
Test Case 'RefsCodeTests.testLinkOpenCommandsStayInactiveInCodePicker' started at 2026-11-29 14:23:29.145
Test Case 'RefsCodeTests.testLinkOpenCommandsStayInactiveInCodePicker' passed (0.0 seconds)
Test Case 'RefsCodeTests.testPreviewLayoutClampsHeightAndPickerRows' started at 2026-11-29 14:23:29.145
Test Case 'RefsCodeTests.testPreviewLayoutClampsHeightAndPickerRows' passed (0.0 seconds)
Test Case 'RefsCodeTests.testPreviewWellShowsTabsFencesAndBoundedContentWithoutChangingPayload' started at 2026-11-29 14:23:29.145
Test Case 'RefsCodeTests.testPreviewWellShowsTabsFencesAndBoundedContentWithoutChangingPayload' passed (0.0 seconds)
Test Case 'RefsCodeTests.testRefListSourceMarkdownPointerSurvivesCacheRoundTrip' started at 2026-11-29 14:23:29.146
Test Case 'RefsCodeTests.testRefListSourceMarkdownPointerSurvivesCacheRoundTrip' passed (0.002 seconds)
Test Suite 'RefsCodeTests' passed at 2026-11-29 14:23:29.148
	 Executed 13 tests, with 0 failures (0 unexpected) in 0.009 (0.009) seconds
Test Suite 'RefsCopyAlternatesTests' started at 2026-11-29 14:23:29.148
Test Case 'RefsCopyAlternatesTests.testAlternatesKeepEveryRowInPlaceAndPreviewExactPayloads' started at 2026-11-29 14:23:29.148
Test Case 'RefsCopyAlternatesTests.testAlternatesKeepEveryRowInPlaceAndPreviewExactPayloads' passed (0.005 seconds)
Test Case 'RefsCopyAlternatesTests.testHomePathsCopyWithTilde' started at 2026-11-29 14:23:29.153
Test Case 'RefsCopyAlternatesTests.testHomePathsCopyWithTilde' passed (0.002 seconds)
Test Case 'RefsCopyAlternatesTests.testHomePathsStayAbsoluteWhenTheyCannotBeShortened' started at 2026-11-29 14:23:29.155
Test Case 'RefsCopyAlternatesTests.testHomePathsStayAbsoluteWhenTheyCannotBeShortened' passed (0.002 seconds)
Test Case 'RefsCopyAlternatesTests.testObsidianURLFollowsNotePathWithEncodingAndFixedPosition' started at 2026-11-29 14:23:29.156
Test Case 'RefsCopyAlternatesTests.testObsidianURLFollowsNotePathWithEncodingAndFixedPosition' passed (0.001 seconds)
Test Case 'RefsCopyAlternatesTests.testOptionAndShiftKeyMappingKeepsOtherModifiersConsumed' started at 2026-11-29 14:23:29.157
Test Case 'RefsCopyAlternatesTests.testOptionAndShiftKeyMappingKeepsOtherModifiersConsumed' passed (0.001 seconds)
Test Case 'RefsCopyAlternatesTests.testPickerQuoteOnlyAndStandaloneFallback' started at 2026-11-29 14:23:29.158
Test Case 'RefsCopyAlternatesTests.testPickerQuoteOnlyAndStandaloneFallback' passed (0.001 seconds)
Test Case 'RefsCopyAlternatesTests.testQueuedAlternateKeepsRequestedVariantAndCloseRevokesIt' started at 2026-11-29 14:23:29.159
Test Case 'RefsCopyAlternatesTests.testQueuedAlternateKeepsRequestedVariantAndCloseRevokesIt' passed (0.002 seconds)
Test Case 'RefsCopyAlternatesTests.testSelectedAlternateAndFailedWriteRetryStayFrozenAfterOptionRelease' started at 2026-11-29 14:23:29.160
Test Case 'RefsCopyAlternatesTests.testSelectedAlternateAndFailedWriteRetryStayFrozenAfterOptionRelease' passed (0.001 seconds)
Test Case 'RefsCopyAlternatesTests.testTitledLinksAndHomeAbbreviationBoundaries' started at 2026-11-29 14:23:29.162
Test Case 'RefsCopyAlternatesTests.testTitledLinksAndHomeAbbreviationBoundaries' passed (0.0 seconds)
Test Suite 'RefsCopyAlternatesTests' passed at 2026-11-29 14:23:29.162
	 Executed 9 tests, with 0 failures (0 unexpected) in 0.014 (0.014) seconds
Test Suite 'RefsCopyTests' started at 2026-11-29 14:23:29.162
Test Case 'RefsCopyTests.testAllNotesConfirmationTitlesUseTheActualNoteCount' started at 2026-11-29 14:23:29.162
Test Case 'RefsCopyTests.testAllNotesConfirmationTitlesUseTheActualNoteCount' passed (0.001 seconds)
Test Case 'RefsCopyTests.testCardLoadFailureAndTransientMessageState' started at 2026-11-29 14:23:29.162
Test Case 'RefsCopyTests.testCardLoadFailureAndTransientMessageState' passed (0.0 seconds)
Test Case 'RefsCopyTests.testCardMoveWrapsAndCapacityKeepsOrResetsSelection' started at 2026-11-29 14:23:29.163
Test Case 'RefsCopyTests.testCardMoveWrapsAndCapacityKeepsOrResetsSelection' passed (0.001 seconds)
Test Case 'RefsCopyTests.testCardQueuesMatchingNotesAndRevokesOnClose' started at 2026-11-29 14:23:29.164
Test Case 'RefsCopyTests.testCardQueuesMatchingNotesAndRevokesOnClose' passed (0.0 seconds)
Test Case 'RefsCopyTests.testCatalogCountsMarkerIDsAcrossRecordsWithoutPDFs' started at 2026-11-29 14:23:29.164
Test Case 'RefsCopyTests.testCatalogCountsMarkerIDsAcrossRecordsWithoutPDFs' passed (0.0 seconds)
Test Case 'RefsCopyTests.testChatCatalogHasFixedLettersAndMarkerDefault' started at 2026-11-29 14:23:29.165
Test Case 'RefsCopyTests.testChatCatalogHasFixedLettersAndMarkerDefault' passed (0.0 seconds)
Test Case 'RefsCopyTests.testDigitRowsUseCommentedHighlightsWhileAllNotesIncludesStandaloneNotes' started at 2026-11-29 14:23:29.165
Test Case 'RefsCopyTests.testDigitRowsUseCommentedHighlightsWhileAllNotesIncludesStandaloneNotes' passed (0.0 seconds)
Test Case 'RefsCopyTests.testDigitThenReturnWhileNotesLoadCopiesThatNoteAndDropsTheRest' started at 2026-11-29 14:23:29.165
Test Case 'RefsCopyTests.testDigitThenReturnWhileNotesLoadCopiesThatNoteAndDropsTheRest' passed (0.0 seconds)
Test Case 'RefsCopyTests.testGroupCopyKeepsPiecesInOrderWithBlankLineBetween' started at 2026-11-29 14:23:29.166
Test Case 'RefsCopyTests.testGroupCopyKeepsPiecesInOrderWithBlankLineBetween' passed (0.0 seconds)
Test Case 'RefsCopyTests.testHighlightPickerEntriesExcludeImagesAndEmptyQuotes' started at 2026-11-29 14:23:29.166
Test Case 'RefsCopyTests.testHighlightPickerEntriesExcludeImagesAndEmptyQuotes' passed (0.0 seconds)
Test Case 'RefsCopyTests.testHighlightThenReturnWhileNotesLoadCopiesTheFirstHighlight' started at 2026-11-29 14:23:29.166
Test Case 'RefsCopyTests.testHighlightThenReturnWhileNotesLoadCopiesTheFirstHighlight' passed (0.001 seconds)
Test Case 'RefsCopyTests.testKeyMapNormalizesLettersAndRoutesControlKeys' started at 2026-11-29 14:23:29.167
Test Case 'RefsCopyTests.testKeyMapNormalizesLettersAndRoutesControlKeys' passed (0.0 seconds)
Test Case 'RefsCopyTests.testLayoutReturnsFittingNoteRows' started at 2026-11-29 14:23:29.167
Test Case 'RefsCopyTests.testLayoutReturnsFittingNoteRows' passed (0.1 seconds)
Test Case 'RefsCopyTests.testMarkdownLinkEscapingIsNarrowAndDeterministic' started at 2026-11-29 14:23:29.268
Test Case 'RefsCopyTests.testMarkdownLinkEscapingIsNarrowAndDeterministic' passed (0.0 seconds)
Test Case 'RefsCopyTests.testMarkerIDDistinguishesPresentNullAndMissingThroughCache' started at 2026-11-29 14:23:29.268
Test Case 'RefsCopyTests.testMarkerIDDistinguishesPresentNullAndMissingThroughCache' passed (0.001 seconds)
Test Case 'RefsCopyTests.testMissingRowsExplainAbsenceAndOlderBob' started at 2026-11-29 14:23:29.269
Test Case 'RefsCopyTests.testMissingRowsExplainAbsenceAndOlderBob' passed (0.0 seconds)
Test Case 'RefsCopyTests.testNoteFormatHandlesBlankQuoteLinesAndMissingProvenance' started at 2026-11-29 14:23:29.269
Test Case 'RefsCopyTests.testNoteFormatHandlesBlankQuoteLinesAndMissingProvenance' passed (0.0 seconds)
Test Case 'RefsCopyTests.testOnPageDotRangeOnlyFiresOnCatalogRowsCarryingTheDot' started at 2026-11-29 14:23:29.270
Test Case 'RefsCopyTests.testOnPageDotRangeOnlyFiresOnCatalogRowsCarryingTheDot' passed (0.0 seconds)
Test Case 'RefsCopyTests.testOpenCommandsOutsidePickersAreHarmless' started at 2026-11-29 14:23:29.270
Test Case 'RefsCopyTests.testOpenCommandsOutsidePickersAreHarmless' passed (0.0 seconds)
Test Case 'RefsCopyTests.testPaperCatalogFormatsValuesAndNotes' started at 2026-11-29 14:23:29.270
Test Case 'RefsCopyTests.testPaperCatalogFormatsValuesAndNotes' passed (0.001 seconds)
Test Case 'RefsCopyTests.testPendingTimeoutShowsErrorAndClearsQueuedCopy' started at 2026-11-29 14:23:29.271
Test Case 'RefsCopyTests.testPendingTimeoutShowsErrorAndClearsQueuedCopy' passed (0.0 seconds)
Test Case 'RefsCopyTests.testPickerEscKeepsCardAndUnknownKeysStayTransient' started at 2026-11-29 14:23:29.271
Test Case 'RefsCopyTests.testPickerEscKeepsCardAndUnknownKeysStayTransient' passed (0.0 seconds)
Test Case 'RefsCopyTests.testPickerWindowsAndCopiesDigitsAndAll' started at 2026-11-29 14:23:29.271
Test Case 'RefsCopyTests.testPickerWindowsAndCopiesDigitsAndAll' passed (0.002 seconds)
Test Case 'RefsCopyTests.testQueuedHOpensPickerWhenNotesLoad' started at 2026-11-29 14:23:29.273
Test Case 'RefsCopyTests.testQueuedHOpensPickerWhenNotesLoad' passed (0.0 seconds)
Test Case 'RefsCopyTests.testResearchRefDecodesAndSurvivesSnapshotCache' started at 2026-11-29 14:23:29.273
Test Case 'RefsCopyTests.testResearchRefDecodesAndSurvivesSnapshotCache' passed (0.0 seconds)
Test Case 'RefsCopyTests.testSharedIDAndVisibleNoteCapacity' started at 2026-11-29 14:23:29.273
Test Case 'RefsCopyTests.testSharedIDAndVisibleNoteCapacity' passed (0.0 seconds)
Test Case 'RefsCopyTests.testShiftTopRowDigitsOpenByPhysicalKeyCode' started at 2026-11-29 14:23:29.274
Test Case 'RefsCopyTests.testShiftTopRowDigitsOpenByPhysicalKeyCode' passed (0.0 seconds)
Test Case 'RefsCopyTests.testShowDecodesBlockProvenanceAndOwnNotes' started at 2026-11-29 14:23:29.274
Test Case 'RefsCopyTests.testShowDecodesBlockProvenanceAndOwnNotes' passed (0.001 seconds)
Test Case 'RefsCopyTests.testUncommentedHighlightsShowHWithoutNoteRows' started at 2026-11-29 14:23:29.275
Test Case 'RefsCopyTests.testUncommentedHighlightsShowHWithoutNoteRows' passed (0.0 seconds)
Test Case 'RefsCopyTests.testYourNotesKeepsHighlightsAndStandaloneNotesInSourceOrder' started at 2026-11-29 14:23:29.275
Test Case 'RefsCopyTests.testYourNotesKeepsHighlightsAndStandaloneNotesInSourceOrder' passed (0.0 seconds)
Test Suite 'RefsCopyTests' passed at 2026-11-29 14:23:29.275
	 Executed 30 tests, with 0 failures (0 unexpected) in 0.113 (0.113) seconds
Test Suite 'RefsDecodingTests' started at 2026-11-29 14:23:29.275
Test Case 'RefsDecodingTests.testCacheRoundTripPreservesRecords' started at 2026-11-29 14:23:29.275
Test Case 'RefsDecodingTests.testCacheRoundTripPreservesRecords' passed (0.006 seconds)
Test Case 'RefsDecodingTests.testGoldenEnvelopeDecodesWithOneLossySkip' started at 2026-11-29 14:23:29.281
Test Case 'RefsDecodingTests.testGoldenEnvelopeDecodesWithOneLossySkip' passed (0.002 seconds)
Test Case 'RefsDecodingTests.testGoldenGitRowIsDatelessInPlainList' started at 2026-11-29 14:23:29.283
Test Case 'RefsDecodingTests.testGoldenGitRowIsDatelessInPlainList' passed (0.002 seconds)
Test Case 'RefsDecodingTests.testGoldenRowsCarryBlockedKindAndIdentityFields' started at 2026-11-29 14:23:29.285
Test Case 'RefsDecodingTests.testGoldenRowsCarryBlockedKindAndIdentityFields' passed (0.002 seconds)
Test Case 'RefsDecodingTests.testPlanResponseDecodesTodayTasks' started at 2026-11-29 14:23:29.287
Test Case 'RefsDecodingTests.testPlanResponseDecodesTodayTasks' passed (0.001 seconds)
Test Case 'RefsDecodingTests.testPlanTaskWithoutBlockIDDecodesAsNil' started at 2026-11-29 14:23:29.288
Test Case 'RefsDecodingTests.testPlanTaskWithoutBlockIDDecodesAsNil' passed (0.0 seconds)
Test Case 'RefsDecodingTests.testRowWithoutBlockedKeyDefaultsToFalse' started at 2026-11-29 14:23:29.288
Test Case 'RefsDecodingTests.testRowWithoutBlockedKeyDefaultsToFalse' passed (0.0 seconds)
Test Case 'RefsDecodingTests.testRowWithoutTaskKeyDecodesAsNilForOlderBob' started at 2026-11-29 14:23:29.288
Test Case 'RefsDecodingTests.testRowWithoutTaskKeyDecodesAsNilForOlderBob' passed (0.0 seconds)
Test Case 'RefsDecodingTests.testSnapshotSyncedAtSurvivesHighlightsCounts' started at 2026-11-29 14:23:29.288
Test Case 'RefsDecodingTests.testSnapshotSyncedAtSurvivesHighlightsCounts' passed (0.0 seconds)
Test Case 'RefsDecodingTests.testTaskRoundTripsThroughTheSnapshotCache' started at 2026-11-29 14:23:29.289
Test Case 'RefsDecodingTests.testTaskRoundTripsThroughTheSnapshotCache' passed (0.001 seconds)
Test Case 'RefsDecodingTests.testUnknownFieldsAreIgnored' started at 2026-11-29 14:23:29.290
Test Case 'RefsDecodingTests.testUnknownFieldsAreIgnored' passed (0.0 seconds)
Test Case 'RefsDecodingTests.testV2RowsDecodeTheirLocatedTask' started at 2026-11-29 14:23:29.290
Test Case 'RefsDecodingTests.testV2RowsDecodeTheirLocatedTask' passed (0.0 seconds)
Test Suite 'RefsDecodingTests' passed at 2026-11-29 14:23:29.290
	 Executed 12 tests, with 0 failures (0 unexpected) in 0.015 (0.015) seconds
Test Suite 'RefsFetchingTests' started at 2026-11-29 14:23:29.291
Test Case 'RefsFetchingTests.testCodeLaneDoesNotCancelTheListLane' started at 2026-11-29 14:23:29.291
Test Case 'RefsFetchingTests.testCodeLaneDoesNotCancelTheListLane' passed (2.016 seconds)
Test Case 'RefsFetchingTests.testCodeRunsTheCodeArgv' started at 2026-11-29 14:23:31.306
Test Case 'RefsFetchingTests.testCodeRunsTheCodeArgv' passed (0.021 seconds)
Test Case 'RefsFetchingTests.testCodeSchemaMismatchSurfaces' started at 2026-11-29 14:23:31.327
Test Case 'RefsFetchingTests.testCodeSchemaMismatchSurfaces' passed (0.013 seconds)
Test Case 'RefsFetchingTests.testGoldenListDecodesThroughTheFetcher' started at 2026-11-29 14:23:31.340
Test Case 'RefsFetchingTests.testGoldenListDecodesThroughTheFetcher' passed (0.02 seconds)
Test Case 'RefsFetchingTests.testLinksLaneDoesNotCancelTheCodeLane' started at 2026-11-29 14:23:31.360
Test Case 'RefsFetchingTests.testLinksLaneDoesNotCancelTheCodeLane' passed (2.017 seconds)
Test Case 'RefsFetchingTests.testLinksRunsTheLinksArgv' started at 2026-11-29 14:23:33.377
Test Case 'RefsFetchingTests.testLinksRunsTheLinksArgv' passed (0.019 seconds)
Test Case 'RefsFetchingTests.testLinksSchemaMismatchSurfaces' started at 2026-11-29 14:23:33.396
Test Case 'RefsFetchingTests.testLinksSchemaMismatchSurfaces' passed (0.013 seconds)
Test Case 'RefsFetchingTests.testListRunsTheSnapshotArgv' started at 2026-11-29 14:23:33.409
Test Case 'RefsFetchingTests.testListRunsTheSnapshotArgv' passed (0.016 seconds)
Test Case 'RefsFetchingTests.testListWithGitDatesAddsTheGitFlag' started at 2026-11-29 14:23:33.425
Test Case 'RefsFetchingTests.testListWithGitDatesAddsTheGitFlag' passed (0.019 seconds)
Test Case 'RefsFetchingTests.testOlderBobCodeFailureMapsToUnsupported' started at 2026-11-29 14:23:33.444
Test Case 'RefsFetchingTests.testOlderBobCodeFailureMapsToUnsupported' passed (0.011 seconds)
Test Case 'RefsFetchingTests.testOlderBobFailureMapsToUpdateMessage' started at 2026-11-29 14:23:33.455
Test Case 'RefsFetchingTests.testOlderBobFailureMapsToUpdateMessage' passed (0.011 seconds)
Test Case 'RefsFetchingTests.testOlderBobLinksFailureMapsToUnsupported' started at 2026-11-29 14:23:33.466
Test Case 'RefsFetchingTests.testOlderBobLinksFailureMapsToUnsupported' passed (0.011 seconds)
Test Case 'RefsFetchingTests.testOverlappingRenamesDoNotCancelEachOther' started at 2026-11-29 14:23:33.476
Test Case 'RefsFetchingTests.testOverlappingRenamesDoNotCancelEachOther' passed (1.016 seconds)
Test Case 'RefsFetchingTests.testPlanLaneDoesNotCancelTheListLane' started at 2026-11-29 14:23:34.492
Test Case 'RefsFetchingTests.testPlanLaneDoesNotCancelTheListLane' passed (2.018 seconds)
Test Case 'RefsFetchingTests.testPlanRunsThePlanArgv' started at 2026-11-29 14:23:36.509
Test Case 'RefsFetchingTests.testPlanRunsThePlanArgv' passed (0.017 seconds)
Test Case 'RefsFetchingTests.testRenameErrorEnvelopeDecodesEvenWhenBobExitsOne' started at 2026-11-29 14:23:36.526
Test Case 'RefsFetchingTests.testRenameErrorEnvelopeDecodesEvenWhenBobExitsOne' passed (0.011 seconds)
Test Case 'RefsFetchingTests.testRenameRejectsUnexpectedSchemaVersion' started at 2026-11-29 14:23:36.537
Test Case 'RefsFetchingTests.testRenameRejectsUnexpectedSchemaVersion' passed (0.012 seconds)
Test Case 'RefsFetchingTests.testRenameUsesExactArgvAndNonCancellingLane' started at 2026-11-29 14:23:36.549
Test Case 'RefsFetchingTests.testRenameUsesExactArgvAndNonCancellingLane' passed (0.015 seconds)
Test Case 'RefsFetchingTests.testSameLaneReplacementCancelsTheFirstFetch' started at 2026-11-29 14:23:36.564
Test Case 'RefsFetchingTests.testSameLaneReplacementCancelsTheFirstFetch' passed (3.515 seconds)
Test Case 'RefsFetchingTests.testScanLaneDoesNotCancelItself' started at 2026-11-29 14:23:40.078
Test Case 'RefsFetchingTests.testScanLaneDoesNotCancelItself' passed (2.016 seconds)
Test Case 'RefsFetchingTests.testScanRejectsSchemaMismatch' started at 2026-11-29 14:23:42.095
Test Case 'RefsFetchingTests.testScanRejectsSchemaMismatch' passed (0.014 seconds)
Test Case 'RefsFetchingTests.testScanRetriesWithoutAttendedFlagAndRemembers' started at 2026-11-29 14:23:42.108
Test Case 'RefsFetchingTests.testScanRetriesWithoutAttendedFlagAndRemembers' passed (0.042 seconds)
Test Case 'RefsFetchingTests.testScanReturnsPartialReportOnExitOne' started at 2026-11-29 14:23:42.150
Test Case 'RefsFetchingTests.testScanReturnsPartialReportOnExitOne' passed (0.014 seconds)
Test Case 'RefsFetchingTests.testScanRunsTheScanArgv' started at 2026-11-29 14:23:42.164
Test Case 'RefsFetchingTests.testScanRunsTheScanArgv' passed (0.016 seconds)
Test Case 'RefsFetchingTests.testSchemaMismatchSurfaces' started at 2026-11-29 14:23:42.180
Test Case 'RefsFetchingTests.testSchemaMismatchSurfaces' passed (0.012 seconds)
Test Case 'RefsFetchingTests.testTodayErrorEnvelopeExitOneAndOlderBobExitTwo' started at 2026-11-29 14:23:42.192
Test Case 'RefsFetchingTests.testTodayErrorEnvelopeExitOneAndOlderBobExitTwo' passed (0.024 seconds)
Test Case 'RefsFetchingTests.testTodayPreviewsCancelPreviousPreviewLaneOnly' started at 2026-11-29 14:23:42.217
Test Case 'RefsFetchingTests.testTodayPreviewsCancelPreviousPreviewLaneOnly' passed (0.716 seconds)
Test Case 'RefsFetchingTests.testTodaySchemaMismatchAndTransportMapping' started at 2026-11-29 14:23:42.933
Test Case 'RefsFetchingTests.testTodaySchemaMismatchAndTransportMapping' passed (0.014 seconds)
Test Case 'RefsFetchingTests.testTodaySelectorsAndDryRunArgv' started at 2026-11-29 14:23:42.946
Test Case 'RefsFetchingTests.testTodaySelectorsAndDryRunArgv' passed (0.098 seconds)
Test Case 'RefsFetchingTests.testTodayTimeoutMapping' started at 2026-11-29 14:23:43.044
Test Case 'RefsFetchingTests.testTodayTimeoutMapping' passed (0.0 seconds)
Test Case 'RefsFetchingTests.testTodayWritesNeverCancelAndPreviewsUseSeparateLane' started at 2026-11-29 14:23:43.044
Test Case 'RefsFetchingTests.testTodayWritesNeverCancelAndPreviewsUseSeparateLane' passed (0.316 seconds)
Test Suite 'RefsFetchingTests' passed at 2026-11-29 14:23:43.361
	 Executed 31 tests, with 0 failures (0 unexpected) in 14.07 (14.07) seconds
Test Suite 'RefsHighlightsTabsTests' started at 2026-11-29 14:23:43.361
Test Case 'RefsHighlightsTabsTests.testCurrentIDNilWhenCurrentRowOutOfScope' started at 2026-11-29 14:23:43.361
Test Case 'RefsHighlightsTabsTests.testCurrentIDNilWhenCurrentRowOutOfScope' passed (0.001 seconds)
Test Case 'RefsHighlightsTabsTests.testLocatorUsesTitleAndWindowAndRejectsClosedOrAmbiguousTabs' started at 2026-11-29 14:23:43.362
Test Case 'RefsHighlightsTabsTests.testLocatorUsesTitleAndWindowAndRejectsClosedOrAmbiguousTabs' passed (0.001 seconds)
Test Case 'RefsHighlightsTabsTests.testMatcherMarksMainWindowCurrentAndDeduplicatesItems' started at 2026-11-29 14:23:43.362
Test Case 'RefsHighlightsTabsTests.testMatcherMarksMainWindowCurrentAndDeduplicatesItems' passed (0.0 seconds)
Test Case 'RefsHighlightsTabsTests.testMatcherResolvesSymlinksAndRejectsPathsOutsideVault' started at 2026-11-29 14:23:43.363
Test Case 'RefsHighlightsTabsTests.testMatcherResolvesSymlinksAndRejectsPathsOutsideVault' passed (0.001 seconds)
Test Case 'RefsHighlightsTabsTests.testMatcherReturnsCollisionAndUnmatchedRowsWithReservedIDs' started at 2026-11-29 14:23:43.363
Test Case 'RefsHighlightsTabsTests.testMatcherReturnsCollisionAndUnmatchedRowsWithReservedIDs' passed (0.0 seconds)
Test Case 'RefsHighlightsTabsTests.testMatcherSetsPageNumberOnlyOnSelectedTabs' started at 2026-11-29 14:23:43.364
Test Case 'RefsHighlightsTabsTests.testMatcherSetsPageNumberOnlyOnSelectedTabs' passed (0.0 seconds)
Test Case 'RefsHighlightsTabsTests.testMatcherUsesResolvedPathBeforeCollisionAndMatchesNames' started at 2026-11-29 14:23:43.364
Test Case 'RefsHighlightsTabsTests.testMatcherUsesResolvedPathBeforeCollisionAndMatchesNames' passed (0.001 seconds)
Test Case 'RefsHighlightsTabsTests.testPageCaptionParsesEnDashAndHyphen' started at 2026-11-29 14:23:43.365
Test Case 'RefsHighlightsTabsTests.testPageCaptionParsesEnDashAndHyphen' passed (0.0 seconds)
Test Case 'RefsHighlightsTabsTests.testPageNumberParsesDashVariantsAndNoSuffix' started at 2026-11-29 14:23:43.365
Test Case 'RefsHighlightsTabsTests.testPageNumberParsesDashVariantsAndNoSuffix' passed (0.0 seconds)
Test Case 'RefsHighlightsTabsTests.testSessionDropsOlderRefreshAndDoesNotReadWhenUntrusted' started at 2026-11-29 14:23:43.365
Test Case 'RefsHighlightsTabsTests.testSessionDropsOlderRefreshAndDoesNotReadWhenUntrusted' passed (0.001 seconds)
Test Case 'RefsHighlightsTabsTests.testSessionRefreshTouchesCurrentAndSelectRecordsRecency' started at 2026-11-29 14:23:43.366
Test Case 'RefsHighlightsTabsTests.testSessionRefreshTouchesCurrentAndSelectRecordsRecency' passed (0.1 seconds)
Test Case 'RefsHighlightsTabsTests.testTabsBrowseOrderScopeAndPreselection' started at 2026-11-29 14:23:43.466
Test Case 'RefsHighlightsTabsTests.testTabsBrowseOrderScopeAndPreselection' passed (0.0 seconds)
Test Case 'RefsHighlightsTabsTests.testTabsSearchRanksMatchedAndSyntheticTitlesAndCounts' started at 2026-11-29 14:23:43.466
Test Case 'RefsHighlightsTabsTests.testTabsSearchRanksMatchedAndSyntheticTitlesAndCounts' passed (0.001 seconds)
Test Case 'RefsHighlightsTabsTests.testUnavailableReaderReturnsNameFreeFailure' started at 2026-11-29 14:23:43.467
Test Case 'RefsHighlightsTabsTests.testUnavailableReaderReturnsNameFreeFailure' passed (0.0 seconds)
Test Suite 'RefsHighlightsTabsTests' passed at 2026-11-29 14:23:43.467
	 Executed 14 tests, with 0 failures (0 unexpected) in 0.107 (0.107) seconds
Test Suite 'RefsImageMetricsTests' started at 2026-11-29 14:23:43.467
Test Case 'RefsImageMetricsTests.testDisplaySizeFitsWithoutUpscalingAndRoundsDown' started at 2026-11-29 14:23:43.467
Test Case 'RefsImageMetricsTests.testDisplaySizeFitsWithoutUpscalingAndRoundsDown' passed (0.0 seconds)
Test Case 'RefsImageMetricsTests.testIntrinsicPointSizeUsesDPIThresholdAndOrientation' started at 2026-11-29 14:23:43.467
Test Case 'RefsImageMetricsTests.testIntrinsicPointSizeUsesDPIThresholdAndOrientation' passed (0.0 seconds)
Test Case 'RefsImageMetricsTests.testVaultAssetPathResolvesOnlyLexicallyContainedRelativePaths' started at 2026-11-29 14:23:43.467
Test Case 'RefsImageMetricsTests.testVaultAssetPathResolvesOnlyLexicallyContainedRelativePaths' passed (0.1 seconds)
Test Suite 'RefsImageMetricsTests' passed at 2026-11-29 14:23:43.568
	 Executed 3 tests, with 0 failures (0 unexpected) in 0.1 (0.1) seconds
Test Suite 'RefsInspectorTests' started at 2026-11-29 14:23:43.568
Test Case 'RefsInspectorTests.testAbstractAfterABareHeading' started at 2026-11-29 14:23:43.568
Test Case 'RefsInspectorTests.testAbstractAfterABareHeading' passed (0.0 seconds)
Test Case 'RefsInspectorTests.testAbstractAfterAPrefixedHeading' started at 2026-11-29 14:23:43.568
Test Case 'RefsInspectorTests.testAbstractAfterAPrefixedHeading' passed (0.0 seconds)
Test Case 'RefsInspectorTests.testAbstractCapsAt420Characters' started at 2026-11-29 14:23:43.568
Test Case 'RefsInspectorTests.testAbstractCapsAt420Characters' passed (0.0 seconds)
Test Case 'RefsInspectorTests.testAbstractReturnsNilWithoutAHeading' started at 2026-11-29 14:23:43.569
Test Case 'RefsInspectorTests.testAbstractReturnsNilWithoutAHeading' passed (0.0 seconds)
Test Case 'RefsInspectorTests.testBottomLineCapsLongParagraphsAtAWordBoundary' started at 2026-11-29 14:23:43.569
Test Case 'RefsInspectorTests.testBottomLineCapsLongParagraphsAtAWordBoundary' passed (0.0 seconds)
Test Case 'RefsInspectorTests.testBottomLineCollectsBullets' started at 2026-11-29 14:23:43.569
Test Case 'RefsInspectorTests.testBottomLineCollectsBullets' passed (0.0 seconds)
Test Case 'RefsInspectorTests.testBottomLineFindsAParagraph' started at 2026-11-29 14:23:43.569
Test Case 'RefsInspectorTests.testBottomLineFindsAParagraph' passed (0.0 seconds)
Test Case 'RefsInspectorTests.testBottomLineMatchesHeadingVariants' started at 2026-11-29 14:23:43.569
Test Case 'RefsInspectorTests.testBottomLineMatchesHeadingVariants' passed (0.0 seconds)
Test Case 'RefsInspectorTests.testBottomLineReturnsNilWithoutAHeading' started at 2026-11-29 14:23:43.570
Test Case 'RefsInspectorTests.testBottomLineReturnsNilWithoutAHeading' passed (0.0 seconds)
Test Case 'RefsInspectorTests.testBottomLineStopsAtABlankLine' started at 2026-11-29 14:23:43.570
Test Case 'RefsInspectorTests.testBottomLineStopsAtABlankLine' passed (0.0 seconds)
Test Case 'RefsInspectorTests.testCommentedHighlightsKeepOnlyCommentedHighlights' started at 2026-11-29 14:23:43.570
Test Case 'RefsInspectorTests.testCommentedHighlightsKeepOnlyCommentedHighlights' passed (0.0 seconds)
Test Case 'RefsInspectorTests.testCommentedHighlightsReturnAllEightInNoteOrder' started at 2026-11-29 14:23:43.570
Test Case 'RefsInspectorTests.testCommentedHighlightsReturnAllEightInNoteOrder' passed (0.0 seconds)
Test Case 'RefsInspectorTests.testDisplayPageLabel' started at 2026-11-29 14:23:43.570
Test Case 'RefsInspectorTests.testDisplayPageLabel' passed (0.0 seconds)
Test Case 'RefsInspectorTests.testEntryAccessibilityLabelShapes' started at 2026-11-29 14:23:43.570
Test Case 'RefsInspectorTests.testEntryAccessibilityLabelShapes' passed (0.001 seconds)
Test Case 'RefsInspectorTests.testFeedAvailabilityCountsAndAccessibilityForMixedImages' started at 2026-11-29 14:23:43.571
Test Case 'RefsInspectorTests.testFeedAvailabilityCountsAndAccessibilityForMixedImages' passed (0.0 seconds)
Test Case 'RefsInspectorTests.testFeedEntryKindsNoteCardsAndImageAccessibility' started at 2026-11-29 14:23:43.571
Test Case 'RefsInspectorTests.testFeedEntryKindsNoteCardsAndImageAccessibility' passed (0.1 seconds)
Test Case 'RefsInspectorTests.testFeedHiddenAccessibilityLabelRevealAnnouncementAndHeader' started at 2026-11-29 14:23:43.672
Test Case 'RefsInspectorTests.testFeedHiddenAccessibilityLabelRevealAnnouncementAndHeader' passed (0.002 seconds)
Test Case 'RefsInspectorTests.testFeedImageCountsAppearOnlyForHiddenResolvableImages' started at 2026-11-29 14:23:43.674
Test Case 'RefsInspectorTests.testFeedImageCountsAppearOnlyForHiddenResolvableImages' passed (0.0 seconds)
Test Case 'RefsInspectorTests.testFeedMoreTextStrings' started at 2026-11-29 14:23:43.674
Test Case 'RefsInspectorTests.testFeedMoreTextStrings' passed (0.002 seconds)
Test Case 'RefsInspectorTests.testFeedPageRunsOverOneStream' started at 2026-11-29 14:23:43.676
Test Case 'RefsInspectorTests.testFeedPageRunsOverOneStream' passed (0.0 seconds)
Test Case 'RefsInspectorTests.testFocusRangeExactAndSeveralNotesOnOnePage' started at 2026-11-29 14:23:43.676
Test Case 'RefsInspectorTests.testFocusRangeExactAndSeveralNotesOnOnePage' passed (0.001 seconds)
Test Case 'RefsInspectorTests.testFocusRangeNearestTieGoesLowerAndGroups' started at 2026-11-29 14:23:43.677
Test Case 'RefsInspectorTests.testFocusRangeNearestTieGoesLowerAndGroups' passed (0.001 seconds)
Test Case 'RefsInspectorTests.testFocusRangeNoNumericLabelsAndEmptyFeed' started at 2026-11-29 14:23:43.678
Test Case 'RefsInspectorTests.testFocusRangeNoNumericLabelsAndEmptyFeed' passed (0.0 seconds)
Test Case 'RefsInspectorTests.testGroupFixtureDecodesPiecesHeadFirst' started at 2026-11-29 14:23:43.678
Test Case 'RefsInspectorTests.testGroupFixtureDecodesPiecesHeadFirst' passed (0.001 seconds)
Test Case 'RefsInspectorTests.testGroupStaysOneEntryWhileNoteChipCountsCommentedPieces' started at 2026-11-29 14:23:43.679
Test Case 'RefsInspectorTests.testGroupStaysOneEntryWhileNoteChipCountsCommentedPieces' passed (0.0 seconds)
Test Case 'RefsInspectorTests.testGroupVoiceOverHasOneElementPerPiece' started at 2026-11-29 14:23:43.679
Test Case 'RefsInspectorTests.testGroupVoiceOverHasOneElementPerPiece' passed (0.0 seconds)
Test Case 'RefsInspectorTests.testGroupWithTwoNoteCardsCountsOneHiddenEntry' started at 2026-11-29 14:23:43.680
Test Case 'RefsInspectorTests.testGroupWithTwoNoteCardsCountsOneHiddenEntry' passed (0.001 seconds)
Test Case 'RefsInspectorTests.testGroupWithoutPiecesDecodesAsSingle' started at 2026-11-29 14:23:43.681
Test Case 'RefsInspectorTests.testGroupWithoutPiecesDecodesAsSingle' passed (0.0 seconds)
Test Case 'RefsInspectorTests.testHighlightPickerPreservesPluralPageLabels' started at 2026-11-29 14:23:43.681
Test Case 'RefsInspectorTests.testHighlightPickerPreservesPluralPageLabels' passed (0.0 seconds)
Test Case 'RefsInspectorTests.testHighlightsFixtureProjectsInspectorHighlights' started at 2026-11-29 14:23:43.681
Test Case 'RefsInspectorTests.testHighlightsFixtureProjectsInspectorHighlights' passed (0.001 seconds)
Test Case 'RefsInspectorTests.testInspectorEntriesIncludeImageHighlightsAndStandaloneNotes' started at 2026-11-29 14:23:43.682
Test Case 'RefsInspectorTests.testInspectorEntriesIncludeImageHighlightsAndStandaloneNotes' passed (0.0 seconds)
Test Case 'RefsInspectorTests.testIsInspectorHighlightMembership' started at 2026-11-29 14:23:43.682
Test Case 'RefsInspectorTests.testIsInspectorHighlightMembership' passed (0.0 seconds)
Test Case 'RefsInspectorTests.testMissingAnnotationsVariantDecodesEmpty' started at 2026-11-29 14:23:43.682
Test Case 'RefsInspectorTests.testMissingAnnotationsVariantDecodesEmpty' passed (0.0 seconds)
Test Case 'RefsInspectorTests.testMoreTextStrings' started at 2026-11-29 14:23:43.682
Test Case 'RefsInspectorTests.testMoreTextStrings' passed (0.0 seconds)
Test Case 'RefsInspectorTests.testNotesPageClampKeepsTheNearestValidRevealedPage' started at 2026-11-29 14:23:43.683
Test Case 'RefsInspectorTests.testNotesPageClampKeepsTheNearestValidRevealedPage' passed (0.0 seconds)
Test Case 'RefsInspectorTests.testNotesPageDefaultsAndClampsSize' started at 2026-11-29 14:23:43.683
Test Case 'RefsInspectorTests.testNotesPageDefaultsAndClampsSize' passed (0.0 seconds)
Test Case 'RefsInspectorTests.testNotesPageRevealThroughCoversIndexInWholePages' started at 2026-11-29 14:23:43.683
Test Case 'RefsInspectorTests.testNotesPageRevealThroughCoversIndexInWholePages' passed (0.0 seconds)
Test Case 'RefsInspectorTests.testNotesPageRevealsEightNotesInPages' started at 2026-11-29 14:23:43.683
Test Case 'RefsInspectorTests.testNotesPageRevealsEightNotesInPages' passed (0.0 seconds)
Test Case 'RefsInspectorTests.testNotesPageShrunkenTotalClampsVisible' started at 2026-11-29 14:23:43.683
Test Case 'RefsInspectorTests.testNotesPageShrunkenTotalClampsVisible' passed (0.0 seconds)
Test Case 'RefsInspectorTests.testNotesPageTotalWithinFirstPageRevealsNothing' started at 2026-11-29 14:23:43.683
Test Case 'RefsInspectorTests.testNotesPageTotalWithinFirstPageRevealsNothing' passed (0.2 seconds)
Test Case 'RefsInspectorTests.testOutlineCleanTrimsDedupesAndCaps' started at 2026-11-29 14:23:43.883
Test Case 'RefsInspectorTests.testOutlineCleanTrimsDedupesAndCaps' passed (0.0 seconds)
Test Case 'RefsInspectorTests.testPageLabelReaderCoversEveryFormat' started at 2026-11-29 14:23:43.884
Test Case 'RefsInspectorTests.testPageLabelReaderCoversEveryFormat' passed (0.0 seconds)
Test Case 'RefsInspectorTests.testPagingRevealsTheNextPageOfASevenEntryFeed' started at 2026-11-29 14:23:43.884
Test Case 'RefsInspectorTests.testPagingRevealsTheNextPageOfASevenEntryFeed' passed (0.0 seconds)
Test Case 'RefsInspectorTests.testQuoteEmphasisPlainText' started at 2026-11-29 14:23:43.884
Test Case 'RefsInspectorTests.testQuoteEmphasisPlainText' passed (0.0 seconds)
Test Case 'RefsInspectorTests.testQuoteEmphasisRuns' started at 2026-11-29 14:23:43.884
Test Case 'RefsInspectorTests.testQuoteEmphasisRuns' passed (0.0 seconds)
Test Case 'RefsInspectorTests.testQuoteExcerptCountsPlainCharactersWithUnicode' started at 2026-11-29 14:23:43.885
Test Case 'RefsInspectorTests.testQuoteExcerptCountsPlainCharactersWithUnicode' passed (0.1 seconds)
Test Case 'RefsInspectorTests.testQuoteExcerptKeepsDelimitersAndSpacing' started at 2026-11-29 14:23:43.985
Test Case 'RefsInspectorTests.testQuoteExcerptKeepsDelimitersAndSpacing' passed (0.0 seconds)
Test Case 'RefsInspectorTests.testQuoteExcerptLeadInNeverCrossesALineBreak' started at 2026-11-29 14:23:43.985
Test Case 'RefsInspectorTests.testQuoteExcerptLeadInNeverCrossesALineBreak' passed (0.0 seconds)
Test Case 'RefsInspectorTests.testQuoteExcerptWithEarlyRunIsUnchanged' started at 2026-11-29 14:23:43.986
Test Case 'RefsInspectorTests.testQuoteExcerptWithEarlyRunIsUnchanged' passed (0.0 seconds)
Test Case 'RefsInspectorTests.testQuoteExcerptWithFewWordsBeforeTheRunKeepsThemAll' started at 2026-11-29 14:23:43.986
Test Case 'RefsInspectorTests.testQuoteExcerptWithFewWordsBeforeTheRunKeepsThemAll' passed (0.0 seconds)
Test Case 'RefsInspectorTests.testQuoteExcerptWithFullyStrongQuoteIsUnchanged' started at 2026-11-29 14:23:43.986
Test Case 'RefsInspectorTests.testQuoteExcerptWithFullyStrongQuoteIsUnchanged' passed (0.0 seconds)
Test Case 'RefsInspectorTests.testQuoteExcerptWithLateRunKeepsALeadIn' started at 2026-11-29 14:23:43.986
Test Case 'RefsInspectorTests.testQuoteExcerptWithLateRunKeepsALeadIn' passed (0.0 seconds)
Test Case 'RefsInspectorTests.testQuoteExcerptWithUnpairedMarkerIsUnchanged' started at 2026-11-29 14:23:43.986
Test Case 'RefsInspectorTests.testQuoteExcerptWithUnpairedMarkerIsUnchanged' passed (0.0 seconds)
Test Case 'RefsInspectorTests.testQuoteExcerptWithoutRunIsUnchanged' started at 2026-11-29 14:23:43.987
Test Case 'RefsInspectorTests.testQuoteExcerptWithoutRunIsUnchanged' passed (0.0 seconds)
Test Case 'RefsInspectorTests.testReadingTimeCountsPomodorosByCeiling' started at 2026-11-29 14:23:43.987
Test Case 'RefsInspectorTests.testReadingTimeCountsPomodorosByCeiling' passed (0.1 seconds)
Test Case 'RefsInspectorTests.testReadingTimeFormatsSingularPomodoro' started at 2026-11-29 14:23:44.087
Test Case 'RefsInspectorTests.testReadingTimeFormatsSingularPomodoro' passed (0.0 seconds)
Test Case 'RefsInspectorTests.testReadingTimeMinimums' started at 2026-11-29 14:23:44.087
Test Case 'RefsInspectorTests.testReadingTimeMinimums' passed (0.0 seconds)
Test Case 'RefsInspectorTests.testReadingTimeRoundsLongReadsToFive' started at 2026-11-29 14:23:44.087
Test Case 'RefsInspectorTests.testReadingTimeRoundsLongReadsToFive' passed (0.0 seconds)
Test Case 'RefsInspectorTests.testShowDecodesImageFieldsLossilyAndCleansPaths' started at 2026-11-29 14:23:44.088
Test Case 'RefsInspectorTests.testShowDecodesImageFieldsLossilyAndCleansPaths' passed (0.0 seconds)
Test Case 'RefsInspectorTests.testShowDecodesTheTwoVaultImageShapes' started at 2026-11-29 14:23:44.088
Test Case 'RefsInspectorTests.testShowDecodesTheTwoVaultImageShapes' passed (0.0 seconds)
Test Case 'RefsInspectorTests.testShowFieldsAreLossy' started at 2026-11-29 14:23:44.088
Test Case 'RefsInspectorTests.testShowFieldsAreLossy' passed (0.0 seconds)
Test Case 'RefsInspectorTests.testShowFixtureDecodesAnnotationsAndTasks' started at 2026-11-29 14:23:44.088
Test Case 'RefsInspectorTests.testShowFixtureDecodesAnnotationsAndTasks' passed (0.0 seconds)
Test Case 'RefsInspectorTests.testShowFixtureOverrideServesTheVariant' started at 2026-11-29 14:23:44.089
Test Case 'RefsInspectorTests.testShowFixtureOverrideServesTheVariant' passed (0.015 seconds)
Test Case 'RefsInspectorTests.testShowLaneDoesNotCancelTheListLane' started at 2026-11-29 14:23:44.103
Test Case 'RefsInspectorTests.testShowLaneDoesNotCancelTheListLane' passed (2.019 seconds)
Test Case 'RefsInspectorTests.testShowRunsTheShowArgvOnItsOwnLane' started at 2026-11-29 14:23:46.122
Test Case 'RefsInspectorTests.testShowRunsTheShowArgvOnItsOwnLane' passed (0.018 seconds)
Test Case 'RefsInspectorTests.testShowSkipsUndecodableRows' started at 2026-11-29 14:23:46.141
Test Case 'RefsInspectorTests.testShowSkipsUndecodableRows' passed (0.0 seconds)
Test Case 'RefsInspectorTests.testShowUnknownFieldsAreIgnored' started at 2026-11-29 14:23:46.141
Test Case 'RefsInspectorTests.testShowUnknownFieldsAreIgnored' passed (0.0 seconds)
Test Suite 'RefsInspectorTests' passed at 2026-11-29 14:23:46.141
	 Executed 67 tests, with 0 failures (0 unexpected) in 2.573 (2.573) seconds
Test Suite 'RefsLinksTests' started at 2026-11-29 14:23:46.141
Test Case 'RefsLinksTests.testContentsGroupKeepsCLMOrderWhileLoadsFinishIndependently' started at 2026-11-29 14:23:46.141
Test Case 'RefsLinksTests.testContentsGroupKeepsCLMOrderWhileLoadsFinishIndependently' passed (0.001 seconds)
Test Case 'RefsLinksTests.testCopyEntrySeedsMatchCommandYFollowUpKeys' started at 2026-11-29 14:23:46.142
Test Case 'RefsLinksTests.testCopyEntrySeedsMatchCommandYFollowUpKeys' passed (0.0 seconds)
Test Case 'RefsLinksTests.testCopyPayloadsAreExactPlainMarkdownAllAndOptionAll' started at 2026-11-29 14:23:46.142
Test Case 'RefsLinksTests.testCopyPayloadsAreExactPlainMarkdownAllAndOptionAll' passed (0.001 seconds)
Test Case 'RefsLinksTests.testEnvelopeSkipsMalformedLinksButKeepsTheRest' started at 2026-11-29 14:23:46.143
Test Case 'RefsLinksTests.testEnvelopeSkipsMalformedLinksButKeepsTheRest' passed (0.0 seconds)
Test Case 'RefsLinksTests.testEveryStatusDecodes' started at 2026-11-29 14:23:46.143
Test Case 'RefsLinksTests.testEveryStatusDecodes' passed (0.0 seconds)
Test Case 'RefsLinksTests.testGoldenEnvelopeDecodesComputedFieldsAndIgnoresFutureKeys' started at 2026-11-29 14:23:46.143
Test Case 'RefsLinksTests.testGoldenEnvelopeDecodesComputedFieldsAndIgnoresFutureKeys' passed (0.0 seconds)
Test Case 'RefsLinksTests.testLAfterLinksFailedShowsTheReasonAndCopiesNothing' started at 2026-11-29 14:23:46.144
Test Case 'RefsLinksTests.testLAfterLinksFailedShowsTheReasonAndCopiesNothing' passed (0.0 seconds)
Test Case 'RefsLinksTests.testLKeyRemainsMarkdownLinkWithoutSavedMarkdown' started at 2026-11-29 14:23:46.144
Test Case 'RefsLinksTests.testLKeyRemainsMarkdownLinkWithoutSavedMarkdown' passed (0.0 seconds)
Test Case 'RefsLinksTests.testLKeyResolvesToLinkPickerWhenMarkdownIsSaved' started at 2026-11-29 14:23:46.144
Test Case 'RefsLinksTests.testLKeyResolvesToLinkPickerWhenMarkdownIsSaved' passed (0.001 seconds)
Test Case 'RefsLinksTests.testLinkOpenWaitsForCatalogAndStopsQueuedCommands' started at 2026-11-29 14:23:46.145
Test Case 'RefsLinksTests.testLinkOpenWaitsForCatalogAndStopsQueuedCommands' passed (0.001 seconds)
Test Case 'RefsLinksTests.testLinkPickerKeysCopyDigitsReturnAllAndEsc' started at 2026-11-29 14:23:46.146
Test Case 'RefsLinksTests.testLinkPickerKeysCopyDigitsReturnAllAndEsc' passed (0.001 seconds)
Test Case 'RefsLinksTests.testLinkPickerOpensWebLinksAndRefusesOtherSchemes' started at 2026-11-29 14:23:46.146
Test Case 'RefsLinksTests.testLinkPickerOpensWebLinksAndRefusesOtherSchemes' passed (0.001 seconds)
Test Case 'RefsLinksTests.testLinkPickerSelectsPageAndKeepsSectionHeaders' started at 2026-11-29 14:23:46.148
Test Case 'RefsLinksTests.testLinkPickerSelectsPageAndKeepsSectionHeaders' passed (0.0 seconds)
Test Case 'RefsLinksTests.testOlderPayloadMissingOptionalFieldsStillDecodes' started at 2026-11-29 14:23:46.148
Test Case 'RefsLinksTests.testOlderPayloadMissingOptionalFieldsStillDecodes' passed (0.0 seconds)
Test Case 'RefsLinksTests.testOptionUCopiesMarkdownLinkFromTheCard' started at 2026-11-29 14:23:46.148
Test Case 'RefsLinksTests.testOptionUCopiesMarkdownLinkFromTheCard' passed (0.0 seconds)
Test Case 'RefsLinksTests.testPathRemainderOmitsUrlLabels' started at 2026-11-29 14:23:46.148
Test Case 'RefsLinksTests.testPathRemainderOmitsUrlLabels' passed (0.0 seconds)
Test Case 'RefsLinksTests.testPreviewLayoutClampsBodyLinesAndPickerRows' started at 2026-11-29 14:23:46.149
Test Case 'RefsLinksTests.testPreviewLayoutClampsBodyLinesAndPickerRows' passed (0.0 seconds)
Test Case 'RefsLinksTests.testPreviewWrapsStyledRunsAndReportsOverflow' started at 2026-11-29 14:23:46.149
Test Case 'RefsLinksTests.testPreviewWrapsStyledRunsAndReportsOverflow' passed (0.0 seconds)
Test Case 'RefsLinksTests.testQueuedLReturnOpensPickerAndCopiesThePreselectedLink' started at 2026-11-29 14:23:46.150
Test Case 'RefsLinksTests.testQueuedLReturnOpensPickerAndCopiesThePreselectedLink' passed (0.0 seconds)
Test Case 'RefsLinksTests.testRowVisibilityAndHiddenReasonsForEachState' started at 2026-11-29 14:23:46.150
Test Case 'RefsLinksTests.testRowVisibilityAndHiddenReasonsForEachState' passed (0.001 seconds)
Test Case 'RefsLinksTests.testWebURLAllowsOnlyHTTPAndHTTPSAndEncodesRfc3986Characters' started at 2026-11-29 14:23:46.151
Test Case 'RefsLinksTests.testWebURLAllowsOnlyHTTPAndHTTPSAndEncodesRfc3986Characters' passed (0.0 seconds)
Test Suite 'RefsLinksTests' passed at 2026-11-29 14:23:46.151
	 Executed 21 tests, with 0 failures (0 unexpected) in 0.01 (0.01) seconds
Test Suite 'RefsListScrollTests' started at 2026-11-29 14:23:46.151
Test Case 'RefsListScrollTests.testContentHeightAndRowSpansMirrorTheView' started at 2026-11-29 14:23:46.151
Test Case 'RefsListScrollTests.testContentHeightAndRowSpansMirrorTheView' passed (0.0 seconds)
Test Case 'RefsListScrollTests.testDuplicateIDResolvesToTheFirstSection' started at 2026-11-29 14:23:46.151
Test Case 'RefsListScrollTests.testDuplicateIDResolvesToTheFirstSection' passed (0.0 seconds)
Test Case 'RefsListScrollTests.testEmptyHeadedSectionStillCountsItsHeader' started at 2026-11-29 14:23:46.151
Test Case 'RefsListScrollTests.testEmptyHeadedSectionStillCountsItsHeader' passed (0.1 seconds)
Test Case 'RefsListScrollTests.testFirstRowAlwaysReturnsTop' started at 2026-11-29 14:23:46.252
Test Case 'RefsListScrollTests.testFirstRowAlwaysReturnsTop' passed (0.0 seconds)
Test Case 'RefsListScrollTests.testHeaderWinsWhenTheViewportFitsNeitherHeaderNorRow' started at 2026-11-29 14:23:46.252
Test Case 'RefsListScrollTests.testHeaderWinsWhenTheViewportFitsNeitherHeaderNorRow' passed (0.0 seconds)
Test Case 'RefsListScrollTests.testInvalidGeometryReturnsNilForNonFirstRows' started at 2026-11-29 14:23:46.252
Test Case 'RefsListScrollTests.testInvalidGeometryReturnsNilForNonFirstRows' passed (0.0 seconds)
Test Case 'RefsListScrollTests.testMetricsMatchTheViewLayout' started at 2026-11-29 14:23:46.252
Test Case 'RefsListScrollTests.testMetricsMatchTheViewLayout' passed (0.0 seconds)
Test Case 'RefsListScrollTests.testRowAboveViewportLandsUnderItsHeader' started at 2026-11-29 14:23:46.252
Test Case 'RefsListScrollTests.testRowAboveViewportLandsUnderItsHeader' passed (0.0 seconds)
Test Case 'RefsListScrollTests.testRowBelowViewportAlignsBottomExceptTheLastRow' started at 2026-11-29 14:23:46.253
Test Case 'RefsListScrollTests.testRowBelowViewportAlignsBottomExceptTheLastRow' passed (0.0 seconds)
Test Case 'RefsListScrollTests.testRowUnderThePinnedHeaderIsRevealed' started at 2026-11-29 14:23:46.253
Test Case 'RefsListScrollTests.testRowUnderThePinnedHeaderIsRevealed' passed (0.0 seconds)
Test Case 'RefsListScrollTests.testSearchListingHasNoHeaderInset' started at 2026-11-29 14:23:46.253
Test Case 'RefsListScrollTests.testSearchListingHasNoHeaderInset' passed (0.0 seconds)
Test Case 'RefsListScrollTests.testSearchRowAboveViewportLandsAtItsExactTop' started at 2026-11-29 14:23:46.253
Test Case 'RefsListScrollTests.testSearchRowAboveViewportLandsAtItsExactTop' passed (0.0 seconds)
Test Case 'RefsListScrollTests.testStaleOffsetIsClampedBeforeTheDecision' started at 2026-11-29 14:23:46.253
Test Case 'RefsListScrollTests.testStaleOffsetIsClampedBeforeTheDecision' passed (0.0 seconds)
Test Suite 'RefsListScrollTests' passed at 2026-11-29 14:23:46.253
	 Executed 13 tests, with 0 failures (0 unexpected) in 0.102 (0.102) seconds
Test Suite 'RefsModelTests' started at 2026-11-29 14:23:46.253
Test Case 'RefsModelTests.testBacktickTitleParsesToCodeSegments' started at 2026-11-29 14:23:46.253
Test Case 'RefsModelTests.testBacktickTitleParsesToCodeSegments' passed (0.006 seconds)
Test Case 'RefsModelTests.testBlockedIsAnOverlayOnTheLane' started at 2026-11-29 14:23:46.260
Test Case 'RefsModelTests.testBlockedIsAnOverlayOnTheLane' passed (0.006 seconds)
Test Case 'RefsModelTests.testCatalogFiltersUnsafeAndMissingPDFs' started at 2026-11-29 14:23:46.265
Test Case 'RefsModelTests.testCatalogFiltersUnsafeAndMissingPDFs' passed (0.0 seconds)
Test Case 'RefsModelTests.testCatalogSortsByID' started at 2026-11-29 14:23:46.266
Test Case 'RefsModelTests.testCatalogSortsByID' passed (0.006 seconds)
Test Case 'RefsModelTests.testGitAddedInPlainListIsApproximate' started at 2026-11-29 14:23:46.271
Test Case 'RefsModelTests.testGitAddedInPlainListIsApproximate' passed (0.1 seconds)
Test Case 'RefsModelTests.testGitAddedMergesOnlyIntoDatelessRows' started at 2026-11-29 14:23:46.372
Test Case 'RefsModelTests.testGitAddedMergesOnlyIntoDatelessRows' passed (0.0 seconds)
Test Case 'RefsModelTests.testGitFinishedIsIgnored' started at 2026-11-29 14:23:46.372
Test Case 'RefsModelTests.testGitFinishedIsIgnored' passed (0.1 seconds)
Test Case 'RefsModelTests.testIsAgentReportFollowsOrigin' started at 2026-11-29 14:23:46.473
Test Case 'RefsModelTests.testIsAgentReportFollowsOrigin' passed (0.0 seconds)
Test Case 'RefsModelTests.testIsV2TaskComparesResidenceAgainstTheNote' started at 2026-11-29 14:23:46.473
Test Case 'RefsModelTests.testIsV2TaskComparesResidenceAgainstTheNote' passed (0.0 seconds)
Test Case 'RefsModelTests.testKindMappingTable' started at 2026-11-29 14:23:46.473
Test Case 'RefsModelTests.testKindMappingTable' passed (0.0 seconds)
Test Case 'RefsModelTests.testKindScopeMapping' started at 2026-11-29 14:23:46.473
Test Case 'RefsModelTests.testKindScopeMapping' passed (0.0 seconds)
Test Case 'RefsModelTests.testNonGitFinishedSurvives' started at 2026-11-29 14:23:46.473
Test Case 'RefsModelTests.testNonGitFinishedSurvives' passed (0.0 seconds)
Test Case 'RefsModelTests.testParentLabelStripsBracketsAndRefSuffix' started at 2026-11-29 14:23:46.473
Test Case 'RefsModelTests.testParentLabelStripsBracketsAndRefSuffix' passed (0.0 seconds)
Test Case 'RefsModelTests.testPathsNeedingGitDates' started at 2026-11-29 14:23:46.474
Test Case 'RefsModelTests.testPathsNeedingGitDates' passed (0.001 seconds)
Test Case 'RefsModelTests.testReadingTaskPathReturnsSafePathsOnly' started at 2026-11-29 14:23:46.474
Test Case 'RefsModelTests.testReadingTaskPathReturnsSafePathsOnly' passed (0.0 seconds)
Test Case 'RefsModelTests.testRefDayParsingComparisonAndValidation' started at 2026-11-29 14:23:46.474
Test Case 'RefsModelTests.testRefDayParsingComparisonAndValidation' passed (0.0 seconds)
Test Case 'RefsModelTests.testScopeContains' started at 2026-11-29 14:23:46.475
Test Case 'RefsModelTests.testScopeContains' passed (0.0 seconds)
Test Case 'RefsModelTests.testStatusMappingTable' started at 2026-11-29 14:23:46.475
Test Case 'RefsModelTests.testStatusMappingTable' passed (0.0 seconds)
Test Case 'RefsModelTests.testTitleDisambiguatorMarksOnlyCollisions' started at 2026-11-29 14:23:46.475
Test Case 'RefsModelTests.testTitleDisambiguatorMarksOnlyCollisions' passed (0.006 seconds)
Test Case 'RefsModelTests.testUnknownStatusFallsBackToReadingState' started at 2026-11-29 14:23:46.481
Test Case 'RefsModelTests.testUnknownStatusFallsBackToReadingState' passed (0.0 seconds)
Test Case 'RefsModelTests.testV2ItemsCarryTheirLocatedTask' started at 2026-11-29 14:23:46.481
Test Case 'RefsModelTests.testV2ItemsCarryTheirLocatedTask' passed (0.001 seconds)
Test Case 'RefsModelTests.testV2ParentKeepsTheRealRoute' started at 2026-11-29 14:23:46.482
Test Case 'RefsModelTests.testV2ParentKeepsTheRealRoute' passed (0.001 seconds)
Test Suite 'RefsModelTests' passed at 2026-11-29 14:23:46.483
	 Executed 22 tests, with 0 failures (0 unexpected) in 0.229 (0.229) seconds
Test Suite 'RefsNewTests' started at 2026-11-29 14:23:46.483
Test Case 'RefsNewTests.testArrivedReadyWithinTheWindowIsNew' started at 2026-11-29 14:23:46.483
Test Case 'RefsNewTests.testArrivedReadyWithinTheWindowIsNew' passed (0.001 seconds)
Test Case 'RefsNewTests.testDuplicateMarkPathsKeepTheLatestInstant' started at 2026-11-29 14:23:46.484
Test Case 'RefsNewTests.testDuplicateMarkPathsKeepTheLatestInstant' passed (0.0 seconds)
Test Case 'RefsNewTests.testFourDaysOutAndOpenedOrAnnotatedRowsAreNotArrived' started at 2026-11-29 14:23:46.484
Test Case 'RefsNewTests.testFourDaysOutAndOpenedOrAnnotatedRowsAreNotArrived' passed (0.0 seconds)
Test Case 'RefsNewTests.testNewSincePrefersMarkThenAddedAtThenStartOfDay' started at 2026-11-29 14:23:46.484
Test Case 'RefsNewTests.testNewSincePrefersMarkThenAddedAtThenStartOfDay' passed (0.0 seconds)
Test Case 'RefsNewTests.testOpenAfterANewMarkClearsNewness' started at 2026-11-29 14:23:46.484
Test Case 'RefsNewTests.testOpenAfterANewMarkClearsNewness' passed (0.0 seconds)
Test Case 'RefsNewTests.testSeenMarkHidesArrivalAndNewMarkLiftsAnOldRow' started at 2026-11-29 14:23:46.484
Test Case 'RefsNewTests.testSeenMarkHidesArrivalAndNewMarkLiftsAnOldRow' passed (0.0 seconds)
Test Case 'RefsNewTests.testToggleStoresTheSmallestMark' started at 2026-11-29 14:23:46.485
Test Case 'RefsNewTests.testToggleStoresTheSmallestMark' passed (0.0 seconds)
Test Case 'RefsNewTests.testWhyHereNamesArrivalMarkAndSeenInPlace' started at 2026-11-29 14:23:46.485
Test Case 'RefsNewTests.testWhyHereNamesArrivalMarkAndSeenInPlace' passed (0.001 seconds)
Test Suite 'RefsNewTests' passed at 2026-11-29 14:23:46.485
	 Executed 8 tests, with 0 failures (0 unexpected) in 0.003 (0.003) seconds
Test Suite 'RefsNewestTests' started at 2026-11-29 14:23:46.486
Test Case 'RefsNewestTests.testAddedAtDecodesPresentAbsentAndNull' started at 2026-11-29 14:23:46.486
Test Case 'RefsNewestTests.testAddedAtDecodesPresentAbsentAndNull' passed (0.0 seconds)
Test Case 'RefsNewestTests.testAddedAtParsesOnceIntoAnInstant' started at 2026-11-29 14:23:46.486
Test Case 'RefsNewestTests.testAddedAtParsesOnceIntoAnInstant' passed (0.001 seconds)
Test Case 'RefsNewestTests.testAddedAtRoundTripsThroughTheRecordEncoder' started at 2026-11-29 14:23:46.487
Test Case 'RefsNewestTests.testAddedAtRoundTripsThroughTheRecordEncoder' passed (0.0 seconds)
Test Case 'RefsNewestTests.testAnOlderBobDecodesEveryGoldenRowWithoutAddedAt' started at 2026-11-29 14:23:46.487
Test Case 'RefsNewestTests.testAnOlderBobDecodesEveryGoldenRowWithoutAddedAt' passed (0.007 seconds)
Test Case 'RefsNewestTests.testCaptionKeepsAuthorAndPagesAroundTheDatePhrase' started at 2026-11-29 14:23:46.495
Test Case 'RefsNewestTests.testCaptionKeepsAuthorAndPagesAroundTheDatePhrase' passed (0.005 seconds)
Test Case 'RefsNewestTests.testCatalogKeepsAddedAtThroughTheDisambiguatorRebuild' started at 2026-11-29 14:23:46.499
Test Case 'RefsNewestTests.testCatalogKeepsAddedAtThroughTheDisambiguatorRebuild' passed (0.002 seconds)
Test Case 'RefsNewestTests.testCurrentBobGitFixtureCompletesPlainFixtureDatesAndInstants' started at 2026-11-29 14:23:46.501
Test Case 'RefsNewestTests.testCurrentBobGitFixtureCompletesPlainFixtureDatesAndInstants' passed (0.001 seconds)
Test Case 'RefsNewestTests.testDayGroupCaptionsShowTheTime' started at 2026-11-29 14:23:46.502
Test Case 'RefsNewestTests.testDayGroupCaptionsShowTheTime' passed (0.001 seconds)
Test Case 'RefsNewestTests.testEmptyLibraryHasNoGroups' started at 2026-11-29 14:23:46.503
Test Case 'RefsNewestTests.testEmptyLibraryHasNoGroups' passed (0.0 seconds)
Test Case 'RefsNewestTests.testEveningStaysOnTheLocalDay' started at 2026-11-29 14:23:46.503
Test Case 'RefsNewestTests.testEveningStaysOnTheLocalDay' passed (0.001 seconds)
Test Case 'RefsNewestTests.testGitDatedCaptionsKeepTheApproximateMark' started at 2026-11-29 14:23:46.504
Test Case 'RefsNewestTests.testGitDatedCaptionsKeepTheApproximateMark' passed (0.001 seconds)
Test Case 'RefsNewestTests.testGitRowsTakeTheirInstantFromTheSnapshot' started at 2026-11-29 14:23:46.504
Test Case 'RefsNewestTests.testGitRowsTakeTheirInstantFromTheSnapshot' passed (0.001 seconds)
Test Case 'RefsNewestTests.testGroupsAroundToday' started at 2026-11-29 14:23:46.505
Test Case 'RefsNewestTests.testGroupsAroundToday' passed (0.001 seconds)
Test Case 'RefsNewestTests.testInputOrderDoesNotChangeTheListing' started at 2026-11-29 14:23:46.506
Test Case 'RefsNewestTests.testInputOrderDoesNotChangeTheListing' passed (0.003 seconds)
Test Case 'RefsNewestTests.testMalformedAddedAtBecomesNilWithoutFailingDecoding' started at 2026-11-29 14:23:46.509
Test Case 'RefsNewestTests.testMalformedAddedAtBecomesNilWithoutFailingDecoding' passed (0.201 seconds)
Test Case 'RefsNewestTests.testMergingGitDatesFillsOnlyStillDatelessPaths' started at 2026-11-29 14:23:46.710
Test Case 'RefsNewestTests.testMergingGitDatesFillsOnlyStillDatelessPaths' passed (0.0 seconds)
Test Case 'RefsNewestTests.testMergingGitDatesFromAnOlderBobKeepsTheDateOnly' started at 2026-11-29 14:23:46.711
Test Case 'RefsNewestTests.testMergingGitDatesFromAnOlderBobKeepsTheDateOnly' passed (0.0 seconds)
Test Case 'RefsNewestTests.testMonthBoundaryInsideTheWeekdayWindow' started at 2026-11-29 14:23:46.711
Test Case 'RefsNewestTests.testMonthBoundaryInsideTheWeekdayWindow' passed (0.001 seconds)
Test Case 'RefsNewestTests.testMonthGroupCaptionsShowTheMonthAndDay' started at 2026-11-29 14:23:46.711
Test Case 'RefsNewestTests.testMonthGroupCaptionsShowTheMonthAndDay' passed (0.101 seconds)
Test Case 'RefsNewestTests.testNewestBrowseMembershipEqualsRankedBrowseMembership' started at 2026-11-29 14:23:46.812
Test Case 'RefsNewestTests.testNewestBrowseMembershipEqualsRankedBrowseMembership' passed (0.005 seconds)
Test Case 'RefsNewestTests.testNewestSearchCaptionAppendsTheMatchedPart' started at 2026-11-29 14:23:46.816
Test Case 'RefsNewestTests.testNewestSearchCaptionAppendsTheMatchedPart' passed (0.138 seconds)
Test Case 'RefsNewestTests.testNewestSearchMembershipEqualsRankedSearchMembership' started at 2026-11-29 14:23:46.954
Test Case 'RefsNewestTests.testNewestSearchMembershipEqualsRankedSearchMembership' passed (0.048 seconds)
Test Case 'RefsNewestTests.testNewestSearchOrdersMatchesByDateNotRelevance' started at 2026-11-29 14:23:47.002
Test Case 'RefsNewestTests.testNewestSearchOrdersMatchesByDateNotRelevance' passed (0.007 seconds)
Test Case 'RefsNewestTests.testNewestSearchRetainsHighlights' started at 2026-11-29 14:23:47.009
Test Case 'RefsNewestTests.testNewestSearchRetainsHighlights' passed (0.011 seconds)
Test Case 'RefsNewestTests.testNewestSearchWhyHereIsTheMatchReason' started at 2026-11-29 14:23:47.020
Test Case 'RefsNewestTests.testNewestSearchWhyHereIsTheMatchReason' passed (0.106 seconds)
Test Case 'RefsNewestTests.testNewestSearchWithNoMatchesHasNoGroups' started at 2026-11-29 14:23:47.126
Test Case 'RefsNewestTests.testNewestSearchWithNoMatchesHasNoGroups' passed (0.007 seconds)
Test Case 'RefsNewestTests.testPathsNeedingGitDatesRefillsRowsWithoutAnInstant' started at 2026-11-29 14:23:47.134
Test Case 'RefsNewestTests.testPathsNeedingGitDatesRefillsRowsWithoutAnInstant' passed (0.0 seconds)
Test Case 'RefsNewestTests.testRankedCaptionsAreUnchangedWithoutAMatch' started at 2026-11-29 14:23:47.134
Test Case 'RefsNewestTests.testRankedCaptionsAreUnchangedWithoutAMatch' passed (0.0 seconds)
Test Case 'RefsNewestTests.testRefreshingContentKeepsTheOrder' started at 2026-11-29 14:23:47.134
Test Case 'RefsNewestTests.testRefreshingContentKeepsTheOrder' passed (0.0 seconds)
Test Case 'RefsNewestTests.testScopeFiltersAndTotalsFollowTheScope' started at 2026-11-29 14:23:47.134
Test Case 'RefsNewestTests.testScopeFiltersAndTotalsFollowTheScope' passed (0.0 seconds)
Test Case 'RefsNewestTests.testSectionJumpsStayNoOpsInRankedSearch' started at 2026-11-29 14:23:47.135
Test Case 'RefsNewestTests.testSectionJumpsStayNoOpsInRankedSearch' passed (0.008 seconds)
Test Case 'RefsNewestTests.testSectionJumpsWorkInNewestBrowse' started at 2026-11-29 14:23:47.143
Test Case 'RefsNewestTests.testSectionJumpsWorkInNewestBrowse' passed (0.107 seconds)
Test Case 'RefsNewestTests.testSectionJumpsWorkInNewestSearch' started at 2026-11-29 14:23:47.250
Test Case 'RefsNewestTests.testSectionJumpsWorkInNewestSearch' passed (0.005 seconds)
Test Case 'RefsNewestTests.testShortTimeUsesThePanelTimeZoneAndPlainSpaces' started at 2026-11-29 14:23:47.254
Test Case 'RefsNewestTests.testShortTimeUsesThePanelTimeZoneAndPlainSpaces' passed (0.001 seconds)
Test Case 'RefsNewestTests.testSnapshotInstantIsIgnoredWhenTheRecordIsAlreadyDated' started at 2026-11-29 14:23:47.255
Test Case 'RefsNewestTests.testSnapshotInstantIsIgnoredWhenTheRecordIsAlreadyDated' passed (0.0 seconds)
Test Case 'RefsNewestTests.testSnapshotRoundTripsWithAndWithoutGitAddedAt' started at 2026-11-29 14:23:47.255
Test Case 'RefsNewestTests.testSnapshotRoundTripsWithAndWithoutGitAddedAt' passed (0.001 seconds)
Test Case 'RefsNewestTests.testSortKeys' started at 2026-11-29 14:23:47.256
Test Case 'RefsNewestTests.testSortKeys' passed (0.001 seconds)
Test Case 'RefsNewestTests.testUndatedCaptionHasNoDatePhrase' started at 2026-11-29 14:23:47.257
Test Case 'RefsNewestTests.testUndatedCaptionHasNoDatePhrase' passed (0.0 seconds)
Test Case 'RefsNewestTests.testWeekdayGroupAcrossNewYearCarriesTheYear' started at 2026-11-29 14:23:47.257
Test Case 'RefsNewestTests.testWeekdayGroupAcrossNewYearCarriesTheYear' passed (0.0 seconds)
Test Case 'RefsNewestTests.testWhyHereForNewestRows' started at 2026-11-29 14:23:47.258
Test Case 'RefsNewestTests.testWhyHereForNewestRows' passed (0.001 seconds)
Test Suite 'RefsNewestTests' passed at 2026-11-29 14:23:47.259
	 Executed 40 tests, with 0 failures (0 unexpected) in 0.773 (0.773) seconds
Test Suite 'RefsPDFUpdatesTests' started at 2026-11-29 14:23:47.259
Test Case 'RefsPDFUpdatesTests.testBusyHoldCopyAndPerPDFDedupeKey' started at 2026-11-29 14:23:47.259
Test Case 'RefsPDFUpdatesTests.testBusyHoldCopyAndPerPDFDedupeKey' passed (0.0 seconds)
Test Case 'RefsPDFUpdatesTests.testClassifierSeparatesOpenQuietAndHoldReasons' started at 2026-11-29 14:23:47.259
Test Case 'RefsPDFUpdatesTests.testClassifierSeparatesOpenQuietAndHoldReasons' passed (0.001 seconds)
Test Case 'RefsPDFUpdatesTests.testDirtyHoldsHaveRetryFooterWithoutBusyWarningOrNotification' started at 2026-11-29 14:23:47.260
Test Case 'RefsPDFUpdatesTests.testDirtyHoldsHaveRetryFooterWithoutBusyWarningOrNotification' passed (0.0 seconds)
Test Case 'RefsPDFUpdatesTests.testGroupedRefreshTitlesShowThreeAndRemainder' started at 2026-11-29 14:23:47.260
Test Case 'RefsPDFUpdatesTests.testGroupedRefreshTitlesShowThreeAndRemainder' passed (0.0 seconds)
Test Case 'RefsPDFUpdatesTests.testNeedsOpenTabCheckOnlyForCoordinatedWritesWithoutSavedFirst' started at 2026-11-29 14:23:47.260
Test Case 'RefsPDFUpdatesTests.testNeedsOpenTabCheckOnlyForCoordinatedWritesWithoutSavedFirst' passed (0.0 seconds)
Test Case 'RefsPDFUpdatesTests.testNewScanFieldsDecodeLossilyAndOlderBobDefaultsEmpty' started at 2026-11-29 14:23:47.260
Test Case 'RefsPDFUpdatesTests.testNewScanFieldsDecodeLossilyAndOlderBobDefaultsEmpty' passed (0.0 seconds)
Test Case 'RefsPDFUpdatesTests.testQuietRefreshAndNonBusyHoldsDoNotNotify' started at 2026-11-29 14:23:47.260
Test Case 'RefsPDFUpdatesTests.testQuietRefreshAndNonBusyHoldsDoNotNotify' passed (0.0 seconds)
Test Case 'RefsPDFUpdatesTests.testSeveralRefreshesGroupTitlesAndFooterClauses' started at 2026-11-29 14:23:47.261
Test Case 'RefsPDFUpdatesTests.testSeveralRefreshesGroupTitlesAndFooterClauses' passed (0.0 seconds)
Test Case 'RefsPDFUpdatesTests.testSingleRefreshCopyUsesRefsStateVocabularyAndSavedFirstClause' started at 2026-11-29 14:23:47.261
Test Case 'RefsPDFUpdatesTests.testSingleRefreshCopyUsesRefsStateVocabularyAndSavedFirstClause' passed (0.0 seconds)
Test Case 'RefsPDFUpdatesTests.testSingleRefreshWithoutStatusChangeUsesPageNoteCopy' started at 2026-11-29 14:23:47.261
Test Case 'RefsPDFUpdatesTests.testSingleRefreshWithoutStatusChangeUsesPageNoteCopy' passed (0.0 seconds)
Test Case 'RefsPDFUpdatesTests.testStatusCopyUsesEveryRefsStateLabel' started at 2026-11-29 14:23:47.261
Test Case 'RefsPDFUpdatesTests.testStatusCopyUsesEveryRefsStateLabel' passed (0.0 seconds)
Test Case 'RefsPDFUpdatesTests.testSurfaceHidesNotificationsWhenVisibleOrDisabledAndDedupesBusyHolds' started at 2026-11-29 14:23:47.261
Test Case 'RefsPDFUpdatesTests.testSurfaceHidesNotificationsWhenVisibleOrDisabledAndDedupesBusyHolds' passed (0.0 seconds)
Test Case 'RefsPDFUpdatesTests.testTabFileNamesIncludeBasenames' started at 2026-11-29 14:23:47.261
Test Case 'RefsPDFUpdatesTests.testTabFileNamesIncludeBasenames' passed (0.0 seconds)
Test Suite 'RefsPDFUpdatesTests' passed at 2026-11-29 14:23:47.262
	 Executed 13 tests, with 0 failures (0 unexpected) in 0.003 (0.003) seconds
Test Suite 'RefsPanelGeometryTests' started at 2026-11-29 14:23:47.262
Test Case 'RefsPanelGeometryTests.testMacBookPanelFrameAndWideInspectorGeometry' started at 2026-11-29 14:23:47.262
Test Case 'RefsPanelGeometryTests.testMacBookPanelFrameAndWideInspectorGeometry' passed (0.0 seconds)
Test Case 'RefsPanelGeometryTests.testPanelCapsLargeDisplaysAndCentersReadableInspector' started at 2026-11-29 14:23:47.262
Test Case 'RefsPanelGeometryTests.testPanelCapsLargeDisplaysAndCentersReadableInspector' passed (0.0 seconds)
Test Case 'RefsPanelGeometryTests.testTinyVisibleFrameNeverProducesNegativeSizes' started at 2026-11-29 14:23:47.262
Test Case 'RefsPanelGeometryTests.testTinyVisibleFrameNeverProducesNegativeSizes' passed (0.0 seconds)
Test Case 'RefsPanelGeometryTests.testWidthThresholdsKeepCompactAndWideLayoutsPredictable' started at 2026-11-29 14:23:47.262
Test Case 'RefsPanelGeometryTests.testWidthThresholdsKeepCompactAndWideLayoutsPredictable' passed (0.0 seconds)
Test Suite 'RefsPanelGeometryTests' passed at 2026-11-29 14:23:47.262
	 Executed 4 tests, with 0 failures (0 unexpected) in 0.0 (0.0) seconds
Test Suite 'RefsPickerScopeTests' started at 2026-11-29 14:23:47.262
Test Case 'RefsPickerScopeTests.testCountCaptionsUseSingularAndPluralNouns' started at 2026-11-29 14:23:47.262
Test Case 'RefsPickerScopeTests.testCountCaptionsUseSingularAndPluralNouns' passed (0.0 seconds)
Test Case 'RefsPickerScopeTests.testDigitHintsAndMissesUseVisiblePositions' started at 2026-11-29 14:23:47.262
Test Case 'RefsPickerScopeTests.testDigitHintsAndMissesUseVisiblePositions' passed (0.0 seconds)
Test Case 'RefsPickerScopeTests.testOrdinalAndScopeLabelsCoverWindowedAllShownAndSingleLists' started at 2026-11-29 14:23:47.262
Test Case 'RefsPickerScopeTests.testOrdinalAndScopeLabelsCoverWindowedAllShownAndSingleLists' passed (0.0 seconds)
Test Case 'RefsPickerScopeTests.testRailGeometryHonorsMinimumThumbMergesTicksAndHidesWhenUnwindowed' started at 2026-11-29 14:23:47.262
Test Case 'RefsPickerScopeTests.testRailGeometryHonorsMinimumThumbMergesTicksAndHidesWhenUnwindowed' passed (0.0 seconds)
Test Case 'RefsPickerScopeTests.testRailGeometryTracksVisibleEntriesAndSelection' started at 2026-11-29 14:23:47.262
Test Case 'RefsPickerScopeTests.testRailGeometryTracksVisibleEntriesAndSelection' passed (0.0 seconds)
Test Suite 'RefsPickerScopeTests' passed at 2026-11-29 14:23:47.263
	 Executed 5 tests, with 0 failures (0 unexpected) in 0.001 (0.001) seconds
Test Suite 'RefsQuoteUnderlineTests' started at 2026-11-29 14:23:47.263
Test Case 'RefsQuoteUnderlineTests.testBarMinimumThicknessIncreaseContrastSnappingAndZeroWidth' started at 2026-11-29 14:23:47.263
Test Case 'RefsQuoteUnderlineTests.testBarMinimumThicknessIncreaseContrastSnappingAndZeroWidth' passed (0.0 seconds)
Test Case 'RefsQuoteUnderlineTests.testBarsTrimEndGapsAndMergeFallbackSplits' started at 2026-11-29 14:23:47.263
Test Case 'RefsQuoteUnderlineTests.testBarsTrimEndGapsAndMergeFallbackSplits' passed (0.0 seconds)
Test Case 'RefsQuoteUnderlineTests.testJoinBackInvariantOnMixedQuotes' started at 2026-11-29 14:23:47.263
Test Case 'RefsQuoteUnderlineTests.testJoinBackInvariantOnMixedQuotes' passed (0.0 seconds)
Test Case 'RefsQuoteUnderlineTests.testPhrasesAndWhollyUnderlined' started at 2026-11-29 14:23:47.263
Test Case 'RefsQuoteUnderlineTests.testPhrasesAndWhollyUnderlined' passed (0.0 seconds)
Test Case 'RefsQuoteUnderlineTests.testPiecesLeaveUnpairedMarkersLiteral' started at 2026-11-29 14:23:47.264
Test Case 'RefsQuoteUnderlineTests.testPiecesLeaveUnpairedMarkersLiteral' passed (0.0 seconds)
Test Case 'RefsQuoteUnderlineTests.testPiecesMarkMultiWordGaps' started at 2026-11-29 14:23:47.264
Test Case 'RefsQuoteUnderlineTests.testPiecesMarkMultiWordGaps' passed (0.0 seconds)
Test Case 'RefsQuoteUnderlineTests.testPiecesOfAMidQuoteRun' started at 2026-11-29 14:23:47.264
Test Case 'RefsQuoteUnderlineTests.testPiecesOfAMidQuoteRun' passed (0.0 seconds)
Test Case 'RefsQuoteUnderlineTests.testPiecesOfAPlainQuoteStayPlain' started at 2026-11-29 14:23:47.264
Test Case 'RefsQuoteUnderlineTests.testPiecesOfAPlainQuoteStayPlain' passed (0.0 seconds)
Test Case 'RefsQuoteUnderlineTests.testPiecesOfAWholeQuoteRun' started at 2026-11-29 14:23:47.264
Test Case 'RefsQuoteUnderlineTests.testPiecesOfAWholeQuoteRun' passed (0.0 seconds)
Test Case 'RefsQuoteUnderlineTests.testPiecesOfAdjacentRunsKeepThePlainGap' started at 2026-11-29 14:23:47.264
Test Case 'RefsQuoteUnderlineTests.testPiecesOfAdjacentRunsKeepThePlainGap' passed (0.0 seconds)
Test Case 'RefsQuoteUnderlineTests.testPiecesStripLeadingAndTrailingSpacesOfAStrongRun' started at 2026-11-29 14:23:47.264
Test Case 'RefsQuoteUnderlineTests.testPiecesStripLeadingAndTrailingSpacesOfAStrongRun' passed (0.0 seconds)
Test Case 'RefsQuoteUnderlineTests.testPiecesTreatANewlineInsideARunAsPlain' started at 2026-11-29 14:23:47.264
Test Case 'RefsQuoteUnderlineTests.testPiecesTreatANewlineInsideARunAsPlain' passed (0.0 seconds)
Test Suite 'RefsQuoteUnderlineTests' passed at 2026-11-29 14:23:47.265
	 Executed 12 tests, with 0 failures (0 unexpected) in 0.002 (0.002) seconds
Test Suite 'RefsRankingTests' started at 2026-11-29 14:23:47.265
Test Case 'RefsRankingTests.testANDSemantics' started at 2026-11-29 14:23:47.265
Test Case 'RefsRankingTests.testANDSemantics' passed (0.001 seconds)
Test Case 'RefsRankingTests.testBlogPostKeepsBothWords' started at 2026-11-29 14:23:47.265
Test Case 'RefsRankingTests.testBlogPostKeepsBothWords' passed (0.001 seconds)
Test Case 'RefsRankingTests.testBrowseCapsAndFallThrough' started at 2026-11-29 14:23:47.266
Test Case 'RefsRankingTests.testBrowseCapsAndFallThrough' passed (0.004 seconds)
Test Case 'RefsRankingTests.testBrowseScopeFilter' started at 2026-11-29 14:23:47.270
Test Case 'RefsRankingTests.testBrowseScopeFilter' passed (0.003 seconds)
Test Case 'RefsRankingTests.testBrowseSectionsMembershipAndOrder' started at 2026-11-29 14:23:47.273
Test Case 'RefsRankingTests.testBrowseSectionsMembershipAndOrder' passed (0.004 seconds)
Test Case 'RefsRankingTests.testCaptions' started at 2026-11-29 14:23:47.277
Test Case 'RefsRankingTests.testCaptions' passed (0.0 seconds)
Test Case 'RefsRankingTests.testDeterministicTies' started at 2026-11-29 14:23:47.277
Test Case 'RefsRankingTests.testDeterministicTies' passed (0.001 seconds)
Test Case 'RefsRankingTests.testFourDayArrivalIsNotNew' started at 2026-11-29 14:23:47.277
Test Case 'RefsRankingTests.testFourDayArrivalIsNotNew' passed (0.0 seconds)
Test Case 'RefsRankingTests.testFreshListingDropsUnavailable' started at 2026-11-29 14:23:47.278
Test Case 'RefsRankingTests.testFreshListingDropsUnavailable' passed (0.004 seconds)
Test Case 'RefsRankingTests.testGoldenGitRowCarriesApproximateCaption' started at 2026-11-29 14:23:47.282
Test Case 'RefsRankingTests.testGoldenGitRowCarriesApproximateCaption' passed (0.003 seconds)
Test Case 'RefsRankingTests.testHarnessSeparatesKindsAndSinksDropped' started at 2026-11-29 14:23:47.285
Test Case 'RefsRankingTests.testHarnessSeparatesKindsAndSinksDropped' passed (0.0 seconds)
Test Case 'RefsRankingTests.testHighlightRanges' started at 2026-11-29 14:23:47.285
Test Case 'RefsRankingTests.testHighlightRanges' passed (0.001 seconds)
Test Case 'RefsRankingTests.testIdentityIsExact' started at 2026-11-29 14:23:47.286
Test Case 'RefsRankingTests.testIdentityIsExact' passed (0.001 seconds)
Test Case 'RefsRankingTests.testJustScannedCaptionAndWhyHere' started at 2026-11-29 14:23:47.287
Test Case 'RefsRankingTests.testJustScannedCaptionAndWhyHere' passed (0.0 seconds)
Test Case 'RefsRankingTests.testJustScannedComesFirstInMarkOrder' started at 2026-11-29 14:23:47.287
Test Case 'RefsRankingTests.testJustScannedComesFirstInMarkOrder' passed (0.0 seconds)
Test Case 'RefsRankingTests.testJustScannedScopeFilter' started at 2026-11-29 14:23:47.287
Test Case 'RefsRankingTests.testJustScannedScopeFilter' passed (0.0 seconds)
Test Case 'RefsRankingTests.testJustScannedSkipsMissingIDs' started at 2026-11-29 14:23:47.287
Test Case 'RefsRankingTests.testJustScannedSkipsMissingIDs' passed (0.0 seconds)
Test Case 'RefsRankingTests.testJustScannedTakesTodayRowOnce' started at 2026-11-29 14:23:47.287
Test Case 'RefsRankingTests.testJustScannedTakesTodayRowOnce' passed (0.0 seconds)
Test Case 'RefsRankingTests.testJustScannedWindowEdge' started at 2026-11-29 14:23:47.287
Test Case 'RefsRankingTests.testJustScannedWindowEdge' passed (0.0 seconds)
Test Case 'RefsRankingTests.testListingIndexedLookupsMatchLinearSearchesAcrossShapes' started at 2026-11-29 14:23:47.288
Test Case 'RefsRankingTests.testListingIndexedLookupsMatchLinearSearchesAcrossShapes' passed (0.0 seconds)
Test Case 'RefsRankingTests.testLiuReachesT3ThroughAuthor' started at 2026-11-29 14:23:47.288
Test Case 'RefsRankingTests.testLiuReachesT3ThroughAuthor' passed (0.1 seconds)
Test Case 'RefsRankingTests.testLocalDaysKeepNewAcrossMidnightUTC' started at 2026-11-29 14:23:47.388
Test Case 'RefsRankingTests.testLocalDaysKeepNewAcrossMidnightUTC' passed (0.0 seconds)
Test Case 'RefsRankingTests.testMarkedNewLiftsAnOldReadyRowAndSeenHidesArrival' started at 2026-11-29 14:23:47.389
Test Case 'RefsRankingTests.testMarkedNewLiftsAnOldReadyRowAndSeenHidesArrival' passed (0.0 seconds)
Test Case 'RefsRankingTests.testMeetingKindWordsScopeAndCaption' started at 2026-11-29 14:23:47.389
Test Case 'RefsRankingTests.testMeetingKindWordsScopeAndCaption' passed (0.001 seconds)
Test Case 'RefsRankingTests.testNilOrEmptyMarkAddsNoSection' started at 2026-11-29 14:23:47.390
Test Case 'RefsRankingTests.testNilOrEmptyMarkAddsNoSection' passed (0.007 seconds)
Test Case 'RefsRankingTests.testOmnimetaIsFuzzyOnly' started at 2026-11-29 14:23:47.397
Test Case 'RefsRankingTests.testOmnimetaIsFuzzyOnly' passed (0.001 seconds)
Test Case 'RefsRankingTests.testPerformanceGuard' started at 2026-11-29 14:23:47.397
Test Case 'RefsRankingTests.testPerformanceGuard' passed (1.056 seconds)
Test Case 'RefsRankingTests.testPodcastKindWordsMatchPodcastAndEpisode' started at 2026-11-29 14:23:48.454
Test Case 'RefsRankingTests.testPodcastKindWordsMatchPodcastAndEpisode' passed (0.017 seconds)
Test Case 'RefsRankingTests.testPreparedCacheUsesCurrentStateAndAddedDate' started at 2026-11-29 14:23:48.470
Test Case 'RefsRankingTests.testPreparedCacheUsesCurrentStateAndAddedDate' passed (0.0 seconds)
Test Case 'RefsRankingTests.testPreparedItemsAreCachedPerSnapshot' started at 2026-11-29 14:23:48.471
Test Case 'RefsRankingTests.testPreparedItemsAreCachedPerSnapshot' passed (0.009 seconds)
Test Case 'RefsRankingTests.testRefreshingContentKeepsListingLookupsInSync' started at 2026-11-29 14:23:48.479
Test Case 'RefsRankingTests.testRefreshingContentKeepsListingLookupsInSync' passed (0.0 seconds)
Test Case 'RefsRankingTests.testRefreshingContentKeepsOrderAndReportsUnavailable' started at 2026-11-29 14:23:48.480
Test Case 'RefsRankingTests.testRefreshingContentKeepsOrderAndReportsUnavailable' passed (0.004 seconds)
Test Case 'RefsRankingTests.testSearchCaptionsExposeMatchRanges' started at 2026-11-29 14:23:48.483
Test Case 'RefsRankingTests.testSearchCaptionsExposeMatchRanges' passed (0.0 seconds)
Test Case 'RefsRankingTests.testSearchCaptionsShowStemOrSecondary' started at 2026-11-29 14:23:48.484
Test Case 'RefsRankingTests.testSearchCaptionsShowStemOrSecondary' passed (0.0 seconds)
Test Case 'RefsRankingTests.testSearchModeIgnoresTheScanMark' started at 2026-11-29 14:23:48.484
Test Case 'RefsRankingTests.testSearchModeIgnoresTheScanMark' passed (0.0 seconds)
Test Case 'RefsRankingTests.testSelectionPolicy' started at 2026-11-29 14:23:48.485
Test Case 'RefsRankingTests.testSelectionPolicy' passed (0.009 seconds)
Test Case 'RefsRankingTests.testShortQueryPolicy' started at 2026-11-29 14:23:48.493
Test Case 'RefsRankingTests.testShortQueryPolicy' passed (0.001 seconds)
Test Case 'RefsRankingTests.testTiersNeverCross' started at 2026-11-29 14:23:48.494
Test Case 'RefsRankingTests.testTiersNeverCross' passed (0.0 seconds)
Test Case 'RefsRankingTests.testTodayBeatsTitlePrefix' started at 2026-11-29 14:23:48.494
Test Case 'RefsRankingTests.testTodayBeatsTitlePrefix' passed (0.0 seconds)
Test Case 'RefsRankingTests.testTodayLinkedNewRowStaysInNew' started at 2026-11-29 14:23:48.495
Test Case 'RefsRankingTests.testTodayLinkedNewRowStaysInNew' passed (0.0 seconds)
Test Case 'RefsRankingTests.testTodaySectionAndNewestDateGroupHaveDistinctHeaders' started at 2026-11-29 14:23:48.495
Test Case 'RefsRankingTests.testTodaySectionAndNewestDateGroupHaveDistinctHeaders' passed (0.0 seconds)
Test Case 'RefsRankingTests.testWeekdayRangeEndsAtSixDays' started at 2026-11-29 14:23:48.495
Test Case 'RefsRankingTests.testWeekdayRangeEndsAtSixDays' passed (0.0 seconds)
Test Case 'RefsRankingTests.testWhyHereBrowseForms' started at 2026-11-29 14:23:48.495
Test Case 'RefsRankingTests.testWhyHereBrowseForms' passed (0.0 seconds)
Test Case 'RefsRankingTests.testWhyHereSearchForms' started at 2026-11-29 14:23:48.496
Test Case 'RefsRankingTests.testWhyHereSearchForms' passed (0.001 seconds)
Test Suite 'RefsRankingTests' passed at 2026-11-29 14:23:48.497
	 Executed 44 tests, with 0 failures (0 unexpected) in 1.232 (1.232) seconds
Test Suite 'RefsRenameTests' started at 2026-11-29 14:23:48.497
Test Case 'RefsRenameTests.testCardFreezesSelectionAndEditsOnlyWhenNotRunning' started at 2026-11-29 14:23:48.497
Test Case 'RefsRenameTests.testCardFreezesSelectionAndEditsOnlyWhenNotRunning' passed (0.0 seconds)
Test Case 'RefsRenameTests.testErrorEnvelopeDecodesTypedFailure' started at 2026-11-29 14:23:48.497
Test Case 'RefsRenameTests.testErrorEnvelopeDecodesTypedFailure' passed (0.0 seconds)
Test Case 'RefsRenameTests.testKeyMapSubmitsCancelsAndLeavesOrdinaryEditingToField' started at 2026-11-29 14:23:48.497
Test Case 'RefsRenameTests.testKeyMapSubmitsCancelsAndLeavesOrdinaryEditingToField' passed (0.0 seconds)
Test Case 'RefsRenameTests.testMissingOptionalFieldsAndUnknownFieldsDecode' started at 2026-11-29 14:23:48.497
Test Case 'RefsRenameTests.testMissingOptionalFieldsAndUnknownFieldsDecode' passed (0.0 seconds)
Test Case 'RefsRenameTests.testPresentationStringsAndLinkPluralization' started at 2026-11-29 14:23:48.498
Test Case 'RefsRenameTests.testPresentationStringsAndLinkPluralization' passed (0.1 seconds)
Test Case 'RefsRenameTests.testProblemMappingCoversTimeoutAndTransport' started at 2026-11-29 14:23:48.598
Test Case 'RefsRenameTests.testProblemMappingCoversTimeoutAndTransport' passed (0.001 seconds)
Test Case 'RefsRenameTests.testSuccessEnvelopeDecodesRenameReportAndIgnoresNewFields' started at 2026-11-29 14:23:48.598
Test Case 'RefsRenameTests.testSuccessEnvelopeDecodesRenameReportAndIgnoresNewFields' passed (0.0 seconds)
Test Case 'RefsRenameTests.testUnchangedAndAlreadyRenamedOutcomesDecode' started at 2026-11-29 14:23:48.599
Test Case 'RefsRenameTests.testUnchangedAndAlreadyRenamedOutcomesDecode' passed (0.0 seconds)
Test Suite 'RefsRenameTests' passed at 2026-11-29 14:23:48.599
	 Executed 8 tests, with 0 failures (0 unexpected) in 0.102 (0.102) seconds
Test Suite 'RefsScanReceiptTests' started at 2026-11-29 14:23:48.599
Test Case 'RefsScanReceiptTests.testDarwinNotificationNameMatchesBob' started at 2026-11-29 14:23:48.599
Test Case 'RefsScanReceiptTests.testDarwinNotificationNameMatchesBob' passed (0.0 seconds)
Test Case 'RefsScanReceiptTests.testReadDecodesSchemaOneAndHashesExactReceiptBytes' started at 2026-11-29 14:23:48.599
Test Case 'RefsScanReceiptTests.testReadDecodesSchemaOneAndHashesExactReceiptBytes' passed (0.0 seconds)
Test Case 'RefsScanReceiptTests.testReadRejectsAReceiptOverTheFourMegabyteLimit' started at 2026-11-29 14:23:48.599
Test Case 'RefsScanReceiptTests.testReadRejectsAReceiptOverTheFourMegabyteLimit' passed (0.006 seconds)
Test Case 'RefsScanReceiptTests.testReceiptPathUsesXDGStateHomeOrHomeFallback' started at 2026-11-29 14:23:48.606
Test Case 'RefsScanReceiptTests.testReceiptPathUsesXDGStateHomeOrHomeFallback' passed (0.1 seconds)
Test Case 'RefsScanReceiptTests.testUnsupportedSchemaIsIgnored' started at 2026-11-29 14:23:48.706
Test Case 'RefsScanReceiptTests.testUnsupportedSchemaIsIgnored' passed (0.0 seconds)
Test Suite 'RefsScanReceiptTests' passed at 2026-11-29 14:23:48.706
	 Executed 5 tests, with 0 failures (0 unexpected) in 0.108 (0.108) seconds
Test Suite 'RefsScanTests' started at 2026-11-29 14:23:48.707
Test Case 'RefsScanTests.testAnnouncement' started at 2026-11-29 14:23:48.707
Test Case 'RefsScanTests.testAnnouncement' passed (0.001 seconds)
Test Case 'RefsScanTests.testBannerMessage' started at 2026-11-29 14:23:48.708
Test Case 'RefsScanTests.testBannerMessage' passed (0.0 seconds)
Test Case 'RefsScanTests.testCreatedFixtureDecodes' started at 2026-11-29 14:23:48.708
Test Case 'RefsScanTests.testCreatedFixtureDecodes' passed (0.0 seconds)
Test Case 'RefsScanTests.testCreatedOutcomeIsSucceeded' started at 2026-11-29 14:23:48.708
Test Case 'RefsScanTests.testCreatedOutcomeIsSucceeded' passed (0.0 seconds)
Test Case 'RefsScanTests.testDiagnosticText' started at 2026-11-29 14:23:48.708
Test Case 'RefsScanTests.testDiagnosticText' passed (0.0 seconds)
Test Case 'RefsScanTests.testDirtyFixtureDecodes' started at 2026-11-29 14:23:48.709
Test Case 'RefsScanTests.testDirtyFixtureDecodes' passed (0.0 seconds)
Test Case 'RefsScanTests.testDisplayTitleFallsBackToStem' started at 2026-11-29 14:23:48.709
Test Case 'RefsScanTests.testDisplayTitleFallsBackToStem' passed (0.0 seconds)
Test Case 'RefsScanTests.testFailedOutcomeCarriesTheProblem' started at 2026-11-29 14:23:48.709
Test Case 'RefsScanTests.testFailedOutcomeCarriesTheProblem' passed (0.0 seconds)
Test Case 'RefsScanTests.testFooterPartialAndFailed' started at 2026-11-29 14:23:48.709
Test Case 'RefsScanTests.testFooterPartialAndFailed' passed (0.0 seconds)
Test Case 'RefsScanTests.testFooterSucceeded' started at 2026-11-29 14:23:48.709
Test Case 'RefsScanTests.testFooterSucceeded' passed (0.0 seconds)
Test Case 'RefsScanTests.testLossyFailuresSkipEntriesWithoutPDFOrMessage' started at 2026-11-29 14:23:48.710
Test Case 'RefsScanTests.testLossyFailuresSkipEntriesWithoutPDFOrMessage' passed (0.1 seconds)
Test Case 'RefsScanTests.testLossyNotesSkipEntriesWithoutActionOrPath' started at 2026-11-29 14:23:48.810
Test Case 'RefsScanTests.testLossyNotesSkipEntriesWithoutActionOrPath' passed (0.0 seconds)
Test Case 'RefsScanTests.testMissingNoteOptionalsDefault' started at 2026-11-29 14:23:48.810
Test Case 'RefsScanTests.testMissingNoteOptionalsDefault' passed (0.0 seconds)
Test Case 'RefsScanTests.testMissingOptionalFieldsDefault' started at 2026-11-29 14:23:48.810
Test Case 'RefsScanTests.testMissingOptionalFieldsDefault' passed (0.0 seconds)
Test Case 'RefsScanTests.testMissingProblemPathsDefaultToEmpty' started at 2026-11-29 14:23:48.811
Test Case 'RefsScanTests.testMissingProblemPathsDefaultToEmpty' passed (0.0 seconds)
Test Case 'RefsScanTests.testNothingFixtureDecodes' started at 2026-11-29 14:23:48.811
Test Case 'RefsScanTests.testNothingFixtureDecodes' passed (0.0 seconds)
Test Case 'RefsScanTests.testNothingOutcomeIsSucceeded' started at 2026-11-29 14:23:48.811
Test Case 'RefsScanTests.testNothingOutcomeIsSucceeded' passed (0.0 seconds)
Test Case 'RefsScanTests.testNotification' started at 2026-11-29 14:23:48.811
Test Case 'RefsScanTests.testNotification' passed (0.001 seconds)
Test Case 'RefsScanTests.testNotificationBodyTruncatesTitles' started at 2026-11-29 14:23:48.812
Test Case 'RefsScanTests.testNotificationBodyTruncatesTitles' passed (0.0 seconds)
Test Case 'RefsScanTests.testPartialFixtureDecodes' started at 2026-11-29 14:23:48.812
Test Case 'RefsScanTests.testPartialFixtureDecodes' passed (0.0 seconds)
Test Case 'RefsScanTests.testPartialOutcomeKeepsCreatedOrder' started at 2026-11-29 14:23:48.812
Test Case 'RefsScanTests.testPartialOutcomeKeepsCreatedOrder' passed (0.0 seconds)
Test Case 'RefsScanTests.testScanningText' started at 2026-11-29 14:23:48.812
Test Case 'RefsScanTests.testScanningText' passed (0.0 seconds)
Test Case 'RefsScanTests.testSchema2FixtureDecodesWithVersion2' started at 2026-11-29 14:23:48.812
Test Case 'RefsScanTests.testSchema2FixtureDecodesWithVersion2' passed (0.0 seconds)
Test Case 'RefsScanTests.testSyncedFixtureDecodes' started at 2026-11-29 14:23:48.812
Test Case 'RefsScanTests.testSyncedFixtureDecodes' passed (0.0 seconds)
Test Case 'RefsScanTests.testTransportProblemOutcomeIsFailed' started at 2026-11-29 14:23:48.813
Test Case 'RefsScanTests.testTransportProblemOutcomeIsFailed' passed (0.0 seconds)
Test Case 'RefsScanTests.testUnknownFieldsAreIgnored' started at 2026-11-29 14:23:48.813
Test Case 'RefsScanTests.testUnknownFieldsAreIgnored' passed (0.0 seconds)
Test Suite 'RefsScanTests' passed at 2026-11-29 14:23:48.813
	 Executed 26 tests, with 0 failures (0 unexpected) in 0.106 (0.106) seconds
Test Suite 'RefsSectionsTests' started at 2026-11-29 14:23:48.813
Test Case 'RefsSectionsTests.testAbsentNullAndWrongTypeSectionMetadataKeepTheRow' started at 2026-11-29 14:23:48.813
Test Case 'RefsSectionsTests.testAbsentNullAndWrongTypeSectionMetadataKeepTheRow' passed (0.0 seconds)
Test Case 'RefsSectionsTests.testCopyAGroupsNotesAndKeepsLegacyByteIdentical' started at 2026-11-29 14:23:48.813
Test Case 'RefsSectionsTests.testCopyAGroupsNotesAndKeepsLegacyByteIdentical' passed (0.001 seconds)
Test Case 'RefsSectionsTests.testCopyAOmitsEmptyGroupsAndLeavesCopyOneUnchanged' started at 2026-11-29 14:23:48.814
Test Case 'RefsSectionsTests.testCopyAOmitsEmptyGroupsAndLeavesCopyOneUnchanged' passed (0.0 seconds)
Test Case 'RefsSectionsTests.testDisclosureCountsSectionStartsNotOther' started at 2026-11-29 14:23:48.814
Test Case 'RefsSectionsTests.testDisclosureCountsSectionStartsNotOther' passed (0.102 seconds)
Test Case 'RefsSectionsTests.testEntryAccessibilityIncludesSectionTitle' started at 2026-11-29 14:23:48.916
Test Case 'RefsSectionsTests.testEntryAccessibilityIncludesSectionTitle' passed (0.001 seconds)
Test Case 'RefsSectionsTests.testFilteredOutMembersTreatTheSectionAsEmpty' started at 2026-11-29 14:23:48.917
Test Case 'RefsSectionsTests.testFilteredOutMembersTreatTheSectionAsEmpty' passed (0.0 seconds)
Test Case 'RefsSectionsTests.testHeaderAttachmentLeadingMiddleOtherAndPageReset' started at 2026-11-29 14:23:48.917
Test Case 'RefsSectionsTests.testHeaderAttachmentLeadingMiddleOtherAndPageReset' passed (0.0 seconds)
Test Case 'RefsSectionsTests.testMalformedSectionElementsDropWhileSiblingsSurvive' started at 2026-11-29 14:23:48.917
Test Case 'RefsSectionsTests.testMalformedSectionElementsDropWhileSiblingsSurvive' passed (0.0 seconds)
Test Case 'RefsSectionsTests.testOldFixturesStayUnsectioned' started at 2026-11-29 14:23:48.917
Test Case 'RefsSectionsTests.testOldFixturesStayUnsectioned' passed (0.0 seconds)
Test Case 'RefsSectionsTests.testOnlyEmptySectionsExposeHeadersImmediately' started at 2026-11-29 14:23:48.918
Test Case 'RefsSectionsTests.testOnlyEmptySectionsExposeHeadersImmediately' passed (0.0 seconds)
Test Case 'RefsSectionsTests.testPaginationRangeAndIndexStayFlat' started at 2026-11-29 14:23:48.918
Test Case 'RefsSectionsTests.testPaginationRangeAndIndexStayFlat' passed (0.0 seconds)
Test Case 'RefsSectionsTests.testPickerGroupRowsNeverTakeDigitsAndKeepEntryNavigation' started at 2026-11-29 14:23:48.918
Test Case 'RefsSectionsTests.testPickerGroupRowsNeverTakeDigitsAndKeepEntryNavigation' passed (0.0 seconds)
Test Case 'RefsSectionsTests.testPickerMidGroupContextHeaderAndHeaderAwareCapacity' started at 2026-11-29 14:23:48.918
Test Case 'RefsSectionsTests.testPickerMidGroupContextHeaderAndHeaderAwareCapacity' passed (0.0 seconds)
Test Case 'RefsSectionsTests.testSamePageLabelRestartsAcrossAHeader' started at 2026-11-29 14:23:48.919
Test Case 'RefsSectionsTests.testSamePageLabelRestartsAcrossAHeader' passed (0.0 seconds)
Test Case 'RefsSectionsTests.testSectionsFixtureDecodesDescriptorsAndMembership' started at 2026-11-29 14:23:48.919
Test Case 'RefsSectionsTests.testSectionsFixtureDecodesDescriptorsAndMembership' passed (0.0 seconds)
Test Case 'RefsSectionsTests.testTrailingEmptyHeadersWaitUntilFullyRevealed' started at 2026-11-29 14:23:48.919
Test Case 'RefsSectionsTests.testTrailingEmptyHeadersWaitUntilFullyRevealed' passed (0.0 seconds)
Test Case 'RefsSectionsTests.testUnknownSectionIdFallsIntoOtherWithoutInventedHeading' started at 2026-11-29 14:23:48.919
Test Case 'RefsSectionsTests.testUnknownSectionIdFallsIntoOtherWithoutInventedHeading' passed (0.0 seconds)
Test Case 'RefsSectionsTests.testUnsectionedFeedMatchesToday' started at 2026-11-29 14:23:48.920
Test Case 'RefsSectionsTests.testUnsectionedFeedMatchesToday' passed (0.0 seconds)
Test Case 'RefsSectionsTests.testUnsectionedPickerCapacityUnchanged' started at 2026-11-29 14:23:48.920
Test Case 'RefsSectionsTests.testUnsectionedPickerCapacityUnchanged' passed (0.0 seconds)
Test Suite 'RefsSectionsTests' passed at 2026-11-29 14:23:48.920
	 Executed 19 tests, with 0 failures (0 unexpected) in 0.107 (0.107) seconds
Test Suite 'RefsStoresTests' started at 2026-11-29 14:23:48.920
Test Case 'RefsStoresTests.testGoldenOpenLogMatchesTheStoreCodec' started at 2026-11-29 14:23:48.920
Test Case 'RefsStoresTests.testGoldenOpenLogMatchesTheStoreCodec' passed (0.0 seconds)
Test Case 'RefsStoresTests.testNewMarksApplyLoadRenameAndRemove' started at 2026-11-29 14:23:48.920
Test Case 'RefsStoresTests.testNewMarksApplyLoadRenameAndRemove' passed (0.001 seconds)
Test Case 'RefsStoresTests.testNewMarksMissingFileStartsEmptyWithoutCreatingTheDirectory' started at 2026-11-29 14:23:48.922
Test Case 'RefsStoresTests.testNewMarksMissingFileStartsEmptyWithoutCreatingTheDirectory' passed (0.0 seconds)
Test Case 'RefsStoresTests.testNewMarksPruneStaleThenKeepTheNewestTwoThousand' started at 2026-11-29 14:23:48.922
Test Case 'RefsStoresTests.testNewMarksPruneStaleThenKeepTheNewestTwoThousand' passed (0.033 seconds)
Test Case 'RefsStoresTests.testNewMarksUnknownStateIsLossyAndCorruptionQuarantines' started at 2026-11-29 14:23:48.955
Test Case 'RefsStoresTests.testNewMarksUnknownStateIsLossyAndCorruptionQuarantines' passed (0.0 seconds)
Test Case 'RefsStoresTests.testOpenLogAppendsLoadsAndResets' started at 2026-11-29 14:23:48.956
Test Case 'RefsStoresTests.testOpenLogAppendsLoadsAndResets' passed (0.001 seconds)
Test Case 'RefsStoresTests.testOpenLogCorruptionQuarantines' started at 2026-11-29 14:23:48.956
Test Case 'RefsStoresTests.testOpenLogCorruptionQuarantines' passed (0.0 seconds)
Test Case 'RefsStoresTests.testOpenLogKeepsOnlyTheNewestTwoThousand' started at 2026-11-29 14:23:48.957
Test Case 'RefsStoresTests.testOpenLogKeepsOnlyTheNewestTwoThousand' passed (0.029 seconds)
Test Case 'RefsStoresTests.testOpenLogPrunesStaleEvents' started at 2026-11-29 14:23:48.985
Test Case 'RefsStoresTests.testOpenLogPrunesStaleEvents' passed (0.001 seconds)
Test Case 'RefsStoresTests.testOpenLogRenameKeepsTimestampsAndOtherEvents' started at 2026-11-29 14:23:48.986
Test Case 'RefsStoresTests.testOpenLogRenameKeepsTimestampsAndOtherEvents' passed (0.001 seconds)
Test Case 'RefsStoresTests.testOpenStatsLastOpenedCountAndFrecency' started at 2026-11-29 14:23:48.987
Test Case 'RefsStoresTests.testOpenStatsLastOpenedCountAndFrecency' passed (0.0 seconds)
Test Case 'RefsStoresTests.testSnapshotCorruptionQuarantinesAndReports' started at 2026-11-29 14:23:48.987
Test Case 'RefsStoresTests.testSnapshotCorruptionQuarantinesAndReports' passed (0.0 seconds)
Test Case 'RefsStoresTests.testSnapshotLoadMissingStartsEmptyWithoutCreatingDirectories' started at 2026-11-29 14:23:48.987
Test Case 'RefsStoresTests.testSnapshotLoadMissingStartsEmptyWithoutCreatingDirectories' passed (0.0 seconds)
Test Case 'RefsStoresTests.testSnapshotRoundTripsSnapshotAndToday' started at 2026-11-29 14:23:48.988
Test Case 'RefsStoresTests.testSnapshotRoundTripsSnapshotAndToday' passed (0.002 seconds)
Test Case 'RefsStoresTests.testSnapshotSchemaMismatchQuarantines' started at 2026-11-29 14:23:48.990
Test Case 'RefsStoresTests.testSnapshotSchemaMismatchQuarantines' passed (0.0 seconds)
Test Suite 'RefsStoresTests' passed at 2026-11-29 14:23:48.990
	 Executed 15 tests, with 0 failures (0 unexpected) in 0.07 (0.07) seconds
Test Suite 'RefsTabCloseTests' started at 2026-11-29 14:23:48.990
Test Case 'RefsTabCloseTests.testAfterRemovingSelectsNeighbourWithoutWrapping' started at 2026-11-29 14:23:48.990
Test Case 'RefsTabCloseTests.testAfterRemovingSelectsNeighbourWithoutWrapping' passed (0.0 seconds)
Test Case 'RefsTabCloseTests.testCloseCopyPinsEveryString' started at 2026-11-29 14:23:48.991
Test Case 'RefsTabCloseTests.testCloseCopyPinsEveryString' passed (0.0 seconds)
Test Case 'RefsTabCloseTests.testCloseOfLastDocumentQuitsOnceAndReportsQuit' started at 2026-11-29 14:23:48.991
Test Case 'RefsTabCloseTests.testCloseOfLastDocumentQuitsOnceAndReportsQuit' passed (0.0 seconds)
Test Case 'RefsTabCloseTests.testCloseOfLastDocumentReportsFailedQuit' started at 2026-11-29 14:23:48.991
Test Case 'RefsTabCloseTests.testCloseOfLastDocumentReportsFailedQuit' passed (0.0 seconds)
Test Case 'RefsTabCloseTests.testCloseSupersedesEarlierRefresh' started at 2026-11-29 14:23:48.991
Test Case 'RefsTabCloseTests.testCloseSupersedesEarlierRefresh' passed (0.0 seconds)
Test Case 'RefsTabCloseTests.testCloseWithTabsRemainingUpdatesSnapshotAndPushesReopen' started at 2026-11-29 14:23:48.992
Test Case 'RefsTabCloseTests.testCloseWithTabsRemainingUpdatesSnapshotAndPushesReopen' passed (0.0 seconds)
Test Case 'RefsTabCloseTests.testClosedTabsPushPopOrderDedupeAndCap' started at 2026-11-29 14:23:48.992
Test Case 'RefsTabCloseTests.testClosedTabsPushPopOrderDedupeAndCap' passed (0.001 seconds)
Test Case 'RefsTabCloseTests.testDefaultsKeepBareConformersCompiling' started at 2026-11-29 14:23:48.993
Test Case 'RefsTabCloseTests.testDefaultsKeepBareConformersCompiling' passed (0.0 seconds)
Test Case 'RefsTabCloseTests.testDocumentCountCoversZeroWindowsEmptyWindowsAndTwoWindows' started at 2026-11-29 14:23:48.993
Test Case 'RefsTabCloseTests.testDocumentCountCoversZeroWindowsEmptyWindowsAndTwoWindows' passed (0.0 seconds)
Test Case 'RefsTabCloseTests.testNotFoundBecomesAlreadyClosedWithoutPushOrQuit' started at 2026-11-29 14:23:48.994
Test Case 'RefsTabCloseTests.testNotFoundBecomesAlreadyClosedWithoutPushOrQuit' passed (0.0 seconds)
Test Case 'RefsTabCloseTests.testOtherResultsPassThroughWithoutQuit' started at 2026-11-29 14:23:48.994
Test Case 'RefsTabCloseTests.testOtherResultsPassThroughWithoutQuit' passed (0.0 seconds)
Test Case 'RefsTabCloseTests.testPopClosedTabDrainsNewestFirst' started at 2026-11-29 14:23:48.994
Test Case 'RefsTabCloseTests.testPopClosedTabDrainsNewestFirst' passed (0.0 seconds)
Test Suite 'RefsTabCloseTests' passed at 2026-11-29 14:23:48.994
	 Executed 12 tests, with 0 failures (0 unexpected) in 0.004 (0.004) seconds
Test Suite 'RefsTodayLinkSuggestionTests' started at 2026-11-29 14:23:48.994
Test Case 'RefsTodayLinkSuggestionTests.testCardPreselectsSuggestedRowAndSendsItsEntry' started at 2026-11-29 14:23:48.994
Test Case 'RefsTodayLinkSuggestionTests.testCardPreselectsSuggestedRowAndSendsItsEntry' passed (0.0 seconds)
Test Case 'RefsTodayLinkSuggestionTests.testCreatePreselectsSyntheticRowFirst' started at 2026-11-29 14:23:48.995
Test Case 'RefsTodayLinkSuggestionTests.testCreatePreselectsSyntheticRowFirst' passed (0.0 seconds)
Test Case 'RefsTodayLinkSuggestionTests.testListingDecodesSuggestionAndSuggestedRow' started at 2026-11-29 14:23:48.995
Test Case 'RefsTodayLinkSuggestionTests.testListingDecodesSuggestionAndSuggestedRow' passed (0.0 seconds)
Test Case 'RefsTodayLinkSuggestionTests.testListingOmitsSuggestionForOlderBob' started at 2026-11-29 14:23:48.995
Test Case 'RefsTodayLinkSuggestionTests.testListingOmitsSuggestionForOlderBob' passed (0.0 seconds)
Test Case 'RefsTodayLinkSuggestionTests.testMovingOffSuggestedCreateLandsOnRows' started at 2026-11-29 14:23:48.995
Test Case 'RefsTodayLinkSuggestionTests.testMovingOffSuggestedCreateLandsOnRows' passed (0.0 seconds)
Test Case 'RefsTodayLinkSuggestionTests.testSuggestedRowThatIsDefaultKeepsAutomatic' started at 2026-11-29 14:23:48.995
Test Case 'RefsTodayLinkSuggestionTests.testSuggestedRowThatIsDefaultKeepsAutomatic' passed (0.0 seconds)
Test Suite 'RefsTodayLinkSuggestionTests' passed at 2026-11-29 14:23:48.996
	 Executed 6 tests, with 0 failures (0 unexpected) in 0.001 (0.001) seconds
Test Suite 'RefsTodayLinkTests' started at 2026-11-29 14:23:48.996
Test Case 'RefsTodayLinkTests.testAlreadyLinkedDefaultUntitledSelectionAndCancelInvalidatePreview' started at 2026-11-29 14:23:48.996
Test Case 'RefsTodayLinkTests.testAlreadyLinkedDefaultUntitledSelectionAndCancelInvalidatePreview' passed (0.001 seconds)
Test Case 'RefsTodayLinkTests.testDefaultSelectionArrowsClickAndCreateUseDistinctSelectors' started at 2026-11-29 14:23:48.996
Test Case 'RefsTodayLinkTests.testDefaultSelectionArrowsClickAndCreateUseDistinctSelectors' passed (0.003 seconds)
Test Case 'RefsTodayLinkTests.testFrozenIdentityLoadingFastPathAndRunningGuards' started at 2026-11-29 14:23:48.999
Test Case 'RefsTodayLinkTests.testFrozenIdentityLoadingFastPathAndRunningGuards' passed (0.0 seconds)
Test Case 'RefsTodayLinkTests.testHomesListingDecodesAndNeverRoutesOnDerivedLabel' started at 2026-11-29 14:23:48.999
Test Case 'RefsTodayLinkTests.testHomesListingDecodesAndNeverRoutesOnDerivedLabel' passed (0.202 seconds)
Test Case 'RefsTodayLinkTests.testKeyMapAndIME' started at 2026-11-29 14:23:49.201
Test Case 'RefsTodayLinkTests.testKeyMapAndIME' passed (0.001 seconds)
Test Case 'RefsTodayLinkTests.testOptionalAndUnknownFields' started at 2026-11-29 14:23:49.202
Test Case 'RefsTodayLinkTests.testOptionalAndUnknownFields' passed (0.0 seconds)
Test Case 'RefsTodayLinkTests.testPreviewErrorAndMalformedListing' started at 2026-11-29 14:23:49.203
Test Case 'RefsTodayLinkTests.testPreviewErrorAndMalformedListing' passed (0.001 seconds)
Test Case 'RefsTodayLinkTests.testPreviewToastNotificationAndAnnouncementVariants' started at 2026-11-29 14:23:49.203
Test Case 'RefsTodayLinkTests.testPreviewToastNotificationAndAnnouncementVariants' passed (0.005 seconds)
Test Case 'RefsTodayLinkTests.testPreviewTokensRejectOldSelectionsAndRepeatedSelectors' started at 2026-11-29 14:23:49.208
Test Case 'RefsTodayLinkTests.testPreviewTokensRejectOldSelectionsAndRepeatedSelectors' passed (0.002 seconds)
Test Case 'RefsTodayLinkTests.testRankingTiersPreserveDocumentOrderAndUntitledMatchesOnlyTime' started at 2026-11-29 14:23:49.211
Test Case 'RefsTodayLinkTests.testRankingTiersPreserveDocumentOrderAndUntitledMatchesOnlyTime' passed (0.009 seconds)
Test Case 'RefsTodayLinkTests.testRealEnvelopesReuseCaptureDecoder' started at 2026-11-29 14:23:49.219
Test Case 'RefsTodayLinkTests.testRealEnvelopesReuseCaptureDecoder' passed (0.002 seconds)
Test Case 'RefsTodayLinkTests.testRecoverableListingProblemsRequireExplicitSelection' started at 2026-11-29 14:23:49.221
Test Case 'RefsTodayLinkTests.testRecoverableListingProblemsRequireExplicitSelection' passed (0.001 seconds)
Test Case 'RefsTodayLinkTests.testRefusalCopyKeepsBobMessageSeparate' started at 2026-11-29 14:23:49.221
Test Case 'RefsTodayLinkTests.testRefusalCopyKeepsBobMessageSeparate' passed (0.0 seconds)
Test Case 'RefsTodayLinkTests.testRefusalFailureRecoveryAndStaleReload' started at 2026-11-29 14:23:49.221
Test Case 'RefsTodayLinkTests.testRefusalFailureRecoveryAndStaleReload' passed (0.003 seconds)
Test Case 'RefsTodayLinkTests.testRowCopyAndTimeMath' started at 2026-11-29 14:23:49.224
Test Case 'RefsTodayLinkTests.testRowCopyAndTimeMath' passed (0.003 seconds)
Test Case 'RefsTodayLinkTests.testSharedChipsGuardPreviewAndRetainedLanes' started at 2026-11-29 14:23:49.227
Test Case 'RefsTodayLinkTests.testSharedChipsGuardPreviewAndRetainedLanes' passed (0.003 seconds)
Test Case 'RefsTodayLinkTests.testTypedLoadingWaitsForListing' started at 2026-11-29 14:23:49.230
Test Case 'RefsTodayLinkTests.testTypedLoadingWaitsForListing' passed (0.001 seconds)
Test Case 'RefsTodayLinkTests.testUnnamedDerivedLabelNamesToastDestination' started at 2026-11-29 14:23:49.231
Test Case 'RefsTodayLinkTests.testUnnamedDerivedLabelNamesToastDestination' passed (0.001 seconds)
Test Suite 'RefsTodayLinkTests' passed at 2026-11-29 14:23:49.232
	 Executed 18 tests, with 0 failures (0 unexpected) in 0.237 (0.237) seconds
Test Suite 'RefsTodayLinkThemeTests' started at 2026-11-29 14:23:49.232
Test Case 'RefsTodayLinkThemeTests.testRefsRowAccessibilityNamesThemeHues' started at 2026-11-29 14:23:49.232
Test Case 'RefsTodayLinkThemeTests.testRefsRowAccessibilityNamesThemeHues' passed (0.1 seconds)
Test Case 'RefsTodayLinkThemeTests.testRefsRowWithThemesResolvesSwatches' started at 2026-11-29 14:23:49.333
Test Case 'RefsTodayLinkThemeTests.testRefsRowWithThemesResolvesSwatches' passed (0.0 seconds)
Test Case 'RefsTodayLinkThemeTests.testRefsRowWithoutThemesRendersNoSwatches' started at 2026-11-29 14:23:49.333
Test Case 'RefsTodayLinkThemeTests.testRefsRowWithoutThemesRendersNoSwatches' passed (0.0 seconds)
Test Suite 'RefsTodayLinkThemeTests' passed at 2026-11-29 14:23:49.333
	 Executed 3 tests, with 0 failures (0 unexpected) in 0.101 (0.101) seconds
Test Suite 'RefsTodayTests' started at 2026-11-29 14:23:49.333
Test Case 'RefsTodayTests.testEmptyPlanYieldsEmptyToday' started at 2026-11-29 14:23:49.333
Test Case 'RefsTodayTests.testEmptyPlanYieldsEmptyToday' passed (0.1 seconds)
Test Case 'RefsTodayTests.testFirstOccurrenceWinsCompositeDuplicates' started at 2026-11-29 14:23:49.433
Test Case 'RefsTodayTests.testFirstOccurrenceWinsCompositeDuplicates' passed (0.0 seconds)
Test Case 'RefsTodayTests.testFirstOccurrenceWinsDuplicates' started at 2026-11-29 14:23:49.434
Test Case 'RefsTodayTests.testFirstOccurrenceWinsDuplicates' passed (0.0 seconds)
Test Case 'RefsTodayTests.testOlderBobRowsFallBackToTheNotePathJoin' started at 2026-11-29 14:23:49.434
Test Case 'RefsTodayTests.testOlderBobRowsFallBackToTheNotePathJoin' passed (0.0 seconds)
Test Case 'RefsTodayTests.testOlderCacheWithoutTaskEntriesStillDecodes' started at 2026-11-29 14:23:49.434
Test Case 'RefsTodayTests.testOlderCacheWithoutTaskEntriesStillDecodes' passed (0.0 seconds)
Test Case 'RefsTodayTests.testPlanFixtureOrdersTodayEntriesByCompositeKey' started at 2026-11-29 14:23:49.434
Test Case 'RefsTodayTests.testPlanFixtureOrdersTodayEntriesByCompositeKey' passed (0.0 seconds)
Test Case 'RefsTodayTests.testTaskWithoutBlockIDFallsBackToTheNotePathJoin' started at 2026-11-29 14:23:49.434
Test Case 'RefsTodayTests.testTaskWithoutBlockIDFallsBackToTheNotePathJoin' passed (0.0 seconds)
Test Case 'RefsTodayTests.testTodayRoundTripsThroughTheSnapshotStore' started at 2026-11-29 14:23:49.435
Test Case 'RefsTodayTests.testTodayRoundTripsThroughTheSnapshotStore' passed (0.0 seconds)
Test Case 'RefsTodayTests.testV2JoinMatchesOnlyTheLinkedTaskInASharedNote' started at 2026-11-29 14:23:49.435
Test Case 'RefsTodayTests.testV2JoinMatchesOnlyTheLinkedTaskInASharedNote' passed (0.001 seconds)
Test Suite 'RefsTodayTests' passed at 2026-11-29 14:23:49.436
	 Executed 9 tests, with 0 failures (0 unexpected) in 0.102 (0.102) seconds
Test Suite 'RefsWatcherRelevanceTests' started at 2026-11-29 14:23:49.436
Test Case 'RefsWatcherRelevanceTests.testDotPathOnlyBatchesAreIgnored' started at 2026-11-29 14:23:49.436
Test Case 'RefsWatcherRelevanceTests.testDotPathOnlyBatchesAreIgnored' passed (0.0 seconds)
Test Case 'RefsWatcherRelevanceTests.testRescanAndDroppedFlagsAreAlwaysRelevant' started at 2026-11-29 14:23:49.436
Test Case 'RefsWatcherRelevanceTests.testRescanAndDroppedFlagsAreAlwaysRelevant' passed (0.0 seconds)
Test Case 'RefsWatcherRelevanceTests.testResolvedVaultRootMatchesEventsThroughSymlink' started at 2026-11-29 14:23:49.436
Test Case 'RefsWatcherRelevanceTests.testResolvedVaultRootMatchesEventsThroughSymlink' passed (0.0 seconds)
Test Case 'RefsWatcherRelevanceTests.testVisiblePathsAndConservativeBatchesAreRelevant' started at 2026-11-29 14:23:49.437
Test Case 'RefsWatcherRelevanceTests.testVisiblePathsAndConservativeBatchesAreRelevant' passed (0.0 seconds)
Test Suite 'RefsWatcherRelevanceTests' passed at 2026-11-29 14:23:49.437
	 Executed 4 tests, with 0 failures (0 unexpected) in 0.001 (0.001) seconds
Test Suite 'debug.xctest' passed at 2026-11-29 14:23:49.437
	 Executed 2930 tests, with 1 test skipped and 0 failures (0 unexpected) in 72.095 (72.095) seconds
Test Suite 'All tests' passed at 2026-11-29 14:23:49.439
	 Executed 2930 tests, with 1 test skipped and 0 failures (0 unexpected) in 72.095 (72.095) seconds
◇ Test run started.
↳ Testing Library Version: 6.0.3
✔ Test run with 0 tests passed after 0.001 seconds.
/bin/sh: 10: Scripts/macos-ci-check: not found
failed  exit=127  duration=146176ms

