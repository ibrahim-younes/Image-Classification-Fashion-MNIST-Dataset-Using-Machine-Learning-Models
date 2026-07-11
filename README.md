**Fashion-MNIST Model Comparison**

This project investigates and compares multiple machine learning approaches for image classification on the Fashion-MNIST dataset, 
a benchmark collection of 70,000 grayscale 28x28 images spanning 10 clothing categories (60,000 training images, 10,000 testing images). 
The goal was to identify the most effective model for classifying fashion items by testing both a standalone deep learning approach and several hybrid architectures.

Four models were built and evaluated:

1. **Convolutional Neural Network (CNN)**
   - A 4-layer CNN architecture using ReLU activations, batch normalization, max pooling, and dropout for regularization, with a fully connected classification head trained using the Adam optimizer and categorical cross-entropy loss. Multiple hyperparameter configurations (batch sizes of 128/256, epochs ranging from 20–100) were tested to find the optimal setup.

3. **CNN-PCA-SVM**
   - Uses the CNN for feature extraction, applies Principal Component Analysis (PCA) to reduce dimensionality, and classifies the reduced feature set with a Support Vector Machine, testing linear, polynomial, and RBF kernels.

4. **CNN-Random Forest**
   - Combines CNN-extracted features with a Random Forest classifier to leverage ensemble learning for more robust predictions.

5. **CNN-XGBoost**
   - Feeds the CNN's penultimate layer outputs into an XGBoost classifier, combining deep feature extraction with gradient-boosted decision trees.

Each model was assessed on accuracy, F1 score, and training time, 
along with confusion matrices and classification reports to analyze misclassification patterns across classes.
The standalone CNN achieved the best performance with **94% accuracy** and an F1 score of 0.94, 
while the hybrid models (CNN-PCA-SVM, CNN-Random Forest, CNN-XGBoost) delivered accuracies around 92% with notably shorter training times, demonstrating a trade-off between peak accuracy and computational efficiency.

The project was completed by **Omar Ali** and **Ibrahim Younes** as part of coursework at the Faculty of Mathematical and Computational Sciences, 
UPEI Cairo Branch (hosted by Universities of Canada in Egypt), under the supervision of TA. Ola Galal and Dr. Phoebe Edward.
