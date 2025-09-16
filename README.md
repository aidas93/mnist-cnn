# 🖥️ MNIST Digit Classification with CNN (Keras)

## Overview
Implementation of a **Convolutional Neural Network (CNN)** using **TensorFlow/Keras** to classify handwritten digits from the **MNIST dataset**.  
The project illustrates a clean Deep Learning pipeline: data preprocessing, model design, training, evaluation, and visualization of predictions.

---

## Model
- Conv2D (32 filters, 3×3, ReLU)  
- MaxPooling2D (2×2)  
- Conv2D (64 filters, 3×3, ReLU)  
- MaxPooling2D (2×2)  
- Flatten → Dense(128, ReLU) → Dense(10, Softmax)  

---

## Results
- **Test Accuracy:** ~98–99% after 5 epochs  
- Sample predictions:  

| True | Predicted |
|------|-----------|
| 5    | 5 ✅ |
| 3    | 3 ✅ |
| 9    | 9 ✅ |

---

## Future Work
- Explore deeper CNNs (ResNet, EfficientNet).  
- Add data augmentation to improve robustness.  
- Deploy the trained model via **Streamlit/Gradio**.  

---

## Notes
This project is primarily for demonstration and portfolio purposes, showcasing CNN fundamentals on a standard benchmark dataset.
