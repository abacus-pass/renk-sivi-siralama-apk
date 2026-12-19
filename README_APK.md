# Renk & Sıvı Sıralama - Android APK ve AdMob Kurulum Rehberi

Bu proje **Capacitor + Google AdMob** kullanılarak doğrudan `.apk` veya Google Play Store için `.aab` çıktısı alacak şekilde hazırlanmıştır.

## 1. Gereksinimler
- Node.js (v18+)
- Android Studio (Android SDK dahil)

## 2. Kurulum ve APK Alma Adımları
Proje klasöründe terminali açın ve sırayla çalıştırın:

```bash
npm install
npx cap add android
npx cap sync android
npx cap open android
```

Android Studio açıldığında:
- **Test APK almak için:** Üst menüden `Build > Build Bundle(s) / APK(s) > Build APK(s)`
- **Play Store'a yüklemek için:** `Build > Generate Signed Bundle / APK > Android App Bundle (.aab)`

## 3. Gerçek Google AdMob ID'lerini Ekleme

1. `android/app/src/main/AndroidManifest.xml` dosyasında `<application>` etiketi içine Google AdMob Uygulama Kimliğinizi ekleyin:

```xml
<meta-data
    android:name="com.google.android.gms.ads.APPLICATION_ID"
    android:value="ca-app-pub-XXXXXXXXXXXXXXXX~YYYYYYYYYY"/>
```

2. `www/index.html` dosyasındaki `ADMOB_CONFIG` bölümünde bulunan Google Test ID'lerini kendi gerçek Banner, Interstitial ve Rewarded birim kimliklerinizle değiştirin ve `isTesting: true` değerlerini `false` yapın:
   - **Banner ID:** Alt reklam alanı
   - **Interstitial ID:** Her 2 bölümde bir bölüm sonu geçiş reklamı
   - **Rewarded ID:** `+1 Ek Şişe`, `+1 / Tüm Canları Doldur`, `İpucu`, `Geri Al` ve `2× Puan` ödüllü reklamları

3. Değişiklik sonrası `npx cap sync android` çalıştırıp tekrar derleyin.
