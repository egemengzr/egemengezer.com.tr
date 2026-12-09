## Amaç

Pulsesystech'in AR0234 global shutter kamera modülünü Raspberry Pi Compute Module 4'te standart V4L2 arayüzüyle kullanılabilir yapmak. Şirketin bu modül için NVIDIA Jetson sürücüsü vardı, Raspberry Pi tarafında yoktu.

## Mimari

```pipeline Sürücü sensörü I2C üzerinden ayarlar, görüntü CSI-2 ile Unicam'e akar
AR0234 sensör | 1920×1200, global shutter, 10 bit ham
MIPI CSI-2 | 2 şerit
Unicam | Raspberry Pi'ın CSI alıcısı
V4L2 | görüntü /dev/video, ayarlar /dev/v4l-subdev
Uygulama | v4l2-ctl, GStreamer, Python
```

## Ne yaptım

- Açık kaynak bir AR0234 V4L2 sürücüsünü (GPL-2.0) temel alıp şirketin modülüne uyarladım. Register değerlerini (PLL, şerit hızı, satır süresi, kazanç aralığı, tetik register'ları) şirketin Jetson sürücüsüyle tek tek karşılaştırdım.
- **27 MHz osilatör:** Kaynak sürücü 24 MHz varsayıyordu. Bizim modülde 27 MHz osilatör olduğu için sensör %12,5 hızlı sürülüyor, şerit hızı ~1012 Mbps'e çıkıyor, kare hızı ve pozlama zamanlamaları kayıyordu. `PRE_PLL_CLK_DIV = 9` ve `PLL_MULTIPLIER = 150` ile 27 / 9 × 150 = 450 MHz VCO veren bir PLL tablosu ekledim. Sürücü tabloyu device tree'deki saate göre seçiyor.
- Güç açılışından sonraki bekleme süresini 6,2 ms'den 10 ms'ye çıkardım; Jetson tarafında bu modülde kullanılan süreye yakın.
- **Harici tetik:** Modül parametresi ya da overlay seçeneğiyle açılıyor, tetik GPIO'dan verilen bir palsle geliyor.
- **Kurulum:** Sürücü, device tree overlay ile birlikte bir DKMS paketi. Kernel güncellendiğinde modül kendiliğinden yeniden derleniyor. Kurulum betiğinde ikinci kurulumu durduran eski kurulum arama hatasını ve `/usr/src` altında root'a özel kalan dosya izinlerini düzelttim.
- libcamera'ya bağlı olmayan, doğrudan V4L2 kullanan Python test betikleri: tek kare, harici tetik ve H.264 canlı yayın.

## Doğrulama

CM4 + Waveshare CM4-IO-BASE-A, Raspberry Pi OS (Trixie), kernel 6.18.

| Test | Sonuç |
| --- | --- |
| Ham akış, 1920×1200 | 100 FPS üzeri, 2 şeritli hattın taşıyabildiği sınırda |
| Global shutter | Dönen bir fanla denendi, kanatlarda rolling shutter bükülmesi yok |
| Harici tetik | 2 dakikaya kadar beklemelerden sonra 7/7 tetikte kare geldi |
| H.264 canlı yayın | 960×600, UDP üzerinden başka bir bilgisayarda canlı izlendi |
| Derleme | `-Werror` ile uyarısız, DKMS ile kurulum |
