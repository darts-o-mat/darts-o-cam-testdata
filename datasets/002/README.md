# Dataset 002: darts at the wires

In `darts-messreihe`, 32 darts were placed by hand on both sides of the inner and outer wires of the triple and double rings in sectors 20, 6, 3 and 11. The cameras recorded ten rounds of three darts and one round of two, each followed by a takeout.

[expected.csv](expected.csv) covers all 43 events. The labels were reconstructed from the [documented measurement series](https://github.com/darts-o-mat/darts-o-mat/blob/78a668c/internal/cam/AGENTS.md#accuracy) and a replay using the repository calibration. There was no separate score sheet. Each sector has two triples, three singles, two doubles and one miss. For example, `6` is a single, `T6` a triple, `D6` a double and `M6` a miss beyond the double.

## Compare the recording

The included calibration and empty-board images match cameras 1, 3 and 2 respectively in the [source calibration](https://github.com/darts-o-mat/darts-o-mat/blob/78a668c/internal/cam/vision/testdata/calibration.json).

With both repositories in the same parent directory, run from the `darts-o-mat` checkout:

```sh
dataset=../darts-o-cam-testdata/datasets/002
go run ./cmd/darts-o-cam analyze -config "$dataset" \
  -dir "$dataset/images" -compare "$dataset/expected.csv"
```

An exact match prints `0 of 43 results differ`. The reconstructed results start as `unreviewed`. Every difference requires [human review](../../README.md#review-differences).
