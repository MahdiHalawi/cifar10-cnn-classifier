# 🖼️ CIFAR-10 CNN Classifier

**Convolutional Neural Network for image classification** – 70.5% accuracy on CIFAR-10 (10 classes: airplanes, cars, birds, cats, deer, dogs, frogs, horses, ships, trucks).

## 📌 Project Overview
- Built a CNN from scratch using TensorFlow/Keras.
- Learned: Conv2D, MaxPooling, Flatten, Dense, ReLU, Softmax.
- Trained for 10 epochs, batch size 64.

## 🧠 Model Architecture
- Conv2D(32, 3x3) + ReLU + MaxPooling(2x2)
- Conv2D(64, 3x3) + ReLU + MaxPooling(2x2)
- Conv2D(64, 3x3) + ReLU
- Flatten → Dense(64) → Dense(10, softmax)

## 📊 Results
- Training accuracy: ~75%
- Validation accuracy: ~70.5%
- Learning curves included below.

## 🚀 How to Run
```bash
git clone https://github.com/YOUR_USERNAME/cifar10-cnn-classifier.git
cd cifar10-cnn-classifier
pip install -r requirements.txt
python cnn_cifar10.py