# Automated Cube Scramble Verification

## Objective

Build a low-cost optical scramble verification station for speedcubing competitions, supporting 2×2 through 7×7 cubes.

The system provides an additional independent check alongside the existing human verification procedure. It does not replace the scrambler's responsibility.

## 1. Hardware

- Standard RGB webcam with fixed focus, exposure and white balance.
- Arduino-controlled stepper motor and driver (28BYJ-48 or NEMA 17).
- Rubberized rotating platform, preferably without a retaining rim.
- Optional interchangeable holders for different cube dimensions.
- Matte black cardboard enclosure.
- Diffused white LED illumination.
- Optional homing sensor.
- Smooth motor acceleration and deceleration to avoid moving cube layers.

### 1.1. Motor options

| Feature | 28BYJ-48 (5 V) + ULN2003 | NEMA 17 (1.8°) + A4988/DRV8825 |
|---|---|---|
| Estimated motor/driver cost | €2.50–5 for the kit | €18–25 combined |
| Power | 5 V; potentially powered from laptop USB | Typically external motor supply (e.g. 12 V), depending on motor and driver |
| Advantages | Cheap, compact, low current, simple wiring, integrated reduction gearbox | Higher speed and torque, direct drive, no gearbox backlash, precise 90° indexing (50 full steps for a 1.8° motor) |
| Drawbacks | Slower, gearbox backlash, limited torque, gearbox ratio may require calibration for accurate indexing | Larger, more expensive, requires current-limit adjustment and typically additional power wiring |
| Suitability | First prototype, portable USB-only station if power and speed tests pass | Faster or more robust station if the smaller motor proves insufficient |

### 1.2. USB-only prototype

- Prefer the 5 V 28BYJ-48 with ULN2003 initially: one laptop USB port for the Arduino and motor, one for the webcam.
- Estimated Arduino and motor combined current: approximately 240–390 mA, depending on board, motor and energized coils. Measure actual peak current and confirm the USB port and board power path can support it; do not assume all ports or Arduino boards provide the same usable current.
- Power the motor through its driver, never directly from GPIO. Use a suitable 5 V power distribution path and common ground; add local supply decoupling and check for voltage drops or Arduino resets.
- If USB power is insufficient, use a suitable separate supply or a USB power arrangement rated for the actual load. Never backfeed the laptop USB port.
- Release motor coils when idle if position retention is not needed.
- Rotate consistently in one direction to reduce backlash effects. Calibrate quarter-turn indexing and optionally add a homing sensor.
- Test smooth acceleration, deceleration and settling time with different cube sizes and weights. Ensure no slipping or accidental layer turns.
- Upgrade to NEMA 17 only if measured scan speed, torque or repeatability is inadequate. Set the driver current limit to suit the motor and provide the recommended supply capacitor and cooling.

Target budget: €30–50 excluding camera and existing Arduino; provisional estimate for the NEMA 17 configuration. The USB-only prototype should be cheaper. Prices and current figures are planning estimates, not verified purchasing specifications.

## 2. Cube scanning

- Detect cube face contours using classical computer vision initially.
- Extract four corner points and apply perspective correction.
- Support different physical cube dimensions independently of layer count.
- Sample the N×N sticker grid, accounting for potentially wider outer layers.
- Classify colors using calibrated reference colors, preferably in Lab space.
- Reject occluded, ambiguous or low-confidence samples.
- Capture four lateral faces using indexed 90° rotations.
- Capture top and bottom faces with known relative orientation, using a manual repositioning step initially.
- Reconstruct the complete observed state without modifying the cube.

Target: approximately 10 seconds per complete scan, including handling. Validate experimentally.

## 3. Scramble verification

- Import the authorized scramble and puzzle size.
- Generate the expected state using a deterministic cube model.
- Compare observed and expected states, allowing global cube rotations but not independent face rotations for definitive verification.
- Display MATCH, MISMATCH or UNCERTAIN.
- Highlight incorrect stickers and request another scan when necessary.
- Never accept an incomplete or uncertain observation as verified.

## 4. Automatic misscramble correction

### 4.1 Likely error detection

Generate candidate states from plausible errors in the original scramble:

- Missing or duplicated move.
- Wrong direction.
- Quarter-turn instead of half-turn (or vice versa).
- Incorrect face or slice width.
- Two adjacent moves executed in the wrong order.

Compare candidate states against the scanned state. If matched, derive a corrective transformation and simplify it. Multiple error histories may yield the same state; identifying the exact historical mistake is not required.

### 4.2 Short correction search

If no useful correction is found through error detection:

- Search directly from observed state to expected state.
- Try correction lengths from 1 through 5 moves, using a defined move metric and puzzle-specific legal move set.
- Use bidirectional search / meet-in-the-middle with hashed cube states.
- For a depth-5 search, enumerate up to 2 moves from the observed state and 3 from the expected state, then match the intermediate states.
- Prune redundant consecutive turns of the same layer or move family where safe.
- Apply configurable time and memory limits, particularly for larger cubes.
- If no short correction is found, report that rather than claiming the cube is uncorrectable.

### 4.3 Correction workflow

1. Display the proposed corrective sequence.
2. Scrambler applies the correction, subject to the Delegate's approved procedure.
3. Scan the cube again and require an exact match.
4. If correction fails or is not permitted, follow the normal competition rescrambling procedure.

Correction is advisory until its use in competition has been explicitly approved. Do not silently substitute a correction for any required rescrambling procedure.

## 5. Software architecture

- Cube state representation and move engine (reuse existing trainer components where applicable).
- Scramble parser and expected-state generator.
- Camera acquisition and face detection.
- Perspective correction, sticker sampling and color classification.
- State reconstruction and verification.
- Error diagnosis and bounded correction search.
- Arduino serial interface: rotate, home, ready.
- Simple operator UI with expected/observed faces and mismatch indicators.

## 6. Development milestones

- [ ] V1: Offline cube-state verification and simulated misscramble tests.
- [ ] V2: Manual RGB camera scanning, initially 3×3.
- [ ] V3: Motorized turntable and complete oriented six-face scan.
- [ ] V4: Extend scanning to 2×2–7×7.
- [ ] V5: Single-error diagnosis and short correction search.
- [ ] V6: Competition workflow integration and Delegate-approved pilot.

## 7. Reliability and competition constraints

- Keep human verification and required signatures.
- Protect scramble confidentiality; prefer offline operation.
- Load only the authorized scramble for the current attempt/group.
- Confirm competition use, including correction procedures, with the Delegate before deployment.
- Test deliberately misscrambled cubes and correctly scrambled cubes across sizes, brands and lighting conditions.
- Measure false acceptance, false rejection, uncertain scans, scan duration and correction success rate.
- Test independent-face ambiguity statistically, but require consistent relative orientations for definitive verification.
- Prioritize avoiding false acceptance over minimizing scan time.

## 8. Updated implementation decisions (December 2026)

These decisions supersede the initial hardware preference and milestone ordering above where they differ.

### 8.1 Selected hardware and procurement

Prefer the SparkFun PD Stepper (ROB-30118) with a compatible NEMA 17 motor: less wiring and assembly, integrated ESP32-S3, TMC2209 driver and magnetic encoder. Use BLE control from C# and an external USB-C PD charger; the webcam connects to the laptop. The inexpensive 28BYJ-48 remains an optional experiment, not a prerequisite.

| Option | Approximate motor/controller/power cost | Advantages | Drawbacks |
|---|---:|---|---|
| 5 V 28BYJ-48 + ULN2003 | €2.50–5 | Cheap; potentially laptop USB powered | Slower, geared backlash, Arduino and wiring required |
| NEMA 17 + A4988 | €28–42 | Fast, direct drive, inexpensive | External supply, wiring, current-limit setup, supply capacitor and possible heatsink |
| ACT integrated NEMA 17 | €50–60 | Integrated driver, fewer wires | Still requires controller and motor power supply |
| SparkFun PD Stepper + NEMA 17 | €110–120 using Swedish quoted prices | Integrated controller/driver, BLE, optional encoder feedback, compact assembly | Higher price, firmware development, compatible motor and PD charger required |

Supplier links from the project discussion (prices, stock and shipping are historical planning information, not newly verified):

- [Electrokit Sweden – PD Stepper](https://www.electrokit.com/en/pd-stepper-stegmotordrivare-esp32-s3-usb-pd): previously 1,049 SEK.
- [Electrokit – NEMA 17 motor](https://www.electrokit.com/en/stegmotor-1.80.4nm-bipolar): previously 199 SEK; confirm mounting and rear shaft compatibility by phone before ordering. Combined quoted price 1,248 SEK (~€113 at the earlier approximate conversion).
- [SparkFun – PD Stepper kit](https://www.sparkfun.com/pd-stepper-full-kit.html): manufacturer product details; motor sold separately.
- [Mouser Bulgaria](https://www.mouser.bg/): search 474-ROB-30118.
- [Opencircuit Netherlands](https://opencircuit.shop/product/pd-stepper-nema-17-stepper-driver-controller).
- [Olimex Bulgaria – 5 V motor and driver](https://www.olimex.com/Products/Robot-CNC-Parts/StepperMotors/SM-5VDC-DRV/).
- [Robotev Bulgaria – A4988](https://www.robotev.com/product_info.php?products_id=311) and [NEMA 17](https://www.robotev.com/product_info.php?products_id=312).
- [Shapata Bulgaria – NEMA 17](https://shapata.com/product.php?lang=BG&product=210&show=desktop).
- [Reichelt – ACT integrated stepper](https://www.reichelt.com/de/en/shop/product/all-in-one_stepper_motor_nema_17_1_8_12_v-260762).
- [NKX Motor – integrated NEMA 17](https://www.nkxmotor.si/en/shop/stepper-motors/nema17/nema-17-stepper-motor-40ncm-1-7a-with-integrated-driver/).

Confirm the PD voltage/current profile, motor connector pinout, current rating and mounting compatibility. The encoder magnet is optional for open-loop operation if firmware supports it; confirm before purchase. BLE is a proposed custom firmware interface, not assumed to be available out of the box. Encoder feedback measures the shaft, not cube slippage.

### 8.2 Mechanical rig

- Bring the motor and representative cube collection to a local 3D printing shop; measure the shaft and fit a removable coupling to it.
- Start with a roughly 100 mm circular platform and black rubber surface. Test flat platform first, then optional shallow 3–5 mm retaining inserts if needed.
- Interchangeable inserts by puzzle size, not manufacturer; prototype internal width based on owned modern cubes plus roughly 3 mm total clearance. Check actual fit and optical occlusion. Observed old/new 5×5 size difference is about 2–3 mm; outer layers on the user's large cubes are approximately 10 mm wide, but this is not a universal specification.
- Matte black enclosure, diffuse white illumination, fixed webcam with locked exposure and white balance where available. Tilt camera to see the top and one lateral face. Ensure focus at working distance.
- Three clockwise quarter turns expose four lateral faces plus top, with repeated top observations. Target 1–2 seconds per quarter turn; roughly 5–7 seconds for five faces, 10–15 seconds for a complete scan including manual repositioning. These are unmeasured targets.
- Capture the sixth face with an adjacent already identified face or a prescribed, verified reorientation. Never assume a manual flip preserves the reference without checking.

### 8.3 Two acquisition backends

**Motorized:** calibrated homography or mapping grid for each view; adjust for placement and physical dimensions using face boundaries when needed. Use known rotation direction and relative orientation. Support even and odd cubes.

**Freehand:** initially odd cubes only (3×3, later 5×5/7×7). Identify face by fixed center and compare all four in-plane rotations. This is a screening check, not a mathematical guarantee of full state equality; retain human verification and add adjacent-face orientation checks for definitive scans. Require all six distinct faces, stable readings and no intervening layer turns. Manual mode and motorized mode share the downstream pipeline.

### 8.4 Vision implementation

- First prototype: manually select four corners and calculate homography (3×3 matrix, eight independent parameters; 8×8 inhomogeneous or 8×9 homogeneous system). Map normalized sampling coordinates directly back to the original camera texture; a rectified image is optional.
- Optional piecewise bilinear UV mapping grid for lens distortion or more complex calibration. A single bilinear patch is not an exact projective transform.
- Use HSV initially: low saturation plus adequate brightness for white; circular hue classification for red, orange, yellow, green and blue. Calibrate thresholds across plastics and lighting; reject dark gaps, highlights and uncertain pixels. Lab distance is a fallback.
- Use mode of classified samples (3×3 or 5×5 kernel, or fixed Poisson disk offsets). Record winning vote fraction and margin over runner-up; include unknown samples in reliability checks. Voting fraction is not a calibrated probability. Do not force colors to match the expected scramble.
- Account for wider outer cubies on large puzzles; configurable relative sampling positions and smaller bottom-row sampling regions if holder occludes them.
- Debug display: raw frame, face corners, sampling positions, HSV distributions, per-sticker votes/confidence, expected and observed grids.
- Freehand YOLO Pose: one CubeFace class, four independent keypoints, consistent corner convention. OBB is insufficient for exact perspective geometry. Start with 640×640 inference and original-resolution sampling. Tune NMS for adjacent faces, reject nonconvex/degenerate quads, use temporal consensus and stationary frames.
- Collect diverse videos of hands holding cubes; start with 200–300 annotated frames, iterate with model-assisted labels. Split by recording session/person rather than adjacent frames. Obtain appropriate consent for training and separate permission for public redistribution; avoid identifiable faces/audio/backgrounds and strip metadata. Publish model alone if dataset redistribution is not authorized.
- [Ultralytics Pose](https://docs.ultralytics.com/tasks/pose/), [Pose dataset format](https://docs.ultralytics.com/datasets/pose/), [CVAT](https://www.cvat.ai/). Export ONNX and reuse existing C#/DirectML infrastructure. Check applicable model/software licenses before distribution.

### 8.5 Five-face versus full verification

A tilted rig can capture five faces quickly. For a known standard 2×2 color scheme, the two observed stickers on each hidden-face corner identify the remaining color (subject to reliable geometry and recognition). For 3×3, hidden edge colors are not necessarily uniquely determined; for larger cubes hidden center stickers introduce further ambiguity. Label incomplete scans as partial unless uniqueness is actually established. Full six-face, consistently oriented comparison is the default definitive check.

### 8.6 Cube engine and scramble identification

- Start with existing 3×3 state engine, then 2×2. Generalize later to NxN sticker permutations using integer coordinates and face normals, cached move permutations and a generic move representation (axis, start layer, layer count, quarter turns).
- Parse official scramble notation rather than generating official scrambles. Reference implementations: [TNoodle-lib](https://github.com/thewca/tnoodle-lib), [csTimer](https://github.com/cs0x7f/cstimer), [NxNxN solver](https://github.com/dwalton76/rubiks-cube-NxNxN-solver). Use as test oracles; check licenses before copying/porting code.
- Precompute all five regular scramble states for the authorized group. Identify which scramble matches automatically, then compare the detected number against the intended attempt/scorecard. Return MATCH, WRONG NUMBER, MISMATCH, UNCERTAIN or AMBIGUOUS. A match to any of the five is not by itself authorization to release a cube. Extra scrambles are out of scope initially.
- Test all 24 proper whole-cube rotations where appropriate. Do not accept mirrored states. For independent face screening, test four in-plane rotations; measure false acceptance on simulated realistic scrambling errors rather than assuming a numerical probability.

### 8.7 Correction policy

For 2×2, solve and rescramble rather than implement correction initially. For 3×3, search for short corrections (prefer 1–3 moves, configurable maximum 4–5 for experiments). With 18 face moves, depth 4 is 104,976 raw sequences at that depth; meet-in-the-middle uses two depth-2 frontiers. For larger cubes initially test plausible scramble transcription errors only or use a bounded search. GPU brute force is optional experimentation; CPU bidirectional search is the baseline. Require complete reliable observed state before proposing correction and rescan afterwards. Keep correction advisory pending regulatory approval.

### 8.8 Competition workflow and benchmarks

- Initial demonstration with personal cubes and nonofficial scrambles, separate from competition operations. Discuss any official pilot with Delegate; retain human checks/signatures and protect scramble confidentiality. [WCA Regulations](https://www.worldcubeassociation.org/regulations/).
- Target 10–15 seconds per cube, with five-face screening potentially faster. Theoretical throughput 240–360 cubes/hour/station, excluding other delays. Measure actual end-to-end throughput and queueing; 21 tables and 80 competitors imply up to 400 attempts in the opening round, assuming five attempts each. Finals with 10–15 competitors imply 50–75 attempts. Shared scanner per scrambling station is a possible deployment, not a fixed requirement.
- Measure false acceptance/rejection, uncertainty, time, correction coverage, missed motor steps/slippage and operator workload. Test deliberate wrong scramble numbers, missing moves, wrong direction, wrong face, wrong turn amount and swapped moves. Prioritize reliability over speed.

### 8.9 Existing related projects

- [CubeCheck](https://check.cubing.in/) / [project page](https://cubing.in/projects/cubecheck): user tested it and reported flickering/poor detection; implementation not independently inspected.
- [CubeTimer](https://github.com/Jcassio-dev/cubetimer)
- [rcube-scan](https://github.com/aaron-wang/rcube-scan)
- [Cube-Solver](https://github.com/amlelephant/Cube-Solver)
- [cube-solver](https://github.com/sebastienlato/cube-solver)
- [rubik_solver](https://github.com/ductm54/rubik_solver)

These are previously identified references, not verified endorsements or confirmed feature comparisons.

### 8.10 Revised development order

- [ ] Order PD Stepper and compatible motor after supplier confirmation; arrange platform printing.
- [ ] In parallel, implement 3×3 state verification, five-scramble identification and simulated misscramble tests.
- [ ] Manual corner selection, homography, HSV/mode sampling and debugging UI.
- [ ] Train freehand YOLO Pose detector and validate 3×3 screening.
- [ ] Integrate BLE motor control, calibration and complete oriented six-face scanning.
- [ ] Add 2×2 support and validate five-face reconstruction assumptions.
- [ ] Add bounded 3×3 correction and rescan workflow.
- [ ] Extend generic NxN model and larger cube acquisition.
- [ ] Demonstrate prototype and gather feedback; seek Delegate approval before official use.

## 9. Next design change

Reserved for the next project decision.
