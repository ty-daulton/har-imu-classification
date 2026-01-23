# HAR IMU Classification

This repository contains a human activity recognition (HAR) project using inertial measurement unit (IMU) sensor data.

The project focuses on classifying human activities based on accelerometer and gyroscope signals collected from wearable sensors. It explores data preprocessing, feature extraction, and machine learning–based classification methods for activity recognition.

## Dataset

The dataset consists of IMU sensor recordings, including:
- Accelerometer data
- Gyroscope data

The signals are segmented into time windows and labeled according to the performed activity.

## Methods

The project includes:
- Signal preprocessing and normalization
- Feature extraction from time-domain sensor data
- Supervised machine learning classification

Multiple classification models are evaluated to assess their ability to distinguish between different human activities.

## Evaluation

Model performance is assessed using:
- Classification accuracy
- Confusion matrices
- Comparative analysis across models

The evaluation highlights the impact of feature representation and model choice on recognition performance.

## Technologies Used

- Python
- NumPy
- Pandas
- Scikit-learn
- Matplotlib

## Project Structure

- Data loading and preprocessing
- Feature extraction
- Model training and evaluation
- Result visualization

## Notes

- Sensor noise and subject variability affect classification performance.
- The project is designed for experimentation with IMU-based activity recognition techniques.
