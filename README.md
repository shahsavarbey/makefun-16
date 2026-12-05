# Vibration Trend Classification and Onset Estimation

[![make.fun · vibration](https://make.fun/badge/u-quick-pika-95-7579-vibration-trend-classification-8b5c2a08.svg)](https://make.fun/bounty/u-quick-pika-95-7579-vibration-trend-classification-8b5c2a08?utm_source=github&utm_medium=readme&utm_campaign=vibration)
[![rank](https://make.fun/badge/u-quick-pika-95-7579-vibration-trend-classification-8b5c2a08/shahsavarbey/makefun-16/rank.svg)](https://make.fun/bounty/u-quick-pika-95-7579-vibration-trend-classification-8b5c2a08/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=vibration)
[![reward](https://make.fun/badge/u-quick-pika-95-7579-vibration-trend-classification-8b5c2a08/shahsavarbey/makefun-16/reward.svg)](https://make.fun/bounty/u-quick-pika-95-7579-vibration-trend-classification-8b5c2a08?utm_source=github&utm_medium=readme&utm_campaign=vibration)

`main.py` (Python 3.13, standard library only) reads an irregularly sampled vibration series and classifies its baseline trend — sustained rise, step to a stable plateau, spike with recovery, no change, or insufficient data — and estimates the onset time of any change. It works in log space, excludes low inactive/floor readings, removes isolated glitches, finds a change point with a rank-based separation test under the competition's confirmation gates, and re-estimates the onset of a gradual rise from the first sustained departure from the baseline.

Run: `python3 main.py` — reads `/input/*.in` (or `$MAKEFUN_INPUT_DIR`), writes matching `/output/*.out` (or `$MAKEFUN_OUTPUT_DIR`).
