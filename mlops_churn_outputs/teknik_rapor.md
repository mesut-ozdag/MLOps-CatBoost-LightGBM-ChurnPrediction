# Kısa Teknik Rapor: MLOps Churn Deneyi

**Veri:** Churn_Modelling.csv; 10.000 müşteri; churn=1 oranı %20.37.
**Tasarım:** 7.000 eğitim / 1.500 doğrulama / 1.500 test; random_state=42;
müşteri ID'si çıkarılmış; kategorik değişkenler modelin yerel desteğiyle işlenmiştir.
**Deney:** Her algoritmada iki yapılandırma, doğrulama F1'e dayalı seçim;
karar eşiği de yalnızca doğrulama verisinde optimize edilmiştir.

| Model | Eşik | Accuracy | F1 | Precision | Recall | ROC-AUC |
|---|---:|---:|---:|---:|---:|---:|
| CatBoost | 0.39 | 0.8480 | 0.6055 | 0.6434 | 0.5719 | 0.8640 |
| LightGBM | 0.32 | 0.8240 | 0.5901 | 0.5621 | 0.6209 | 0.8534 |

**Seçilen model: CatBoost** (doğrulama F1'e göre). Testte F1=0.6055
ve Accuracy=0.8480; LightGBM için F1=0.5901
ve Accuracy=0.8240. CatBoost bu ölçütlerde daha iyi sonuç vermiştir.
Ancak diğer modelin Recall avantajı ve yanlış pozitiflerin iş maliyeti de kararda önemlidir.

**Sınırlılıklar:** Tek veri bölünmesi, bilinmeyen gerçek müşteri kaybı maliyetleri;
zamansal dış doğrulama ve istatistiksel belirsizlik analizi yapılmamıştır.
Üretim ortamı için veri kayması, model izleme ve periyodik yeniden değerlendirme önerilir.
