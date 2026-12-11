# SCARA Robot — Design Notes

## 1. Project intent

The project presents a SCARA (Selective Compliance Assembly Robot Arm) concept. SCARA architectures are suited to tasks that benefit from planar positioning with a vertical approach/retract axis, such as light pick-and-place and assembly operations.

This document separates information visible in the supplied project assets from engineering work that still needs confirmation.

## 2. Information shown in the supplied infographic

The project infographic identifies the following items:

- Two NEMA 17 stepper motors associated with the two arm joints.
- One servo motor associated with rotary control.
- SOLIDWORKS, Python, and Arduino as tools/platforms related to the concept.

These are descriptions of what the supplied infographic shows. Exact motor models, driver boards, wiring, firmware behavior, joint mapping, and performance values have not been independently verified from the CAD assembly.

## 3. SCARA mechanism overview

A conventional SCARA arm commonly combines:

- Two rotary joints for planar positioning.
- A vertical linear axis for tool approach and retract.
- A tool or end-effector suited to the target task.

The actual axis count and implementation in this particular model should be confirmed by inspecting the complete CAD assembly and hardware. Do not infer a Z-axis mechanism or gripper design solely from the SCARA name.

## 4. Kinematic model to document

For a two-link planar arm with link lengths L1 and L2, and joint angles theta1 and theta2, the standard planar position equations are:

```text
x = L1 cos(theta1) + L2 cos(theta1 + theta2)
y = L1 sin(theta1) + L2 sin(theta1 + theta2)
```

The inverse-kinematics relationship for a reachable planar target (x, y) can be developed from:

```text
cos(theta2) = (x^2 + y^2 - L1^2 - L2^2) / (2 L1 L2)
theta2 = atan2(±sqrt(1 - cos(theta2)^2), cos(theta2))
theta1 = atan2(y, x) - atan2(L2 sin(theta2), L1 + L2 cos(theta2))
```

These are generic two-link planar equations, not measured parameters or verified control code for this robot. Substitute measured link lengths, define joint zero positions and limits, and validate both elbow configurations before using the model.

## 5. Engineering data still to capture

| Parameter | Current status |
|---|---|
| Link 1 length | Not documented |
| Link 2 length | Not documented |
| Base dimensions | Not documented |
| Joint travel limits | Not documented |
| End-effector / tool geometry | Needs CAD verification |
| Vertical axis implementation | Needs CAD verification |
| Motor exact part numbers | Not verified |
| Motor drivers and supply | Not documented |
| Payload capacity | Not tested |
| Position repeatability | Not tested |
| Maximum speed / cycle time | Not tested |

## 6. Recommended validation plan

1. Complete the CAD file set and confirm assembly references.
2. Measure link lengths, offsets, and joint axes from the model.
3. Establish coordinate frames and joint zero positions.
4. Calculate the reachable workspace and check singular configurations.
5. Select drivers and power electronics from the actual motor current and voltage ratings.
6. Add homing and limit detection before autonomous movement.
7. Test low-speed motion without a payload.
8. Measure positioning error, repeatability, payload, and cycle time.
9. Record test conditions and results in a dated test report.

## 7. Safety and responsible use

Keep hands clear of moving links and pinch points. Use current-limited motor drivers, a suitable power supply, secure mounting, cable strain relief, and an accessible emergency stop during hardware tests. Validate mechanical limits and stability before increasing speed or payload.

## 8. Evidence to add in future revisions

- Dimensioned CAD screenshots.
- Complete assembly and component files.
- Joint-limit and workspace plots.
- Wiring diagram and controller source code.
- Calibration procedure.
- Repeatability and payload test results.
- A demonstration showing the actual hardware and task.

Only publish measured results with the measurement method and test conditions.
