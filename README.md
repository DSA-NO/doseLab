# doseLab

[![CI (main)](https://github.com/DSA-NO/doseLab/actions/workflows/ci.yml/badge.svg?branch=main&event=push)](https://github.com/DSA-NO/doseLab/actions/workflows/ci.yml?query=branch%3Amain+event%3Apush)

doseLab is a Geant4 application for ionization chamber dosimetry in a water phantom, with Farmer and Roos chamber presets and reference and Fano scenarios.

## Get started

Clone the repository (or start in your existing checkout):

```bash
git clone https://github.com/DSA-NO/doseLab.git
cd doseLab
```

Install micromamba and build the application:

**Note:** Both `build` and `run` recreate the lab's `build/` directory. Save
anything needed from that directory first, and keep host builds elsewhere.

```bash
./scripts/install-micromamba.sh
export PATH="$HOME/.local/bin:$PATH"
./scripts/run-micromamba.sh build
```

The installer places micromamba in `$HOME/.local/bin` by default. On Linux
x86-64, the run script creates or verifies the `geant4-doseLab` environment
against `environment-linux-64.lock`; other supported platforms use
`environment.yml` without lock verification. Build and run commands isolate
the lab environment from inherited Geant4 and compiler paths.

## Run

Run a small batch example or open a visualization:

```bash
./scripts/run-micromamba.sh run -b run-simple.mac
./scripts/run-micromamba.sh run -v vis-ref-10x10-d5cm-6mv-farmer.mac
```

Visualization requires a graphical display. For another macro, replace the
filename. Options include `-t N` for threads, `-p option4|livermore|penelope`
for the EM model, and `-r on|off` for radioactive decay (default: off).
For an interactive environment shell, run `./scripts/run-micromamba.sh shell`.

The program prints `Output path:` for each ROOT output file; see the analysis
guide for inspection and interpretation.

## More documentation

- [REFERENCE.md](REFERENCE.md): advanced configuration, macros, and workflows.
- [ANALYSIS.md](ANALYSIS.md): output and analysis.

## AI usage and acknowledgements

AI-assisted changes are reviewed by humans. The project is released under the
[MIT License](LICENSE), uses [Geant4](http://cern.ch/geant4/license), and has
received assistance from GitHub Copilot in VS Code.
