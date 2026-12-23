# Chat History - ace-run (bob-cli-134.1.3--mon-0)

- **TIMESTAMP:** 2026-12-22 23:03:23 EST
- **MODEL:** claude/opus
- **AGENT:** bob-cli-134.1.3--mon-0

## Prompt

sase monitor start --command 'repo=bobs-org/bob-mac-capture; run=51159960634\nwhile :; do\n  s=$(gh api "repos/$repo/actions/runs/$run" --jq ".status + \\" \\" + (.conclusion // \\"none\\")" 2>/dev/null) || s=unreadable\n  if [ "$s" != "$last" ]; then echo "$(date -u +%FT%TZ) run $run: $s"; last=$s; fi\n  case "$s" in "completed "*) break;; esac\n  sleep 120\ndone\nuntil jobs=$(gh api "repos/$repo/actions/runs/$run/jobs" --jq ".jobs[] | .name + \\": \\" + .status + \\" \\" + (.conclusion // \\"none\\")" 2>/dev/null); do sleep 120; done\necho "$jobs"\ncase "$jobs" in *"completed failure"*|*"completed timed_out"*)\n  echo "run $run has a failed job; nothing was pushed: https://github.com/$repo/actions/runs/$run"; exit 1;;\nesac\nif [ "$s" = "completed success" ]; then echo "verifying the green run"; else echo "run $run was not tested; pushing a new snapshot"; fi\nBOB_MACOS_CI_POLL_SECONDS=60 BOB_MACOS_CI_TOTAL_SECONDS=21600 Scripts/macos-ci-check' --reason 'Wait for queued macOS CI run 51159960634 on the uncommitted bob-mac-capture work of bob-cli-134.1.3, then verify it'

## Response

sase: running unwrapped (no profile (monitor.tool_wrap is verify))
2026-12-22T21:08:08Z run 51159960634: queued none
2026-12-22T23:02:27Z run 51159960634: in_progress none
2026-12-22T23:14:29Z run 51159960634: completed failure
test (2/2): completed success
test (1/2): completed cancelled
package: completed success
check: completed skipped
run 51159960634 was not tested; pushing a new snapshot
macos-ci-check: repository bobs-org/bob-mac-capture
macos-ci-check: looking for a recent green run of tree 6fce60077a1652973ad96f424de626141d1b3021
macos-ci-check: no reusable green run
macos-ci-check: base SHA e1c7016717d5f001cf8d1049b7e8c57a79f68fc8
macos-ci-check: snapshot SHA 061ed214af4b5e845e86b4719f4d36041026e0e2
macos-ci-check: remote branch ci/precommit/068f25a24c98d6920147b6c8aba63014
macos-ci-check: pushing create-only ref (checkout, HEAD, and index are unchanged)
macos-ci-check: ci.yml: no matching run yet (1s elapsed, 21595s left)
macos-ci-check: ci.yml: found https://github.com/bobs-org/bob-mac-capture/actions/runs/51195270932
macos-ci-check: ci.yml: queued (62s elapsed, 21534s left)
macos-ci-check: ci.yml: queued (122s elapsed, 21473s left)
macos-ci-check: ci.yml: queued (183s elapsed, 21413s left)
macos-ci-check: ci.yml: queued (244s elapsed, 21352s left)
macos-ci-check: ci.yml: queued (305s elapsed, 21291s left)
macos-ci-check: ci.yml: queued (365s elapsed, 21231s left)
macos-ci-check: ci.yml: queued (426s elapsed, 21170s left)
macos-ci-check: ci.yml: queued (487s elapsed, 21109s left)
macos-ci-check: ci.yml: queued (547s elapsed, 21048s left)
macos-ci-check: ci.yml: queued (608s elapsed, 20988s left)
macos-ci-check: ci.yml: queued (669s elapsed, 20927s left)
macos-ci-check: ci.yml: queued (729s elapsed, 20866s left)
macos-ci-check: ci.yml: queued (790s elapsed, 20806s left)
macos-ci-check: ci.yml: queued (851s elapsed, 20745s left)
macos-ci-check: ci.yml: queued (911s elapsed, 20684s left)
macos-ci-check: ci.yml: queued (972s elapsed, 20624s left)
macos-ci-check: ci.yml: queued (1033s elapsed, 20563s left)
macos-ci-check: ci.yml: queued (1093s elapsed, 20502s left)
macos-ci-check: ci.yml: queued (1154s elapsed, 20442s left)
macos-ci-check: ci.yml: queued (1215s elapsed, 20381s left)
macos-ci-check: ci.yml: queued (1276s elapsed, 20320s left)
macos-ci-check: ci.yml: queued (1336s elapsed, 20259s left)
macos-ci-check: ci.yml: queued (1397s elapsed, 20199s left)
macos-ci-check: ci.yml: queued (1458s elapsed, 20138s left)
macos-ci-check: ci.yml: queued (1518s elapsed, 20077s left)
macos-ci-check: ci.yml: queued (1579s elapsed, 20017s left)
macos-ci-check: ci.yml: queued (1640s elapsed, 19956s left)
macos-ci-check: ci.yml: queued (1701s elapsed, 19895s left)
macos-ci-check: ci.yml: queued (1761s elapsed, 19834s left)
macos-ci-check: ci.yml: queued (1822s elapsed, 19774s left)
macos-ci-check: ci.yml: queued (1883s elapsed, 19713s left)
macos-ci-check: ci.yml: queued (1944s elapsed, 19652s left)
macos-ci-check: ci.yml: queued (2004s elapsed, 19591s left)
macos-ci-check: ci.yml: queued (2065s elapsed, 19531s left)
macos-ci-check: ci.yml: queued (2126s elapsed, 19470s left)
macos-ci-check: ci.yml: queued (2186s elapsed, 19409s left)
macos-ci-check: ci.yml: queued (2247s elapsed, 19349s left)
macos-ci-check: ci.yml: queued (2308s elapsed, 19288s left)
macos-ci-check: ci.yml: queued (2369s elapsed, 19227s left)
macos-ci-check: ci.yml: queued (2429s elapsed, 19166s left)
macos-ci-check: ci.yml: queued (2490s elapsed, 19106s left)
macos-ci-check: ci.yml: queued (2551s elapsed, 19045s left)
macos-ci-check: ci.yml: queued (2611s elapsed, 18984s left)
macos-ci-check: ci.yml: queued (2672s elapsed, 18924s left)
macos-ci-check: ci.yml: queued (2733s elapsed, 18863s left)
macos-ci-check: ci.yml: queued (2794s elapsed, 18802s left)
macos-ci-check: ci.yml: queued (2855s elapsed, 18741s left)
macos-ci-check: ci.yml: queued (2915s elapsed, 18680s left)
macos-ci-check: ci.yml: queued (2976s elapsed, 18620s left)
macos-ci-check: ci.yml: queued (3037s elapsed, 18559s left)
macos-ci-check: ci.yml: queued (3097s elapsed, 18498s left)
macos-ci-check: ci.yml: queued (3158s elapsed, 18438s left)
macos-ci-check: ci.yml: queued (3219s elapsed, 18377s left)
macos-ci-check: ci.yml: queued (3279s elapsed, 18316s left)
macos-ci-check: ci.yml: queued (3340s elapsed, 18256s left)
macos-ci-check: ci.yml: queued (3401s elapsed, 18195s left)
macos-ci-check: ci.yml: queued (3461s elapsed, 18134s left)
macos-ci-check: ci.yml: queued (3522s elapsed, 18074s left)
macos-ci-check: ci.yml: queued (3583s elapsed, 18013s left)
macos-ci-check: ci.yml: queued (3643s elapsed, 17952s left)
macos-ci-check: ci.yml: queued (3704s elapsed, 17892s left)
macos-ci-check: ci.yml: queued (3765s elapsed, 17831s left)
macos-ci-check: ci.yml: queued (3826s elapsed, 17770s left)
macos-ci-check: ci.yml: queued (3886s elapsed, 17709s left)
macos-ci-check: ci.yml: queued (3947s elapsed, 17649s left)
macos-ci-check: ci.yml: queued (4008s elapsed, 17588s left)
macos-ci-check: ci.yml: queued (4068s elapsed, 17527s left)
macos-ci-check: ci.yml: queued (4129s elapsed, 17467s left)
macos-ci-check: ci.yml: queued (4190s elapsed, 17406s left)
macos-ci-check: ci.yml: queued (4250s elapsed, 17345s left)
macos-ci-check: ci.yml: queued (4311s elapsed, 17285s left)
macos-ci-check: ci.yml: queued (4372s elapsed, 17224s left)
macos-ci-check: ci.yml: queued (4432s elapsed, 17163s left)
macos-ci-check: ci.yml: queued (4493s elapsed, 17103s left)
macos-ci-check: ci.yml: queued (4554s elapsed, 17042s left)
macos-ci-check: ci.yml: queued (4615s elapsed, 16981s left)
macos-ci-check: ci.yml: queued (4675s elapsed, 16920s left)
macos-ci-check: ci.yml: queued (4736s elapsed, 16860s left)
macos-ci-check: ci.yml: queued (4797s elapsed, 16799s left)
macos-ci-check: ci.yml: queued (4857s elapsed, 16738s left)
macos-ci-check: ci.yml: queued (4918s elapsed, 16678s left)
macos-ci-check: ci.yml: queued (4979s elapsed, 16617s left)
macos-ci-check: ci.yml: queued (5040s elapsed, 16556s left)
macos-ci-check: ci.yml: queued (5101s elapsed, 16495s left)
macos-ci-check: ci.yml: queued (5161s elapsed, 16434s left)
macos-ci-check: ci.yml: queued (5222s elapsed, 16373s left)
macos-ci-check: ci.yml: queued (5283s elapsed, 16313s left)
macos-ci-check: ci.yml: queued (5344s elapsed, 16252s left)
macos-ci-check: ci.yml: queued (5405s elapsed, 16191s left)
macos-ci-check: ci.yml: queued (5466s elapsed, 16130s left)
macos-ci-check: ci.yml: queued (5526s elapsed, 16069s left)
macos-ci-check: ci.yml: queued (5587s elapsed, 16008s left)
macos-ci-check: ci.yml: queued (5648s elapsed, 15947s left)
macos-ci-check: ci.yml: queued (5709s elapsed, 15887s left)
macos-ci-check: ci.yml: queued (5770s elapsed, 15826s left)
macos-ci-check: ci.yml: queued (5831s elapsed, 15765s left)
macos-ci-check: ci.yml: queued (5892s elapsed, 15704s left)
macos-ci-check: ci.yml: queued (5953s elapsed, 15643s left)
macos-ci-check: ci.yml: queued (6013s elapsed, 15582s left)
macos-ci-check: ci.yml: queued (6074s elapsed, 15521s left)
macos-ci-check: ci.yml: queued (6135s elapsed, 15461s left)
macos-ci-check: ci.yml: queued (6196s elapsed, 15400s left)
macos-ci-check: ci.yml: queued (6257s elapsed, 15339s left)
macos-ci-check: ci.yml: queued (6318s elapsed, 15278s left)
macos-ci-check: ci.yml: in_progress (6379s elapsed, 15217s left)
macos-ci-check: ci.yml: in_progress (6440s elapsed, 15156s left)
macos-ci-check: ci.yml: in_progress (6500s elapsed, 15095s left)
macos-ci-check: ci.yml: in_progress (6561s elapsed, 15034s left)
macos-ci-check: ci.yml: in_progress (6622s elapsed, 14974s left)
macos-ci-check: ci.yml: in_progress (6683s elapsed, 14913s left)
macos-ci-check: ci.yml: in_progress (6744s elapsed, 14852s left)
macos-ci-check: ci.yml: in_progress (6805s elapsed, 14791s left)
macos-ci-check: ci.yml: in_progress (6866s elapsed, 14730s left)
macos-ci-check: ci.yml: in_progress (6927s elapsed, 14669s left)
macos-ci-check: ci.yml: in_progress (6988s elapsed, 14608s left)
macos-ci-check: ci.yml: in_progress (7049s elapsed, 14547s left)
macos-ci-check: ci.yml: in_progress (7110s elapsed, 14486s left)
macos-ci-check: ci.yml: in_progress (7171s elapsed, 14425s left)
macos-ci-check: ci.yml: in_progress (7232s elapsed, 14364s left)
macos-ci-check: ci.yml: in_progress (7293s elapsed, 14303s left)
macos-ci-check: ci.yml: no hosted runner picked up package; retry 1 of 2: gh run rerun --job 158124314785
macos-ci-check: ci.yml: rerun requested; waiting for attempt 2 (7355s elapsed, 14241s left)
macos-ci-check: ci.yml: queued (7416s elapsed, 14179s left)
macos-ci-check: ci.yml: queued (7478s elapsed, 14118s left)
macos-ci-check: ci.yml: queued (7539s elapsed, 14057s left)
macos-ci-check: ci.yml: queued (7600s elapsed, 13996s left)
macos-ci-check: ci.yml: queued (7661s elapsed, 13934s left)
macos-ci-check: ci.yml: queued (7723s elapsed, 13873s left)
macos-ci-check: ci.yml: queued (7784s elapsed, 13812s left)
macos-ci-check: ci.yml: queued (7845s elapsed, 13751s left)
macos-ci-check: ci.yml: queued (7906s elapsed, 13690s left)
macos-ci-check: ci.yml: queued (7967s elapsed, 13628s left)
macos-ci-check: ci.yml: queued (8029s elapsed, 13567s left)
macos-ci-check: ci.yml: queued (8090s elapsed, 13506s left)
macos-ci-check: ci.yml: queued (8151s elapsed, 13445s left)
macos-ci-check: ci.yml: queued (8212s elapsed, 13384s left)
macos-ci-check: ci.yml: queued (8273s elapsed, 13322s left)
macos-ci-check: ci.yml: queued (8334s elapsed, 13261s left)
macos-ci-check: ci.yml: queued (8396s elapsed, 13200s left)
macos-ci-check: ci.yml: queued (8457s elapsed, 13139s left)
macos-ci-check: ci.yml: queued (8518s elapsed, 13078s left)
macos-ci-check: ci.yml: queued (8579s elapsed, 13017s left)
macos-ci-check: ci.yml: queued (8640s elapsed, 12956s left)
macos-ci-check: ci.yml: queued (8701s elapsed, 12894s left)
macos-ci-check: ci.yml: queued (8763s elapsed, 12833s left)
macos-ci-check: ci.yml: queued (8824s elapsed, 12772s left)
macos-ci-check: ci.yml: queued (8885s elapsed, 12711s left)
macos-ci-check: ci.yml: queued (8946s elapsed, 12650s left)
macos-ci-check: ci.yml: queued (9007s elapsed, 12589s left)
macos-ci-check: ci.yml: queued (9068s elapsed, 12527s left)
macos-ci-check: ci.yml: queued (9130s elapsed, 12466s left)
macos-ci-check: ci.yml: queued (9191s elapsed, 12405s left)
macos-ci-check: ci.yml: queued (9252s elapsed, 12344s left)
macos-ci-check: ci.yml: queued (9313s elapsed, 12283s left)
macos-ci-check: ci.yml: queued (9374s elapsed, 12222s left)
macos-ci-check: ci.yml: queued (9435s elapsed, 12160s left)
macos-ci-check: ci.yml: queued (9496s elapsed, 12099s left)
macos-ci-check: ci.yml: queued (9558s elapsed, 12038s left)
macos-ci-check: ci.yml: queued (9619s elapsed, 11977s left)
macos-ci-check: ci.yml: queued (9680s elapsed, 11916s left)
macos-ci-check: ci.yml: queued (9741s elapsed, 11855s left)
macos-ci-check: ci.yml: queued (9802s elapsed, 11793s left)
macos-ci-check: ci.yml: queued (9863s elapsed, 11732s left)
macos-ci-check: ci.yml: queued (9925s elapsed, 11671s left)
macos-ci-check: ci.yml: queued (9986s elapsed, 11610s left)
macos-ci-check: ci.yml: queued (10048s elapsed, 11548s left)
macos-ci-check: ci.yml: queued (10109s elapsed, 11487s left)
macos-ci-check: ci.yml: queued (10170s elapsed, 11425s left)
macos-ci-check: ci.yml: queued (10232s elapsed, 11364s left)
macos-ci-check: ci.yml: queued (10300s elapsed, 11296s left)
macos-ci-check: ci.yml: queued (10376s elapsed, 11219s left)
macos-ci-check: retrying gh run view after an error
macos-ci-check: ci.yml: queued (10618s elapsed, 10978s left)
macos-ci-check: ci.yml: queued (10679s elapsed, 10916s left)
macos-ci-check: ci.yml: queued (10741s elapsed, 10855s left)
macos-ci-check: ci.yml: queued (10802s elapsed, 10794s left)
macos-ci-check: ci.yml: queued (10863s elapsed, 10733s left)
macos-ci-check: ci.yml: queued (10924s elapsed, 10672s left)
macos-ci-check: ci.yml: queued (10985s elapsed, 10611s left)
macos-ci-check: ci.yml: queued (11046s elapsed, 10549s left)
macos-ci-check: ci.yml: queued (11108s elapsed, 10488s left)
macos-ci-check: ci.yml: queued (11169s elapsed, 10427s left)
macos-ci-check: ci.yml: queued (11230s elapsed, 10366s left)
macos-ci-check: ci.yml: queued (11291s elapsed, 10305s left)
macos-ci-check: ci.yml: queued (11353s elapsed, 10243s left)
macos-ci-check: ci.yml: queued (11414s elapsed, 10182s left)
macos-ci-check: ci.yml: queued (11475s elapsed, 10121s left)
macos-ci-check: ci.yml: queued (11536s elapsed, 10060s left)
macos-ci-check: ci.yml: queued (11597s elapsed, 9999s left)
macos-ci-check: ci.yml: queued (11658s elapsed, 9937s left)
macos-ci-check: ci.yml: queued (11720s elapsed, 9876s left)
macos-ci-check: ci.yml: queued (11781s elapsed, 9815s left)
macos-ci-check: ci.yml: queued (11843s elapsed, 9753s left)
macos-ci-check: ci.yml: queued (11904s elapsed, 9692s left)
macos-ci-check: ci.yml: queued (11965s elapsed, 9631s left)
macos-ci-check: ci.yml: queued (12026s elapsed, 9570s left)
macos-ci-check: ci.yml: queued (12087s elapsed, 9508s left)
macos-ci-check: ci.yml: queued (12148s elapsed, 9447s left)
macos-ci-check: ci.yml: queued (12210s elapsed, 9386s left)
macos-ci-check: ci.yml: queued (12271s elapsed, 9325s left)
macos-ci-check: ci.yml: queued (12332s elapsed, 9264s left)
macos-ci-check: ci.yml: queued (12393s elapsed, 9202s left)
macos-ci-check: ci.yml: queued (12454s elapsed, 9141s left)
macos-ci-check: ci.yml: queued (12516s elapsed, 9080s left)
macos-ci-check: ci.yml: queued (12577s elapsed, 9019s left)
macos-ci-check: ci.yml: queued (12638s elapsed, 8958s left)
macos-ci-check: ci.yml: queued (12699s elapsed, 8896s left)
macos-ci-check: ci.yml: queued (12760s elapsed, 8835s left)
macos-ci-check: ci.yml: queued (12822s elapsed, 8774s left)
macos-ci-check: ci.yml: queued (12883s elapsed, 8713s left)
macos-ci-check: ci.yml: queued (12944s elapsed, 8652s left)
macos-ci-check: ci.yml: queued (13005s elapsed, 8591s left)
macos-ci-check: ci.yml: queued (13066s elapsed, 8530s left)
macos-ci-check: ci.yml: queued (13127s elapsed, 8468s left)
macos-ci-check: ci.yml: queued (13188s elapsed, 8407s left)
macos-ci-check: ci.yml: queued (13250s elapsed, 8346s left)
macos-ci-check: ci.yml: queued (13311s elapsed, 8285s left)
macos-ci-check: ci.yml: queued (13372s elapsed, 8224s left)
macos-ci-check: ci.yml: queued (13433s elapsed, 8163s left)
macos-ci-check: ci.yml: queued (13494s elapsed, 8102s left)
macos-ci-check: ci.yml: queued (13555s elapsed, 8040s left)
macos-ci-check: ci.yml: queued (13617s elapsed, 7979s left)
macos-ci-check: ci.yml: queued (13678s elapsed, 7918s left)
macos-ci-check: ci.yml: queued (13739s elapsed, 7857s left)
macos-ci-check: ci.yml: queued (13800s elapsed, 7796s left)
macos-ci-check: ci.yml: queued (13861s elapsed, 7734s left)
macos-ci-check: ci.yml: queued (13922s elapsed, 7673s left)
macos-ci-check: ci.yml: queued (13984s elapsed, 7612s left)
macos-ci-check: ci.yml: no hosted runner picked up package; retry 2 of 2: gh run rerun --job 158196764531
macos-ci-check: ci.yml: rerun requested; waiting for attempt 3 (14047s elapsed, 7549s left)
macos-ci-check: ci.yml: queued (14108s elapsed, 7488s left)
macos-ci-check: ci.yml: queued (14169s elapsed, 7427s left)
macos-ci-check: ci.yml: queued (14230s elapsed, 7366s left)
macos-ci-check: ci.yml: queued (14291s elapsed, 7304s left)
macos-ci-check: ci.yml: queued (14352s elapsed, 7243s left)
macos-ci-check: ci.yml: queued (14414s elapsed, 7182s left)
macos-ci-check: ci.yml: queued (14475s elapsed, 7121s left)
macos-ci-check: ci.yml: queued (14536s elapsed, 7060s left)
macos-ci-check: ci.yml: queued (14597s elapsed, 6999s left)
macos-ci-check: ci.yml: queued (14658s elapsed, 6938s left)
macos-ci-check: ci.yml: queued (14719s elapsed, 6877s left)
macos-ci-check: ci.yml: queued (14780s elapsed, 6816s left)
macos-ci-check: ci.yml: queued (14841s elapsed, 6754s left)
macos-ci-check: ci.yml: queued (14903s elapsed, 6693s left)
macos-ci-check: ci.yml: queued (14964s elapsed, 6632s left)
macos-ci-check: ci.yml: queued (15025s elapsed, 6571s left)
macos-ci-check: ci.yml: queued (15086s elapsed, 6510s left)
macos-ci-check: ci.yml: queued (15147s elapsed, 6449s left)
macos-ci-check: ci.yml: queued (15208s elapsed, 6387s left)
macos-ci-check: ci.yml: queued (15270s elapsed, 6326s left)
macos-ci-check: ci.yml: queued (15331s elapsed, 6265s left)
macos-ci-check: ci.yml: queued (15392s elapsed, 6204s left)
macos-ci-check: ci.yml: queued (15453s elapsed, 6143s left)
macos-ci-check: ci.yml: queued (15514s elapsed, 6081s left)
macos-ci-check: ci.yml: queued (15575s elapsed, 6020s left)
macos-ci-check: ci.yml: queued (15637s elapsed, 5959s left)
macos-ci-check: ci.yml: queued (15698s elapsed, 5898s left)
macos-ci-check: ci.yml: queued (15759s elapsed, 5837s left)
macos-ci-check: ci.yml: queued (15820s elapsed, 5776s left)
macos-ci-check: ci.yml: queued (15881s elapsed, 5715s left)
macos-ci-check: ci.yml: queued (15942s elapsed, 5653s left)
macos-ci-check: ci.yml: queued (16003s elapsed, 5592s left)
macos-ci-check: ci.yml: queued (16065s elapsed, 5531s left)
macos-ci-check: ci.yml: queued (16126s elapsed, 5470s left)
macos-ci-check: ci.yml: queued (16187s elapsed, 5409s left)
macos-ci-check: ci.yml: queued (16248s elapsed, 5348s left)
macos-ci-check: ci.yml: queued (16309s elapsed, 5287s left)
macos-ci-check: ci.yml: queued (16370s elapsed, 5226s left)
macos-ci-check: ci.yml: queued (16431s elapsed, 5165s left)
macos-ci-check: ci.yml: in_progress (16492s elapsed, 5103s left)
macos-ci-check: ci.yml: in_progress (16554s elapsed, 5042s left)
macos-ci-check: ci.yml: in_progress (16615s elapsed, 4981s left)
macos-ci-check: ci.yml: in_progress (16676s elapsed, 4920s left)
macos-ci-check: ci.yml: in_progress (16737s elapsed, 4859s left)
macos-ci-check: ci.yml: in_progress (16798s elapsed, 4798s left)
macos-ci-check: ci.yml: in_progress (16859s elapsed, 4736s left)
macos-ci-check: ci.yml: in_progress (16921s elapsed, 4675s left)
macos-ci-check: ci.yml: in_progress (16982s elapsed, 4614s left)
macos-ci-check: ci.yml: in_progress (17043s elapsed, 4553s left)
macos-ci-check: ci.yml: in_progress (17104s elapsed, 4491s left)
macos-ci-check: ci.yml: in_progress (17166s elapsed, 4430s left)
macos-ci-check: ci.yml: in_progress (17227s elapsed, 4369s left)
macos-ci-check: ci.yml: https://github.com/bobs-org/bob-mac-capture/actions/runs/51195270932
macos-ci-check: required job package (success)
  [ok] Set up job
  [ok] Check out repository
  [ok] Check scripts
  [ok] Show toolchain
  [ok] Lint Swift formatting
  [ok] Bundle
  [ok] Verify plist and signature
  [ok] Launch smoke test
  [skipped] Upload launch smoke test diagnostics
  [ok] Install and reinstall
  [ok] Post Check out repository
  [ok] Complete job
macos-ci-check: required job test (2/2) (success)
  [ok] Set up job
  [ok] Check out repository
  [ok] Show toolchain
  [ok] Build
  [ok] Test
  [ok] Upload shard report and render fixtures
  [skipped] Upload test hang samples
  [ok] Post Check out repository
  [ok] Complete job
macos-ci-check: required job test (1/2) (success)
  [ok] Set up job
  [ok] Check out repository
  [ok] Show toolchain
  [ok] Build
  [ok] Test
  [ok] Upload shard report and render fixtures
  [skipped] Upload test hang samples
  [ok] Post Check out repository
  [ok] Complete job
macos-ci-check: required job check (success)
  [ok] Set up job
  [ok] Check out repository
  [ok] Download shards
  [ok] Compare shards
  [ok] Combine render fixtures
  [ok] Upload render fixtures
  [ok] Post Check out repository
  [ok] Complete job
macos-ci-check: ci.yml: the workflow and every required job and step passed
macos-ci-check: deleted remote branch ci/precommit/068f25a24c98d6920147b6c8aba63014

