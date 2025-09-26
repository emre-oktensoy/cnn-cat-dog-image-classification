# Kedi ve Köpek Sınıflandırması için CNN Tabanlı Derin Öğrenme Modeli

Bu proje, Kaggle üzerindeki **"Dogs vs. Cats"** veri seti kullanılarak geliştirilen bir **evrişimli sinir ağı (CNN)** modelidir. Amacımız, bir görüntüdeki hayvanın **kedi mi yoksa köpek mi** olduğunu yüksek doğrulukla sınıflandırmaktır.

---

## 📌 Giriş

Proje kapsamında, Kaggle tarafından sağlanan **25.000 adet etiketli görüntü** (12.500 kedi, 12.500 köpek) kullanılmıştır. Veri seti tamamen dengelidir ve gerçek dünya koşullarını yansıtan çeşitli pozisyonlarda, arka planlarda ve ışık koşullarında çekilmiş görüntüler içermektedir.

Geliştirilen model:
- **4 konvolüsyon katmanı** ve **2 tam bağlı (fully connected) katmandan** oluşmaktadır.
- Eğitim sırasında **veri artırma (data augmentation)** teknikleri uygulanarak aşırı uyum (overfitting) riski minimize edilmiştir.
- Modelin karar verme süreci **Grad-CAM** yöntemi ile görselleştirilerek yorumlanabilirliği artırılmıştır.
- **Hiperparametre optimizasyonu** kapsamında 3 farklı model yapılandırması karşılaştırmalı olarak test edilmiştir.


## 📊 Metrikler ve Sonuçlar

Model, **görülmemiş test verileri üzerinde %90.72 doğruluk** (accuracy) elde etmiştir. Diğer temel metrikler:

| Metrik | Değer |
|--------|-------|
| **Test Accuracy** | %90.72 |
| **Test Precision** | %90.94 |
| **Test Recall** | %90.45 |
| **F1-Score** | 0.9070 |
| **Test Loss** | 0.2237 |

### 🔍 Karşılaştırmalı Analiz
- **İlk Model (4 Conv + 2 FC)**: **%90.72 test accuracy** ile en iyi performansı gösterdi.
- **Basit Model (2 Conv)**: %77.12 doğruluk → öğrenme kapasitesi yetersiz.
- **Kompleks Model (3 Conv + düşük LR)**: %76.35 doğruluk → verimsiz ve yavaş.
- **RMSProp Model**: %85.41 doğruluk → iyi ama İlk Model’den %5+ daha düşük.
  
> ✅ **Nihai karar**: İlk model, **en yüksek doğruluk**, **dengeli F1-skoru** ve **kabul edilebilir eğitim süresi** ile en iyi seçim olmuştur.

---
### 🧠 Yorumlanabilirlik
**Grad-CAM** analizleri, modelin karar verirken gözler, kulaklar, burun ve vücut yapısı gibi hayvanlara özgü bölgelere odaklandığını göstermiştir. Bu, modelin anlamlı ve mantıklı kararlar verdiğini kanıtlamaktadır.

---

## 🛠️ Teknik Detaylar

- **Framework**: TensorFlow 2.x / Keras
- **Giriş Boyutu**: 224×224×3
- **Data Augmentation**: Döndürme, kaydırma, yakınlaştırma, yatay çevirme
- **Regularization**: Batch Normalization, Dropout (0.25–0.5)
- **Optimizer**: Adam (learning_rate=0.001)
- **Loss Function**: Binary Crossentropy
- **Callback’ler**: EarlyStopping, ReduceLROnPlateau

Tüm teknik açıklamalar ve kod yorumları, Jupyter Notebook hücrelerinde **Markdown formatında** detaylı şekilde sunulmuştur.

---

## 🚀 Ekler (Gelecek Çalışmalar)

Bu proje şu anda **temel bir sınıflandırma modeli** olarak tamamlanmıştır. Ancak ileride aşağıdaki geliştirmeler yapılabilir:

- **Web Arayüzü**: Streamlit veya Flask ile interaktif bir kullanıcı arayüzü geliştirilerek model canlı olarak kullanılabilir hale getirilebilir.
- **Gerçek Zamanlı Sınıflandırma**: Mobil uygulama veya kamera entegrasyonu ile gerçek zamanlı kedi/köpek tespiti yapılabilir.
---

## Linkler

https://www.kaggle.com/code/emreoktensoy/cat-dog-image-classification-cnn
