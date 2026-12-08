# doseLab Reference

Advanced environment, macro, and application details. For setup and first runs, see [README.md](README.md).

## Locked environment maintenance

`environment.yml` declares the dependencies; `environment-linux-64.lock` records the exact conda packages used locally and in Linux CI. The run script and default production build stop if the manifest or installed conda packages do not match the lock. Check without building with `./scripts/run-micromamba.sh check`.

To replace a mismatched environment, first save anything you need from it. These commands remove the entire named environment, including packages you added:

```bash
micromamba env remove -n geant4-doseLab
./scripts/run-micromamba.sh setup
```

After intentionally changing `environment.yml`, regenerate the lock on Linux x86-64 using a fresh temporary solve. Review and commit both files:

```bash
tmp="$(mktemp -d)"
micromamba create -y -p "$tmp/env" -f environment.yml
{
  printf '# Generated from environment.yml for linux-64.\n'
  printf '# environment.yml sha256: %s\n' "$(sha256sum environment.yml | awk '{print $1}')"
  printf '@EXPLICIT\n'
  micromamba list -p "$tmp/env" --explicit --md5 | grep '^https\?://'
} > "$tmp/environment-linux-64.lock"
mv "$tmp/environment-linux-64.lock" environment-linux-64.lock
micromamba env remove -y -p "$tmp/env"
rmdir "$tmp"
```

Run these commands in a shell with `set -e` and `set -o pipefail` so a failed solve or export does not replace the lock. Lock verification checks conda package records, not changes made by pip or manual edits inside an environment. Custom production environments are not verified against the lock.

Builds and batch runs use `scripts/run-isolated.sh` to clear inherited compiler, library, Geant4 dataset, ROOT, CMake and Python paths before activating the lab environment. Operating-system libraries are still required. An interactive shell or a direct `micromamba run` can reintroduce settings from the user's shell. The production build uses `cmake --fresh` (CMake 3.24 or newer) to discard stale configuration cache entries.

## How To Run

You can run doseLab in two supported ways:

- **A) Reproducible micromamba workflow** (recommended for consistency with CI)
- **B) Your own local Geant4 environment** (recommended if you already maintain a validated Geant4 setup)

## Build Folder Policy

To avoid mixing host and environment-specific builds, use dedicated build directories:

- `build-production`
  - Canonical reproducible build used for baseline checks and CI parity.
- `build-dev-mamba`
  - Optional local sandbox for iterative development inside the micromamba environment.
- `build-check`
  - Temporary sanity-check directory; safe to delete after validation.
- `build`
  - Recreated by `run-micromamba.sh build` and `run-micromamba.sh run`. Do not store a host build or other needed files here when using those commands.

For local host-Geant4 builds, use a different directory if you also use the micromamba wrapper. Do not mix the two environments in one build directory.

## Parallel Setup (Local Geant4 + Micromamba)

If you use both workflows on the same machine, keep your shell neutral by default and opt in per session.

- Do not auto-source `geant4.sh` in shell startup files.
- Do not auto-activate a conda/mamba environment in shell startup files.
- Activate only one stack at a time in a given shell.

Quick checks before configuring/building:

```bash
env | grep -Ei '(^|_)(g4|geant4|rootsys|root_|cmake_prefix_path|ld_library_path)=' || true
echo "CONDA_DEFAULT_ENV=${CONDA_DEFAULT_ENV:-none}"
```

Typical session switches:

```bash
# Local Geant4 session
source "$HOME/geant4/install/bin/geant4.sh"

# Micromamba session
micromamba activate geant4-doseLab

# Return to neutral (example)
micromamba deactivate || true
unset Geant4_DIR G4INSTALL G4SYSTEM G4DATASETSDIR ROOTSYS CMAKE_PREFIX_PATH LD_LIBRARY_PATH
```

Optional local shell helpers:

If you switch often, you may prefer small shell functions in your own shell startup file. These are not provided by doseLab itself, but they can make session switching faster:

```bash
use_doselab_mamba() {
  micromamba activate geant4-doseLab
}

use_doselab_geant4() {
  micromamba deactivate || true
  source "$HOME/geant4/install/bin/geant4.sh"
}
```

This avoids mixed include/library paths and reduces hard-to-debug CMake/runtime conflicts.

### A) Run with micromamba (recommended)

This path mirrors CI and gives the most reproducible dependency stack.

#### Production build and reference checks

After following the [README setup](README.md#get-started), run:

```bash
./scripts/run-micromamba.sh setup
DOSELAB_ENV_CMD=micromamba ./scripts/build-production.sh
DOSELAB_ENV_CMD=micromamba ./scripts/run-production-reference.sh
./scripts/run-isolated.sh micromamba geant4-doseLab ./scripts/check-baseline.py --build-dir build-production
```

#### Optional: initialize/refresh baseline intentionally

Use only after intentional physics/model changes and validation:

```bash
./scripts/run-isolated.sh micromamba geant4-doseLab ./scripts/check-baseline.py --build-dir build-production --write-baseline
```

#### How to run after setup

Macro families (quick reference):

- `cavity-*`: chamber geometry presets only (Farmer/Roos, walled and non-walled).
- `depth-*`: chamber placement depth + aligned output depth metadata.
- `field-*`: field shape/size/position + field metadata.
- `source-*`: source particle/energy spectrum + source metadata.
  Canonical names are `source-co60.mac`, `source-6mv.mac`, and `source-10mv.mac`.
- `run-ref-*`: composed batch reference runs.
- `vis-ref-*`: composed visual reference runs.
- `run-fano-*`: composed Fano-like chamber checks (use `-p` to sweep EM model).

Run a quick single macro test:

```bash
./scripts/run-isolated.sh micromamba geant4-doseLab ./build-production/doseLab -b ./build-production/run-simple.mac
```

Use `-p option4|livermore|penelope` to select the EM sub-model. For example:

```bash
./scripts/run-isolated.sh micromamba geant4-doseLab ./build-production/doseLab -p livermore -b ./build-production/run-simple.mac
```

Use `-r on|off` to enable or disable radioactive decay physics. For example:

```bash
./scripts/run-isolated.sh micromamba geant4-doseLab ./build-production/doseLab -r on -b ./build-production/run-simple.mac
```

## Harmonized macro lifecycle and ownership

The three labs share a common lifecycle, even though their startup macros differ in style.

1. Physical geometry setup comes first. Raw detector dimensions, material choices, wall thickness, cuts, axis, and other model parameters belong to the detector construction/messenger layer. These are the real geometry state and should be set before `/run/initialize`.
2. Scenario and placement setup comes next. Depth, position, and scenario presets are orchestration-level choices: they define the detector in context and synchronize the visible experiment setup, output metadata, and expected run configuration.
3. Source setup follows. Source preset macros should define particle type, spectrum, and emission geometry, without doing initialization or beamOn themselves.
4. Field setup follows. Field macros define beam shape, SSD, direction, and beam metadata.
5. Initialize the configured detector with `/run/initialize`. Source and field presets may be applied afterward, as in the example run macros.
6. Configure any visualization and source/field settings before `/run/beamOn`.

This preserves the modular doseLab workflow while matching the simpler macro ergonomics in the newer labs. The key rule is: raw geometry remains detector-owned, scenario/output metadata remains orchestration-owned, and source/field/scoring/vis remain native Geant4 subsystems.

## Output metadata and file naming

doseLab exposes output metadata commands under `/doseLab/output/`.

Set metadata in a macro before `/run/beamOn`:

```tcl
/doseLab/output/tag run-ref-10x10-d5cm-6mv-farmer
/doseLab/output/source 6mv
/doseLab/output/field 10x10-ssd100
/doseLab/output/chamber farmer
/doseLab/output/depth 5 cm
```

Allowed `tag` characters are letters, digits, `-`, and `_`. See [ANALYSIS.md](ANALYSIS.md) for output locations and data schemas.

The `/doseLab/output/field` and `/doseLab/output/chamber` commands populate the `Geometry` and `Region` runinfo columns. Canonical walled preset tokens are `farmer-walled` and `roos-walled`; underscore aliases are accepted.

When radioactive decay is enabled (`-r on`), doseLab applies a long-decay-time threshold (`/process/had/rdm/thresholdForVeryLongDecayTime 1e+60 year`) at run start so long-lived ions can decay within simulated events.

## Cross-lab macro contract

The three labs follow one shared macro structure contract so geometry differences do not fragment workflow conventions.

CLI contract (all labs):

- `-b <macro>` batch mode
- `-v <macro>` visual mode
- `-t <N>` threads (MT builds)
- `-p option4|livermore|penelope` EM model selection
- `-r on|off` radioactive decay physics toggle

Namespace contract:

- geometry commands stay under a lab prefix; for doseLab the canonical namespace is `/doseLab/geometry/*`
- legacy `/doseLab/cavity/*` aliases remain accepted for compatibility
- output metadata commands stay under `/.../output/*`
- scenario/preset commands stay under `/.../scenario/*`

Macro naming conventions:

- **`run-*.mac`** (batch entry points): Direct simulation runs executable via `./scripts/run-micromamba.sh run -b run-*.mac`. These macros set output metadata, call scenario/orchestrator macros to configure the detector/setup, then call `/run/initialize`, load source/field presets, and execute `/run/beamOn`. They are designed for reproducible standalone execution. Examples: `run-simple.mac`, `run-full.mac`, `run-ref-10x10-d5cm-6mv-farmer.mac`.

- **Visualization macros**: Use an entry point such as `vis-ref-10x10-d5cm-6mv-farmer.mac` for an interactive run. `vis.mac` configures an already-open viewer and is composed by the entry point.

- **Scenario/orchestrator macros** (e.g., `cavity-farmer.mac`, `fano-base.mac`, `depth-ref-5cm-center.mac`): These set detector configuration, geometry presets, or shared orchestration logic. They are not meant to be called directly by users, but rather composed into `run-*.mac` or `vis-*.mac` entry points that set metadata and control the full simulation lifecycle. These macros set up prerequisites but do not call `/run/initialize` or `/run/beamOn` themselves.

- **`source-*.mac`** (source presets): Particle identity, energy, and spectrum definitions. These macros never call `/run/initialize` or `/run/beamOn`; they are composed into run macros. Examples: `source-co60.mac`, `source-6mv.mac`, `source-10mv.mac`, `source-cs137.mac`.

Source composition contract:

- run macros compose source via `/control/execute source-<preset>.mac`
- source preset macros set source identity and spectrum only
- source preset macros must not call `/run/initialize` or `/run/beamOn`
- optional compatibility alias macro is `source.mac`

Shared source preset catalog (required naming):

- `source-co60.mac`
- `source-6mv.mac`
- `source-10mv.mac`
- `source.mac` (alias macro pointing to the default preset for quick runs)

Decay-enabled example preset:

- `source-cs137.mac` (run with `-r on`; Cs-137 decays via Ba-137m)

Small decay example run macro:

- `run-decay-cs137.mac`
- run with: `./scripts/run-micromamba.sh run -r on -b run-decay-cs137.mac`

Nested macro path robustness:

- add `/control/macroPath .:macros:../macros` before nested `/control/execute` in composed run macros
- this keeps behavior consistent for repo-root and build-directory invocation styles

Run a visual macro from the micromamba environment:

```bash
./scripts/run-isolated.sh micromamba geant4-doseLab ./build-production/doseLab -v ./build-production/vis-ref-10x10-d5cm-6mv-farmer.mac
```

If the environment is already activated in your shell, you can also run the binary directly, but this bypasses the isolation wrapper:

```bash
./build-production/doseLab -v ./build-production/vis-ref-10x10-d5cm-6mv-farmer.mac
```

Run the four production reference scenarios:

```bash
DOSELAB_ENV_CMD=micromamba ./scripts/run-production-reference.sh
```

Run Fano matrix in full-statistics mode (default, 20M primaries per case):

```bash
DOSELAB_ENV_CMD=micromamba ./scripts/run-fano-matrix.sh
```

Run Fano matrix in fast mode (2M primaries per case):

```bash
DOSELAB_ENV_CMD=micromamba DOSELAB_FANO_MODE=fast ./scripts/run-fano-matrix.sh
```

Override primaries explicitly (takes precedence over mode):

```bash
DOSELAB_ENV_CMD=micromamba DOSELAB_FANO_PRIMARIES=5000000 ./scripts/run-fano-matrix.sh
```

Summarize and gate Fano results (strict):

```bash
./scripts/run-isolated.sh micromamba geant4-doseLab ./scripts/summarize-fano-matrix.py --strict
```

CI-style gate (fails only if precision passes and physics agreement fails):

```bash
./scripts/run-isolated.sh micromamba geant4-doseLab ./scripts/summarize-fano-matrix.py --strict --ci-physics-gate
```

Archive the current Fano summary to a dated baseline folder:

```bash
./scripts/archive-fano-baseline.sh
```

Run full baseline workflow in one command (matrix run, summarize, archive):

```bash
DOSELAB_ENV_CMD=micromamba ./scripts/run-fano-baseline.sh
```

Run the same workflow in fast mode:

```bash
DOSELAB_ENV_CMD=micromamba DOSELAB_FANO_MODE=fast ./scripts/run-fano-baseline.sh
```

Include ROOT files in the archive snapshot:

```bash
DOSELAB_FANO_INCLUDE_ROOT=1 ./scripts/archive-fano-baseline.sh
```

Run calibration matrix (Dw/Dc and kQ workflow) in fast mode (default):

```bash
DOSELAB_ENV_CMD=micromamba ./scripts/run-calibration-matrix.sh
```

Run calibration matrix in full-statistics mode:

```bash
DOSELAB_ENV_CMD=micromamba DOSELAB_CALIB_MODE=full ./scripts/run-calibration-matrix.sh
```

Summarize calibration matrix results (strict):

```bash
./scripts/run-isolated.sh micromamba geant4-doseLab ./scripts/summarize-calibration-matrix.py --strict
```

Archive the current calibration summary to a dated baseline folder:

```bash
./scripts/archive-calibration-baseline.sh
```

Run full calibration baseline workflow in one command (matrix run, summarize, archive):

```bash
DOSELAB_ENV_CMD=micromamba ./scripts/run-calibration-baseline.sh
```

Include calibration ROOT files in the archive snapshot:

```bash
DOSELAB_CALIB_INCLUDE_ROOT=1 ./scripts/archive-calibration-baseline.sh
```

Check results against baseline:

```bash
./scripts/run-isolated.sh micromamba geant4-doseLab ./scripts/check-baseline.py --build-dir build-production
```

For a quick ROOT-file inspection using the production environment, see [ANALYSIS.md](ANALYSIS.md). The production build does not build the optional C++ ROOT summary helper.

#### Optional fresh-user simulation

If you want to simulate a "new user" shell with no inherited Geant4/ROOT setup:

```bash
env -i HOME="$HOME" USER="$USER" TERM="${TERM:-xterm-256color}" LANG="${LANG:-C.UTF-8}" PATH="$HOME/.local/bin:$HOME/micromamba/bin:/usr/local/bin:/usr/bin:/bin:/usr/sbin:/sbin" bash --noprofile --norc
env | grep -Ei '(^|_)(g4|geant4|rootsys|root_|cmake_prefix_path|ld_library_path)=' || true
command -v micromamba
micromamba --version
```

Then clone and run from that shell.

### B) Run with your own local Geant4 environment

Use this path if Geant4 (and optionally ROOT) are already installed and configured on your system.

#### 1) Prerequisites

- CMake >= 3.16
- C++17 compiler
- Geant4 with UI and visualization components
- Optional ROOT for `doseLabRootSummary`

#### 2) Configure and build

```bash
git clone git@github.com:DSA-NO/doseLab.git
cd doseLab

cmake -S . -B build-host
cmake --build build-host -j
```

#### 3) Run examples

```bash
cd build-host
./doseLab -b run-simple.mac
./doseLab -b run-ref-10x10-d5cm-6mv-farmer.mac
```

#### 4) Optional ROOT helper build control

```bash
cmake -S . -B build-host -DDOSELAB_BUILD_ROOT_SUMMARY=ON -DDOSELAB_REQUIRE_ROOT_SUMMARY=ON
cmake --build build-host -j
```

## CI

The default GitHub Actions workflow on push/pull-request is intentionally fast and development-focused:

- `.github/workflows/ci.yml`
  - configure + build in `geant4-doseLab`
  - CTest and Uproot output verification
  - smoke test (`run-simple.mac`)
  - decay-enabled smoke test (`run-decay-cs137.mac` with `-r on`)

Extended reproducibility/physics checks are split into a separate workflow:

- `.github/workflows/extended-validation.yml`
  - triggers: `workflow_dispatch` and weekly schedule
  - production reference runs + baseline metrics check
  - Fano matrix summary/gate

## ROOT Summary Helper

When ROOT is available, CMake builds an additional executable:

- `doseLabRootSummary`

This helper reads and summarizes doseLab ROOT outputs.

The default environment does not include full ROOT, and the production build disables this helper. For a managed build that needs it, add ROOT to the environment specification, regenerate its lockfile, and configure the helper explicitly. When a conda environment is active, CMake only accepts `root-config` inside that environment, including an explicit `DOSELAB_ROOT_CONFIG`. Without an active conda environment, a host build can use `DOSELAB_ROOT_CONFIG`, `ROOTSYS` or `PATH`. Other environments are never scanned automatically. If an older build cache contains an outside `DOSELAB_ROOT_CONFIG`, clear it with `cmake -U DOSELAB_ROOT_CONFIG` when reconfiguring.

## Useful CMake Options

- `-DDOSELAB_BUILD_ROOT_SUMMARY=ON|OFF`
- `-DDOSELAB_REQUIRE_ROOT_SUMMARY=ON|OFF`
- `-DDOSELAB_ROOT_CONFIG=/absolute/path/to/root-config`

## Install

```bash
cmake -S . -B build-host
cmake --build build-host -j
cmake --install build-host --prefix /desired/prefix
```

Installed content:

- `doseLab` in `${CMAKE_INSTALL_BINDIR}`
- `doseLabRootSummary` in `${CMAKE_INSTALL_BINDIR}` (if enabled/found)
- `macros/` in `${CMAKE_INSTALL_DATADIR}/doseLab`

## Troubleshooting

If CMake reports ROOT missing:

```bash
root-config --version
cmake -S . -B build-host -DDOSELAB_ROOT_CONFIG=$(command -v root-config)
```

If baseline checks fail unexpectedly:

- verify you are using the intended environment (`geant4-doseLab`)
- re-run the reference scenarios before checking baseline
- compare current report `analysis/production/latest/metrics.json` to baseline

If `DOSELAB_ENV_CMD=micromamba ./scripts/build-production.sh` fails with `command not found`:

- your interactive shell may expose `micromamba` via shell init/function, while scripts require an executable path
- use an absolute executable path instead:

```bash
DOSELAB_ENV_CMD="$HOME/.local/bin/micromamba" ./scripts/build-production.sh
```
