<h1 align="center">Siemens Xpedition - PCB Layout and Verification Suite for Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Stable-2ea44f?style=flat&labelColor=24292e" alt="Status Stable">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-3178c6?style=flat&logo=windows&logoColor=white&labelColor=24292e" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-7c3aed?style=flat&labelColor=24292e" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-4c9a2a?style=flat&labelColor=24292e" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Version-2026.1-ffa500?style=flat&labelColor=24292e" alt="Version 2026.1"></p>

<p align="center"><i>Siemens Xpedition - PCB design software, schematic capture, layout editor, DRC verification</i></p>

<p align="center"><img src="./assets/cover.png" alt="Siemens Xpedition on Windows, reference page banner" width="100%"></p>

<h2 align="center">⚙️ Install Now</h2>

<p align="center">
  <a href="https://ethannguyen45.github.io/siemens-xpedition/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## About Siemens Xpedition

Siemens Xpedition is a professional electronic design automation (EDA) platform from Siemens Digital Industries Software for schematic capture, PCB layout, and manufacturing verification of complex printed circuit boards on Windows workstations.

## Requirements

| Spec | Minimum | Recommended |
|---|---|---|
| OS | Windows 10 64-bit (21H2) | Windows 11 64-bit (23H2 or later) |
| CPU | Intel Core i5, 4 cores | Intel Xeon or Core i9, 8+ cores |
| RAM | 16 GB | 32 GB or more |
| GPU | DirectX 11 capable, 2 GB VRAM | Professional GPU, 8 GB VRAM, certified driver |
| Storage | 50 GB free SSD space | 200 GB NVMe SSD |
| License | Node-locked or floating license server reachable on LAN | Redundant license server with failover |
​
## Recipes

### Recipe 1: Create a new PCB project from a template

Start a layout job with the correct stackup and constraints already loaded.

1. Open Xpedition Designer and choose File > New > Project.
2. Select a template from the PCB Templates folder, such as a 4-layer or 6-layer starter.
3. Name the project, set the directory, and click OK.
4. Confirm the layer stack in Setup > Layer Stack Editor before placing parts.

**Gotcha:** Templates carry default design rules; if your fab house needs tighter trace and space, edit the constraint set before routing, not after.

### Recipe 2: Import a netlist and place components

Bring schematic connectivity into the layout and seed part placement.

1. In Xpedition Layout, open File > Import > Netlist and select the .kyn or EDIF file exported from Designer.
2. Map any missing footprints in the Import dialog before confirming.
3. Run Place > Spread to fan out parts around the board outline.
4. Use Place > Cluster to group decoupling caps near their ICs.

**Gotcha:** Unmapped footprints abort the import silently in some builds; check the import log for unresolved part references.

### Recipe 3: Set up and run a design rule check

Verify clearances, widths, and connectivity before release.

1. Open Setup > Constraints and confirm trace width, spacing, and via rules per net class.
2. Choose Verify > DRC and select the rule set to apply.
3. Review violations in the Results panel and double-click each to jump to the location.
4. Fix or waive items, then rerun DRC until clean.

**Gotcha:** Waived violations persist in the project file; audit the waiver list before handing off to fabrication.

### Recipe 4: Route a differential pair
​
Route matched-impedance pairs with controlled length and gap.

1. Select the differential pair net class in the Net Explorer.
2. Activate Route > Interactive Route and click the first pad of the pair.
3. Use the pair-routing mode toggle to lock gap and width to the constraint.
4. Add tuning accordions with Route > Tune to hit the target length.

**Gotcha:** Length tuning after adding a plane cut can invalidate impedance; recheck the stackup reference layer for the tuned segment.

### Recipe 5: Generate Gerber and drill output

Produce fabrication data from a finished layout.

1. Open File > Export > Gerber and choose the output directory.
2. Select layers in the Gerber Setup dialog and confirm apertures and units.
3. Export NC Drill separately with the correct format and tool table.
4. Zip the outputs and inspect one layer in a Gerber viewer before sending.

**Gotcha:** Silkscreen clipped by solder mask openings causes fab questions; enable the mask-to-silk check in the export options.

### Recipe 6: Run a signal integrity simulation

Check critical nets for impedance and crosstalk issues before sign-off.

1. Open Analysis > Signal Integrity and select the nets to analyze.
2. Assign IBIS models to drivers and receivers in the Model Assignment dialog.
3. Set the stackup and reference planes in the simulation setup.
4. Run the sweep and review the eye diagram and crosstalk report.

**Gotcha:** Missing or mismatched IBIS models yield misleading results; confirm model pin names match the schematic symbols.

## FAQ

### How do I move a project between Xpedition and PADS?

Use File > Export > PADS or the equivalent import in PADS Layout, then verify net classes and constraints survived the translation, since mapping is not lossless.

### Can Xpedition Layout open Altium or Cadence files directly?

No native import exists for those formats. Convert through neutral formats such as EDIF or ODB++, or use a third-party translator, and recheck layer mapping.

### Where are Xpedition design rules stored?

Constraints live inside the project database under the Constraints setup, and team libraries can be shared through the central library server on the network.

### How do I set up a team design on a shared server?

Enable the Xpedition team design option, point the project at the shared library and data server, and confirm all users have write access to the collaboration directory.

## Notes

Siemens Xpedition and related product names are trademarks of Siemens Digital Industries Software. Feature names, menu paths, and file formats may differ between releases; consult the documentation shipped with your specific version.

Windows is a trademark of Microsoft Corporation.

<!-- m:a3413bc0b2 -->
