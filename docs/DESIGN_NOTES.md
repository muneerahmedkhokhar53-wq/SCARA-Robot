# SCARA Robot — Design Notes

## 1. Project overview

This project documents the design and physical fabrication of a SCARA (Selective Compliance Assembly Robot Arm). The CAD design has been checked in SOLIDWORKS, and the designed parts have been 3D printed.

The project has therefore progressed beyond a digital concept: the mechanical design has been reviewed in CAD and a physical printed build has been produced. This document records that verified progress while keeping unreported dimensions and performance figures open for future measurement.

## 2. Design verification and fabrication status

The following milestones have been completed:

- **CAD design:** The robot design and its mechanical arrangement have been checked in SOLIDWORKS.
- **CAD review:** The user has verified the design in SOLIDWORKS.
- **Physical fabrication:** The designed components have been 3D printed.
- **Prototype status:** A physical printed prototype has been produced from the CAD design.

The statements above describe the completed CAD review and printing work. They do not, by themselves, establish motorized operation, controller integration, payload capacity, positioning accuracy, repeatability, or cycle time. Those should be reported only after the corresponding hardware tests have been carried out.

## 3. SCARA mechanism overview

A SCARA mechanism is commonly used for tasks that require planar positioning and, depending on the implementation, vertical tool movement. Typical applications include pick-and-place, sorting, and light assembly.

The robot's actual joint arrangement, vertical-axis implementation, and end-effector configuration should be described from the verified SOLIDWORKS assembly. Avoid assuming a particular axis or gripper mechanism unless it is present in the model.

## 4. Kinematic model

For a two-link planar SCARA arm with link lengths L1 and L2 and joint angles theta1 and theta2, the forward-kinematics equations are:

```text
x = L1 cos(theta1) + L2 cos(theta1 + theta2)
y = L1 sin(theta1) + L2 sin(theta1 + theta2)
```

The inverse-kinematics relationship for a reachable target (x, y) is:

```text
cos(theta2) = (x^2 + y^2 - L1^2 - L2^2) / (2 L1 L2)
theta2 = atan2(±sqrt(1 - cos(theta2)^2), cos(theta2))
theta1 = atan2(y, x) - atan2(L2 sin(theta2), L1 + L2 cos(theta2))
```

These equations describe a standard two-link planar model. To apply them to this prototype, use the link dimensions measured from the verified CAD model and confirm the joint coordinate frames, zero positions, and mechanical limits.

## 5. Parameters to record

The CAD design has been verified and printed, but the following numerical values have not been supplied in the project notes. Add the exact values from SOLIDWORKS or physical measurements rather than estimating them.

| Parameter | Documentation status |
|---|---|
| Link 1 and Link 2 lengths | Add verified CAD dimensions |
| Base and mounting dimensions | Add verified CAD dimensions |
| Joint axes and travel limits | Record from CAD / physical checks |
| End-effector dimensions | Add verified CAD dimensions |
| Printed material and print settings | Record actual fabrication details |
| Motor exact part numbers | Record from installed components |
| Motor drivers and power supply | Record actual electronics |
| Payload capacity | Add only after load testing |
| Positioning accuracy and repeatability | Add only after measurement |
| Maximum speed and cycle time | Add only after motion testing |

## 6. Recommended next engineering tests

With the CAD review and 3D printing completed, the next stage is to validate the physical prototype and its actuation system:

1. Compare the printed components with the SOLIDWORKS dimensions and check for fit and alignment.
2. Assemble the printed parts and inspect clearances, fasteners, joint movement, and mechanical interference.
3. Integrate the motors, drivers, controller, and power supply according to their actual ratings.
4. Test each joint at low speed and verify its direction of movement.
5. Establish homing, joint limits, and emergency-stop behavior before running automated movements.
6. Validate the kinematic model using measured link lengths and known target positions.
7. Measure workspace, positioning error, repeatability, payload, and cycle time, recording the test setup and results.

These are recommended next tests, not claims that they have already been completed.

## 7. Safety

Keep hands clear of moving links and pinch points. Secure the robot base and printed components before operation. Use correctly rated motor drivers and a suitable power supply, provide cable strain relief, and keep an accessible emergency stop available during testing. Begin with low-speed, no-load tests.

## 8. Project evidence

Useful evidence for the project documentation includes:

- SOLIDWORKS assembly and dimensioned part screenshots.
- Photographs of the 3D-printed components and assembled prototype.
- A short video showing the physical build.
- Wiring diagram and controller source code, when available.
- Calibration procedure and measured test results.

Publish performance figures only when they have been measured on the physical prototype, with the test method and conditions recorded.
