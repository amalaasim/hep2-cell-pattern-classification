# HEp-2 Cell Pattern Classification

A machine learning project for classifying HEp-2 cell staining patterns using handcrafted image features and a Random Forest classifier.

## Project Overview

This project explores automated classification of HEp-2 (Human Epithelial type 2) cell staining patterns using image processing and traditional machine learning techniques.

The implementation extracts visual features from cell images, including intensity statistics, texture descriptors and gradient information. These features are then used to train a Random Forest classifier to distinguish between seven staining pattern classes.

The project is implemented in Python using Google Colab.

## Dataset

The project uses the **MIVIA HEp-2 dataset**, containing cell images, corresponding mask files and CSV annotation files organised by patient.

The notebook processes data from 28 patient folders.

### Dataset organisation

The notebook expects the following directory structure in Google Drive:

```text
Main_Dataset/
├── Cells/
│   ├── Cell_Images/
│   │   ├── 01/
│   │   ├── 02/
│   │   └── ...
│   └── Cell_Masks/
│       ├── 01/
│       ├── 02/
│       └── ...
└── Images/
    ├── 01/
    ├── 02/
    └── ...
```

Each patient folder under `Images` contains a CSV annotation file with cell identifiers, object types and staining pattern labels.

**Note:** The dataset is not included in this repository. Users must obtain the dataset separately and configure the Google Drive path in the notebook.

## Methodology

The notebook follows these main stages:

1. Dataset loading and annotation processing
2. Cell filtering and class selection
3. Image preprocessing
4. Handcrafted feature extraction
5. Label encoding and dataset splitting
6. Random Forest model training
7. Model evaluation and visualisation

### 1. Data preparation

- Loaded CSV annotations from 28 patient folders.
- Associated cell identifiers with their corresponding image paths.
- Filtered the dataset to retain regular cells.
- Excluded mitotic cells labelled `positive`.
- Retained seven staining pattern classes.

The final classification classes are:

- Centromere
- Centromeric
- Coarse speckled
- Cytoplasmatic
- Fine speckled
- Homogeneous
- Nucleolar

### 2. Image preprocessing

Each cell image is:

- Loaded in grayscale.
- Resized to 64 × 64 pixels.
- Enhanced using Contrast Limited Adaptive Histogram Equalization (CLAHE).

This provides a consistent image representation for subsequent feature extraction.

### 3. Feature extraction

The implementation extracts **40 handcrafted features** from each cell image across four feature groups.

| Feature group | Features | Purpose |
|---|---:|---|
| Intensity statistics | 6 | Capture pixel intensity distribution |
| GLCM | 6 | Describe spatial texture relationships |
| Local Binary Patterns (LBP) | 26 | Capture local texture patterns |
| Gradient features | 2 | Represent edge and intensity-transition information |

**Intensity statistics**

Mean, standard deviation, 25th percentile, 75th percentile, maximum and minimum intensity.

**Gray-Level Co-occurrence Matrix (GLCM)**

Contrast, dissimilarity, homogeneity, energy, correlation and angular second moment (ASM).

**Local Binary Patterns (LBP)**

A histogram-based representation of local texture patterns using a uniform LBP operator.

**Gradient features**

Mean and standard deviation of gradient magnitude calculated using Sobel operators.

### 4. Model training

A Random Forest classifier is used for multi-class classification.

Current configuration:

- Number of estimators: 200
- Maximum depth: Unlimited
- Minimum samples split: 2
- Random state: 42

The extracted features are standardised using `StandardScaler`, and the labels are encoded using `LabelEncoder`.

The dataset is divided into:

- Training set: 80%
- Testing set: 20%

Stratified sampling is used to preserve class proportions across the two sets.

### 5. Model evaluation

The classifier is evaluated using:

- Accuracy
- Precision
- Recall
- F1-score
- Confusion matrix

Additional visualisations include feature importance and sample predictions compared against their ground-truth labels.

## Results

The current implementation produced the following results:

| Metric | Result |
|---|---:|
| Accuracy | 89.35% |
| Weighted Precision | 89.56% |
| Weighted Recall | 89.35% |
| Weighted F1-score | 89.39% |

### Dataset summary

| Description | Count |
|---|---:|
| Cells after initial filtering | 1,456 |
| Successfully extracted feature vectors | 1,455 |
| Training samples | 1,164 |
| Testing samples | 291 |
| Number of classes | 7 |
| Features per cell | 40 |

### Classification report

| Pattern | Precision | Recall | F1-score |
|---|---:|---:|---:|
| Centromere | 0.86 | 0.90 | 0.88 |
| Centromeric | 0.97 | 0.97 | 0.97 |
| Coarse speckled | 0.95 | 0.90 | 0.93 |
| Cytoplasmatic | 1.00 | 0.86 | 0.93 |
| Fine speckled | 0.79 | 0.81 | 0.80 |
| Homogeneous | 0.88 | 0.91 | 0.90 |
| Nucleolar | 0.90 | 0.90 | 0.90 |

These results reflect the current experimental setup and should not be interpreted as evidence of generalisation to unseen patients.

## Technologies and Libraries

- Python
- Google Colab
- NumPy
- Pandas
- Matplotlib
- OpenCV
- scikit-image
- scikit-learn

## Running the Project

1. Open `HEP2_Classification.ipynb` in Google Colab.
2. Mount your Google Drive.
3. Download and organise the MIVIA HEp-2 dataset according to the directory structure described above.
4. Update `BASE_PATH` in the notebook to point to your dataset location.
5. Install or import the required libraries.
6. Run the notebook cells sequentially.

The notebook performs data loading, preprocessing, feature extraction, model training and evaluation.

## Limitations and Future Work

The current implementation provides a baseline using handcrafted features and a traditional machine learning classifier. Several areas could be explored further:

- Evaluate generalisation using patient-wise train/test splitting rather than randomly splitting individual cells.
- Investigate class imbalance and its effect on classification performance.
- Explore the contribution of individual feature groups to classification performance.
- Compare Random Forest with other machine learning classifiers.
- Investigate deep learning and convolutional neural network approaches.
- Explore the use of cell masks during feature extraction.

## Project Status

Current implementation: **Baseline classification model completed.**

Further experimentation and evaluation can build on this implementation.

---

*This project is an educational and experimental machine learning implementation. It is not intended for clinical diagnosis or medical decision-making.*
