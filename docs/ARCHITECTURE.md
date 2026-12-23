# Mimari Bakış

Teneffüs, birbirinden bağımsız oyunları tek çatı altında toplayan bir React uygulamasıdır. Oyunların tamamı cihazda çalışır; sunucu yalnızca anonim topluluk sayaçlarını tutar.

## Oyun kayıt defteri

- Her oyun kendi modülündedir ve bir manifest ile ana ekrana bağlanır. Ana ekran kartı ve `/oyun/<oyun>` adresi bu manifestten oluşur.
- Oyunlar ayrı parçalar hâlinde yüklenir.

## Oyun motorları

- Kurallar ve durum geçişleri arayüzden ayrı, saf TypeScript fonksiyonlarıdır ve Vitest ile test edilir.
- Yarım kalan oyun cihaza kaydedilir ve ana ekrandan devam ettirilebilir.

## Ortak parçalar

- **Bizim Ekip:** Bütün parti oyunlarının kullandığı oyuncu ekibi. İsim düzenleme, rastgele kişi ekleme ve sürükleyerek sıralama içerir. Yedekler ayrı bir listede tutulur; oyunlar yalnızca oynayanları görür.
- **Gizlilik ekranları:** Telefon elden ele geçerken rolün yanlışlıkla görülmesini önleyen onay ve basılı tutarak açma bileşenleri.
- **Dokunma korumaları:** İstenmeyen yakınlaştırmayı, uzun basma menüsünü ve metin seçimini engeller; yazı alanlarına dokunmaz.

## Çevrimdışı çalışma

- Service worker derlemede üretilir ve bütün oyun parçalarını, görselleri ve yazı tiplerini önceden indirir. Hiç açılmamış bir oyun da internetsiz oynanır.
- Yayın sırasında eksik gelen dosyalar önbelleğe alınmaz; eski sürüm çalışmaya devam eder.

## Sunucu

- **Cloudflare Workers Static Assets:** Uygulama dosyalarını sunar.
- **`/api/stats`:** Topluluk sayaçları tek bir Durable Object'te toplanır. İstekler IP başına sınırlanır; IP adresi sayaçlara iletilmez.
- **Web-Yönet:** Bakım modu ve duyurular ayrı bir panelden okunur. Panele ulaşılamazsa uygulama son bilinen ayarla devam eder.

Neyin nereye gönderildiği [gizlilik notunda](PRIVACY.md) yazar.
