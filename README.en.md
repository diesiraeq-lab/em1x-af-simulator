![E-M1X AF Simulator](cover.svg)

# E-M1X AF Simulator

**English** · [한국어](README.md)

**Can the camera keep the tracking marker on a subject while the subject is out of focus?**

Explore how the Olympus OM-D E-M1X tracks a moving subject with its stock firmware. Replay **135 synthetic scenarios covering 9,720 frames** in your browser and compare the center of the autofocus (AF) area with the lens position.

> **V5.5 · Stock AF simulation viewer**  
> We ran part of the stock tracking code for the MN processor and modeled image matching, phase detection, and lens motion. This release includes the viewer and precomputed results. It excludes the firmware, simulation engine, and modified algorithms.

## Run the viewer

1. [Download the ZIP](https://github.com/diesiraeq-lab/em1x-af-simulator/archive/refs/heads/main.zip) and extract it.
2. Keep `data.js` in the same folder as **index.html** and open **index.html** in your browser. No installation or camera connection is required.
3. Press **재생** (Play) or drag the slider. The white square represents the subject, and the cross marks the center of the AF area. The graph below shows subject depth in white and lens position in orange.

The viewer controls are in Korean. From top to bottom, the menus set subject width (피사체 폭), motion speed (이동 속도), intermediate image width (중간 영상 폭), and valid phase-detection points (위상차 유효점).

## First experiment · Tracking and focus

Start with the default settings and change only **위상차 유효점** (valid phase-detection points). Keep the subject width at 58 px, motion speed at 2×, and intermediate image width at 640 px.

| Valid phase-detection points | AF center inside subject | Absolute depth error ≤ 0.05 | Both conditions met |
| --- | ---: | ---: | ---: |
| 94–109 | 72/72 | 41/72 | 41/72 |
| 28 | 72/72 | 11/72 | 11/72 |
| None (없음) | 72/72 | 0/72 | 0/72 |

The AF center stayed inside the subject for all 72 frames in each run. When no valid phase-detection signal was available, the model retained the previous lens command. The lens position never came within 0.05 of the subject depth in that run.

**These counts describe frames in a synthetic scene.** They cannot establish real-world focus accuracy or demonstrate a performance gain on the camera.

## Experiment design

- A square moves horizontally against a uniform background. Each run covers 72 frames at 50 Hz. Counting from frame 0, relative subject depth starts at 0.38, changes to 0.65 at frame 28, and returns to 0.42 at frame 52.
- Five subject widths, three motion speeds, three intermediate image widths, and three phase-detection conditions yield 135 combinations. The tracking result and lens position from each frame feed into the next calculation.
- A first-order lag model with a 41 ms time constant represents lens response. The 0.05 threshold is a tolerance on a relative depth scale with no physical distance units. The viewer draws a schematic from recorded coordinates.

## Explore the data

[Summary CSV](summary.csv) · [Frame data](data.js) · [Viewer source](index.html)

In the CSV, `ratio` is the subject size multiplier, `speed` is the motion speed multiplier, `input_width` is the intermediate image width, and `phase` identifies the phase-detection condition. The columns `inside`, `near`, and `both` count frames that meet the position criterion, the depth criterion, or both, respectively. The column `mean_x_error_px` gives the mean absolute horizontal distance in pixels between the AF center and the subject center.

In `data.js`, each run uses a key in the form `ratio/speed/input_width/phase`. Each frame stores the following values in order.

`[subject center X, subject width, AF center X, AF center Y, subject depth, lens position, valid point count, inside, near]`

The subject center stays at Y = 240.

This is an independent research project with no affiliation with Olympus or OM SYSTEM.

---

## Support this research

If you found this research useful, [buy me a coffee](https://buymeacoffee.com/builtforwild) or scan the QR code below.

[![Buy Me a Coffee · builtforwild](support.svg)](https://buymeacoffee.com/builtforwild)
