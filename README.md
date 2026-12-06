# 🦊 Image Classification using CNN

This is a deep learning project built using **TensorFlow** and **Streamlit**, designed to classify images from the **CIFAR-10 dataset** into one of 10 categories such as airplanes, cars, birds, cats, and more.  

This project demonstrates training a **Convolutional Neural Network** and deploying it as a **web app** using Streamlit.

You can access the live demo here:
 👉 [**CIFAR-10 Image Classifier**](https://shadowfox-image-classifier.streamlit.app/) 

## 🚀 Features

- CNN model trained on the CIFAR-10 dataset  
- Includes a training notebook; evaluation depends on its data split and environment
- Interactive Streamlit web app for real-time image prediction  
- Clean and minimal UI  
- Deployed via **Streamlit Cloud**

---

## 🧠 Dataset

We use the **CIFAR-10** dataset, which contains:
- **60,000** 32x32 color images  
- **10 classes** with **6,000 images per class**  
- Classes: airplane, automobile, bird, cat, deer, dog, frog, horse, ship, truck  

---

## 🧩 Model Architecture

A simple CNN built using TensorFlow/Keras:
- Convolutional layers with ReLU activation  
- MaxPooling layers  
- Dropout for regularization  
- Fully connected Dense layers  
- Softmax output layer for classification  

Trained using **Adam optimizer** and **categorical cross-entropy loss**.

---

## 📁 Project Structure

ImageClassifier/

│

├── app.py # Streamlit app file

├── cifar10_cnn_model.h5 # Required inference model

├── requirements.txt # Dependencies for deployment

├── Image_Tagging_using_TensorFlow.ipynb # Training notebook

├── README.md # Project documentation

└── sample_images/ # Example images (optional)

---

## ⚙️ Installation & Setup (Run Locally)


Clone the repository:
```bash
git clone https://github.com/ShreySharma15/ImageClassifier.git
cd ImageClassifier
```
   
Install the dependencies:

```bash
pip install -r requirements.txt
```

Run the Streamlit app:

```bash
streamlit run app.py
```

## 🌐 Deployment
The project is deployed using Streamlit Cloud.

---

## 📦 Requirements
- streamlit
- tensorflow
- numpy
- matplotlib
- scikit-learn

(These are listed in requirements.txt)

---

## Evaluation status

The earlier README's approximate accuracy figures have not been independently
reproduced. Run the notebook and record the split, environment and measured
results before using them as a benchmark. A low softmax confidence threshold
does not establish that an image is outside the ten supported classes.

---

## 👨‍💻 Author
Shrey Sharma


📍 SRM University, KTR Campus

🧠 AI/ML Enthusiast | Developer | Innovator


GitHub: @ShreySharma15

## Environment and data notes

Use an isolated Python environment for `pip install -r requirements.txt`.
The requirements are unpinned; TensorFlow/model compatibility is not guaranteed
across arbitrary versions. The app also imports Pillow directly, but the
requirements do not declare it explicitly; verify that your environment
provides it. Dependency pinning/declaration changes are
reserved for a separately reviewed environment update.

Inference requires `app.py` and `cifar10_cnn_model.h5`; the bundled `CIFAR-10/`
training batches are not read by the app. They remain tracked to preserve the
existing training workflow. Keep the model beside `app.py`, and load only
trusted model files. No nginx service or provider credentials are required.
