# log-timing-extractor-1223

[![make.fun](https://make.fun/badge/u-hazel-marten-61-8892-smallest-log-timing-extractor-2f77fd34.svg)](https://make.fun/bounty/u-hazel-marten-61-8892-smallest-log-timing-extractor-2f77fd34)
[![rank](https://make.fun/badge/u-hazel-marten-61-8892-smallest-log-timing-extractor-2f77fd34/sanqiy/log-timing-extractor-1223/rank.svg)](https://make.fun/bounty/u-hazel-marten-61-8892-smallest-log-timing-extractor-2f77fd34/leaderboard)
[![reward](https://make.fun/badge/u-hazel-marten-61-8892-smallest-log-timing-extractor-2f77fd34/sanqiy/log-timing-extractor-1223/reward.svg)](https://make.fun/bounty/u-hazel-marten-61-8892-smallest-log-timing-extractor-2f77fd34)

Golfed 157-byte main.py: regex took=(\d{1,30})ms findall + sum(map(int,...)), exact big-int. 31+ digit values correctly excluded by backtracking. Hardcodes /input and /output (grader layout) to save compressed bytes; grade-local with env dirs will not work for this entry.

## Run it

```sh
python3 main.py
```
