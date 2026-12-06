# Bilişim Kulübü Sunucusu

Bilişim Sistemleri Altyapı ve Teknolojileri dersi dönem ödevi kapsamında kurulan; Nginx ile yayın yapan, duyuruları cron ile kendiliğinden güncelleyen kulüp web sunucusu.

Ad: Ömer Faruk Gümüş
Port: 8019

## Canlı Önizleme
* Sunucu yerelde çalışır: `http://localhost:8019`

## Yapılanlar
* **Makine (Adım 1):**  `free -h`, `df -h /`, `nproc`, `ip -br a` ile makineyi inceledim. 7.6 GB bellek, 12 çekirdek, diskin %1 dolu, IP adresi 172.24.252.220.
* **Kulüp klasörü (Adım 2):** `kulup` grubunu açtım, kendimi ekledim, `/srv/kulup` klasörünü `chmod 775` ile ayarladım. Yani sahip ve grup okuyup yazabilir ve girebilir, diğerleri yalnızca okuyup girebilir. 
* **Nginx (Adım 3):** Nginx'i kurdum, portu `8019`'a, klasörü `/srv/kulup`'a çevirdim. `nginx -t` ile denetledim, `systemctl` ile açılışta başlayacak şekilde ayarladım.
* **Duyuru betiği ve cron (Adım 4):**  `duyuru.sh`, `duyurular.txt` satırlarını sayıp `index.html` üretiyor. Cron her 5 dakikada bir çalıştırıyor.
* **Ağdan kontrol (Adım 5):** `ss` ile 8019 portunun dinlendiğini, `curl -I` ile 200 kodunu aldığımı gördüm.
* **Günlükler (Adım 6):** `journalctl` ile nginx servisinin kayıtlarına, `access.log` ile gelen isteklere baktım. Bir satırda `GET /` isteği 200 kodunu almıştı.
* **Yedek (Adım 7):** `tar` ile `/srv/kulup` klasörünü `kulup-2026-12-06.tar.gz` adlı arşive yedekledim, içini açmadan listeledim.

## Dosya Yapısı
* `duyuru.sh` — duyurular.txt'den index.html üreten betik
* `duyurular.txt` — her satırda bir duyuru
* `kanitlar/` — her adımın komut çıktılarını içeren kanıt dosyaları
* `README.md` — bu dosya

## Yerelde Çalıştırma
1. Depoyu klonlayın: `git clone git@github.com:omerfaruk-55/bsat-kulup-sunucu.git kulup-sunucu`
2. Nginx'i kurup `/srv/kulup` klasörünü yayınlayacak şekilde ayarlayın.
3. `duyuru.sh` betiğini cron'a ekleyin.

## Yapay Zekâ Kullanımı
## Yapay Zekâ Kullanımı
Ödevi bir yapay zekâ asistanıyla adım adım yaptım. Komutların ne işe yaradığını ona sorarak uyguladım, çıktıları birlikte okuduk ve hata aldığımda mesajı gösterip nedenini sordum.README'yi kendi sözlerimle yazdım.
