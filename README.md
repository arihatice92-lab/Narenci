# Narenci – Sanat Galerisi & Atölye Platformu

Kocaeli Üniversitesi Teknoloji Fakültesi · Bilişim Sistemleri Mühendisliği · **TBL303 Web Tasarımı** (2026–2027 Güz) dersi, hazır şablon tabanlı responsive web sitesi projesi.

- **Canlı site:** https://arihatice92-lab.github.io/Narenci/
- **Tasarım ve geliştirme:** Hatice ARI (241307071), bireysel proje
- **Şablon:** [Eduleb – Education HTML Template](https://themewagon.com/themes/eduleb/) (Bestwpware, MIT lisansı)
- **Sektör:** Sanat galerisi; resim, seramik ve heykel eserleri ile atölye eğitimleri

## Özellikler

| İster | Narenci'deki karşılığı |
|---|---|
| Responsive tasarım | Bootstrap 5.3.2 ızgarası, esnek görseller, mobil menü |
| Menü ve alt menüler | Ürünlerimiz (Resim, Seramik, Heykel), Birimlerimiz (Sergi Salonu, Atölyeler, Eğitmenler); Hakkımızda, Misyon-Vizyon, İletişim tek tıkla |
| Otomatik slider | 3 öğeli carousel (5,5 sn); görsel, başlık ve düğme detay sayfasına gider |
| Detay sayfaları | 10 eser ve 5 atölye: açıklama, özellikler, fiyat/ücret, görseller, atölyelerde ön kayıt formu |
| Duyurular | Ana sayfada 5, toplam 8 duyuru; modal pencere, PDF/Word/görsel ekler; "Daha Fazla" sayfası en yeniden en eskiye sıralı |
| İletişim | Google Haritalar'da konum, başlık/içerik alanlı şikayet ve öneri formu (e-posta önizlemesi) |
| Header / Footer | Tüm sayfalarda aynı; footer'da adres, telefon, sosyal medya, tasarımcı bilgisi, tanıtım |
| Yönetim paneli (sunucu kodsuz) | 7 arayüz: giriş, panel, eserler, atölyeler, duyuru ekle, istatistik, mesajlar |
| Grafikler | Rakamlarla Narenci: 9 Chart.js grafiği, yüzde ve sayı etiketleri, sayaçlar |
| Erişilebilirlik | "İçeriğe geç" bağlantısı, klavyeyle açılan alt menüler, odak halkası, ARIA, WCAG AA kontrast, hareket azaltma |

Ek özellikler: duyuru ekleri, liste araçları (arama, sıralama, dal filtresi), form önizlemesi, verilerden sayfa üretimi.

## Teknolojiler

HTML5, CSS3, JavaScript · Bootstrap 5.3.2 · jQuery 1.12.4 · Chart.js 4.4.1 · WOW.js · Magnific Popup · OwlCarousel · Themify ve Font Awesome simgeleri · Python 3 (yalnızca standart kütüphane, sayfa üretimi için)

## Klasör yapısı

```
├── index.html, resim.html, ...   Üretilen site sayfaları (27 adet)
├── admin/                        Yönetim paneli arayüzleri (7 adet)
├── assets/
│   ├── css/  js/  img/           Şablon ve özgün stil/betikler, görseller
│   └── ekler/                    Duyuru ek dosyaları (PDF, Word, görsel)
├── src/
│   ├── pages/                    Sayfa kaynakları
│   ├── partials/                 Ortak header ve footer
│   └── data/                     JSON içerik (eser, atölye, duyuru, istatistik, ...)
├── build.py  uretici.py  yonetim.py   Sayfa üreticileri
└── gorsel-listesi.txt            Sitenin beklediği görsel dosyaları
```

## Yeniden üretme ve yerelde çalıştırma

Sayfalar `src/` altındaki kaynaklardan üretilir. Bir içeriği değiştirmek için ilgili JSON veya sayfa kaynağını düzenleyip şunu çalıştırın:

```bash
python3 build.py
```

Yerelde görüntülemek için:

```bash
python3 -m http.server 8000
# tarayıcıda http://localhost:8000
```

- Site adı, e-posta, telefon, adres, sosyal medya bağlantıları ve harita konumu `build.py` içindeki `SITE` bölümünde tutulur.
- Eser, atölye, eğitmen, sergi, duyuru ve istatistik verileri `src/data/*.json` dosyalarındadır.
- Üretilen HTML dosyalarını elle düzenlemeyin; bir sonraki üretimde üzerine yazılır.

## Yönetim paneli hakkında

`admin/` altındaki sayfalar ders isterleri gereği **sunucu kodu içermez**. Formlar veri girişine uygun alanlar, doğrulama (dosya türü, 5 MB sınırı) ve önizleme sağlar; veriyi sunucuya göndermez ve kaydetmez. Gerçek bir sistemde bu arayüzler bir içerik yönetim sistemine veya API'ye bağlanabilir.

## Örnek içerik uyarısı

Eserler, sanatçılar, eğitmenler, sergiler, duyurular, istatistikler, fiyatlar, telefon numarası, e-posta ve sosyal medya hesapları ders projesi için hazırlanmış **örnek ve kurgusal içeriktir**. İletişim formu gerçek e-posta göndermez.

## Görsel kaynakları

Fotoğraflar [Unsplash License](https://unsplash.com/license) ve [Pixabay Content License](https://pixabay.com/service/license-summary/) kapsamında kullanılmıştır. Mat Çaydanlık görseli Pixabay'de yapay zekâ ile oluşturulmuş içerik olarak işaretlidir.

| Görsel | Fotoğrafçı | Kaynak | Bağlantı |
|---|---|---|---|
| Narenci Işığı | Nik Shuliahin | Unsplash | [bağlantı](https://unsplash.com/photos/an-abstract-painting-of-orange-yellow-and-purple-colors-Hn4T2zVXMwk) |
| Yağlıboya Resim | Europeana | Unsplash | [bağlantı](https://unsplash.com/photos/festive-garland-of-fruit-and-flowers-8xd8LoQJyFk) |
| Kıyıda Sabah | Henrik Dønnestad | Unsplash | [bağlantı](https://unsplash.com/photos/abstract-painting-t2Sai-AqIpI) |
| Mavi Saat | Museum of New Zealand Te Papa Tongarewa | Unsplash | [bağlantı](https://unsplash.com/photos/moonlit-night-with-pine-trees-and-a-house-Pq2svDLUR4A) |
| Portre Modelajı | Elijah Crouch | Unsplash | [bağlantı](https://unsplash.com/photos/a-clay-bust-depicts-a-persons-profile-zIozLE6wtKw) |
| Heykel Denge | Ricardo Gomez Angel | Unsplash | [bağlantı](https://unsplash.com/photos/3d-cube-wallpaper-ZUwXnS7K7Ok) |
| Heykel Anka | Eugene Chystiakov | Unsplash | [bağlantı](https://unsplash.com/photos/sitting-woman-statue--xC-siurGzY) |
| Heykel Dalga | G Creates | Unsplash | [bağlantı](https://unsplash.com/photos/swirl-gold-statue-near-seashore-under-white-and-blue-sky-zXcnnGUf8D0) |
| Seramik Tabak | Jerryblessed | Pixabay | [bağlantı](https://pixabay.com/tr/photos/pi%C5%9Fmi%C5%9F-toprak-tabak-kil-plaka-10563449/) |
| Seramik Kase | sweetlouise | Pixabay | [bağlantı](https://pixabay.com/tr/photos/tas-seramik-vazo-dekorasyon-renkli-3694082/) |
| Seramik Çaydanlık | Ray_Shrewsberry | Pixabay | [bağlantı](https://pixabay.com/tr/illustrations/ai-olu%C5%9Fturuldu-%C3%A7aydanl%C4%B1k-%C3%A7ay-8915609/) |
| Heykel Sarmal | Kamil Klyta | Unsplash | [bağlantı](https://unsplash.com/photos/a-statue-of-a-person-riding-a-horse-mGI44lx164c) |
| Atölye Seramik | Taylor Heery | Unsplash | [bağlantı](https://unsplash.com/photos/pottery-wheel-with-clay-and-tools-ZSgWcW70cTs) |
| Atölye | Udara | Unsplash | [bağlantı](https://unsplash.com/photos/a-person-in-a-shop-1OxwocTKmWU) |
| Eğitmen 1 | Aedrian Salazar | Unsplash | [bağlantı](https://unsplash.com/photos/person-holding-white-plastic-cup-with-brown-liquid-BshM9VkzGw8) |
| Eğitmen 2 | Anne Nygård | Unsplash | [bağlantı](https://unsplash.com/photos/hands-shaping-ceramic-bowl-rim-G4IB-r6nsJI) |
| Eğitmen 3 | Earl Wilcox | Unsplash | [bağlantı](https://unsplash.com/photos/person-in-blue-denim-jeans-making-clay-pot-7ZK_CuHroq4) |
| Tablo | Europeana | Unsplash | [bağlantı](https://unsplash.com/photos/a-painting-of-a-field-with-trees-and-clouds-eJfePsKHbsw) |
| Heykel Taş ve Metal | Daria Shepeleva | Unsplash | [bağlantı](https://unsplash.com/photos/a-bronze-sculpture-of-a-face-with-flowing-hair-M_hZeGdbKPg) |
| Sulu Boya Temelleri | Rahul Pandit | Unsplash | [bağlantı](https://unsplash.com/photos/person-holding-black-and-yellow-scissors-PGYT3vAPRdI) |
| Çarkta Seramik Temelleri | Courtney Cook | Unsplash | [bağlantı](https://unsplash.com/photos/person-in-white-shirt-and-blue-denim-jeans-QRVSQH7OeX4) |

## Lisans ve atıflar

- Şablonun tasarımı ve kodu © Bestwpware, [MIT lisansı](https://themewagon.com/themes/eduleb/) kapsamındadır.
- Bu projedeki özgün içerik, düzenleme ve kodlar ders projesi kapsamında hazırlanmıştır.
- Fotoğrafların hakları ilgili fotoğrafçılara aittir.
