I want to detect (small) drones on the IR spectrum (datasets: CST Anti UAV and Anti UAV 410).

I am looking for augmentation methods to detect difficult edge cases and got those suggestions: downscaling, Shifting of the gray value historgam, and stauchung des grayvalue histograms.

What would be suited in your opptinon for this problem.

---


Short version: all three are reasonable, but they help to very different degrees. I'd rank them **histogram compression > downscaling > histogram shift**. The first two only pay off if you implement them carefully.

## The three suggestions

**1. Compressing the gray-value histogram (contrast reduction): the most valuable of the three.**  
Low contrast is the classic hard case in thermal UAV data: thermal crossover (drone and background at similar temperatures), drones in front of warm clouds or buildings, haze. Reducing contrast directly creates more of these low signal-to-clutter (SCR) samples. Two things to watch:

- **Prefer local over global.** Global compression shrinks the background clutter and the noise along with the drone, so the target's relative visibility barely changes. It's better to blend the target patch toward its local background, which lowers the target's contrast specifically.
- **Add noise back afterwards.** On 8-bit data, compression quantizes the image and makes it look unnaturally clean. Real low-contrast drones sit at low SNR, so add sensor noise after compressing.

**2. Downscaling: useful, but not in the naive form.**  
Shrinking the whole image does make targets smaller, but it also averages away noise and smooths the background. In reality a more distant drone gets smaller while the sensor noise and background texture stay at full resolution. The network learns "tiny target in a smooth image", which won't show up at test time. Better versions:

- Downscale only the target patch and paste it back into the full-resolution frame (or onto other backgrounds) with soft blending.
- Or downscale the image and then re-inject noise at the new resolution.
- Set a minimum size (around 2–3 px) and drop or ignore labels below it, or you'll train on noise.

**3. Shifting the gray-value histogram (brightness offset): least useful.**  
It mimics different AGC/level settings or ambient temperatures, so it's cheap and mostly harmless. But networks with normalization layers are already largely invariant to global offsets, so the gain is usually small. Keep it mild, because shifts on 8-bit data clip at 0 or 255 and destroy information. A random gamma or nonlinear tone curve is usually more realistic than a linear shift, since it better imitates different 16→8-bit mappings.

## What I'd add for IR small targets

- **Realistic sensor noise.** Gaussian noise plus fixed-pattern/stripe noise (row and column non-uniformity) and hot or dead pixels. Uncooled microbolometers produce exactly these artifacts, and they're a major source of false positives on point-like targets.
- **Polarity inversion (white-hot ↔ black-hot).** Drones show up bright against the cold sky but can be dark against warm backgrounds. Randomly inverting the image covers both cases.
- **Copy-paste of drones onto hard backgrounds.** Paste target patches into cluttered regions (cloud edges, tree lines, buildings), combined with the scaling and contrast blending above. This is probably the single most effective way to generate the edge cases you're after.
- **Hard negatives.** Use target-absent frames (Anti-UAV410 contains them) and optionally bird-like distractor blobs, so the model doesn't fire on every warm dot.
- **Blur.** Mild motion blur (fast drones, camera pan) and slight defocus or turbulence blur.
- **Be careful with:** color jitter (meaningless on single-channel data), random crops that cut the target, and mosaic at full strength (it shrinks already-tiny targets further). Zooming in, i.e. crops upsampled around the target, also helps, because it gives the network more pixels per target during training.

## Measure instead of guessing

Split your validation set by **target size** and **local contrast/SCR**. Then run an ablation per augmentation and check which bin it improves. That shows whether an augmentation actually helps with the hard tail or just shifts the average.

Here's a minimal sketch of target-aware contrast reduction with noise re-injection:

```python
import numpy as np

def reduce_target_contrast(img, box, alpha=(0.2, 0.7), noise_std=(1, 4), pad=6):
    """img: float32 HxW, box: x1,y1,x2,y2. Blends target toward local background."""
    x1, y1, x2, y2 = map(int, box)
    X1, Y1 = max(x1 - pad, 0), max(y1 - pad, 0)
    X2, Y2 = min(x2 + pad, img.shape[1]), min(y2 + pad, img.shape[0])
    ring = img[Y1:Y2, X1:X2].copy()
    mask = np.ones_like(ring, bool); mask[y1-Y1:y2-Y1, x1-X1:x2-X1] = False
    bg = np.median(ring[mask])                      # local background level
    a = np.random.uniform(*alpha)                   # remaining contrast fraction
    patch = img[y1:y2, x1:x2]
    img[y1:y2, x1:x2] = bg + a * (patch - bg)
    img += np.random.normal(0, np.random.uniform(*noise_std), img.shape)
    return np.clip(img, 0, 255)
```

One caveat: if your hard cases are dominated by tiny targets (a few pixels), the model architecture often matters as much as augmentation. A high-resolution detection head (e.g., P2/stride 4) and not downsampling too early in the backbone usually help more than augmentation alone.