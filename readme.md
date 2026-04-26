# 🎮 Oyuncu Aksesuarları - E-Ticaret Arayüzü

Bu proje, oyuncu ekipmanları satan kurgusal bir e-ticaret sitesinin ön yüz (Front-end) tasarımıdır. Proje tamamen **HTML5** ve **Bootstrap 4.5** kullanılarak, modern ve mobil uyumlu (Responsive) web tasarım standartlarına göre geliştirilmiştir.

## 📂 Sayfa Yapıları

Proje 4 ana sayfadan oluşmaktadır:
- **`index.html` (Anasayfa):** Ziyaretçileri karşılayan geniş jumbotron (manşet) alanı.
- **`urunler.html` (Ürünler):** Bootstrap Grid sistemi (Grid) kullanılarak hazırlanan, ekran boyutuna göre (mobil, tablet, pc) şekil değiştiren ürün kartları.
- **`hakkimizda.html` (Hakkımızda):** Misyon ve vizyon bölümlerinin yan yana hizalandığı kurumsal bilgi sayfası.
- **`iletisim.html` (İletişim):** Google Maps entegrasyonu (Iframe) ve iletişim bilgilerinin yer aldığı bölüm.

## ✨ Öne Çıkan Teknik Özellikler

* **Grid Sistemi:** Ürün kartları ve içerikler `col-md-6`, `col-lg-4` gibi Bootstrap sınıflarıyla farklı cihaz ekranlarına kusursuz uyum sağlar.
* **Kusursuz Footer (Flexbox):** Sayfadaki içerik miktarı ne olursa olsun (`d-flex flex-column min-vh-100` ve `mt-auto` kombinasyonu ile) alt bilgi kısmı her zaman sayfanın en altında kalır.
* **Bileşenler:** Navigasyon menüleri, jumbotron, kart yapıları (Cards) ve butonlar Bootstrap 4.5'in kendi kütüphanesinden entegre edilmiştir.
