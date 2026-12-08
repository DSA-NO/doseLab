# Data Analysis Guide

After running a simulation with doseLab, the output is a ROOT file with run metadata and event-level scores. This guide shows how to inspect and analyze the results.

## Output Location and Naming

Each run creates output in a timestamped directory. For example:

```
output/2026-01-01T120000Z/doseLab-run-ref-10x10-d5cm-6mv-farmer.root
```

The full path is printed at run end as `Output path:`. The filename is composed as:
- `doseLab-` (prefix)
- `<tag>` (set via `/doseLab/output/tag` in the macro)
- `.root` (extension)

Output is organized by UTC timestamp to prevent overwrites even when running concurrently or repeatedly.
Set `LAB_OUTPUT_DIR` to change the parent directory; a relative path is resolved from the application's startup directory. If the build's source directory no longer exists, the default is `output/` in the startup directory. Generated results are Git-ignored and are not automatically deleted. Production, Fano and calibration scripts also update their collected copies.

## Quick Data Inspection with Python and Uproot

For data access, use Python and Uproot (included in the lab environment).

### Inspect Available Trees and Metadata

```bash
./scripts/run-isolated.sh micromamba geant4-doseLab python - /path/to/output.root <<'PY'
import sys
import uproot

with uproot.open(sys.argv[1]) as root_file:
    print("Available trees:", root_file.keys(cycle=False))
    print("Runinfo metadata:", root_file["runinfo"].keys())
    info = root_file["runinfo"].arrays(["Tag", "Source", "Geometry", "EMModel", "Events"], library="np")
    print("Tag:", info["Tag"][0])
    print("Source:", info["Source"][0])
    print("Events:", info["Events"][0])
PY
```

### Read Per-Event Scores

The main scoring tree (name varies by configuration, often `cavity` or similar) contains one row per event:

```bash
./scripts/run-isolated.sh micromamba geant4-doseLab python - /path/to/output.root <<'PY'
import sys
import uproot

with uproot.open(sys.argv[1]) as root_file:
    scores = root_file["cavity"]  # or other tree name
    print("Events:", scores.num_entries)
    # Read first 10 doses (Geant4 internal units: 1e-12 Gy)
    doses = scores["Dose"].array(entry_stop=10, library="np")
    print("First 10 doses (Geant4 units):", doses)
    # Convert to Gy
    doses_gy = doses * 1e-12
    print("First 10 doses (Gy):", doses_gy)
PY
```

## Unit Conversions

Geant4 uses internal SI units:
- Energy: MeV
- Length: mm
- Time: ns
- Dose (gray): mm²/ns² = 1e-12 Gy

**Common conversions:**

```python
GRAY_IN_GEANT4_UNITS = 1e-12

# Dose
dose_gy = dose_geant4 * GRAY_IN_GEANT4_UNITS

# Energy
energy_mev = energy_geant4

# Track length
length_mm = track_length_geant4
```

## Understanding the Schema

### runinfo (Run Metadata)

Standard metadata for all runs, one row per worker (or one row in sequential mode):

| Field | Type | Description |
|-------|------|-------------|
| `Tag` | string | User-provided scenario tag (from `/doseLab/output/tag`) |
| `Source` | string | Particle source identifier |
| `Geometry` | string | Geometry label |
| `Region` | string | Scoring region |
| `DepthCm` | double | Depth metadata in cm |
| `EMModel` | string | EM physics model used (`option4`, `livermore`, `penelope`) |
| `RadioactiveDecay` | string | Decay physics status (`on` or `off`) |
| `Events` | int | Number of events processed by this worker |
| `ThreadId` | int | Geant4 scoring thread ID |
| `Geant4Version` | string | Geant4 version string |
| `RandomEngine` | string | Random number engine name |
| `RandomState` | string | Serialized RNG state at run start |

### score_statistics (Worker Statistics)

Statistical summary of cavity scores, one row per worker:

| Field | Type | Description |
|-------|------|-------------|
| `ThreadId` | int | Worker thread ID |
| `Region` | int | Scoring region |
| `Quantity` | string | Score type (`Dose`, `Edep`, or `TrackL`) |
| `Events` | int | Number of events |
| `Mean` | double | Mean score |
| `M2` | double | Sum of squared deviations (for std dev calculation) |
| `StdDev` | double | Sample standard deviation |
| `StdErr` | double | Standard error of the mean |

## Multi-Threaded Run Statistics

For multi-threaded runs, each worker writes its own row. To combine statistics manually:

```python
import math

# From each worker: (count, mean, m2)
workers = [(100, 5.0e-12, 2.5e-24), (100, 4.8e-12, 2.3e-24)]

count = sum(n for n, _, _ in workers)
mean = sum(n*m for n, m, _ in workers) / count
m2 = sum(m2 for _, _, m2 in workers)

# Add cross-worker variance
for n, m, _ in workers:
    delta = m - mean
    m2 += n * delta * delta

variance = m2 / (count - 1)
stddev = math.sqrt(variance)
stderr = stddev / math.sqrt(count)

print(f"Combined: {count} events, mean={mean:.3e} ± {stderr:.3e} Gy")
```

## Example: Dose Distribution Analysis

Extract and analyze dose data from a run:

```bash
./scripts/run-isolated.sh micromamba geant4-doseLab python - /path/to/output.root <<'PY'
import sys
import numpy as np
import uproot

with uproot.open(sys.argv[1]) as root_file:
    # Get run info
    info = root_file["runinfo"].arrays(["Events"], library="np")
    total_events = info["Events"].sum()
    
    # Get dose data
    scores = root_file["cavity"]
    doses = scores["Dose"].array(library="np")
    doses_gy = doses * 1e-12
    
    print(f"Total events: {total_events}")
    print(f"Mean dose: {np.mean(doses_gy):.3e} Gy")
    print(f"Std dev: {np.std(doses_gy):.3e} Gy")
    print(f"Min dose: {np.min(doses_gy):.3e} Gy")
    print(f"Max dose: {np.max(doses_gy):.3e} Gy")
PY
```

## Troubleshooting

**"No such tree" error:** The file may not have been fully written. Check the console output for `Output path:` and ensure the run completed successfully.

**Large file memory issues:** Use `entry_start` and `entry_stop` in Uproot to read in chunks:

```python
# Read 1000 events at a time
for start in range(0, num_entries, 1000):
    stop = min(start + 1000, num_entries)
    doses = scores["Dose"].array(entry_start=start, entry_stop=stop, library="np")
    # process batch
```


## Statistical interpretation

Each `score_statistics` row describes one quantity (`Dose`, `Edep`, or charged `TrackL`) per worker, or the whole run in sequential mode. `Region` is -1 for the cavity; columns are `ThreadId`, `Region`, `Quantity`, `Events`, `Mean`, `M2`, `StdDev`, and `StdErr`. Every event is included, including zero scores. `M2` is the sum of squared deviations from the mean; `StdDev = sqrt(M2/(Events-1))` is the sample standard deviation and `StdErr = StdDev/sqrt(Events)` estimates the uncertainty of the per-event mean for independent events. For fewer than two events, `StdDev` and `StdErr` are NaN. Scores use Geant4 internal units; `M2` uses their squares.

For MT output, do not average worker standard deviations or errors. For each quantity, combine worker counts, means, and M2 using `N = sum(n_i)`, `mean = sum(n_i*mean_i)/N`, and `M2 = sum(M2_i + n_i*(mean_i-mean)^2)`, ignoring empty workers. Then calculate the run-level standard deviation and standard error as above. The console also prints the combined statistics. These are statistical uncertainties only, not systematic uncertainties or validation of the physics model.

`RandomState` records Geant4's serialized engine state at the beginning of each sequential run or MT worker run; it does not change seed selection. It is not a per-event seed log, and worker states do not by themselves guarantee exact replay of a multithreaded run. Run configuration, Geant4/CLHEP versions, thread count, and event scheduling can also affect reproducibility.

## See Also

- [README.md](README.md) - Main documentation and getting started guide
