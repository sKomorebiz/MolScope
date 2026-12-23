# MolScope

MolScope is a Windows desktop workbench for studying the three-dimensional structures of plant biomolecules. It uses [Open-Source PyMOL](https://github.com/schrodinger/pymol-open-source) for rendering. Follow a residue from the sequence to the structure, inspect its contacts across an interface, and turn the same view into an annotated figure.

**[Download MolScope 1.0.0 for Windows x64](https://github.com/sKomorebiz/MolScope/releases/download/v1.0.0/MolScope-1.0.0-Windows-x64-Setup.exe)** · [Installation](docs/Installation.md) · [Quick start](docs/Quick-Start.md) · [All releases](https://github.com/sKomorebiz/MolScope/releases)

![MolScope connects structure visualization, interface analysis, figure preparation and computational workflows in a single workspace.](assets/molscope-overview.png)

![The MolScope workspace with module navigation on the left and the analysis dashboard on the right.](assets/molscope-workspace.png)

## Explore the workbench

- **Inspect structures and predictions.** Open PDB, mmCIF or BinaryCIF coordinates. For supported AlphaFold results, view local confidence and predicted aligned error alongside the model.
- **Analyze interfaces.** Select chain groups, set the distance cutoff and examine individual contacts in the table and the 3D view.
- **Prepare figures.** Edit labels, save a project, and reuse styles and views across a series of structures.
- **Review calculations.** Optional workflows support structure prediction, molecular docking and molecular dynamics. Bring results back into the workspace to compare models or examine trajectories.
- **Connect AI tools.** Use the built-in assistant or connect a compatible client through the Model Context Protocol (MCP). See [optional components and data handling](docs/Installation.md#optional-components).

## Cite MolScope

MolScope contributors (2026). *MolScope* (version 1.0.0) [Computer software]. [GitHub release](https://github.com/sKomorebiz/MolScope/releases/tag/v1.0.0).

Report the input structure or model, chain selections and analysis settings alongside the software version. Cite the original data and methods you used. See [citation metadata](CITATION.cff) and [method references](docs/ACADEMIC-CITATIONS.md).

## Support and licensing

For [issue reports](https://github.com/sKomorebiz/MolScope/issues), include your Windows and MolScope versions, a small public example, the steps you took and the result you expected.

MolScope is free for non-commercial research, teaching and personal study. You may publish figures and results in journals, theses and other scholarly work. Commercial use requires written permission. See the [MolScope Non-Commercial Use License](LICENSE) and [third-party terms and source downloads](THIRD-PARTY-NOTICES.md).

[Release history](CHANGELOG.md) · [Third-party downloads](THIRD-PARTY-NOTICES.md#source-downloads-for-100)
