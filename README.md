# SEFER TAKİP (UFUK KARAAHMETOĞLU) — Android projesi

Bu proje, sağlanan çevrimdışı web uygulamasını Android WebView içinde çalıştırır. Uygulamanın HTML/JavaScript arayüzü ve yerel kayıt mantığı korunmuştur. İnternet izni tanımlanmamıştır.

## APK oluşturma
1. Android Studio'yu açın.
2. **Open** ile bu klasörü (`SeferTakipAndroid`) seçin.
3. Gradle eşitlemesinin tamamlanmasını bekleyin (ilk açılışta Android Gradle Plugin indirilebilir).
4. **Build > Build Bundle(s) / APK(s) > Build APK(s)** seçin.
5. APK: `app/build/outputs/apk/debug/app-debug.apk`

## Telefona kurma
APK dosyasını telefona aktarın ve açın. Android, gerekirse bu kaynaktan uygulama yükleme izni ister.

## Notlar
- Minimum Android sürümü: Android 6.0 (API 23).
- Uygulama internet bağlantısı olmadan açılır.
- Veriler cihazın uygulama alanındaki WebView yerel depolamasında tutulur. Uygulamayı kaldırmak veya uygulama verilerini temizlemek kayıtları silebilir; uygulama içindeki yedekleme özelliğini düzenli kullanın.
- Bu teslim Android Studio kaynak projesidir; bu ortamda Android SDK/Gradle derleyicisi bulunmadığından APK ikilisi üretilmemiştir.
