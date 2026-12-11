# CAD Assembly Guide

This guide explains how to inspect the SolidWorks assembly supplied in this repository.

## Included CAD file

- `Assem1.SLDASM` — the supplied SolidWorks assembly document.

## Before opening

A SolidWorks assembly commonly references external part (`.SLDPRT`) and subassembly (`.SLDASM`) files. The repository currently includes the top-level assembly document only. The referenced component files have not been verified as present here.

For a fully portable CAD handoff, collect the complete referenced file set from the original design folder.

## Open the assembly

1. Clone or download this repository.
2. Launch SOLIDWORKS.
3. Select **File → Open** and choose `Assem1.SLDASM`.
4. If the missing references dialog appears, note each missing filename.
5. Locate the original component files, then use **Find References** or the browse option to reconnect them.
6. Rebuild the assembly and inspect any remaining errors or warnings.

## Recommended handoff: Pack and Go

When the complete source project is available:

1. Open the top-level assembly in SOLIDWORKS.
2. Select **File → Pack and Go**.
3. Include all referenced parts, subassemblies, drawings, and appearance files as appropriate.
4. Save the collected project into a clean folder.
5. Reopen the copied top-level assembly from that folder to confirm that references resolve.
6. Add the complete collected project to this repository.

## Recommended CAD deliverables

For a professional, reusable project release, consider adding:

- Native `.SLDASM` and all referenced `.SLDPRT` files.
- Neutral STEP export (`.STEP` / `.STP`) for cross-CAD exchange.
- STL exports only where 3D printing or mesh inspection is intended.
- Dimensioned engineering drawings (PDF).
- Exploded assembly view and bill of materials.
- A short note recording the SOLIDWORKS version and units.

## Verification checklist

- [ ] Top-level assembly opens without missing-reference prompts.
- [ ] All components rebuild without unresolved errors.
- [ ] Mates and degrees of freedom are intentional.
- [ ] Critical dimensions are documented.
- [ ] STEP export has been reopened and checked.
- [ ] Manufacturing drawings have tolerances and material notes where required.

Do not assume the assembly is manufacturing-ready until dimensions, fits, materials, loads, and safety requirements have been reviewed.
