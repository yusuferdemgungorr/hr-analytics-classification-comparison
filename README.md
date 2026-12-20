# HR Analytics — Sınıflandırma Algoritmalarının Karşılaştırılması

Veri Madenciliğine Giriş final projesi. Çalışma, veri bilimi alanındaki adayların iş değiştirme niyetini (`target=1`) tahmin etmek üzere sekiz yöntemi karşılaştırır. Veri seti 19.158 kayıt ve 14 sütun içerir. [Kaggle veri seti](https://www.kaggle.com/datasets/arashnic/hr-analytics-job-change-of-data-scientists)

İnceleme, modelleme ve sonuçlar [proje notebook’unda](notebooks/01_hr_analytics_classification.ipynb) yer alır. Karşılaştırılan modeller Decision Tree, Gaussian Naive Bayes, kNN, SVM, Bagging, AdaBoost, Gradient Boosting ve XGBoost’tur.

## Proje yapısı

- [`data/raw/aug_train.csv`](data/raw/aug_train.csv) analiz ve modelleme için kullanılan veri dosyasıdır.
- [`notebooks/01_hr_analytics_classification.ipynb`](notebooks/01_hr_analytics_classification.ipynb) analiz kodlarını, açıklamaları ve kaydedilmiş sonuçları içerir.
- [`requirements.txt`](requirements.txt) Python ve Jupyter ortamında kullanılacak paket sürümlerini belirtir.

## Kurulum ve çalıştırma

Önerilen Python sürümü 3.11’dir. Anaconda Prompt’ta proje kök dizinine geçin ve şu komutları çalıştırın.

```bash
conda create -n hr-classification python=3.11 pip -y
conda activate hr-classification
python -m pip install -r requirements.txt
python -m notebook notebooks/01_hr_analytics_classification.ipynb
```

Jupyter açıldığında **Kernel → Restart Kernel and Run All Cells** komutuyla notebook’u baştan çalıştırabilirsiniz. Veri pakete dahildir. Paketlerin kurulumu tamamlandıktan sonra analiz çevrimdışı çalışabilir.

## Kullanılan araçlar

- Veri inceleme ve işleme için pandas ve NumPy, görselleştirme için Matplotlib ve Seaborn, modelleme ve değerlendirme için scikit-learn ve XGBoost kullanıldı. Notebook, Jupyter Notebook ve IPython ile çalıştırıldı.
- Notebook’un geliştirilmesinde ChatGPT/Codex desteğinden yararlanıldı.

## Yöntem

- Veri bütünlüğü ve eksik değerler incelendi. Özellik dağılımları ve hedefle ilişkileri eğitim kümesinde değerlendirildi.
- Veri %80 eğitim ve %20 test olarak tabakalı biçimde ayrıldı. Eksik değer işleme, one-hot kodlama ve gereken modellerde ölçekleme pipeline içinde yürütüldü.
- Başlangıç modelleri aynı üç katlı çapraz doğrulamayla karşılaştırıldı. Pozitif sınıf F1 ortalaması en yüksek iki model için sınırlı hiperparametre araması yapıldı. Seçilen model ayrılmış test kümesinde değerlendirildi.

## Sonuç

En yüksek başlangıç CV F1 değerlerini Bagging (0,6268) ve XGBoost (0,6241) aldı. Ayar aramasından sonra CV F1 değeri 0,6302 olan Bagging seçildi. Aşağıdaki metrikler 3.832 test kaydından hesaplandı.

| Model | Accuracy | Precision | Recall | F1 | ROC-AUC | Average Precision |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| Bagging | 0,7951 | 0,5655 | 0,7686 | 0,6516 | 0,8179 | 0,5514 |

Şirket ve aday bilgilerinde eksikler vardır. Test kayıtlarının %0,73’ü eğitimde görülen özellik profilleriyle örtüşür ve bu durum metrikleri bir miktar iyimser kılabilir. Hedef değişken iş değiştirme niyetini temsil eder. Bulguların başka aday gruplarına genellenebilirliği bu çalışmada ölçülmemiştir.
