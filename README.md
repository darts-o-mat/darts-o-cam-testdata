# darts-o-cam test data

Camera recordings for replaying and comparing dart detection in [darts-o-cam](https://github.com/darts-o-mat/darts-o-mat/tree/main/cmd/darts-o-cam). A regular Git clone includes the original images (about 1.4 GB). Git LFS is unnecessary.

| Dataset | Events | Images | Format |
| --- | ---: | ---: | --- |
| [001](datasets/001/) | 245 | 1,470 | PNG |
| [002: darts at the wires](datasets/002/) | 43 | 258 | JPEG |

Each event has a before and an after image from each of three cameras. Event numbers start at `001` in each dataset. Keep the filenames and images unchanged so comparisons use identical inputs.

## Replay a dataset

Each dataset includes a `config.json` with the camera calibration and three matching empty-board images. Replay uses the detection defaults of the version you run. Both datasets include `expected.csv`. See [001](datasets/001/) and [002](datasets/002/) for how the results were obtained.

With both repositories in the same parent directory, run this from the `darts-o-mat` checkout:

```sh
dataset=../darts-o-cam-testdata/datasets/001
go run ./cmd/darts-o-cam analyze -config "$dataset" -dir "$dataset/images" -csv
```

## Review differences

`expected.csv` is a comparison baseline. A difference alone cannot tell you which result is correct. Never overwrite the file with a new detector run.

For every difference, a human must inspect the before and after images from all cameras and decide the correct result. Record the decision even when the previous value was right:

1. If the evidence is clear, set `result` to the correct value and `review` to `confirmed`. If it is inconclusive, keep the previous value and set `review` to `unresolved`.
2. In the dataset README, record the event number, previous result, new detection, human decision and reason.

`unreviewed` means there is no recorded human decision for that event. `analyze -compare` compares only `event` and `result`, regardless of review status.

## Add a recording

Use the next numbered directory under `datasets/`. Describe the setup in its README and put the original files in `images/`. Save only the camera calibration in `config.json` alongside `images/`, with the empty-board files named to match the recording. Never include server credentials or camera tokens. For `analyze -compare`, provide an `expected.csv` with `event,result,review` and a row for every event.
