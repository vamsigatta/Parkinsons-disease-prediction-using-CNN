Parkinson’s Disease Prediction Using CNN
Overview

This project uses a Convolutional Neural Network (CNN) to predict Parkinson’s disease from biomedical signals and patient data. It aims to support early diagnosis by automating feature extraction, reducing reliance on manual medical analysis.

Features

Classifies Parkinson’s patients vs. healthy subjects using deep learning.

Preprocesses and augments datasets including:

Voice recordings

Handwriting images

Sensor data

High validation accuracy achieved through robust CNN architecture.

Tools & Technologies

Programming Language: Python

Libraries/Frameworks: TensorFlow/Keras, NumPy, Pandas, OpenCV

Installation

Clone the repository:

git clone <repository-url>


Install dependencies:

pip install -r requirements.txt

Usage

Prepare the dataset (voice recordings, handwriting images, sensor data).

Run the training script:

python train_model.py


Evaluate model performance:

python evaluate_model.py


Use the model for prediction:

python predict.py --input <new_data>

Dataset

Publicly available biomedical datasets for Parkinson’s disease (voice, handwriting, sensor readings).

Preprocessing and augmentation scripts included.

Results

High validation accuracy in distinguishing Parkinson’s patients from healthy subjects.

Automates feature extraction for early diagnosis support.
