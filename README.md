# Facial Expression Classification for Human–AI Interaction

**Oleh Kravets · Technological University Dublin · December 2026**  
Final-year BSc (Hons) Computing with Machine Learning & AI — Deep Learning and ML Ops research project.

An experimental investigation of five-class facial expression classification using custom CNNs, hybrid CNN–LSTM models, transfer learning, controlled experiments and explainable AI.

**[Full research report — all original notebook outputs](https://oleg5055355.github.io/facial-expression-classification/full-research-report.html)**

[Download executed notebook (58.6 MB)](https://github.com/oleg5055355/facial-expression-classification/releases/download/research-v1.0/research-with-outputs.ipynb) · [Source notebook (code only)](notebooks/research-source.ipynb) · [Portfolio report](https://oleg5055355.github.io/facial-expression-classification/) · [Research galleries](https://oleg5055355.github.io/facial-expression-classification/gallery.html) · [Recorded metrics](results/metrics.csv)

The full research report is the browser-rendered version of the original executed notebook, including its charts, diagrams, image galleries, animation, tables and recorded outputs. Download the executed notebook to inspect it locally in Jupyter or PyCharm.

![Research summary](docs/assets/research-summary.png)

## Results

| Evaluation | Validation (150 images) | Held-out test (50 images) |
|---|---:|---:|
| Original optimised CNN | **93.33% (140/150)** | **92.00% (46/50)** |
| Independently retrained configuration | 84.67% (127/150) | 76.00% (38/50) |

The original checkpoint reproduced all 200 recorded class predictions. Fresh training did not reproduce the original accuracy; the two outcomes are deliberately reported separately. The test set is small and the findings do not establish external generalisation.

![Confusion matrices](docs/assets/confusion-matrices.png)

## Rotating 3D PCA — Learned feature space

![Rotating three-dimensional PCA of development features](docs/assets/05_pca_3d_rotation_fullwidth_slow.gif)

Three-dimensional PCA of learned features from 950 development photographs (training and validation only). The first three principal components explain 91.73% of variance. Feature coordinates remain fixed while the viewing angle rotates through 360° every 7.2 seconds. This visualisation is exploratory; the independent test set is excluded.

## Research design

- 1,000 manually selected photographs: happy, sad, angry, surprised and neutral (200 per class).
- Fixed stratified split: 800 training, 150 validation and 50 held-out test images.
- EXIF correction, face detection and cropping, eye alignment, adaptive contrast, resizing and normalisation; augmentation only on training data.
- 44 primary CNN experiments, 36 hybrid CNN–LSTM experiments, 120 controlled experiments, and 24 transfer-learning training stages (224 total in the recorded full retraining workflow).
- Factorial hyperparameter analysis, Pareto analysis, ablation, learning curves and group-aware cross-validation.
- Grad-CAM, occlusion sensitivity, convolutional feature visualisation, PCA and t-SNE.

![Preprocessing pipeline](docs/assets/preprocessing-pipeline.png)

## Selected CNN

128 × 128 × 3 grayscale representation; four convolutional blocks with 32/64/128/256 filters, 5 × 5 kernels, batch normalisation and spatial classification head. Adam (learning rate 0.001), batch size 16, dropout 0.30; 1,604,581 parameters. Selection based on validation accuracy.

## Scientific findings

Architecture accounted for 48.92% of observed validation accuracy variation in the 24-run factorial design; interactions accounted for 41.39%. These are descriptive decompositions of this design, not general causal estimates. Increasing training data improved performance. The investigated hybrid and pretrained architectures did not consistently outperform the custom CNN under the study conditions.

![Hyperparameter importance](docs/assets/hyperparameter-importance.png)

![Parallel coordinates](docs/assets/parallel-coordinates.png)

## Technical environment

Python 3.12.16 · TensorFlow 2.21.0 · Keras 3.15.1 · OpenCV 4.13.0 · NumPy · Pandas · scikit-learn · Matplotlib · Pillow. Experiments recorded on Ubuntu 26.04.1 LTS, AMD EPYC 7443 and NVIDIA RTX 5090 (32 GB), with mixed precision and deterministic operations enabled. See [environment notes](ENVIRONMENT.md).

## Repository scope and reproducibility

This portfolio edition contains the complete executed research notebook with its recorded outputs, the original HTML report, an output-cleared source notebook for convenient code inspection, selected aggregate plots, the five search criteria, recorded summary metrics and 51 original notebook gallery panels. The public copies redact the student number and local absolute project path; the original visual assets and experimental outputs are unchanged. It is **not a standalone executable training release**. The private dataset, original model checkpoint, research ledgers, weights and submission assets are not included; the original notebook depends on them and verifies their hashes. See [data policy](data/README.md) and [gallery index](data/gallery-index.csv).

## Ethics and limitations

The photographs originated from web image searches. The author reports that photographs came from open-licensed public sources. The supplied search workbook does not establish individual licences, attribution requirements or consent. This gallery-inclusive edition is a publication candidate; verify the source-level rights before making the repository or site public. Raw individual image files and model weights are not included. Limitations include sampling bias, subjective labels, possible unrecorded subject overlap, training variability and a small independent test set. Visible expressions are not definitive evidence of internal emotions. No production or high-stakes use is claimed.

## AI assistance and attribution

Generative AI supported planning, experimental design, debugging, visualisation, interpretation and documentation; the author manually selected and verified the dataset and reviewed AI contributions. Model experiments were conducted locally, as recorded in the research notebook. The original academic submission remains unchanged. Publication and reuse are subject to university rules and third-party rights; no open-source licence has been assigned in this draft.
