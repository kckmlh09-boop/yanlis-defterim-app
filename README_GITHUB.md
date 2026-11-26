# Yanlış Defterim — Android APK kaynak projesi

Bu depo GitHub Actions ile debug APK üretir. Bilgisayara Android Studio kurman gerekmez.

## GitHub'a yükleme
1. Yeni, boş ve Private bir GitHub deposu oluştur.
2. Bu ZIP'i aç.
3. ZIP'in içindeki TÜM dosya ve klasörleri depo köküne yükle. `.github/workflows/build-apk.yml` klasör yolunu koru.
4. Commit et. Actions sekmesinde `Build Yanlis Defterim APK` çalışır.
5. Başarılı çalıştırmanın sayfasında Artifacts bölümünden `yanlis-defterim-debug-apk` dosyasını indir.

## Uygulama
- TYT akışı: Türkçe, Tarih, Coğrafya, Felsefe, Din Kültürü, Matematik, Fizik, Kimya, Biyoloji.
- AYT akışı: Matematik, Fizik, Kimya, Biyoloji.
- Her fotoğraf çekme dokunuşu Android'in yerel kamera ekranını açar; aynı derste tekrar tekrar çekilebilir.
- Fotoğraflar ve denemeler cihazdaki IndexedDB'de saklanır. Uygulamayı kaldırmak veya uygulama verilerini temizlemek kayıtları silebilir; yedek al.
- AI kullanılmaz.

## Doğrulama sınırı
JSON, YAML, HTML/JS sözdizimi ve dosya yolları yerel olarak kontrol edilmiştir. Bu ortamda GitHub Actions çalıştırması veya gerçek Android cihaz testi yapılamadığı için APK'nın başarılı derleneceği ve kamera davranışı cihazda doğrulanmış değildir. İlk Actions çalıştırması gerçek derleme testidir.
