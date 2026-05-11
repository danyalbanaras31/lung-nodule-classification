# Multimodal Lung Nodule Classification

A multimodal deep learning system for lung nodule malignancy classification combining CT image analysis with structured radiologist feature ratings from the LIDC-IDRI dataset.

## Overview

Three models are developed and compared:
- **Image Model** — ResNet-50 with transfer learning trained on CT patches
- **Tabular Model** — Five classifiers evaluated (MLP, Random Forest, Gradient Boosting, XGBoost, Logistic Regression) on PSO-selected radiologist features. XGBoost selected as best performer.
- **Fusion Model** — Late fusion neural network (FusionNet) combining image and tabular features through separate branches before final classification
- **Web App** — Gradio prototype interface included in the final notebook cell



## Dataset

This project uses the LIDC-IDRI dataset available on Kaggle: [washingtongold/lidcidri30](https://www.kaggle.com/datasets/washingtongold/lidcidri30)

- 598 patients, 2,358 nodules
- Contains DICOM CT scans and XML radiologist annotations
- Nodules rated 1-2 labelled benign, 4-5 labelled malignant, rating 3 excluded

## How to Run

1. Open `lung_nodule_project.ipynb` in Google Colab
2. Set runtime to **T4 GPU**: Runtime → Change runtime type → T4 GPU
3. Mount Google Drive when prompted
4. In Chunk 3, replace the Kaggle credentials with your own:
   - Create a free account at kaggle.com
   - Go to Settings → API → Create New Token
   - Add your username and token to the cell
5. Run all cells in order

Everything is cached to Google Drive automatically. On subsequent runs completed steps are skipped — you never need to re-download or retrain.

## Runtime Estimates (first run only)

| Step | Estimated Time |
|------|---------------|
| Dataset download | 10-15 minutes |
| Dataset unzipping | 30-60 minutes |
| Nodule extraction | 1-2 hours |
| PSO feature selection | 10-15 minutes |
| ResNet-50 training | 30-60 minutes |
| Tabular model training | 5 minutes |
| Fusion model training | 5 minutes |

After the first run everything loads from cache in seconds.

## Storage Requirements

- Google Drive storage of at least 100GB recommended
- Raw DICOM dataset: ~38GB
- Processed cache and model weights: ~500MB

## Web Application

The Gradio web application is included as the final cell in the notebook. After all models are trained, run the last cell to launch the interface. A public share link will be generated automatically.

Users can:
- Upload a CT patch image
- Enter radiologist feature ratings using sliders
- Get predictions from all three models with confidence scores

## PSO Selected Features

PSO selected 5 out of 9 available radiologist features:

| Feature | Scale | Clinical Significance |
|---------|-------|-----------------------|
| Subtlety | 1-5 | How difficult the nodule is to detect |
| Calcification | 1-6 | Presence of calcium deposits |
| Sphericity | 1-5 | How round the nodule appears |
| Spiculation | 1-5 | Spike-like projections from nodule margin |
| Diameter | mm | Size of the nodule |

## Project Structure
lung-nodule-classification/
├── lung_nodule_project.ipynb   # full code including web app
├── README.md
└── results/
└── results_overview.png

## Requirements

All dependencies are installed automatically in the notebook. Main libraries:

- PyTorch + TorchVision
- scikit-learn
- XGBoost
- pydicom
- OpenCV
- Gradio
- Matplotlib + Seaborn
- NumPy + Pandas

## Disclaimer

This is a research prototype and is not approved for clinical use. Results must not be used for medical diagnosis.