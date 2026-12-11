# SCARA Robot | CAD Design & Plotter Parts

<p align="center">
  <img src="SCARA%20Robot%20Design%20Infographic.png" alt="SCARA Robot project design infographic" width="900">
</p>

<p align="center">
  <strong>A SolidWorks-based SCARA robot and plotter parts project, presented with CAD assets, a design overview, and a demonstration video.</strong>
</p>

<p align="center">
  <a href="SCARA%20ROBOT.mp4">▶ Project demonstration</a> ·
  <a href="SCARA_Plotter_Parts.zip">Download SCARA plotter parts</a> ·
  <a href="docs/ASSEMBLY_GUIDE.md">Assembly guide</a> ·
  <a href="docs/DESIGN_NOTES.md">Design notes</a>
</p>

---

## Project overview

This repository documents a SCARA (Selective Compliance Assembly Robot Arm) design concept and its related plotter parts. It brings together the supplied SolidWorks assembly document, a compressed parts archive, a visual design overview, and a demonstration video.

SCARA mechanisms are commonly used for planar positioning with a vertical approach/retract motion in applications such as light assembly and pick-and-place. The repository is a project record; measured payload, repeatability, speed, and production readiness are not claimed unless supported by future test evidence.

## Project snapshot

| Area | Available material |
|---|---|
| Mechanical CAD | SolidWorks assembly document |
| Additional CAD components | SCARA plotter parts ZIP archive |
| Visual documentation | Project infographic |
| Demonstration | MP4 video |
| Engineering notes | Assembly guide and design/validation notes |

The infographic identifies two NEMA 17 stepper motors, one servo motor, and SOLIDWORKS, Python, and Arduino as related tools/platforms. Exact motor models, driver electronics, wiring, and performance values should be verified against the actual design and hardware.

## Preview

### Design infographic

![SCARA Robot design overview](SCARA%20Robot%20Design%20Infographic.png)

### Demonstration

[Open or download the SCARA ROBOT.mp4 demonstration](SCARA%20ROBOT.mp4).

## Repository contents

| File | Purpose |
|---|---|
| [Assem1.SLDASM](Assem1.SLDASM) | Supplied SolidWorks assembly document |
| [SCARA_Plotter_Parts.zip](SCARA_Plotter_Parts.zip) | Compressed archive of additional SCARA plotter parts |
| [SCARA Robot Design Infographic.png](SCARA%20Robot%20Design%20Infographic.png) | Project overview image |
| [SCARA ROBOT.mp4](SCARA%20ROBOT.mp4) | Project demonstration video |
| [docs/ASSEMBLY_GUIDE.md](docs/ASSEMBLY_GUIDE.md) | CAD opening and reference troubleshooting |
| [docs/DESIGN_NOTES.md](docs/DESIGN_NOTES.md) | Concept overview, kinematics background, and validation checklist |

## Getting the CAD files

1. Download the repository or download [SCARA_Plotter_Parts.zip](SCARA_Plotter_Parts.zip).
2. Extract the ZIP archive into a dedicated project folder.
3. Open the relevant SolidWorks assembly in SOLIDWORKS.
4. If SOLIDWORKS reports missing references, use **Find References** to locate the component files.
5. Rebuild the assembly and check for unresolved references or mate errors.

**CAD handoff note:** The ZIP archive is listed as an uploaded parts package. Its internal file list and whether it contains every component referenced by `Assem1.SLDASM` have not been independently verified. Confirm that the archive contains all required parts and subassemblies before treating the CAD package as complete. See the [assembly guide](docs/ASSEMBLY_GUIDE.md).

## Engineering development roadmap

Recommended next steps—not claims of completed work:

- [ ] Verify the ZIP contents and all assembly references.
- [ ] Confirm the top-level assembly opens and rebuilds without missing files.
- [ ] Add dimensioned drawings, an exploded view, and a bill of materials.
- [ ] Document link lengths, joint limits, base dimensions, and tool geometry.
- [ ] Define and validate forward and inverse kinematics using measured dimensions.
- [ ] Document motor drivers, power requirements, homing, and limit-switch strategy.
- [ ] Test coordinated motion and record workspace, repeatability, payload, and cycle time.
- [ ] Add verified build photographs and test results.

## Technical documentation

- [Assembly guide](docs/ASSEMBLY_GUIDE.md)
- [Design notes and validation checklist](docs/DESIGN_NOTES.md)

## Author

**Muneer Ahmed Khokhar**  
Mechatronics Engineering | Robotics · Mechanical CAD · Embedded Systems

- GitHub: [@muneerahmedkhokhar53-wq](https://github.com/muneerahmedkhokhar53-wq)

---

*This repository is a project showcase and working design record. Confirm dimensions, materials, tolerances, electrical ratings, and safety requirements against the actual CAD model and hardware before fabrication or operation.*
