# SCARA Robot | CAD Design & Concept Demonstration

<p align="center">
  <img src="SCARA%20Robot%20Design%20Infographic.png" alt="SCARA Robot project design infographic" width="900">
</p>

<p align="center">
  <strong>A CAD-focused SCARA robot project exploring a compact articulated arm concept for pick-and-place workflows.</strong>
</p>

<p align="center">
  <a href="SCARA%20ROBOT.mp4">▶ View project demonstration</a> ·
  <a href="docs/ASSEMBLY_GUIDE.md">Assembly guide</a> ·
  <a href="docs/DESIGN_NOTES.md">Design notes</a>
</p>

---

## Project overview

This repository documents a SCARA (Selective Compliance Assembly Robot Arm) concept, its available SolidWorks assembly, a visual design overview, and a short demonstration video.

SCARA mechanisms are commonly used where fast, repeatable planar movement and vertical approach/retract motion are useful—for example, sorting, light assembly, and pick-and-place tasks. This repository presents the supplied project assets; it does not claim validated payload, repeatability, speed, or a completed production-ready controller.

## At a glance

| Item | Details |
|---|---|
| Project | SCARA Robot |
| Design focus | Mechanical / robotic arm concept |
| CAD | SOLIDWORKS assembly |
| Actuation shown in project infographic | Two NEMA 17 stepper motors and one servo motor |
| Related tools shown | SOLIDWORKS, Python, Arduino |
| Repository status | Design files and visual demonstration shared |

## Preview

### Design infographic

![SCARA Robot design overview](SCARA%20Robot%20Design%20Infographic.png)

### Demonstration

[Open or download the SCARA ROBOT.mp4 demonstration](SCARA%20ROBOT.mp4).

GitHub may display video files differently depending on browser and device. If inline playback is unavailable, use the link to download the MP4.

## Repository contents

| File | Purpose |
|---|---|
| [Assem1.SLDASM](Assem1.SLDASM) | SolidWorks assembly document |
| [SCARA Robot Design Infographic.png](SCARA%20Robot%20Design%20Infographic.png) | Project overview image |
| [SCARA ROBOT.mp4](SCARA%20ROBOT.mp4) | Demonstration video |
| [docs/ASSEMBLY_GUIDE.md](docs/ASSEMBLY_GUIDE.md) | How to open and inspect the supplied CAD assembly |
| [docs/DESIGN_NOTES.md](docs/DESIGN_NOTES.md) | Concept overview, known information, and validation checklist |

## Opening the CAD assembly

1. Download or clone this repository.
2. Open `Assem1.SLDASM` in SOLIDWORKS.
3. If SOLIDWORKS reports missing references, use **Find References** or **Pack and Go** from the original project source to collect the referenced part and subassembly files.
4. Review the assembly configuration and rebuild status before using it for manufacturing or motion studies.

**Important:** An assembly file can reference separate part files. This repository currently contains the supplied `.SLDASM` file, not a verified complete set of referenced `.SLDPRT` files. See the [assembly guide](docs/ASSEMBLY_GUIDE.md).

## Engineering development roadmap

The following are recommended next steps, not claims that these tasks are already complete:

- [ ] Add all referenced SolidWorks part and subassembly files.
- [ ] Publish an exploded view and a dimensioned drawing.
- [ ] Document link lengths, joint limits, base dimensions, and end-effector geometry.
- [ ] Define the forward and inverse kinematics model.
- [ ] Specify motor drivers, power requirements, homing, and limit-switch strategy.
- [ ] Implement and test coordinated joint motion.
- [ ] Measure workspace, repeatability, payload, and cycle time.
- [ ] Add a verified build video and test results.

## Technical documentation

- [Assembly guide](docs/ASSEMBLY_GUIDE.md)
- [Design notes and validation checklist](docs/DESIGN_NOTES.md)

## Contributing / feedback

Suggestions that improve the mechanical design, CAD completeness, kinematics, electronics, or documentation are welcome. Please include measurements, screenshots, or test evidence when proposing technical changes.

## Author

**Muneer Ahmed Khokhar**  
Mechatronics Engineering | Robotics · Mechanical CAD · Embedded Systems

- GitHub: [@muneerahmedkhokhar53-wq](https://github.com/muneerahmedkhokhar53-wq)

---

*This repository is a project showcase and working design record. Confirm dimensions, materials, tolerances, electrical ratings, and safety requirements against the actual CAD model and hardware before fabrication or operation.*
