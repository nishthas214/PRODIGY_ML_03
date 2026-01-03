# SVM Image Classifier: Dogs vs. Cats 🐶🐱

This repository contains my submission for **Task-03** of the Machine Learning Internship at **Prodigy InfoTech**. The project implements a Support Vector Machine (SVM) to classify images of dogs and cats from the famous Kaggle dataset.

## 📄 Project Overview
The goal of this project is to build a machine learning model capable of distinguishing between images of cats and dogs. I used **OpenCV** for image preprocessing and **Scikit-Learn's SVM** for the classification task.

### Key Steps:
1.  **Data Preprocessing:** Loaded images, resized them to 50x50 pixels, flattened them into 1D arrays, and normalized pixel values.
2.  **Model Training:** Trained a Support Vector Classifier (SVC) on the processed image data.
3.  **Evaluation:** Achieved classification results on the test set and visualized predictions.

## 🛠️ Technologies Used
* **Language:** Python
* **Libraries:** `scikit-learn`, `opencv-python`, `numpy`, `pandas`, `matplotlib`
* **IDE:** Jupyter Notebook

## 📂 Dataset
The dataset used is the [Dogs vs. Cats competition dataset](https://www.kaggle.com/c/dogs-vs-cats/data) from Kaggle.

## 🚀 How to Run
1.  Clone this repository.
2.  Download the `train.zip` from Kaggle and extract it into a folder named `train/`.
3.  Install the dependencies:
    ```bash
    pip install numpy opencv-python scikit-learn matplotlib
    ```
4.  Run the Jupyter Notebook:
    ```bash
    jupyter notebook
    ```

## 📊 Results
The model successfully classifies images with a visualization block that displays the image alongside its predicted label (Cat or Dog).

---
**Author:** [Your Name]
**Internship:** Prodigy InfoTech (Machine Learning Intern)
