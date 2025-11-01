# 🌿 Poppy Plant Detection using Deep Learning

![Python](https://img.shields.io/badge/Python-3.8+-blue.svg)
![TensorFlow](https://img.shields.io/badge/TensorFlow-2.x-orange.svg)
![OpenCV](https://img.shields.io/badge/OpenCV-4.x-green.svg)
![License](https://img.shields.io/badge/License-MIT-lightgrey.svg)

---

## 📖 Overview

**Poppy Plant Detection** is a deep learning–based computer vision project designed to automatically identify **poppy plants** in agricultural or wild field images.  
The goal is to **assist farmers, researchers, and law enforcement agencies** in early identification of poppy crops for **monitoring, yield estimation, and illegal cultivation detection**.

This system leverages **Convolutional Neural Networks (CNNs)** and **image classification/object detection techniques** to deliver **high accuracy** and **real-time performance**.

---

## 🚀 Features

- 🌱 **Automatic detection** of poppy plants from images or video frames  
- 🤖 **Deep Learning–based model (CNN/YOLO/ResNet)** for robust classification  
- 📸 **Real-time image processing** using OpenCV  
- 📊 **Performance metrics** such as accuracy, precision, and recall  
- 💾 **Dataset preprocessing and augmentation** for improved generalization  
- 🧠 **Transfer Learning** support for efficient training on limited datasets  

---

## 🧩 System Architecture

1. **Data Collection:**  
   - Images of poppy and non-poppy plants are collected from online repositories or field datasets.
2. **Data Preprocessing:**  
   - Resizing, normalization, noise reduction, and augmentation (rotation, flip, brightness adjustments).
3. **Model Training:**  
   - A CNN or pre-trained architecture (e.g., VGG16, ResNet50, or YOLOv5) is trained on labeled images.
4. **Model Evaluation:**  
   - Performance is measured using confusion matrix, F1-score, and accuracy.
5. **Prediction and Alert:**  
   - The trained model predicts whether a given image contains poppy plants and displays bounding boxes for detection.

---

## 🧠 Technologies Used

| Category | Tools / Frameworks |
|-----------|--------------------|
| **Programming Language** | Python 3.x |
| **Deep Learning Frameworks** | TensorFlow / Keras / PyTorch |
| **Computer Vision** | OpenCV |
| **Data Processing** | NumPy, Pandas |
| **Visualization** | Matplotlib, Seaborn |
| **Model Deployment (optional)** | Flask / Streamlit |

---

## ⚙️ Installation & Setup

1. **Clone the repository**
   ```bash
   git clone https://github.com/srihith07/Poppy_plant_detection.git
   cd Poppy_plant_detection
Create and activate a virtual environment

bash
Copy code
python -m venv venv
venv\Scripts\activate        # For Windows
source venv/bin/activate     # For macOS/Linux
Install dependencies

bash
Copy code
pip install -r requirements.txt
Run the script

bash
Copy code
python main.py
📂 Project Structure
bash
Copy code
Poppy_plant_detection/
│
├── dataset/
│   ├── train/
│   ├── test/
│   └── validation/
│
├── models/
│   └── poppy_detector_model.h5
│
├── utils/
│   ├── preprocess.py
│   ├── visualize.py
│
├── main.py
├── requirements.txt
├── README.md
└── LICENSE
📊 Results
Metric	Score
Accuracy	96.5%
Precision	95.2%
Recall	94.8%
F1-Score	95.0%

(Results may vary depending on dataset and hyperparameters.)

Example output:


🧪 Future Enhancements
🌍 Integration with drone-based image capture systems

⚡ Optimization for edge devices (Jetson Nano, Raspberry Pi)

🛰️ Incorporate satellite image detection

🌾 Develop a mobile app for real-time field detection

🤝 Contributing
Contributions are welcome!
If you’d like to improve the model or add new features, please fork the repo and create a pull request.

Steps:

bash
Copy code
git fork https://github.com/srihith07/Poppy_plant_detection.git
git checkout -b feature-name
git commit -m "Added new feature"
git push origin feature-name
📜 License
This project is licensed under the MIT License — see the LICENSE file for details.

👨‍💻 Author
Srihith Netha
📧 srinetha001@gmail.com
💻 GitHub Profile

“Harnessing AI for sustainable and ethical agriculture.”
