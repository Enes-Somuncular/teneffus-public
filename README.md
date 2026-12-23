<div align="center">

  <img src="assets/icon.svg" alt="Teneffüs simgesi" width="88" height="88">

  # Teneffüs

  **Arkadaşlarla tek telefondan, elden ele oynanan parti oyunları. Tek başınayken de oynanacak dört oyun var.**

  Ücretsiz, reklamsız, üyeliksiz. Telefona kurulur, internetsiz de çalışır.

  [![Canlı Site](https://img.shields.io/badge/Canlı%20Site-Hemen%20Oyna-f59e0b?style=for-the-badge&logo=cloudflare&logoColor=white)](https://teneffus.ns-som.workers.dev/)
  [![Sürüm](https://img.shields.io/badge/Sürüm-v1.28.0-10b981?style=for-the-badge)](CHANGELOG.md)
  [![Gizlilik](https://img.shields.io/badge/Gizlilik-KVKK%20Notu-06b6d4?style=for-the-badge)](docs/PRIVACY.md)
  [![Lisans](https://img.shields.io/badge/Lisans-Tüm%20Hakları%20Saklıdır-475569?style=for-the-badge)](LICENSE)

</div>

## Ekran Görüntüleri

| Ana ekran | Vampir-Köylü | Kelime Sahtekarı | 2048 |
| :---: | :---: | :---: | :---: |
| <img src="assets/screenshots/hub.jpg" alt="Teneffüs ana ekranı: Bizim Ekip ve oyun kartları" width="200"> | <img src="assets/screenshots/vampir-koylu.jpg" alt="Vampir-Köylü oyun kurulumu" width="200"> | <img src="assets/screenshots/kelime-sahtekari.jpg" alt="Kelime Sahtekarı oyun kurulumu" width="200"> | <img src="assets/screenshots/2048.jpg" alt="2048 oyun tahtası" width="200"> |

## Oyunlar

### Arkadaşlarla

| Oyun | Kişi | Süre | Nasıl oynanır? |
| :--- | :---: | :---: | :--- |
| **Vampir-Köylü** | 4–16 | 10–25 dk | Gece vampirler avlanır, gündüz köy oylar. 9 rol: Vampir, Uşak, Köylü, Doktor, Dedektif, Avcı, Deli, İftiracı ve Fedai. |
| **Kelime Sahtekarı** | 3–12 | 5–12 dk | Herkes gizli kelimeyi bilir, sahtekar bilmez. Tek kelimelik ipuçlarıyla sahtekarı yakala. 10 kategoride 800 kelime. |
| **Casus Kim?** | 3–12 | 5–10 dk | Herkes aynı mekândadır, casus nerede olduğunu bilmez. Sorularla casusu bul. 72 mekân. |
| **Yasaklı Kelime** | 2–16 | 5–15 dk | 5 yasaklı kelimeyi kullanmadan anlat. Takımlı ya da takımsız oynanır. 360 kart. |

Kelime, mekân ve kart listelerine kendi eklediklerin de katılabilir.

### Tek başına

| Oyun | Süre | Nasıl oynanır? |
| :--- | :---: | :--- |
| **Beş Harf** | 2–5 dk | Gizli Türkçe kelimeyi 6 tahminde bul. Günün kelimesi ve serbest mod. |
| **2048** | 3–10 dk | Aynı sayıları birleştir, 2048'e ulaş. |
| **Blok Blok** | 3–10 dk | Parçaları yerleştir, satır ve sütunları patlat. |
| **Mayın Tarlası** | 2–8 dk | Üç zorluk ve herkese aynı olan günün tarlası. |

## Öne Çıkanlar

- **Bizim Ekip:** Ekibini bir kez kur, bütün parti oyunlarında hazır gelsin. Her oyuncunun çizilmiş bir karakteri var; isimler sonradan düzenlenir, sıra sürükleyerek değişir. O gün oynamayanı silmek yerine yedeğe sürükle, sonra tek dokunuşla geri al.
- **Gizlilik ekranları:** Telefon elden ele geçerken rolün yanlışlıkla görünmez.
- **Kaldığın yerden devam:** Yarım kalan oyun cihazında durur.
- **Ayarlar:** Ses, titreşim ve cihazdaki bütün kayıtları silme.

## Gizlilik

Oyuncu isimleri ve oyunlar cihazında kalır. Çerez, reklam ve üçüncü taraf takip yoktur. Sunucuda yalnızca anonim toplam sayılar tutulur. Neyin nereye gittiği [Gizlilik & KVKK Aydınlatma Notu](docs/PRIVACY.md)'nda yazar.

## Teknik Özet

| Katman | Kullanılan |
| :--- | :--- |
| Arayüz | React 19, TypeScript (strict), Tailwind CSS v4 |
| Derleme ve test | Vite 8, Vitest (204 test), ESLint |
| Çevrimdışı | Derlemede üretilen service worker |
| Sunucu | Cloudflare Workers, Durable Objects (topluluk sayaçları) |

Ayrıntılar [mimari belgesinde](docs/ARCHITECTURE.md).

## English Overview

**Teneffüs** ("school recess") is a mobile-first Turkish party game hub: four pass-and-play games played on a single phone, plus four single-player puzzles. It is an offline-capable PWA built with React 19, strict TypeScript, Tailwind CSS v4 and Vite 8, and runs on Cloudflare Workers.

- **Modular games:** each game is a lazily loaded module registered through a manifest.
- **Decoupled engines:** game rules are pure TypeScript functions, separate from React. The project has 204 Vitest tests.
- **Pass-and-play privacy:** hand-over shields and hold-to-reveal screens keep roles secret.
- **Minimal backend:** games run on the device; a Durable Object only keeps anonymous aggregate counters.

The application source code is private. This repository holds the project showcase, documentation, changelog and issue tracker.

## İletişim

- **E-posta:** [enesso.iletisim@icloud.com](mailto:enesso.iletisim@icloud.com?subject=Teneff%C3%BCs%20Geri%20Bildirim)
- **Hata ve öneri:** [GitHub Issues](https://github.com/Enes-Somuncular/teneffus-public/issues)

Diğer sürümler için [sürüm geçmişi](CHANGELOG.md) ve [yol haritası](ROADMAP.md). Açık kaynak bileşenler [`third-party`](third-party/README.md) klasöründedir.
