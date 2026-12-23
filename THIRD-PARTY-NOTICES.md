# Third-party notices and source downloads

[Windows releases](https://github.com/sKomorebiz/MolScope/releases) · [Method references](docs/ACADEMIC-CITATIONS.md)

The [MolScope Non-Commercial Use License](LICENSE) covers the original workbench and documentation. Individual software components, structures, model parameters and external services retain their own terms. The installed `licenses` directory and the notices alongside each engine contain the applicable license texts.

## Source downloads for 1.0.0

For normal use, choose the [Windows x64 installer](https://github.com/sKomorebiz/MolScope/releases/download/v1.0.0/MolScope-1.0.0-Windows-x64-Setup.exe). For third-party development, choose the matching archives below. Start with `BUILD.md` or `README.md` inside the archive. GitHub's automatic source snapshots contain the distribution repository.

| Download | Contents |
| --- | --- |
| [AutoDock 4.2.6 and AutoGrid 4.2.6](https://github.com/sKomorebiz/MolScope/releases/download/v1.0.0/AutoDockSuite-4.2.6-source.zip) | Upstream source archive, generated parameter header and Windows build instructions for generic and AVX2 targets. |
| [AutoDock-GPU 1.6](https://github.com/sKomorebiz/MolScope/releases/download/v1.0.0/AutoDock-GPU-1.6-source.zip) | Pinned upstream files, modified OpenCL host files, license notices and Windows build instructions. |
| [Molecular dynamics](https://github.com/sKomorebiz/MolScope/releases/download/v1.0.0/Molecular-dynamics-Windows-source.zip) | GROMACS 2026.4, AmberClassic v3.0, MDAnalysis 2.10.0 and ParmEd 4.3.0 with patches and build recipes. |
| [Sequence search and alignment](https://github.com/sKomorebiz/MolScope/releases/download/v1.0.0/Sequence-search-Windows-source.zip) | HH-suite 3.3.0, HMMER 3.3.2, Kalign 2.04, MMseqs2, BusyBox and matching Cygwin and GCC source packages. |
| [Structural software and FFT libraries](https://github.com/sKomorebiz/MolScope/releases/download/v1.0.0/Structural-libraries-source.zip) | Upstream OpenMM 8.4.0, Open-Source PyMOL 3.1.0, MEGADOCK 4.1.4 and PocketFFT. Includes the MEGADOCK change record. |
| [Qt 6.11.2](https://github.com/sKomorebiz/MolScope/releases/download/v1.0.0/qt-everywhere-src-6.11.2.tar.xz) | Full upstream Qt distribution. Use with the recipe archive below. |
| [Qt build recipes and PySide6](https://github.com/sKomorebiz/MolScope/releases/download/v1.0.0/Runtime-Qt6-PySide6-6.11.2-source.zip) | PySide6 and Shiboken 6.11.2, conda-forge recipes and patches, and selected support libraries. |

## Rendering and the desktop runtime

**Open-Source PyMOL 3.1.0.** Copyright Schrödinger, LLC. PyMOL is a trademark of Schrödinger, LLC. MolScope is an independently developed desktop workbench. The archive includes the [upstream PyMOL source](https://github.com/schrodinger/pymol-open-source/tree/v3.1.0). The installed `runtime-config` records describe the local rendering and Windows changes. See `licenses/runtime/pymol-open-source/LICENSE.txt`.

**Qt 6 and PySide6.** The workbench loads Qt and PySide as shared libraries under the applicable LGPL terms. See `licenses/runtime/qt6-main/LICENSES`, `licenses/runtime/pyside6/LICENSES` and `licenses/runtime/GPL-3.0.txt` for the license texts. Individual modules carry their own notices. Users may replace LGPL libraries with compatible modified versions and reverse engineer the application to debug those modifications as permitted by the applicable license. For replacement instructions, see the runtime archive and [Qt's LGPL guidance](https://www.qt.io/development/open-source-lgpl-obligations).

**Other dependencies.** Python, NumPy, SciPy, Biotite, Biotraj, Gemmi, RDKit, Meeko, graphics and text libraries retain their own licenses. See `licenses/runtime`, `licenses/docking-python` and `runtime-config/package-manifest.csv`. The development manifest also identifies build-time packages.

## Molecular docking

- [MEGADOCK](https://github.com/akiyamalab/MEGADOCK) by the Akiyama Laboratory and contributors uses [CC BY-NC 4.0](https://creativecommons.org/licenses/by-nc/4.0/). Credit the authors and observe the noncommercial restriction. Contact the authors about commercial licensing. The distributed Windows patch and change records describe the adaptations to version 4.1.4.
- [HDOCKlite](https://github.com/huang-laboratory/HDOCKlite) is available separately from its authors. Its academic license covers noncommercial use and specifies citation and redistribution conditions. MolScope provides a Windows compatibility component.
- MolScope 1.0.0 uses [PocketFFT](https://github.com/mreineck/pocketfft/tree/2b80f5e8f323e5c5f5aa8f4f579265d9c364728d) under the BSD three-clause license for host transforms in MEGADOCK and the Windows HDOCK compatibility component. The supplied notice credits the original authors. MEGADOCK GPU builds use NVIDIA cuFFT on the device.
- [AutoDock and AutoGrid](https://autodock.scripps.edu/) and [AutoDock-GPU](https://github.com/forlilab/AutoDock-GPU) retain their GPL terms and the LGPL terms identified for individual files. The source packages include the corresponding Windows build files.
- [AutoDock Vina](https://github.com/ccsb-scripps/AutoDock-Vina) and [Vina-GPU 2.1](https://github.com/DeltaGroupNJUPT/Vina-GPU-2.1/tree/180272b8a5265d6ed9664178345933cebe2cd349) carry Apache 2.0 notices. See the Vina-GPU change record and patch in the selected component.

## Molecular dynamics

The standalone CGenFF conversion script ships in source form under AGPL-3.0-or-later. See `engines/dynamics/cgenff/cgenff_charmm2gmx.py` and `licenses/dynamics/cgenff-AGPL-3.0.txt`.

The distribution includes [GROMACS](https://www.gromacs.org/), [AmberClassic](https://github.com/Amber-MD/AmberClassic), [ParmEd](https://github.com/ParmEd/ParmEd), [MDAnalysis](https://www.mdanalysis.org/) and [OpenMM](https://github.com/openmm/openmm). See the individual source archives, `engines/dynamics/licenses`, Python distribution notices and the OpenMM license files in `engines/dynamics/licenses/OpenMM`. OpenMM's API, reference and CPU implementations use the MIT license. Its OpenCL implementation uses the LGPL. MolScope 1.0.0 uses the GROMACS FFTPACK implementation for host transforms and cuFFT for GPU transforms.

## Structure prediction and search

The prediction components use [AlphaFold 2](https://github.com/google-deepmind/alphafold/tree/v2.3.2), [OpenFold](https://github.com/aqlaboratory/openfold) and [AlphaFold 3](https://github.com/google-deepmind/alphafold3). See the attributions and change records under `engines/alphafold2` and `engines/af3-jax`. Obtain model parameters separately through authorized upstream channels. [AlphaFold 3 parameter terms](https://github.com/google-deepmind/alphafold3/blob/main/WEIGHTS_TERMS_OF_USE.md) apply to the model parameters.

The Windows search programs and [MMseqs2](https://github.com/soedinglab/MMseqs2/releases/tag/18-8cc5c) in 1.0.0 use Cygwin 3.6.12-1 and GCC 14.4.0-1 runtime libraries. The sequence search archive includes their source packages and the source for BusyBox 1.36.1-2. See [Cygwin licensing](https://www.cygwin.com/licensing.html). CUDA prediction tools and PuTTY Plink retain their notices in their engine directories.

## Platform components and example data

**AlphaFold Server examples.** The coordinates and confidence files in the eight `examples/af3_*` folders are subject to the [AlphaFold Server Output Terms of Use](https://alphafoldserver.com/output-terms), including restrictions on commercial use. The AURKA–TPX2 model retains its original notice. In the other seven examples, identifying names and local paths were removed while preserving the coordinates and the order of atoms and tokens. Each folder contains the notice and a record of the data source.

NVIDIA CUDA and cuFFT redistributables are supplied for use by MolScope under the NVIDIA license terms included with the relevant components. This software contains source code provided by NVIDIA Corporation. The device driver supplies OpenCL. LLVM, MinGW-w64, Open MPI and GCC components retain their licenses and applicable runtime exceptions.

Experimental structures come from the [Protein Data Bank](https://www.rcsb.org/). Each experimental example provides source information. The AURKA–TPX2 example credits [DunbrackLab/IPSAE](https://github.com/DunbrackLab/IPSAE). Cite the original depositions, datasets and papers when publishing results.
