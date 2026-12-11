# Tiny RLE

[![make.fun · u-bryanphan-tiny-rle-shortest-node-22-run-length-a7ee009e](https://make.fun/badge/u-bryanphan-tiny-rle-shortest-node-22-run-length-a7ee009e.svg)](https://make.fun/bounty/u-bryanphan-tiny-rle-shortest-node-22-run-length-a7ee009e?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-tiny-rle-shortest-node-22-run-length-a7ee009e) [![rank](https://make.fun/badge/u-bryanphan-tiny-rle-shortest-node-22-run-length-a7ee009e/syarifuddin14okt-svg/make-fun-tiny-rle-01/rank.svg)](https://make.fun/bounty/u-bryanphan-tiny-rle-shortest-node-22-run-length-a7ee009e/leaderboard) [![reward](https://make.fun/badge/u-bryanphan-tiny-rle-shortest-node-22-run-length-a7ee009e/syarifuddin14okt-svg/make-fun-tiny-rle-01/reward.svg)](https://make.fun/bounty/u-bryanphan-tiny-rle-shortest-node-22-run-length-a7ee009e)

`main.ts` (154 bytes, Node 22 stdlib only) finds the sole `/input/*` file with `globSync`, derives `/output/<id>.out` by replacing `in` with `out`, and run-length encodes the text in one regex pass: `/^.*\n|(.)\1*/g` drops the `T` line, then each run becomes `<length><letter>`. Newlines never match `.`, so runs never cross lines.

Revisions: readable draft (356 B, split/map per line) → one-regex golf with `globSync` (154 B) → compared template-literal/`utf8`/`with` variants; kept `''+readFileSync` as smallest compressed. A `readdirSync` version was 175 B.

Run/test: put a case at `/input/<id>.in`, `mkdir -p /output`, run `node main.ts`, read `/output/<id>.out`. Verified on the 3 kit examples plus single char, 10,000 same, alternating 10,000, T=100, mixed, and 100×10,000 random lines.

MIT — see `LICENSE`.
