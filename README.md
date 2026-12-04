# BIST Trend Sinyali Karşılaştırma Paneli

Bu proje, bir hissenin kural tabanlı trend değişimini **3 veya 5 işlem seansı önceden tahmin etmeyi** araştırır. İki tahmin ufku aynı hisse ve tarih ekseninde karşılaştırılır. Amaç, modelin ürettiği AL veya SAT geçişinin referans sinyalden ne kadar önce, sonra veya aynı seansta geldiğini görünür kılmaktır.

**Teknolojiler** · Python, pandas, NumPy, PyCaret, Plotly, Jinja2 ve ayrı eğitim deneyi için AutoGluon

## Kayıtlı raporda hedef ufku yakalayan örnekler

[Rapor](reports/Sinyal_Analiz_Raporu.html) içindeki 186 hissenin 984 referans geçişi tarandı. Her olay için, modelin önceki referans geçişinden sonra ve kendi tahmin penceresi içinde aynı yöne dönmesi ve referans gününe kadar o yönde kalması arandı. İki model 289 geçişte birlikte erken sinyal verdi. Aşağıdaki dört olayda 3 seanslık model **tam 3**, 5 seanslık model **tam 5 işlem seansı** önceden aynı yönü işaretledi.

| Hisse | Sinyal | 3 seans modeli | 5 seans modeli | Referans sinyal |
| :--- | :--- | :--- | :--- | :--- |
| [KCHOL](docs/kchol-sinyal.jpg) | SAT | 25 Aralık 2024 | 23 Aralık 2024 | 30 Aralık 2024 |
| [THYAO](docs/thyao-sinyal.jpg) | AL | 14 Ocak 2025 | 10 Ocak 2025 | 17 Ocak 2025 |
| [TRGYO](docs/trgyo-sinyal.jpg) | SAT | 7 Şubat 2025 | 5 Şubat 2025 | 12 Şubat 2025 |
| [YKBNK](docs/ykbnk-sinyal.jpg) | AL | 7 Mart 2025 | 5 Mart 2025 | 12 Mart 2025 |

### Kapanış fiyatı farkı

Karşılaştırma, HTML raporundaki `close` serisinden her sinyal gününün kapanışıyla hesaplandı. SAT için avantaj model kapanışının referanstan ne kadar yüksek olduğu, AL için model kapanışının referanstan ne kadar düşük olduğudur. Her iki yüzde de referans kapanışına bölünür.

| Hisse | Sinyal | Referans kapanışı | 3 seans modeli | 5 seans modeli |
| :--- | :--- | ---: | ---: | ---: |
| KCHOL | SAT | 172,3562 TL | 176,2734 TL · **%2,27 daha yüksek** | 172,4518 TL · **%0,06 daha yüksek** |
| THYAO | AL | 296,4843 TL | 286,7155 TL · **%3,29 daha düşük** | 286,7155 TL · **%3,29 daha düşük** |
| TRGYO | SAT | 51,9323 TL | 54,8121 TL · **%5,55 daha yüksek** | 53,2542 TL · **%2,55 daha yüksek** |
| YKBNK | AL | 33,06 TL | 31,72 TL · **%4,05 daha düşük** | 31,48 TL · **%4,78 daha düşük** |

**SAT sinyalinden sonra ne kadar düşmüş?** Erken sinyal kapanışı baz alındığında referans gününe kadar KCHOL, 3 ve 5 seans modelleri için sırasıyla **%2,22** ve **%0,06** düşmüş. TRGYO’daki düşüşler **%5,25** ve **%2,48**.

**AL sinyalinden sonra ne kadar yükselmiş?** Aynı hesapla THYAO iki sinyal kapanışından referansa kadar **%3,41** yükselmiş. YKBNK’de artış 3 seans modeli için **%4,22**, 5 seans modeli için **%5,02**.

**Hisse başına fiyat farkı.** KCHOL’da erken SAT kapanışları referanstan sırasıyla **3,92 TL** ve **0,10 TL** daha yüksek. TRGYO’da fark **2,88 TL** ve **1,32 TL**. Erken AL kapanışları THYAO’da iki model için de **9,77 TL**, YKBNK’de sırasıyla **1,34 TL** ve **1,58 TL** daha düşük.

Bunlar kayıtlı kapanışlar üzerinden yapılan fiyat karşılaştırmalarıdır. İşlem maliyetleri ve uygulama fiyatı hesaba katılmamıştır.

**KCHOL · SAT geçişi.** Üstte 3 seanslık model, ortada 5 seanslık model, altta kural tabanlı referans bulunur. Aynı tarih ekseninde model işaretleri referans işaretinin solunda kalır. Görsellerde rapor ilgili tarih aralığına yakınlaştırılmıştır.

[![KCHOL için 3 ve 5 seanslık modellerin referanstan önce verdiği SAT işaretleri](docs/kchol-sinyal.jpg)](docs/kchol-sinyal.jpg)

<details>
<summary>THYAO, TRGYO ve YKBNK grafikleri</summary>

**THYAO · AL geçişi**

![THYAO için model ve referans AL işaretleri](docs/thyao-sinyal.jpg)

**TRGYO · SAT geçişi**

![TRGYO için model ve referans SAT işaretleri](docs/trgyo-sinyal.jpg)

**YKBNK · AL geçişi**

![YKBNK için model ve referans AL işaretleri](docs/ykbnk-sinyal.jpg)

</details>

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

**Sonuçların kapsamı.** Tablo, kayıtlı ve filtrelenmiş tarihsel serilerdeki erken sinyal örneklerini gösterir. Taramada modelin referansla eşleşmeyen ek sinyalleri ayrıca sayılmadığı için 289 sayısı bir isabet oranı olarak yorumlanamaz. Canlı erken uyarı performansını ölçmek için ileriye bakmayan öznitelikler, geçmişe dönük doldurma içermeyen bir filtre ve eğitim dışında bırakılmış tarihler gerekir.

## Raporu yeniden oluşturma

Depoda [öznitelik tablosu](280_gunluk_feature_seti_.xlsx) ve iki kayıtlı model bulunur. Modellerin eğitildiği ortamla uyumlu bir PyCaret sürümüyle repo kökünden çalıştırın.

```bash
python -m pip install pandas numpy openpyxl pycaret plotly jinja2
python visualize_signals_web.py
```

Çıktı `reports/Sinyal_Analiz_Raporu.html` yoluna yazılır. Öznitelikleri güncellemek için veri toplama betiğini ve ardından `daily_features_only.py` dosyasını çalıştırın.
