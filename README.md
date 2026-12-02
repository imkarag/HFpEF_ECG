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
docker load -i hfpef-preprocessing-inference.tar
```

### 2. Run the pipeline
```bash
docker run hfpef-preprocessing-inference
```

### 3. View results

Results will be saved inside the container at `/03_output/`

To save results to your computer:
```bash
docker run -v %cd%/python:/02_code/python -v %cd%/output:/03_output hfpef-preprocessing-inference
```
Results will appear in the `output/` folder (.json file).

## Configuration

The pipeline uses two configuration files:
- `config_hf.yaml` - Settings for heart failure patients preprocessing
- `config_normals.yaml` - Settings for normal subjects preprocessing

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
├── heart_failure_patients/  (MUSIC database)
└── normal_patients/         (PTBDB database)
```

## Output

The pipeline produces:
- Preprocessed features (.csv)
- Classification results for every patient (probability for each class)
- Classification results for all patients (accuracy per class, overall accuracy, roc auc, precision, recall, f1-score)

Output location: `/03_output/`

## Project Structure
```
preprocessing-inference/
├── python/
│   ├── setup.py
│   └── signal_tools/
│       ├── preprocessing_code.py
│       ├── inference_code.py
│       ├── ecg_denoising.py
│       ├── r_detection.py
│       ├── outlier_detection.py
│       ├── best_window_selection.py
│       ├── standardize.py
│       ├── wavelet_visualize.py
│       ├── wavelet_extraction.py
│       └── __init__.py
├── configs/
│   ├── config_hf.yaml
│   └── config_normals.yaml
├── models/
│   ├── normalvsHFpEF_model.joblib
│   ├── normalvsHFrEF_model.joblib
│   └── HFrEFvsHFpEF_model.joblib
├── Dockerfile
└── requirements.txt
```

## Dependencies

Main Python packages:
- pyyaml
- antropy==0.1.9
- joblib==1.5.3
- kneed==0.8.5
- matplotlib==3.10.0
- numpy==2.0.2
- pandas==2.2.2
- PyWavelets==1.9.0
- scikit-learn==1.6.1
- scipy==1.13.1
- seaborn==0.13.2
- tqdm==4.67.1
- wfdb==4.1.2
- imbalanced-learn==0.14.1

## Model documentation

The model is described by an **AI Card**: what it does, the data and cohort it was built on, how
it was evaluated, its limitations, and — for a system used on people — its risk profile. The card
is generated from the model description file and lives in this repo, so it is versioned with the
model and archived with each release.

- **AI Card:** [`ai-model/model-description.html`](ai-model/model-description.html)
- **AIMe registry:** <add the registry link once the record is submitted.>

## Maintainer

Ioannis Marios Karagiannis, ikaragij@auth.gr
Ioanna Chouvarda, ioannach@auth.gr

## How to cite

Once this repo is archived to Zenodo, add the DOI here (citation metadata lives in `.zenodo.json`).

<!-- Optional: if the model is also listed on the AI4EOSC Marketplace
     (see ai-model/AI4EOSC.md), add that link here too. -->
- **Run it:** <AI4EOSC Marketplace link — delete this line if not listed>
