# MLOps Geliştirme — CatBoost / LightGBM / MLflow

Bu klasörde kullanıcı tarafından sağlanan `Churn_Modelling.csv`, Türkçe açıklamalı Jupyter Notebook, önceden gerçek CatBoost/LightGBM çalıştırmalarıyla elde edilmiş sonuçlar ve teknik rapor bulunur.

## Çalıştırma
1. JupyterLab/Notebook'u bu klasörde açın.
2. `MLOps_CatBoost_LightGBM_MLflow.ipynb` dosyasını açın.
3. Kurulum hücresini çalıştırın ve gerekiyorsa çekirdeği yeniden başlatın.
4. Hücreleri sırayla çalıştırın. MLflow kayıtları `mlops_churn_outputs` altına oluşturulur.
5. MLflow UI ve Playwright hücreleri gerçek arayüzü başlatır ve ekran görüntüsünü `mlops_churn_outputs/mlflow_ui_experiments.png` olarak kaydeder. İlk kullanımda `python -m playwright install chromium` gerekebilir.

## Doğrulama notu
`dogrulanmis_sonuclar.json`, CatBoost ve LightGBM'in mevcut ortamda çalıştırılmasıyla üretilmiştir. **MLflow deney kayıtları / UI ekran görüntüsü bu pakete eklenmemiştir**, çünkü paket hazırlanırken MLflow paketi kurulu değildi; bunlar Notebook'un kendi ortamınızda çalıştırılmasıyla üretilecektir.

## Dosyalar
- `MLOps_CatBoost_LightGBM_MLflow.ipynb`: Çalıştırılabilir, açıklamalı Notebook
- `Churn_Modelling.csv`: Girdi verisi
- `teknik_rapor.md`: Gerçek test sonuçlarına dayalı kısa rapor
- `model_comparison.png`: Gerçek test sonuçları grafiği (**MLflow ekran görüntüsü değildir**)
- `dogrulanmis_sonuclar.json`: Dört run'ın doğrulama ve iki seçilmiş modelin test ölçümleri
