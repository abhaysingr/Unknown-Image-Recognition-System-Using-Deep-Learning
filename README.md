# Caltech-256 Image Classification using EfficientNetB3

This project implements an image classification model to classify images from the Caltech-256 dataset. The model is built using the EfficientNetB3 architecture in PyTorch. The project also includes a Flask-based web application to serve the trained model for inference.

## Project Overview

The core of this project is a deep learning model trained on the Caltech-256 dataset, which contains 30,607 images across 257 object categories. The model is based on the EfficientNetB3 architecture, known for its high accuracy and efficiency.

The trained model achieves an accuracy of **85.18%** on the test set.

A user-friendly web interface (frontend) is provided, powered by a Flask backend, allowing users to easily upload images and get predictions from the model.

## Tools and Technologies

*   **Python:** 3.10.13
*   **Deep Learning Framework:** PyTorch
*   **Model Architecture:** EfficientNetB3
*   **Web Framework:** Flask
*   **Libraries:**
    *   `torch`
    *   `torchvision`
    *   `Pillow`
    *   `numpy`
    *   `matplotlib`
    *   `Flask`

## Dataset
```bash
https://www.kaggle.com/datasets/jessicali9530/caltech256
```

## Dependencies

To run this project, you need to have Python 3 installed. You can install the required Python packages using pip:

```bash
pip install torch torchvision flask pillow numpy
```

## How to Run the Project

1.  **Clone the repository:**
    ```bash
    git clone <repository-url>
    cd <repository-directory>
    ```

2.  **Download the trained model:**
    You will need the trained model file `efficientnet_b3_caltech256.pth`. Make sure it is placed in a `model/` directory.

3.  **Run the Flask application:**
    ```bash
    python app.py
    ```
    The application will start on `http://127.0.0.1:5000`.

4.  **Access the web interface:**
    Open your web browser and navigate to `http://127.0.0.1:5000`. You can then upload an image using the provided interface to get a prediction.

## Training Environment

The model was trained in a **Google Colab** environment using a **NVIDIA A100 GPU**. The training process and code can be found in the Jupyter notebook `executed_85_18_pytorch_mini_project_EfficientNetB3_rathod.ipynb`.
