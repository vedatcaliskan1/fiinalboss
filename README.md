# Ödeme Alma Sitesi — Netlify Kurulumu

## Bu zip'te ne var?
- `index.html` — Alıcı Ad Soyad, Alıcı Banka Adı, Alıcı IBAN No gösteren ve
  müşterinin dekont (PDF/JPG/PNG) yükleyebildiği ana sayfa.
- `admin.html` — şifreyle korunan, bu üç bilgiyi düzenleyebildiğin ve gönderilen
  tüm dekontları "Dekontlar" bölümünde görebildiğin yönetici paneli.
- `netlify/functions/` — verinin GERÇEKTEN sunucuda saklanmasını sağlayan kod.
  Bu olmadan admin panelindeki değişiklikler hiçbir yere kaydedilmez.

İlk admin şifresi: **admin123** — panelden hemen değiştir.

## ÇOK ÖNEMLİ — Deploy yöntemi
Bu site çalışması için Netlify'ın gerçek bir "build" adımı çalıştırması şart
(fonksiyonların ihtiyaç duyduğu paketi kurması için). Bu yüzden:

**Sürükle-bırak (drag & drop) İLE DEPLOY ETME — çalışmaz.**

Bunun yerine GitHub üzerinden bağla (tek seferlik, ~5 dakika):

1. github.com'da ücretsiz hesap aç (yoksa).
2. **New repository** ile boş bir repo oluştur.
3. Repo sayfasında **Add file → Upload files** ile bu klasördeki TÜM dosya ve
   klasörleri (netlify.toml, package.json, index.html, admin.html, netlify/
   klasörünün tamamı) yükle ve **Commit changes** de.
4. Netlify'da: **Add new site → Import an existing project → Deploy with
   GitHub**, az önce oluşturduğun repoyu seç. Netlify `netlify.toml`'u
   otomatik okuyacak, ekstra ayar yapmana gerek yok.
5. Deploy bitince (Netlify "Published" yazınca) siten hazır. `/admin.html`
   yolundan panele giriş yapabilirsin.

## Test etme sırası
1. `senin-siten.netlify.app/admin.html` → `admin123` ile giriş yap.
2. Bilgileri gir, **Kaydet**'e bas → "Kaydedildi" mesajını gör.
3. Ana sayfayı (`senin-siten.netlify.app`) aç, bilgilerin göründüğünü doğrula.
4. Ana sayfadan bir test dosyası yükleyip **Dekontu Gönder**'e bas.
5. Admin paneline dön, **Dekontlar** bölümünde az önce yüklediğin dosyayı gör.

Bir adımda hata alırsan, Netlify'daki **Functions** sekmesinden ilgili
fonksiyonun (örn. admin-login) loglarına bakıp hata mesajını paylaş.
