# Blood Group Detection Using Fingerprint Classification

## Project Overview

This project explores the classification of fingerprint images into eight blood-group categories using Machine Learning algorithms.

It uses image preprocessing and Histogram of Oriented Gradients (HOG) feature extraction to extract useful features from fingerprint images. Three machine learning algorithms — K-Nearest Neighbors (KNN), Random Forest, and Support Vector Machine (SVM) — are trained and evaluated to compare their classification performance.

## Objectives

- Load and explore the fingerprint image dataset.
- Perform image preprocessing and normalization.
- Extract image features using HOG.
- Identify and remove exact duplicate images.
- Train multiple Machine Learning classification models.
- Evaluate and compare model performance.
- Save the best-performing trained model.

## Dataset

**Dataset:** Fingerprint Dataset  
**Source:** [Kaggle – Fingerprint Dataset](https://www.kaggle.com/datasets/maanvitha2004/fingerprint-dataset)

The dataset contains 6,000 grayscale fingerprint images distributed across eight classes:

- A+
- A-
- AB+
- AB-
- B+
- B-
- O+
- O-

After removing 15 exact duplicate images, the cleaned dataset contains **5,985 images**.

## Technologies Used

- Python
- Google Colab
- NumPy
- Pandas
- Matplotlib
- Seaborn
- Scikit-learn
- TensorFlow
- Pillow (PIL)
- Scikit-image
- Joblib

## Project Workflow

1. Dataset loading and exploration.
2. Image preprocessing and resizing to 128 × 128 pixels.
3. Grayscale conversion and pixel normalization.
4. Exact duplicate image detection and removal using MD5 hashing.
5. Train-test splitting using an 80:20 ratio.
6. Feature extraction using Histogram of Oriented Gradients (HOG).
7. Model training using KNN, Random Forest, and SVM.
8. Model evaluation using accuracy, precision, recall, F1-score, and confusion matrix.
9. Model comparison and selection.
10. Saving the trained model and preprocessing configuration.

## Feature Extraction

**Histogram of Oriented Gradients (HOG)** is used to extract image features based on local gradient orientations and patterns.

HOG configuration:

- Orientations: 9
- Pixels per cell: 8 × 8
- Cells per block: 2 × 2
- Block normalization: L2-Hys

Each fingerprint image produces a feature vector of 8,100 features.

## Machine Learning Algorithms

Three classification algorithms are implemented:

1. **K-Nearest Neighbors (KNN):** Classifies images based on the nearest training samples.
2. **Random Forest:** Uses multiple decision trees to perform classification.
3. **Support Vector Machine (SVM):** Uses a linear decision boundary for classification.

## Model Performance

The following results were obtained on the cleaned dataset using a random 80:20 train-test split.

| Model | Accuracy |
|---|---:|
| Random Forest | **85.55%** |
| KNN | 81.87% |
| SVM | 74.85% |

Random Forest achieved the highest accuracy among the three evaluated models and was selected as the best-performing model in this experiment.

## Evaluation Metrics

Model performance was evaluated using:

- Accuracy
- Precision
- Recall
- F1-score
- Confusion Matrix

The project also includes classification reports for all three algorithms and a model accuracy comparison chart.

## Saved Model Files

The following files are generated:

- `random_forest_blood_group_model_cleaned.pkl` – Trained Random Forest model.
- `blood_group_labels.pkl` – Blood-group class labels.
- `preprocessing_config.pkl` – Image preprocessing and HOG configuration.

## How to Run the Project

1. Download or clone this repository.
2. Open `Blood_Group_Detection.ipynb` in Google Colab.
3. Download the dataset from Kaggle.
4. Configure Kaggle API access securely.
5. Run the notebook cells in sequence.
6. Review the model evaluation results.
7. Generate and save the trained model files.

## Limitations

- The dataset is community-uploaded, and its image provenance and blood-group labels have not been independently medically validated.
- Exact duplicate removal does not guarantee the absence of near-duplicates or subject-level overlap.
- The evaluation uses a random image-level split; subject-independent generalisation has not been established.
- Model accuracy represents performance on this particular dataset and should not be interpreted as medical reliability.

**Important:** This project is strictly an educational and experimental Machine Learning project. Fingerprints are not a medically validated method for determining blood groups. The model must not be used for medical diagnosis, blood transfusion decisions, or treatment.

## Future Improvements

- Use a dataset with verified labels and subject identifiers.
- Perform subject-independent model evaluation.
- Explore advanced image feature extraction techniques.
- Experiment with deep learning architectures.
- Evaluate the model on independent datasets.

## Author

**Farhat Chandbabu Ansari**

Machine Learning | Artificial Intelligence | Image Processing

---

If you find this project interesting, feel free to explore the repository and share your feedback.
