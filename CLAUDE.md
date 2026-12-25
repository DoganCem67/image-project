# Gece Plaka İyileştirme Projesi: Çalışma Rehberi

Bu dosya, projeye sonradan katılan kişi ve onun Claude Code'u içindir. Claude Code klasörde açılınca bu dosyayı otomatik okur.

## 1. Proje ne?

**Ders:** SEC 401.1 Basic Methods and Principles in Image Processing (ALKÜ, Bilgisayar Mühendisliği). Proje notun %30'u.

**Hocanın isteği:** Resimlere enhancement, segmentasyon veya başka teknikler uygulamak, değişimi yorumlamak, en iyi tekniği gösterip sunmak. Kesin bir format verilmedi.

**Sorumuz:** Karanlık ve gürültülü bir plakayı hangi teknik en okunur hale getirir?

**Akış:**

```
Temiz plaka → geceye çevir → enhancement → Otsu ile karakterleri ayır → ölç
```

**Ana sonuç:** Tek bir "en iyi" teknik yok, doğru teknik görüntüdeki soruna bağlı.

## 2. Çalışma kuralları

- **Hoca "her satırdan sorumlusunuz" dedi.** Kod basit kalsın, satırlarda Türkçe yorum olsun. Gereksiz sınıf, soyutlama veya ileri Python kullanma.
- **Hoca her seçimin nedenini soruyor.** Yeni bir teknik ya da ayar eklenirse "neden bu, neden alternatifi değil" cevabı da eklenmeli, mümkünse deneyle.
- Tüm kod tek notebook'ta kalsın.
- Derste anlatılmayan konuları (deep learning, OCR gibi) ekleme.
- Sayı uydurma. Rapordaki ve slayttaki her sayı notebook çıktısından gelmeli.
- Kod ve notebook açıklamaları **Türkçe**, slaytlar **İngilizce**.
- Notebook'ta bir sayı değişirse slaytlar, notebook'un 8. bölümü ve bu dosya da güncellenmeli.

## 3. Dosyalar

| Dosya | İçerik |
|---|---|
| `plaka_projesi.ipynb` | Bütün kod, çıktılar ve yorumlar |
| `plakalar/plaka1.png` | 34 TP 2631 (8 karakter) |
| `plakalar/plaka2.png` | 38 VU 055 (7 karakter) |
| `plakalar/plaka3.png` | 06 CD 5803 (8 karakter) |
| `CLAUDE.md` | Bu rehber |

Plakalar Wikimedia Commons'tan alındı; önceden kırpıldı, 480×100 boyutuna getirildi ve griye çevrildi. Bu hazırlığın kodu notebook'ta yok. Kaynak ve lisanslar notebook'un 9. bölümünde; **CC BY-SA olanlarda atıf zorunlu, silme.**

**Slaytlar bu klasörde değil:** https://claude.ai/artifact/XyBT3FiukpLEpbocjwPoSY
- 22 slayt, İngilizce, konuşmacı notları var.
- Sunum şu an sahibine özel. Açabilmek için sahibinin **paylaşması**, değiştirebilmek için düzenleme yetkisi vermesi gerekir.
- Share › Export ile PowerPoint veya PDF olarak indirilebilir.

## 4. Kurulum ve çalıştırma

```bash
python3 -m venv .venv
source .venv/bin/activate          # Windows: .venv\Scripts\activate
pip install numpy scipy matplotlib scikit-image notebook nbconvert ipykernel
jupyter notebook plaka_projesi.ipynb
```

Baştan sona komutla çalıştırmak için (çıktıları dosyanın üzerine yazar):

```bash
jupyter nbconvert --to notebook --execute --inplace plaka_projesi.ipynb
```

Denendiği sürümler: Python 3.14, numpy 2.5.5, scipy 1.18.1, scikit-image 0.26.0, matplotlib 3.11.2.

**Dikkat:**
- `plakalar/` klasörü notebook'un yanında durmalı.
- Hücreleri tek tek tekrar çalıştırma, **Restart & Run All** kullan. Gürültü üreteci 3. bölümde bir kez `0` ile başlatılıyor; 6. bölüm tek başına tekrar çalışırsa gürültü ve sayılar değişir.
- 7.1 bölümü üreteci bilerek başa sarar, böylece 6. bölümle aynı görüntüleri kullanır.

## 5. Notebook'un yapısı

| Bölüm | Ne yapar? | Fonksiyonlar |
|---|---|---|
| 1-2 | Kütüphaneler, plakaları okuma (0-1 aralığı) | |
| 3 | Gece senaryoları | `senaryo_A`, `senaryo_B`, `senaryo_C` |
| 4.1 | Spatial teknikler | `hicbiri`, `gamma`, `hist_esitleme`, `median`, `median_gamma` |
| 4.2 | Frequency teknikleri | `uzaklik`, `filtre_uygula`, `butterworth_maske`, `butterworth`, `homomorphic_maske`, `homomorphic` |
| 5 | Segmentasyon ve ölçüm | `karakterleri_ayir`, `karakter_say`, `f1_hesapla` |
| 6 | Ana deney: 3 senaryo × 7 teknik × 3 plaka | |
| 7 | Görsel karşılaştırma | |
| 7.1 | "Neden bu seçim?" deneyleri | `ortalama_f1`, `sabit_esik`, `bolgesel_esik`, `kmeans_esik`, `homomorphic_dene` |
| 8-9 | Yorum, sınırlılıklar, kaynaklar | |

### Gece senaryoları
- **A, Gaussian:** parlaklık × 0.25, sonra σ = 0.04 Gaussian gürültü
- **B, Tuz-biber:** parlaklık × 0.25, piksellerin %3'ü siyah, %3'ü beyaz
- **C, Far ışığı:** ışık soldan sağa %100'den %15'e düşer, gürültü yok

### Teknikler ve ayarları
| Teknik | Ayar |
|---|---|
| Gamma | γ = 0.4 |
| Histogram equalization | ayarsız |
| Median | 3×3 |
| Butterworth low-pass | D0 = 0.15 (cycles/pixel), n = 2 |
| Homomorphic | γL = 0.3, γH = 1.1, σ = 0.01 |
| Median + Gamma | yukarıdaki ikisi |

### Segmentasyon ve ölçüm
- **Otsu** eşiği bulunur, eşikten koyu pikseller karakterdir. Her tekniğe aynı segmentasyon uygulanır ki karşılaştırma adil olsun.
- **Karakter sayısı:** bağlı bileşenlerden yüksekliği görüntünün %50-95'i, genişliği %25'inden az olanlar sayılır.
- **F1:** 2TP / (2TP + FP + FN). Referans, elle çizilmiş bir maske değil, **temiz plakanın Otsu sonucudur.**
- **PSNR / SSIM:** temiz plakaya benzerlik.

## 6. Sonuçlar (3 plaka ortalaması)

| Teknik | A: PSNR / SSIM / F1 | B: PSNR / SSIM / F1 | C: PSNR / SSIM / F1 |
|---|---|---|---|
| Hiçbiri | 5.2 / 0.20 / 0.90 | 5.2 / 0.11 / 0.47 | 9.0 / 0.72 / 0.71 |
| Gamma | 11.3 / 0.39 / 0.86 | 10.6 / 0.23 / 0.80 | 14.7 / 0.81 / 0.74 |
| Hist. equalization | 11.7 / 0.27 / 0.74 | 12.2 / 0.32 / 0.74 | 10.8 / 0.79 / 0.69 |
| Median | 5.2 / 0.29 / 0.97 | 5.2 / 0.34 / **0.99** | 9.0 / 0.70 / 0.71 |
| Butterworth | 5.2 / 0.32 / **0.98** | 5.4 / 0.25 / 0.91 | 9.0 / 0.64 / 0.70 |
| Homomorphic | 11.2 / 0.32 / 0.77 | 4.6 / 0.09 / 0.47 | 12.5 / 0.78 / **0.95** |
| Median + Gamma | 11.4 / 0.58 / 0.96 | 11.5 / 0.71 / 0.98 | 14.6 / 0.79 / 0.74 |

A ve B ayrıca 10 farklı rastgele gürültüyle denendi. A'da Butterworth ve median pratikte eşit, B'de median en iyi ortalamaya sahip. (Bu 10'lu tekrarın kodu notebook'ta yok.)

**Projenin en ilginç bulgusu:** C'de gamma'nın PSNR'ı homomorphic'ten yüksek (14.7 / 12.5), ama F1'i çok daha düşük (0.74 / 0.95). Göze iyi görünen, bilgisayar için en iyisi olmayabilir.

## 7. "Neden?" sorularının cevapları

| Soru | Cevap | Kanıt (7.1) |
|---|---|---|
| Neden yapay gece? | PSNR, SSIM ve F1 temiz referans ister, gerçek gece fotoğrafının temiz hali yok | |
| Neden segmentasyon? | Enhancement'ın işe yarayıp yaramadığını karakterlerin ayrılmasıyla ölçüyoruz | |
| Neden Otsu? | Ayar istemez, her görüntü için eşiği kendisi bulur | Sabit 128 eşiği A ve B'de 0.47'de kalıyor |
| Neden k-means değil? | İki grupta aynı sonucu veriyor, Otsu başlangıç merkezi istemiyor | İkisi de 0.98 / 0.99 / 0.95 |
| Neden edge-based değil? | Dolu karakter değil, dış çizgi verir | Canny temiz plakalarda 8, 8, 11 saydı; doğrusu 8, 7, 8 |
| Neden mean değil median? | Mean, 0 ve 255 değerlerini komşulara yayar | B'de mean 0.87, median 0.99 |
| Neden 3×3? | Gürültüyü silmeye yetiyor, büyük pencere ince çizgilere zarar verir | 9×9'da 0.98'e iniyor |
| Neden γ = 0.4? | F1 0.4 ve 0.5'te neredeyse aynı, PSNR 0.4'te daha yüksek | 12.2 / 10.8 dB |
| Neden D0 = 0.15? | Düşüğü yazıyı bulandırır, yükseği gürültüyü geçirir | F1 0.10-0.30 arasında yaklaşık sabit |
| Neden logaritma? | Görüntü = ışık × yansıma; log çarpımı toplama çevirir | Logsuz 0.93, tam yöntem 0.95 |
| Neden aynalama? | FFT görüntüyü tekrar ediyor sayar; aydınlık sol ve karanlık sağ kenar sahte sıçrama yapar | Aynasız 0.84, tam yöntem 0.95 |

Region growing, mean shift ve graph-based yöntemler **denenmedi**, mantıken elendi. Denenmiş gibi anlatılmamalı.

## 8. Zayıf noktalar (gizlemeyin, hoca sorabilir)

- **Local threshold, C'de enhancement olmadan 0.97 alıyor**, yani homomorphic + Otsu'dan (0.95) iyi. Tek eşik kullanma nedenimiz enhancement'ın etkisini ölçmek; local threshold bu etkiyi gizlerdi.
- Butterworth bu veride Gaussian low-pass'tan iyi değil, F1'leri aynı (0.98). Seçme nedeni keskinliğin `n` ile ayarlanabilmesi.
- Homomorphic σ'ya duyarlı: 0.01'de 0.95, 0.02'de 0.80. 3. plakada bir karakteri kaçırıyor. Gürültüyü silmez.
- Ayarlar, test edilen aynı 3 plaka üzerinde deneyerek seçildi.
- Sadece 3 plaka var, hepsi açık zemin üzerine koyu yazılı. Gece etkisi yapay.

**Sık yapılan hata:** "Median ve gamma'da sıra önemli" demeyin. Gamma piksellerin sıralamasını değiştirmediği için iki sırada da sonuç aynı.

## 9. Slaytların sırası

1. Kapak
2. Neden gece plaka?
3. Deneyin akışı
4. Plakalar ve senaryolar
5. Gecenin histograma etkisi
6. Gamma
7. Histogram equalization ve CDF
8. Neden bu ikisi?
9. Median
10. Neden median?
11. Butterworth
12. Neden Butterworth?
13. Homomorphic
14. Neden homomorphic?
15. Neden segmentasyon?
16. Otsu ile karakter ayırma
17. Neden Otsu?
18. Ölçütler ve nedenleri
19. F1 sonuçları
20. PSNR ve F1 karşılaştırması
21. Sonuç
22. Sınırlılıklar ve kaynaklar

## 10. Durum ve yapılacaklar

- [x] Notebook: kod, deneyler, yorumlar
- [x] İngilizce slaytlar ve konuşmacı notları
- [ ] Kapaktaki `[Student names]` yerine isimleri yazmak
- [ ] Sunum süresini hocaya sormak (22 slayt 30 dakikayı geçebilir; kısaltmak için önce 8, 10 ve 12 atlanabilir)
- [ ] PowerPoint olarak indirip açarak kontrol etmek (henüz denenmedi)
- [ ] Final raporu
- [ ] Hocanın sorabileceği sorulara çalışmak: özellikle notebook 4.2 ve 7.1

## 11. Claude Code'a verilebilecek örnek istekler

- "Notebook'un 4.2 bölümünü bana satır satır anlat, sonra soru sor."
- "Hoca gibi davran, projeyle ilgili tek tek soru sor ve cevaplarımı değerlendir."
- "Bu rehbere ve notebook çıktılarına göre final raporunun taslağını yaz."
