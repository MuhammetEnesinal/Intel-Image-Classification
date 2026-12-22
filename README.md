# Intel Image Classification — CNN

> 🌐 [English](#english) · [Türkçe](#türkçe)

A deep learning project that classifies natural scene images into 6 classes
using a CNN built from scratch in PyTorch.

---

## English

### Classes

`buildings` · `forest` · `glacier` · `mountain` · `sea` · `street`

### Dataset

[Intel Image Classification (Kaggle)](https://www.kaggle.com/datasets/puneet6060/intel-image-classification)

- ~14,000 training, ~3,000 test, ~7,300 unlabeled prediction images
- Downloaded automatically via `kagglehub`

### Model

A CNN built from scratch:

- 2 convolution blocks (each: 2× Conv2d + ReLU + MaxPool)
- Input size: 128×128
- Optimizer: Adam (lr=0.001), CrossEntropyLoss, 10 epochs

### Results

- **Test accuracy: 83.8%**
- Best class: **forest** (F1 = 0.97)
- Weakest class: **mountain** (F1 = 0.74) — confused with glacier
- Train 85.9% / Test 83.8% → no significant overfitting

### Installation

```bash
pip install -r requirements.txt
```

Then download the dataset from Kaggle and run `IntelClassifier.ipynb`.

### Project Structure

```
intel-image-classification/
├── IntelClassifier.ipynb
├── requirements.txt
├── README.md
└── .gitignore
```

---

## Türkçe

### Sınıflar

`buildings` · `forest` · `glacier` · `mountain` · `sea` · `street`

### Veri Seti

[Intel Image Classification (Kaggle)](https://www.kaggle.com/datasets/puneet6060/intel-image-classification)

- ~14.000 eğitim, ~3.000 test, ~7.300 etiketsiz tahmin görüntüsü
- `kagglehub` ile otomatik indirilir

### Model

Sıfırdan yazılmış CNN:

- 2 konvolüsyon bloğu (her blok: 2× Conv2d + ReLU + MaxPool)
- Girdi boyutu: 128×128
- Optimizasyon: Adam (lr=0.001), CrossEntropyLoss, 10 epoch

### Sonuçlar

- **Test doğruluğu: %83,8**
- En iyi sınıf: **forest** (F1 = %97)
- En zayıf sınıf: **mountain** (F1 = %74) — glacier ile karışıyor
- Train %85,9 / Test %83,8 → belirgin overfitting yok

### Kurulum

```bash
pip install -r requirements.txt
```

Ardından veri setini Kaggle'dan indirin ve `IntelClassifier.ipynb`'yi çalıştırın.

### Dosya Yapısı

```
intel-image-classification/
├── IntelClassifier.ipynb
├── requirements.txt
├── README.md
└── .gitignore
```
