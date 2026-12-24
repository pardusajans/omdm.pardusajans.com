# omdm.pardusajans.com

OMDM (Pardus Ajans dış mekan mobil LED reklam araçları) kurumsal sitesi.

Site, 2019 tarihli WordPress 4.9 kurulumunun (Invento teması, WPBakery /
Visual Composer, Revolution Slider) yedeğinden **statik HTML** olarak
dışa aktarılmıştır. Vercel'de build adımı olmadan, PHP/veritabanı
gerektirmeden doğrudan yayınlanır.

## İçerik

- `index.html` — Ana sayfa
- `hakkimizda/`, `urunler/`, `sss/`, `iletisim/`, `haberler/` — sayfalar
- `portfolio/` — ürün/portfolyo detay sayfaları (15 adet)
- `category/`, `tag/` — blog kategori/etiket arşivleri
- `portfolio.html` — portfolyo arşivi
- `wp-content/`, `wp-includes/` — tema, eklenti ve medya dosyaları (statik)
- `404.html` — bulunamadı sayfası
- `vercel.json` — Vercel yapılandırması (trailing slash + cache başlıkları)

## Kaynak

- Site yedeği: `pardusajans.com/omdm.pardusajans.com.rar` (WordPress 4.9.10)
- Veritabanı: `pardusajans.com/par1267_omdm.sql.gz`
- Dönüştürme: WordPress yedeği lokal olarak (PHP + MySQL) çalıştırılıp
  wget ile statik kopya alınmış, URL'ler site-köküne göre göreli hâle
  getirilmiştir. (`http://127.0.0.1:8088` → `/`)

## Statik sürüme özgü notlar

- WordPress yönetim paneli, yorumlar, arama ve form gönderimi yoktur
  (iletisim sayfası yalnızca adres + Google Maps içerir).
- Yönlendirme/URL yapısı orijinal permalink yapısıyla aynıdır:
  `/hakkimizda/`, `/portfolio/<slug>/`, `/<post-slug>/`, `/portfolio.html`.

## Vercel

- Proje: `omdm.pardusajans.com` (GitHub: `pardusajans/omdm.pardusajans.com` bağlı)
- Prod: https://omdmpardusajanscom.vercel.app
- Bağlı alan adı: `omdm.pardusajans.com` (DNS, Vercel'e yönlendirilmeli)

```bash
vercel --prod
```

Proje ayarları: Framework Preset **Other**, Root Directory **.**,
Build Command yok, Output Directory **.** (proje kökü).

Yayına alındıktan sonra Vercel projesine `omdm.pardusajans.com` alan adı
eklenmelidir (Domains → Add).
