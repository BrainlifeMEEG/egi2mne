<h1 align="center">Convert EGI EEG Data to MNE Raw Format</h1>

<p align="center">
  Converts an EGI EEG recording to MNE-Python raw FIF format with mne.io.read_raw_egi, setting EOG/MISC channel types, bad channels and trigger events, with a QC report and PSD plot.
</p>

<p align="center">
  <a href="https://github.com/brainlife/abcd-spec"><img src="https://img.shields.io/badge/ABCD_Spec-v1.1-green.svg" alt="ABCD Spec v1.1"></a>
  <a href="https://doi.org/10.25663/brainlife.app.742"><img src="https://img.shields.io/badge/Brainlife-brainlife.app.742-blue.svg" alt="Run on brainlife.io"></a>
  <a href="license.txt"><img src="https://img.shields.io/badge/License-AGPL--3.0-lightgrey.svg" alt="License"></a>
</p>

## At a glance

<!-- brainlife-app:begin (generated from the App manifest; edit the manifest, not this block) -->

> **Converts an EGI EEG recording to MNE-Python raw FIF format with mne.io.read_raw_egi, setting EOG/MISC channel types, bad channels and trigger events, with a QC report and PSD plot.**

Reads the EGI simple-binary recording with `mne.io.read_raw_egi`, designates the listed `eog` and `misc` channels, combines the listed `include` stimulus channels into annotations or into a synthetic `STI 014` trigger channel (`events_as_annotations`), marks strictly flat channels and the channels listed in `bads` as bad, and writes `raw.fif` together with an HTML report, a power spectral density figure and a `product.json` summary of the channels, bad channels and positions. Use it as the import step for EGI (Geodesic) EEG data before MNE-based processing.

| | |
|---|---|
| **Inputs** | `neuro/eeg/egi` |
| **Outputs** | `neuro/meeg/mne/raw` · `generic/image/png` · `report/html` |
| **Container** | `brainlifemeeg/mne:1.12.1` |
| **Resources** | 8 CPUs · 4 GB memory · 0.17 h walltime |
| **Run it** | [doi.org/10.25663/brainlife.app.742](https://doi.org/10.25663/brainlife.app.742) |

#### Inputs

| Input | Datatype | Required | Description |
|---|---|---|---|
| `egi` | `neuro/eeg/egi` | yes | EGI (Geodesic) EEG recording in EGI simple binary `.raw` format. |

#### Outputs

| Output | Datatype | Description |
|---|---|---|
| `out_dir` | `neuro/meeg/mne/raw` | Converted data (`raw.fif`). |
| `out_figs` | `generic/image/png` | Power spectral density plot (`psd.png`). |
| `out_report` | `report/html` | HTML QC report (`report.html`) with a raw data summary and the list of channels. |

<details>
<summary><b>Parameters</b> (7)</summary>

| Parameter | Type | Default | Description |
|---|---|---|---|
| `eog` | string | empty | Comma-separated channel names to designate as EOG. Empty means none. |
| `ecg` | string | empty | Comma-separated channel names; read by `main.py` but not applied (no channel is designated as ECG). |
| `misc` | string | empty | Comma-separated channel names to designate as MISC. Empty means none. |
| `include` | string | empty | Comma-separated stimulus channel names to combine into trigger events (annotations or `STI 014`). Empty or `None` keeps the `mne.io.read_raw_egi` default (all event channels except `sync` and `TREV`). |
| `bads` | string | empty | Comma-separated channel names to mark as bad in addition to those already flagged in the file; names not present in the data are ignored. |
| `rm_flat` | boolean | `true` (key absent) | Mark strictly flat channels (zero standard deviation) as bad. A blank value is read as `None` and switches the flat-channel check off. |
| `events_as_annotations` | boolean | `true` (key absent) | If `true`, experiment events become `mne.Annotations`; if `false`, a synthetic trigger channel `STI 014` is created instead. Do not leave it blank: `None` is rejected by `mne.io.read_raw_egi` (TypeError). |

</details>

<!-- brainlife-app:end -->

## Running the App

### On brainlife.io

Open the App at [doi.org/10.25663/brainlife.app.742](https://doi.org/10.25663/brainlife.app.742), choose a `neuro/eeg/egi` dataset from your project as the `egi` input, set the parameters and press **Execute**. The converted data are saved to your project as `neuro/meeg/mne/raw` (`out_dir/raw.fif`); the HTML report is written to `out_report/report.html` and the PSD plot to `out_figs/psd.png`.

### Locally

You need [Singularity/Apptainer](https://apptainer.org/) (the App runs in `brainlifemeeg/mne:1.12.1`).

1. Clone this repository:

   ```bash
   git clone --recurse-submodules --branch v1.0 https://github.com/BrainlifeMEEG/egi2mne.git
   cd egi2mne
   ```

2. Create `config.json` with the path to your input and the parameters:

   ```json
   {
       "egi": "/path/to/sub-01_task-example_eeg.raw",
       "eog": "",
       "ecg": "",
       "bads": "",
       "include": "DIN1,DIN2",
       "misc": "",
       "rm_flat": true,
       "events_as_annotations": true
   }
   ```

3. Run `./main`.

## Configuration Parameters

The input file is read from the `egi` config key (see Inputs above); the remaining keys are:

| key | type | default | description |
|---|---|---|---|
| `eog` | string | empty | Comma-separated list of channel names to designate as EOG (passed to `mne.io.read_raw_egi`). Empty means none. |
| `ecg` | string | empty | Comma-separated list of channel names. It is parsed by `main.py` but not passed to `mne.io.read_raw_egi` or used anywhere else, so it currently has no effect. |
| `misc` | string | empty | Comma-separated list of channel names to designate as MISC (passed to `mne.io.read_raw_egi`). Empty means none. |
| `include` | string | empty | Comma-separated list of stimulus channel names to combine into trigger events: `mne.Annotations` or a synthetic `STI 014` channel, depending on `events_as_annotations`. If empty (or the string `None`), `include=None` is passed to `mne.io.read_raw_egi`, i.e. all event channels except `sync` and `TREV`. |
| `bads` | string | empty | Comma-separated list of channel names to additionally mark as bad. Names not present in the data are ignored; empty (or the string `None`) marks none. |
| `rm_flat` | boolean | `true` (key absent) | If `true`, channels whose standard deviation over the recording is exactly zero are marked as bad. A blank value is read as `None`, which switches the check off (the default applies only when the key is absent). |
| `events_as_annotations` | boolean | `true` (key absent) | If `true`, experiment events from the `include` channels are converted to `mne.Annotations`. If `false`, a synthetic trigger channel `STI 014` is created instead. A blank value is read as `None`, which `mne.io.read_raw_egi` rejects with a `TypeError`: leave the key out or set it explicitly. |

## Local Testing

```bash
git clone --recurse-submodules --branch v1.0 https://github.com/BrainlifeMEEG/egi2mne.git
cd egi2mne
# create config.json with the input file path and any parameters, e.g.:
# {"egi": "/path/to/sub-01_task-example_eeg.raw"}
./main
```

The repository also ships a pytest scenario suite (`python -m pytest tests/test_main.py -v`). It writes `config.json` in the working directory and deletes `config.json`, `out_dir` and `product.json` after each scenario.

## Technical Details

- Execution: Singularity container with the `brainlifemeeg/mne:1.12.1` Docker image
- Format conversion: EGI `.raw` to MNE `.fif` via `mne.io.read_raw_egi`
- Channel typing: EOG and MISC assignment during conversion; bad-channel marking from the channels already flagged in the file, the flat channels (if `rm_flat`) and the `bads` list
- Report generation: `mne.Report` object for quality control, plus a PSD figure (`raw.compute_psd`)
- `product.json`: channel summary, bad-channel summary, channel positions (when available) and the PSD figure

## Citing

If you use this App, please cite it, the software it builds on and brainlife.io:

- Convert EGI EEG Data to MNE Raw Format. brainlife.io App. [doi:10.25663/brainlife.app.742](https://doi.org/10.25663/brainlife.app.742)
- Gramfort A, et al. MEG and EEG data analysis with MNE-Python. Front Neurosci 7(267):1-13 (2013). [doi:10.3389/fnins.2013.00267](https://doi.org/10.3389/fnins.2013.00267)
- Hayashi S, Caron BA, Heinsfeld AS, et al. brainlife.io: a decentralized and open-source cloud platform to support neuroscience research. *Nature Methods* 21:809–813 (2024). [doi:10.1038/s41592-024-02237-2](https://doi.org/10.1038/s41592-024-02237-2)
- Avesani P, McPherson B, Hayashi S, et al. The open diffusion data derivatives, brain data upcycling via integrated publishing of derivatives and reproducible open cloud services. *Scientific Data* 6:69 (2019). [doi:10.1038/s41597-019-0073-y](https://doi.org/10.1038/s41597-019-0073-y)

## Authors

- Guiomar Niso (https://github.com/guiomar)
- Maximilien Chaumon (https://github.com/dnacombo)

## Funding

[![Wellcome-226486/Z/22/Z](https://img.shields.io/badge/Wellcome-226486%2FZ%2F22%2FZ-purple.svg)](https://wellcome.org/)
[![NIH-NINDS-U24NS140384](https://img.shields.io/badge/NIH_NINDS-U24NS140384-green.svg)](https://reporter.nih.gov/project-details/11261037)
[![NIH-NINDS-UM1NS132207](https://img.shields.io/badge/NIH_NINDS-UM1NS132207-green.svg)](https://reporter.nih.gov/project-details/11411328)
[![NIH-NIBIB-R01EB029272](https://img.shields.io/badge/NIH_NIBIB-R01EB029272-green.svg)](https://reporter.nih.gov/project-details/10262925)
[![NIH-NIBIB-R01EB030896](https://img.shields.io/badge/NIH_NIBIB-R01EB030896-green.svg)](https://reporter.nih.gov/project-details/10428625)
[![NIH-NIMH-R01MH126699](https://img.shields.io/badge/NIH_NIMH-R01MH126699-green.svg)](https://reporter.nih.gov/project-details/10460628)
[![NIH-NIDCD-R01DC020088](https://img.shields.io/badge/NIH_NIDCD-R01DC020088-green.svg)](https://reporter.nih.gov/project-details/11140284)
[![NSF-BCS-1734853](https://img.shields.io/badge/NSF_BCS-1734853-blue.svg)](https://www.nsf.gov/awardsearch/showAward?AWD_ID=1734853)
[![NSF-BCS-2203524](https://img.shields.io/badge/NSF_BCS-2203524-blue.svg)](https://www.nsf.gov/awardsearch/showAward?AWD_ID=2203524)
[![NSF-IIS-1636893](https://img.shields.io/badge/NSF_IIS-1636893-blue.svg)](https://www.nsf.gov/awardsearch/showAward?AWD_ID=1636893)
[![NSF-OAC-2148729](https://img.shields.io/badge/NSF_OAC-2148729-blue.svg)](https://www.nsf.gov/awardsearch/showAward?AWD_ID=2148729)
[![NSF-IIS-1912270](https://img.shields.io/badge/NSF_IIS-1912270-blue.svg)](https://www.nsf.gov/awardsearch/showAward?AWD_ID=1912270)
[![NSF-IIS-2148700](https://img.shields.io/badge/NSF_IIS-2148700-blue.svg)](https://www.nsf.gov/awardsearch/showAward?AWD_ID=2148700)
[![NSF-OAC-1916518](https://img.shields.io/badge/NSF_OAC-1916518-blue.svg)](https://www.nsf.gov/awardsearch/showAward?AWD_ID=1916518)
[![ANR-20-NEUC-0004](https://img.shields.io/badge/ANR-20--NEUC--0004-orange.svg)](https://anr.fr/Project-ANR-20-NEUC-0004/)

<sub>brainlife.io, which runs this App, is publicly funded by Wellcome, the U.S. National Institutes of Health and the U.S. National Science Foundation; acknowledging that support helps keep it running. These Apps were also supported by the French Agence Nationale de la Recherche (ANR-20-NEUC-0004).</sub>

## License

Copyright (c) 2026 MEEG Brainlife team. Licensed under AGPL-3.0, see [license.txt](license.txt).
