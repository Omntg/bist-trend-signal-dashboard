# PYMU Dersi · BIST Trend Sinyali Analizi

Üç ve beş dönemlik iki BIST trend modelini aynı grafik üzerinde inceleyen ders projesi. Etkileşimli HTML raporu, model sinyallerini kural tabanlı referans trendle karşılaştırır.

**Teknolojiler** · Python · pandas · PyCaret · AutoGluon · Plotly · Jinja2

## Mimari

```mermaid
flowchart LR
    data["İş Yatırım fiyat verisi"] --> features["Hisse başına öznitelik tablosu"]
    features --> m3["Üç dönemlik model"]
    features --> m5["Beş dönemlik model"]
    m3 --> panel["Plotly ve Jinja2 · HTML raporu"]
    m5 --> panel
```

Raporlama hattı kayıtlı PyCaret modellerini kullanır. Sınıf tahminleri önce güven eşiğine göre filtrelenir, ardından grafik ve özet tablo tek HTML dosyasında birleştirilir. AutoGluon betiği ayrı bir eğitim deneyidir.

## Proje akışı

| Aşama | Kod ve çıktı |
| --- | --- |
| Fiyat verisi | [isyat_veri.py](isyat_veri.py) veya [opt_veri.py](opt_veri.py), İş Yatırım verilerini indirip `hisse_verileri_2y.xlsx` adıyla kaydeder. |
| Öznitelik üretimi | [generate_ml_features.py](generate_ml_features.py), teknik göstergeleri ve üç dönem ileri hedefi hesaplar. [daily_features_only.py](daily_features_only.py), raporlama için hisse başına son 280 satırlık öznitelik tablosunu üretir. |
| Model eğitimi | [autoML.py](autoML.py) üç dönemlik hedef üzerinde PyCaret ile modelleri karşılaştırır. [run_autogluon.py](run_autogluon.py) ayrı bir AutoGluon deneyi yürütür ve kendi eğitim ve tahmin tablolarını bekler. |
| Raporlama | [visualize_signals_web.py](visualize_signals_web.py), kaydedilmiş üç ve beş dönemlik PyCaret modellerini yükler. Tahminleri %55 güven eşiğiyle filtreler, model ve referans sinyallerini Plotly grafiğinde ve özet tabloda gösterir. |

## Rapor çıktıları

İndirip tarayıcıda açabileceğiniz [sinyal raporu](reports/Sinyal_Analiz_Raporu.html) hisse seçimi, üç ve beş dönemlik sinyal serileri ve kural tabanlı referans trendi içerir. Özet tabloda son sinyalin yönü, tarihi ve fiyatı görülür.

![ASELS için üç ve beş dönemlik model sinyalleri ile referans trendin karşılaştırıldığı HTML raporu](docs/sinyal-raporu.jpg)

Model değerlendirme dosyaları, her deney için tahmin edilen sınıfların referans sınıflarla nasıl eşleştiğini gösterir.

| Üç dönemlik model | Beş dönemlik model |
| --- | --- |
| ![Üç dönemlik modelin karışıklık matrisi](v2_experiment/CM_V2_Model_%283_Gun%29.png) | ![Beş dönemlik modelin karışıklık matrisi](v3_experiment/CM_V3_Model_%285_Gun%29.png) |

## Klasör yapısı

`v2_experiment/` ve `v3_experiment/` eğitilmiş modelleri ve değerlendirme grafiklerini, `reports/` üretilen raporu içerir. Çalıştırılabilir betikler kök dizindedir.

## Raporu yeniden oluşturma

Depoda [280 satırlık öznitelik tablosu](280_gunluk_feature_seti_.xlsx), [üç dönemlik model](v2_experiment/) ve [beş dönemlik model](v3_experiment/) bulunur. Kaydedilmiş modellerle uyumlu bir PyCaret ortamında repo kökünden çalıştırın.

```bash
python -m pip install pandas numpy openpyxl pycaret plotly jinja2
python visualize_signals_web.py
```

Betiğin ürettiği `reports/Sinyal_Analiz_Raporu.html` dosyasını tarayıcıda açın. Ham veriyi ve öznitelik tablosunu güncellemek için önce veri toplama betiklerinden birini, ardından `daily_features_only.py` dosyasını çalıştırın. Rapor tarihsel sinyalleri karşılaştırır.
