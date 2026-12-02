# <HFpEF ECG model>

> Created from the CVDLINK **model-template**. Fill in the placeholders below, then work
> through [PUBLISHING.md](PUBLISHING.md) to release this model to Zenodo → OpenAIRE → EOSC.
> Delete this note once everything is published (PUBLISHING.md stage 8).

## What it is

A VCG-based machine learning model for Heart Failure classification in subjects with Sinus rhythm.

This model performs multitask classification of normals vs HF subjects &ndash; HFpEF (EF ≥ 50%) and HFrEF (EF < 50%).

To develop this model, open access data were retrieved from Physionet: PTB Diagnostic ECG Database, MUSIC (Sudden Cardiac Death in Chronic Heart Failure)

The model is intendent as a potential screening tool to identify individuals who may benefit from further echocardiographic and biomarker-based evaluation, rather than a standalone diagnostic test.

## Status

`experimental`  <!-- one of: experimental | prototype | stable | archived -->

## Inputs / outputs

- **Input:** VCG signals in WFDB format (.dat/.hea) with sampling frequency of 500Hz or above (model was trained on 1000Hz recordings)
- **Output:** JSON object describing the probability of the patient belonging to each class

## Install / run
### 1. Load the Docker image
```bash
docker pull ghcr.io/imkarag/hfpef-preprocessing-inference:1.0
```

### 2. Run the pipeline 

Linux / macOS
```bash
docker run --rm -v "$(pwd)/your_data:/01_data" -v "$(pwd)/configs:/02_code/configs" -v "$(pwd)/output:/03_output" ghcr.io/yourusername/hfpef_ecg:1.0.0
```

Windows (Command Prompt)
```bash
docker run --rm -v "path\your_data:/01_data" -v "path\configs:/02_code/configs" -v "path\output:/03_output" ghcr.io/yourusername/hfpef_ecg:1.0.0
```

Windows (PowerShell)
```bash
docker run --rm -v "${PWD}\your_data:/01_data" -v "${PWD}\configs:/02_code/configs" -v "${PWD}\output:/03_output" ghcr.io/yourusername/hfpef_ecg:1.0.0
```
To test with the example data included in the image, leave out the `your_data` part.

### 3. View results

Results appear in the `output/` folder on your computer (see the Output section below).

## Configuration

The pipeline uses two configuration files:
- `config_hf.yaml` - Settings for heart failure patients preprocessing
- `config_normals.yaml` - Settings for normal subjects preprocessing

The configuration files are in the `configs/` folder of this repository. Edit
them to change the preprocessing settings, then run the command above with the
`configs` mount. Both files, `config_hf.yaml` and `config_normals.yaml`, must be
in the folder with these exact names. Do not change `input_dir`,
`output_denoised` or `output_dir`.

### Config parameters:

- `input_dir`: Path to input data directory
- `output_denoised` : Output directory for denoised signals
- `output_dir` : Output directory for preprocessed data and dataset

- `samp_freq`: Sampling frequency

- `lead_indices`:lead indices to read from wfdb file e.g. [0,1,2,...].If you want them all it can be None

- `leads`:Names of leads to process

- `trim_seconds`: Trim seconds from the beginning and end of the signal

- `adaptive_trim_flag`: Adaptive trimming flag

- `adaptive_sec_probe`: Adaptive trimming probe seconds

- `adaptive_trim_sec_max`: Maximum adaptive trimming seconds

- `wavelet_level`: Wavelet decomposition level

- `r_peaks_diff_threshold`: R peak difference threshold between leads

- `min_r_peaks`: Threshold for minimum beats for a lead

- `segmentation`: Segmentation flag

- `segmentation_sec`: Segmentation window length in seconds

- `segmentation_step`: Segmentation window moving step

- `lead_HRV_extraction`: Lead to extract HRV features

- `versbose`: Print diagnostic messages or not, default=False

## Input Data

### Required file formats:
- `.hea` files (WFDB header files)
- `.dat` files (WFDB signal files)

### Data structure:
```
/01_data/
├── heart_failure_patients/
├── normal_patients/
└── LVEF_info.csv
```
`heart_failure_patients/` and `normal_patients` must be both present; otherwise the docker will not run successfully.
`LVEF_info.csv` needs the columns `patient_id` and `label`, where `label` is the ejection fraction in percent (50 or above = HFpEF, below 50 = HFrEF).
- List **only the heart failure patients**. Patients in `normal_patients/` are labeled "normal" automatically and do not need an entry.
- Heart failure patients missing from this file are left out of the results.

## Output

The pipeline produces:
- Preprocessed features (.csv)
- Classification results for every patient (probability for each class)
- Classification results for all patients (accuracy per class, overall accuracy, roc auc, precision, recall, f1-score)

Output location: `/03_output/`

## Dependencies
All dependencies are included in the image.

## Model documentation

The model is described by an **AI Card**: what it does, the data and cohort it was built on, how
it was evaluated, its limitations, and — for a system used on people — its risk profile. The card
is generated from the model description file and lives in this repo, so it is versioned with the
model and archived with each release.

- **AI Card:** [`ai-model/model-description.html`](ai-model/model-description.html)
- **AIMe registry:** [`https://aime-registry.org/report/jCp3sv`](https://aime-registry.org/report/jCp3sv)

## Maintainer

Ioannis Marios Karagiannis, ikaragij@auth.gr
Ioanna Chouvarda, ioannach@auth.gr

## How to cite

Once this repo is archived to Zenodo, add the DOI here (citation metadata lives in `.zenodo.json`).

<!-- Optional: if the model is also listed on the AI4EOSC Marketplace
     (see ai-model/AI4EOSC.md), add that link here too. -->
- **Run it:** <AI4EOSC Marketplace link — delete this line if not listed>
