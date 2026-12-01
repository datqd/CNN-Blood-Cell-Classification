# CNN-Blood-Cell-Classification

This repository contains a deep learning project that applies Convolutional Neural Networks (CNNs) to classify blood cell images using the [Blood Cells Image Dataset](https://www.kaggle.com/datasets/unclesamulus/blood-cells-image-dataset/data) from Kaggle.

## Overview

The objective of this project is to develop and compare different CNN architectures to evaluate their effectiveness in classifying eight different blood cell categories.

Three CNN-based models were implemented and evaluated:
- **Simple CNN:** A custom convolutional neural network developed and trained from scratch.
- **VGG16:** A pretrained CNN architecture adapted for blood cell classification using transfer learning.
- **ResNet50:** A pretrained residual neural network adapted for blood cell classification using transfer learning.

Model performance was evaluated using test accuracy, precision, recall, and F1-score. Additional experiments were conducted using increased training epochs for VGG16 and ResNet50 to investigate their effects on classification performance.

## Data Source

The dataset was obtained from Kaggle:

- **Dataset:** [Blood Cells Image Dataset](https://www.kaggle.com/datasets/unclesamulus/blood-cells-image-dataset/data)
- **Contributor:** UncleSamulus
- **Data Type:** Microscopic blood cell images (JPG)
- **Number of Classes:** 8

The dataset contains labeled images representing eight different blood cell categories. Images were prepared and resized to the required input dimensions for CNN model training.

The dataset is not included in this repository. Users must download/import it from Kaggle by running the "Importing Data" section of the notebook.

## Models Utilized

### 1. Simple CNN
A custom CNN architecture developed from scratch. It uses convolutional and pooling layers to extract visual features from blood cell images before performing classification.

### 2. VGG16
A pretrained CNN architecture that utilizes transfer learning to extract image features. Additional classification layers were incorporated to adapt the model to the eight blood cell categories.

### 3. ResNet50
A pretrained residual neural network that uses residual connections to facilitate deep feature extraction. Additional classification layers were incorporated for the blood cell classification task.

## Results

The Simple CNN achieved the best overall classification performance among the evaluated models.

| Model | Test Accuracy | F1-Score |
|---|---:|---:|
| Simple CNN | **92.12%** | **90.84%** |
| VGG16 (20 epochs) | 67.12% | 65.29% |
| VGG16 (50 epochs, early stopping) | 68.88% | 67.14% |
| ResNet50 (20 epochs) | 79.80% | 78.40% |
| ResNet50 (50 epochs, early stopping) | 80.19% | 77.57% |

These results suggest that the custom Simple CNN was more effective than the pretrained architectures for this particular dataset and experimental setup.

## Technologies and Libraries

The project was developed using Python and Google Colab.

Main libraries and tools:
- Python
- TensorFlow / Keras
- NumPy
- Pandas
- Matplotlib
- Seaborn
- Scikit-learn
- Google Colab

## Instructions for Running Notebook

1. Clone or download this repository to your local machine.

2. Open the final Jupyter Notebook using Google Colab or a compatible Jupyter environment.

3. Install any required libraries that are not already available in your environment, which can be achieved by running the "Importing Libraries" section of the notebook.

4. Download/Import the dataset through the "Importing Data" section of the notebook.

5. Run the notebook cells sequentially to reproduce the data preparation, model training, evaluation, and visualization steps.

**Note:** Model training time may vary depending on the available hardware and computational resources. A GPU is recommended for training the CNN architectures.

## Repository Contents

- `CNN_Blood_Cell_Classification_Notebook.ipynb` – Main notebook containing dataset preparation, model development, training, evaluation, and visualizations.
- `README.md` – Project overview, dataset information, model descriptions, results, and execution instructions.
- `ai_usage.md` – Documentation of AI tools used during project development.

## AI Usage

AI assistance was used during project development for code explanations, debugging, and documentation. Further details regarding AI usage and verification procedures are provided in [`ai_usage.md`](ai_usage.md).

## Author

Dat Dao
