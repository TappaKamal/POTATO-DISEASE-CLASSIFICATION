# Potato Disease Classification

This project is a full-stack application for classifying potato diseases from images of potato leaves. It includes a machine learning model, a REST API, a web-based frontend, and a mobile application.

## Table of Contents

- [Project Overview](#project-overview)
- [Project Structure](#project-structure)
- [Getting Started](#getting-started)
  - [Prerequisites](#prerequisites)
  - [Installation](#installation)
- [Usage](#usage)
  - [Training the Model](#training-the-model)
  - [Running the API](#running-the-api)
  - [Running the Frontend](#running-the-frontend)
  - [Running the Mobile App](#running-the-mobile-app)
- [Deployment](#deployment)
  - [Deploying the TF Lite Model on GCP](#deploying-the-tf-lite-model-on-gcp)
  - [Deploying the TF Model (.h5) on GCP](#deploying-the-tf-model-h5-on-gcp)
- [Contributing](#contributing)


## Project Overview

The project is composed of the following components:

1.  **Machine Learning Model**: A deep learning model built with TensorFlow and Keras to classify potato diseases. The model is trained on a dataset of potato leaf images and can identify different types of diseases.
2.  **REST API**: A Python-based API built with FastAPI that serves the trained machine learning model. It provides an endpoint to which you can send an image of a potato leaf and receive a prediction of the disease.
3.  **Web Frontend**: A React-based web application that allows users to upload an image of a potato leaf and view the disease prediction.
4.  **Mobile App**: A React Native mobile application that provides the same functionality as the web frontend on Android and iOS devices.

## Project Structure

```
.
├── api/                  # Backend API (FastAPI)
├── frontend/             # Frontend web application (React)
├── gcp/                  # Google Cloud Platform deployment scripts
├── mobile-app/           # React Native mobile application
├── saved_models/         # Saved TensorFlow models
├── test_images_from_internet/ # Test images
├── tf-lite-models/       # TensorFlow Lite models
├── training/             # Jupyter notebooks for model training
├── .gitignore
├── README.md
└── potatoes.h5           # Trained model file
```

## Getting Started

### Prerequisites

- Python 3.8+
- Node.js and npm
- Yarn
- TensorFlow Serving

### Installation

1.  **Python Dependencies**:

    ```bash
    pip3 install -r training/requirements.txt
    pip3 install -r api/requirements.txt
    ```

2.  **Frontend Dependencies**:

    ```bash
    cd frontend
    npm install
    ```

3.  **Mobile App Dependencies**:

    ```bash
    cd mobile-app
    yarn install
    ```

    For macOS users, you also need to install the iOS dependencies:

    ```bash
    cd ios && pod install && cd ..
    ```

## Usage

### Training the Model

1.  Download the dataset from [Kaggle](https://www.kaggle.com/arjuntejaswi/plant-village).
2.  Organize the data, keeping only the folders related to potatoes.
3.  Open and run the Jupyter Notebook `training/potato-disease-classification-model.ipynb` to train the model.
4.  Save the trained model in the `saved_models` directory.

### Running the API

The API can be run in two ways: using FastAPI directly or using FastAPI with TensorFlow Serving.

**Using FastAPI:**

```bash
cd api
uvicorn main:app --reload
```

**Using FastAPI and TensorFlow Serving:**

1.  Start the TensorFlow Serving container:

    ```bash
    docker run -t --rm -p 8501:8501 \
        -v "$(pwd):/potato-disease-classification" \
        tensorflow/serving --rest_api_port=8501 \
        --model_config_file=/potato-disease-classification/models.config
    ```

2.  Start the FastAPI server:

    ```bash
    cd api
    uvicorn main-tf-serving:app --reload
    ```

### Running the Frontend

```bash
cd frontend
npm start
```

### Running the Mobile App

**Android:**

```bash
cd mobile-app
npm run android
```

**iOS:**

```bash
cd mobile-app
npm run ios
```

## Deployment

### Deploying the TF Lite Model on GCP

1.  Create a Google Cloud Platform (GCP) project and a Cloud Storage bucket.
2.  Upload the `.tflite` model to the bucket.
3.  Use the Google Cloud SDK to deploy the model as a Cloud Function:

    ```bash
    cd gcp
    gcloud functions deploy predict_lite --runtime python38 --trigger-http --memory 512 --project YOUR_PROJECT_ID
    ```

### Deploying the TF Model (.h5) on GCP

1.  Create a GCP project and a Cloud Storage bucket.
2.  Upload the `.h5` model to the bucket.
3.  Deploy the model as a Cloud Function:

    ```bash
    cd gcp
    gcloud functions deploy predict --runtime python38 --trigger-http --memory 512 --project YOUR_PROJECT_ID
    ```

## Contributing

Contributions are welcome! Please feel free to submit a pull request or open an issue.