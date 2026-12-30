# Chat History - ace-run (bob-cli-1ax.1.3--mon)

- **TIMESTAMP:** 2026-12-30 02:34:55 EST
- **MODEL:** agy/gemini-4-neon-xhigh
- **AGENT:** bob-cli-1ax.1.3--mon

## Prompt

sase monitor start --command '/home/bryan/.cache/sase/tmp/agent-tmp/gh_bobs-org__bob-cli-ws0-261229_231210/bench-marks/run_tests_and_bench.sh' --reason 'Run bob-cli-1ax.1.3 unit/CLI tests and 20-run warm release A/B benchmark'

## Response

sase: running unwrapped (no profile (monitor.tool_wrap is verify))
==> [1/3] Running targeted lib unit tests...
   Compiling bob-obsidian v0.10.0 (/home/bryan/.local/state/sase/workspaces/bobs-org/bob-cli/bob-cli_13)
apollo-rustc-wrapper: waiting for compile slot crate=bob_cli elapsed=0s prio=normal reason=memory (9GiB available)
apollo-rustc-wrapper: waiting for compile slot crate=bob_cli elapsed=60s prio=normal reason=memory (8GiB available)
apollo-rustc-wrapper: waiting for compile slot crate=bob_cli elapsed=120s prio=normal reason=slot
apollo-rustc-wrapper: waiting for compile slot crate=bob_cli elapsed=180s prio=normal reason=slot
apollo-rustc-wrapper: waiting for compile slot crate=bob_cli elapsed=240s prio=normal reason=slot
apollo-rustc-wrapper: waiting for compile slot crate=bob_cli elapsed=300s prio=normal reason=memory (11GiB available)
apollo-rustc-wrapper: waiting for compile slot crate=bob_cli elapsed=360s prio=normal reason=memory (8GiB available)
apollo-rustc-wrapper: waiting for compile slot crate=bob_cli elapsed=420s prio=normal reason=memory (11GiB available)
warning: `staged_note_index` is ambiguous
   --> src/native/capture/note_graph_facts.rs:195:25
    |
195 |             let index = staged_note_index(ctx, planner, vault);
    |                         ^^^^^^^^^^^^^^^^^ ambiguous name
    |
    = warning: this was previously accepted by the compiler but is being phased out; it will become a hard error in a future release!
    = note: for more information, see issue #114095 <https://github.com/rust-lang/rust/issues/114095>
    = note: ambiguous because of multiple glob imports of a name in the same module
note: `staged_note_index` could refer to the function imported here
   --> src/native/capture/mod.rs:178:5
    |
178 | use dependencies::*;
    |     ^^^^^^^^^^^^^^^
    = help: consider adding an explicit import of `staged_note_index` to disambiguate
note: `staged_note_index` could also refer to the function imported here
   --> src/native/capture/mod.rs:216:5
    |
216 | use task_complete::*;
    |     ^^^^^^^^^^^^^^^^
    = help: consider adding an explicit import of `staged_note_index` to disambiguate
    = note: `#[warn(ambiguous_glob_imports)]` (part of `#[warn(future_incompatible)]`) on by default

warning: call to `.clone()` on a reference in this situation does nothing
    --> src/native/records/render.rs:3641:26
     |
3641 |         let empty = front.clone();
     |                          ^^^^^^^^ help: remove this redundant call
     |
     = note: the type `str` does not implement `Clone`, so calling `clone` on `&str` copies the reference, which does not do anything and can be removed
     = note: `#[warn(noop_method_call)]` on by default

warning: `bob-obsidian` (lib test) generated 2 warnings (run `cargo fix --lib -p bob-obsidian --tests` to apply 1 suggestion)
    Finished `test` profile [unoptimized + debuginfo] target(s) in 15m 00s
warning: the following packages contain code that will be rejected by a future version of Rust: bob-obsidian v0.10.0 (/home/bryan/.local/state/sase/workspaces/bobs-org/bob-cli/bob-cli_13)
note: to see what the problems were, use the option `--future-incompat-report`, or run `cargo report future-incompatibilities --id 1`
     Running unittests src/lib.rs (/home/bryan/.cache/sase/tmp/cargo-targets/gh_bobs-org__bob-cli-ws0-261229_231210/build/debug/deps/bob_cli-e782293cb2b3f30f)

running 504 tests
test native::capture_completable_tasks::tests::guard_reasons_match_the_contract ... ok
test native::capture_active_tasks::tests::warns_when_the_day_file_is_missing ... ok
test native::capture_active_tasks::tests::warns_when_the_pomodoros_section_is_missing ... ok
test native::capture_active_tasks::tests::excludes_ready_tasks_even_with_now_text ... ok
test native::capture_active_tasks::tests::clears_is_current_with_multiple_open_timed_entries ... ok
test native::capture_active_tasks::tests::excludes_tasks_without_ids_and_closed_statuses ... ok
test native::capture_active_tasks::tests::ranks_prefix_matches_before_substring_matches ... ok
test native::capture_active_tasks::tests::orders_queued_first_then_wip_then_next ... ok
test native::capture_active_tasks::tests::warns_for_unreadable_notes_and_keeps_other_candidates ... ok
test native::capture_active_tasks::tests::annotates_duplicate_links_with_the_first_owner ... ok
test native::capture_complete::tests::active_tasks::active_task_completion_offers_queued_tasks_first ... ok
test native::capture_complete::tests::active_tasks::active_task_completion_excludes_ready_tasks ... ok
test native::capture_complete::tests::active_tasks::active_task_completion_ranks_queries_and_pins_json_shape ... ok
test native::capture_completable_tasks::tests::recurring_today_rows_sort_in_ledger_order ... ok
test native::capture_complete::tests::active_tasks::active_task_human_rows_name_the_queue ... ok
test native::capture_completable_tasks::tests::missing_day_file_means_no_today_rows ... ok
test native::capture_completable_tasks::tests::draft_selected_marks_only_other_items ... ok
test native::capture_completable_tasks::tests::hidden_sink_within_their_section_while_recurring_sorts_with_visible ... ok
test native::capture_completable_tasks::tests::today_roles_precedence_sessions_and_pomodoro ... ok
test native::capture_completable_tasks::tests::open_tasks_list_with_locators_scheduled_and_suggestions ... ok
test native::capture_completable_tasks::tests::struck_fenced_and_depends_on_links_never_place ... ok
test native::capture_completable_tasks::tests::empty_query_orders_today_first_then_status ... ok
test native::capture_completable_tasks::tests::nonempty_query_keeps_today_matches_on_top ... ok
test native::capture_completable_tasks::tests::bang_replacement_quotes_reserved_locators ... ok
test native::capture_complete::tests::before_recipe::a_selection_with_a_recipe_does_not_claim_its_task ... ok
test native::capture_complete::tests::before_recipe::an_em_space_before_the_recipe_stays_out_of_the_edit ... ok
test native::capture_complete::tests::before_recipe::recipe_brackets_do_not_open_or_close_a_link ... ok
test native::capture_complete::tests::directives::directive_query_filters_by_letter_and_never_reads_clipboard ... ok
test native::capture_complete::tests::directives::bare_percent_opens_ordered_directive_menu_with_no_initial_selection ... ok
test native::capture_complete::tests::blocked_tasks::blocked_task_shell_rows_use_the_blocked_tasks_group ... ok
test native::capture_complete::tests::directives::directive_containing_menu_does_not_preselect_a_row ... ok
test native::capture_complete::tests::directives::pomodoro_note_row_disables_when_two_open_timed_entries_mix_formats ... ok
test native::capture_complete::tests::directives::non_task_items_omit_the_task_group_from_the_bare_percent_menu ... ok
test native::capture_complete::tests::directives::pomodoro_note_row_names_a_trailing_range_as_running ... ok
test native::capture_complete::tests::before_recipe::the_recorded_relation_keeps_its_tag_and_recipe ... ok
test native::capture_complete::tests::directives::listen_row_activates_when_configured ... ok
test native::capture_complete::tests::before_recipe::the_recipe_row_and_lead_need_the_end_of_the_line ... ok
test native::capture_complete::tests::directives::pomodoro_note_row_describes_the_selected_session ... ok
test native::capture_complete::tests::directives::directive_detail_stages_echo_schedule_and_priority_choices ... ok
test native::capture_complete::tests::directives::snooze_stage_one_checks_the_selected_tasks_status ... ok
test native::capture_complete::tests::directives::shell_completion_exposes_safe_directive_rows_under_directives_group ... ok
test native::capture_complete::tests::directives::bare_hash_type_menu_also_has_no_initial_selection ... ok
test native::capture_complete::tests::directives::url_directive_menu_offers_listen_with_config_status ... ok
test native::capture_complete::tests::active_tasks::active_task_completion_keeps_suffixes_and_names_pomodoros ... ok
test native::capture_complete::tests::directives::tag_row_inserts_the_directive_prefix_and_chains_into_the_tags_menu ... ok
test native::capture_complete::tests::directives::task_directive_menu_groups_rows_and_carries_continuation_metadata ... ok
test native::capture_complete::tests::draft_candidates::a_template_lists_its_tasks_without_linking_them ... ok
test native::capture_complete::tests::draft_candidates::cli_exposes_the_draft_candidates_flag_and_rejects_links_only ... ok
test native::capture_complete::tests::draft_candidates::caret_query_returns_draft_only_single_edit_rows_without_the_flag ... ok
test native::capture_complete::tests::directives::typing_a_clip_offers_to_expand_it_now ... ok
test native::capture_complete::tests::directives::sase_shortcut_offers_the_empty_recipe_instead_of_schedule ... ok
test native::capture_complete::tests::directives::notebook_creation_directive_enables_without_pomodoro ... ok
test native::capture_complete::tests::directives::fresh_new_task_colon_rows_stay_enabled_unless_a_pomodoro_modifier_is_present ... ok
test native::capture_complete::tests::directives::sase_row_reads_the_real_caret_and_the_route ... ok
test native::capture_complete::tests::draft_candidates::a_standalone_target_takes_its_id_on_its_own_line ... ok
test native::capture_complete::tests::draft_candidates::existing_edges_and_dependency_cycles_disable_draft_rows ... ok
test native::capture_complete::tests::before_recipe::a_recipe_on_the_header_still_decides_who_owns_the_bullets ... ok
test native::capture_complete::tests::draft_candidates::link_rows_need_no_owner_and_leave_vault_rows_on ... ok
test native::capture_complete::tests::draft_candidates::flag_adds_in_capture_rows_before_vault_rows_and_omission_stays_legacy ... ok
test native::capture_complete::tests::draft_candidates::a_project_line_that_is_no_task_offers_nothing_to_pick ... ok
test native::capture_complete::tests::draft_candidates::each_project_row_tracks_its_own_picks ... ok
test native::capture_complete::tests::directives::schedule_presets_and_explicit_freshness_rows_remain_visible ... ok
test native::capture_complete::tests::draft_candidates::shell_completion_offers_no_link_rows ... ok
test native::capture_complete::tests::draft_candidates::relationship_rows_carry_no_link_fields ... ok
test native::capture_complete::tests::draft_candidates::dash_is_offered_only_for_the_task_it_would_name ... ok
test native::capture_complete::tests::before_recipe::accepting_a_row_keeps_the_recipe ... ok
test native::capture_complete::tests::draft_candidates::picks_that_name_another_task_keep_both_recipes ... ok
test native::capture_complete::tests::before_recipe::section_rows_add_a_nested_line_only_at_the_end_of_the_line ... ok
test native::capture_complete::tests::draft_candidates::closed_scope_leaves_draft_rows_out_unless_the_query_names_the_draft ... ok
test native::capture_complete::tests::draft_candidates::project_rows_pick_other_items_by_name_never_as_previous ... ok
test native::capture_complete::tests::draft_candidates::unnamed_non_adjacent_pick_has_two_reparse_verified_edits ... ok
test native::capture_complete::tests::drawers::a_task_without_drawers_lists_recent_and_new_only ... ok
test native::capture_complete::tests::draft_candidates::relation_sigils_share_draft_rows_and_shell_uses_single_edits ... ok
test native::capture_complete::tests::draft_candidates::picks_that_would_close_a_loop_through_a_row_are_disabled ... ok
test native::capture_complete::tests::draft_candidates::link_rows_share_one_discovery_with_the_vault_rows ... ok
test native::capture_complete::tests::draft_candidates::single_edit_pickers_reach_only_named_or_previous_bullets ... ok
test native::capture_complete::tests::drawers::bullet_menu_on_a_prj_task_lists_sections_and_refuses_structural_ones ... ok
test native::capture_complete::tests::drawers::bullet_menu_on_an_existing_task_offers_bold_titles_with_the_glued_copy ... ok
test native::capture_complete::tests::drawers::bullet_menu_on_a_new_project_note_preserves_section_titles ... ok
test native::capture_complete::tests::drawers::bullet_menu_filters_by_the_typed_name_and_decodes_a_quoted_literal ... ok
test native::capture_complete::tests::draft_candidates::suggested_ids_avoid_the_drafts_project_rows ... ok
test native::capture_complete::tests::draft_candidates::finished_bullets_take_links_but_no_blocking_edges ... ok
test native::capture_complete::tests::drawers::bullet_starts_that_cannot_name_a_drawer_are_empty_successes ... ok
test native::capture_complete::tests::draft_candidates::a_project_bullet_picks_its_neighbours_first_with_every_sigil ... ok
test native::capture_complete::tests::drawers::empty_query_lists_task_then_recent_rows_and_opens_unselected ... ok
test native::capture_complete::tests::drawers::bullet_replacement_continues_with_a_nested_bullet_only_when_nothing_follows ... ok
test native::capture_complete::tests::drawers::bullet_new_row_spells_a_typed_slug_as_the_title_the_shortcut_creates ... ok
test native::capture_complete::tests::drawers::bullet_menu_on_a_new_task_offers_recent_and_new_rows_only ... ok
test native::capture_complete::tests::drawers::new_row_hints_at_a_near_catalog_key ... ok
test native::capture_complete::tests::drawers::nested_bullet_hash_still_offers_task_types ... ok
test native::capture_complete::tests::drawers::empty_query_recent_is_capped_at_eight_keys ... ok
test native::capture_complete::tests::drawers::shell_drawer_rows_are_the_targets_own_unrefused_drawers ... ok
test native::capture_complete::tests::drawers::shell_completion_never_reaches_a_bullet_start ... ok
test native::capture_complete::tests::drawers::bullet_rows_refuse_with_the_exact_resolvers_reason ... ok
test native::capture_complete::tests::drawers::recent_rows_are_catalog_keys_the_task_lacks ... ok
test native::capture_complete::tests::drawers::project_note_prj_target_lists_sections_and_creates_title_case_sections ... ok
test native::capture_complete::tests::drawers::task_rows_carry_counts_singular_plural_detail_and_consequences ... ok
test native::capture_complete::tests::drawers::punctuated_drawer_lists_under_task_with_exact_slug_reach ... ok
test native::capture_complete::tests::draft_candidates::vault_rows_read_the_bullets_own_links_and_project ... ok
test native::capture_complete::tests::drawers::replacement_covers_the_hash_and_the_name_and_reports_cursor_after ... ok
test native::capture_complete::tests::home_expand::home_uniqueness_counts_the_domain_and_never_trusts_malformed_rows ... ok
test native::capture_complete::tests::draft_candidates::splices_name_a_task_on_either_side_of_the_reference ... ok
test native::capture_complete::tests::drawers::replacement_is_a_slug_only_when_it_resolves_back_to_the_same_drawer ... ok
test native::capture_complete::tests::drawers::rows_rank_prefix_before_substring_in_document_order ... ok
test native::capture_complete::tests::drawers::typed_query_drops_the_unselected_open_and_filters_every_group ... ok
test native::capture_complete::tests::drawers::unresolvable_targets_report_a_diagnostic_and_no_rows ... ok
test native::capture_complete::tests::home_expand::hidden_home_competitor_beyond_visible_rows_blocks_expansion ... ok
test native::capture_complete::tests::drawers::menu_rows_agree_with_the_resolver_for_every_row_kind ... ok
test native::capture_complete::tests::home_scopes::album_notebook_and_prose_headers_gain_description_and_legend_only ... ok
test native::capture_complete::tests::home_expand::unreadable_inventory_never_proposes ... ok
test native::capture_complete::tests::home_scopes::empty_home_domains_and_matches_return_the_header_with_zero_rows ... ok
test native::capture_complete::tests::drawers::refused_rows_carry_the_commit_resolvers_reason ... ok
test native::capture_complete::tests::home_expand::exact_stem_that_prefixes_another_root_stays_a_menu_with_it_first ... ok
test native::capture_complete::tests::home_scopes::broader_is_omitted_when_the_superset_kind_is_unconfigured ... ok
test native::capture_complete::tests::home_scopes::accepting_a_home_row_inserts_the_bare_stem ... ok
test native::capture_complete::tests::home_scopes::digit_led_segments_never_become_accelerators ... ok
test native::capture_complete::tests::drawers::new_row_needs_a_typed_name_no_other_row_claims ... ok
test native::capture_complete::tests::home_scopes::home_domains_keep_the_role_and_type_set_invariants ... ok
test native::capture_complete::tests::home_scopes::home_expansion_is_off_unless_configured_unique ... ok
test native::capture_complete::tests::machines::a_links_only_request_never_opens_the_menu ... ok
test native::capture_complete::tests::machines::a_backspace_after_expansion_returns_to_the_typed_word ... ok
test native::capture_complete::tests::machines::a_configured_key_beats_every_other_match ... ok
test native::capture_complete::tests::machines::a_recipe_already_after_the_marker_is_never_routed_by_return ... ok
test native::capture_complete::tests::machines::an_old_name_is_finished_and_shows_the_machine_it_means ... ok
test native::capture_complete::tests::machines::cached_capacity_appends_live_headlines_and_skips_stale_or_unknown ... ok
test native::capture_complete::tests::machines::cached_capacity_ignores_url_drift_corrupt_files_and_never_locks_or_creates_state ... ok
test native::capture_complete::tests::machines::cached_capacity_preserves_order_default_letters_and_return ... ok
test native::capture_complete::tests::home_expand::docs_task_home_expansion_table_holds ... ok
test native::capture_complete::tests::draft_candidates::an_item_that_selects_a_task_opens_the_group_and_appears_in_it ... ok
test native::capture_complete::tests::machines::json_omits_the_fields_a_row_or_proposal_does_not_have ... ok
test native::capture_complete::tests::home_scopes::home_expansion_lands_on_the_bare_stem_in_titled_and_typed_items ... ok
test native::capture_complete::tests::machines::one_key_or_a_unique_prefix_writes_the_name_and_one_space ... ok
test native::capture_complete::tests::machines::one_machine_none_or_a_broken_list_opens_no_menu ... ok
test native::capture_complete::tests::home_scopes::home_headers_carry_description_broader_and_legend ... ok
test native::capture_complete::tests::machines::the_empty_slot_lists_machines_with_the_default_first ... ok
test native::capture_complete::tests::machines::the_default_leads_and_the_rest_keep_config_order ... ok
test native::capture_complete::tests::machines::percent_sa_offers_a_marker_that_opens_the_menu ... ok
test native::capture_complete::tests::machines::shells_complete_the_whole_marker_word ... ok
test native::capture_complete::tests::home_scopes::home_segment_match_expands_and_overtypes_the_rest_of_the_stem ... ok
test native::capture_complete::tests::machines::typing_filters_the_rows_and_preselects_the_best_one ... ok
test native::capture_complete::tests::machines::return_never_picks_a_machine_for_a_same_line_note ... ok
test native::capture_complete::tests::machines::only_the_glued_word_opens_the_menu ... ok
test native::capture_complete::tests::home_scopes::unconfigured_and_two_digit_forms_stay_unscoped ... ok
test native::capture_complete::tests::home_scopes::each_home_digit_lists_its_domain ... ok
test native::capture_complete::tests::marks::unmarked_vault_omits_marks_and_touches_zero_agent_notes ... ok
test native::capture_complete::tests::marks::custom_agents_folder_strips_links_and_invalidates_dependency_cache ... ok
test native::capture_complete::tests::machines::an_agent_tag_leads_into_the_menu ... ok
test native::capture_complete::tests::merge_in::transfer_source_picker_keeps_idless_rows_for_add_block_id ... ok
test native::capture_complete::tests::home_scopes::home_rows_show_breadcrumb_summary_status_and_role ... ok
test native::capture_complete::tests::merge_in::merge_in_excludes_typed_sources_through_project_aliases ... ok
test native::capture_complete::tests::output::build_cli_renders_without_panicking ... ok
test native::capture_complete::tests::home_scopes::home_rows_rank_by_rule_b ... ok
test native::capture_complete::tests::merge_in::merge_in_note_and_vault_pickers_keep_only_mergeable_rows ... ok
test native::capture_complete::tests::output::close_items_and_suffixes_request_no_completion ... ok
test native::capture_complete::tests::output::empty_json_context_is_null ... ok
test native::capture_complete::tests::output::human_output_is_plain_without_color ... ok
test native::capture_complete::tests::output::json_shape_is_stable ... ok
test native::capture_complete::tests::output::empty_completion_has_no_context_and_a_zero_length_replacement ... ok
test native::capture_complete::tests::marks::response_time_clock_and_machine_config_updates_reopen_zero_agent_notes ... ok
test native::capture_complete::tests::machines::the_lead_stays_out_of_every_other_draft ... ok
test native::capture_complete::tests::home_scopes::a_reference_keeps_the_full_domain_of_a_chosen_scope ... ok
test native::capture_complete::tests::output::wikilink_completion_surfaces_bounded_index_warnings ... ok
test native::capture_complete::tests::output::wikilink_completion_takes_precedence_over_marker_text_inside_link ... ok
test native::capture_complete::tests::output::wikilink_note_completion_returns_alias_metadata_and_cursor_after ... ok
test native::capture_complete::tests::output::wikilink_same_note_heading_uses_capture_route_then_inbox_fallback ... ok
test native::capture_complete::tests::output::wikilink_same_note_heading_uses_the_cursor_item_route ... ok
test native::capture_complete::tests::marks::all_capture_complete_task_pickers_attach_agent_marks_and_strip_links ... FAILED
test native::capture_complete::tests::output::bare_edge_hash_requests_task_type_completion ... ok
test native::capture_complete::tests::marks::stripping_agent_links_preserves_search_ranking_identity_and_replacements ... ok
test native::capture_complete::tests::merge_in::an_answer_the_new_question_adopts_is_no_moved_note ... ok
test native::capture_complete::tests::output::bare_start_name_completion_prefixes_hash_for_digit_led_matches ... ok
test native::capture_complete::tests::output::trailing_hash_fragment_requests_task_type_completion ... ok
test native::capture_complete::tests::parent_tasks::scoped_missing_and_empty_notes_keep_picker_and_empty_catalog ... ok
test native::capture_complete::tests::output::close_bullet_lines_suppress_wikilink_block_but_keep_note ... ok
test native::capture_complete::tests::pomodoros::bare_start_name_replacements_fold_trailing_glued_timing ... ok
test native::capture_complete::tests::pomodoros::bare_start_name_replacements_prefix_hash_when_the_slug_cannot_be_bare ... ok
test native::capture_complete::tests::pomodoros::pomodoro_creation_json_omits_ref_and_keeps_schema_version ... ok
test native::capture_complete::tests::pomodoros::pomodoro_name_candidates_omit_next_up ... ok
test native::capture_complete::tests::pomodoros::pomodoro_name_completion_keeps_nameable_rows_for_a_query ... ok
test native::capture_complete::tests::pomodoros::pomodoro_name_completion_keeps_today_before_creation_and_utilities ... ok
test native::capture_complete::tests::pomodoros::pomodoro_name_completion_lists_named_then_nameable_rows ... ok
test native::capture_complete::tests::pomodoros::pomodoro_name_completion_missing_daily_note_warns ... ok
test native::capture_complete::tests::pomodoros::pomodoro_name_completion_skips_creation_for_empty_or_invalid_queries ... ok
test native::capture_complete::tests::pomodoros::pomodoro_name_completion_skips_creation_when_the_ledger_cannot_place_it ... ok
test native::capture_complete::tests::pomodoros::pomodoro_name_completion_suppresses_creation_only_for_exact_open_names ... ok
test native::capture_complete::tests::pomodoros::pomodoro_name_completion_treats_plus_names_as_named_not_nameable ... ok
test native::capture_complete::tests::output::named_start_completion_omits_context_without_a_single_runner ... ok
test native::capture_complete::tests::pomodoros::pomodoro_name_human_rows_badge_creation ... ok
test native::capture_complete::tests::pomodoros::pomodoro_name_human_rows_include_time_and_badges ... ok
test native::capture_complete::tests::parent_tasks::bare_plus_serves_vault_candidates_and_operator_hints ... ok
test native::capture_complete::tests::pomodoros::pomodoro_past_name_fields_preserve_suffixes_and_chain_siblings ... ok
test native::capture_complete::tests::pomodoros::pomodoro_start_name_filters_and_creates_by_query ... ok
test native::capture_complete::tests::pomodoros::pomodoro_start_name_human_labels_cover_every_row_kind ... ok
test native::capture_complete::tests::pomodoros::pomodoro_start_name_lists_start_again_and_name_it_rows ... ok
test native::capture_complete::tests::output::override_running_carries_homes_only_for_unnamed_sessions ... ok
test native::capture_complete::tests::pomodoros::pomodoro_start_name_orders_repeated_completed_names_newest_first ... ok
test native::capture_complete::tests::pomodoros::pomodoro_start_name_puts_the_running_entry_last ... ok
test native::capture_complete::tests::pomodoros::pomodoro_start_name_rows_carry_no_budget_preview ... ok
test native::capture_complete::tests::parent_tasks::vault_catalog_excludes_non_capture_and_terminal_notes ... ok
test native::capture_complete::tests::pomodoros::pomodoro_name_completion_works_without_a_block_id ... ok
test native::capture_complete::tests::pomodoros::pomodoro_start_name_matches_pomodoro_name_warnings ... ok
test native::capture_complete::tests::parent_tasks::unicode_duplicates_and_queued_pomodoros_stay_in_catalog ... ok
test native::capture_complete::tests::parent_tasks::leading_plus_query_refetch_keeps_token_range_and_full_catalog ... ok
test native::capture_complete::tests::records::broken_album_stays_diagnosed_and_does_not_hide_a_healthy_route ... ok
test native::capture_complete::tests::records::an_empty_value_before_a_recipe_is_filled_in_ahead_of_it ... ok
test native::capture_complete::tests::records::album_route_and_field_completion_follow_the_explicit_vault ... ok
test native::capture_complete::tests::records::choice_rules_prioritize_controllers_and_preview_conditional_requirements ... ok
test native::capture_complete::tests::parent_tasks::plus_query_ranks_candidates_and_scoped_descriptors_keep_exact_ranges ... ok
test native::capture_complete::tests::marks::warm_cache_opens_zero_agent_notes_and_edit_refreshes_complete_and_related ... FAILED
test native::capture_complete::tests::records::a_recipe_survives_record_section_and_value_picks ... ok
test native::capture_complete::tests::records::empty_section_query_prepends_record_create_and_expands_the_token ... ok
test native::capture_complete::tests::records::date_menu_offers_today_then_yesterday ... ok
test native::capture_complete::tests::records::crlf_next_missing_inserts_crlf_bullets ... ok
test native::capture_complete::tests::records::caret_and_next_missing_advertise_assist_version_without_edit ... ok
test native::capture_complete::tests::records::area_value_menu_lists_top_level_then_nested_with_breadcrumb ... ok
test native::capture_complete::tests::records::field_menu_after_a_field_excludes_the_typed_key ... ok
test native::capture_complete::tests::records::empty_url_value_has_one_candidate_and_no_continuation ... ok
test native::capture_complete::tests::records::global_destination_section_menu_has_no_create_row ... ok
test native::capture_complete::tests::records::field_menu_lists_required_keys_first_on_a_fresh_dash ... ok
test native::capture_complete::tests::records::empty_remaining_keys_leave_note_bullets_alone ... ok
test native::capture_complete::tests::records::glued_marker_keeps_record_route_guided_continuation ... ok
test native::capture_complete::tests::records::list_field_with_parents_stays_flat_without_detail ... ok
test native::capture_complete::tests::records::held_outline_falls_back_to_declared_order_without_detail ... ok
test native::capture_complete::tests::records::item_leading_record_route_before_title_has_no_double_space ... ok
test native::capture_complete::tests::records::later_batch_item_record_route_is_item_leading ... ok
test native::capture_complete::tests::records::invalid_descriptions_never_leak_sentinels_into_completion ... ok
test native::capture_complete::tests::records::named_field_does_not_fall_into_task_completion ... ok
test native::capture_complete::tests::records::named_field_empty_suggested_text_folder_still_has_edit ... ok
test native::capture_complete::tests::records::human_output_names_record_field_and_value_rows ... ok
test native::capture_complete::tests::records::named_field_ignores_legacy_records_config ... ok
test native::capture_complete::tests::records::named_field_edit_materializes_the_default_spelling ... ok
test native::capture_complete::tests::records::named_field_crlf_inserts_crlf_bullets ... ok
test native::capture_complete::tests::records::named_field_on_a_non_record_is_empty_success ... ok
test native::capture_complete::tests::records::list_member_completion_replaces_only_the_member_at_the_caret ... ok
test native::capture_complete::tests::records::named_field_missing_title_still_addresses_the_field ... ok
test native::capture_complete::tests::records::mixed_draft_scopes_route_errors_to_the_cursor_item ... ok
test native::capture_complete::tests::records::named_field_opens_an_unfiltered_value_menu_without_a_bullet ... ok
test native::capture_complete::tests::pomodoros::pomodoro_past_name_menu_excludes_running_targets_without_override ... ok
test native::capture_complete::tests::records::named_field_unicode_prefix_keeps_byte_offsets ... ok
test native::capture_complete::tests::records::named_field_list_uses_caret_member_else_the_final_member ... ok
test native::capture_complete::tests::records::named_field_targets_the_record_item_containing_the_cursor ... ok
test native::capture_complete::tests::records::named_field_edit_authors_an_empty_optional_bullet ... ok
test native::capture_complete::tests::records::named_field_preserves_an_explicit_empty ... ok
test native::capture_complete::tests::records::near_value_hint_warns_without_rewriting_cheeseteaks ... ok
test native::capture_complete::tests::records::named_field_unknown_is_read_only ... ok
test native::capture_complete::tests::records::named_field_on_an_invalid_value_is_unfiltered ... ok
test native::capture_complete::tests::records::ordinary_draft_does_not_open_the_record_catalog ... ok
test native::capture_complete::tests::records::outline_choices_come_in_preorder_with_breadcrumb_detail ... ok
test native::capture_complete::tests::records::record_ref_bare_plus_opens_with_none_selected_and_no_picker ... ok
test native::capture_complete::tests::records::opaque_field_values_do_not_open_the_type_picker ... ok
test native::capture_complete::tests::records::record_ref_compat_task_parent_becomes_record_ref_on_record_text ... ok
test native::capture_complete::tests::pomodoros::accepting_a_start_name_keeps_trailing_glued_timing ... ok
test native::capture_complete::tests::records::record_link_values_keep_the_living_stem_on_dedup ... ok
test native::capture_complete::tests::records::record_note_gaps_never_fall_through_to_task_menus ... ok
test native::capture_complete::tests::records::record_ref_claims_plus_before_task_parent_on_record_note_text ... ok
test native::capture_complete::tests::records::record_ref_typed_query_ranks_exact_first_and_excludes_current ... ok
test native::capture_complete::tests::records::outline_matching_stays_on_the_choice_itself ... ok
test native::capture_complete::tests::records::next_missing_walks_status_then_category_then_location ... ok
test native::capture_complete::tests::records::record_target_menu_skips_spaced_stems ... ok
test native::capture_complete::tests::records::record_target_menu_ranks_matches_and_shows_stored_values ... ok
test native::capture_complete::tests::records::template_argument_rows_are_not_record_items ... ok
test native::capture_complete::tests::records::route_menu_offers_eat_with_new_label_and_continuation ... ok
test native::capture_complete::tests::records::shell_record_route_strips_the_trailing_space ... ok
test native::capture_complete::tests::records::record_section_bullet_menu_uses_only_the_current_record_h2s ... ok
test native::capture_complete::tests::records::status_value_menu_offers_schema_choices ... ok
test native::capture_complete::tests::records::record_ref_scales_linearly_and_bounds_payload ... ok
test native::capture_complete::tests::records::title_first_record_route_keeps_guided_continuation ... ok
test native::capture_complete::tests::records::typed_section_query_keeps_headings_and_omits_the_create_row ... ok
test native::capture_complete::tests::records::record_tag_offers_hide_and_suppresses_task_type ... ok
test native::capture_complete::tests::parent_tasks::parent_task_continuation_is_advertised_only_when_comma_extends_the_row ... ok
test native::capture_complete::tests::records::westfield_and_wikilink_alias_collapse_to_the_majority_spelling ... ok
test native::capture_complete::tests::output::named_start_completion_carries_keeps_ledger_and_running ... ok
test native::capture_complete::tests::records::root_field_values_complete_open_roots_in_root_order ... ok
test native::capture_complete::tests::relations::cancel_from_direction_resolves_the_token_source ... ok
test native::capture_complete::tests::relations::cancel_new_owner_is_refused_with_relabel_hint ... ok
test native::capture_complete::tests::relations::cancel_inverse_query_teaches_the_flip ... ok
test native::capture_complete::tests::relations::cancel_closed_source_links_only_without_disabling ... ok
test native::capture_complete::tests::records::update_field_assistance_uses_current_values_without_legacy_prompts ... ok
test native::capture_complete::tests::relations::cancel_project_source_takes_residents_and_open_subprojects_with_it ... ok
test native::capture_complete::tests::relations::cancel_overlay_marks_rows_and_reports_cancels_for_to_owner ... ok
test native::capture_complete::tests::relations::cancel_hidden_overlay_stays_out_but_typed_match_shows_state ... ok
test native::capture_complete::tests::relations::a_new_label_asks_for_a_sentence_and_offers_the_closest_label ... ok
test native::capture_complete::tests::relations::complete_and_cancel_cues_coexist_when_both_policies_are_configured ... ok
test native::capture_complete::tests::relations::cancel_recurring_source_disables_cancel_rows ... ok
test native::capture_complete::tests::relations::close_after_reads_each_linked_note_once_and_skips_unrelated_queries ... ok
test native::capture_complete::tests::records::trailing_sigils_inside_record_values_stay_record_values ... ok
test native::capture_complete::tests::relations::complete_overlay_marks_rows_and_reports_source_consequence ... ok
test native::capture_complete::tests::relations::a_successor_label_never_offers_a_task_that_an_agent_has ... ok
test native::capture_complete::tests::relations::dependency_and_blocked_candidates_carry_plain_link ... ok
test native::capture_complete::tests::marks::warm_cold_and_no_cache_outputs_are_byte_identical_and_read_only_writes_nothing ... ok
test native::capture_complete::tests::relations::linked_task_rows_carry_their_labels_sentence ... ok
test native::capture_complete::tests::relations::complete_project_and_closed_sources_only_report_link_effects ... ok
test native::capture_complete::tests::relations::label_rows_carry_their_sentence_or_say_it_is_missing ... ok
test native::capture_complete::tests::relations::hidden_moving_label_still_estimates_when_typed ... ok
test native::capture_complete::tests::relations::moving_estimate_reads_no_notes_beyond_the_cue_endpoints ... ok
test native::capture_complete::tests::relations::parent_picker_reports_typed_relation_direction_and_target_text ... ok
test native::capture_complete::tests::relations::complete_from_direction_hints_inverses_and_disables_refused_rows ... ok
test native::capture_complete::tests::relations::configured_labels_say_when_they_have_no_sentence ... ok
test native::capture_complete::tests::relations::relation_human_render_names_the_tie ... ok
test native::capture_complete::tests::relations::relation_closed_query_ranks_by_score_then_date ... ok
test native::capture_complete::tests::relations::relation_closed_tasks_order_newest_close_first_and_carry_wire_fields ... ok
test native::capture_complete::tests::relations::relation_from_closed_admits_editable_living_and_omits_archives ... ok
test native::capture_complete::tests::relations::relation_label_leading_and_dependency_tail_keep_narrow_ranges ... ok
test native::capture_complete::tests::relations::relation_candidates_carry_dependency_tie_in_both_directions ... ok
test native::capture_complete::tests::relations::relation_pools_follow_directional_tiers_and_editability ... ok
test native::capture_complete::tests::home_expand::worked_query_table_matches_every_cell ... ok
test native::capture_complete::tests::relations::relation_shell_groups_are_directional_and_skip_guarded_rows ... ok
test native::capture_complete::tests::relations::relation_label_double_pipe_keeps_pipes_and_reports_one_off ... ok
test native::capture_complete::tests::route_scopes::album_accept_opens_record_target_after_slash ... ok
test native::capture_complete::tests::relations::relation_flagless_and_open_first_omit_closed_wire_fields ... ok
test native::capture_complete::tests::route_scopes::album_scope_lists_record_rows_with_header ... ok
test native::capture_complete::tests::route_scopes::album_scope_ranks_shared_prefix_and_segment ... ok
test native::capture_complete::tests::relations::relation_target_replacement_stops_before_an_existing_label ... ok
test native::capture_complete::tests::relations::moving_estimate_reports_zero_without_promising_a_move ... ok
test native::capture_complete::tests::route_scopes::digit_followed_by_digit_stays_an_ordinary_route ... ok
test native::capture_complete::tests::route_scopes::empty_domain_returns_route_scope_with_zero_rows ... ok
test native::capture_complete::tests::route_scopes::caret_inside_token_or_unparseable_destination_never_expands ... ok
test native::capture_complete::tests::route_scopes::bare_scope_digit_never_expands_but_rows_carry_accelerators ... ok
test native::capture_complete::tests::route_scopes::album_segment_and_prefix_queries_expand_to_the_record_route ... ok
test native::capture_complete::tests::route_scopes::dot_alias_reaches_the_scope_and_pasted_dot_stays_literal ... ok
test native::capture_complete::tests::route_scopes::empty_match_set_is_not_an_error ... ok
test native::capture_complete::tests::relations::relation_label_completions_carry_relation_and_owner ... ok
test native::capture_complete::tests::route_scopes::exact_stem_that_prefixes_another_stem_stays_a_menu ... ok
test native::capture_complete::tests::relations::open_first_and_closed_history_modes_cover_dependency_relation_and_task_link_pickers ... ok
test native::capture_complete::tests::relations::relation_target_contexts_use_directional_markers_and_owner_links ... ok
test native::capture_complete::tests::route_scopes::notebook_prefix_expands_with_overtype ... ok
test native::capture_complete::tests::route_scopes::expansion_is_off_unless_configured_unique ... ok
test native::capture_complete::tests::relations::relation_label_suggestions_count_links_and_put_typed_spelling_first ... ok
test native::capture_complete::tests::route_scopes::overtype_starts_after_the_leftmost_matching_segment ... ok
test native::capture_complete::tests::relations::successor_labels_offer_and_explain_inverse_and_released_targets ... ok
test native::capture_complete::tests::relations::an_agent_wait_label_says_when_the_agent_starts ... ok
test native::capture_complete::tests::relations::moving_estimate_skips_refused_closed_and_nonmoving_cues ... ok
test native::capture_complete::tests::route_scopes::notebook_segment_match_overtypes_the_rest_of_its_segment ... ok
test native::capture_complete::tests::route_scopes::prose_accept_opens_section_menu_after_hash ... ok
test native::capture_complete::tests::route_scopes::prose_prefix_expands_to_the_section_menu ... ok
test native::capture_complete::tests::route_scopes::notebook_scope_lists_nested_notebooks ... ok
test native::capture_complete::tests::route_scopes::ranking_tiers_keep_scan_order_inside_each_tier ... ok
test native::capture_complete::tests::route_scopes::unconfigured_digit_keeps_unscoped_ranking ... ok
test native::capture_complete::tests::routes_tasks::double_at_offers_only_destinations_never_a_template_candidate ... ok
test native::capture_complete::tests::routes_tasks::notebook_create_row_keeps_typed_capitals ... ok
test native::capture_complete::tests::route_scopes::prose_scope_lists_root_prose_and_legacy_article ... ok
test native::capture_complete::tests::route_scopes::trailing_album_scope_still_answers_from_the_album_domain ... ok
test native::capture_complete::tests::routes_tasks::notebook_duplicate_headings_are_refused_rows ... ok
test native::capture_complete::tests::route_scopes::shared_album_prefix_stays_a_menu ... ok
test native::capture_complete::tests::route_scopes::uniqueness_is_proved_against_the_full_domain_not_the_rows ... ok
test native::capture_complete::tests::route_scopes::hidden_competitor_beyond_visible_rows_blocks_expansion ... ok
test native::capture_complete::tests::routes_tasks::notebook_note_duplicate_ids_are_disabled ... ok
test native::capture_complete::tests::routes_tasks::notebook_sections_list_h2_only_in_document_order ... ok
test native::capture_complete::tests::routes_tasks::notebook_section_completion_keeps_block_id_suffix_range ... ok
test native::capture_complete::tests::routes_tasks::route_completion_lists_every_target_for_an_empty_query ... ok
test native::capture_complete::tests::routes_tasks::route_completion_offers_notebook_rows_after_projects_with_breadcrumb ... ok
test native::capture_complete::tests::routes_tasks::route_completion_matches_aliases_with_canonical_replacement_after_prefix ... ok
test native::capture_complete::tests::routes_tasks::notebook_block_ids_mark_notebook_kind_and_avoid_all_ids ... ok
test native::capture_complete::tests::routes_tasks::section_completion_on_a_list_header_with_bullets ... ok
test native::capture_complete::tests::routes_tasks::route_completion_ranks_prefix_matches_before_substring_matches ... ok
test native::capture_complete::tests::routes_tasks::section_completion_on_a_missing_note_is_an_empty_success ... ok
test native::capture_complete::tests::routes_tasks::section_completion_lists_headings_of_the_resolved_route ... ok
test native::capture_complete::tests::routes_tasks::pomodoro_block_id_completion_only_offers_tasks_with_a_block_id ... ok
test native::capture_complete::tests::routes_tasks::section_completion_partial_quoted_query_covers_the_literal ... ok
test native::capture_complete::tests::routes_tasks::shell_completion_preserves_quoted_section_replacement ... ok
test native::capture_complete::tests::routes_tasks::notebook_section_create_row_for_unrelated_slug_and_near_miss ... ok
test native::capture_complete::tests::route_scopes::lone_notebook_header_expands_wherever_it_sits_in_the_draft ... ok
test native::capture_complete::tests::route_scopes::rows_that_continue_into_a_menu_never_overtype ... ok
test native::capture_complete::tests::routes_tasks::reference_route_completion_hides_inboxes_only_for_empty_query ... ok
test native::capture_complete::tests::routes_tasks::section_completion_quote_leading_titles_use_exact_fallback ... ok
test native::capture_complete::tests::route_scopes::trailing_scope_expands_at_the_item_end ... ok
test native::capture_complete::tests::routes_tasks::section_completion_round_trips_slug_and_quoted_replacements ... ok
test native::capture_complete::tests::snooze::new_task_past_snooze_time_teaches_schedule ... ok
test native::capture_complete::tests::snooze::event_ends_then_relative_then_used_times_are_deduplicated_in_order ... ok
test native::capture_complete::tests::routes_tasks::sub_bullet_task_completion_reports_full_task_metadata ... ok
test native::capture_complete::tests::routes_tasks::template_completion_still_completes_markers_in_the_definition ... ok
test native::capture_complete::tests::snooze::missing_daily_note_still_offers_valid_relative_times ... ok
test native::capture_complete::tests::routes_tasks::notebook_note_bullets_offer_idd_first_then_idless ... ok
test native::capture_complete::tests::snooze::snooze_candidates_are_disabled_for_a_completed_target ... ok
test native::capture_complete::tests::snooze::relative_suggestions_near_midnight_drop_overflow_and_nonfuture_rows ... ok
test native::capture_complete::tests::snooze::new_task_snooze_menu_offers_enabled_full_token_replacements ... ok
test native::capture_complete::tests::snooze::typed_clock_values_are_normalized_and_invalid_values_share_capture_copy ... ok
test native::capture_complete::tests::task_links::task_link_completion_keeps_candidates_when_the_day_file_is_missing ... ok
test native::capture_complete::tests::relations::moving_labels_estimate_dependents_from_the_source_blocks_line ... ok
test native::capture_complete::tests::task_links::task_link_completion_lists_worked_example_in_canonical_order ... ok
test native::capture_complete::tests::routes_tasks::template_rows_and_placeholders_do_not_open_route_completion ... ok
test native::capture_complete::tests::task_links::task_link_completion_pins_json_shape_and_omissions ... ok
test native::capture_complete::tests::snooze::typed_prefix_filters_candidates_without_changing_their_group_order ... ok
test native::capture_complete::tests::task_links::task_link_completion_scopes_to_the_batch_second_item ... ok
test native::capture_complete::tests::task_links::task_link_human_rows_name_queues_and_missing_ids ... ok
test native::capture_complete::tests::task_tags::a_configured_accelerator_beats_a_shared_prefix ... ok
test native::capture_complete::tests::routes_tasks::shell_route_completion_hides_inboxes_for_an_empty_reference_query ... ok
test native::capture_complete::tests::task_links::task_link_completion_queries_cover_the_sigil_and_rank ... ok
test native::capture_complete::tests::task_tags::disabled_rows_never_expand_but_still_compete ... ok
test native::capture_complete::tests::task_tags::disabled_rows_explain_shape_and_conflict_refusals ... ok
test native::capture_complete::tests::task_tags::leading_edge_and_colon_typo_tokens_expand_over_the_whole_token ... ok
test native::capture_complete::tests::task_tags::existing_task_seed_catalog_expands_each_unique_match ... ok
test native::capture_complete::tests::task_tags::rows_carry_the_catalog_fields ... ok
test native::capture_complete::tests::task_tags::expansion_needs_the_caret_at_the_token_end ... ok
test native::capture_complete::tests::snooze::deduplicated_event_row_keeps_relative_aliases ... ok
test native::capture_complete::tests::task_tags::existing_task_configured_accelerator_and_nested_segments_expand ... ok
test native::capture_complete::tests::task_tags::initial_selection_is_none_for_empty_exact_or_all_disabled_menus ... ok
test native::capture_complete::tests::work_log::inline_bullet_and_past_summaries_replace_only_the_entry_text ... ok
test native::capture_complete::tests::routes_tasks::reference_route_completion_hides_inboxes_beside_a_listen_directive ... ok
test native::capture_complete::tests::work_log::work_log_completion_caps_at_eight_rows ... ok
test native::capture_complete::tests::task_tags::existing_task_ineligible_shapes_never_expand ... ok
test native::capture_complete::tests::work_log::work_log_completion_drops_the_exact_current_summary ... ok
test native::capture_complete::tests::work_log::work_log_completion_ignores_summaries_with_wikilinks ... ok
test native::capture_complete::tests::task_tags::vocabulary_drift_fails_safe_to_the_menu ... ok
test native::capture_complete::tests::work_log::work_log_completion_waits_for_two_typed_characters ... ok
test native::capture_complete::tests::work_log::work_log_completion_queries_only_text_before_the_cursor ... ok
test native::capture_complete::tests::work_log::work_log_completion_uses_recent_work_phrases_without_selection ... ok
test native::capture_complete::tests::task_tags::nested_tags_expand_on_slash_and_dash_segments ... ok
test native::capture_dependency_tasks::tests::closed_picker_order_is_score_then_hidden_then_date ... ok
test native::capture_complete::tests::task_tags::rows_underline_the_claimed_letter_or_shortest_proving_query ... ok
test native::capture_complete::tests::task_tags::existing_task_leading_edge_colon_typo_and_multi_tag_runs_expand ... ok
test native::capture_dependency_tasks::tests::closed_on_prefers_completion_for_done_and_cancelled_otherwise ... ok
test native::capture_dependency_tasks::tests::dated_rows_come_before_undated_newest_first ... ok
test native::capture_complete::tests::task_tags::every_tag_prefix_spelling_opens_the_tags_menu_over_the_whole_token ... ok
test native::capture_dependency_tasks::tests::catalog_covers_every_task_bearing_note_kind ... ok
test native::capture_dependency_tasks::tests::hidden_tasks_detect_only_the_exact_tag ... ok
test native::capture_dependency_tasks::tests::closed_at_is_read_only_beside_its_close_date ... ok
test native::capture_dependency_tasks::tests::completed_history_ranks_by_score_and_trails_only_on_ties ... ok
test native::capture_dependency_tasks::tests::quoted_locator_round_trips_through_replacement ... ok
test native::capture_dependency_tasks::tests::interleaved_names_walk_in_sorted_order ... ok
test native::capture_dependency_tasks::tests::same_day_closes_order_by_closed_at_newest_first ... ok
test native::capture_dependency_tasks::tests::ties_break_by_note_path_then_line ... ok
test native::capture_dependency_tasks::tests::open_only_discovery_never_enters_done_archive ... ok
test native::capture_complete::tests::task_tags::existing_task_non_expansion_guards_match_new_tasks ... ok
test native::capture_dependency_tasks::tests::vault_note_paths_skips_album_tracks ... ok
test native::capture_dependency_tasks::tests::ranking_shares_the_tiered_matcher_vectors ... ok
test native::capture_dependency_tasks::tests::groups_follow_the_picker_sections ... ok
test native::capture_link_tasks::tests::ranker_matches_caret_address_queries ... ok
test native::capture_link_tasks::tests::excludes_closed_unknown_terminal_untyped_and_unroutable ... ok
test native::capture_link_tasks::tests::pulls_forward_only_for_a_single_future_scheduled_field ... ok
test native::capture_complete::tests::work_log::work_log_percent_opens_the_directive_menu ... ok
test native::capture_link_tasks::tests::ranker_orders_by_tier_sum_then_canonical_order ... ok
test native::capture_dependency_tasks::tests::empty_query_orders_same_note_lanes_history ... ok
test native::capture_dependency_tasks::tests::unique_basename_resolves_before_ambiguous_paths ... ok
test native::capture_link_tasks::tests::ranker_passes_the_dependency_contract_dk_vectors ... ok
test native::capture_complete::tests::routes_tasks::three_component_marker_keeps_route_and_task_contexts ... ok
test native::capture_related::tests::agent_links_are_identity_not_title ... ok
test native::capture_dependency_tasks::tests::dependency_task_facts_are_warm_equivalent_and_binary_scoped ... ok
test native::capture_complete::tests::task_tags::unlisted_built_ins_compete_but_never_expand ... ok
test native::capture_link_tasks::tests::ranker_matches_the_worked_example_queries ... ok
test native::capture_link_tasks::tests::worked_example_lists_eight_rows_in_canonical_order ... ok
test native::capture_related::tests::cosine_is_symmetric_on_identical_titles ... ok
test native::capture_link_tasks::tests::warns_for_unreadable_notes_and_keeps_other_candidates ... ok
test native::capture_link_tasks::tests::suggestions_avoid_used_ids_including_non_task_anchors ... ok
test native::capture_related::tests::archive_candidates_follow_resolved_source_after_rename ... ok
test native::capture_link_tasks::tests::warns_when_the_pomodoros_section_is_missing ... ok
test native::capture_link_tasks::tests::warns_when_the_day_file_is_missing_but_lists_tasks ... ok
test native::capture_dependency_tasks::tests::dependency_graph_scales_linearly_from_n_to_4n ... ok
test native::capture_link_tasks::tests::lean_scan_serves_bodies_from_the_snapshot_with_zero_direct_opens ... ok
test native::capture_related::tests::record_near_title_match_carries_scope_and_add_to ... ok
test native::capture_related::tests::record_only_draft_skips_the_task_corpus ... ok
test native::capture_related::tests::record_number_guard_never_reports_duplicate ... ok
test native::capture_related::tests::record_unrelated_title_has_no_rows ... ok
test native::capture_related::tests::same_title_normalization_strips_punctuation_and_tags ... ok
test native::capture_related::tests::record_update_items_have_no_rows ... ok
test native::capture_related::tests::stopwords_stay_sorted_for_binary_search ... ok
test native::capture_related::tests::archive_closed_window_respects_mtime ... ok
test native::capture_complete::tests::task_tags::enabled_rows_reparse_clean_and_disabled_rows_reparse_with_an_error ... ok
test native::capture_related::tests::tokenizer_records_display_spans ... ok
test native::capture_related::tests::tokenizer_table_covers_bob_aware_cases ... ok
test native::capture_related::tests::ordering_prefers_band_then_open_then_status ... ok
test native::capture_task_wikilinks::tests::at_sigil_in_query_stays_wikilink_task ... ok
test native::capture_task_wikilinks::tests::closed_token_covers_caret_through_end_of_closer ... ok
test native::capture_related::tests::excludes_gtd_checklist_and_closed_recurring_rows ... ok
test native::capture_task_wikilinks::tests::crlf_draft_keeps_byte_offsets ... ok
test native::capture_task_wikilinks::tests::closed_token_covers_closer ... ok
test native::capture_task_wikilinks::tests::inside_wikilink_is_protected ... ok
test native::capture_task_wikilinks::tests::mid_word_caret_does_not_swallow_following_text ... ok
test native::capture_task_wikilinks::tests::mid_word_never_triggers ... ok
test native::capture_related::tests::merge_in_sources_are_linked_and_relate_actions_anchor_before_the_arrow ... ok
test native::capture_related::tests::notebook_notes_have_no_similar_band_while_mixed_drafts_keep_task_rows ... ok
test native::capture_task_wikilinks::tests::opener_at_line_start ... ok
test native::capture_task_wikilinks::tests::multibyte_prefix_uses_byte_offsets ... ok
test native::capture_task_wikilinks::tests::opener_after_space ... ok
test native::capture_task_wikilinks::tests::prose_keeps_the_token_rules ... ok
test native::capture_task_wikilinks::tests::prose_rejects_cursor_off_a_char_boundary ... ok
test native::capture_task_wikilinks::tests::prose_opens_where_capture_grammar_suppresses ... ok
test native::capture_task_wikilinks::tests::triple_paren_never_triggers ... ok
test native::capture_task_wikilinks::tests::prose_trigger_vectors_match ... ok
test native::capture_task_wikilinks::tests::whole_item_actions_request_no_field ... ok
test native::capture_task_wikilinks::tests::work_log_child_is_not_a_field ... ok
test native::capture_task_wikilinks::tests::forbidden_query_chars_reject_the_field ... ok
test native::capture_related::tests::draft_related_shares_agent_notes_across_items_and_omits_closed_and_record_marks ... ok
test native::task_link_marks::tests::a_minute_changes_no_byte_of_a_working_run ... ok
test native::capture_task_wikilinks::tests::unclosed_token_stops_before_punctuation_and_preserves_suffix ... ok
test native::task_link_marks::tests::an_edit_never_answers_with_the_marks_of_the_text_before_it ... ok
test native::task_link_marks::tests::a_full_row_wears_every_mark_of_its_surface ... ok
test native::task_link_marks::tests::the_catalog_is_in_draw_order_and_explains_what_it_leaves_out ... ok
test native::task_link_marks::tests::rows_share_one_read_of_each_agent_note ... ok
test native::vault_cache::tests::subset_lenient_retains_unrequested_entries_and_avoids_rewrites ... ok
test native::capture_related::tests::band_edges_and_short_query_rules ... ok
test native::capture_related::tests::closed_window_includes_30_days_and_excludes_31 ... ok
test native::capture_related::tests::warm_discover_reuses_snapshot_bodies_and_cached_census ... ok
test native::capture_complete::tests::task_tags::seed_catalog_expands_each_tag_as_soon_as_it_is_unique ... ok
test native::capture_related::tests::scorer_pairs_from_research ... ok
test native::capture_related::tests::numbers_that_differ_cap_duplicates_at_similar ... ok
test native::capture_complete::tests::task_tags::notes_on_an_existing_task_keep_the_tags_menu_open ... ok
test native::task_link_marks::tests::every_vector_gets_its_marks ... ok
test native::capture_related::tests::synthetic_vault_query_hits_same_title_without_a_wall_clock_gate ... ok
test native::capture_complete::tests::home_scopes::every_home_accelerator_expands_to_its_own_row ... ok
test native::capture_task_wikilinks::tests::task_spans_cover_exactly_the_completion_fields ... ok
test native::capture_task_wikilinks::vectors_tests::vectors_match_candidates_and_link_targets ... ok
test native::capture_related::tests::synthetic_vault_draft_contract_stays_one_item ... ok
test native::capture_complete::tests::before_recipe::a_recipe_does_not_change_the_menu_before_it ... ok

failures:

---- native::capture_complete::tests::marks::all_capture_complete_task_pickers_attach_agent_marks_and_strip_links stdout ----

thread 'native::capture_complete::tests::marks::all_capture_complete_task_pickers_attach_agent_marks_and_strip_links' (1153358) panicked at src/native/capture_complete/tests/marks.rs:278:28:
missing candidate ^done-task in {"candidates":[{"block_id":"fix","block_id_suggestions":[],"depth":0,"group":"in_progress","hidden":false,"line":6,"locator":"work","marks":[{"badge":"dot","glyph":"robot","hue":"orange","kind":"agent","label":"sase-281 · Running on apollo · since 09:10","order":40,"place":"after","text":"@apollo","then":{"at":"2026-11-02T09:45:00.001+00:00","badge":"dashed","label":"sase-281 · Checking apollo · last seen 09:20"}}],"note_path":"work.md","ref":"6:093dd8ce","replacement":"~~work:fix","requires_block_id":false,"section":"Tasks","status_name":"In Progress","status_symbol":"/","status_type":"IN_PROGRESS","text":"Fix parser"},{"block_id":"fix-peer","block_id_suggestions":[],"depth":0,"group":"next","hidden":false,"line":7,"locator":"work","marks":[{"badge":"dot","glyph":"robot","hue":"orange","kind":"agent","label":"sase-281 · Running on apollo · since 09:10","order":40,"place":"after","text":"@apollo","then":{"at":"2026-11-02T09:45:00.001+00:00","badge":"dashed","label":"sase-281 · Checking apollo · last seen 09:20"}}],"note_path":"work.md","ref":"7:bab75d9e","replacement":"~~work:fix-peer","requires_block_id":false,"section":"Tasks","status_name":"Next","status_symbol":"*","status_type":"ON_HOLD","text":"Fix parser follow-up"},{"block_id":"schema","block_id_suggestions":[],"depth":0,"group":"next","hidden":false,"line":8,"locator":"work","marks":[{"badge":"ask","glyph":"robot","hue":"blue","kind":"agent","label":"sase-282 · Needs you · athena · waiting on schema decision","order":40,"place":"after","style":"pill","text":"@athena","tone":"accent"}],"note_path":"work.md","ref":"8:f91f1a0b","replacement":"~~work:schema","requires_block_id":false,"section":"Tasks","status_name":"Next","status_symbol":"*","status_type":"ON_HOLD","text":"Ship schema"},{"block_id":"arch-task","block_id_suggestions":[],"depth":0,"disabled_reason":"read-only note","group":"completed","hidden":false,"line":4,"locator":"work_done","note_path":"done/work_done.md","ref":"4:d1f9ab4d","replacement":"","requires_block_id":false,"section":null,"status_name":"Done","status_symbol":"x","status_type":"DONE","text":"Archived linked task"},{"block_id":"armed","block_id_suggestions":[],"depth":0,"group":"open","hidden":false,"line":9,"locator":"work","marks":[{"hue":"orange","kind":"agent","label":"Armed for SASE dispatch · will run on apollo (default machine)","order":40,"place":"after","text":"@apollo"}],"note_path":"work.md","ref":"9:a665e83d","replacement":"~~work:armed","requires_block_id":false,"section":"Tasks","status_name":"Ready","status_symbol":" ","status_type":"TODO","text":"Armed default task #agent"},{"block_id":"blocked-armed","block_id_suggestions":[],"depth":0,"group":"open","hidden":false,"line":10,"locator":"work","marks":[{"hue":"blue","kind":"agent","label":"Armed for SASE dispatch · will run on athena once unblocked","order":40,"place":"after","text":"@athena"}],"note_path":"work.md","ref":"10:5e70279d","replacement":"~~work:blocked-armed","requires_block_id":false,"section":"Tasks","status_name":"Blocked","status_symbol":"?","status_type":"ON_HOLD","text":"Blocked armed task #agent"},{"block_id":"unknown-mach","block_id_suggestions":[],"depth":0,"group":"open","hidden":false,"line":14,"locator":"work","marks":[{"kind":"agent","label":"Armed for SASE dispatch · unknown machine \"mars\", fix the name on the sase block","order":40,"place":"after","text":"@mars","text_warning":true}],"note_path":"work.md","ref":"14:26bc8f53","replacement":"~~work:unknown-mach","requires_block_id":false,"section":"Tasks","status_name":"Ready","status_symbol":" ","status_type":"TODO","text":"Unknown machine task #agent"},{"block_id":"broken-recipe","block_id_suggestions":[],"depth":0,"group":"open","hidden":false,"line":18,"locator":"work","note_path":"work.md","ref":"18:d7a4801c","replacement":"~~work:broken-recipe","requires_block_id":false,"section":"Tasks","status_name":"Ready","status_symbol":" ","status_type":"TODO","text":"Broken recipe task #agent"},{"block_id":"plain","block_id_suggestions":[],"depth":0,"group":"open","hidden":false,"line":22,"locator":"work","note_path":"work.md","ref":"22:380336c3","replacement":"~~work:plain","requires_block_id":false,"section":"Tasks","status_name":"Ready","status_symbol":" ","status_type":"TODO","text":"Plain task"}],"context":"relation_from","cursor":12,"grammar":65,"ok":true,"owner":{"kind":"new_task","text":"Follow up"},"query":"","replacement":{"end":12,"start":10},"schema_version":1}
note: run with `RUST_BACKTRACE=1` environment variable to display a backtrace

---- native::capture_complete::tests::marks::warm_cache_opens_zero_agent_notes_and_edit_refreshes_complete_and_related stdout ----

thread 'native::capture_complete::tests::marks::warm_cache_opens_zero_agent_notes_and_edit_refreshes_complete_and_related' (1153366) panicked at src/native/capture_complete/tests/marks.rs:748:5:
assertion `left == right` failed
  left: 3
 right: 0


failures:
    native::capture_complete::tests::marks::all_capture_complete_task_pickers_attach_agent_marks_and_strip_links
    native::capture_complete::tests::marks::warm_cache_opens_zero_agent_notes_and_edit_refreshes_complete_and_related

test result: FAILED. 502 passed; 2 failed; 0 ignored; 0 measured; 11224 filtered out; finished in 2.39s

error: test failed, to rerun pass `--lib`

