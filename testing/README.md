# Physical Test: Rev C I-Beam (Dec 3, 2026)

The Rev C beam was tested in three-point bending on the Instron load frame in the USC lab (Bluehill Universal method `EMCH308_Flexure`, Specimen 9), with VIC-2D digital image correlation (DIC) on the speckled web face.

| Result | Value |
|---|---|
| Measured weight | **0.885 lb** (limit 1.00 lb) |
| Data file | **`data/Class_2_9.csv`** (Specimen 9; matches the video readouts. The class results sheet lists Team 6 as file 8, which is a different beam) |
| Measured FoS | **1.76** (0.02 in offset load 8,797 lbf); Abaqus 1.77 |
| Peak load | **10,637 lbf** at 0.215 in crosshead |
| Abaqus offset load, for comparison | 8,850 lbf (FoS 1.770) |
| Linear stiffness (crosshead) | 157,464 lbf/in, fit 1,000–4,000 lbf (includes fixture compliance); Abaqus 251,006 lbf/in |
| End of test | 0.744 in crosshead, 6.9 kip still carried |
| Failure mode | Ductile: top flange crushed at the load pad, web crippled/bowed sideways between the inner holes, inner holes squashed. No fracture. |

Values above come from the Bluehill export (`data/Class_2_9.csv`). The video notes file has values read from the screen by eye. Full details, the 3-second readout table, timeline and report notes are in **[`EMCH308_Team6_RevC_FlexureTest_2026-12-03_Data_and_Notes.md`](EMCH308_Team6_RevC_FlexureTest_2026-12-03_Data_and_Notes.md)**.

## Contents

```
testing/
├── data/Class_2_9.csv                      Bluehill export: time, crosshead (mm), force (kN), Strain 1 (%)
├── EMCH308_Team6_RevC_DIC_Screenshots.png  VIC-2D frames from the screen video (eyy mid-test, V at end)
├── EMCH308_Team6_RevC_FlexureTest_2026-12-03_Data_and_Notes.md          Data extracted from the videos + photo observations + report to-dos
├── videos/                                 (regular git files, 46 MB and 88 MB)
│   ├── EMCH308_Team6_RevC_FlexureTest_2026-12-03_Video_LoadFrame.mp4          Load frame and beam during the test (2:51)
│   └── EMCH308_Team6_RevC_FlexureTest_2026-12-03_Video_Bluehill_DIC_Screen.mp4   Bluehill readouts/graphs + live VIC-2D DIC (2:54)
└── photos/
    ├── pre_test/                           Rev C as machined by MTC (top flange, bottom flange, web holes)
    └── post_test/                          Tested beam: end views (web buckle), both sides, crushed top flange pad
```

## Photos

| Before | After |
|---|---|
| ![](photos/pre_test/EMCH308_Team6_RevC_BeforeTest_03_Side_WebHoles.jpg) | ![](photos/post_test/EMCH308_Team6_RevC_AfterTest_04_Side_CrushedWebHoles.jpg) |
| ![](photos/pre_test/EMCH308_Team6_RevC_BeforeTest_01_TopFlange_LoadPad.jpg) | ![](photos/post_test/EMCH308_Team6_RevC_AfterTest_05_TopFlange_CrushedLoadPad.jpg) |
| ![](photos/pre_test/EMCH308_Team6_RevC_BeforeTest_02_BottomFlange_SupportPads.jpg) | ![](photos/post_test/EMCH308_Team6_RevC_AfterTest_01_EndView_WebBuckling.jpg) |
