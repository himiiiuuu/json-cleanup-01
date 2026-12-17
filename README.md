# JSON Cleanup Sprint

[![make.fun](https://make.fun/badge/u-kiencx-json-cleanup-sprint-one-program-perfect-7c6c2a88.svg)](https://make.fun)
[![rank](https://make.fun/badge/u-kiencx-json-cleanup-sprint-one-program-perfect-7c6c2a88/himiiiuuu/json-cleanup-01/rank.svg)](https://make.fun)
[![reward](https://make.fun/badge/u-kiencx-json-cleanup-sprint-one-program-perfect-7c6c2a88/himiiiuuu/json-cleanup-01/reward.svg)](https://make.fun)

Entry for the JSON Cleanup Sprint on [make.fun](https://make.fun):
`main.py` writes a 485-character Node.js 22 program to `/output/entry.txt`.

The program reads a JSON array of records from stdin, keeps the first
record for each `id` in one pass with a `Map`, sorts survivors by
ascending numeric `id` (direct comparison, so negative and large
safe-integer ids stay exact), and writes exactly the resulting JSON
array to stdout with every field preserved. Standard library only.
