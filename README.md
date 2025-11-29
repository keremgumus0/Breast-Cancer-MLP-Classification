# Breast Cancer Classification with MLP & XAI (SHAP)

Bu proje, Üsküdar Üniversitesi Yapay Sinir Ağları dersi Ara Sınav ödevi kapsamında hazırlanmıştır.

## Proje Özeti
Bu çalışmada, **Breast Cancer Wisconsin** veri seti kullanılarak iyi huylu (benign) ve kötü huylu (malignant) tümörlerin sınıflandırılması amaçlanmıştır. Çok Katmanlı Algılayıcı (MLP) modelleri kurulmuş, Optuna ile hiperparametre optimizasyonu yapılmış ve SHAP kütüphanesi ile model kararları açıklanmıştır.

## Kullanılan Teknolojiler
- **Python**: Scikit-learn, Pandas, NumPy, Matplotlib, Seaborn
- **Modelleme**: MLPClassifier (Yapay Sinir Ağları)
- **Optimizasyon**: Optuna (150 deneme ile en iyi parametreler bulundu)
- **XAI (Açıklanabilir Yapay Zeka)**: SHAP (SHapley Additive exPlanations)

## Sonuçlar
- **Manuel Model Başarısı:** %96.5 Accuracy
- **Optuna Optimize Model Başarısı:** %98.2 Accuracy
- **Recall (Duyarlılık):** 0.98 (Kanser vakalarını tespit etme başarısı çok yüksek)

## Dosya İçeriği
- `*.ipynb`: Tüm Python kodlarını ve grafikleri içeren Jupyter Notebook dosyası.
- `*.docx`: Detaylı proje raporu ve yorumlar.

---
**Öğrenci:** İbrahim Kerem Gümüş
**Ders:** Yapay Sinir Ağları
