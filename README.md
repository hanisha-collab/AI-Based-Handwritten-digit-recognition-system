# AI-Based-Handwritten-digit-recognition-system
AI-Based Handwritten Digit Recognition Using CNN

Project Overview

Developed an AI-based handwritten digit recognition system using a Convolutional Neural Network (CNN) to identify handwritten digits from 0 to 9.

The model is trained on the MNIST dataset and can recognise digits from both standard test images and custom handwritten input images.

Objectives

* Build a deep learning model for handwritten digit classification.
* Implement CNN architecture for image recognition.
* Preprocess and normalise image data for model training.
* Evaluate model performance using accuracy, loss curves and a confusion matrix.
* Enable predictions on custom handwritten digit images.

Technologies & Libraries

* Python
* TensorFlow
* Keras
* NumPy
* Matplotlib
* Scikit-learn
* PIL (Python Imaging Library)

Dataset

MNIST Handwritten Digit Dataset

* Total images: 70,000
* Training images: 60,000
* Testing images: 10,000
* Image dimensions: 28 × 28 pixels
* Image format: Grayscale
* Classes: 0–9

Model Architecture

A Sequential Convolutional Neural Network was developed using the following layers:

1. Convolutional Layer – 32 filters with ReLU activation.
2. Max Pooling Layer – Reduces spatial dimensions.
3. Convolutional Layer – 64 filters with ReLU activation.
4. Max Pooling Layer – Further dimensionality reduction.
5. Flatten Layer – Converts feature maps into a one-dimensional vector.
6. Dense Layer – 64 neurons with ReLU activation.
7. Output Layer – 10 neurons with Softmax activation for digit classification.

Model Training

* Optimizer: Adam
* Loss Function: Sparse Categorical Crossentropy
* Epochs: 5
* Evaluation Metric: Accuracy
* Input Image Size: 28 × 28 pixels

The image pixel values are normalised from 0–255 to 0–1 before being passed to the CNN model.

Results & Performance

The model achieved approximately 99% test accuracy on the MNIST dataset.

Model performance was evaluated using:

* Training and validation accuracy curves.
* Training and validation loss curves.
* Confusion Matrix.
* Test dataset evaluation.

Refer to results.pdf for the model architecture, performance graphs, confusion matrix and custom prediction demonstration.

Custom Image Prediction

The system also supports predictions on custom handwritten digit images.

The input image is:

1. Converted to grayscale.
2. Resized to 28 × 28 pixels.
3. Normalised.
4. Passed through the trained CNN model.

The system outputs the predicted digit along with its confidence score.

Repository Structure

* mp7.ipynb – Complete model implementation and training.
* results.pdf – Project documentation and evaluation results.
* digit_model.h5 – Saved trained model (if included).
* digit.png – Example custom handwritten input (if included).

Key Learnings

* Practical implementation of Convolutional Neural Networks.
* Deep learning and image classification.
* Image preprocessing and normalisation.
* Model training and performance evaluation.
* Applying AI to real-world pattern recognition problems.

Conclusion

This project demonstrates the application of CNNs in handwritten digit recognition, achieving approximately 99% accuracy on the MNIST test dataset and supporting predictions on custom handwritten inputs.

Developed by: Hanisha Wighmal
