# YOLO Models in Anti-UAV / Drone Detection (Visible and Thermal IR): Literature Overview and Justification for YOLOv8m

YOLOv8m is a defensible choice for your thesis. In the infrared anti-UAV papers on your list, YOLOv8 is the baseline that new models are measured against (IRWT-YOLO reports all of its gains "compared to YOLOv8").[1] The medium size is a common choice when a study is about training strategy or augmentation rather than architecture. Newer versions do score higher on COCO: the Ultralytics README lists YOLO26m at 53.1 mAP50-95 (52.5 end-to-end) with 20.4 M parameters, against 50.2 for YOLOv8m, but a gap of about three points is small next to the effect sizes that augmentation studies report. Your main risk is not the version but small-target handling (input resolution, tiling), so argue on comparability and controlled-variable grounds rather than "state of the art".

## TL;DR

- **Which YOLOs your sources use:** your reference list covers almost every YOLO generation, from YOLOv4 (HIT-UAV baseline) through YOLOv5 n/s/m (Bhattacharya IR drones; Munir; Birkental), YOLOv7 (Pereira EO/IR) and YOLOv8 n–x (Soeleman, IRWT-YOLO, Liu YOLOv8s, Üstün & Çiğla), to YOLO11 n/m (Zamani YOLO11n; Laroca YOLO11m, Drone-vs-Bird 2025 winner). About half of the 56 entries (benchmarks for trackers, IR small-target segmentation, noise/physics, augmentation theory, ethics) use no YOLO at all.
- **Trend:** the anti-UAV field moved from YOLOv2/v3 (2020–2021) to YOLOv4/v5 (2021–2022), then to YOLOv7/v8 (2023–2025), and is now shifting to YOLO11. Lightweight papers modify n/s models for edge devices, while benchmark and augmentation studies prefer the medium size (YOLOv5m, YOLOv8m, YOLO11m).
- **Recommendation:** keep YOLOv8m as a fixed, controlled detector. Justify it by comparability (it is the IRWT-YOLO baseline and widely used), its anchor-free design, the mature Ultralytics tooling, and its balanced 25.9 M parameters / 50.2 COCO mAP. Pre-empt the "why not the newest?" objection with one replication run on YOLO11m, and handle tiny IR targets explicitly with a higher input size or tiling.

## Key Findings

1. **YOLOv8 is the main comparison point for infrared anti-UAV detection in your sources.** IRWT-YOLO (Drones 2025) is built on YOLOv8. It replaces C2f blocks with BiFormer and adds a fourth detection head, and it reports all of its improvements relative to YOLOv8 on SIRSTv2, IRSTD-1k and the 3rd Anti-UAV dataset.[1] Liu et al. (SPIE ICOMV 2025) also use YOLOv8s as their baseline on DUT Anti-UAV.[2] Choosing YOLOv8 therefore puts your numbers on the same footing as these papers.
2. **The medium size is typical in benchmark and augmentation studies.** Bhattacharya et al. compared YOLOv5n/s/m on IR drone images. YOLOv5m was best (0.968/0.740 vs 0.955/0.732 for v5n) at 20.9 M parameters and 47.9 GFLOPs.[3] Soeleman et al. trained all five YOLOv5 and YOLOv8 sizes on HIT-UAV thermal imagery, and YOLOv8m gave the best mAP@0.5 (0.855).[4] Birkental et al. chose YOLOv5m for a fog-augmentation study, and Laroca et al. won the 2025 Drone-vs-Bird challenge with YOLO11m.[5][6][7]
3. **Holding the architecture fixed is an accepted design for augmentation research.** Birkental et al. write: "Fixing a single architecture as a controlled variable ensures that measured changes in mAP are attributable solely to fog severity rather than architectural differences; cross-architecture comparison is left as future work."[7] Üstün & Çiğla say their IR augmentation "is independent of neural network architectures for object detection".[8][9]
4. **Augmentation effects are much larger than the gaps between YOLO versions.** Munir et al. report that the best model loses up to 50.62 mAP points in torrential rain, 52.40 under high noise and 77.0 under high motion blur, and that weather-aware training recovers +35.4, +39.3 and +44.9 points for YOLOv5.[7][10] Birkental et al. report that degradation is front-loaded across light-to-moderate fog (β ≈ 0.05–0.10), with a 96% drop in mAP@0.5:0.95 from clear to thickest fog, and that fog-aware training adds up to +0.320 mAP@0.5:0.95 at a cost of only 9.1% clear-sky accuracy. On COCO, by contrast, YOLO11m beats YOLOv8m by only 1.3 mAP points.[11]
5. **Newer is not always more robust.** Birkental et al. justify YOLOv5m by stating that Munir et al. "demonstrate it outperforms later YOLO generations under adverse weather conditions".[7] You can use this to argue that version recency is not a proxy for robustness on degraded imagery.
6. **The main weakness of every YOLO here is small IR targets.** IRWT-YOLO's authors note that IR weak targets "occupy only a few pixels", with low SNR and lost detail after downsampling.[1] Laroca et al. raised mAP50 from 0.5523 (whole image) to 0.7390 with multi-scale tiling.[6][12] Üstün & Çiğla likewise found that tiling "clearly improves small object detection performance".[13]

## Details

### (a) Your reference list, paper by paper

**Papers that use or evaluate YOLO**

- **[1] Pereira et al., Drones 2024.** Detector: YOLOv7 combined with a ByteTrack tracker (tracking-by-detection). Modality: EO (RGB) and IR, used separately and with decision-level and pixel-level fusion. Dataset: their own spatially and temporally aligned EO/IR UAV dataset, with bias removal and data augmentation. Results: average precision 88.4%, recall 85.4%, mAP@0.5 88.5%. Decision-level fusion improved recall and precision at a lower frame rate, and pixel-level fusion brought no gain.[14] The abstract does not state the YOLOv7 size.
- **[3] Cheng et al., IRWT-YOLO, Drones 2025.** A modified YOLOv8. It uses SAM-based background suppression as a segmentation-based augmentation and relabelling step, BiFormer in backbone layers 2 and 4, DCPPA and RCSCAA modules, and an extra small-object head (4 heads instead of 3). Modality: thermal IR. Datasets: SIRSTv2, IRSTD-1k and the 3rd Anti-UAV dataset. Results: +15.5% precision on SIRSTv2, +14.5% recall on IRSTD-1k and +21.0% mAP50-95 on 3rd Anti-UAV, all versus YOLOv8.[1] A results table lists IRWT-YOLO at 89.5 mAP50 and 44.8 mAP50-95.[1] The baseline YOLOv8 size was not visible in the sections I read. A secondary table in a 2025 Symmetry paper lists IRWT-YOLO at "mAP@0.5: 85.6%, mAP@0.5:95: 85.7%", which is internally implausible, so cite the original paper.[15]
- **[7] Bhattacharya et al., dtec.bw 2022.** Detectors: EfficientDet (D0 and others) and YOLOv5n/s/m. Modality: IR. Dataset: a public database plus the authors' own IR drone videos, manually labelled. Results: YOLOv5n 0.955/0.732, YOLOv5s 0.963/0.734, YOLOv5m 0.968/0.740.[3] The two columns are most likely mAP@0.5 and mAP@0.5:0.95, but check the table header. The YOLOv5 models "perform admirably".[3]
- **[9] Zamani & Abedini, ICEE 2026.** Detector: YOLO11n ("YOLOv11 Nano"). Purpose: evaluating augmentation, specifically a context-aware Mosaic and HSV-adaptation pipeline versus Copy-Paste and MixUp. Modality: RGB. Data: "four standard datasets" plus a fog generalisation test. The authors report better mAP in all scenarios and no Copy-Paste artifacts.[16] A later distillation paper (CSCWD, arXiv 2609.30395) reuses it as the "CA-YOLO11n" baseline on Drone-vs-Bird.[17][18]
- **[10] Munir et al., Drones 2024.** Detectors: YOLOv5, YOLOv8 and YOLO-NAS, with Faster R-CNN and RetinaNet as non-YOLO context.[19] Modality: RGB. Dataset: UAV-AWID, a Complex Background Dataset with 9,725 training, 2,767 validation and 2,528 test images, plus synthetic rain, noise and motion-blur test sets. Purpose: robustness benchmark and weather-augmented training.[10] Results are given in Key Findings #4. Birkental et al. state that Munir benchmarked YOLOv5m;[7] I did not verify the sizes directly from Munir's text.
- **[11] Birkental et al., arXiv 2026.** Detector: YOLOv5m (about 21.2 M parameters, COCO-pretrained, 640 px input, 300 epochs). Modality: RGB only from Anti-UAV300, with 280,067 annotated boxes across 160 training, 67 validation and 91 test sequences at 1920×1080, a median target scale of 86 px and only 27 "tiny" instances. Purpose: evaluating fog augmentation at ten severity levels, comparing a clear-trained baseline with a fog-aware model. Results: a 96% mAP@0.5:0.95 drop from clear to thickest fog, a gain of up to +0.320 from fog-aware training, and a 9.1% loss in clear-sky accuracy. Its model-choice paragraph is a good template for your thesis.
- **[12] Dong et al., "Securing the Skies" survey (arXiv 2504.11967; also CVPRW 2025, DOI 10.1109/CVPRW67362.2025.00663).** A survey with no own model. It catalogues YOLO-based anti-UAV work: EDGS-YOLOv8 at 0.971 mAP@0.5 on DUT Anti-UAV; an IR YOLOv8 with BiFormer at 0.948 on Anti-UAV and 0.927 on Anti-UAV410;[20][21] YOLOv9 with a Kalman filter tracker at 66.42% success on Anti-UAV and up to 86 FPS; and YOLOv5- and YOLOX-based hybrid trackers in the Anti-UAV challenges.[22][23] The figures come from the survey's tables and a third-party summary. The survey's framing is that "YOLO variants are favored for their balance between speed and accuracy".[23]
- **[13] Soeleman et al., RIA 2023.** Detectors: YOLOv5 and YOLOv8, sizes n, s, m, l and x. Modality: thermal IR. Dataset: HIT-UAV (2,898 images; classes Person, Car, Bicycle, OtherVehicle, DontCare). YOLOv8m was best at mAP@0.5 = 0.855, ahead of YOLOv4-tiny (0.504), Faster R-CNN (0.768) and YOLOv4 (0.847).[4] Note that this is drone-borne detection of ground objects, not anti-UAV, but it is a direct precedent for YOLOv8m on thermal imagery.
- **[14] Liu et al., SPIE ICOMV 2025.** A lightweight modified YOLOv8 with a YOLOv8s baseline.[2] Dataset: DUT Anti-UAV (RGB). Result: 91.7% mAP@0.5 at 10.3 MB, +1.5% over YOLOv8s.[2] These figures come from the abstract on the SPIE proceedings page; the full text was not accessible.
- **[16] Suo et al., HIT-UAV, Scientific Data 2023.** Baselines: YOLOv4 and YOLOv4-tiny (Darknet), plus Faster R-CNN (ResNet-101) and SSD-512 (MMDetection).[24] Modality: thermal IR, drone-borne, persons and vehicles.[25] Results at mAP@0.5: YOLOv4 84.75%, YOLOv4-tiny 50.38%, SSD-512 85.6%, Faster R-CNN 76.8%.[26]
- **[21] Üstün & Çiğla, CVPRW 2025 (Anti-UAV workshop).** Detector: YOLOv8. The authors chose a YOLO-based detector after finding that "YOLOv8 performs much better" than an alternative, and used it in the challenge.[13] The size is not confirmed. Modality: IR. Dataset: the Anti-UAV challenge data, including analysis of seasonal drift. Purpose: IR-specific augmentation and tiling.[8] Some extracted metrics look like baseline→proposed pairs (for example 0.75→0.80 and 0.27→0.63 for mAP50, precision or recall), but the table labels were not verified, so check the PDF before quoting them.[13] Page numbers differ between CVF (6657–6666) and IEEE Xplore (6593–6602).[9][27][28]
- **[26] Laroca et al., IJCNN 2025.** Detector: YOLO11m (Ultralytics, 640 px input, drone and bird classes). Method: the full frame plus four overlapping 55% crops merged with NMS, copy-paste augmentation and temporal interpolation.[6][29] Modality: RGB. Data: the Drone-vs-Bird challenge set (77 videos) plus USC-GRAD-STDdb, Svanström's visible-light data and DUT Anti-UAV.[30] Results: validation mAP50 of 0.7390 with multi-scale processing versus 0.5523 on whole images, and 1st place in the 8th WOSDETC Drone-vs-Bird challenge[6] (according to arXiv v2; v1 said "top-3").[5][12][30]

**Papers that use no YOLO model, or where none could be verified**

- **[4]/[5] Jiang et al., Anti-UAV (arXiv 2021 / IEEE TMM 2023).** No YOLO.[31] This is a tracking benchmark with 318 RGB-T video pairs and more than 580k boxes. It evaluates about 20 trackers (SiamRCNN and GlobalTrack were strongest on IR) and proposes DFSC training.[7][10]
- **[6] Huang et al., Anti-UAV410 (TPAMI 2024).** No YOLO in the proposed method. It is a thermal IR tracking benchmark (410 sequences, 438k boxes)[32] and proposes the SiamDT tracker (Swin Transformer, dual-semantic RPN). Check the issue number: you cite no. 5, while other sources list 46(6), 2852–2865.[22][33]
- **[8] Wang et al., "Towards Visible and Thermal Drone Monitoring" (APSIPA Trans. 2019).** No YOLO. It uses Faster R-CNN with an MDNet tracker and CycleGAN-based thermal augmentation.[34][35][36][37]
- **[34] Xie et al., CST Anti-UAV (2025).** No YOLO. It benchmarks 20 single-object trackers; the best on CST reached 35.92 state accuracy, versus 67.69% for SiamDT on Anti-UAV410.[38][39]
- **[22] Uzun et al. (CVPRW 2022, turbulence augmentation) and [23] Wu et al. (GRSM survey 2022).** I could not verify which detectors they used. Check the papers before citing them as YOLO evidence.
- **[28] AugTarget (ICASSP 2023), [29] PGDA (JSTARS 2022), [31] Li et al. (JSTARS 2025), [47] SIRST-5K, [48] Tong et al., [49] Xiao et al., [51] Diff-Mosaic.** These are infrared small-target detection papers that mostly use segmentation-style networks evaluated with mIoU and Pd/Fa.[40] I found no evidence of YOLO use, but this was not verified paper by paper.
- **[50] SAHI (ICIP 2022), [53] Kisantal et al. 2019, [15] Zoph et al. 2019, [46] Ghiasi et al. 2021.** These are augmentation and inference methods for detection in general. I did not verify that they include YOLO experiments (Kisantal is commonly associated with Mask R-CNN, which I have not verified), so cite them for the method, not as YOLO evidence.
- **Not applicable (no detector):** [2] Albumentations docs; [17] IR super-resolution review; [18] He et al. IR machine-vision review; [19] tracking survey; [20] Kim et al. (classification CNN); [24] Shorten & Khoshgoftaar; [25] Ramírez-Agudelo et al. (classification); [27] Xu et al. dot distance (aerial tiny objects; no YOLO verified); [30] Deng et al. (classical entropy filter); [32], [35]–[45] (noise, physics, degradation); [33] Wallrabe et al. (textbook); [52] AutoAugment and [56] RandAugment (augmentation policies, mainly classification); [54], [55] (ethics context).

### (b) Additional YOLO-based anti-UAV papers (beyond your list)

- **Singha & Aydin, "Automated Drone Detection Using YOLOv4", Drones 5(3):95, 2021, DOI 10.3390/drones5030095.** YOLOv4, RGB, 1,916 drone and 479 bird images. Results: mAP 74.36%, precision 0.95, recall 0.68, F1-score 0.79, and on video 20.5 FPS for the DJI Phantom III and 19.0 FPS for the DJI Mavic Pro. Citations: Scopus 130 and Crossref 116 on MDPI's page; a Google Scholar snapshot showed about 156.[41][42] This is one of the most-cited YOLO drone-detection papers in Drones.
- **Isaac-Medina et al., ICCVW 2021, DOI 10.1109/ICCVW54120.2021.00142.** Benchmarks YOLOv3, Faster R-CNN, SSD512 and DETR on Anti-UAV (RGB and IR), MAV-VID and Drone-vs-Bird. YOLOv3 gave the best overall precision ("as high as 0.986 mAP", on the Anti-UAV RGB set) and ran at 36.0 FPS; for small UAVs the paper reports a maximal small-object AP of 0.533 via YOLOv3 but also calls Faster R-CNN best suited to small UAVs (up to 0.770), so check the table before citing either. Faster R-CNN trained on IR and tested on RGB still reached 0.828 mAP, while the reverse direction dropped Anti-UAV IR mAP to 0.644.
- **Svanström, Englund & Alonso-Fernandez, ICPR 2020, DOI 10.1109/ICPR48806.2021.9413241,** and the journal follow-up (Drones 2022). YOLOv2 detectors on thermal IR and visible video.[6] IR F1 was 0.7601 versus 0.7849 for visible, which shows thermal cameras are feasible for drone detection.[43][44]
- **Zhao et al., DUT Anti-UAV, IEEE T-ITS 2022, DOI 10.1109/TITS.2022.3177627.** RGB detection benchmark (10,000 images) testing 14 detectors.[6] Cascade R-CNN was the most accurate and YOLOX (ResNet18 backbone) the fastest.[45][46] It is the standard dataset for many YOLOv8 variants.
- **YOLOv8 variants for anti-UAV (MDPI, 2024–2025):** IASL-YOLO (Drones 9(5):325, DOI 10.3390/drones9050325; YOLOv8s baseline, 92.4 mAP@0.5 on an Anti-UAV dataset according to a third-party table); DRBD-YOLOv8 (Sensors 24(22):7148, DOI 10.3390/s24227148); YOLOv8N-Drone with DeepSORT (Drones 9(8):551, DOI 10.3390/drones9080551);[47][48][49] and EDGS-YOLOv8 (Drones 2024; 0.971 on DUT Anti-UAV and 0.934 on Det-Fly according to Dong et al.).[15][20][47][49] These show that YOLOv8n/s became the default base for lightweight anti-UAV models.
- **YOLO11-based (2025–2026):** a lightweight YOLO11n anti-UAV detector (Applied Sciences 16(15):7423) and a YOLO-based multi-scale framework (Symmetry 17(9):1519).[15][50] These show the field moving to YOLO11.

### (c) Synthesis: trends, sizes, rationales, weaknesses

**Version timeline (from the sampled papers, not a systematic count):**

|Period|Dominant YOLO|Representative anti-UAV / IR-drone works|
|---|---|---|
|2020–2021|YOLOv2, YOLOv3|Svanström (v2, IR+RGB); Isaac-Medina (v3)|
|2021–2022|YOLOv4, YOLOv5|Singha & Aydin (v4); HIT-UAV (v4); Bhattacharya (v5n/s/m, IR)|
|2023–2025|YOLOv7, YOLOv8|Pereira (v7); Soeleman (v8m); IRWT-YOLO (v8); Liu (v8s); IASL/DRBD/EDGS (v8); Üstün (v8); Munir (v5/v8)|
|2025–2026|YOLO11 (YOLO12/YOLO26 emerging)|Laroca (11m, challenge winner); Zamani (11n); YOLO11n variants|

**Sizes:** architecture-modification papers aimed at edge deployment start from n or s (IASL v8s, Liu v8s, YOLOv8N-Drone, Zamani 11n). Benchmark, augmentation and challenge papers prefer m (Bhattacharya v5m best, Soeleman v8m best, Birkental v5m, Laroca 11m). L and x sizes are rare in anti-UAV work because real-time constraints dominate.

**Reasons authors give for their choice:**

- **Speed/accuracy and real-time operation.** Dong et al. say "YOLO variants are favored for their balance between speed and accuracy".[23] Soeleman et al. say "YOLO excels in both precision and speed".[4]
- **Comparability with prior work.** Birkental et al. chose YOLOv5m so that "degradation results reported here are directly comparable" to Munir et al.[7]
- **Small-object handling in newer versions.** IRWT-YOLO cites YOLOv8's multi-scale backbone as "improving the detection of small objects in complex scenes".[1]
- **Ecosystem.** Both YOLOv5 and YOLOv8 "were developed by Ultralytics" (Soeleman), and Laroca et al. specify augmentation "following the naming conventions employed in the Ultralytics framework".[4][6]
- **Empirical pre-selection.** Üstün & Çiğla picked YOLOv8 after it performed better in their tests.[13]

**Known weaknesses:**

- **Tiny targets.** Anti-UAV410 defines tiny targets as bounding boxes with a diagonal below 10 pixels, and CST Anti-UAV contains 4.5 times more such targets than earlier datasets; targets this small are lost through stride-32 downsampling. Common fixes are a P2 head, tiling/SAHI and higher input resolution.
- **Low SNR and clutter.** These cause false alarms from clouds, birds and insects, which is why IRWT-YOLO adds background suppression.[1]
- **Adverse weather.** Degradation is severe and front-loaded (Munir; Birkental).[7][10]
- **Domain shift.** HIT-UAV detectors perform better than on visible datasets because thermal images contain less irrelevant information, but seasonal and thermal drift in IR (Üstün) means augmentation remains necessary.[8][13][25][51]

### (d) Ready-to-use argumentation: why YOLOv8m

**Arguments for YOLOv8:**

1. **Comparability.** YOLOv8 is the explicit reference model for the closest infrared anti-UAV work on your list (IRWT-YOLO reports all of its gains against it).[1] It is also the baseline for a family of DUT Anti-UAV and Anti-UAV variants (Liu v8s, IASL v8s, EDGS, DRBD).[2][47][52] Results on YOLOv8m can therefore be placed next to published numbers.
2. **Architecture.** According to Terven et al. (3,240 Semantic Scholar citations),[53] "YOLOv8 uses an anchor-free model with a decoupled head to process objectness, classification, and regression tasks independently", with CIoU/DFL box losses and a C2f backbone.[54] Anchor-free prediction avoids having to tune anchor priors for drone shapes and sizes in a few-pixel IR regime.
3. **Maturity and reproducibility.** YOLOv8 has been stable since 2023 and has extensive documentation and a built-in augmentation pipeline (Mosaic, HSV, Copy-Paste, MixUp), which is exactly what an augmentation thesis manipulates. It also has a deterministic CLI/API, so others can reproduce your runs.
4. **The medium size is the balanced point.** YOLOv8m has 25.9 M parameters, 78.9 GFLOPs and 50.2 COCO mAP50-95, with 1.83 ms A100 TensorRT and 234.7 ms CPU ONNX latency.[55] It is large enough not to be capacity-limited (Zamani et al. note that nano models "possess limited learning capacity") and still real-time on a GPU.[56] It also has precedent: YOLOv8m was the best of all ten YOLOv5/v8 sizes on thermal HIT-UAV (Soeleman), and YOLOv5m was the best YOLOv5 size on IR drones (Bhattacharya).[3][4]
5. **Controlled-variable design.** For an augmentation thesis, the detector is held fixed, as in Birkental et al. and Munir et al.[7] The augmentation effects you measure (often tens of mAP points under degradation) will dominate any version effect of about 1 COCO mAP point.

**Counterarguments and how to address them:**

- _"YOLO11m is better and smaller."_ This is true on COCO: 51.5 vs 50.2 mAP with 20.1 M vs 25.9 M parameters (−22%).[11][57] YOLO11m also won Drone-vs-Bird 2025.[5] **Response:** the gap is small and measured on COCO, not on IR drones. Because Ultralytics keeps the same API, you can cheaply replicate your best augmentation configuration on YOLO11m as a robustness check showing the finding transfers across versions. This turns the objection into a strength.
- _"Why not YOLOv9, YOLOv10 or YOLO12?"_ These are research-codebase architectures (PGI/GELAN, NMS-free training, attention-centric design) with fewer anti-UAV IR baselines to compare against. Munir and Birkental also suggest that newer generations are not automatically more robust under degradation.[7]
- _"YOLO fails on tiny IR targets."_ Acknowledge this, then mitigate it: use a higher `imgsz` (for example 1024–1280), tiling or SAHI at inference, and possibly a P2 head. Report results separately by target size, for example tiny targets with a bounding-box diagonal below 10 px as defined by Anti-UAV410 (CST Anti-UAV contains 4.5 times more such targets than earlier datasets).
- _"Trackers dominate the Anti-UAV benchmarks."_ Yes ([4]–[6], [34]). Frame your work as per-frame detection, which feeds tracking-by-detection (Pereira: YOLOv7 + ByteTrack).[14]

**Suggested thesis sentence:** "We adopt YOLOv8m as a fixed detector, since YOLOv8 is the reference baseline in recent infrared anti-UAV work (e.g., IRWT-YOLO) and the medium variant offers a favourable accuracy–latency trade-off (25.9 M parameters, 50.2 COCO mAP50-95); holding the architecture constant ensures that performance differences are attributable to the augmentation strategy, following the controlled-variable design of Birkental et al. and Munir et al."

### (e) Summary table

|Paper|Year|YOLO version & size|Modality|Dataset|Purpose|Citations (approx.)|
|---|---|---|---|---|---|---|
|[1] Pereira et al.|2024|YOLOv7 (size n/r)|RGB + IR|Own EO/IR|Detection + ByteTrack, fusion|n/r|
|[3] IRWT-YOLO|2025|Modified YOLOv8 (baseline v8)|IR|SIRSTv2, IRSTD-1k, 3rd Anti-UAV|New model + SAM augmentation|n/r|
|[4]/[5] Jiang et al. Anti-UAV|2021/2023|None|RGB-T|Anti-UAV300|Tracking benchmark|213 (S2)|
|[6] Huang et al. Anti-UAV410|2024|None|IR|Anti-UAV410|Tracking benchmark|199 (S2)|
|[7] Bhattacharya et al.|2022|YOLOv5n/s/m (m best)|IR|Own + public IR|Detection|n/r|
|[8] Wang et al.|2019|None (Faster R-CNN)|RGB + IR|USC Drone|Detection + augmentation|n/r|
|[9] Zamani & Abedini|2026|YOLO11n|RGB|4 datasets + fog|Augmentation evaluation|n/r (new)|
|[10] Munir et al.|2024|YOLOv5, YOLOv8, YOLO-NAS|RGB|UAV-AWID|Robustness + weather augmentation|n/r|
|[11] Birkental et al.|2026|YOLOv5m|RGB|Anti-UAV300|Fog augmentation|n/r (new)|
|[12] Dong et al. survey|2025|Survey (v5/v8/v9/X)|All|–|Survey|n/r|
|[13] Soeleman et al.|2023|YOLOv5 & v8 n–x (v8m best)|IR|HIT-UAV|Detection (UAV-borne)|n/r|
|[14] Liu et al.|2025|YOLOv8s-based|RGB|DUT Anti-UAV|Lightweight model|n/r|
|[16] Suo et al. HIT-UAV|2023|YOLOv4, YOLOv4-tiny|IR|HIT-UAV|Dataset baselines|n/r|
|[21] Üstün & Çiğla|2025|YOLOv8 (size n/r)|IR|Anti-UAV challenge|IR augmentation + tiling|n/r|
|[26] Laroca et al.|2025|YOLO11m|RGB|Drone-vs-Bird|Multi-scale + augmentation|n/r|
|[34] Xie et al. CST|2025|None|IR|CST Anti-UAV|Tracking benchmark|n/r|
|Singha & Aydin|2021|YOLOv4|RGB|Drone + bird|Detection|~130 Scopus / ~156 GS|
|Isaac-Medina et al.|2021|YOLOv3 (+FRCNN, SSD, DETR)|RGB + IR|Anti-UAV, MAV-VID, DvB|Benchmark|n/r|
|Svanström et al.|2020|YOLOv2|RGB + IR|Own multi-sensor|Detection + tracking|n/r|
|Zhao et al. DUT|2022|YOLOX among 14 detectors|RGB|DUT Anti-UAV|Benchmark|n/r|
|Terven et al. review|2023|v1–v8, NAS|–|–|YOLO review|3,240 (S2)|

n/r = not retrieved in this research. Fill these in from Google Scholar or the Semantic Scholar API before submission.

### (f) Bibliography entries (for your reference manager)

**Anti-UAV / drone detection (beyond your list)**

- S. Singha, B. Aydin, "Automated Drone Detection Using YOLOv4," _Drones_, 5(3):95, 2021. doi:10.3390/drones5030095.
- B. K. S. Isaac-Medina, M. Poyser, D. Organisciak, C. G. Willcocks, T. P. Breckon, H. P. H. Shum, "Unmanned Aerial Vehicle Visual Detection and Tracking using Deep Neural Networks: A Performance Benchmark," ICCVW 2021. doi:10.1109/ICCVW54120.2021.00142.
- F. Svanström, C. Englund, F. Alonso-Fernandez, "Real-Time Drone Detection and Tracking With Visible, Thermal and Acoustic Sensors," ICPR 2020. doi:10.1109/ICPR48806.2021.9413241.
- J. Zhao, J. Zhang, D. Li, D. Wang, "Vision-Based Anti-UAV Detection and Tracking," _IEEE T-ITS_, 2022. doi:10.1109/TITS.2022.3177627.
- Y. Dong et al., "Securing the Skies: A Comprehensive Survey on Anti-UAV Methods, Benchmarking, and Future Directions," CVPRW 2025. doi:10.1109/CVPRW67362.2025.00663 (arXiv:2504.11967).[21]
- "Lightweight UAV Detection Method Based on IASL-YOLO," _Drones_, 9(5):325, 2025. doi:10.3390/drones9050325.
- P. Jiang, X. Yang, Y. Wan, T. Zeng, M. Nie, Z. Liu, "DRBD-YOLOv8: A Lightweight and Efficient Anti-UAV Detection Model," _Sensors_, 24(22):7148, 2024. doi:10.3390/s24227148.
- "Research on Lightweight Tracking of Small-Sized UAVs Based on the Improved YOLOv8N-Drone Architecture," _Drones_, 9(8):551, 2025. doi:10.3390/drones9080551.
- R. Laroca, M. dos Santos, D. Menotti, IJCNN 2025. doi:10.1109/IJCNN64981.2025.11227421 (arXiv:2504.19347).[6]

**Your list, corrected or completed details**

- [8] Y. Wang et al., "Towards Visible and Thermal Drone Monitoring with Convolutional Neural Networks," _APSIPA Trans. Signal Inf. Process._, 8, e5, 2019. doi:10.1017/ATSIP.2018.30.[58]
- [9] arXiv:2604.19999, DOI 10.1109/ICEE70628.2026.11710697.[16]
- [12] Also published in CVPRW 2025 (DOI above); cite the peer-reviewed version.
- [14] Proc. SPIE vol. 13732 (ICOMV 2025). doi:10.1117/12.3071915.
- [16] J. Suo et al., _Scientific Data_ 10:227, 2023. doi:10.1038/s41597-023-02066-6.[24][59]
- [21] doi:10.1109/CVPRW67362.2025.00656. Check the pages (CVF 6657–6666 vs IEEE 6593–6602).[9][27][28]

**Primary YOLO references**

- J. Redmon, S. Divvala, R. Girshick, A. Farhadi, "You Only Look Once: Unified, Real-Time Object Detection," CVPR 2016. doi:10.1109/CVPR.2016.91.
- J. Redmon, A. Farhadi, "YOLO9000: Better, Faster, Stronger," CVPR 2017. doi:10.1109/CVPR.2017.690.
- J. Redmon, A. Farhadi, "YOLOv3: An Incremental Improvement," arXiv:1804.02767, 2018.
- A. Bochkovskiy, C.-Y. Wang, H.-Y. M. Liao, "YOLOv4: Optimal Speed and Accuracy of Object Detection," arXiv:2004.10934, 2020.
- G. Jocher, "Ultralytics YOLOv5," 2020. doi:10.5281/zenodo.3908559.
- C. Li et al., "YOLOv6: A Single-Stage Object Detection Framework for Industrial Applications," arXiv:2209.02976, 2022.
- C.-Y. Wang, A. Bochkovskiy, H.-Y. M. Liao, "YOLOv7: Trainable Bag-of-Freebies Sets New State-of-the-Art for Real-Time Object Detectors," CVPR 2023. doi:10.1109/CVPR52729.2023.00721.
- G. Jocher, A. Chaurasia, J. Qiu, "Ultralytics YOLOv8," version 8.0.0, 2023, https://github.com/ultralytics/ultralytics (AGPL-3.0; software citation, no DOI).
- C.-Y. Wang, I.-H. Yeh, H.-Y. M. Liao, "YOLOv9: Learning What You Want to Learn Using Programmable Gradient Information," ECCV 2024, arXiv:2402.13616.
- A. Wang et al., "YOLOv10: Real-Time End-to-End Object Detection," NeurIPS 2024, arXiv:2405.14458.
- G. Jocher, J. Qiu, "Ultralytics YOLO11," version 11.0.0, 2024, https://github.com/ultralytics/ultralytics.
- Y. Tian, Q. Ye, D. Doermann, "YOLOv12: Attention-Centric Real-Time Object Detectors," arXiv:2502.12524, 2025.
- Z. Ge et al., "YOLOX: Exceeding YOLO Series in 2021," arXiv:2107.08430.[6]
- J. Terven, D.-M. Córdova-Esparza, J.-A. Romero-González, "A Comprehensive Review of YOLO Architectures in Computer Vision: From YOLOv1 to YOLOv8 and YOLO-NAS," _Mach. Learn. Knowl. Extr._, 5(4):1680–1716, 2023. doi:10.3390/make5040083.[6][53][54]

## Recommendations

1. **Keep YOLOv8m, pretrained on COCO, as the fixed detector.** State the Ultralytics version you used, plus all hyperparameters and seeds.
2. **Report YOLOv8m results with the default augmentation** as the baseline. Disable the default augmentations explicitly when you test your own, because Ultralytics applies Mosaic and HSV augmentation by default.
3. **Add one cross-version check:** your best augmentation configuration on YOLO11m (and optionally YOLOv8n/s for an edge perspective).
4. **Address tiny targets explicitly:** use a higher `imgsz` and/or tiling, and report metrics stratified by target size.
5. **Cite Terven et al.** for the architecture, the Ultralytics software citation, IRWT-YOLO for comparability, and Birkental and Munir for the controlled-variable design.

## Caveats

- Several detector sizes could not be verified from the text I could access: Pereira's YOLOv7, IRWT-YOLO's baseline YOLOv8, Üstün's YOLOv8, and Munir's model sizes. Liu et al. [14] rests on the abstract alone. Do not state sizes for these papers in the thesis unless you confirm them in the full text.
- Most citation counts were not retrieved (marked n/r). The Semantic Scholar counts (213, 199, 3,240) are snapshots from December 2026,[31][53][60] and the Singha & Aydin figures come from MDPI's metrics page and a Google Scholar snapshot.
- Several of your sources (Zamani, Birkental, Dong v3) are 2026 preprints or early proceedings with little citation history yet. Cite their peer-reviewed versions where these exist.
- The COCO benchmark comparisons (YOLOv8m vs YOLO11m) are vendor-reported Ultralytics numbers measured on different GPUs (A100 vs T4) and do not transfer directly to IR drone imagery.[61]
- The version-trend table is a qualitative synthesis of the papers reviewed here, not a systematic bibliometric count.

## Sources

1. [IRWT-YOLO: A Background Subtraction-Based Method for Anti-Drone Detection](https://www.mdpi.com/2504-446X/9/4/297)
2. [Fourth International Conference on Optics and Machine Vision (ICOMV 2025)](https://spie.org/Publications/Proceedings/Volume/13732)
3. [https://doi.org/10.24405/14543 CNN based Drone Detection in Infrared Images](https://openhsu.ub.hsu-hh.de/server/api/core/bitstreams/7be15765-c60f-47bc-ab01-daeb9aeba15f/content)
4. [Deep Learning Model for Unmanned Aerial Vehicle-based Object Detection on Thermal Images | IIETA](https://www.iieta.org/journals/ria/paper/10.18280/ria.370608)
5. [Improving Small Drone Detection Through Multi-Scale Processing and Data Augmentation](https://raysonlaroca.github.io/supp/drone-vs-bird/)
6. [Improving Small Drone Detection Through Multi-Scale Processing and Data Augmentation](https://arxiv.org/pdf/2504.19347)
7. [Evaluating the Robustness of Anti-UAV Detection under Controlled Fog Degradation](https://arxiv.org/html/2610.00141)
8. [The Power of Augmentations in IR Object Detection](https://mlanthology.org/cvprw/2025/ustun2025cvprw-power/)
9. [CVPR 2025 Open Access Repository](https://openaccess.thecvf.com/content/CVPR2025W/Anti-UAV/html/Ustun_The_Power_of_Augmentations_in_IR_Object_Detection_CVPRW_2025_paper.html)
10. [Impact of Adverse Weather and Image Distortions on Vision-Based UAV Detection: A Performance Evaluation of Deep Learning Models](https://mdpi.com/2504-446X/8/11/638)
11. [YOLO11 vs YOLOv8 Comparison](https://docs.ultralytics.com/compare/yolo11-vs-yolov8)
12. [CSCWD: Cross-Scale Channel-wise Knowledge Distillation for Lightweight Tiny Object Detection on Edge Devices](https://arxiv.org/html/2609.30395v1)
13. [The Power of Augmentations in IR Object Detection](https://openaccess.thecvf.com/content/CVPR2025W/Anti-UAV/papers/Ustun_The_Power_of_Augmentations_in_IR_Object_Detection_CVPRW_2025_paper.pdf)
14. [Infrared and Visible Camera Integration for Detection and Tracking of Small UAVs: Systematic Evaluation](https://mdpi.com/2504-446X/8/11/650)
15. [A YOLO-Based Multi-Scale and Small Object Detection Framework for Low-Altitude UAVs in Cluttered Scenes](https://www.mdpi.com/2073-8994/17/9/1519)
16. [Optimizing Data Augmentation for Real-Time Small UAV Detection: A Lightweight Context-Aware Approach](https://arxiv.org/abs/2604.19999)
17. [CSCWD: Cross-Scale Channel-wise Knowledge Distillation for Lightweight Tiny Object Detection on Edge Devices](https://arxiv.org/html/2609.30395)
18. [The Drone-vs-Bird Detection Grand Challenge at IJCNN 2025](https://www.researchgate.net/publication/397634817_The_Drone-vs-Bird_Detection_Grand_Challenge_at_IJCNN_2025)
19. [GitHub - AdnanMunir338/UAV-AWID: Here the Code and Dataset of paper title "Vision-based UAV Detection under Adverse Weather Conditions" will be released after acceptance.](https://github.com/AdnanMunir338/UAV-AWID)
20. [Securing the Skies: A Comprehensive Survey on Anti-UAV Methods,](https://openaccess.thecvf.com/content/CVPR2025W/Anti-UAV/papers/Dong_Securing_the_Skies_A_Comprehensive_Survey_on_Anti-UAV_Methods_Benchmarking_CVPRW_2025_paper.pdf)
21. [(PDF) Securing the Skies: a Comprehensive Survey on Anti-Uav Methods, Benchmarking, and Future Directions](https://www.researchgate.net/publication/395627855_Securing_the_Skies_a_Comprehensive_Survey_on_Anti-Uav_Methods_Benchmarking_and_Future_Directions)
22. [Securing the Skies: A Comprehensive Survey on Anti-UAV Methods,](https://arxiv.org/pdf/2504.11967)
23. [Securing the Skies: A Comprehensive Survey on Anti-UAV Methods, Benchmarking, and Future Directions](https://www.alphaxiv.org/abs/2504.11967)
24. [HIT-UAV: A high-altitude infrared thermal dataset for Unmanned Aerial Vehicle-based object detection](https://www.nature.com/articles/s41597-023-02066-6)
25. [HIT-UAV: A high-altitude infrared thermal dataset for Unmanned Aerial Vehicle-based object detection](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC10119175/)
26. [HIT-UAV: A high-altitude infrared thermal dataset for Unmanned Aerial Vehicle-based object detection](https://www.alphaxiv.org/abs/2204.03245v2)
27. [Improved U-Net Network for Infrared Small Target Detection](https://doi.org/10.1145/3488933.3488937)
28. [Method for Recognizing Objects in Thermal Images](https://science.lpnu.ua/sisn/all-volumes-and-issues/volume-19-2026/method-recognizing-objects-thermal-images)
29. [Overview of the proposed approach. First, the YOLO11m model is applied...](https://www.researchgate.net/figure/Overview-of-the-proposed-approach-First-the-YOLO11m-model-is-applied-to-both-the-full_fig2_391247230)
30. [Improving Small Drone Detection Through Multi-Scale ...](https://raysonlaroca.github.io/papers/laroca2025improving.pdf)
31. [https://api.semanticscholar.org/graph/v1/paper/DOI:10.1109/TMM.2021.3128047?fields=title,citationCount](https://api.semanticscholar.org/graph/v1/paper/DOI:10.1109/TMM.2021.3128047?fields=title,citationCount)
32. [(PDF) Infrared Moving Small Target Detection Based on Spatial–Temporal Feature Fusion Tensor Model](https://www.researchgate.net/publication/385545180_Infrared_Moving_Small_Target_Detection_Based_on_Spatial-Temporal_Feature_Fusion_Tensor_Model)
33. [Securing the Skies: A Comprehensive Survey on Anti-UAV Methods, Benchmarking, and Future Directions](https://arxiv.org/html/2504.11967v1)
34. [Towards Visible and Thermal Drone Monitoring with ...](https://www.cambridge.org/core/services/aop-cambridge-core/content/view/B2C49AEA077EE25F895FE84F84F16178/S2048770318000306a.pdf/div-class-title-towards-visible-and-thermal-drone-monitoring-with-convolutional-neural-networks-div.pdf)
35. [SIP (2015), page 1 of 12 © The Authors, 2015. The online version of this](https://arxiv.org/pdf/1812.08333)
36. [Towards Visible and Thermal Drone Monitoring with Convolutional Neural Networks](https://www.cambridge.org/core/journals/apsipa-transactions-on-signal-and-information-processing/article/towards-visible-and-thermal-drone-monitoring-with-convolutional-neural-networks/B2C49AEA077EE25F895FE84F84F16178)
37. [Towards Visible and Thermal Drone Monitoring with Convolutional Neural Networks](https://arxiv.org/html/1812.08333)
38. [CST Anti-UAV: A Thermal Infrared Benchmark for Tiny UAV Tracking in](https://openaccess.thecvf.com/content/ICCV2025W/Findings/papers/Xie_CST_Anti-UAV_A_Thermal_Infrared_Benchmark_for_Tiny_UAV_Tracking_ICCVW_2025_paper.pdf)
39. [CST Anti-UAV: A Thermal Infrared Benchmark for Tiny UAV Tracking in Complex Scenes — Lacuna](https://lacuna.tiptreesystems.com/work/cst-anti-uav-a-thermal-infrared-benchmark-for-tiny-uav-tracking-in-complex/wrk_ea60c9c279b809244f190479f1651010)
40. [Traditional and Recent Approaches for Infrared Small Target Detection : Overview, Challenges and Perspectives (Part 2)](https://bytez.com/docs/arxiv/2610.18291/paper)
41. [Automated Drone Detection Using YOLOv4](https://doi.org/10.3390/drones5030095)
42. [Google Scholar](https://scholar.google.com/scholar_lookup?title=Automated+Drone+Detection+Using+YOLOv4&author=Singha,+S.&author=Aydin,+B.&publication_year=2021&journal=Drones&volume=5&pages=95&doi=10.3390/drones5030095)
43. [[PDF] Real-Time Drone Detection and Tracking With Visible, Thermal and Acoustic Sensors](https://www.semanticscholar.org/paper/Real-Time-Drone-Detection-and-Tracking-With-Thermal-Svanstr%C3%B6m-Englund/0c12c5daa195c20cfbadb8f676fec0aa5b66b577)
44. [[2207.01927] Drone Detection and Tracking in Real-Time by Fusion of Different Sensing Modalities](https://ar5iv.labs.arxiv.org/html/2207.01927)
45. [Vision-Based Anti-UAV Detection and Tracking](https://www.researchgate.net/publication/360955074_Vision-Based_Anti-UAV_Detection_and_Tracking)
46. [IEEE TRANSACTIONS ON INTELLIGENT TRANSPORTATION SYSTEMS](https://arxiv.org/pdf/2205.10851)
47. [Lightweight UAV Detection Method Based on IASL-YOLO](https://doi.org/10.3390/drones9050325)
48. [DRBD-YOLOv8: A Lightweight and Efficient Anti-UAV Detection Model](https://doi.org/10.3390/s24227148)
49. [Research on Lightweight Tracking of Small-Sized UAVs Based on the Improved YOLOv8N-Drone Architecture](https://doi.org/10.3390/drones9080551)
50. [A Lightweight Small-UAV Detection via Synergistically Enhanced YOLOv11](https://www.mdpi.com/2076-3417/16/15/7423)
51. [(PDF) HIT-UAV: A High-altitude Infrared Thermal Dataset for Unmanned Aerial Vehicles](https://www.researchgate.net/publication/359813437_HIT-UAV_A_High-altitude_Infrared_Thermal_Dataset_for_Unmanned_Aerial_Vehicles)
52. [EDGS-YOLOv8: An Improved YOLOv8 Lightweight UAV Detection Model](https://dx.doi.org/10.3390/drones8070337)
53. [https://api.semanticscholar.org/graph/v1/paper/DOI:10.3390/make5040083?fields=title,citationCount](https://api.semanticscholar.org/graph/v1/paper/DOI:10.3390/make5040083?fields=title,citationCount)
54. [A Comprehensive Review of YOLO Architectures in Computer Vision: From YOLOv1 to YOLOv8 and YOLO-NAS](http://dx.doi.org/10.3390/make5040083)
55. [Ultralytics/YOLOv8 · Hugging Face](https://huggingface.co/Ultralytics/YOLOv8)
56. [Edge Detection](https://www.catalyzex.com/s/Edge%20Detection)
57. [YOLOv11: Revolutionizing Real-Time Object Detection](https://viso.ai/computer-vision/yolov11/)
58. [now publishers - Towards Visible and Thermal Drone Monitoring with Convolutional Neural Networks](https://www.nowpublishers.com/article/Details/SIP-111)
59. [Human detection in UAV imagery using deep learning: a review](https://link.springer.com/article/10.1007/s00521-025-11446-5)
60. [https://api.semanticscholar.org/graph/v1/paper/DOI:10.1109/TPAMI.2023.3335338?fields=title,citationCount](https://api.semanticscholar.org/graph/v1/paper/DOI:10.1109/TPAMI.2023.3335338?fields=title,citationCount)
61. [YOLO Version Differences Explained: Mainline, Academic Line and Ecosystem Families - Mi&Bee Blog](https://blog.mickeyzzc.tech/en/posts/aihelper/yolo-version-differences/)