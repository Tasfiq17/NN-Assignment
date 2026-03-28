# Problem Set 01: Pediatric Chest X-Ray Classification

## Objective
Classify pediatric chest X-ray images into Pneumonia or Normal using Convolutional Neural Networks (CNN).

---

## Dataset
- Total images: 5,863 (train, test, val folders)
- Classes: Pneumonia, Normal
- Source: Pediatric hospital X-ray dataset  
- Download: https://drive.google.com/file/d/1219EeGE1XTJVXYaulynJSa3BXGsbNCLx/view?usp=sharing

---

## Approach & Methodology

### 1. Data Preprocessing
- Images resized to `(150, 150)`
- Pixel values normalized to range [0,1]
- Data augmentation applied on training data:
  - Rotation
  - Zoom
  - Horizontal flip
- Validation Strategy:
  - A portion of training data used as validation set using `validation_split`

---

### 2. Model Architecture (CNN)
- Input shape: `(150, 150, 3)`
- Convolutional Layers:
  - Conv2D (32 filters) → ReLU → MaxPooling
  - Conv2D (64 filters) → ReLU → MaxPooling
  - Conv2D (128 filters) → ReLU → MaxPooling
- Batch Normalization applied after convolution layers
- Flatten layer
- Dense layer: 128 neurons (ReLU)
- Output layer: 1 neuron with Sigmoid activation (Binary classification)

---

### 3. Training
- Optimizer: Adam
- Loss Function: binary_crossentropy
- Metrics: Accuracy
- Epochs: 10
- Batch size: 32
- EarlyStopping used to prevent overfitting
- Model monitored on validation data

---

### 4. Evaluation
- Model evaluated on separate test dataset
- Test accuracy: ~89%
- Training vs Validation accuracy and loss plotted

---

## Findings
- Model successfully distinguishes between Pneumonia and Normal X-rays
- Data augmentation improved generalization
- Validation monitoring helped control overfitting
- The model shows good real-world applicability

---

## Outputs
- Training & Validation Accuracy Curve

---

## Usage
1. Open `code.ipynb` in Google Colab
2. Upload dataset
3. Run all cells sequentially
4. View generated plots and results

---

## Notes
- Binary classification is used instead of categorical classification
- Sigmoid activation + binary crossentropy ensures efficient training