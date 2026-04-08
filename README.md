# 🧠 Image Classification using Pre-trained Keras Model (ResNet50) + Flask Deployment

## 🚀 Overview

This project demonstrates how to leverage a **pre-trained deep learning model (ResNet50)** from TensorFlow/Keras to perform **image classification**, and then deploy the model as a **web application using Flask**.

It highlights the full pipeline:

* Load a pre-trained CNN model
* Perform inference on input images
* Decode predictions into human-readable labels
* Deploy the model via a simple web interface

---

## 🎯 Objectives

* Understand how to use **pre-trained models in TensorFlow/Keras**
* Perform **image classification using ResNet50**
* Learn how to **decode ImageNet predictions**
* Build a **Flask-based web app** for real-world usage
* Bridge the gap between **model development and deployment**

---

## 🧰 Tech Stack

* **Python**
* **TensorFlow 2 / Keras**
* **Flask**
* **NumPy**
* **Pillow (PIL)**

---

## 🧠 Model Used

* **ResNet50 (Pre-trained on ImageNet)**
* Imported via:

```python
from tensorflow.keras.applications.resnet50 import ResNet50
```

---

## 📌 How It Works

### 1. Load Pre-trained Model

```python
model = ResNet50(weights='imagenet')
```

### 2. Preprocess Input Image

* Resize to **224x224**
* Convert to array
* Apply preprocessing

### 3. Predict

```python
preds = model.predict(x)
```

### 4. Decode Predictions

```python
from tensorflow.keras.applications.resnet50 import decode_predictions
print('Predicted:', decode_predictions(preds, top=3)[0])
```

---

## 📊 Sample Output

```
Downloading data from https://storage.googleapis.com/download.tensorflow.org/data/imagenet_class_index.json

Predicted:
[
 ('n02129165', 'lion', 0.9998622),
 ('n02480495', 'orangutan', 5.4318287e-05),
 ('n02112137', 'chow', 3.374549e-05)
]
```

---

## 🌐 Flask Web App Deployment

### Features:

* Upload an image via browser
* Model processes the image
* Returns top-3 predictions

### Basic Flow:

1. User uploads image
2. Flask receives file
3. Image is preprocessed
4. Model predicts
5. Results displayed on UI

---

## 🧪 Project Structure

```
image-classification-flask/
│
├── app.py                  # Flask app
├── model.py                # Model loading & prediction logic
├── templates/
│   └── index.html          # Frontend UI
├── static/
│   └── uploads/            # Uploaded images
├── requirements.txt
└── README.md
```

---

## ⚙️ Installation & Setup

### 1. Clone Repository

```bash
git clone https://github.com/your-username/image-classification-flask.git
cd image-classification-flask
```

### 2. Install Dependencies

```bash
pip install -r requirements.txt
```

### 3. Run Flask App

```bash
python app.py
```

### 4. Open Browser

```
http://127.0.0.1:5000/
```

---

## 📸 Example Workflow

1. Upload an image (e.g., lion 🦁)
2. Model processes it
3. Output:

   * Lion (99.98%)
   * Orangutan
   * Chow

---

## 💡 Real-World Applications

* Image search engines (Google Images)
* E-commerce (Amazon, Flipkart)
* Face detection apps (FaceApp)
* Autonomous vehicles
* Medical imaging

---

## 🧠 Skills Gained

* Deep Learning Model Usage (Transfer Learning)
* TensorFlow/Keras API mastery
* Image preprocessing techniques
* Flask backend development
* Model deployment fundamentals

---

## ⚡ Future Improvements

* Add support for multiple models (VGG16, MobileNet)
* Improve UI with React
* Deploy on cloud (AWS / GCP / Render)
* Add real-time webcam classification
* Batch image prediction

---

## 📌 Conclusion

This project provides a **complete end-to-end pipeline** from:

> Model → Prediction → Deployment

Understanding this flow is essential for building **production-ready AI systems**.

---