# İddia Tablosu ve Katkı Özeti

## 1. Tek Cümlelik Katkı (İngilizce)

- **Biçim 1 (Yöntem ve Sonuç Odaklı):** Applying 0.1–0.7 Hz Butterworth band-pass filtering followed by Fast Fourier Transform (FFT) spectral peak detection to 53 eight-minute chest impedance respiration (RESP) records sampled at 125 Hz from the PhysioNet BIDMC dataset reduces respiratory rate estimation Mean Absolute Error (MAE) from 2.62 breaths/min (constant 16 breaths/min baseline) to 0.59 breaths/min when evaluated against first expert annotations (ann1).
- **Biçim 2 (Değerlendirme ve Karşılaştırma Odaklı):** On 53 eight-minute, 125 Hz chest impedance respiration (RESP) recordings from the PhysioNet BIDMC dataset evaluated against first expert manual annotations (ann1), respiratory rate estimation using 0.1–0.7 Hz Butterworth band-pass filtering and Fast Fourier Transform (FFT) peak detection achieves a Mean Absolute Error (MAE) of 0.59 breaths/min compared to 2.62 breaths/min for a constant 16 breaths/min baseline.
- **Biçim 3 (Veri ve Koşul Odaklı):** When benchmarked against first expert annotations (ann1) across 53 eight-minute chest impedance respiration (RESP) signals (125 Hz) in the PhysioNet BIDMC dataset, classical frequency-domain respiratory rate estimation combining a 0.1–0.7 Hz Butterworth band-pass filter with Fast Fourier Transform (FFT) peak detection lowers the Mean Absolute Error (MAE) from the constant 16 breaths/min baseline of 2.62 breaths/min to 0.59 breaths/min.

## 2. İddia Tablosu

| İddia | Kanıt | Şekil ya da Tablo | Durum |
| :--- | :--- | :--- | :--- |
| 0.1–0.7 Hz Butterworth bant geçiren filtre ve FFT tepe bulma yöntemi, 53 kayıtta sabit 16 nefes/dk baseline tahminine göre MAE hatasını düşürmektedir. | 53 kayıtta baseline MAE = `2.62` nefes/dk iken filtre + FFT yöntemi ile MAE = `0.59` nefes/dk elde edilmiştir (ilk 3 kayıtta baseline MAE = `2.54` nefes/dk). | MAE Karşılaştırma Sütun Grafiği ve Genel Sonuç Tablosu | var |
| 0.1–0.7 Hz bant geçiren filtreleme, RESP sinyalindeki taban çizgisi kaymasını ve yüksek frekanslı bileşenleri bastırarak FFT spektrumunda solunum frekansı tepesini ortaya çıkarmaktadır. | Kayıt 01 için ilk 60 saniyelik zaman domeni RESP sinyali grafiği ve FFT frekans spektrumu grafiği. | Zaman Domeni RESP Grafiği ve FFT Spektrum Grafiği | var |
| Yöntemin 53 kaydın tamamındaki hata dağılımı (standart sapma, medyan) ve istatistiksel anlamlılığı, baseline yöntemine göre tutarlı bir iyileşme göstermektedir. | Kayıt bazlı tüm 53 sonucun yer aldığı `sonuclar.csv` tablosu, standart sapma (`___` ± `___` nefes/dk) ve eşleştirilmiş istatistiksel test sonucu (`p = ___`). | Kayıt Bazlı Sonuç Tablosu (`sonuclar.csv`) ve Hata Dağılım Grafiği | yapılacak |
| Klasik frekans domeni hattı, zaman domeni tepe bulma yöntemine kıyasla ve aynı veri setindeki fotopletismografi (`PLETH`/PPG) kanalında veya kısa zaman pencerelerinde de düşük hata vermektedir. | Zaman domeni tepe bulma MAE değeri (`___` nefes/dk), `PLETH` kanalı MAE değeri (`___` nefes/dk) ve pencere uzunluğu duyarlılık sonuçları (`___`). | Yöntem ve Kanal Karşılaştırma Tablosu | yapılacak |

## 3. Hedef Dergi Makaleleriyle Katkı Düzeyi Karşılaştırması (*Biomedical Signal Processing and Control*)

- **Karşılaştırılan Makaleler:**
  1. *GVT2RPM: An empirical study for general video transformer adaptation to remote physiological measurement* (DOI: `10.1016/j.bspc.2025.108886`)
  2. *Standardizing photoplethysmography (PPG) for clinical-grade wearable sensing* (DOI: `10.1016/j.bspc.2026.110991`)
  3. *A methodology to quantify the differences between alternative methods of heart rate variability measurement* (DOI: `10.1088/0967-3334/37/1/128`)
- **Değerlendirme:** Mevcut haliyle çalışmanın katkı düzeyi bu üç makalenin altında kalmaktadır; çünkü çalışma tek bir veri setinde (BIDMC, 53 kayıt) yalnızca `RESP` kanalını kullanmakta, yalnızca sabit `16 nefes/dk` baseline tahminiyle kıyaslama yapmakta ve kayıt bazlı istatistiksel anlamlılık testlerini (`p = ___`) henüz içermemektedir.

## 4. Kanıtı "Yapılacak" Olan İddialar İçin Gereken Deneyler

1. **Kayıt Bazlı Hata Dağılımı ve İstatistiksel Anlamlılık Deneyi:** 53 kaydın tamamı için referans hız (`ann1`), baseline tahmini (`16 nefes/dk`), FFT tahmini ve mutlak hata sütunlarını içeren `sonuclar.csv` tablosu oluşturulmalı; ortalama ± standart sapma (`___ ± ___ nefes/dk`), medyan/IQR ve eşleştirilmiş Wilcoxon testi (`p = ___`) hesaplanmalıdır.
2. **Alternatif Klasik Yöntem, `PLETH` Kanalı ve Pencereleme Deneyi:** Aynı 53 kayıtta zaman domeni tepe bulma (`find_peaks`) algoritması çalıştırılmalı; ayrıca 0.1–0.7 Hz Butterworth + FFT hattı `PLETH` (PPG) kanalına ve kısa zaman pencerelerine (30 s, 60 s) uygulanarak MAE sonuçları (`___` nefes/dk) raporlanmalıdır.
