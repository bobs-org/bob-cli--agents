# Chat History - ace-run (bob-cli-tr.3--mon)

- **TIMESTAMP:** 2026-12-03 12:03:44 EST
- **MODEL:** codex/gpt-6-luna
- **AGENT:** bob-cli-tr.3--mon

## Prompt

sase monitor start --command 'cargo build --manifest-path /home/bryan/.local/state/sase/workspaces/bobs-org/bob-cli/bob-cli_21/Cargo.toml --bin bob &&\nBOB_BIN=/home/bryan/.local/state/sase/workspaces/bobs-org/bob-cli/bob-cli_21/target/debug/bob BOB_CLI_DIR=/home/bryan/.local/state/sase/workspaces/bobs-org/bob-cli/bob-cli_21 python3 Scripts/generate-agenda-day-ribbon-start-now-fixture.py &&\njust portable-check &&\njust docs-check &&\npython3 - <<\'PY\'\nfrom pathlib import Path\nimport shlex\nimport shutil\nimport subprocess\nimport uuid\n\nsource = Path.cwd().resolve()\nremote_root = f"/tmp/bob-mac-capture-typecheck-{uuid.uuid4().hex}"\nif not shutil.which("rsync"):\n    print("Mac scratch typecheck skipped: rsync is unavailable.")\nelse:\n    copied = subprocess.run([\n        "rsync", "--archive", "--exclude=.git", "--exclude=.build",\n        f"{source}/", f"mac:{remote_root}/"\n    ])\n    if copied.returncode == 255:\n        print("Mac scratch typecheck skipped: Mac SSH is unavailable.")\n    elif copied.returncode:\n        raise SystemExit(copied.returncode)\n    else:\n        remote_command = (\n            f"cd {shlex.quote(remote_root)} && "\n            "./Scripts/bundle.sh && just typecheck-tests"\n        )\n        try:\n            checked = subprocess.run([\n                "ssh", "mac", "zsh", "-lc", remote_command\n            ])\n            if checked.returncode == 255:\n                print("Mac scratch typecheck skipped: Mac SSH became unavailable.")\n            elif checked.returncode:\n                raise SystemExit(checked.returncode)\n        finally:\n            subprocess.run([\n                "ssh", "mac", "python3", "-c",\n                "import shutil,sys; shutil.rmtree(sys.argv[1], ignore_errors=True)",\n                remote_root\n            ], check=False, stdout=subprocess.DEVNULL, stderr=subprocess.DEVNULL)\nPY\nScripts/macos-ci-check' --reason 'Build current bob, generate the pinned start-now fixture, and run all required Mac Capture gates before finishing bob-cli-tr.3'

## Response

sase tool run a800f27122742371ee6ce5bc56734c80
   Compiling proc-macro2 v1.0.106
   Compiling unicode-ident v1.0.24
   Compiling quote v1.0.45
   Compiling cfg-if v1.0.4
   Compiling siphasher v1.0.4
   Compiling typenum v1.20.1
   Compiling stable_deref_trait v1.2.1
   Compiling version_check v0.9.5
   Compiling libc v0.2.186
   Compiling fastrand v2.5.0
   Compiling smallvec v1.15.2
   Compiling memchr v2.8.1
   Compiling bitflags v2.12.1
   Compiling parking_lot_core v0.9.12
   Compiling autocfg v1.5.1
   Compiling serde_core v1.0.228
   Compiling litemap v0.8.3
   Compiling writeable v0.6.4
   Compiling scopeguard v1.2.0
   Compiling new_debug_unreachable v1.0.6
   Compiling shlex v2.0.1
   Compiling equivalent v1.0.2
   Compiling foldhash v0.2.0
   Compiling phf_shared v0.14.0
   Compiling allocator-api2 v0.2.21
   Compiling lock_api v0.4.14
   Compiling generic-array v0.14.7
   Compiling num-traits v0.2.19
   Compiling utf8_iter v1.0.4
   Compiling itoa v1.0.18
   Compiling precomputed-hash v0.1.1
   Compiling icu_normalizer_data v2.3.0
   Compiling crc32fast v1.5.0
   Compiling simd-adler32 v0.3.9
   Compiling icu_properties_data v2.3.0
   Compiling find-msvc-tools v0.1.9
   Compiling adler2 v2.0.1
   Compiling rand_core v0.10.1
   Compiling getrandom v0.4.2
   Compiling utf8parse v0.2.2
   Compiling serde v1.0.228
   Compiling log v0.4.30
   Compiling phf_generator v0.14.0
   Compiling hashbrown v0.17.1
   Compiling cc v1.2.63
   Compiling is_terminal_polyfill v1.70.2
   Compiling miniz_oxide v0.8.9
   Compiling anstyle-parse v1.0.0
   Compiling hybrid-array v0.4.12
   Compiling dtoa v1.0.11
   Compiling phf_codegen v0.14.0
   Compiling anstyle-query v1.1.5
   Compiling colorchoice v1.0.5
   Compiling anstyle v1.0.14
   Compiling cpufeatures v0.3.0
   Compiling tinyvec_macros v0.1.1
   Compiling crypto-common v0.1.7
   Compiling block-padding v0.3.3
   Compiling block-buffer v0.10.4
   Compiling dtoa-short v0.3.5
   Compiling flate2 v1.1.9
   Compiling rquickjs-sys v0.12.1
   Compiling tendril v0.5.1
   Compiling zmij v1.0.21
   Compiling clap_lex v1.1.0
   Compiling weezl v0.1.12
   Compiling rustix v1.1.5
   Compiling strsim v0.11.1
   Compiling thiserror v2.0.18
   Compiling tinyvec v1.11.0
   Compiling anstream v1.0.0
   Compiling parking_lot v0.12.5
   Compiling syn v3.0.6
   Compiling syn v2.0.117
   Compiling string_cache_codegen v0.11.2
   Compiling inout v0.1.4
   Compiling digest v0.10.7
   Compiling unicode-width v0.2.3
   Compiling cpufeatures v0.2.17
   Compiling chacha20 v0.10.2
   Compiling block-buffer v0.12.0
   Compiling crypto-common v0.2.2
   Compiling indexmap v2.14.0
   Compiling web_atoms v0.3.0
   Compiling unicode-normalization v0.1.25
   Compiling cipher v0.4.4
   Compiling string_cache v0.11.0
   Compiling fdeflate v0.3.7
   Compiling clap_builder v4.6.7
   Compiling getopts v0.2.24
   Compiling aho-corasick v1.1.4
   Compiling nom v8.0.0
   Compiling phf_shared v0.12.1
   Compiling servo_arc v0.5.0
   Compiling iana-time-zone v0.1.65
   Compiling linux-raw-sys v0.12.1
   Compiling quick-error v2.0.1
   Compiling chrono-tz v0.10.4
   Compiling zune-core v0.5.3
   Compiling const-oid v0.10.2
   Compiling serde_json v1.0.150
   Compiling regex-syntax v0.8.10
   Compiling pxfm v0.1.30
   Compiling percent-encoding v2.3.2
   Compiling byteorder-lite v0.1.0
   Compiling phf_macros v0.14.0
   Compiling serde_derive v1.0.228
   Compiling derive_more-impl v2.1.1
   Compiling thiserror-impl v2.0.18
   Compiling phf v0.14.0
   Compiling unicode-bidi v0.3.18
   Compiling synstructure v0.14.0
   Compiling zerovec-derive v0.11.6
   Compiling displaydoc v0.2.7
   Compiling cssparser-macros v0.7.1
   Compiling derive_more v2.1.1
   Compiling bytecount v0.6.9
   Compiling pulldown-cmark v0.13.6
   Compiling unicode-properties v0.1.4
   Compiling color_quant v1.1.0
   Compiling rustc-hash v2.1.3
   Compiling image-webp v0.2.4
   Compiling cssparser v0.38.0
   Compiling clap v4.6.7
   Compiling form_urlencoded v1.2.2
   Compiling digest v0.11.3
   Compiling zerofrom-derive v0.1.8
   Compiling yoke-derive v0.8.4
   Compiling stringprep v0.1.5
   Compiling gif v0.14.2
   Compiling zune-jpeg v0.5.15
   Compiling zerofrom v0.1.8
   Compiling nom_locate v5.0.0
   Compiling png v0.18.1
   Compiling phf v0.12.1
   Compiling markup5ever v0.40.0
   Compiling selectors v0.41.0
   Compiling aes v0.8.4
   Compiling cbc v0.1.2
   Compiling chrono v0.4.44
   Compiling yoke v0.8.3
   Compiling ecb v0.1.2
   Compiling rand v0.10.1
   Compiling moxcms v0.8.1
   Compiling html5ever v0.40.1
   Compiling sha2 v0.10.9
   Compiling md-5 v0.10.6
   Compiling zerovec v0.11.8
   Compiling zerotrie v0.2.5
   Compiling encoding_rs v0.8.35
   Compiling ttf-parser v0.25.1
   Compiling unsafe-libyaml v0.2.11
   Compiling once_cell v1.21.4
   Compiling ryu v1.0.23
   Compiling rangemap v1.7.1
   Compiling unicase v2.10.0
   Compiling rquickjs-core v0.12.1
   Compiling is_executable v1.0.6
   Compiling bytemuck v1.25.2
   Compiling pulldown-cmark-escape v0.11.0
   Compiling tinystr v0.8.4
   Compiling potential_utf v0.1.6
   Compiling ego-tree v0.11.1
   Compiling serde_yaml v0.9.34+deprecated
   Compiling clap_complete v4.6.11
   Compiling sha2 v0.11.0
   Compiling fs2 v0.4.3
   Compiling regex-automata v0.4.14
   Compiling roxmltree v0.21.2
   Compiling icu_locale_core v2.3.0
   Compiling tempfile v3.27.0
   Compiling lopdf v0.40.0
   Compiling icu_collections v2.3.0
   Compiling scraper v0.29.0
   Compiling image v0.25.10
   Compiling base64 v0.22.1
   Compiling similar v2.7.0
   Compiling bob-obsidian-assets v0.1.0 (/home/bryan/.local/state/sase/workspaces/bobs-org/bob-cli/bob-cli_21/crates/bob-obsidian-assets)
   Compiling hex v0.4.3
   Compiling glob v0.3.4
   Compiling icu_provider v2.3.1
   Compiling rquickjs v0.12.1
   Compiling icu_properties v2.3.0
   Compiling icu_normalizer v2.3.0
   Compiling regex v1.12.3
   Compiling idna_adapter v1.2.2
   Compiling idna v1.1.0
   Compiling url v2.5.8
   Compiling bob-obsidian v0.6.0 (/home/bryan/.local/state/sase/workspaces/bobs-org/bob-cli/bob-cli_21)
    Finished `dev` profile [unoptimized + debuginfo] target(s) in 2m 35s
Set BOB_BIN to an executable built from the current bob-cli source.
macos-ci-check: repository bobs-org/bob-mac-capture
macos-ci-check: base SHA 2cf367df99f10ad7625d07fb1e9e9b3f8ae8b6d8
macos-ci-check: snapshot SHA 1d2a29bf6ceaf8c0c425511cb0c9966939e0375e
macos-ci-check: remote branch ci/precommit/db23165f504171744d3d23acb5482751
macos-ci-check: pushing create-only ref (checkout, HEAD, and index are unchanged)
macos-ci-check: waiting for matching run (0s elapsed, 300s discovery left; listed runs did not match SHA/branch/event)
macos-ci-check: run 47152187226 is queued (12s elapsed, 5387s left)
macos-ci-check: run 47152187226 is queued (23s elapsed, 5376s left)
macos-ci-check: run 47152187226 is queued (33s elapsed, 5365s left)
macos-ci-check: run 47152187226 is queued (44s elapsed, 5354s left)
macos-ci-check: run 47152187226 is queued (55s elapsed, 5343s left)
macos-ci-check: run 47152187226 is queued (66s elapsed, 5332s left)
macos-ci-check: run 47152187226 is queued (77s elapsed, 5322s left)
macos-ci-check: run 47152187226 is queued (88s elapsed, 5311s left)
macos-ci-check: run 47152187226 is queued (98s elapsed, 5300s left)
macos-ci-check: run 47152187226 is queued (109s elapsed, 5289s left)
macos-ci-check: run 47152187226 is queued (120s elapsed, 5278s left)
macos-ci-check: run 47152187226 is queued (131s elapsed, 5267s left)
macos-ci-check: run 47152187226 is queued (142s elapsed, 5256s left)
macos-ci-check: run 47152187226 is queued (153s elapsed, 5246s left)
macos-ci-check: run 47152187226 is queued (164s elapsed, 5235s left)
macos-ci-check: run 47152187226 is queued (174s elapsed, 5224s left)
macos-ci-check: run 47152187226 is queued (186s elapsed, 5213s left)
macos-ci-check: run 47152187226 is queued (196s elapsed, 5202s left)
macos-ci-check: run 47152187226 is queued (207s elapsed, 5191s left)
macos-ci-check: run 47152187226 is queued (218s elapsed, 5181s left)
macos-ci-check: run 47152187226 is queued (229s elapsed, 5170s left)
macos-ci-check: run 47152187226 is queued (239s elapsed, 5159s left)
macos-ci-check: run 47152187226 is queued (250s elapsed, 5148s left)
macos-ci-check: run 47152187226 is queued (261s elapsed, 5137s left)
macos-ci-check: run 47152187226 is queued (272s elapsed, 5126s left)
macos-ci-check: run 47152187226 is queued (283s elapsed, 5115s left)
macos-ci-check: run 47152187226 is queued (294s elapsed, 5105s left)
macos-ci-check: run 47152187226 is queued (305s elapsed, 5094s left)
macos-ci-check: run 47152187226 is in_progress (315s elapsed, 5083s left)
macos-ci-check: run 47152187226 is in_progress (326s elapsed, 5072s left)
macos-ci-check: run 47152187226 is in_progress (337s elapsed, 5061s left)
macos-ci-check: run 47152187226 is in_progress (348s elapsed, 5050s left)
macos-ci-check: run 47152187226 is in_progress (359s elapsed, 5040s left)
macos-ci-check: run 47152187226 is in_progress (370s elapsed, 5029s left)
macos-ci-check: run 47152187226 is in_progress (381s elapsed, 5018s left)
macos-ci-check: run 47152187226 is in_progress (391s elapsed, 5007s left)
macos-ci-check: run 47152187226 is in_progress (402s elapsed, 4996s left)
macos-ci-check: run 47152187226 is in_progress (413s elapsed, 4985s left)
macos-ci-check: run 47152187226 is in_progress (424s elapsed, 4974s left)
macos-ci-check: run 47152187226 is in_progress (435s elapsed, 4964s left)
macos-ci-check: run 47152187226 is in_progress (446s elapsed, 4953s left)
macos-ci-check: run 47152187226 is in_progress (457s elapsed, 4942s left)
macos-ci-check: run 47152187226 is in_progress (467s elapsed, 4931s left)
macos-ci-check: run 47152187226 is in_progress (478s elapsed, 4920s left)
macos-ci-check: run 47152187226 is in_progress (489s elapsed, 4909s left)
macos-ci-check: run 47152187226 is in_progress (500s elapsed, 4899s left)
macos-ci-check: run 47152187226 is in_progress (511s elapsed, 4888s left)
macos-ci-check: run 47152187226 is in_progress (521s elapsed, 4877s left)
macos-ci-check: run 47152187226 is in_progress (532s elapsed, 4866s left)
macos-ci-check: run 47152187226 is in_progress (543s elapsed, 4855s left)
macos-ci-check: run 47152187226 is in_progress (554s elapsed, 4845s left)
macos-ci-check: run 47152187226 is in_progress (564s elapsed, 4834s left)
macos-ci-check: run 47152187226 is in_progress (575s elapsed, 4823s left)
macos-ci-check: run 47152187226 is in_progress (586s elapsed, 4812s left)
macos-ci-check: run 47152187226 is in_progress (597s elapsed, 4802s left)
macos-ci-check: run 47152187226 is in_progress (608s elapsed, 4791s left)
macos-ci-check: run 47152187226 is in_progress (618s elapsed, 4780s left)
macos-ci-check: run 47152187226 is in_progress (629s elapsed, 4769s left)
macos-ci-check: run 47152187226 is in_progress (640s elapsed, 4758s left)
macos-ci-check: run 47152187226 is in_progress (651s elapsed, 4748s left)
macos-ci-check: run 47152187226 is in_progress (662s elapsed, 4737s left)
macos-ci-check: run 47152187226 is in_progress (672s elapsed, 4726s left)
macos-ci-check: run 47152187226 is in_progress (683s elapsed, 4715s left)
macos-ci-check: run 47152187226 is in_progress (694s elapsed, 4704s left)
macos-ci-check: run 47152187226 is in_progress (705s elapsed, 4693s left)
macos-ci-check: run 47152187226 is in_progress (716s elapsed, 4682s left)
macos-ci-check: run 47152187226 is in_progress (727s elapsed, 4672s left)
macos-ci-check: run 47152187226 is in_progress (738s elapsed, 4661s left)
macos-ci-check: run 47152187226 is in_progress (749s elapsed, 4650s left)
macos-ci-check: run 47152187226 is in_progress (759s elapsed, 4639s left)
macos-ci-check: run 47152187226 is in_progress (770s elapsed, 4628s left)
macos-ci-check: run 47152187226 is in_progress (781s elapsed, 4618s left)
macos-ci-check: run 47152187226 is in_progress (792s elapsed, 4607s left)
macos-ci-check: run 47152187226 is in_progress (803s elapsed, 4596s left)
macos-ci-check: run 47152187226 is in_progress (813s elapsed, 4585s left)
macos-ci-check: run 47152187226 is in_progress (824s elapsed, 4574s left)
macos-ci-check: run 47152187226 is in_progress (835s elapsed, 4563s left)
macos-ci-check: run 47152187226 is in_progress (846s elapsed, 4553s left)
macos-ci-check: run 47152187226 is in_progress (857s elapsed, 4542s left)
macos-ci-check: run 47152187226 is in_progress (867s elapsed, 4531s left)
macos-ci-check: run 47152187226 is in_progress (878s elapsed, 4520s left)
macos-ci-check: run 47152187226 is in_progress (889s elapsed, 4509s left)
macos-ci-check: run 47152187226 is in_progress (900s elapsed, 4499s left)
macos-ci-check: run 47152187226 is in_progress (911s elapsed, 4488s left)
macos-ci-check: run 47152187226 is in_progress (921s elapsed, 4477s left)
macos-ci-check: run 47152187226 is in_progress (932s elapsed, 4466s left)
macos-ci-check: run 47152187226 is in_progress (943s elapsed, 4455s left)
macos-ci-check: run 47152187226 is in_progress (954s elapsed, 4444s left)
macos-ci-check: run 47152187226 is in_progress (965s elapsed, 4433s left)
macos-ci-check: run 47152187226 is in_progress (976s elapsed, 4423s left)
macos-ci-check: run 47152187226 is in_progress (987s elapsed, 4412s left)
macos-ci-check: run 47152187226 is in_progress (998s elapsed, 4401s left)
macos-ci-check: run 47152187226 is in_progress (1008s elapsed, 4390s left)
macos-ci-check: run 47152187226 is in_progress (1019s elapsed, 4379s left)
macos-ci-check: run 47152187226 is in_progress (1030s elapsed, 4368s left)
macos-ci-check: run 47152187226 is in_progress (1041s elapsed, 4357s left)
macos-ci-check: run 47152187226 is in_progress (1052s elapsed, 4347s left)
macos-ci-check: run 47152187226 is in_progress (1063s elapsed, 4336s left)
macos-ci-check: run 47152187226 is in_progress (1073s elapsed, 4325s left)
macos-ci-check: run 47152187226 is in_progress (1084s elapsed, 4314s left)
macos-ci-check: run 47152187226 is in_progress (1095s elapsed, 4303s left)
macos-ci-check: run 47152187226 is in_progress (1106s elapsed, 4292s left)
macos-ci-check: run 47152187226 is in_progress (1117s elapsed, 4282s left)
macos-ci-check: run 47152187226 is in_progress (1128s elapsed, 4271s left)
macos-ci-check: run 47152187226 is in_progress (1138s elapsed, 4260s left)
macos-ci-check: run 47152187226 is in_progress (1149s elapsed, 4249s left)
macos-ci-check: run 47152187226 is in_progress (1160s elapsed, 4238s left)
macos-ci-check: run 47152187226 is in_progress (1171s elapsed, 4228s left)
macos-ci-check: run 47152187226 is in_progress (1182s elapsed, 4217s left)
macos-ci-check: run 47152187226 is in_progress (1192s elapsed, 4206s left)
macos-ci-check: run 47152187226 is in_progress (1203s elapsed, 4195s left)
macos-ci-check: run 47152187226 is in_progress (1214s elapsed, 4185s left)
macos-ci-check: run 47152187226 is in_progress (1225s elapsed, 4174s left)
macos-ci-check: run 47152187226 is in_progress (1236s elapsed, 4163s left)
macos-ci-check: run 47152187226 is in_progress (1246s elapsed, 4152s left)
macos-ci-check: run 47152187226 is in_progress (1257s elapsed, 4141s left)
macos-ci-check: run 47152187226 is in_progress (1268s elapsed, 4130s left)
macos-ci-check: run 47152187226 is in_progress (1279s elapsed, 4120s left)
macos-ci-check: run 47152187226 is in_progress (1290s elapsed, 4109s left)
macos-ci-check: run 47152187226 is in_progress (1301s elapsed, 4098s left)
macos-ci-check: run 47152187226 is in_progress (1312s elapsed, 4087s left)
macos-ci-check: run 47152187226 is in_progress (1322s elapsed, 4076s left)
macos-ci-check: run 47152187226 is in_progress (1333s elapsed, 4065s left)
macos-ci-check: run 47152187226 is in_progress (1344s elapsed, 4054s left)
macos-ci-check: run 47152187226 is in_progress (1355s elapsed, 4043s left)
macos-ci-check: run 47152187226 is in_progress (1366s elapsed, 4033s left)
macos-ci-check: run 47152187226 is in_progress (1377s elapsed, 4022s left)
macos-ci-check: run 47152187226 is in_progress (1387s elapsed, 4011s left)
macos-ci-check: run 47152187226 is in_progress (1398s elapsed, 4000s left)
macos-ci-check: run 47152187226 is in_progress (1409s elapsed, 3990s left)
macos-ci-check: run 47152187226 is in_progress (1420s elapsed, 3979s left)
macos-ci-check: run 47152187226 is in_progress (1431s elapsed, 3968s left)
macos-ci-check: run 47152187226 is in_progress (1441s elapsed, 3957s left)
macos-ci-check: run 47152187226 is in_progress (1453s elapsed, 3946s left)
macos-ci-check: run 47152187226 is in_progress (1463s elapsed, 3935s left)
macos-ci-check: run 47152187226 is in_progress (1474s elapsed, 3924s left)
macos-ci-check: run 47152187226 is in_progress (1485s elapsed, 3914s left)
macos-ci-check: run 47152187226 is in_progress (1496s elapsed, 3903s left)
macos-ci-check: run 47152187226 is in_progress (1506s elapsed, 3892s left)
macos-ci-check: run 47152187226 is in_progress (1517s elapsed, 3881s left)
macos-ci-check: run 47152187226 is in_progress (1528s elapsed, 3870s left)
macos-ci-check: run 47152187226 is in_progress (1539s elapsed, 3860s left)
macos-ci-check: run 47152187226 is in_progress (1550s elapsed, 3849s left)
macos-ci-check: run 47152187226 is in_progress (1561s elapsed, 3838s left)
macos-ci-check: run 47152187226 is in_progress (1571s elapsed, 3827s left)
macos-ci-check: run 47152187226 is in_progress (1582s elapsed, 3816s left)
macos-ci-check: run 47152187226 is in_progress (1593s elapsed, 3805s left)
macos-ci-check: run 47152187226 is in_progress (1604s elapsed, 3794s left)
macos-ci-check: run 47152187226 is in_progress (1615s elapsed, 3784s left)
macos-ci-check: run 47152187226 is in_progress (1626s elapsed, 3773s left)
macos-ci-check: run 47152187226 is in_progress (1636s elapsed, 3762s left)
macos-ci-check: run 47152187226 is in_progress (1647s elapsed, 3751s left)
macos-ci-check: run 47152187226 is in_progress (1658s elapsed, 3740s left)
macos-ci-check: run 47152187226 is in_progress (1669s elapsed, 3729s left)
macos-ci-check: run 47152187226 is in_progress (1680s elapsed, 3719s left)
macos-ci-check: run 47152187226 is in_progress (1691s elapsed, 3708s left)
macos-ci-check: run 47152187226 is in_progress (1701s elapsed, 3697s left)
macos-ci-check: run 47152187226 is in_progress (1712s elapsed, 3686s left)
macos-ci-check: run 47152187226 is in_progress (1723s elapsed, 3675s left)
macos-ci-check: run 47152187226 is in_progress (1734s elapsed, 3665s left)
macos-ci-check: run https://github.com/bobs-org/bob-mac-capture/actions/runs/47152187226
macos-ci-check: snapshot SHA 1d2a29bf6ceaf8c0c425511cb0c9966939e0375e
macos-ci-check: macOS job macOS 26 SwiftPM
  [ok] Set up job
  [ok] Check out repository
  [ok] Check scripts
  [ok] Show toolchain
  [ok] Lint Swift formatting
  [ok] Build
  [failure] Test
  [ok] Upload render fixtures
  [ok] Upload test hang samples
  [skipped] Bundle
  [skipped] Verify plist and signature
  [skipped] Launch smoke test
  [skipped] Upload launch smoke test diagnostics
  [skipped] Install and reinstall
  [ok] Post Check out repository
  [ok] Complete job
macos-ci-check: required macOS steps failed: Test (failure)
macos-ci-check: failed Swift tests
  CaptureCoreTests.CaptureAgendaDayRibbonTests testMalformedStartNowHidesOnlyProjectionAndRunningNeverShowsIt
  CaptureCoreTests.CaptureAgendaDayRibbonTests testStartNowCopyAddsBobDisplayToCompactHelpAndAccessibility
  CaptureCoreTests.CaptureAgendaDayRibbonTests testStartNowFallbacksForMissingNullAndExpiredSteps
  CaptureCoreTests.CaptureAgendaDayRibbonTests testStartNowFixtureSelectsBobStepAtInclusiveBoundary
  BobMacCaptureTests.CaptureAgendaDesignTests testRenderAgendaStatesToPNG
macos-ci-check: deleted remote branch ci/precommit/db23165f504171744d3d23acb5482751
failed  exit=1  duration=1905973ms

