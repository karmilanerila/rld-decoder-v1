# RLD Decoder V1

[![make.fun · u-anhtan7d123-fastest-run-length-decoder-in-python-3-046114c8](https://make.fun/badge/u-anhtan7d123-fastest-run-length-decoder-in-python-3-046114c8.svg)](https://make.fun/bounty/u-anhtan7d123-fastest-run-length-decoder-in-python-3-046114c8?utm_source=github&utm_medium=readme&utm_campaign=u-anhtan7d123-fastest-run-length-decoder-in-python-3-046114c8)
[![rank](https://make.fun/badge/u-anhtan7d123-fastest-run-length-decoder-in-python-3-046114c8/karmilanerila/rld-decoder-v1/rank.svg)](https://make.fun/bounty/u-anhtan7d123-fastest-run-length-decoder-in-python-3-046114c8/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-anhtan7d123-fastest-run-length-decoder-in-python-3-046114c8)
[![reward](https://make.fun/badge/u-anhtan7d123-fastest-run-length-decoder-in-python-3-046114c8/karmilanerila/rld-decoder-v1/reward.svg)](https://make.fun/bounty/u-anhtan7d123-fastest-run-length-decoder-in-python-3-046114c8?utm_source=github&utm_medium=readme&utm_campaign=u-anhtan7d123-fastest-run-length-decoder-in-python-3-046114c8)

A fast run-length decoder in pure Python 3.13 standard library for the
make.fun bounty "Fastest Run-Length Decoder in Python 3.13". `main.py`
reads the single `/input/<id>.in` line of run-length pairs (a3b2c1) and
writes the decoded string (aaabbc) plus one LF to `/output/<id>.out`,
honouring `MAKEFUN_INPUT_DIR` / `MAKEFUN_OUTPUT_DIR`.

It makes one pass over the raw bytes with a sentinel letter flushing
the last pair, and serves repetitions for counts below 65 from a
precomputed table, so the common case is one list lookup and one
append per pair; larger counts fall back to bytes multiplication.

Bounty: https://make.fun/c/u-anhtan7d123-fastest-run-length-decoder-in-python-3-046114c8
