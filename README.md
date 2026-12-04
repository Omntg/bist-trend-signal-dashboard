# BIST Trend Sinyali Karşılaştırma Paneli

Bu proje, bir hissenin kural tabanlı trend değişimini **3 veya 5 işlem seansı önceden tahmin etmeyi** araştırır. İki tahmin ufku aynı hisse ve tarih ekseninde karşılaştırılır. Amaç, modelin ürettiği AL veya SAT geçişinin referans sinyalden ne kadar önce, sonra veya aynı seansta geldiğini görünür kılmaktır.

**Teknolojiler** · Python, pandas, NumPy, PyCaret, Plotly, Jinja2 ve ayrı eğitim deneyi için AutoGluon

## ASELS · Üç grafiğin birlikte okunması

[![ASELS için 3 seanslık ve 5 seanslık model sinyalleri ile referans trendin karşılaştırıldığı rapor](docs/sinyal-raporu.jpg)](docs/sinyal-raporu.jpg)

Aşağıdaki tarihler, [kayıtlı HTML raporundaki](reports/Sinyal_Analiz_Raporu.html) ASELS serilerinin `1 → 0` geçişlerinden alınmıştır.

| Grafikteki sıra | Sinyal serisi | SAT geçişi | Referansa göre |
| :--- | :--- | :--- | :--- |
| Üst | 3 seanslık model · V2 | 5 Kasım 2025 | **1 işlem seansı önce** |
| Orta | 5 seanslık model · V3 | 6 Kasım 2025 | **Aynı seans** |
| Alt | Kural tabanlı referans | 6 Kasım 2025 | Karşılaştırma noktası |

Bu örnekte iki model de referansın yön değişimini yakalıyor. Erken uyarıyı üst grafikteki 3 seanslık model veriyor. Tablo başlığındaki **3 ve 5 seans**, modellerin hedef ufkudur. Gerçekleşen erken uyarı süresi, işaretlenen tarihler arasındaki farktan ölçülür.

## Çalışma akışı

```mermaid
flowchart LR
    A["Tarih sıralı fiyat verisi"] --> B["Teknik öznitelikler"]
    B --> C["3 seans modeli"]
    B --> D["5 seans modeli"]
    B --> R["Kural tabanlı referans"]
    C --> F["Skor filtresi"]
    D --> F
    F --> G["Ortak tarih ekseninde HTML raporu"]
    R --> G
```

1. **Veri hazırlama.** [Veri toplama](isyat_veri.py) İş Yatırım verisini Excel’e yazar. [Günlük öznitelik betiği](daily_features_only.py) her hisseyi tarihe göre sıralar, teknik göstergeleri hesaplar ve raporlama için son 280 satırı alır.
2. **Tahmin.** [Rapor üreticisi](visualize_signals_web.py), [V2](v2_experiment/) ve [V3](v3_experiment/) dizinlerindeki kayıtlı PyCaret modelleriyle aynı öznitelik tablosunu puanlar. %55’in altındaki model skorları elenir. Boş kalan değerler önce önceki sınıfla, serinin başında kalan boşluklar ise ilk geçerli sınıfla doldurulur.
3. **Karşılaştırma.** Plotly her seride `0 → 1` geçişini AL, `1 → 0` geçişini SAT olarak işaretler. Üçüncü grafikteki “Gerçekleşen”, fiyat hareketinden türetilen kural tabanlı referans sınıfıdır. Özet tablo, her serinin son sinyalini, tarihini ve fiyatını gösterir.

[PyCaret eğitim betiği](autoML.py) üç seanslık `TARGET_3D` hedefiyle çalışır. [AutoGluon betiği](run_autogluon.py) üç ve beş seanslık tabloları ayrı ayrı bekleyen bir eğitim deneyidir. HTML paneli kayıtlı PyCaret modellerini kullanır.

## Çıktılar

- [Etkileşimli sinyal raporu](reports/Sinyal_Analiz_Raporu.html) · HTML dosyasını indirip tarayıcıda açarak hisse ve karşılaştırma görünümünü seçebilirsiniz.
- [3 seans karışıklık matrisi](v2_experiment/CM_V2_Model_%283_Gun%29.png) ve [5 seans karışıklık matrisi](v3_experiment/CM_V3_Model_%285_Gun%29.png) · Depoda kayıtlı model değerlendirme çıktıları.

**Sonuçların kapsamı.** ASELS tablosu kaydedilmiş tarihsel rapordaki bir geçişi ölçer. Canlı erken uyarı performansını ölçmek için ileriye bakmayan öznitelikler, geçmişe dönük doldurma içermeyen bir filtre ve eğitim dışında bırakılmış tarihler gerekir.

## Raporu yeniden oluşturma

Depoda [öznitelik tablosu](280_gunluk_feature_seti_.xlsx) ve iki kayıtlı model bulunur. Modellerin eğitildiği ortamla uyumlu bir PyCaret sürümüyle repo kökünden çalıştırın.

```bash
python -m pip install pandas numpy openpyxl pycaret plotly jinja2
python visualize_signals_web.py
```

Çıktı `reports/Sinyal_Analiz_Raporu.html` yoluna yazılır. Öznitelikleri güncellemek için veri toplama betiğini ve ardından `daily_features_only.py` dosyasını çalıştırın.
