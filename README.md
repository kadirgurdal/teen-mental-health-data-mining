[English](README.en.md)

# Gençlerde Ruh Sağlığı ve Sosyal Medya - Depresyon Sınıflandırması

İstanbul Nişantaşı Üniversitesi Yönetim Bilişim Sistemleri bölümü Veri Madenciliği dersi için 6 kişilik grup projesi olarak hazırladığımız sınıflandırma çalışması.

Çalışmada 13-19 yaş grubundaki gençlerin sosyal medya kullanımı, uyku süresi, akademik performans ve stres/kaygı gibi değişkenlerine bakarak depresyon riskini (`0`: yok, `1`: var) tahmin etmeye çalıştık.

## Dosyalar

- `analiz.Rmd`: Tüm veri ön işleme, görselleştirme ve modelleme kodları (R Markdown)
- `index.html`: Kodların ve grafiklerin çıktılarını içeren HTML raporu

## Veri Seti

Kaggle üzerindeki [Teen Mental Health & Social Media Dataset](https://www.kaggle.com/datasets/algozee/teenager-menthal-healy) veri setini kullandık.

- 1200 gözlem, 13 değişken
- Hedef değişken (`depression_label`) dağılımı oldukça dengesiz: %97.4 negatif, %2.6 pozitif (31 kişi)

## Yapılan İşlemler

R ve R Studio üzerinde şu adımları izledik (`tidyverse`, `caret`, `e1071`, `corrplot`, `ROSE`):

- Değişken dağılımları ve korelasyonlar için grafikler (bar chart, boxplot, histogram, corrplot)
- Eksik değer, aykırı değer (IQR) ve tutarsızlık kontrolleri
- %70 eğitim / %30 test ayrımı
- Sınıf dengesizliği için sadece eğitim setine ROSE uygulaması
- Sayısal değişkenler için Z-score standardizasyonu (eğitim seti parametreleriyle)
- 3 farklı modelin eğitilmesi ve test edilmesi: Lojistik Regresyon, SVM (RBF) ve KNN (`k = 5`)

## Test Seti Sonuçları

Veri setindeki sınıf dengesizliği yüzünden sadece Accuracy değerine değil, F1 skoru ve Recall (duyarlılık) sonuçlarına odaklandık:

| Model | Doğruluk | Kesinlik | Duyarlılık | F1 Skoru | Özgüllük |
| :--- | :---: | :---: | :---: | :---: | :---: |
| Lojistik Regresyon | 0.9387 | 0.2759 | 0.8889 | 0.4211 | 0.9400 |
| SVM (RBF) | 0.9387 | 0.2903 | 1.0000 | 0.4500 | 0.9371 |
| KNN (k=5) | 0.8524 | 0.1452 | 1.0000 | 0.2535 | 0.8486 |

F1 skoruna göre en iyi sonucu SVM (RBF) verdi. Ancak pozitif sınıf sayısı çok az (31 gözlem) olduğu için bu modeller klinik bir teşhis aracı olarak değil, yalnızca eğitim amaçlı bir analiz çalışması olarak değerlendirilmelidir.

## Çalıştırma

1. Veri setini Kaggle'dan indirip `Teen_Mental_Health_Dataset.csv` adıyla `analiz.Rmd` ile aynı klasöre koyun.
2. `analiz.Rmd` dosyasını R Studio ile açıp Knit alın (eksik paketler ilk çalıştırmada otomatik yüklenir).
