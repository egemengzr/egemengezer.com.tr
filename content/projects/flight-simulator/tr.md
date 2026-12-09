## Amaç

Otonom uçuş, kilitlenme ve kaçınma algoritmalarını uçağı riske atmadan, gerçek uçakla aynı yazılım yığınına karşı test etmek: otopilot gerçek PX4 (ya da ArduPilot) kodu, fizik Simulink modeli, kamera görüntüsü gerçek kamera gibi RTSP ile akıyor. Simülasyon takımın ana test aracı.

## İlk sürümden ikinciye

İlk sürümde fizik, ArduPilot bağlantısı ve süreç yönetimi Unity'nin içindeydi. Simülasyonu sadece birkaç kişi kurup çalıştırabiliyordu, ikinci bir uçak elle ekleniyordu ve Unity çökünce uçaklar da düşüyordu. İkinci sürümde Unity'ye bağlı olmayan her şeyi .NET 10 üzerinde ayrı bir çekirdeğe (ksim) taşıdım. Unity artık sadece görüntüleyici ve arayüz.

![Simülatörün mimarisi](architecture-tr.svg "Çekirdek tek başına çalışır. Fizik motorları C ABI üzerinden takılan eklentiler, Unity ise bağlanan bir istemci.")

## Nasıl çalışıyor

- **Senaryo dosyası tek doğru kaynak.** Uçak sayısı, uçak tipi, fizik motoru, otopilot, başlangıç konumu, kamera ve çevre YAML'da tanımlı. Arayüz bu dosyayı düzenliyor, aynı dosya komut satırından da çalışıyor (`ksim run`).
- **Tek tıkla başlatma.** Başlat'a basınca çekirdek her uçak için fizik eklentisini ve otopilotu kendisi açıyor, 400 Hz'lik tek saatle lockstep sürüyor. Her uçak QGroundControl'de kendi sysid'iyle ayrı araç olarak görünüyor.
- **Otopilot.** Varsayılan PX4 v1.17 SITL; çekirdek ona `HIL_SENSOR` ve `HIL_GPS` ile sensör verisi veriyor, baro, pusula ve manyetik alan modeli çekirdekte. ArduPilot Plane 4.7 yedek yol olarak CI'da koşmaya devam ediyor. Elden atıştan inişe tam görev uçuluyor.
- **Fizik eklentileri.** Simulink uçuş dinamiği modeli Simulink Coder ile C++'a, oradan C ABI'li bir eklentiye dönüşüyor; MATLAB çıktısıyla eklenti arasındaki fark ~1e-14. JSBSim aynı ABI'yi konuşan yedek motor. Struct boyutları C tarafında `static_assert`, C# tarafında test ile sabit.
- **Unity istemci.** Çekirdeğe TCP + protobuf ile bağlanıp 60 Hz'lik durumu ekstrapolasyonla çiziyor (ekranla gerçek konum arasında ortalama ~1 cm). Unity kapansa da uçaklar uçmaya devam ediyor.
- **Platformlar.** Ubuntu ve macOS için hazır paketler. Self-hosted CI'da 687 çekirdek testi ve her değişiklikte SITL duman uçuşu koşuyor.

![Unity'de World sahnesi](talon.jpg "World sahnesi: uçan Talon, sağda seçili uçağın durumu ve kamera önizlemesi, altta yakınlık uyarısı")

## Kamera ve gerçek donanım

Kamerası açık her uçak Unity'de render ediliyor, ffmpeg ile H.264'e kodlanıyor ve MediaMTX üzerinden `rtsp://<sim>:8554/<uçak>/cam0` olarak yayınlanıyor. CV kodu simülasyonda da gerçek uçakta da aynı RTSP hattını dinliyor, ayrı bir "simdeyim" kod yolu yok. Senaryoda `onboard: external` ile gerçek Jetson Orin döngüye giriyor: MAVLink ve kamera ağdan ona gidiyor.

## Çevre ve çarpışma

- **Atmosfer:** sahanın sıcaklığı ve QNH'si ile ISA modeli. Baro, fark basıncı ve hava hızı sensörleri aynı modelden besleniyor. 40 °C'lik günde yoğunluk %10 düşüyor, seyir gazı %4 artıyor.
- **Rüzgâr ve türbülans:** ortalama rüzgâr ve MIL-HDBK-1797'deki Dryden şiddetleriyle türbülans. Uçuşta değiştirilince yumuşak geçişle değişiyor.
- **Güneş:** senaryodaki saatten NOAA algoritmasıyla güneş konumu. Sahnenin ışığı ve CV kamerası güneşi izliyor, gece karanlık.
- **Çarpışma:** her uçağın gövdesi kapsüllerden, kanat ve kuyruğu çokgenlerden, pervaneleri disklerden oluşuyor. Çekirdek her tikte tüm çiftleri tarıyor; önceki ve şimdiki konum arasında alt adımlarla kontrol ettiği için hızlı uçaklar birbirinin içinden geçemiyor. Çarpışan iki uçak da kontrolü kaybediyor, yere değince enkaz kalıyor.

## Sistem tanıma

PX4 ULog'larından 3-2-1-1 manevra analizi yapan bir hat. Simülasyonda doğruluk değeri bilindiği için yöntem burada sınanıyor: rüzgârsız uçuşta yedi birincil türevin hepsi doğruluk değerinin ±%8'i içinde. Ani rüzgârlı havada yuvarlanma türevleri sapıyor; neden EKF'nin ani rüzgârın açılarını görememesi, bu yüzden gerçek uçuş için sakin hava şartı konuldu.

![3-2-1-1 manevrası](sysid.png "Pitch ve yaw manevrası: kumanda yüzeyi (komut, servo modeli, gerçek), α/β (doğruluk ve EKF), açısal hızlar (doğruluk ve IMU)")

## Zamanlayıcı

Fizik 400 Hz'de lockstep çalışıyor. `Thread.Sleep(1)` milisaniye çözünürlüğünde uyuduğu için döngü kalan süreyi boşta dönerek harcıyordu. Mikrosaniye uykusu (`nanosleep`) ve macOS'ta zaman kısıtlı (time-constraint) thread ilkesiyle CPU kullanımı düştü, hiç tik kaçırılmadı.

```bars max=100 ksim çekirdeğinin CPU kullanımı, 400 Hz, MacBook Pro M3 Pro. Tüm ölçümlerde 0 düşen tik.
1 uçak · önce | 51.2 | %51.2
1 uçak · sonra | 7 | %7.0 | *
10 uçak · önce | 57.6 | %57.6
10 uçak · sonra | 28.9 | %28.9 | *
30 uçak · önce | 81.8 | %81.8
30 uçak · sonra | 40.1 | %40.1 | *
```

Linux'ta PX4 + Simulink ile 30 uçakta tik başına ortalama 1,13 ms (bütçe 2,5 ms), çekirdek CPU %72; atlanan tik yine yok.

## Açılış ve yükleme

Uygulama 13,7 saniyelik bir açılış animasyonuyla başlıyor: çizgi çizimi iki uçak, kilitlenme ve takım logosu. Senaryo yüklenirken çekirdeğin, PX4'ün ve EKF hizalamasının adımları canlı olarak görünüyor.

![Açılış animasyonu](opening.png "Açılış animasyonundan bir kare: kilitlenme kutusu rakip uçağın üzerinde")

## HITL

İlk sürümde HITL eklentisinin mimarisini tasarlayıp teknik dokümantasyonunu yazdım: simülasyon çıktıları bir STM32'ye gidiyor, STM32 bunları gerçek bir Pixhawk için sensör sinyallerine çeviriyor. Bir takım arkadaşım bu dokümandan uyguladı. Yeni çekirdeğin otopilot arayüzü, HITL'in SITL ile aynı yere takılacağı şekilde tasarlandı; PX4 HITL sıradaki işlerden.

```pipeline HITL (tasarım ve dokümantasyon: ben · uygulama: takım arkadaşım)
Simülatör | fizik + sensör modeli
STM32 | sensör emülasyonu
Pixhawk | gerçek uçuş kontrolcüsü
```
