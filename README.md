# Bilişim Kulübü Sunucusu

Ad Soyad: Melike İrem Gevşemez
Port: 8002
GitHub: mellonamin21

Bu depo, Bilişim Sistemleri Altyapı ve Teknolojileri dersi dönem ödevi için kurduğum kulüp web sunucusunun kayıtlarını içerir. Sunucu kendi Ubuntu ortamımda çalışıyor.

## Adım 1: Makine bilgisi
free -h, df -h /, nproc ve ip -br a komutlarıyla makineyi tanıdım. Makinede 15 GB bellek var, kök dizin (/) diskinin %1'i dolu, 16 işlemci çekirdeği var ve IP adresim 172.27.220.222. Çıktıları kanitlar/1-makine.txt dosyasına kaydettim.
## Adım 2: Kulüp klasörü
kulup grubunu oluşturdum ve kendi kullanıcımı bu gruba ekledim. /srv/kulup klasörünü açıp sahibini ben, grubunu kulup yaptım. İzinleri 775 (drwxrwxr-x) yaptım: ben ve grup okuyup yazabiliyor, diğerleri yalnızca okuyup girebiliyor.

## Adım 3: Web sunucusu
Nginx'i apt ile kurdum. Ayar dosyasında portu 8002 olarak, sayfa klasörünü de /srv/kulup olarak değiştirdim. nginx -t ile ayarı denetleyip servisi yeniden başlattım ve systemctl enable ile açılışta kendiliğinden başlayacak şekilde ayarladım.

## Adım 4: Duyuru betiği
duyurular.txt dosyasındaki duyurulardan duyuru.sh betiği ile /srv/kulup/index.html sayfasını üretiyorum. Betikte duyuru sayısını cat ile wc -l'i boruyla birleştirerek, zamanı da date komutuyla aldım. Betiğe chmod +x ile çalıştırma izni verdim ve crontab'a tam yolla her 5 dakikada bir çalışacak şekilde ekledim (*/5 * * * *). duyurular.txt'ye yeni satır ekleyince sayfanın kendiliğinden güncellendiğini gördüm.

## Adım 5: Ağdan kontrol
ss -tln ile 8002 portunun hem IPv4 hem IPv6 üzerinde dinlendiğini gördüm. curl -I ile localhost:8002'ye istek attım ve HTTP/1.1 200 OK yanıtını aldım. Tarayıcıdan da sayfanın açıldığını kontrol ettim.

## Adım 6: Günlükler
journalctl -u nginx -n 5 ile servisin son olaylarını (durdurma ve yeniden başlatma) gördüm. /var/log/nginx/access.log dosyasının son satırlarında curl ve tarayıcı isteklerimi buldum. Satırlarda istek yapanın IP'si (::1, yani kendi makinem), zaman, istenen sayfa ve yanıt kodu var. Tarayıcının otomatik istediği /favicon.ico için 404 döndüğünü de gördüm.

## Adım 7: Yedek
~/yedek klasörünü oluşturdum ve tar -czf ile /srv/kulup klasörünü kulup-2026-12-12.tar.gz adıyla yedekledim. Dosya adındaki tarihi $(date +%F) ile otomatik aldım. tar -tzf ile arşivin içini açmadan listeledim.

## Yapay zekâ kullanımı
Ödevde Claude (Anthropic) yapay zekâ asistanını kullandım. Atladığım adımları bulmak, komutların ne işe yaradığını anlamak ve çıktıları (günlük satırları, tar uyarısı, curl başlıkları) yorumlamak için yardım aldım. Komutları kendi terminalimde kendim çalıştırdım ve çıktıları kendim okudum.
