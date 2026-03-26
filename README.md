# 🧠 CNN Digit Classifier (MNIST)

## 📌 Overview

This project implements a **Convolutional Neural Network (CNN)** to classify handwritten digits (0–9) using the MNIST dataset.
The model is built using **TensorFlow and Keras** and achieves high accuracy in recognizing digit images.

---

## 🚀 Features

* 📊 Uses MNIST dataset (60,000 training + 10,000 testing images)
* 🧠 CNN-based deep learning model
* 📉 Data preprocessing and normalization
* 📈 Training & validation accuracy visualization
* 🔍 Real-time prediction on test images

---

## 🛠️ Tech Stack

* Python
* TensorFlow
* Keras
* NumPy
* Matplotlib
* Jupyter Notebook

---

## 📂 Project Structure

```
CNN-Digit-Classifier/
│── CNN_Digit_Classifier.ipynb
│── README.md
```

---

## ⚙️ Installation

1. Clone the repository:

```
git clone https://github.com/your-username/CNN-Digit-Classifier.git
cd CNN-Digit-Classifier
```

2. Install dependencies:

```
pip install tensorflow numpy matplotlib
```

3. Run the notebook:

```
jupyter notebook
```

---

## 📊 Dataset

The project uses the **MNIST dataset**, which contains:

* 28×28 grayscale images
* Digits from 0 to 9

---

## 🧠 Model Architecture

* Conv2D (32 filters) + ReLU
* MaxPooling
* Conv2D (64 filters) + ReLU
* MaxPooling
* Flatten
* Dense (128 neurons)
* Output Layer (Softmax)

---

## 📈 Results

* ✅ Training Accuracy: ~99%
* ✅ Test Accuracy: ~98–99%

---

## 🔍 Sample Output

The model predicts handwritten digits from test images with high accuracy.

---

## 🚀 Future Improvements

* Add Dropout & Batch Normalization
* Build a web app using Streamlit or Flask
* Enable real-time digit recognition using webcam
* Train on more complex datasets (CIFAR-10)

---

## 💼 Use Cases

* Handwritten digit recognition
* OCR (Optical Character Recognition) basics
* Learning CNN fundamentals

---

## 🤝 Contributing

Contributions are welcome! Feel free to fork this repo and submit a pull request.

---

## 📜 License

This project is open-source and available under the MIT License.

---

## 🙌 Acknowledgements

* MNIST Dataset
* TensorFlow & Keras Documentation

---

## ⭐ If you like this project

Give it a ⭐ on GitHub and share it!
