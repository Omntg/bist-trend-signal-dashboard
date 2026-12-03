# PYMU Dersi · BIST Trend Sinyali Analizi

| Başlık | Açıklama |
| --- | --- |
| **Projenin amacı** | Üç ve beş dönemlik BIST trend modellerini aynı veri ve rapor üzerinden karşılaştırmak. |
| **Ne yapar?** | Her hisse için model sinyallerini ve kural tabanlı referansı etkileşimli grafik ve özet tabloda gösterir. |
| **Kullanılan teknolojiler** | Python, pandas, NumPy, PyCaret, AutoGluon, isyatirimhisse, Plotly, Jinja2 |

## Mimari

İş Yatırım fiyat verisi → teknik öznitelik tablosu → kayıtlı PyCaret modelleri → güven filtresi → Plotly ve Jinja2 ile HTML raporu. AutoGluon eğitimi ayrı bir deney hattıdır.

## Proje akışı

| Aşama | Kod ve çıktı |
| --- | --- |
| Fiyat verisi | [isyat_veri.py](isyat_veri.py) veya [opt_veri.py](opt_veri.py), İş Yatırım verilerini indirip `hisse_verileri_2y.xlsx` adıyla kaydeder. |
| Öznitelik üretimi | [generate_ml_features.py](generate_ml_features.py), teknik göstergeleri ve üç dönem ileri hedefi hesaplar. [daily_features_only.py](daily_features_only.py), raporlama için hisse başına son 280 satırlık öznitelik tablosunu üretir. |
| Model eğitimi | [autoML.py](autoML.py) üç dönemlik hedef üzerinde PyCaret ile modelleri karşılaştırır. [run_autogluon.py](run_autogluon.py) ayrı bir AutoGluon deneyi yürütür ve kendi eğitim ve tahmin tablolarını bekler. |
| Raporlama | [visualize_signals_web.py](visualize_signals_web.py), kaydedilmiş üç ve beş dönemlik PyCaret modellerini yükler. Tahminleri %55 güven eşiğiyle filtreler, model ve referans sinyallerini Plotly grafiğinde ve özet tabloda gösterir. |

## Rapor çıktıları

İndirip tarayıcıda açabileceğiniz [sinyal raporu](reports/Sinyal_Analiz_Raporu.html) hisse seçimi, üç ve beş dönemlik sinyal serileri ve kural tabanlı referans trendi içerir. Özet tabloda son sinyalin yönü, tarihi ve fiyatı görülür.

Model değerlendirme dosyaları, her deney için tahmin edilen sınıfların referans sınıflarla nasıl eşleştiğini gösterir.

- [Üç dönemlik modelin karışıklık matrisi](v2_experiment/CM_V2_Model_%283_Gun%29.png)
- [Beş dönemlik modelin karışıklık matrisi](v3_experiment/CM_V3_Model_%285_Gun%29.png)

## Klasör yapısı

`v2_experiment/` ve `v3_experiment/` eğitilmiş modelleri ve değerlendirme grafiklerini, `reports/` üretilen raporu içerir. Çalıştırılabilir betikler kök dizindedir.

## Raporu yeniden oluşturma

Depoda [280 satırlık öznitelik tablosu](280_gunluk_feature_seti_.xlsx), [üç dönemlik model](v2_experiment/) ve [beş dönemlik model](v3_experiment/) bulunur. Kaydedilmiş modellerle uyumlu bir PyCaret ortamında repo kökünden çalıştırın.

```bash
python -m pip install pandas numpy openpyxl pycaret plotly jinja2
python visualize_signals_web.py
```

Betiğin ürettiği `reports/Sinyal_Analiz_Raporu.html` dosyasını tarayıcıda açın. Ham veriyi ve öznitelik tablosunu güncellemek için önce veri toplama betiklerinden birini, ardından `daily_features_only.py` dosyasını çalıştırın. Rapor tarihsel sinyalleri karşılaştırır.
