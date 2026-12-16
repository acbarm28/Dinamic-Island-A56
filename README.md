# A56 Dynamic Island (One UI 9 / Android 17) — LSPosed Module Source

Paket ini berisi *source code* proyek Android Studio / Gradle untuk modul LSPosed **Dynamic Island** (animasi *spring*, *audio visualizer bar*, *album art*, serta kontrol *play/pause* dan *next*).

> **Catatan:** Lingkungan ini tidak memiliki akses ke *repository* Maven/Gradle eksternal maupun *signing key* Android untuk mengompilasi file `.apk` final secara langsung. Anda perlu mengompilasi paket `.zip` ini menjadi `.apk` menggunakan **Android Studio** (atau Gradle dengan akses internet) sebelum memasangnya di perangkat.

## Cara Build Menjadi `.apk`
1. Ekstrak file `.zip` ini ke folder kerja Anda.
2. Buka folder proyek di **Android Studio** (pastikan Android SDK 35 dan JDK 17 terpasang).
3. Tunggu sinkronisasi Gradle selesai, lalu klik **Build > Build Bundle(s) / APK(s) > Build APK(s)**.
4. Pindahkan hasil `.apk` ke Galaxy A56, instal, aktifkan di **LSPosed** dengan *scope* **`com.android.systemui`**, lalu *reboot* atau *restart* System UI.
