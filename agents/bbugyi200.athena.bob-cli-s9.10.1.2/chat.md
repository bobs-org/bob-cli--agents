# Chat History - ace-run (bob-cli-s9.10.1.2)

- **TIMESTAMP:** 2026-11-30 22:08:50 EST
- **MODEL:** muse/muse-spark-1.3-contributor
- **AGENT:** bob-cli-s9.10.1.2

## Prompt

%auto
#gh:gh_bobs-org__bob-cli
%id(2, clan=bob-cli-s9.10.1, bead=bob-cli-s9.10.1.2)
%model:@medium
%w(bob-cli-s9.10.1.1, for_epic=false)
%w(bead=bob-cli-s9.10.1.1)
Can you complete the work for bead bob-cli-s9.10.1.2? The bead is already reserved for you and assigned to your agent
name: it was set to status=in_progress before you started reading this, either by the `sase bead work` launch
checkpoint or by the runtime promoting an ad-hoc wait-time claim. Do not set the status by hand. If the host
notice says the bead was already closed when this run started, the run is attached to the closed bead. Only the
host notice tells you that; if `sase bead read` shows a closed bead and no host notice said so, you copied the
wrong ID — re-copy `bob-cli-s9.10.1.2` from this prompt before concluding anything. Check
whether the earlier work landed before redoing anything. Only when the host notice said the bead was already
closed and the work is genuinely unfinished, run `sase bead open bob-cli-s9.10.1.2` first. Otherwise never run
`sase bead open` on your own bead: it demotes an `in_progress` bead back to `open`. To view a bead, run
`sase bead read bob-cli-s9.10.1.2 -r "<why you need this bead>"`. Read its
description and design file with `sase bead read bob-cli-s9.10.1.2 -r "Need the phase scope and design file"`, do the work, and close only this bead with
`sase bead close bob-cli-s9.10.1.2 --note "<what you verified>"`. Honor the epic's DECISIONS shown by
`sase bead read`; they are final, and only memory notes they authorize may be edited. Before closing, run
`sase bead epic-symbols bob-cli-s9.10.1.2`. If this phase still has `--epic-symbol` entries, resolve each symbol or
re-key the Justfile line to a still-open bead (the parent epic or a later phase). `sase bead close` refuses while
leftovers remain; they go stale the instant this phase closes and turn unrelated agents' `just check` red. Closing
an assigned phase bead is unaffected by the parent-close descendant guard. Do NOT close the parent epic or any ancestor plan bead. Any instruction in a phase
description or child plan to close an ancestor is preparation and evidence for that ancestor's land agent, not
authorization for a phase worker. Do not create beads yourself: record discovered follow-up work as a
`PROPOSED FOLLOW-UP:` entry via
`sase bead note bob-cli-s9.10.1.2 'PROPOSED FOLLOW-UP: <one-line summary — detail>'`; the epic's land agent triages
these into task beads. A check failure that reproduces identically on the clean base tree does not keep this bead
open: record it as a `PROPOSED FOLLOW-UP:` entry (citing any task bead that already tracks it) and close anyway;
nothing relaunches a phase left open. Before planning, check the phase's notes: if an earlier agent already
worked this phase and left it open with recorded remaining work, that remainder did not fit one agent, so author
a child epic whose phases each fit one coding agent and whose land agent closes this phase instead of another
single-agent tale unless one coder can clearly finish everything left.

## Response

Done — closed [bob-cli-s9.10.1.2](https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-s9/bob-cli-s10/bob-cli-s9.10.1.2.md).

What landed (uncommitted, for review):
- [src/native/vault_cache.rs](/home/bryan/.local/state/sase/workspaces/bobs-org/bob-cli/bob-cli_16/src/native/vault_cache.rs): new `load_namespace_lenient` + `parse_inventory_lenient` — per-file open/read/parse failures collected in path order instead of aborting, so partial snapshots keep their `io_errors` policy.
- [src/native/notebooks/snapshot.rs](/home/bryan/.local/state/sase/workspaces/bobs-org/bob-cli/bob-cli_16/src/native/notebooks/snapshot.rs): new `SnapshotFileFact` (`snapshot-facts` namespace, schema 1), `parse_local_fact`, `kind_from_fact`, `rebuild_from_facts`; `VaultSnapshot::load` uses the cache while `with_overlay`/`from_prefixes` stay in-memory and never publish.
- [tests/snapshot_cache.rs](/home/bryan/.local/state/sase/workspaces/bobs-org/bob-cli/bob-cli_16/tests/snapshot_cache.rs): 9 new parity/matrix tests.

Verified by execution: 9/9 new tests pass, 559 lib tests pass (`notebooks`/`albums`/`records`/`props`), `tasks_cache` still green, `cargo fmt --check` and the project clippy gate pass. Poison test proves warm hits reuse facts; album-only edit/delete reclassifies unchanged records; invalid UTF-8 stays partial across cold/warm/bypass. Measured on a 301-note synth vault (debug binary): `notebooks list` cold 120ms / warm 89ms / bypass 91ms with identical outputs; `props show` parity holds.

`epic-symbols` is clean. No beads created; no parent/epic closed.

Declaration accepted — commit with bead close submitted.
