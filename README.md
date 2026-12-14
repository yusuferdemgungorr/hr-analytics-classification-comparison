# HR Analytics — Sınıflandırma Algoritmalarının Karşılaştırılması

Veri Madenciliğine Giriş final projesi. Çalışma, veri bilimi alanındaki adayların iş değiştirme niyetini (`target=1`) tahmin etmek üzere sekiz yöntemi karşılaştırır. Veri seti 19.158 kayıt ve 14 sütun içerir. [Kaggle veri seti](https://www.kaggle.com/datasets/arashnic/hr-analytics-job-change-of-data-scientists)

İnceleme, modelleme ve sonuçlar [proje notebook’unda](notebooks/01_hr_analytics_classification.ipynb) yer alır. Karşılaştırılan modeller Decision Tree, Gaussian Naive Bayes, kNN, SVM, Bagging, AdaBoost, Gradient Boosting ve XGBoost’tur.

## Kurulum ve çalıştırma

Yeni bir Conda ortamı gerekiyorsa proje dizininde şu komutu çalıştırın.

```bash
conda create -n hr-classification -c conda-forge python=3.11 pandas numpy matplotlib seaborn scikit-learn xgboost notebook
```

Veri dosyası `data/raw/aug_train.csv` yolundadır. Ortamı etkinleştirip notebook’u açın ve tüm hücreleri sırasıyla çalıştırın.

```bash
conda activate hr-classification
python -m notebook notebooks/01_hr_analytics_classification.ipynb
```

## Yöntem

- Veri bütünlüğü ve eksik değerler incelendi. Özellik dağılımları ve hedefle ilişkileri eğitim kümesinde değerlendirildi.
- Veri %80 eğitim ve %20 test olarak tabakalı biçimde ayrıldı. Eksik değer işleme, one-hot kodlama ve gereken modellerde ölçekleme pipeline içinde yürütüldü.
- Başlangıç modelleri aynı üç katlı çapraz doğrulamayla karşılaştırıldı. Pozitif sınıf F1 ortalaması en yüksek iki model için sınırlı hiperparametre araması yapıldı. Seçilen model ayrılmış test kümesinde değerlendirildi.

## Sonuç

En yüksek başlangıç CV F1 değerlerini Bagging (0,6268) ve XGBoost (0,6241) aldı. Ayar aramasından sonra CV F1 değeri 0,6302 olan Bagging seçildi. Aşağıdaki metrikler 3.832 test kaydından hesaplandı.

| Model | Accuracy | Precision | Recall | F1 | ROC-AUC | Average Precision |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| Bagging | 0,7951 | 0,5655 | 0,7686 | 0,6516 | 0,8179 | 0,5514 |

Sonuçlar Python 3.11.18, pandas 3.1.1, scikit-learn 1.9.1 ve XGBoost 3.2.0 ile doğrulandı.
