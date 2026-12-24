# YPZ-giri-dersi-Colab
# Devre Kaçağı 🤖

Google Colab'da tek hücrede çalışan, klasik Pac-Man'den esinlenen bir labirent kovalamaca oyunu. Sarı robotunla dört virüsten kaç, bütün veri noktalarını topla.

## Özellikler

- Animasyonlu robot karakter ve neon mavi labirent
- Farklı davranışlara sahip dört virüs
- Virüsleri kısa süre etkisizleştiren enerji hücreleri
- Üç can, skor, rekor ve bölüm sistemi
- Başlangıç, oyun, duraklatma ve oyun sonu ekranları
- Ek kütüphane kurulumu gerektirmez

## Çalıştırma

1. [Google Colab](https://colab.research.google.com) üzerinde yeni bir not defteri aç.
2. `devre_kacagi_colab.py` dosyasının tamamını tek bir hücreye yapıştır.
3. Hücreyi çalıştır (`Shift+Enter`).
4. Oyun alanına tıkla. Oyun başlar ve klavye etkinleşir.

Dosya, terminalde `python` ile çalıştırmak için değildir; görüntü için not defteri ortamı gerekir.

## Kontroller

| İşlem | Tuş |
|---|---|
| Yukarı | `W` veya `↑` |
| Aşağı | `S` veya `↓` |
| Sol | `A` veya `←` |
| Sağ | `D` veya `→` |
| Duraklat / devam | `P`, `Boşluk` veya `Esc` |
| Yeniden başlat | `R` |
| Başlat | `Enter` veya tıklama |

Ekrandaki düğmeler veya oyun alanında parmakla kaydırma da kullanılabilir.

## Puanlama

| Olay | Puan |
|---|---|
| Veri noktası | 10 |
| Enerji hücresi | 50 |
| Etkisizleştirilen virüs (aynı güç süresinde sırayla) | 200, 400, 800, 1600 |
| Bölüm tamamlama | 500 |

Rekor yalnızca hücre çıktısı açık kaldığı sürece tutulur.

## Virüsler

| Virüs | Renk | Davranış |
|---|---|---|
| Avcı | Kırmızı | Robotu doğrudan kovalar |
| Pusucu | Pembe | Robotun önünü kesmeye çalışır |
| Kurnaz | Turkuaz | Avcı ile birlikte kıskaca alır |
| Ürkek | Turuncu | Uzaktayken kovalar, yaklaşınca köşesine kaçar |

Virüsler belirli aralıklarla kovalamayı bırakıp köşelerine dağılır.

## Kod yapısı

Python, `IPython.display` ile HTML çıktısını gösterir. Oyun JavaScript ve Canvas ile tarayıcıda çalışır. Kod sekiz bölümden oluşur:

1. Ayarlar ve harita
2. Oyun durumu
3. Labirent ve hareket
4. Kurulum
5. Oyun mantığı
6. Çizim
7. Kontroller
8. Oyun döngüsü

## Özelleştirme

| Değiştirmek istediğin | Koddaki yer |
|---|---|
| Labirent | `HARITA` (20 satır, her biri 21 karakter) |
| Virüs adı ve rengi | `VIRUSLER` |
| Robot hızı | `ilerle(robot, 6.6 * dt, ...)` |
| Virüs hızı | `Math.min(6.4, 5.4 + bolum * 0.25)` |
| Güç süresi | `Math.max(3, 8 - (bolum - 1))` |
| Can sayısı | `yeniOyun` içindeki `can = 3` |

Haritada `#` duvar, `.` veri noktası, `o` enerji hücresi, `H` virüs yuvası, `-` yuva kapısıdır.

## Sorun giderme

- **Tuşlar çalışmıyor:** Oyun alanına bir kez tıkla.
- **Oyun görünmüyor:** Hücreyi yeniden çalıştır.
- **Oyun kendiliğinden duraklıyor:** Pencere odağı kaybolunca duraklar; oyun alanına tıklayıp `P` tuşuna bas.
