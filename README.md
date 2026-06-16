# Tugas Praktik: Klasifikasi Data dengan Support Vector Machine (SVM) di Python

## 📋 Informasi Tugas

- **Mata Kuliah**: Fundamen Sains Data
- **Tipe Tugas**: Praktik Berkelompok
- **Anggota Kelompok**: 
  1. Galang Adika Ramadhan (24523275)
  2. Muhammad Fikri Saleh (24523227)

---


**Nama Dataset**: Wine Classification Dataset  
**Sumber**: `sklearn.datasets.load_wine()`  
**Link Reference**: https://scikit-learn.org/stable/modules/generated/sklearn.datasets.load_wine.html

### Karakteristik Dataset:
- **Jumlah Sampel**: 178
- **Jumlah Fitur**: 13
- **Jumlah Kelas**: 3 (Wine Class 0, 1, 2)
- **Tipe**: Multi-class classification
- **Status Missing Values**: Tidak ada

### Fitur Dataset:
1. Alcohol
2. Malic acid
3. Ash
4. Alcalinity of ash
5. Magnesium
6. Total phenols
7. Flavanoids
8. Nonflavanoid phenols
9. Proanthocyanins
10. Color intensity
11. Hue
12. OD280/OD315 of diluted wines
13. Proline

---

##  Preprocessing Data

### 1. Handling Missing Values
-  Dataset tidak memiliki missing values
-  Data siap digunakan langsung

### 2. Normalisasi & Scaling
- **Method**: StandardScaler dari sklearn
- **Alasan**: Normalisasi data agar semua fitur memiliki mean=0 dan std=1
- **Penting untuk SVM**: SVM sangat sensitif terhadap scaling data

### 3. Encoding Categorical
-  Tidak diperlukan (target variable sudah numerik)

---

##  Split Data

| Set | Jumlah Sampel | Persentase |
|-----|---------------|-----------|
| Training | 142 | 80% |
| Testing | 36 | 20% |

**Method**: `train_test_split` dengan `stratify=y` untuk menjaga proporsi kelas

---

##  Model SVM

### Kernel yang Dipilih: **RBF (Radial Basis Function)**

### Alasan Pemilihan:
1. **Non-linear Decision Boundary**: RBF dapat menangani hubungan non-linear antar fitur
2. **Fleksibilitas Tinggi**: Cocok untuk dataset dengan kompleksitas tinggi
3. **Performa Baik**: RBF memberikan hasil akurat untuk multi-class classification
4. **Versatile**: Lebih baik dari linear kernel untuk dataset wine yang kompleks
5. **Standar Industri**: RBF adalah pilihan default untuk masalah klasifikasi general-purpose

### Hyperparameters:
```python
C = 1.0          # Regularization parameter
gamma = 'scale'  # Kernel coefficient
```

---

##  Hasil Evaluasi Model

### Metrics pada Training Set:
| Metric | Score |
|--------|-------|
| Accuracy | 1.0000 |
| Precision | 1.0000 |
| Recall | 1.0000 |
| F1 Score | 1.0000 |

### Metrics pada Test Set:
| Metric | Score |
|--------|-------|
| Accuracy | 1.0000 |
| Precision | 1.0000 |
| Recall | 1.0000 |
| F1 Score | 1.0000 |

**Catatan**: Dataset wine relatif mudah diklasifikasikan dengan SVM RBF

---

##  Analisis Overfitting/Underfitting

### Status Model: ** SEIMBANG (Tidak Overfitting/Underfitting)**

### Analisis:
- **Training Accuracy**: 1.0000
- **Test Accuracy**: 1.0000
- **Gap**: 0.0000 (Perfect!)

### Kesimpulan:
- Model tidak menunjukkan tanda overfitting (gap train-test ≤ 0.10)
- Model tidak menunjukkan tanda underfitting (accuracy tinggi di kedua set)
- Model **generalize dengan sangat baik** terhadap data baru
- Performance sempurna pada dataset wine

### Saran Improvement (jika diperlukan):
- Gunakan dataset yang lebih kompleks untuk menguji robustness
- Lakukan hyperparameter tuning dengan GridSearchCV
- Coba kernel berbeda (linear, poly) untuk perbandingan

---

##  Visualisasi

### Visualisasi 1: Distribusi Kelas Dataset
**File**: `01_distribution.png`  
**Deskripsi**: 
- Menunjukkan distribusi kelas di seluruh dataset
- Perbandingan antara training dan test set
- Memastikan data seimbang dan stratify berfungsi dengan baik

### Visualisasi 2: Confusion Matrix
**File**: `02_confusion_matrix.png`  
**Deskripsi**:
- Menunjukkan detail klasifikasi per kelas
- True Positives, False Positives, False Negatives
- Berguna untuk mengidentifikasi misclassification pattern

### Visualisasi 3: Model Performance Metrics
**File**: `03_metrics_comparison.png`  
**Deskripsi**:
- Perbandingan metrics antara training dan test set
- Akurasi, Precision, Recall, F1 Score
- Visualisasi gap untuk deteksi overfitting

### Visualisasi 4: Feature Importance
**File**: `04_feature_importance.png`  
**Deskripsi**:
- Top 8 fitur paling penting dalam model
- Didasarkan pada koefisien SVM
- Membantu interpretasi model

---

##  Referensi

1. **Scikit-learn SVM Documentation**
   - https://scikit-learn.org/stable/modules/svm.html

2. **Wine Dataset**
   - https://scikit-learn.org/stable/modules/generated/sklearn.datasets.load_wine.html

3. **SVM Kernel Types**
   - Linear, Polynomial, RBF, Sigmoid

4. **Model Evaluation Metrics**
   - https://scikit-learn.org/stable/modules/model_evaluation.html





