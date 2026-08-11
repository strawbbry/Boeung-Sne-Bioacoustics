# Bioacoustic Models for Boeung Sne Site Data
K. Lisa Yang Center for Conservation Bioacoustics in collaboration with WCS Cambodia.

## Setup

```bash
pip install -r requirements.txt
```

## Directory structure

```
.
├── metadata.csv
├── aru/
│   ├── <device>_S<n>_..._YYYYMMDD_HHMMSS....wav
│   └── ...
└── species_lists/
    ├── full_species_list.txt
    ├── main_species_list.txt
    └── <one .txt per species job>
```

- **`metadata.csv`**: columns `Device Code`, `Date` (day-first, e.g. `05/03/2024`), `Latitude`, `Longitude`, `Time`.
- **`aru/` filenames**: must contain a date/time stamp (`_YYYYMMDD_HHMMSS`) and a device ID (`<digits>_S<digits>`, e.g. `12_S3`) matching a `Device Code` in `metadata.csv`.
- **species list files**: one line per species, `scientific_name_Common_Name`.
- `full_species_list.txt` and `main_species_list.txt` are fixed names the code looks for. Everything else in `species_lists/` is up to you.

## `analyse_file(confidence)`

**Run:**
```python
analyse_file(confidence=0.5)
```

**What it does:**
- Scans every file in `aru/`, once, at the confidence you give it.
- Runs each file through 3 analysers: `default`, `main_species`, `full_species`.
- Picks the best detection per species/timestamp (priority: `main_species` > `full_species` > `default`).
- Extracts one audio clip + one spectrogram per detection.
- Writes one summary CSV for the whole run.

**Use this when:** you want a single broad pass over all recordings for large general species lists.

## `analyse_species(species_name, species_list)`

**Run:**
```python
analyse_species("greater_adjutant", "species_lists/greater_adjutant_list.txt")
```

**What it does:**
- Scans every unprocessed file in `aru/` against one species list.
- Sweeps 99 confidence thresholds (0.99 to 0.01) per file, bucketing each detection at the highest threshold it clears.
- Extracts a clip + spectrogram for every threshold bucket with a detection. 
- One confident call can end up saved into many `0.XX_<species_name>/` folders.
- Skips files already present as a folder under `extractions/<species_name>/`.

**Use this when:** you want a confidence-calibration dataset for specific target species. 

## Output

Everything is output under `extractions/`.