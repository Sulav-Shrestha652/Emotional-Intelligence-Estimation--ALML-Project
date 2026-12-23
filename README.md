# 🧠 Emotional Intelligence Estimation Using CNN

A Deep Learning-based Facial Emotion Recognition System that classifies human facial expressions into **7 different emotion categories** using a Convolutional Neural Network (CNN).

The project uses image preprocessing, normalization, data augmentation, CNN model training, and performance evaluation to recognize facial expressions from images and webcam input.

## 📌 Project Overview

Facial Emotion Recognition is an important application of Artificial Intelligence, Deep Learning, and Computer Vision. It allows computer systems to identify facial expressions and recognize patterns associated with different emotional states.

This project aims to develop a CNN-based system that automatically recognizes facial expressions and classifies them into seven emotion categories.

The system takes a facial image as input, detects the face, processes the image, and predicts the corresponding emotion with a confidence score.

**Note:** This project recognizes facial expression categories. It does not directly measure a person's overall emotional intelligence.

## ✨ Features

- 🧠 CNN-based facial emotion classification
- 😊 Recognition of 7 emotion categories
- 📷 Real-time facial emotion prediction using a webcam
- 🔍 Face detection using Haar Cascade
- 🖼️ Image preprocessing and resizing
- 🔄 Image normalization and data augmentation
- 📊 Model performance evaluation
- 📈 Training and evaluation visualizations
- 🎯 Confusion matrix and classification report
- 📉 ROC Curve and Precision-Recall Curve
- 🔎 Prediction confidence visualization

## 🗂️ Dataset

The project uses a facial expression image dataset containing images belonging to seven different emotion categories.

The emotion categories are:

1. Angry
2. Disgust
3. Fear
4. Happy
5. Sad
6. Surprise
7. Neutral

The dataset is organized into training and testing directories.

### Dataset Structure

```text
Data_Sets/
│
├── train/
│   ├── Angry/
│   ├── Disgust/
│   ├── Fear/
│   ├── Happy/
│   ├── Sad/
│   ├── Surprise/
│   └── Neutral/
│
└── test/
    ├── Angry/
    ├── Disgust/
    ├── Fear/
    ├── Happy/
    ├── Sad/
    ├── Surprise/
    └── Neutral/
```

## 🧠 Model Architecture

A **Convolutional Neural Network (CNN)** is used as the main deep learning algorithm for facial emotion classification.

The model processes facial images with a size of 48 × 48 pixels and learns important visual features through convolutional and pooling layers.

### General CNN Architecture

```text
Input Facial Image (48 × 48)
             ↓
     Image Preprocessing
             ↓
       Normalization
             ↓
    Convolutional Layers
             ↓
     Batch Normalization
             ↓
       Max Pooling
             ↓
         Dropout
             ↓
          Flatten
             ↓
     Fully Connected Layers
             ↓
       Output Layer
             ↓
      7 Emotion Classes
```

### CNN Components

- **Convolutional Layers:** Extract important facial features such as edges, shapes, and patterns.
- **Batch Normalization:** Helps stabilize and improve model training.
- **Max Pooling:** Reduces feature-map dimensions while retaining important information.
- **Dropout:** Helps reduce overfitting.
- **Fully Connected Layers:** Learn relationships between extracted features.
- **Softmax:** Produces prediction probabilities for the seven emotion categories.

## ⚙️ Technologies Used

- **Python** – Main programming language
- **TensorFlow / Keras** – Deep Learning and CNN model development
- **OpenCV** – Face detection and webcam processing
- **NumPy** – Numerical operations
- **Pandas** – Data handling and analysis
- **Matplotlib** – Data visualization
- **Scikit-learn** – Model evaluation and performance metrics

## 📦 Installation

### 1. Clone the Repository

```bash
git clone https://github.com/Sulav-Shrestha652/Emotional-Intelligence-Estimation--ALML-Project.git

cd Emotional-Intelligence-Estimation--ALML-Project
```

### 2. Create a Virtual Environment

```bash
python -m venv env
```

### 3. Activate the Virtual Environment

For Windows PowerShell:

```powershell
.\env\Scripts\Activate.ps1
```

### 4. Install Dependencies

```bash
pip install -r requirements.txt
```

## 🚀 How to Run

### 1. Prepare the Dataset

Make sure the training and testing images are placed inside the `Data_Sets/` directory.

### 2. Train the CNN Model

Open the Jupyter Notebook:

```text
Emotion_Intelligence.ipynb
```

Run the notebook cells to perform:

- Dataset loading
- Image preprocessing
- Data augmentation
- CNN model building
- Model training
- Model evaluation
- Model saving

### 3. Prepare the Trained Model

The trained model is saved as:

```text
emotion_detection_model.h5
```

Place the trained model in the project's root directory before running the webcam application.

**Note:** The trained model file is not included in this GitHub repository because it exceeds GitHub's individual file size limit.

### 4. Run the Emotion Detection Application

Run the following command:

```bash
python app.py
```

The application accesses the webcam, detects faces, and displays the predicted emotion and confidence score.

Press **Q** to close the webcam window.

## 📊 Model Evaluation

The CNN model is evaluated using different performance metrics to understand its classification performance.

The evaluation includes:

- Accuracy
- Precision
- Recall
- F1-score
- Confusion Matrix
- ROC-AUC
- Precision-Recall Curve
- Prediction Confidence Distribution

## 📈 Evaluation Results

The project generates several visualizations to analyze model performance.

The evaluation outputs are stored in the `Evaluation_Metrics/` directory.

These include:

- Classification Report
- Confusion Matrix
- F1 Scores
- ROC Curve
- Precision-Recall Curve
- Confidence Distribution
- Radar Chart
- ROC-AUC Values

## 📁 Project Structure

```text
Emotional-Intelligence-Estimation/
│
├── Data_Sets/
│   ├── train/
│   └── test/
│
├── Evaluation_Metrics/
│   ├── classification_report.json
│   ├── Confusion_Matrix.png
│   ├── F1_Scores.png
│   ├── PR_Curve.png
│   ├── ROC_Curve.png
│   ├── Radar_Chart.png
│   ├── Confidence_Distribution.png
│   └── roc_auc_values.json
│
├── Emotion_Intelligence.ipynb
│
├── app.py
│
├── emotion_detection_model.h5
│
├── requirements.txt
│
├── .gitignore
│
└── README.md
```

**Note:** The trained model is stored locally and excluded from the GitHub repository. The project structure above shows the local project files.

## 🔮 Future Improvements

Possible future improvements include:

- Use deeper CNN architectures.
- Apply transfer learning using models such as VGG16, ResNet, or MobileNet.
- Improve classification performance using additional data augmentation.
- Develop a web-based emotion recognition application.
- Integrate real-time emotion recognition with video streams.
- Optimize the trained model for mobile and edge devices.
- Explore multimodal emotion recognition using facial expressions, speech, and text.

## 🎯 Applications

Facial Emotion Recognition can be explored in:

- 🤖 Human-Computer Interaction
- 🧠 Emotion-Aware Computing
- 📚 Educational Technology
- 🎮 Interactive Applications
- 🏥 Research and Behavioral Studies
- 🚗 Intelligent User Interfaces

## 👨‍💻 Author

**Sulav Shrestha**

Information Technology Student

This project was developed as part of practical learning and exploration in Artificial Intelligence, Machine Learning, Deep Learning, and Computer Vision.

## 📄 License

This project is intended for educational and research purposes.

Please check the dataset's original license and usage conditions before redistributing the dataset.
