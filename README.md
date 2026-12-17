# Bilişim Kulübü Sunucusu (BSAT 2026)

- **Ad Soyad:** Furkan Altunel
- **Port:** 8067

## Adım Özeti

1. **Makineyi Tanıma:** `free`, `df`, `nproc` ve `ip` komutları ile sistemin bellek, disk, çekirdek ve ağ bilgileri `kanitlar/1-makine.txt` dosyasına kaydedildi.
2. **Kulüp Klasörü:** `kulup` grubu oluşturularak kullanıcı gruba eklendi; `/srv/kulup` klasörünün sahibi ve izinleri (`drwxrwxr-x`) ayarlandı.
3. **Web Sunucusu:** Nginx kuruldu, `8067` portunu ve `/srv/kulup` kök dizinini kullanacak şekilde yapılandırılıp servis etkinleştirildi.
4. **Duyuru Betiği ve Cron:** `duyurular.txt` içeriğinden HTML sayfası üreten `duyuru.sh` betiği yazıldı, çalıştırma izni verildi ve her 5 dakikada bir çalışması için cron'a eklendi.
5. **Ağdan Kontrol:** `ss` ve `grep` ile `8067` portunun dinlendiği doğrulandı, `curl -I` ile `200 OK` yanıtı alındı.
6. **Günlükler:** `journalctl` ile Nginx servis kayıtlarının, `tail` ile erişim günlüğünün son 5 satırı `kanitlar/6-gunluk.txt` dosyasına kaydedildi.
7. **Yedek Alma:** `/srv/kulup` klasörü `tar` ile tarihli arşiv (`kulup-2026-12-17.tar.gz`) olarak `~/yedek` altına yedeklendi ve içeriği listelendi.

## Yapay Zekâ Kullanımı

Adımların komut diziliminde, `duyuru.sh` betiğindeki eksik satırların tamamlanmasında ve SSH anahtarı/Git push sorunlarının giderilmesinde yapay zekâdan destek alındı. Komutlar terminalde tek tek çalıştırılıp çıktıları doğrulandı.
