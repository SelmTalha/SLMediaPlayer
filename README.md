# SLMediaPlayer

Altyazısı olmayan videoya altyazı yazan, Windows için ücretsiz video oynatıcı.

![SLMediaPlayer: programın sesten ürettiği Türkçe altyazı](docs/ekran.webp)

**[İndir](https://github.com/SelmTalha/SLMediaPlayer/releases/latest)** · [Tanıtım sayfası](https://selmtalha.github.io/slmediaplayer/)

## Neler yapar
- **Sesten altyazı:** Videodaki konuşmayı dinler, 59 dilden seçtiğine çevirir. Oynatıcıyı kapatırsan kaldığı yerden sürer.
- **Videoya gömer:** Altyazısı içinde bir `.mkv` kopyası yazar. Orijinal dosyaya dokunmaz.
- **Bana video seç:** İzlediklerin arasından en çok beğenilen, rastgele ya da en kötülerden birini açar. Uzun ya da kısa video isteyebilirsin.
- **İstatistik:** En çok izlediklerin ve beğendiklerin; gün, hafta, ay ve yıla göre.
- **VLC'nin motoru:** Görüntüyü açık kaynak libVLC oynatır. Ayrıca VLC kurman gerekmez.

## Kurulum
1. `SLMediaPlayer-Setup-1.0.1.exe` dosyasını indir ve çalıştır. Yönetici izni gerekmez.
2. Kurulum dosyası imzalı değil. SmartScreen uyarırsa **Ek bilgi → Yine de çalıştır**.
3. Altyazıyı ilk istediğinde gereken bileşenler onayınla iner: NVIDIA kartta yaklaşık 3,4 GB, diğerlerinde 2,3 GB. Sonrasında altyazı için internet gerekmez.

Windows 10 ve 11 (64-bit). NVIDIA kart olmadan da altyazı üretir, çok daha yavaş.

## Gizlilik
Hesap ve telemetri yok. Program açılışta yalnızca GitHub'daki sürüm listesine bakar; Ayarlar'dan kapatabilirsin. Videoların ve izleme geçmişin bilgisayarından çıkmaz.

## Lisanslar
Kullanılan bileşenler [LISANSLAR.txt](LISANSLAR.txt) dosyasında. Çeviri modeli NLLB-200 (CC-BY-NC 4.0) ticari kullanıma kapalıdır. VideoLAN ile bağlantısı yoktur.
