# EMCH 308 Team 6 — Rev C I-Beam Flexure Test: Video Data Extraction

> **Purpose:** Reference notes for writing and editing the final report. Everything below was pulled from two phone videos of the physical test (filmed Dec 3, 2026). Values were read off the screen by eye, so treat them as **approximate**. Use the exported Bluehill / VIC-2D data files as the authoritative source if you have them.

---

## 1. Source files

| File | Length | What it shows |
|---|---|---|
| `_RUJNJQ8.mp4` (repo: `videos/EMCH308_Team6_RevC_FlexureTest_2026-12-03_Video_LoadFrame.mp4`) | 2 min 51 s (170.9 s), 1280×720 | Wide shot of the Instron load frame and the beam in the fixture. The monitor is visible at the right edge. Starts about 3 s after the test begins. |
| `_RH3VLOO.mp4` (repo: `videos/EMCH308_Team6_RevC_FlexureTest_2026-12-03_Video_Bluehill_DIC_Screen.mp4`) | 2 min 54 s (173.8 s), 1280×720 | Close-up of the control PC monitor: Bluehill Universal on the left (live readouts and graphs), VIC-2D digital image correlation (DIC) on the right. This is the main data source. |

**Audio:** Room-microphone lab talk with machine noise. No usable verbatim transcript could be made (the offline speech recognizer available was too inaccurate). Fragments that line up with the on-screen events: the operator mentions the test continuing **at a faster rate** after the pause, a **load limit**, the force being "around eleven thousand pounds," and **strain**. Don't quote the audio in the report.

---

## 2. Test setup (as seen in the videos)

- **Load frame:** Instron dual-column universal testing machine, with a cylindrical load cell on the crosshead.
- **Control software:** Instron **Bluehill Universal**.
  - Test method: **`EMCH308_Flexure`**
  - Sample/specimen: **Specimen 9** (graphs labeled "Specimen 9 to 9"; specimens 1–8 in the sample list are earlier tests, shown crossed out)
  - Live readouts: **Displacement [in]**, **Force [lbf]**, **Strain 1 [in/in]**
- **Loading:** Three-point bending. Two lower support rollers with a center loading nose from above. The center load lands on the top flange at mid-span.
- **Strain measurement:** **Strain 1** comes from an extensometer. The method has an automatic **"extensometer removal point,"** which paused the test partway through (see §4).
- **Full-field measurement:** **VIC-2D** (Correlated Solutions) DIC running in real-time mode on a speckle-painted web face. Images used: reference `ref_0.tif`, current `cur_0.tif`. Contour variables shown during the test:
  - **V [mm]**: vertical displacement (start and end of the test)
  - **eyy [1] – Lagrange**: vertical normal strain (middle of the test)
- **Specimen:** I-beam with **four web lightening holes** (two inner holes sitting higher, two outer holes lower in the DIC view) and the flanges intact at the roller contact points. This matches the **Rev C** design (Stock 1, AA I 3 × 2.03, 6061-T6, length 8.40 in, measured weight **0.885 lb**).

---

## 3. Key results (summary)

| Quantity | Value (approx.) | Notes |
|---|---|---|
| **Peak load** | **≈ 10.9 kip (≈ 48.5 kN)** | Readout showed `1.1E+004` lbf (only 2 significant figures, so 10,500–11,499 lbf) from about 0.19 to 0.24 in. The graph peak sits at about 10.8–11.0 kip. |
| Displacement at peak | **≈ 0.20–0.24 in (≈ 5–6 mm)** | Broad, flat maximum |
| Linear stiffness | **≈ 155–165 kip/in (≈ 27–29 kN/mm)** | Crosshead-based (includes fixture compliance); see §5 |
| End of approximate linear range | ≈ 6–7 kip at ≈ 0.07–0.08 in | Curve starts to bend over |
| Load at the extensometer pause | 9.1 kip at 0.1191 in | Strain 1 = 0.0501 in/in |
| Max crosshead displacement | **≈ 0.744 in (≈ 18.9 mm)** | Force had dropped to 6.9 kip |
| Load at end of loading | ≈ 6.9–7.4 kip | About 32% below peak; the beam still carried substantial load |
| DIC max vertical displacement (end) | ≈ −15.5 mm (≈ −0.61 in) | Bottom of the V-contour scale at 0.709 in crosshead |
| Failure mode | **Ductile.** Local crushing/indentation of the top flange and web under the center loading nose, with the holes near mid-span distorting. No fracture seen. | |

---

## 4. Test timeline (time = seconds into `_RH3VLOO.mp4`)

| Time (s) | Event |
|---|---|
| 0 | Test running at a slow rate (≈ 0.10 in/min); preload is about 1 lbf |
| 0–15 | Toe region: slack and seating taken up, force under ~200 lbf through ≈ 0.03 in |
| 15–45 | Approximately linear elastic loading, about 0.9 to 7.3 kip |
| 45–66 | Curve softening (yielding begins); 7.3 to 9.2 kip |
| ~66–69 | **Test paused automatically.** The Bluehill dialog read: *"Test paused. Extensometer removal point reached. Test will pause while extensometer removal takes place. After removal, close the interlock and press Resume to continue the test."* Held at 0.1191 in, 9.1 kip, strain 0.0501. |
| 69–87 | Hold while the operator removes the extensometer (operator visible at the frame in `_RUJNJQ8` around 65–80 s). Force holds at 9.1 kip. **After removal, Strain 1 stops being meaningful** and freezes near 0.016. |
| ~87 | Resumed at a **faster rate, ≈ 0.5 in/min** (about 5× the initial rate) |
| 90–102 | Peak region, 1.0E+004 to 1.1E+004 lbf |
| 102–162 | Post-peak softening as the load drops steadily; the top flange visibly dents under the center nose |
| ~162 | Loading stopped at ≈ 0.744 in, 6.9 kip |
| ~165 | Crosshead reverses (arrow turns upward): unloaded to 0.29 lbf at 0.300 in |
| ~168 | Returned to zero displacement (residual force reading 1.2 lbf) |

---

## 5. Digitized live readouts (Bluehill), every 3 s

Displacement = crosshead [in]; Force [lbf] (shown in scientific notation with 2 significant figures above 1,000); Strain 1 [in/in].
Blank cells could not be read because of motion blur or cropping.

| t (s) | Displacement (in) | Force (lbf) | Strain 1 (in/in) | Phase |
|---|---|---|---|---|
| 0 | 0.0071 | 1.08 | 0.0000 | Toe |
| 3 | 0.0117 | 1.97 | 0.0000 | Toe |
| 6 | 0.0169 | 2.85 | 0.0000 | Toe |
| 9 | 0.0220 | 4.27 | −0.0001 | Toe |
| 12 | ~0.0272 | ~10.1 | ~0.0001 | Toe |
| 15 | ~0.0318 | ~164 | ~0.0010 | Seating |
| 18 | 0.0369 | 863 | 0.0035 | Linear |
| 21 | 0.0420 | 1.6E+03 | 0.0061 | Linear |
| 24 | 0.0472 | 2.4E+03 | 0.0087 | Linear |
| 27 | 0.0517 | 3.1E+03 | 0.0111 | Linear |
| 30 | 0.0569 | 4.0E+03 | 0.0140 | Linear |
| 33 | 0.0621 | 4.8E+03 | 0.0167 | Linear |
| 36 | 0.0672 | 5.5E+03 | 0.0194 | Linear |
| 39 | 0.0718 | 6.1E+03 | 0.0218 | Linear / onset of nonlinearity |
| 42 | 0.0770 | 6.8E+03 | 0.0249 | Nonlinear |
| 45 | 0.0821 | 7.3E+03 | 0.0278 | Nonlinear |
| 48 | 0.0873 | 7.7E+03 | 0.0307 | Nonlinear |
| 51 | 0.0919 | 8.0E+03 | 0.0333 | Nonlinear |
| 54 | 0.0970 | 8.3E+03 | 0.0366 | Nonlinear |
| 57 | 0.1022 | 8.6E+03 | 0.0397 | Nonlinear |
| 60 | 0.1068 | 8.8E+03 | 0.0424 | Nonlinear |
| 63 | 0.1119 | 9.0E+03 | 0.0454 | Nonlinear |
| 66 | 0.1171 | 9.2E+03 | 0.0488 | Nonlinear |
| 69 | 0.1192 | 9.1E+03 | 0.0501 | **Paused (extensometer removal)** |
| 72 | 0.1191 | 9.1E+03 | 0.0501 | Hold |
| 75 | 0.1191 | 9.1E+03 | 0.0501 | Hold |
| 81 | 0.1191 | 9.1E+03 | 0.0006* | Hold (extensometer off) |
| 84 | 0.1191 | 9.1E+03 | 0.0156* | Hold |
| 87 | 0.1192 | 9.1E+03 | 0.0156* | Resumed, faster rate |
| 90 | 0.1421 | 9.8E+03 | 0.0164* | Approaching peak |
| 93 | 0.1679 | 1.0E+04 | 0.0162* | Approaching peak |
| 96 | 0.1939 | **1.1E+04** | 0.0161* | **Peak region** |
| 99 | 0.2178 | **1.1E+04** | 0.0159* | **Peak region** |
| 102 | 0.2429 | **1.1E+04** | 0.0158* | **Peak region** |
| 105 | 0.2688 | 1.0E+04 | 0.0169* | Post-peak |
| 108 | 0.2918 | 1.0E+04 | 0.0159* | Post-peak |
| 111 | 0.3187 | 1.0E+04 | 0.0160* | Post-peak |
| 114 | ~0.3419 | ~9.9E+03 | ~0.016* | Post-peak |
| 116 (VIC frame) | 0.3563 | 9.8E+03 | 0.0165* | Post-peak |
| 120 | 0.3914 | 9.5E+03 | 0.0163* | Post-peak |
| 123 | 0.4169 | 9.3E+03 | 0.0161* | Post-peak |
| 126 | 0.4429 | 9.2E+03 | 0.0160* | Post-peak |
| 129 | 0.4659 | 9.0E+03 | 0.0158* | Post-peak |
| 132 | 0.4924 | 8.8E+03 | 0.0167* | Post-peak |
| 138 | 0.5439 | 8.5E+03 | 0.0159* | Post-peak |
| 141 | 0.5673 | ~8.3E+03 | ~0.016* | Post-peak |
| 144 | 0.5931 | 8.0E+03 | ~0.016* | Post-peak |
| 147 | 0.6192 | 7.7E+03 | ~0.016* | Post-peak |
| 150 | 0.6422 | 7.5E+03 | 0.0160* | Post-peak |
| 153 | 0.6688 | 7.3E+03 | 0.0163* | Post-peak |
| 156 | 0.6916 | 7.1E+03 | 0.0161* | Post-peak |
| 159 | 0.7186 | 7.0E+03 | 0.0164* | Post-peak |
| 162 | 0.7437 | 6.9E+03 | 0.0166* | End of loading |
| 165 | 0.3002 | 0.293 | 0.0166* | Unloading/return |
| 168 | −0.0000 | 1.20 | 0.0161* | Returned to zero |

\* Strain 1 values after the extensometer was removed are **not valid** and should not be used.

**Note on the 0.0501 strain at removal:** The extensometer read 0.0501 in/in at removal. That is an unusually large strain for a flexure test, so the extensometer was probably not measuring outer-fiber bending strain directly. Before using Strain 1 anywhere in the report, check what it was attached to.

---

## 6. Derived values

**Linear stiffness from crosshead data.** Starting formula (secant slope of the load–deflection line):

$$k = \frac{\Delta F}{\Delta \delta}$$

where $k$ is beam stiffness [lbf/in], $\Delta F$ is the change in applied force [lbf], and $\Delta \delta$ is the change in crosshead displacement [in].

Using t = 24 s and t = 36 s:

$$k = \frac{5500\ \text{lbf} - 2400\ \text{lbf}}{0.0672\ \text{in} - 0.0472\ \text{in}} = \frac{3100\ \text{lbf}}{0.0200\ \text{in}} \approx 1.55\times10^{5}\ \text{lbf/in}$$

Using t = 27 s and t = 33 s:

$$k = \frac{4800 - 3100}{0.0621 - 0.0517} = \frac{1700\ \text{lbf}}{0.0104\ \text{in}} \approx 1.63\times10^{5}\ \text{lbf/in}$$

→ **k ≈ 155–165 kip/in.** This uses crosshead displacement, so it includes machine and fixture compliance and seating. It will come out **lower** than the true beam stiffness and lower than an Abaqus mid-span deflection result. Say this in the report when comparing with the finite element (FE) model, or use the DIC V-displacement at mid-span for a cleaner comparison.

**Loading rates:**
- Before the pause: $\dot\delta \approx \dfrac{0.0051\ \text{in}}{3\ \text{s}} \approx 0.0017$ in/s ≈ **0.10 in/min**
- After resume: $\dot\delta \approx \dfrac{0.2429 - 0.1421\ \text{in}}{12\ \text{s}} \approx 0.0084$ in/s ≈ **0.50 in/min**

**Load-to-weight ratio** (using the 0.885 lb measured weight):

$$\frac{F_{\max}}{W} = \frac{\approx 10{,}900\ \text{lbf}}{0.885\ \text{lb}} \approx 1.2\times10^{4}$$

where $F_{\max}$ is the peak force [lbf] and $W$ is the beam weight [lb].

---

## 7. Graphs on screen (Bluehill)

- **Graph 1 – Force [lbf] vs. Displacement [in]** (x from 0 to 0.75 in; y from 0 to ~11,000 lbf)
  - Steep linear rise starting near 0.03 in (toe), rounding over near 7–9 kip
  - Broad peak about 10.8–11.0 kip near 0.20–0.23 in
  - Nearly linear decline to about 7.4 kip at 0.74 in, with a small slope change near 0.6 in
  - A straight reference/fit line from about 0.03 in to 0.10 in (≈ 10.8 kip) is drawn over the elastic portion. It looks like a software modulus/offset line.
- **Graph 2 – Force [lbf] vs. Strain 1 [in/in]** (x from −0.08 to 0.06; y from 0 to ~11,000 lbf)
  - Valid curve from 0 to ~9.1 kip at 0.0501 strain; linear up to about 5–6 kip, then rounding
  - After extensometer removal: a horizontal line near 9.1 kip and a vertical stack of points near strain 0.016. **These are artifacts; exclude them.**

---

## 8. DIC observations (VIC-2D)

- **Start (V [mm]):** Uniform field; a small local spot near the lower-left hole at first.
- **~0.36 in crosshead (eyy, Lagrange):** Strain concentrates in a **band across the upper web between the two inner holes, right under the loading nose**. Mostly uniform (green) field elsewhere. Strain gathers around the inner holes.
- **~0.71 in crosshead (V [mm], scale +0.2 to −15.5 mm):** Clear **V-shaped indentation of the top flange** at mid-span. Vertical displacement is largest (≈ −14.5 to −15.5 mm) in the region below the loading point and between the holes. Contours bunch up around the inner holes. The two outer halves show smaller displacement because they rotate about the supports.
- At this stage the **inner holes are visibly distorted (ovalized)**.
- Recommended report figures: DIC screenshots at ~mid-test (eyy) and at the end (V). Matching frames are at about **t ≈ 116 s** and **t ≈ 162 s** in `_RH3VLOO.mp4`.

---

## 9. Physical observations (Instron wide shot, `_RUJNJQ8.mp4` (repo: `videos/EMCH308_Team6_RevC_FlexureTest_2026-12-03_Video_LoadFrame.mp4`))

- Beam is mounted on the lower fixture, with the speckled web facing the DIC camera on its tripod (right of frame).
- Early frames: beam straight, holes circular.
- Mid-test: operator at the machine to remove the extensometer (~65–80 s).
- Late frames: **top flange pushed down into a V at mid-span** under the loading nose; the region between the inner holes collapses locally; holes near mid-span deform. **No visible fracture** at end of test, so the beam failed by **plastic collapse / local crippling under the concentrated load** rather than by a brittle break.

---

## 9a. Photos of the beam before and after the test (`testing/photos/`)

**Before the test (`pre_test/`, 3 photos):** Rev C as machined by MTC, with "Ryan" written on the top flange.
- Top flange: full 2.50 in width only at the center load pad (|z| ≤ 0.75 in); 0.65 in flange-tip notches elsewhere, with rounded R0.25 inside corners (no sharp corners, as required).
- Bottom flange: full width only at the two support pads at the ends; notched in between.
- Web: four drilled lightening holes, the inner two placed higher than the outer two. Clean, straight beam.

**After the test (`post_test/`, 5 photos):**
- **Top flange:** crushed down into a V at the center load pad. There is a **crease/gouge across the pad where the load roller sat**, and the pad is bent down over the roller. "✓ 0.885" (measured weight, lb) is written on the flange next to "Ryan".
- **Web:** pushed down and **bowed out of plane** under the load point. In the end views the web has a clear **sideways S-bow (lateral web buckling/crippling)**, and the top flange is tilted.
- **Holes:** the two inner holes next to the load point are **squashed into ovals/teardrops** and the web between them has collapsed downward. The outer holes are barely deformed.
- **Bottom flange:** shallow overall curvature (permanent set); still straight across its width. No cracks.
- **DIC speckle pattern** is on one web face (the side facing the camera).
- **No fracture anywhere.** Failure was local plastic collapse under the concentrated load: flange crushing plus web crippling/buckling between the inner holes. The full cross-section did not yield in bending.

**Report implication:** The finite element (FE) model's FoS is based on the 0.02 in offset load (8,850 lbf). The test peaked higher, at about 10.9 kip. The physical limit came from **local web crippling/buckling at the load point**, and a linear-buckling-free static model may not capture that. Discuss this, and compare the FE plastic-strain location with the damaged region in the photos.

---

## 10. Points to address in the final report

1. **Peak load:** about **10.9 kip**. Get the exact value from the Bluehill export if available (the display only shows 2 significant figures).
2. **Compare with Abaqus Rev C prediction:** load at first yield, stiffness, and mid-span deflection. Point out that crosshead stiffness includes fixture compliance.
3. **Failure mode:** local yielding under the center load (top flange/web crippling) plus stress concentration at the inner web holes. Compare with where the FE model predicted peak von Mises stress.
4. **Test procedure note:** the automatic pause for extensometer removal at strain 0.05 (9.1 kip), and the faster crosshead rate (~5×) after resuming. Mention the rate change because it can slightly affect the post-yield curve.
5. **Data validity:** Strain 1 after ~69 s is invalid.
6. **Design metrics to report with it:** measured weight 0.885 lb; actual manufacturing cost **$285.10** (not $131.78); load-to-weight ≈ 1.2 × 10⁴.
7. **Ductility:** the beam kept carrying about 68% of peak load at 0.74 in displacement, so it failed gracefully (6061-T6 behavior).

---

*Extracted 2026-12-04 from `_RUJNJQ8.mp4` (repo: `videos/EMCH308_Team6_RevC_FlexureTest_2026-12-03_Video_LoadFrame.mp4`) and `_RH3VLOO.mp4`. On-screen values read visually; small reading errors (±1 in the last digit) are possible.*
