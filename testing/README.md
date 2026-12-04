# Physical Test: Rev C I-Beam (Dec 3, 2026)

The Rev C beam was tested in three-point bending on the Instron load frame in the USC lab (Bluehill Universal method `EMCH308_Flexure`, Specimen 9), with VIC-2D digital image correlation (DIC) on the speckled web face.

| Result (read from the test videos) | Value |
|---|---|
| Measured weight | **0.885 lb** (limit 1.00 lb) |
| Peak load | **≈ 10.9 kip** (display showed `1.1E+004` lbf at 0.19–0.24 in) |
| Abaqus offset load, for comparison | 8,850 lbf (FoS 1.770) |
| Linear stiffness (crosshead) | ≈ 155–165 kip/in (includes fixture compliance) |
| End of test | 0.744 in crosshead, 6.9 kip still carried |
| Failure mode | Ductile: top flange crushed at the load pad, web crippled/bowed sideways between the inner holes, inner holes squashed. No fracture. |

All values are approximate (read from the screen by eye). Use the Bluehill export for exact numbers if you have it. Full details, the 3-second readout table, timeline and report notes are in **[`Rev_C_Beam_Test_Video_Notes.md`](Rev_C_Beam_Test_Video_Notes.md)**.

## Contents

```
testing/
├── Rev_C_Beam_Test_Video_Notes.md          Data extracted from the videos + photo observations + report to-dos
├── videos/                                 (regular git files, 46 MB and 88 MB)
│   ├── RevC_Test_2026-12-03_Instron_View.mp4          Load frame and beam during the test (2:51)
│   └── RevC_Test_2026-12-03_Bluehill_DIC_Screen.mp4   Bluehill readouts/graphs + live VIC-2D DIC (2:54)
└── photos/
    ├── pre_test/                           Rev C as machined by MTC (top flange, bottom flange, web holes)
    └── post_test/                          Tested beam: end views (web buckle), both sides, crushed top flange pad
```

## Photos

| Before | After |
|---|---|
| ![](photos/pre_test/RevC_PreTest_3_Side_Web_Holes.jpg) | ![](photos/post_test/RevC_PostTest_4_Side_Crushed_Web_Holes.jpg) |
| ![](photos/pre_test/RevC_PreTest_1_Top_Flange.jpg) | ![](photos/post_test/RevC_PostTest_5_Top_Flange_Load_Pad_0p885lb.jpg) |
| ![](photos/pre_test/RevC_PreTest_2_Bottom_Flange.jpg) | ![](photos/post_test/RevC_PostTest_1_End_View_Web_Buckle.jpg) |
