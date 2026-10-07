# 🌱 Plant Disease Classification

A deep learning-based image classification project that identifies plant diseases from leaf images. The project uses computer vision and deep learning techniques to train a model that can classify plant leaf images into different disease categories.

## 📌 Project Overview

Plant diseases can significantly affect crop production and quality. Early identification of diseases can help farmers take appropriate action and reduce crop losses.

This project develops an image classification model that analyzes plant leaf images and predicts the corresponding disease category.

## 🎯 Objectives

* Detect plant diseases from leaf images.
* Preprocess and prepare image data for model training.
* Train a deep learning image classification model.
* Evaluate the model using test data.
* Predict the disease category for new/unseen leaf images.

## 🛠️ Technologies Used

* **Python**
* **TensorFlow / Keras**
* **Deep Learning**
* **Computer Vision**
* **NumPy**
* **Matplotlib**
* **Jupyter Notebook**

## 📂 Project Structure

```text
plant-disease-classification/
│
├── notebooks/
│   ├── train_model.ipynb
│   └── evaluate_model.ipynb
│
├── results/
│   └── training_history.json
│
├── README.md
├── requirements.txt
└── .gitignore
```

## 🔄 Project Workflow

```text
Leaf Images
     ↓
Data Preprocessing
     ↓
Image Resizing / Normalization
     ↓
Model Training
     ↓
Model Evaluation
     ↓
Disease Classification
     ↓
Prediction for New Images
```

## 🧹 Data Preprocessing

The image data is prepared before training by applying appropriate preprocessing steps such as:

* Image resizing
* Pixel normalization
* Dataset preparation
* Training and testing data separation

These steps help provide consistent input to the deep learning model.

## 🧠 Model

A deep learning-based image classification model is trained to learn visual patterns from plant leaf images.

The model learns features such as:

* Leaf color
* Spots and lesions
* Texture
* Visible disease patterns
* Other visual characteristics

The trained model is then used to classify previously unseen leaf images.

## 📊 Model Performance

| Metric              |          Result |
| ------------------- | --------------: |
| Training Accuracy   | **[75%]** |
| Validation Accuracy | **[78%]** |
| Test Accuracy       | **[84%]** |

> Replace the values above with the actual results from the notebook. Do not add estimated or assumed values.

## 🔍 Prediction

The trained model can be used to provide a disease prediction for a new plant leaf image.

Example workflow:

```text
Input Leaf Image
       ↓
Image Preprocessing
       ↓
Trained Deep Learning Model
       ↓
Predicted Disease Class
```

## 📓 Notebooks

### `train_model.ipynb`

Contains:

* Dataset preparation
* Image preprocessing
* Model training
* Training history
* Model evaluation

### `evaluate_model.ipynb`

Contains:

* Loading the trained model
* Testing predictions
* Evaluating model performance
* Predicting disease classes for new images

## 🚀 How to Run

### 1. Clone the repository

```bash
git clone https://github.com/naveen057/plant-disease-classification.git
```

### 2. Navigate to the project

```bash
cd plant-disease-classification
```

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

### 4. Open Jupyter Notebook

```bash
jupyter notebook
```

Run the training and evaluation notebooks in the `notebooks/` directory.

## 📈 Results

The model demonstrates the ability to learn disease-related visual patterns from plant leaf images and classify them into their respective disease categories.

The detailed training history and evaluation results are available in the project notebooks.

## 🔮 Future Improvements

* Use a larger and more diverse dataset.
* Apply data augmentation to improve generalization.
* Compare different CNN architectures.
* Use transfer learning with pretrained models.
* Improve performance on real-world images.
* Deploy the model as a web or mobile application.

## 👨‍💻 Author

**Naveen**

GitHub: https://github.com/naveen057
