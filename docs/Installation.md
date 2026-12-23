# Install MolScope on Windows

MolScope 1.0.0 runs on 64-bit Windows and requires a graphics driver with OpenGL support. The installer includes Python, Qt for Python and Open-Source PyMOL.

## Install or upgrade

For an upgrade, save your projects, let active calculations finish and exit MolScope from the Windows notification area.

1. [Download the Windows x64 installer](https://github.com/sKomorebiz/MolScope/releases/download/v1.0.0/MolScope-1.0.0-Windows-x64-Setup.exe) and run `MolScope-1.0.0-Windows-x64-Setup.exe`.
2. Choose a language and confirm the installation folder. For upgrades, Setup normally reuses the current folder. For new installations, it suggests `D:\MolScope` when available or `%LOCALAPPDATA%\Programs\MolScope`.
3. Select the components you need. The core workbench includes structure viewing, interface analysis and figure export.
4. Finish Setup and open MolScope. Save projects and results in a writable folder outside the installation directory.

## Check the installation

On the welcome screen, choose **Open example** and select **5XNL**. The structure and chain list should appear together. Follow the [quick start](Quick-Start.md) to inspect an interface and compare your results with the reference values.

Use the sliders beside **Export image** to change the language or text size. Closing the window keeps MolScope in the notification area. Select its icon to reopen the window or right-click to exit.

## Optional components

| Task | What to prepare |
| --- | --- |
| Structure prediction | Choose a backend and check its runtime, driver and database requirements. Obtain model parameters from the provider under the applicable terms, including the [AlphaFold 3 parameter terms](https://github.com/google-deepmind/alphafold3/blob/main/WEIGHTS_TERMS_OF_USE.md). |
| Molecular docking | Open **Molecular docking → Components** to choose an engine and execution platform. See the [component licenses](../THIRD-PARTY-NOTICES.md#molecular-docking). |
| Molecular dynamics | Select the molecular dynamics component for GROMACS on Windows. Check CPU or GPU support and reserve space for trajectories. |
| AI assistant and MCP | Configure your preferred provider. To connect a trusted client, open **AI Assistant → MCP** and enable the local interface. |

The bundled example runs locally. Remote searches, prediction services, SSH sessions and AI tools can send selected inputs to another system. Check the destination and sharing permissions before sending unpublished data.

## Troubleshooting

| Symptom | What to check |
| --- | --- |
| 5XNL is missing from the menu | Use **Import / open** to load `examples\experimental_5XNL\5XNL.cif` from the installation folder. |
| The structure view is blank | Check that the object is visible and select **Overview**. If the example also appears blank, check the graphics driver and OpenGL support. |
| A compute backend is unavailable | Check that the component is installed and its runtime, parameters and drivers are available. |

[Report an issue](https://github.com/sKomorebiz/MolScope/issues) · [MolScope license](../LICENSE) · [Third-party terms](../THIRD-PARTY-NOTICES.md)
