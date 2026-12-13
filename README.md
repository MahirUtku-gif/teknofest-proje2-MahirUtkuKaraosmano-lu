# teknofest-proje2-MahirUtkuKaraosmano-lu
# İP-4: Sayısal Yükseklik Modeli (SYM) ve Altimetre Verileri ile İHA Konum Kestirimi

Bu proje, GPS sinyalinin bulunmadığı veya engellendiği durumlarda (GNSS-denied ortamlar) İnsansız Hava Araçlarının (İHA) konumunu belirlemek amacıyla geliştirilmiş temel bir **Arazi Profili Eşleştirme (TERCOM)** simülasyonudur. Çalışmada, Samsun (Ondokuz Mayıs Üniversitesi Kampüsü ve çevresi) bölgesine ait Sayısal Yükseklik Modeli (SYM) kullanılarak simüle edilmiş altimetre ölçümleriyle kaydırmalı korelasyon (cross-correlation) tabanlı konum kestirimi gerçekleştirilmiştir.

---

## 1. Veri Seti ve Çalışma Alanı Bilgileri

Çalışmada kullanılan yükseklik verisi OpenTopography platformu üzerinden açık erişimli olarak temin edilmiştir:

* **Veri Kaynağı:** OpenTopography – Copernicus DEM GLO-30 (`COP30`)
* **Çalışma Bölgesi:** Samsun / Ondokuz Mayıs Üniversitesi (OMÜ) Kampüsü ve Çevresi
* **Coğrafi Sınırlar (Bounding Box):**
  * **Boylam:** $36.1299^\circ\text{D} - 36.2499^\circ\text{D}$
  * **Enlem:** $41.3201^\circ\text{K} - 41.4101^\circ\text{K}$
* **Koordinat Referans Sistemi (CRS):** `EPSG:4326` (WGS 84)
* **Mekansal Çözünürlük:** $0.000278^\circ$ ($\approx 30\text{ metre}$)
* **Yükseklik İstatistikleri:** Minimum **-3.06 m** (Karadeniz kıyısı), Maksimum **908.55 m** (iç kesim tepeleri)

---

## 2. Metodoloji

1. **SYM Görselleştirme ve Profil Çıkarma:** İndirilen GeoTIFF formatındaki SYM verisi `rasterio` kütüphanesi ile okunmuş ve çalışma alanı boyunca $30\text{ m}$ örnekleme aralığıyla doğrusal bir arazi kesiti (yükseklik profili) elde edilmiştir.
2. **Altimetre Simülasyonu:** İHA'nın profil üzerindeki en yüksek engelin $100\text{ m}$ üzerinde sabit barometrik irtifada uçtuğu varsayılarak, $500\text{ m}$ uzunluğunda (~17 örnek) bir uçuş penceresi için gerçek arazi profilinden altimetre ölçümleri türetilmiştir.
3. **Gürültü Modellemesi ve Konum Kestirimi:** Sensör belirsizliklerini simüle etmek amacıyla altimetre ölçümlerine standart sapması $\sigma = 0.5\text{ m}$, $2.0\text{ m}$ ve $5.0\text{ m}$ olan Gauss (normal) gürültüsü eklenmiştir. Elde edilen gürültülü ölçüm penceresi, ana arazi profili boyunca kaydırılarak korelasyon hesaplanmış ve en yüksek benzerlik veren indeks İHA konumu olarak kestirilmiştir.

---

## 3. Görseller ve Deneysel Sonuçlar

### 3.1. Çalışma Alanı SYM Haritası ve Arazi Profili

![Samsun OMÜ SYM Haritası](sym_harita.png)
![Arazi Yükseklik Profili](arazi_profili.png)

### 3.2. Gürültü Seviyelerine Göre Konum Kestirim Performansı

Farklı altimetre gürültü seviyeleri için gerçek başlangıç konumu (`1200 m`) ile SSD ve NCC algoritmalarının kestirdiği konumlar arasındaki sapmalar aşağıdaki tabloda özetlenmiştir:

| Altimetre Gürültü Std ($\sigma$) | Gerçek Konum | SSD Tahmini | SSD Hatası | NCC Hatası |
| :--- | :---: | :---: | :---: | :---: |
| **0.5 m** | 1200 m | 1200 m | **0 m** | **0 m** |
| **2.0 m** | 1200 m | 1200 m | **0 m** | **0 m** |
| **5.0 m** | 1200 m | 1200 m | **0 m** | **90 m** |

![Korelasyon Eğrileri](korelasyon_egrileri.png)

## 4. Düz Arazide Konum Kestirimi Neden Zorlaşır?

## 4. Düz Arazide Konum Kestirimi Neden Zorlaşır?

Sayısal yükseklik modeli (SYM) korelasyonuna dayalı konum kestirimi, arazideki yükseklik değişimlerinin her bölgeye özgü benzersiz bir "parmak izi" oluşturması prensibine dayanır. Düz arazilerde (örneğin çalışmamızdaki Karadeniz sahil şeridi veya alüvyon ovalarında) yükseklik gradyanı sıfıra çok yakındır ve hat boyunca ayırt edici tepe ya da vadi yapıları bulunmaz. Bu durum, altimetre ölçüm penceresinin farklı konumlarla neredeyse aynı korelasyon değerlerini üretmesine ve korelasyon eğrisinin keskin bir zirve yerine yayvan bir plato oluşturmasına neden olur. Altimetre sensörüne eklenen ölçüm gürültüsü, düz arazideki santimetre veya birkaç metre düzeyindeki küçük kot farklarını kolayca bastırarak sinyal-gürültü oranını (SNR) kritik seviyeye düşürür. Sonuç olarak korelasyon algoritması gerçek arazi topografyası yerine rastgele sensör gürültüsüyle eşleşme eğilimi gösterir ve konum kestirim hatası onlarca metreden kilometrelere kadar büyüyebilir.

---

## 5. Kurulum ve Çalıştırma

Projeyi yerel ortamınızda çalıştırmak için gerekli Python kütüphanelerini kurun:

```bash
pip install numpy matplotlib scipy rasterio
