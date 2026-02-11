🌾 Sugarcane Disease Detection using Deep Learning
📌 Project Overview

This project focuses on detecting sugarcane leaf diseases using Deep Learning.
The model classifies leaf images into different categories such as:

Healthy
Mosaic
RedRot
Rust
Yellow
The system helps in early disease detection and can support farmers in improving crop health and productivity.

🧠 Model Architecture

This project uses:
EfficientNetB3 (Transfer Learning) for feature extraction
Transformer Block (Multi-Head Attention) for improved feature learning
Fully Connected Layer with Softmax for final classification
EfficientNet extracts important visual features, and the Transformer block helps the model focus on important regions of the leaf.

📂 Dataset

Total Images: 2521
Training Images: 2017
Validation Images: 504
Image Size: 224 × 224
Classes: 5

Dataset was loaded using image_dataset_from_directory().

⚙️ Technologies Used

Python
TensorFlow / Keras
EfficientNetB3
NumPy
Matplotlib
Seaborn
Scikit-learn

🚀 Training Details

Optimizer: Adam
Learning Rate: 0.0001
Loss Function: Sparse Categorical Crossentropy
EarlyStopping used to prevent overfitting
Epochs: 25

📊 Results
✅ Validation Accuracy: 91.27%
📌 Per-Class Accuracy:

Healthy → 97.25%
Mosaic → 91.30%
RedRot → 96.12%
Rust → 81.73%
Yellow → 89.58%
Model performance was evaluated using:
Confusion Matrix
Classification Report
Precision, Recall, F1-Score

📈 Visualization

The project includes:
Accuracy & Loss Graph
Confusion Matrix
Per-Class Accuracy Bar Graph
Random Prediction Visualization

🔍 How to Run

Upload dataset ZIP file in Google Colab
Extract dataset
Run all notebook cells
Model will train and display results

🎯 Future Improvements
Fine-tuning EfficientNet layers

Data Augmentation improvement

Deploy as Web or Mobile Application

Real-time disease detection using camera
