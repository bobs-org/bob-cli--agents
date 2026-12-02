- **PLAN:**
  [202612/mac_capture_red_master_install.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/mac_capture_red_master_install.md)
- **AGENTS:**
  - [bbugyi200.athena.1ja--plan](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.1ja.md)

The `just install` command is failing. See the partial command output below for context.
Can you help me diagnose the root cause of this issue and fix it? Think this through
thoroughly and create a plan using your `/sase_plan` skill. Choose and author the
appropriate tier, validate and revalidate until it passes, then submit it with
`sase plan propose` (as the skill instructs) before making any file changes.

```
error: recipe `install` failed on line 42 with exit code 1
  ✗ build failed after 2:23 · exit 1
      /Users/bbugyi/projects/github/bobs-org/bob-mac-capture/Sources/BobMacCapture/CapturePanelModel.swift:8887:10: error: invalid redeclaration of 'preview()'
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

      /Users/bbugyi/projects/github/bobs-org/bob-mac-capture/Sources/BobMacCapture/CapturePanelModel.swift:5055:19: warning: variable 'held' was never mutated; consider changing to 'let' constant
       5053 |     /// that landed during a parse stays dropped.
       5054 |     private func resumeHeldTypeExpansionReturn(id: UInt64) {
       5055 |         guard var held = heldTypeExpansionReturn, held.id == id else {
            |                   `- warning: variable 'held' was never mutated; consider changing to 'let' constant
       5056 |             return
       5057 |         }

      /Users/bbugyi/projects/github/bobs-org/bob-mac-capture/Sources/BobMacCapture/CapturePanelModel.swift:6498:41: warning: reference to property 'currentDraftHasTemplate' in closure requires explicit use of 'self' to make capture semantics explicit; this is an error in the Swift 6 language mode
       6496 |                         requireInboxRouteChoice: true,
       6497 |                         inboxRouteCapabilityAdvertised: submitContext.inboxRouteCapabilityAdvertised,
       6498 |                         templateOrigin: currentDraftHasTemplate ? templateOrigin : nil,
            |                                         `- warning: reference to property 'currentDraftHasTemplate' in closure requires explicit use of 'self' to make capture semantics explicit; this is an error in the Swift 6 language mode
       6499 |                         expectPastWindows: expectPastWindows,
       6500 |                         expectClipSHA256: expectClipSHA256,

      /Users/bbugyi/projects/github/bobs-org/bob-mac-capture/Sources/BobMacCapture/CapturePanelModel.swift:6498:67: warning: reference to property 'templateOrigin' in closure requires explicit use of 'self' to make capture semantics explicit; this is an error in the Swift 6 language mode
       6496 |                         requireInboxRouteChoice: true,
       6497 |                         inboxRouteCapabilityAdvertised: submitContext.inboxRouteCapabilityAdvertised,
       6498 |                         templateOrigin: currentDraftHasTemplate ? templateOrigin : nil,
            |                                                                   `- warning: reference to property 'templateOrigin' in closure requires explicit use of 'self' to make capture semantics explicit; this is an error in the Swift 6 language mode
       6499 |                         expectPastWindows: expectPastWindows,
       6500 |                         expectClipSHA256: expectClipSHA256,

      /Users/bbugyi/projects/github/bobs-org/bob-mac-capture/Sources/BobMacCapture/CapturePanelModel.swift:7665:20: warning: result of call to 'armEscDiscard()' is unused [#no-usage]
      full log  ~/.local/state/bob-cli/install-all/logs/20261202-172243-43621-bob-mac-capture.log
      rerun with  just install-all -v  to stream build output
  ✗ 1 new commit · 2ddcd36 → 45bbf53 · install failed (exit 1)
```
