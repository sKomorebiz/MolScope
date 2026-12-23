# Install MolScope on Windows

[MolScope](../README.md) · [Quick start](Quick-Start.md) · [Release notes](https://github.com/sKomorebiz/MolScope/releases/tag/v1.0.0)

These instructions cover **MolScope 1.0.0 for 64-bit Windows**. Setup includes Python, Qt for Python and the Open-Source PyMOL rendering engine. The core installation supports local structure viewing, interface analysis and figure export.

## Before you start

- Review the [MolScope Non-Commercial Use License](../LICENSE) and the [terms for optional components](../THIRD-PARTY-NOTICES.md). Non-commercial research and teaching are free of charge.
- Use a computer with 64-bit Windows, a functioning OpenGL graphics driver and a writable location for projects. GPU-accelerated computations have additional requirements.
- Leave room for the installation, your projects and any calculations you plan to run. Model parameters, sequence databases and trajectories can take substantially more space than the application.
- If you are upgrading, save your projects, allow active calculations to finish and exit MolScope from the Windows notification area. Back up important projects and results before upgrading.

## Install the desktop application

1. Download [MolScope-1.0.0-Windows-x64-Setup.exe](https://github.com/sKomorebiz/MolScope/releases/download/v1.0.0/MolScope-1.0.0-Windows-x64-Setup.exe) from the [release page](https://github.com/sKomorebiz/MolScope/releases/tag/v1.0.0). Choose the `.exe` file under **Assets**. The archives labeled **Source code** are snapshots of this distribution repository.
2. Run Setup and select your preferred language.
3. Confirm the installation folder. For a new installation, Setup prefers `D:\MolScope` when available and otherwise uses `%LOCALAPPDATA%\Programs\MolScope`. An upgrade normally reuses the registered location.
4. Review the components. For the [5XNL walkthrough](Quick-Start.md), the core workbench is sufficient. Choose additional components for the calculations you plan to run.
5. Finish Setup and start MolScope. Choose a writable working folder for your own output. Keep research projects and results outside the installation directory so that you can maintain and back them up separately.

## Check the installation

Choose **Open example** on the welcome screen and open **5XNL**. You should see a multicolored molecular structure and a chain list. With the bundled coordinates, the workspace reports **56 chains and 98,986 atoms**. Continue to the [interface analysis](Quick-Start.md) for a second check.

Use the sliders button beside **Export image** to change the language or text size. Press **Ctrl+S** to save a project. Closing the main window sends MolScope to the notification area. Select its icon to restore the window, or right-click the icon to exit.

## Optional components

| Task | What to prepare |
| --- | --- |
| Inspect an existing model | Open the local coordinates. Supply the corresponding confidence files when needed. |
| Run a structure prediction | Select a backend and review its runtime, driver, database and parameter requirements. Obtain model parameters through the authorized upstream process. [AlphaFold 3 parameter terms](https://github.com/google-deepmind/alphafold3/blob/main/WEIGHTS_TERMS_OF_USE.md) apply separately. |
| Run molecular docking | Choose an engine and execution platform. Use **Molecular docking → Components** to select tools. HDOCKlite is available from its authors under a separate license. MEGADOCK is licensed for noncommercial use. |
| Run molecular dynamics | Select the molecular dynamics component for the Windows GROMACS tools. Check that the intended CPU or GPU backend is available before starting a long run. Reserve space for trajectories. |
| Use an AI assistant or MCP client | Configure only the services you intend to use. Enable the local interface under **AI Assistant → MCP** only for trusted clients. Review what a connected client can access or change. |

**Research data.** The bundled example is local. Remote search, prediction, SSH and AI integrations can send inputs or selected material to another system. Check the destination and your data-sharing permissions before using unpublished sequences, structures or results.

## Troubleshooting

| Symptom | What to check |
| --- | --- |
| You downloaded a source archive | Return to [Releases](https://github.com/sKomorebiz/MolScope/releases) and choose the Windows x64 Setup executable. |
| The example is missing from the menu | Open `examples\experimental_5XNL\5XNL.cif` from the installation folder using **Import / open**. |
| The structure view is blank | Try the bundled example, check that its workspace object is visible, and select **Overview**. If the problem persists, check the graphics driver and OpenGL support in the current Windows session. |
| A compute backend is unavailable | Check the selected component, its runtime and any required parameters or drivers. Test the local example separately to narrow down the problem. |
| MolScope is running in the background | Look for an existing MolScope icon in the Windows notification area. |

If the problem persists, [open an issue](https://github.com/sKomorebiz/MolScope/issues) with a minimal example and the exact message. Remove personal paths, credentials and confidential research data.
