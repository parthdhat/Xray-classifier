

#  Medical Chest X-Ray Disease Classifier (Deep Learning + Grad-CAM Explainability)

This project builds an **AI-powered Medical Image Classifier** that detects:

* **COVID-19**
* **Pneumonia**
* **Normal Chest X-Rays**

It uses **EfficientNet-B0 (Transfer Learning)** for classification and **Grad-CAM** to provide medical explainability by highlighting lung infection regions.

⚠️ **Disclaimer:**
This model is strictly for **educational & research purposes only** and must **not** be used for clinical diagnosis.

---

## 🚀 Project Highlights

* ✔️ Built using **PyTorch**
* ✔️ **Transfer Learning with EfficientNet-B0**
* ✔️ **Model Explainability with Grad-CAM**
* ✔️ **~92–98% Accuracy** depending on dataset split
* ✔️ Professionally structured ML project
* ✔️ Ready for Resume + GitHub showcase

---

## 📂 Project Structure

```
medical-xray-classifier/
 ├── notebooks/
 │    ├── 01_exploration.ipynb
 │    ├── 02_training.ipynb
 │    └── 03_gradcam.ipynb
 ├── src/
 │    ├── dataset.py
 │    └── model.py
 ├── requirements.txt
 ├── README.md
 └── .gitignore
```

---

## 🧠 Dataset

This project uses the **Curated COVID-19 Chest X-Ray Dataset**.

Download from:
[https://www.kaggle.com/datasets/anasmohammedtahir/covidqu-chest-xray-dataset](https://www.kaggle.com/datasets/anasmohammedtahir/covidqu-chest-xray-dataset)

```
data/
 └── curated-covid-cxr/
      ├── train/
      │    ├── covid19
      │    ├── pneumonia
      │    └── normal
      ├── val/
      └── test/
```

📌 Dataset is **not included** in the repository due to size & licensing.

---

## 🧪 Model Training

Training was performed in **Google Colab (GPU)** using EfficientNet-B0:

### Key Training Concepts

* Transfer Learning
* Image Augmentation
* Cross-Entropy Loss
* Adam Optimizer
* Learning Rate Scheduler
* Early Stopping
* Mixed Precision Training (AMP)

📓 Check training notebook:

```
02_training.ipynb
```

---

## 🎯 Results

* **Validation Accuracy:** ~92–98%
* **Test Accuracy:** ~95–98% (varies by split)
* Stable generalization
* No overfitting due to early stopping + scheduler

---

## 🔍 Explainability — Grad-CAM

Grad-CAM generates heatmaps showing which lung regions influenced predictions.

📓 Notebook:

```
03_gradcam.ipynb
```

Example Heatmap Output:

* Left: Original X-Ray
* Right: AI Attention Region Highlight

*(Add screenshot if you want, optional)*

---

## 🏗️ Model Files

Model files are not uploaded due to size limits.

| File              | Purpose                     |
| ----------------- | --------------------------- |
| `best_model.pth`  | PyTorch Trained Model       |
| `xray_model.onnx` | Deployment-ready ONNX Model |

## 🛠️ Tech Stack

* Python
* PyTorch
* TorchVision
* EfficientNet
* Grad-CAM
* Google Colab (GPU)
* Matplotlib / PIL

## ▶️ Running the Project

1️⃣ Download dataset
2️⃣ Open notebooks in Google Colab
3️⃣ Set dataset path
4️⃣ Run notebooks in order:

```
01_exploration.ipynb
02_training.ipynb
03_gradcam.ipynb
```

---


## Author

**Parth Dhat**
Computer Science | NIT Warangal

---

## 📜 License

This project is open-source for learning and research.
Not allowed for medical diagnosis.

---

