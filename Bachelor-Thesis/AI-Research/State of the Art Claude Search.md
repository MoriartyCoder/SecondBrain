I'll check the literature first so the recommendations rest on sources I've verified rather than on memory.

The scope is workable, but too wide as stated. Two datasets, three augmentation modules and a proper ablation is already a full bachelor thesis. Plan it as a controlled ablation study with one clear question, not as an attempt to get the best mAP.

## What your datasets are

Neither is a detection dataset. Anti-UAV410 was published as a thermal infrared tracking benchmark, and CST Anti-UAV is designed for single-object tracking. That has consequences:

- **Splits:** the frames are correlated video, so use the official sequence-level splits. A random frame split leaks and inflates your numbers. Subsample frames too.
- **Labels:** you only have boxes, so copy-paste needs masks from somewhere. Ultralytics' built-in `copy_paste` is documented as segment copy-paste, so it won't work on your labels out of the box. Check this against your version.
- **Empty frames:** keep frames without a UAV as background images, because they train false-positive suppression. Check how each dataset marks absence, since many conversion scripts drop these frames.
- **Target size:** both datasets bin boxes by diagonal as tiny (≤10 px), small, normal and large. The comparison table lists 78,224 tiny, 155,202 small, 11,208 normal and 837 large boxes for CST, versus 17,071 / 126,649 / 97,942 / 196,735 for Anti-UAV410. I'm inferring the column order, so confirm it in the paper and recompute it on your converted labels. The two datasets are nearly opposite in size distribution, which is a useful experimental lever.
- **Geometry:** rotating or rescaling with interpolation can destroy a target of 10 px or less. Mosaic downscaling can erase it.

## Evaluation is the real thesis

CST is, by its own claim, the first dataset with complete manual frame-level attribute annotations. The attributes are occlusion, out-of-view, scale variation, thermal crossover, dynamic background clutter and complex dynamic background. Use these as your corner-case test slices. A corner-case augmentation claim without per-attribute results is only an assertion.

## State-of-the-art candidates

I can't pull live Google Scholar counts. The numbers below are aggregator snapshots, some stale. You have to verify them yourself.

| Candidate                                                        | What I verified                                                                                                                                                                     | Verdict                                                                                                                                   |
| ---------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------- |
| **Copy-Paste** (Ghiasi, CVPR 2021) plus **Kisantal et al. 2019** | CVPR 2021; one aggregator showed 924 citations. Kisantal oversamples images with small objects and pastes small objects many times.                                                 | Safest on the citation rule. It isn't new and was designed for COCO, so the contribution has to be the IR adaptation. **Primary choice.** |
| **IR-specific copy-paste:** BAG-CP, PGDA, AugTarget, TENet's ACB | BAG-CP pastes Gaussian-smoothed targets into sky regions. PGDA is in IEEE JSTARS 2022. AugTarget is from ICASSP 2023. TENet has an auto-augmented copy-paste bounding-box strategy. | I did not verify their citation counts. They target small-target segmentation, so treat them as design justification, not drop-in code.   |
| **Diff-Mosaic** (TGRS 2024)                                      | Evaluated with IoU, Pd and Fa, which are segmentation metrics. An aggregator showed 1 citation, probably stale.                                                                     | Too heavy for a bachelor primary. Use it in related work.                                                                                 |
| **SAHI** (ICIP 2022)                                             | Its fine-tuning augments the dataset by extracting patches and resizing them up.                                                                                                    | Optional. Your images are small, so slicing gains less.                                                                                   |
| **IRWT-YOLO** (Drones 2025)                                      | Its segmentation-based strategy uses SAM.                                                                                                                                           | Don't use it as your method, see below.                                                                                                   |

Copy-Paste is established, not state of the art in the recency sense. I won't pretend otherwise. If your supervisor wants something recent, the choice shifts to the IR-specific rows. Those have thin or unverified citation counts, so you'd be relying on the "really new" clause.

IRWT-YOLO is good critical-reading practice. Its augmentation is really label refinement, since SAM tightens the boxes. It reports YOLOv8 mAP50-95 rising from 22.7% to 42.5%. The paper also says the comparison dataset was unified after SAM processing. As far as I can tell the evaluation labels moved too, in which case the number says nothing about the detector. Check its Sections 4.3 and 4.4 yourself. SAM with box prompts is still a reasonable mask source for your copy-paste.

**Checking citations without SPIE:** Google Scholar, Semantic Scholar and Crossref (`is-referenced-by-count`, looked up by DOI) all give counts for free. Pick one source, note the date, and use it consistently. Abstracts on SPIE pages are normally visible without a subscription. Full text may come via your library, interlibrary loan, an arXiv or author copy, or your supervisor. Don't build your method on a paper you can't read, because you can't judge it.

## Sensor effects

- **Sources found:** a column fixed-pattern-noise simulation (He et al., Applied Optics 2018). A Sensors 2022 model covering pixel defects, non-uniformity and noise for uncooled IR sensors. DEAL, an arXiv 2025 paper that simulates thermal degradations such as stripe noise. DEAL is very new, so read it but don't depend on it.
- **My own list:** temporal noise, blur and defocus, dead and hot pixels, low-frequency non-uniformity, and dynamic-range or AGC effects. Each parameter needs a source or a stated, justified range.

Three rules apply:

1. **Justification:** the real recordings already contain these artifacts. Your argument is robustness to sensors not in the training data, so test cross-dataset (train on one, test on the other, both directions).
2. **Order:** apply geometric transforms and pasting first, and sensor effects last. Stripe noise is fixed to sensor columns, so flipping or mosaicking after adding it is unphysical.
3. **Strength:** define noise strength relative to target contrast, not as an absolute sigma. For a 5 px target, a fixed sigma can erase it.

Also, Ultralytics defaults include hue, saturation and value jitter of 0.015, 0.7 and 0.4. On gray images hue and saturation do nothing, so replace them with intensity gain, offset and gamma. Check whether your images are 1- or 3-channel.

## Corner cases

Tie each one to a dataset attribute so you can measure it.

- **Thermal crossover:** the target has a similar temperature to other objects or the background. Reduce target-to-background contrast when pasting. This is your own design, so define the contrast metric and check that augmented samples really are low-contrast.
- **Dynamic background clutter:** the clutter includes waves, leaves and birds. Paste unlabeled distractors as hard negatives. SIRST-5K's negative sample augmentation is the reference. The datasets have no labeled birds, so you must decide where the distractors come from.
- **Tiny targets and scale variation:** Kisantal-style oversampling and multi-paste.
- **Occlusion:** check each dataset's annotation protocol for occluded targets before deciding how to label synthetic occlusions.

## Experiment design

- **Baselines:** use two. A is the default YOLO setup. B is the default with hue and saturation jitter disabled. Compare against B, or you credit your method for fixing a bad default.
- **Ablation:** run each module alone, then combined, with fixed epochs. Use online augmentation so the data volume stays constant. Run at least 3 seeds and report mean ± std. Differences inside seed noise are not results.
- **Metrics:** report mAP50-95, plus recall per size bin and per CST attribute, plus false positives on empty frames. For tiny boxes, 1 px of label jitter dominates mAP50-95, so interpret it carefully.
- **Leakage:** augment only the training split and tune on validation.
- **Copy-paste ablations:** vary placement (random, same-image, context-aware) and blending (hard versus smoothed edges). A box-shaped patch with mismatched gray levels leaves visible seams the detector can learn. That is my reasoning, so test it.

## Next steps

1. Convert one dataset to YOLO format and recompute the size distribution from your labels.
2. Read Ghiasi and Kisantal in full, then look up current counts for your shortlist and tabulate them with source and date.
3. Train baselines A and B on the official splits and report per-size and per-attribute numbers.

One question decides the plan: does your supervisor accept an established method like Copy-Paste (2021) as the "state of the art" requirement, or do they expect something from roughly the last two to three years?