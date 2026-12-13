# NeuroLung: Göğüs Röntgeninden Hastalık Sınıflandırma

İstanbul Topkapı Üniversitesi, FET312 Derin Öğrenme dersi ekip projesi.

Göğüs röntgenleri dört sınıfa ayrılıyor: COVID-19, viral zatürre, akciğer opaklığı, normal.

## Benim bölümüm
Bu depoda ekip projesinin bana ait iki modeli var:

- `ResNet18.ipynb`: temel model
- `DenseNet121.ipynb`: ileri model

İkisi de PyTorch ile transfer öğrenme kullanılarak eğitildi.

## Veri seti
[COVID-19 Radiography Database](https://www.kaggle.com/datasets/tawsifurrahman/covid19-radiography-database). Veri seti bu depoda yer almıyor.

## Nasıl çalıştırılır
1. Dosyayı Google Colab'da aç ve GPU seç.
2. Kaggle hesabından aldığın `kaggle.json` dosyasını istendiğinde yükle. Bu dosyayı depoya ekleme.
3. Hücreleri sırayla çalıştır.

## Bilinen sorun
Kod veri klasörünün tamamını okuduğu için akciğer maskeleri de eğitime ve teste giriyor. Bu yüzden elde edilen doğruluk değerleri güvenilir değil.

## Ekip
Ecren Nazlı Kırnapçı, Selen Erler, Sudenaz Susam, Mehmet Emin Su

Projenin tamamı: https://github.com/mehmeteminsu/FET312_NeuroLung_Project
