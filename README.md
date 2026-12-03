# PYMU Dersi · BIST Trend Sinyali Analizi

Üç ve beş dönemlik trend modellerinin sinyallerini aynı fiyat grafiğinde karşılaştıran bir ders projesi. Plotly tabanlı HTML raporu, hisseye göre model sinyallerini ve göstergelerden hesaplanan referans trendi incelemeyi sağlar.

[Rapor dosyası](Sinyal_Analiz_Raporu.html) · HTML’yi indirip tarayıcıda açabilirsiniz.

## Proje akışı

| Aşama | Kod ve çıktı |
| --- | --- |
| Fiyat verisi | [isyat_veri.py](isyat_veri.py) veya [opt_veri.py](opt_veri.py), İş Yatırım verilerini indirip `hisse_verileri_2y.xlsx` adıyla kaydeder. |
| Öznitelik üretimi | [generate_ml_features.py](generate_ml_features.py), teknik göstergeleri ve üç dönem ileri hedefi hesaplar. [daily_features_only.py](daily_features_only.py), raporlama için hisse başına son 280 satırlık öznitelik tablosunu üretir. |
| Model eğitimi | [autoML.py](autoML.py) üç dönemlik hedef üzerinde PyCaret ile modelleri karşılaştırır. [run_autogluon.py](run_autogluon.py) ayrı bir AutoGluon deneyi yürütür ve kendi eğitim ve tahmin tablolarını bekler. |
| Raporlama | [visualize_signals_web.py](visualize_signals_web.py), kaydedilmiş üç ve beş dönemlik PyCaret modellerini yükler. Tahminleri %55 güven eşiğiyle filtreler, model ve referans sinyallerini Plotly grafiğinde ve özet tabloda gösterir. |

## Raporu yeniden oluşturma

Depoda [280 satırlık öznitelik tablosu](280_gunluk_feature_seti_.xlsx), [üç dönemlik model](v2_experiment/) ve [beş dönemlik model](v3_experiment/) bulunur. Kaydedilmiş modellerle uyumlu bir PyCaret ortamında repo kökünden çalıştırın.

```bash
python -m pip install pandas numpy openpyxl pycaret plotly jinja2
python visualize_signals_web.py
```

Betiğin ürettiği `Sinyal_Analiz_Raporu.html` dosyasını tarayıcıda açın. Ham veriyi ve öznitelik tablosunu güncellemek için önce veri toplama betiklerinden birini, ardından `daily_features_only.py` dosyasını çalıştırın. Rapor tarihsel sinyalleri karşılaştırır.
