# WHOMI — Wheel of Misfortune

## Research note 001 — Rotational optical acquisition: preliminary proof of concept

**Date:** 2026-12-07  
**Author:** Julien Vulliet  
**Status:** Preliminary physical feasibility experiment; automated verification not yet validated.  
**Project:** https://github.com/Flaretic/whomi

## 1. Objective

WHOMI investigates an inexpensive optical system for checking the state of a scrambled twisty puzzle against a predetermined competition scramble. The system is intended to provide an additional independent check alongside human scramble verification, not to replace it.

The initial implementation targets 2×2 and 3×3 puzzles. Larger puzzles are considered future extensions. The research is intended to support independent construction, improvement and commercial or non-commercial implementations without dependence on a single equipment supplier.

## 2. Initial physical proof of concept

An existing manually operated pottery wheel was used as a temporary rotating platform. A scrambled cube was placed directly on its smooth metallic surface and filmed using a handheld RGB camera. The wheel was rotated by hand about its vertical axis, presenting successive lateral faces to the camera without deliberately changing the puzzle's internal state.

The camera was positioned above the horizontal plane of the cube, at an oblique angle sufficient to observe its upper face and at least one lateral face. A nominal 45° camera elevation is proposed for the eventual fixed rig; the angle in these preliminary experiments was not measured.

The experiment required no dedicated motor, custom holder, rubber grip, controlled illumination, calibrated camera or automated recognition software.

### 2.1 Mechanical observations

- A cube can be carried around a vertical rotation axis on a simple circular platform.
- The experimenter reported achieving a full revolution in approximately two seconds without visible loss of retention at that speed. This corresponds to approximately 30 RPM, or 0.5 seconds per 90° at constant angular velocity.
- More aggressive manual rotation caused the cube to slide off the platform. This establishes that friction alone should not be assumed sufficient for safe operation at arbitrary acceleration or speed.
- A rubberized surface and a shallow retaining holder are therefore proposed for the motorized design.

The two-second figure is an informal observation, not an instrumented benchmark. It does not establish that a stepper motor can perform repeated, accurately indexed 90° movements, including acceleration, braking and settling, in 0.5 seconds each. No torque, repeatability, slip rate or maximum safe acceleration measurements have been made.

### 2.2 Optical observations

The recordings demonstrate that an oblique camera and a rotating platform can expose the top face and all four lateral faces in a single rotational acquisition sequence. The bottom remains hidden.

The upper face remains observable at multiple angles, providing redundant image information. Lateral faces become easier to inspect when presented approximately square-on to the camera. Neither the camera angle nor the rotation increments need to be manually chosen by the scrambler in the proposed indexed system.

This validates the basic visibility geometry of the proposed acquisition arrangement, not the accuracy of automatic sticker recognition.

## 3. Recorded experiments

The original recordings are retained as local experimental evidence. The following metadata were inspected directly from the video files. Publication of this note does not imply that the recordings themselves have been uploaded to the repository.

| Recording | Puzzle | Display resolution | Duration | Purpose / outcome |
|---|---|---:|---:|---|
| `cubewheel.mp4` | 3×3 | 720 × 1280 | 9.28 s | Initial improvised rotational acquisition; individual facelets visibly distinguishable. |
| `77test.mp4` | 7×7 | 360 × 640 | 12.80 s | Larger-puzzle stress test; five-face visibility demonstrated, fine detail limited. |
| `772.mp4` | 7×7 | 360 × 640 | 15.50 s | Further rotational acquisition test with clearer presentation of individual faces. |
| `20261207_161932.mp4` | 7×7 | 1080 × 1920 | 10.50 s | Higher-resolution stress test; improved visible detail, but unsuccessful exact manual state transcription. |

The Full HD recording is stored as 1920 × 1080 with a rotation metadata flag indicating portrait presentation. The 360 × 640 copies contain one ninth of the pixel count of the Full HD recording. The experimenter identified messaging-app video compression as the likely explanation for the lower-resolution copies.

### 3.1 Recognition findings and limitations

Manual, AI-assisted interpretation was attempted on the recordings. A candidate 3×3 state was produced, but was not independently checked against a recorded ground-truth state. An earlier 7×7 trial could not be compared reliably with the physical cube because the experimenter had subsequently turned its layers. The later high-resolution 7×7 transcription was checked informally by the experimenter and did not match sufficiently well.

The 7×7 experiment therefore demonstrates the difficulty of dense facelet classification under uncontrolled conditions. It does **not** validate exact 7×7 reconstruction. No numerical recognition accuracy is claimed for any recording.

Observed challenges include perspective foreshortening, shadows, color differences caused by illumination, compression artifacts, small facelets and printed center logos. Larger cubes can also have nonuniform layer widths.

The 7×7 stress test is not a requirement for the initial prototype. A 2×2 or 3×3 has substantially fewer and larger facelets to classify at comparable image scale.

## 4. Proposed implementation derived from the experiment

The following describes the intended system, not a completed or validated implementation. It records the technical combination under investigation and how its components are intended to interact.

### 4.1 Mechanical and optical arrangement

- A motor-driven circular platform rotates the entire puzzle about a vertical axis without turning individual puzzle layers.
- A removable, approximately square holder centers the puzzle. A rubberized contact surface supplies grip, and a shallow rim (initially approximately 3 mm high) limits lateral displacement. An initial internal clearance of approximately 3 mm relative to the measured cube width is proposed; actual dimensions and fit must be tested.
- A fixed RGB camera at approximately 45° elevation observes the upper face and the lateral face presented toward it.
- Diffuse white illumination, a matte dark surrounding surface and fixed exposure/white balance reduce acquisition variability.
- Controlled motor acceleration, deceleration and stationary capture reduce motion blur and mechanical disturbance.
- The user may place the cube with any face upwards. No initial color orientation is prescribed.

A stepper motor with an integrated controller is the preferred initial motorized implementation. Other motor and controller arrangements can implement the same indexed acquisition method.

### 4.2 Acquisition sequence

1. Place the puzzle on the platform and allow it to settle.
2. Capture the initial upper and lateral faces.
3. Rotate the platform by 90°, settle and capture again.
4. Repeat for two further 90° rotations.
5. Assemble the five distinct observed faces in a common coordinate system using known relative platform rotations and calibrated face geometry.
6. Compare the observations with the expected puzzle state, requesting further observation whenever necessary.

Four indexed poses and three quarter turns are sufficient to expose the five faces in this arrangement. Repeat observations of the upper face can be used to check geometric alignment and color consistency. The method is applicable with either one camera observing two faces or multiple cameras observing complementary regions.

### 4.3 Facelet classification

For each visible face, estimate the four face corners and calculate a projective mapping from normalized face coordinates to the original image. For each of the N×N facelets, sample several interior locations rather than relying on a single pixel. Sampling locations may be generated from a regular kernel or a fixed Poisson disk pattern. Physical facelet widths need not be uniform; sampling geometry can be calibrated for different puzzle designs.

Classify each sample against calibrated color ranges (for example HSV or Lab), with explicit rejection of dark gaps, reflections or ambiguous samples. Accumulate per-color votes and evaluate both the winning vote fraction and the difference from the runner-up. A facelet with inadequate agreement is marked uncertain rather than forced into a color category. Repeated stationary frames can provide additional consistency checks.

Classify colors independently of the expected scramble to avoid biasing observations toward acceptance. The expected state is used only after optical classification.

### 4.4 State comparison and adaptive acquisition

Generate the expected facelet state by applying the authorized scramble notation to a solved puzzle model. Compare observed facelets against that state under consistent whole-cube rotations. Up to 24 proper spatial orientations may be considered; independently rotating unrelated faces is not sufficient for a definitive full-state comparison.

With known color scheme and consistent face orientation, a 2×2's hidden bottom corner stickers are determined by the two observed stickers on each corner. For a 3×3, hidden bottom edge stickers may admit multiple legal completions. A proposed ambiguity test is to identify visible cubies, enumerate compatible assignments of the remaining four edges and reject assignments violating observed colors, edge orientation constraints or permutation parity. A uniquely determined completion can be compared with the expected state; an ambiguous completion must not be reported as a definitive match.

If additional evidence is required, request that the operator flip the cube so that the previously hidden face becomes visible. Establish its relative orientation using an adjacent observed face or another unambiguous orientation check. An additional full platform revolution is not required if the missing face and its orientation can be recovered reliably from the new view.

Possible results include MATCH, MISMATCH, AMBIGUOUS and UNCERTAIN. When several authorized scramble states are loaded, the system may identify a matching scramble number, but must also check that it is the intended one for the attempt. A match to the wrong scramble number must not be treated as acceptance.

These mathematical and software procedures are proposed for implementation and verification. Previously discussed ambiguity percentages and misscramble detection probabilities are not reported as measured results in this note.

## 5. Validation status

| Item | Status |
|---|---|
| Rotation of a cube on an improvised platform | Observed |
| Approximate two-second manual full revolution | Informally reported; not instrumented |
| Slippage at excessive manual rotation speed | Observed by experimenter |
| Visibility of top and four lateral faces | Demonstrated in recordings |
| Higher-resolution acquisition | Demonstrated in recordings |
| Exact automatic facelet classification | Not validated |
| Exact 3×3 reconstruction | Not independently validated |
| Exact 7×7 reconstruction | Unsuccessful in manual stress test |
| 2×2 optical acquisition | Not yet tested in these experiments |
| Motorized quarter-turn positioning and settling | Not yet tested |
| Automatic ambiguity detection and adaptive flip | Proposed |
| End-to-end scramble verification | Not yet tested |
| Competition throughput, error detection and reliability | Not yet measured |

## 6. Next validation steps

1. Construct the motorized platform and interchangeable 2×2/3×3 holders.
2. Measure quarter-turn duration, settling time, repeatability and cube slippage under controlled acceleration.
3. Install fixed camera and lighting; acquire calibrated reference colors and face geometry.
4. Validate per-facelet classification against independently recorded ground-truth states, including different cube brands and logos.
5. Validate complete orientation-independent comparison and the conditional missing-face acquisition procedure.
6. Inject known scrambling errors and measure false acceptance, false rejection, uncertainty rate and end-to-end verification time.
7. Investigate larger cube support only after the initial sizes work reliably.
8. Seek Delegate approval for any competition pilot. Retain all required human verification, protect confidential scrambles and measure the incremental benefit rather than assuming a time saving.

A target of approximately 0.5 seconds per indexed quarter turn is motivated by the informal mechanical experiment, but remains subject to motor acceleration, settling and safety tests. Total scan time, including operator handling and possible flipping, must be measured independently.

## 7. Publication and reuse

This research note documents preliminary experiments and a proposed combined mechanical, optical and computational method. It is intended for public technical disclosure and community reuse. Commercial and non-commercial implementations are welcome, subject to applicable licenses and third-party rights.

The repository's accompanying GPLv3 license is the intended initial licensing choice; licensing can be reconsidered for future releases. Attribution to WHOMI and its original author is appreciated. Publication of the technical method is intended to establish a dated public record, not to claim that all described features are novel or that third-party patent rights have been cleared.

Preserve dated releases of this note and label subsequent experimental results separately from design proposals. The date at the head of the note identifies the research version, not independent proof of the date it first became publicly available.
