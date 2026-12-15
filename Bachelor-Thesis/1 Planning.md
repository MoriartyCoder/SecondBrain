# Todos

- [x] Find seq with text
- [x] Basic data augmentation pipeline
- [x] Text removal? No
- [ ] Analyse scale variation
- [ ] Test augmentation for: histogram compression, 
- [ ] Consider and research secondary dataset with the same measurements as as secondary test-dataset (CST Anti-UAV)
- [ ] Infrarot-Kameras: Grundlagen, Technologien und Systeme
- [x] Blurring durch PSF / Tiefenschärfe
- [x] Salt-and-pepper-noise
- [x] Stuck pixels (fast analog zu Salt und pepper)
- [ ] Motion Blur, Optischer Fluss, Lucas-Kanade-Methode
- [ ] Analysis of layers of augmentation (Salt-and-Pepper, Stuck pixel are hardware based, Fixed noise pattern?)
- [ ] Paper checkout:
	- [ ] Contrast enhancement of infrared images using adaptive histogram equalization with contrast limited adaptive histogram equalization
	- [ ] Infrared image enhancement using improved contrast-limited adaptive histogram equalization
- [ ] Stripe noise is just for columns (fix it)
- [ ] 

# TODO
- [ ] NETD (Check that there is only one gaussian noise adding)
- [ ] Common Mode Noise prep as histogram shift
- [ ] Bachelor thesis layout proposal
- [ ] Augmentierungspipeline defaults
- [ ] Augmentierungspipeline edge case
- [ ] ACB fix
- [ ] PGDAA prüfen
- [x] Compare Anti UAV 410 datasets
- [x] From ground up training
- [x] Test run on container
- [ ] Parameter check
- [ ] Evaluation check
	- [ ] Was sind meine Metriken?
	- [ ] Wofür werden sie verwendet?
	- [ ] Aussagekraft
	- [ ] Aufschreiben
- [ ] Forschungsfrage festlegen
- [ ] Robustheits prüfung verstehen
	- [ ] Zweck
	- [ ] Funktionsweise
	- [ ] Wie es implementiert ist
	- [ ] Aufschreiben
- [ ] LetterBox
	- [ ] Was hat es damit auf sich?
	- [ ] Weg oder drin?
	- [ ] Drin:
		- [ ] Was ist der Effekt?
		- [ ] Aufschreiben
- [ ] Frage:  **Die Statistik pro Frame wird nicht gespeichert.** Ohne sie sind später keine Konfidenzintervalle über Sequenzen möglich, nur durch erneute Inferenz für jeden Run.
- [ ] Frage: Wie stark sollen die Augmentierungen sein?
- [ ] Add F1 score to training metrics
- [ ] Pretrained: How do the channel reduction get handeled
- [ ] Trainings-Loss
- [ ] sklearn Classification report
- [ ] Overfitting
- [ ] Next step: Herausfordernede Bilder identifzieren und analysierbar machen


## Papers to review
* [ ] [[Dot Distance for Tiny Object Detection in Aerial Images]]
* [ ] [[Infrared Small-Target Detection Using Multiscale Gray Difference Weighted Image Entropy]]
* [ ] Curriculum learning strategies for noisy data

---

# Steps
## Research
- [ ] Research methods for each of the categories: IR-sensors, edge cases and SotA
- [ ] Research licence stuff for albumentation and Ultraliytics YOLO
- [ ] Finish outline for the thesis
## Pre-training
- [ ] Select YOLO model
- [ ] Prepare data on the server
- [ ] Select metrics for evaluation
- [ ] Image normalization (when and with what?)
- [ ] Select weights management strategy
- [ ] Find way to evaluate data easily
- [ ] Implement augmentation pipeline
- [ ] Implement data loader
- [ ] Implement the training pipeline
## Training
- [ ] Train a baseline model
## Evaluation

## Writing

---
 NETD
 Fixed Noise Pattern
 Common Mode Noise
 small Area + low constrast/low Signal-to-Clutter/Noise?-ratio
 edge-cases identification
 Augmentation for edge-cases:
* Downscaling
* Shift of grey-value histogram 
	* Stauchung?
* 
 ---
# Title
Analysis of the Effects of Augmentations on Prediction Performance for Artificial Neural Networks on IR datasets

# Intro
## Motivation
## Problem statement

## Research question(s)

!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!
!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!
!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!
What augmentations methods can be applied to a dataset to improve the performance of a ANN?
-> Excludes GAN!



## Thesis structure?
What happens in the chapters?

# State of the art
## Sources

## Approaches (as table, by whom?, criteria to compare)

## Research gap

# Requirements?

# Method
Verlauf des Experiments

# Augmentation

## Overall Methods

## Selected Methods
and why?

# Evaluation

## Metrics

## Models

# Results/Discussion
What are the results. What went good and bad? How to interpret the result? Can it be evaluated?

# Conclusion
Looked at sources, requ, method, implem, eval(, results; worked )

# Future work
For the next one to suffer


-----
# To be sorted
* Selection of the dataset
* Selection of models
* Selection of evaluation methods


---


# Title (proposal)
Data Augmentation for UAV Detection in Thermal Infrared Video:
An Empirical Study with YOLO
(alternative close to yours: "Analysis of the Effects of Data Augmentation on
Detection Performance of Neural Networks on Thermal Infrared UAV Datasets")

# 1 Introduction                                              (~3–4 pages)
## 1.1 Motivation
- Drones are a threat (airports, critical infrastructure); IR works at night and in bad light
- IR datasets are small and less varied than RGB → augmentation is a cheap lever
- Most augmentation methods are designed for RGB (colour, natural images) → do they work in IR?
## 1.2 Problem statement
- Small targets (often < 10 px), low contrast, thermal crossover, sensor noise, clutter
- It is unclear which augmentations help in IR, and published results mix augmentation
  with other changes (model, training tricks)
## 1.3 Research questions
- RQ1: Which augmentation methods (generic, IR-specific, edge-case, state-of-the-art)
  improve YOLO detection performance on thermal IR UAV data compared with no augmentation?
- RQ2: How does the effect depend on target size and dataset?
- RQ3: Do the augmentations make the model more robust to IR image corruptions?
- RQ4: Does a combination of the best methods beat the single groups?
## 1.4 Scope and delimitation
- Only "classic" augmentation that changes images and boxes; no generative methods (GAN/diffusion)
- One detector family (YOLO), one class (uav), grayscale single-channel input
- Augmentation is the only variable: all Ultralytics augmentations off, fixed hyperparameters
## 1.5 Structure of the thesis
One short paragraph per chapter (write it last)

# 2 Fundamentals                                              (~8–10 pages)
## 2.1 Thermal infrared imaging
- Physics in short (emission, LWIR/MWIR), sensor (microbolometer), image chain (NUC, AGC)
- Typical artefacts: NETD noise, fixed pattern noise, vignetting, blur, dead pixels, crossover
## 2.2 Object detection with neural networks
- CNN basics, one-stage vs. two-stage, YOLO architecture (backbone/neck/head), loss, NMS
- Small-object detection problems
## 2.3 Data augmentation
- Purpose (regularisation, invariances), taxonomy:
  geometric / photometric / erasing / mixing / copy-paste / learned policies / generative
- Effect on bounding boxes
## 2.4 Evaluation metrics
- IoU, precision/recall, AP, mAP50, mAP50-95, false alarms

# 3 State of the art                                          (~6–8 pages)
## 3.1 Literature search (sources, search terms, selection criteria)
## 3.2 Anti-UAV / IR small-target detection (datasets, challenges, typical models)
## 3.3 Augmentation in object detection (RGB): RandAugment, Zoph et al., SSD zoom-out,
       Random Erasing, Copy-Paste, ...
## 3.4 Augmentation in IR: ACB (Tong et al. 2024), PGDA (Wang et al. 2022),
       Üstün & Çığla 2025, ...
## 3.5 Comparison table
   | Work | Domain | Method | Model | Dataset | Metric | Gain | Isolated? |
## 3.6 Research gap
- Few systematic comparisons in IR; methods tested on different setups;
  robustness under IR corruption rarely evaluated

# 4 Methodology / Experimental design                          (~6–8 pages)
(this replaces "Requirements"; the requirements become design principles in 4.1)
## 4.1 Design principles
- Augmentation is the only variable, reproducibility (seeds, frozen test set, git/env logs),
  fair comparison
## 4.2 Datasets and selection
- Anti-UAV410, CST-AntiUAV: why these, statistics (frames, sequences, box sizes)
- Splits, frame sampling (stride), frozen test set
## 4.3 Model and selection
- YOLO variant + why (speed, community standard, pretrained weights), 1-channel input
## 4.4 Training setup
- Fixed hyperparameters, optimizer, epochs, hardware; preprocessing (LetterBox, /255)
## 4.5 Evaluation protocol and selection
- Test metrics overall + per dataset + per size class (≤10 / 10–30 / 30–50 / >50 px),
  false alarms on frames without a target
- Robustness suite: the corruptions, seeded per frame so every model gets the same images
- Seeds / repetitions, how results are compared
## 4.6 Experiment plan
   | ID | Augmentation        | Question |
   | E0 | none (baseline)     | reference |
   | E1 | default             | RQ1 |
   | E2 | ir                  | RQ1 |
   | E3 | default + ir        | RQ1/4 |
   | E4–E5 | ACB              | RQ1 |
   | E6 | PGDAA               | RQ1 |
   | E8 | best combination    | RQ4 |

# 5 Augmentation methods                                      (~8–10 pages)
## 5.1 Candidate methods (overview from the literature, with references)
## 5.2 Selection criteria (physically plausible in IR, keeps boxes valid, has a reference,
       no colour, no generative model)
## 5.3 Selected methods (one subsection per group: what, why, parameters)
### 5.3.1 Generic (default)
### 5.3.2 IR-specific (sensor effects)
### 5.3.3 Edge cases (zoom-out, occlusion)
### 5.3.4 State of the art: ACB, PGDAA (+ deviations from the papers)
## 5.4 Excluded methods and why (vertical flip, colour ops, solarize, GAN, ...)
## 5.5 Implementation (pipeline, uint8 grayscale convention, parameter ranges, config,
       checks; keep it short, put details in the appendix)

# 6 Results                                                   (~8–10 pages)
## 6.1 Baseline
## 6.2 Single groups (RQ1)
## 6.3 By target size and dataset (RQ2)
## 6.4 Robustness (RQ3)
## 6.5 Combination (RQ4)
## 6.6 Qualitative examples (hits / misses / false alarms)

# 7 Discussion                                                (~4–6 pages)
## 7.1 Interpretation per research question
## 7.2 What worked, what did not, and possible reasons
## 7.3 Threats to validity (seeds/variance, one model, two datasets, label quality,
       sampling stride, test-set overlap between sequences)

# 8 Conclusion and future work                                (~2 pages)
## 8.1 Summary (sources → method → implementation → evaluation → answers to the RQs)
## 8.2 Future work (generative augmentation, other models, more datasets, temporal
       information, learned augmentation policies, real-world data)

# Bibliography
# Appendix
- Full configs, augmentation parameter tables, robustness suite, extra plots,
  ACB/PGDAA deviation lists