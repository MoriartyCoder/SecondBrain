What is performance is being measured? Tracking or/and detection
GAN as an option for data augmentaion? 
Edge-computing limitations?
What exactly am I detecting?
What about scale invariance?
Synthetic fog?
# Research points

 FPNs: Feature pyramid networks
Eval: SSD, YOLO/YOLOv8m, RT-DETER
Tracking: BoT-SORT, ByteTrack
Metric: mAP@50, mAP@0.5:0.95, $mAP_{small}$, mIoU, See: [[Dot Distance for Tiny Object Detection in Aerial Images]]


# Zu klären
## **Fixed threshold for precision and recall.**
**Fixed threshold for precision and recall.** The model returns every box with a confidence (0–1). To count hits and false alarms, you must pick a cut-off such as "only boxes above 0.4 count". Ultralytics picks this cut-off **anew in every evaluation**: whichever value gives the best F1 score. For example:

- Baseline: best cut-off 0.41 → precision 0.90, recall 0.70.
- With augmentation: best cut-off 0.18 → precision 0.80, recall 0.85.

These two P/R pairs were measured at different cut-offs, so comparing them is unfair. The same happens across groups: the "size ≤10px" group gets its own cut-off, but a real detector can't know the size of a drone before it detects it. In practice you deploy one fixed cut-off.

What this affects:

- **mAP50 and mAP50-95 are not affected**, because they average over all cut-offs. Your main comparison metric is fine.
- Only the P and R columns are affected. The false-alarm count already uses a fixed 0.25.

The fix would add P, R and F1 at a fixed 0.25 next to the existing values.

## ## What the sequence bootstrap would need

**Already there:**

- The evaluation already computes the statistics of **every single test image**: which boxes were found, their confidence, and whether they hit a target (`RecordDetectionValidator.image_stats`).
- `group_metrics(stats)` in [evaluate.py](vscode-webview://1ps33kb99n2eivqgkb7h66dvo9oupij4ivir4dqia0o5osbgpjjh/src/training/evaluate.py) already computes mAP from any list of such per-image statistics.
- Every test image's video is known (`dataset` + `seq` in `test_set.csv`).

So the bootstrap itself is short:

1. Draw 180 videos **with replacement**, so some appear twice and some not at all.
2. Collect the statistics of all images of the drawn videos.
3. Call `group_metrics` on that list.
4. Repeat 1,000 times. The middle 95 % of the 1,000 results is the confidence interval.

**What's missing:**

|#|Change|Where|
|---|---|---|
|1|**Save the per-image statistics.** They are thrown away after `test_metrics.json` is written. Save them per run as a compressed file, e.g. `test/frame_stats.npz` (statistics + dataset/seq/frame of each image). Same for each robustness test if wanted.|`evaluate.py`|
|2|**Bootstrap functions:** one interval for a single run and group (e.g. "mAP50 = 0.62 [0.57, 0.66]"), and a **paired comparison** of two runs (e.g. augmentation vs. baseline: "Δ = +0.03 [0.01, 0.05]"). Paired means both runs use the same drawn videos in each repetition, which gives much tighter intervals for differences. Groups (dataset, size) work the same way, with only that group's images in the drawn videos.|new `src/training/bootstrap.py`|
|3|**Notebook section in 08:** a table with intervals per experiment and group, and each experiment compared with the baseline.|`08_compare_runs.ipynb`|
|4|**Older runs** have no saved statistics. `-e` already runs a clean pass and could save them, so no retraining is needed.|`run.py` / `evaluate.py`|

Open points:

- **File size:** the model returns up to 300 boxes per image, and Ultralytics keeps even very unsure ones (conf ≥ 0.001) for mAP. With 40k images that could be tens of MB per run. I'd estimate that from a real run, not guess.
- **Run time:** 1,000 repetitions × computing mAP on 40k images probably takes a few minutes per comparison. That's fine in a notebook.
- **Seeds and bootstrap measure two different uncertainties.** Seeds measure how much the _training_ varies; the bootstrap measures how much the _choice of test videos_ matters. With several seeds, both can be combined: draw videos, average over the seeds, repeat.
- **Small groups get wide intervals.** For example, "size >50px" comes from only a few videos. That is honest, not a bug.


