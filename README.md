# QTπ Quantum Simulator

Build quantum circuits, run them, and see why they work. QTπ (QTPI) is a free Windows app for students, teachers and researchers.

**[Download QTπ for Windows](https://github.com/eggshell101/qtpi/releases/latest)**

Version 1.0.0, released 30 December 2026.

![The main window, with the list of algorithms and a drawing of Grover's search](pictures/main-window.png)

## What you can do

- **Build circuits** of up to 10 qubits, or 5 qutrits. Drag gates onto the wires, move them, and undo any change.
- **Step through** a circuit one gate at a time and watch the state change.
- **Load 39 ready-made algorithms**, including teleportation, Grover's search and Shor's algorithm for 15. Each has an explanation and something to try.
- **Start from zero** with a short tutorial and 12 challenges.
- **Run shots with noise**, like a real quantum computer, and compare the counts with the exact result.
- **Study the state** with amplitudes, Bloch vectors, entropy, density matrices and parameter sweeps.
- **Make your own gates** from a matrix or from part of a circuit.
- **Open OpenQASM 2 and 3 files**, export OpenQASM 2 and CSV, and save figures as SVG, PDF or PNG.

| | |
|---|---|
| ![Circuit builder with the results of 1,000 shots](pictures/circuit-builder.png) | ![Density matrix of a three-qubit circuit](pictures/density-matrix.png) |
| ![Bloch sphere with the path of the state](pictures/bloch-sphere.png) | ![A particle tunneling through a barrier](pictures/tunneling.png) |

## Install

1. Download `QTPI-Setup-1.0.0.exe` from the [latest release](https://github.com/eggshell101/qtpi/releases/latest).
2. Open it and follow the steps. You don't need Python or an administrator password.
3. Start QTπ from the desktop or the Start menu.

The installer is not signed yet, so Windows may say "unknown publisher". Check that you downloaded it from this page, then choose **More info** and **Run anyway**. The release page lists the file's SHA-256 so you can check your copy.

You need 64-bit Windows 10 or 11 and about 250 MB of free space.

## Your data

There is no account. Your circuits, gates and progress stay on your computer, in the `.qtpi` folder of your user folder. Uninstalling the app leaves them there.

## Problems and ideas

Open an [issue](https://github.com/eggshell101/qtpi/issues) and say what you did and what happened.

## Licence

Copyright 2026 Kantipudi Charan Sai Sree. All rights reserved. You may download, install and use QTπ for free, including for teaching and research. Please share the link to this page instead of the file. The source code is not public.

QTπ uses Qt and PySide6 under the GNU LGPL version 3, and other open-source libraries. Their licences are in the `licences` folder where the app is installed.
