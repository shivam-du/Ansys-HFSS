# Antennas and transmission lines in Ansys HFSS

![Tool:Ansys HFSS](https://img.shields.io/badge/Tool-Ansys%20HFSS-125C83) ![Models:5](https://img.shields.io/badge/Models-5-08776B) ![Domain:RF and microwave](https://img.shields.io/badge/Domain-RF%20and%20microwave-63499E)

Five Ansys Electronics Desktop projects explore guided waves and antenna geometries. The project files contain the simulation setups. This repository does not include exported measurement data or standalone plots.

[Model map](#model-map) · [Choose a model](#choose-a-model) · [Inspect a design](#inspect-a-design) · [Reading the simulation results](#reading-the-simulation-results) · [Reproducible comparison](#reproducible-comparison)

## Model map

```mermaid
flowchart TD
  A[HFSS projects] --> B[Radiating structures]
  A --> C[Guided waves]
  B --> D[Microstrip patch]
  B --> E[U-slot patch]
  B --> F[Circular arc]
  C --> G[Coplanar waveguide]
  C --> H[Transmission line]
  D & E & F --> I[Matching and radiation]
  G & H --> J[Reflection and transmission]
```

A useful starting comparison is the rectangular patch and the U-slot design. Check whether the two projects use the same substrate, feed and frequency range before attributing a difference in matching to the slot.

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

## Reading the simulation results

| Question | Plot to generate | Interpretation |
| --- | --- | --- |
| Where does the antenna match the feed? | S₁₁ in dB versus frequency | Record the local minimum and its frequency |
| What bandwidth meets the chosen criterion? | S₁₁ with a threshold line | Record both crossings for each continuous band |
| Where does the antenna radiate? | Realized gain versus angle | Compare identical cuts at a stated frequency |
| How much signal reaches port 2? | S₂₁ alongside S₁₁ | Compare the same port references and line length |

If the chosen matching criterion is −10 dB, mark the lower and upper crossings around one resonance. Subtract the lower frequency from the upper to obtain bandwidth. For separate resonances, report each continuous interval individually.

## Reproducible comparison

1. Save a baseline copy and record substrate thickness, relative permittivity, conductor properties and feed geometry.
2. Change one geometric parameter at a time. For a patch, start with length. For a coplanar waveguide, try the gap between the signal trace and ground.
3. Keep the solution setup and convergence criteria consistent. Compare mesh convergence before interpreting small shifts in the response.
4. Export numerical traces and label plots with units, design revision and sweep settings. Include the radiation setup and angular cut for antenna comparisons.

These steps describe a suggested analysis of the available models. No resonance, gain or bandwidth values are claimed without exported results.

Maintained by [Shivam Chaurasiya](https://github.com/shivam-du).
