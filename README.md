# Kota Malam Hujan

Aplikasi Android (WebView) untuk animasi rileks "Kota Malam + Hujan" — kota di malam hari saat hujan, dengan 4 spot (Jalan Kota, Atap Gedung, Jendela Kafe, Tepi Danau), slider intensitas hujan, suara hujan (Web Audio), Mode Napas 4-4-6, dan sosok orang duduk sendiri di tengah hujan petir.

## Isi repo

- `index.html` — kode web animasi (sumber utama, satu file mandiri).
- `app/src/main/assets/index.html` — salinan yang dipakai aplikasi Android.
- `app/src/main/kotlin/id/mik/kotamalamhujan/MainActivity.kt` — Activity WebView fullscreen.
- `.github/workflows/android.yml` — build APK otomatis di GitHub Actions.

## Build

APK debug dibuild otomatis oleh GitHub Actions setiap push ke `main`:

- Artifact: `kota-malam-hujan-apk` (app-debug.apk)
- Release: tag `v1.0.<nomor run>` — unduh `app-debug.apk` dari halaman Releases.

Build lokal (butuh Android SDK + JDK 17):

```sh
./gradlew :app:assembleDebug
```

APK hasil: `app/build/outputs/apk/debug/app-debug.apk`.

## Detail aplikasi

- Package: `id.mik.kotamalamhujan`
- Version: 1.0 (versionCode 1)
- minSdk 24, targetSdk 34
- Izin: INTERNET (untuk Google Fonts saat online; offline tetap jalan dengan font fallback)
- Catatan: `gradle/wrapper/gradle-wrapper.jar` tidak disertakan di repo dan dibuat otomatis oleh workflow (`gradle wrapper`); build lokal dengan Gradle terinstal juga bisa.
