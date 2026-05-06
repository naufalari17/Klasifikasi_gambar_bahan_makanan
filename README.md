# 🍜 Food Image Classification using CNN (MobileNetV2)

Proyek ini bertujuan untuk melakukan klasifikasi gambar bahan makanan menggunakan pendekatan **Deep Learning (Transfer Learning)** dengan arsitektur **MobileNetV2**.

Model dilatih untuk mengenali berbagai jenis bahan makanan seperti bawang, cabai, tomat, dan lainnya.

---

## 📌 Dataset

Dataset berisi gambar bahan makanan dengan beberapa kelas:

1. Daging Ayam
2. Tempe
3. Bawang Putih
4. Tomat
5. Telur
6. Tahu
7. Cabai
8. Bawang Merah

Dataset telah dibagi menjadi:

* Train (80%)
* Validation (10%)
* Test (10%)

---

## 🧠 Model Architecture

Model menggunakan pendekatan **Transfer Learning**:

* Base Model: MobileNetV2 (pretrained ImageNet)
* Fine-Tuning: Partial unfreeze (50 layer terakhir)
* Custom Layers:

  * GlobalAveragePooling2D
  * Dense + ReLU
  * Dropout (regularisasi)

---

## ⚙️ Training Configuration

* Optimizer: Adam
* Learning Rate:

  * Baseline: 1e-3
  * Fine-tuning: 1e-5
* Loss Function: Categorical Crossentropy
* Epoch:

  * Baseline: 20
  * Fine-tuning: +10 epoch

---

## 📊 Evaluation Results

Model dievaluasi menggunakan:

* Accuracy
* Precision
* Recall
* F1-Score
* Confusion Matrix

📌 Contoh hasil:

* Accuracy: ~87%
* Model menunjukkan performa yang baik pada sebagian besar kelas

---

## 🔍 Model Analysis

Selain evaluasi standar, dilakukan juga analisis lanjutan:

* Confusion Matrix
* Classification Report (CSV)
* Confidence Analysis:

  * Rata-rata confidence per kelas
  * Confidence keseluruhan
  * Confidence hanya untuk prediksi benar

---


## Output

Model menghasilkan:

* Prediksi kelas
* Confidence score (%)
* Visualisasi hasil klasifikasi

---

## Highlights

* Transfer Learning (MobileNetV2)
* Fine-tuning model
* Data augmentation
* Evaluasi lengkap (precision, recall, F1-score)
* Analisis confidence per kelas
* Visualisasi confusion matrix

---

## Future Work

* Deploy model menggunakan Streamlit
* Menambahkan Grad-CAM (visualisasi area perhatian model)
* Hyperparameter tuning lebih lanjut

---



---
