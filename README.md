# 🌱 Akıllı Sulama Sistemi (Python)

Bu proje, toprak nem oranını ölçerek sulama ihtiyacını belirleyen **basit bir akıllı sulama sistemi simülasyonudur**.  
Ölçülen veriler CSV dosyasına kaydedilir ve daha sonra analiz edilerek grafiklerle görselleştirilir.

---

## 🎯 Projenin Amacı

- Toprağın nem durumuna göre sulama ihtiyacını belirlemek  
- Günlük ölçüm verilerini kayıt altına almak  
- Toplanan verileri analiz ederek görsel çıktılar üretmek  
- Python ile temel otomasyon ve veri analizi pratiği kazanmak  

---

## ⚙️ Proje Nasıl Çalışır?

- Gün içerisinde **günde 2 kez** (sabah ve ikindi) toprak nem ölçümü yapılır  
- Nem değeri **%50’nin altındaysa sulama yapılır**  
- Ölçüm zamanı, nem oranı ve sulama durumu **CSV dosyasına kaydedilir**  
- Kayıtlı veriler analiz edilir ve **grafik olarak gösterilir**

---

## 🛠 Kullanılan Teknolojiler

- Python  
- Pandas  
- Matplotlib  
- Random  
- Time  
- OS  

---

## 📁 Proje Dosya Yapısı

sulamasistemleri/
│
├── sulamasistemleri.ipynb
├── sulama_kayitlari.csv
└── README.md

---

## ▶️ Çalıştırma

1. Gerekli kütüphaneleri yükleyin:

```bash
pip install pandas matplotlib
