# Kısa Teknik Rapor — CatBoost ve LightGBM ile Banka Müşteri Kaybı Tahmini

**Veri kaynağı:** Kullanıcı tarafından sağlanan `Churn_Modelling.csv` (10.000 kayıt, 12 sütun). Hedef `churn`: 1 = ayrılan müşteri, 0 = kalan müşteri. Pozitif sınıf oranı **%20,37** (2.037 / 10.000). `customer_id` modelden çıkarılmış; `country` ve `gender` kategorik özellik olarak işlenmiştir. Eksik değer gözlenmemiştir.

## Deney yöntemi

- `random_state = 42` ile, sınıf oranları korunarak **7.000 eğitim / 1.500 doğrulama / 1.500 test** ayrımı yapılmıştır.
- CatBoost ve LightGBM için **ikişer hiperparametre yapılandırması** denenmiştir. Kategorik değişkenler her algoritmanın yerel desteğiyle işlenmiştir.
- Karar eşiği 0,20–0,80 aralığında 0,01 adım ile **yalnızca doğrulama** kümesinde F1-score'u maksimize edecek biçimde seçilmiştir. Eşik seçimi test kümesinde yapılmamıştır.
- Her model ailesinin en iyi ayarı doğrulama F1'ine göre seçilmiştir; iki seçilmiş model test kümesinde bir kez raporlanmıştır.
- **Not:** Bu rapordaki skorlar iki modelin gerçekten çalıştırılmasıyla ölçülmüştür. MLflow kayıtları ve arayüz ekran görüntüsü, Notebook MLflow kurulu bir ortamda çalıştırıldığında oluşturulacaktır; bu çalışma ortamında MLflow paketi kurulu olmadığı için henüz oluşmamıştır.

## Sonuçlar (bağımsız test kümesi)

| Model | En iyi doğrulama yapılandırması | Eşik | Accuracy | F1 (churn=1) | Precision | Recall | ROC-AUC | PR-AUC |
|---|---|---:|---:|---:|---:|---:|---:|---:|
| CatBoost | CB_depth4 | 0.36 | 0.8473 | 0.6164 | 0.6323 | 0.6013 | 0.8647 | 0.7014 |
| LightGBM | LGB_leaves15 | 0.32 | 0.8240 | 0.5901 | 0.5621 | 0.6209 | 0.8534 | 0.6823 |

**Test karışıklık matrisleri** (`[[TN,FP],[FN,TP]]`): CatBoost **[[1087, 107], [122, 184]]**; LightGBM **[[1046, 148], [116, 190]]**.

**Doğrulama F1:** CatBoost 0.6551; LightGBM 0.6383.

## Değerlendirme ve model seçimi

**CatBoost**, doğrulama F1'inde ve bağımsız testte hem F1 hem Accuracy açısından daha iyi performans göstermiştir; bu nedenle bu deneyin tercih edilen modelidir. Test F1 farkı yaklaşık **0.0264** (2,64 yüzde puan) ve Accuracy farkı **2.33** yüzde puandır. LightGBM, churn müşterilerini yakalama (Recall) bakımından daha yüksek sonuca ulaşmıştır (0.6209 > 0.6013); yanlış negatiflerin maliyeti çok yüksekse bu fark ayrıca değerlendirilmelidir.

**Eşik etkisi:** 0,50 sabit eşikte CatBoost F1 = 0.5749, LightGBM F1 = 0.5770. Doğrulama üzerinde seçilen eşikler, testte F1'i yükseltirken bazı yanlış pozitifler ve Accuracy kaybı yaratmıştır. Bu nedenle tek başına Accuracy ile seçim yapılmamalıdır.

## Sınırlılıklar

Bu bir sınıf içi deneydir; tek bir veri bölünmesi yapılmış, müşteri kaybı maliyetleri verilmemiştir. Test metrikleri sonlu örnekleme bağlıdır; küçük farkların istatistiksel anlamlılığı kanıtlanmamıştır. Gerçek bankacılık uygulamasında zaman temelli dış doğrulama, olasılık kalibrasyonu, maliyet duyarlı eşik seçimi ve model izleme gerekir. Model performansı müşteri gruplarına göre ayrıca değerlendirilebilir.

## Yeniden üretilebilirlik

Notebook'ta kurulum, veri kontrolleri, dört model denemesi, MLflow parametre/metrik kayıtları, test değerlendirmesi, grafik üretimi, kısa teknik rapor ve Playwright ile MLflow deney tablosu ekran görüntüsü alma kodu vardır. `Shift+Enter` ile hücreler sırayla çalıştırılmalıdır. **Gerçek MLflow UI ekran görüntüsü üretmek için `mlflow` kurulu ve arayüz yerelde çalışır durumda olmalıdır.**
