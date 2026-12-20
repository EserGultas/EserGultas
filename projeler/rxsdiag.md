[Eser Gültaş](https://github.com/EserGultas) / `rxsdiag`

# RxsDiag

**Çevrimdışı sunucu envanteri ve donanım teşhisi**

Bir RAID denetleyicisi disk hatası bildirdiğinde sahadaki ilk soru hangi fiziksel yuvanın kontrol edileceği. RxsDiag, denetleyici verisi erişilebilirse diskin konumunu envanterle birlikte gösterir.

## Tarama nasıl çalışıyor?

1. Python tabanlı komut satırı aracı Linux üzerinde işlemci bilgilerini `lscpu` ile toplar. Erişim varsa `ssacli` üzerinden RAID denetleyicisini ve disk konumlarını okur.
2. PySide6 masaüstü arayüzü önceki taramaları, bileşenleri ve her ölçümün kaynağını gösterir. Ayrıcalıklı işlemler için ayrı bir systemd servisi kullanılır.
3. Kullanıcı tarama kimliğiyle ilgili kaydı seçer ve JSON, CSV veya PDF raporu oluşturur.

## Saha raporunda gizlilik

Ham envanter cihazı tanımlayabilecek bilgiler içerir. Paylaşım kopyasında seri numaraları, WWN ve yönetim adresleri maskelenir. Ham komut çıktıları çıkarılır. Ölçüm değerleri ve tanınan yuva adresleri korunur. Böylece teknisyen disk konumunu raporda görebilir.

**Hedef ortam** · Ubuntu 24.04 x86-64 · Python 3.12 · PySide6
