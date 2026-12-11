# AI Epilepsy Detection Through Interictal EEG

A machine learning pipeline that tells epileptic EEG apart from healthy EEG using only **interictal** (seizure-free) recordings: stretches of signal where no seizure is happening and the EEG often looks normal to the eye.

## Motivation

Epilepsy is usually confirmed by catching abnormal activity on an EEG, but seizures are unpredictable and rarely happen during a routine recording. Most of the time, a clinician is looking at interictal EEG, where the signs of epilepsy can be subtle or absent. This project asks whether a machine learning model can pick up on those subtle differences and classify a recording as epileptic or healthy without needing a seizure to be captured.

## Pipeline Overview

1. **Preprocessing:** raw EEG is filtered to remove slow drift, then split into short fixed-length segments.
2. **Frequency band decomposition:** each segment is filtered into the standard EEG frequency bands, alongside the full-band signal.
3. **Normalization:** segments are scaled so that the model learns from signal shape rather than raw amplitude.
4. **Feature extraction:** single-channel features are computed across several domains: signal complexity, temporal structure, spectral power, phase behaviour and time-frequency energy.
5. **Train/test split:** data is split by recording rather than by segment, so that segments from the same recording never appear in both training and testing.
6. **Feature selection:** statistical testing on the training data only keeps the features that actually separate the two classes.
7. **Classification:** several supervised classifiers (KNN, SVM, Logistic Regression and Random Forest) are compared with grouped, repeated cross-validation, and the best-performing setup is tested on held-out data.
8. **Explainability:** SHAP, LIME, permutation importance and feature ablation are used to show which features and bands drive the model's decisions.

## Dataset

The project uses the publicly available **Bonn University EEG dataset**, using the interictal recordings from patients with epilepsy and the recordings from healthy volunteers. Seizure (ictal) recordings are excluded from training.

> Andrzejak, R. G., Lehnertz, K., Mormann, F., Rieke, C., David, P., & Elger, C. E. (2001). Indications of nonlinear deterministic and finite-dimensional structures in time series of brain electrical activity: Dependence on recording region and brain state. *Physical Review E, 64*(6), 061907.

## Results

The final model reached **97.8% accuracy on held-out interictal EEG** that it never saw during training. Performance was also assessed using sensitivity, specificity and AUC.

## Limitations

- Applying this to hospital EEG would require adapting the pipeline to multi-channel recordings and validating it on larger, independent datasets.

## Publication

A research paper based on this work has been submitted and is currently under review. Full methodological details will be shared here once it is published.

## Status

✅ Completed (December 2026). Developed as a Final Year Project in Biomedical Engineering at Mehran University of Engineering and Technology (MUET), Jamshoro.

## Author

**Isra Solangi**, Biomedical Engineer (B.E)
📧 rahimisra2531@gmail.com
