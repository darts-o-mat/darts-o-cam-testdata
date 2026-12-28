# Dataset 001

Source recording: `darts`. Events `001` through `245` contain 1,470 PNG images from three cameras. The included calibration and empty-board images match cameras 3, 2 and 1 respectively in the [source calibration](https://github.com/darts-o-mat/darts-o-mat/blob/78a668c/internal/cam/vision/testdata/calibration.json).

[expected.csv](expected.csv) contains provisional results from `darts-o-cam analyze` at [78a668c](https://github.com/darts-o-mat/darts-o-mat/commit/78a668c) using the included calibration and default detection settings. Only these five hits have been visually confirmed:

| Event | 102 | 103 | 112 | 217 | 218 |
| --- | --- | --- | --- | --- | --- |
| Result | 2 | 15 | 17 | 4 | T16 |

With both repositories in the same parent directory, run from the `darts-o-mat` checkout:

```sh
dataset=../darts-o-cam-testdata/datasets/001
go run ./cmd/darts-o-cam analyze -config "$dataset" \
  -dir "$dataset/images" -compare "$dataset/expected.csv"
```

Every difference requires [human review](../../README.md#review-differences). The other 240 results may contain detection errors.
