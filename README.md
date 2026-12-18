# Chest X-Ray Pneumonia Classification

A Deep Learning project that uses **Convolutional Neural Networks (CNNs)** to classify chest X-ray images into two categories: **NORMAL** and **PNEUMONIA**.

The project explores how image preprocessing, data augmentation, class weighting, and model evaluation can be combined to build an image classification model using TensorFlow and Keras.

> **Disclaimer:** This project is for educational purposes only. It is not a clinically validated diagnostic system and must not be used for medical diagnosis or treatment decisions.

## Dataset

The project uses the **Chest X-Ray Images (Pneumonia)** dataset.

The dataset contains chest X-ray images belonging to two classes:

- NORMAL
- PNEUMONIA

The downloaded dataset contains:

- 4,718 training images.
- 624 testing images.

Since the downloaded version does not provide a separate validation folder, the training data is divided into:

- 80% training: 3,775 images.
- 20% validation: 943 images.

The test dataset remains separate for final model evaluation.

### Dataset Structure

```text
data/
└── chest_xray/
    ├── train/
    │   ├── NORMAL/
    │   └── PNEUMONIA/
    └── test/
        ├── NORMAL/
        └── PNEUMONIA/
```

**Note:** The dataset is not included in this repository. It must be downloaded separately.

## Technologies and Libraries

- **Programming:** Python
- **Deep Learning:** TensorFlow, Keras
- **Data Processing:** NumPy, Pandas
- **Visualization:** Matplotlib, Seaborn
- **Model Evaluation:** Scikit-learn
- **Image Processing:** Pillow
- **Development:** Jupyter Notebook, VS Code

## Project Workflow

### 1. Exploratory Data Analysis (EDA)

- Explore the dataset structure.
- Analyze class distribution.
- Count images in each category.
- Visualize sample chest X-ray images.

### 2. Data Preprocessing

- Resize images to 150 × 150 pixels.
- Load images in RGB format.
- Normalize pixel values to the range [0, 1].
- Split the original training data into training and validation subsets.

### 3. Data Augmentation

Apply transformations to training images to improve model generalization:

- Random horizontal flipping.
- Random rotation.
- Random zoom.

### 4. CNN Model Development

Build a Convolutional Neural Network using:

- Convolutional layers for feature extraction.
- Max Pooling layers for dimensionality reduction.
- Flatten layer.
- Dense layers for classification.
- Dropout for regularization.
- Sigmoid activation for binary classification.

### 5. Model Training

Train the CNN using TensorFlow and Keras with:

- Class weights to address class imbalance.
- Early Stopping to prevent unnecessary training.
- Model Checkpoint to save the best-performing model.

### 6. Model Evaluation

Evaluate the trained model using a separate test dataset.

Evaluation metrics include:

- Accuracy
- Precision
- Recall
- F1-score
- Classification Report
- Confusion Matrix

Training and validation accuracy and loss curves are also generated to analyze model performance.

## Results

The model was evaluated on the separate test dataset.

Previously recorded evaluation results include:

| Metric | Result |
|---|---:|
| TensorFlow evaluation accuracy | 84.3% |
| Pneumonia recall | 98% |

The project also generates:

- Confusion Matrix
- Classification Report
- Training Accuracy Curve
- Training Loss Curve

These results describe the model's performance on this dataset and should not be interpreted as evidence of clinical reliability.

## Repository Structure

```text
Chest_Xray_Pneumonia_Classification/
│
├── models/
│   └── best_chest_xray_model.keras
│
├── outputs/
│   ├── accuracy_curve.png
│   ├── loss_curve.png
│   ├── confusion_matrix.png
│   ├── classification_report.txt
│   ├── training_history.csv
│   └── project_summary.csv
│
├── notebooks/
│   └── chest_xray_classification.ipynb
│
├── .gitignore
├── requirements.txt
└── README.md
```

The dataset, virtual environment, and other large generated files may be excluded from the repository.

## Installation and Setup

### 1. Clone the Repository

```bash
git clone https://github.com/Engineer-ZainabTaleb/Chest_Xray_Pneumonia_Classification.git
```

### 2. Navigate to the Project Directory

```bash
cd Chest_Xray_Pneumonia_Classification
```

### 3. Create a Virtual Environment

```bash
python -m venv venv
```

### 4. Activate the Environment

Windows PowerShell:

```powershell
.\venv\Scripts\Activate.ps1
```

### 5. Install Dependencies

```bash
pip install -r requirements.txt
```

### 6. Download the Dataset

Download the Chest X-Ray Images (Pneumonia) dataset and place the `chest_xray` folder inside the `data` directory following the structure described above.

### 7. Run the Notebook

Open the following notebook using Jupyter Notebook or Visual Studio Code:

```text
notebooks/chest_xray_classification.ipynb
```

Execute the cells in order to reproduce the workflow.

## Future Improvements

- Experiment with transfer learning architectures such as MobileNetV2 and EfficientNet.
- Compare different CNN architectures.
- Experiment with different image resolutions.
- Improve generalization using more diverse datasets.
- Apply patient-level data splitting to reduce the risk of data leakage.
- Evaluate the model on independent datasets.

## Author

**Zainab Taleb**

- [GitHub](https://github.com/Engineer-ZainabTaleb)
- [LinkedIn](https://linkedin.com/in/zainab-taleb22/)
