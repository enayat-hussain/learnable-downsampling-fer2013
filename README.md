# Facial Expression Recognition on FER-2013 Using CNNs

This repository presents a research module project on facial expression recognition using convolutional neural networks (CNNs) on the FER-2013 dataset.

## Research Question

Does replacing `MaxPooling` with learnable strided convolutions improve feature retention and facial expression recognition performance?

To answer this, the project compares:

- a baseline CNN with `MaxPooling`
- an extended CNN using `Conv2D(strides=2)` for learned downsampling

## Abstract

This project studies the effect of downsampling strategy in CNN-based facial expression recognition. Two architectures were implemented and compared on FER-2013: a baseline model using standard max-pooling layers and a modified model that replaces pooling with learnable strided convolutions. The comparison focuses on both predictive performance and computational efficiency through accuracy, precision, recall, F1-score, per-class analysis, confusion matrices, and model cost metrics.

## Project Snapshot

- Primary artifact: `facial_expression_recognition_cnn.ipynb`
- Dataset: FER-2013
- Framework: TensorFlow / Keras
- Evaluation: accuracy, precision, recall, F1-score, per-class recall, confusion matrices, and efficiency metrics

## Key Contributions

- Implemented and compared two CNN downsampling strategies for facial expression recognition
- Built an end-to-end experimental workflow covering preprocessing, training, evaluation, and visualization
- Reported both predictive metrics and efficiency-oriented comparisons for model analysis

## Repository Contents

- `facial_expression_recognition_cnn.ipynb` - complete notebook for data loading, training, evaluation, and visualization
- `requirements.txt` - Python dependencies
- `experiment_results.csv` - summary comparison metrics
- `confusion_matrices.png` - confusion matrix comparison
- `overall_metrics.png` - overall metrics comparison
- `per_class_recall.png` - per-class recall comparison
- `efficiency_comparison.png` - model efficiency comparison

## Dataset

The FER-2013 dataset is not included in this repository because of file size and redistribution constraints.

Dataset source:

- [FER-2013 on Kaggle](https://www.kaggle.com/datasets/msambare/fer2013)

To run the notebook, download `fer2013.csv` and either:

- upload it directly in Google Colab when prompted, or
- place it in the expected local path before running the notebook

## How to Run

Install dependencies:

```bash
pip install -r requirements.txt
```

Then open the notebook:

```bash
jupyter notebook facial_expression_recognition_cnn.ipynb
```

## Result Artifacts

The repository includes exported figures that summarize the main outcomes of the experiment:

- `confusion_matrices.png`
- `overall_metrics.png`
- `per_class_recall.png`
- `efficiency_comparison.png`

## Poster

- `final_poster.pdf` - final presentation poster summarizing the research question, methodology, results, and conclusions

## Notes

- Large artifacts such as saved model weights, dataset archives, and `.npy` files are intentionally excluded from version control.
- This repository is curated as a research portfolio project focused on clarity and reproducibility.

## Author

Enayat Hussain  
Research Module Project  
BTU Cottbus-Senftenberg
