As it stands, your plan covers one of your three scope items. The sensor-effects pillar is crowded and partly redundant, the corner-case pillar is nearly empty, and the state-of-the-art pillar doesn't exist yet.

## 1. Audit of your current list

|Method|What it really is|Problem|
|---|---|---|
|NETD|Temporal noise|Needs a definition and a parameter mapping (section 2)|
|Common mode noise|Undefined|I found no source with a ready-made image-domain model|
|Fixed pattern noise and stripe noise|Both are fixed row/column non-uniformity|Overlap. Merge them, or separate them explicitly|
|PSF blur|Optics/MTF|Fine|
|Motion blur|Integration time × motion|Decide: sensor effect or "fast motion" corner case|
|Salt and pepper|Generic impulse noise|Not a sensor model. Reframe as dead/hot pixels or drop it|
|CLAHE|Contrast processing|Not a corner case. It is a processing step in the sensor chain|

## 2. NETD and common mode noise: use one framework, the 3D noise model

The NVESD 3D noise model splits sensor noise into seven components:

- random spatio-temporal noise
- temporal row noise (streaking)
- temporal column noise (rain)
- random spatial noise
- fixed row noise
- fixed column noise
- frame-to-frame noise

Chrzanowski (2025, _Metrology and Measurement Systems_ 32(2), open access, DOI 10.24425/mms.2025.154668) lists them in Table 3 and gives the formulas. His reference list gives the original as D'Agostino & Webb (1991), SPIE 1488, DOI 10.1117/12.45794. I haven't read that primary paper. A 1995 SPIE abstract by Webb says the model is also the basis for noise generation in sensor simulation algorithms, which supports using it for synthesis.

Proposed mapping:
- **NETD** corresponds to the σ of the random spatio-temporal component.
- **Common mode noise** corresponds to the frame-to-frame component (one offset per frame) and the temporal row/column components (one offset per row or column, redrawn each frame). This mapping is my interpretation, not something I found stated in a source. You have to argue it. Hardware sources use the term for supply or bias noise that differential readout networks reject by common-mode rejection and fully differential ROIC input stages suppress, but they give no image-domain formula. Ask your supervisor what they mean by it before you build anything.
- **FPN and stripe noise** correspond to the random spatial component and the fixed row/column components, constant across frames.

This gives you one anchor citation and a coherent structure instead of unrelated tricks.

**NETD parameterization.** Chrzanowski defines NETD as noise rms divided by SiTF (signal transfer function, in digital levels per mK). So σ in digital levels = NETD × SiTF. You don't know SiTF for 8-bit post-AGC (automatic gain control) frames. Treat σ as a free parameter and anchor its range by measuring the std in homogeneous sky patches of your datasets. He also shows that NETD has at least five competing definitions of "imager noise", so state which one you use.

**Problems with the common form `Clip(α·I + N(0,σ²), 0, 255)`:**

- Scaling by α pulls everything toward 0, so it changes brightness as well as contrast. Use `μ + α(I − μ)`.
- α only counts as an NETD effect if you argue it as responsivity loss: NETD_eff = σ/(α·SiTF). Otherwise it is a contrast augmentation with the wrong label.
- Compute in float and clip and round once at the end.
- Gaussian is a modeling assumption, not something the 3D noise model gives you. State it as one.

**Stripe/FPN.** The literature has two choices: a zero-mean random distribution with small std, or a nonlinear cubic column model derived from calibration experiments. He et al. (Applied Optics 57(18), D155; verify the author list) use a column FPN simulation module to generate training pairs. These are denoising papers, so say you are borrowing their simulation model.

## 3. Corner cases: derive them from dataset attributes

CST Anti-UAV's own attributes are occlusion, complex dynamic background, scale variation, thermal crossover and out-of-view. Check the attribute table in the Anti-UAV410 paper (Huang et al., TPAMI 46(5), 2852–2865, 2024). I did not verify its list. Then map each attribute to an augmentation:

|Attribute|Augmentation|
|---|---|
|Thermal crossover|Pull target contrast toward the local background inside the bbox|
|Dynamic clutter|Hard-negative synthesis: unlabeled bright blobs or hot-pixel clusters. Lead: SIRST-5K, on negatives synthesis|
|Tiny or varying scale|Small-object copy-paste or downscaling (Kisantal et al. 2019, from my own knowledge, verify)|
|Occlusion|Random erasing that partly covers the target|
|Border truncation|Shift or crop so the target is cut by the image edge|
|Fast motion|Directional motion blur, which you already have|

Pick two or three and justify each from an attribute. Dense sparse bright pixels also make good false-target stress for few-pixel UAVs, which gives salt and pepper a purpose.

## 4. State of the art

"State of the art" has to be defensible, so here are the candidates:

- **Copy-paste adapted to IR tiny targets (recommended).** The base methods are Ghiasi et al. 2021 and Kisantal et al. 2019. I cite both from memory, so verify on arXiv. IR-specific work includes BAG-CP, which pastes small targets into semantically relevant background areas but relies on sky/non-sky masks from DenseSIRST. Anti-UAV has no such masks, so you would need a heuristic. Tao et al. (2022) is listed in a survey as "Prior-guided data augmentation for infrared small target detection", IEEE JSTARS 15, 10027–10040. I only saw it in a reference list, so read it before committing. With bbox-only labels you paste bbox patches with feathered edges. This also covers the tiny-scale and clutter corner cases.
- **Generative methods.** One example is a two-stage StyleGAN background generation plus Transformer target fusion. That is beyond bachelor scope. Mention it as a limitation.
- **Mosaic and MixUp.** These are YOLO defaults, not your contribution. Control them in the baseline.

## 5. Checking sources without SPIE

- **Metadata and references.** Look up the DOI in OpenAlex, Crossref or Semantic Scholar. You get the abstract, reference list, "cited by" and citation count without the paywall.
- **Full text.** Ask your university library whether SPIE is licensed (try VPN) and about document delivery. Ask your supervisor, and email the authors. Check Unpaywall or CORE for open copies.
- **Citation rule.** Cite only what you have read. For anything else write "X, as cited in Y" and mark it as secondary. Don't cite an abstract for an equation.
- **Per-paper check.** Does it contain the model you implement? Is the venue peer-reviewed? How many citations does it have? Does it fit your sensor type?
- **Dataset caveat.** CST Anti-UAV is an arXiv preprint (submitted July 2025, revised November 2025). Cite it as one.

## 6. Experiment-design traps

- Define the baseline by writing down YOLO's built-in augmentation settings. HSV hue and saturation do nothing useful on grayscale.
- Split by sequence, not by frame. Neighboring frames are near-duplicates.
- Tiny targets can disappear under noise while the label stays. Measure target contrast-to-noise before and after, and cap the severity.
- Fix the pipeline order following the sensor chain: blur, then temporal noise, then spatial noise, then quantization, then contrast/CLAHE.
- Run ablations single, then grouped, then all, with at least three seeds. Add a cross-dataset test and a degraded-test-set robustness curve.

## This week

1. Ask your supervisor what "common mode noise" means.
2. Read Chrzanowski 2025 fully and try to get the primary 3D noise paper through your library.
3. Measure σ in sky patches of both datasets.
4. Read the Anti-UAV410 attribute table and pick your corner cases.
5. Read Tao 2022 and BAG-CP, then decide on the SOTA method.

Send me your noise implementation once it exists and I'll review it line by line.