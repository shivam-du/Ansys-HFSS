# Antennas and transmission lines in Ansys HFSS

Five Ansys Electronics Desktop projects explore guided waves and antenna geometries. The project files contain the simulation setups. This repository does not include exported measurement data or standalone plots.

## Choose a model

| HFSS project | What to inspect |
| --- | --- |
| [Microstrip patch antenna](MicroStrip%20Patch%20Antenna.aedt) | Patch dimensions, feed location and input matching |
| [U-slot patch antenna](U%20Slot%20Patcha%20Antenna.aedt) | Slot dimensions and resonances relative to the rectangular patch |
| [Circular arc antenna](Circular%20Arc%20Antenna.aedt) | Radiating geometry and far-field pattern |
| [Coplanar waveguide](CPW.aedt) | Signal strip, ground spacing and port definition |
| [Transmission line](Transmission%20Line.aedt) | Propagation and reflections between ports |

## Inspect a design

1. Download a project and open a working copy in a compatible, licensed installation of Ansys Electronics Desktop.
2. Select the HFSS design. Check geometry units, substrate properties, boundaries, excitations and the frequency sweep before solving.
3. Validate the setup and run the analysis. Review mesh convergence before interpreting the results.

For antennas, compare **S₁₁**, VSWR and realized gain at the same frequency. For two-port lines, plot **S₁₁** and **S₂₁** together. Record the reference impedance and sweep range with each plot so another reader can reproduce the comparison.

Maintained by [Shivam Chaurasiya](https://github.com/shivam-du).
