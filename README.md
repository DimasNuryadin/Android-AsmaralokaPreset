# Asmaraloka Preset

Aplikasi Android berbasis Java untuk menjelajahi, memilih, dan membeli katalog preset foto (seperti Lightroom preset) dengan dukungan autentikasi pengguna, pencatatan riwayat transaksi, dan pengiriman konfirmasi melalui email.

---

## Fitur Utama

- **Splash Screen & Autentikasi**
  - Registrasi dan login menggunakan Email & Password melalui **Firebase Authentication**.
  - Dukungan login dengan akun Google menggunakan **FirebaseUI Auth**.
- **Katalog & Detail Preset**
  - Halaman **Discover** (`HomeFragment`) menampilkan daftar preset unggulan (*Faded*, *Genesis*, *Orange Teal*, *Black White*, *Travel*).
  - Halaman koleksi/paket tambahan (`MoodyFall`, `Pack`) yang mencakup preset seperti *Kyoto*, *Moody Vol. 3*, *Travel Film Maker*, *Rustic Wedding*, dan *Sahara*.
  - Halaman detail preset (`MainActivity`) untuk melihat pratinjau, nama, harga, dan melanjutkan ke pembelian.
- **Pembayaran & Notifikasi Email**
  - Pemilihan metode pembayaran dan pengisian alamat email penerima (`PembayaranActivity`).
  - Penyimpanan data transaksi ke **Firebase Realtime Database** (`dbUsers/<userId>/pembayaran`).
  - Pengiriman email otomatis setelah pembayaran berhasil menggunakan **JavaMail API** (`JavaMailAPI`).
- **Riwayat Transaksi**
  - Halaman **Riwayat Transaksi** (`GalleryFragment`) yang menampilkan daftar transaksi dari Firebase Realtime Database menggunakan `RecyclerView`.
- **Pengaturan & Logout**
  - Halaman **Setting** (`SlideshowFragment`) dengan fitur logout akun Firebase dan Google AuthUI.

---

## Teknologi & Dependensi

- **Bahasa**: Java (Java 8)
- **Android SDK**:
  - `compileSdkVersion`: 30
  - `minSdkVersion`: 21
  - `targetSdkVersion`: 30
- **AndroidX & UI**:
  - `appcompat:1.2.0`, `material:1.2.1`, `constraintlayout:2.0.4`, `cardview:1.0.0`, `recyclerview:1.0.0`
  - Android Navigation Component (`navigation-fragment:2.3.1`, `navigation-ui:2.3.1`)
  - Lifecycle ViewModel & LiveData (`2.2.0`)
- **Firebase**:
  - Firebase Authentication (`firebase-auth:18.1.0`) & FirebaseUI Auth (`firebase-ui-auth:4.3.1`)
  - Firebase Realtime Database (`firebase-database:18.0.1`)
  - Firebase Storage (`firebase-storage:18.1.1`)
  - Firebase Analytics (via `firebase-bom:26.1.0`)
- **Email**:
  - JavaMail untuk Android (`app/libs/activation.jar`, `app/libs/additionnal.jar`, `app/libs/mail.jar`)

---

## Struktur Proyek

```text
app/
├── libs/                                  # Library JavaMail (activation, additionnal, mail)
├── google-services.json                   # Konfigurasi Firebase proyek Android
└── src/main/
    ├── AndroidManifest.xml
    ├── java/com/example/asmaralokapreset/
    │   ├── SplashScreen.java              # Layar pembuka (LAUNCHER)
    │   ├── ActivityLogin.java             # Login Email & Google
    │   ├── ActivityRegister.java          # Registrasi pengguna baru
    │   ├── ActivityUtama.java             # Navigation Drawer utama
    │   ├── MainActivity.java              # Detail preset
    │   ├── MoodyFall.java                 # Koleksi preset MoodyFall
    │   ├── Pack.java                      # Koleksi paket preset
    │   ├── PembayaranActivity.java        # Proses checkout & simpan transaksi
    │   ├── PembayaranBerhasil.java        # Konfirmasi pembayaran sukses
    │   ├── JavaMailAPI.java               # Pengiriman email via JavaMail
    │   ├── Utils.java                     # Konfigurasi akun pengirim email
    │   ├── DataRiwayatPembayaran.java     # Model data transaksi
    │   ├── UsersAdapter.java              # Adapter RecyclerView riwayat pembayaran
    │   ├── adapter/PresetAdapter.java     # Adapter daftar preset
    │   ├── model/DataPreset.java          # Model data preset
    │   └── ui/
    │       ├── home/                      # HomeFragment (Discover) & HomeViewModel
    │       ├── gallery/                   # GalleryFragment (Riwayat Transaksi) & GalleryViewModel
    │       └── slideshow/                 # SlideshowFragment (Setting / Logout) & SlideshowViewModel
    └── res/                               # Layout XML, drawable, font, navigation, values
```

---

## Cara Menjalankan Proyek

### Prasyarat
- **Android Studio** (disarankan versi yang mendukung Android Gradle Plugin `4.1.1` dan Gradle Wrapper proyek).
- **JDK 8**.
- Perangkat Android fisik atau Emulator dengan **Android 5.0 (API 21)** atau lebih tinggi.

### Langkah Setup
1. **Clone repositori**
   ```bash
   git clone <url-repositori-anda>
   cd Android-AsmaralokaPreset
   ```
2. **Konfigurasi Firebase**
   - Pastikan `app/google-services.json` sesuai dengan proyek Firebase Anda.
   - Di Firebase Console, aktifkan:
     - **Authentication** (metode *Email/Password* dan *Google Sign-In*).
     - **Realtime Database** (sesuaikan *Database Rules* untuk node `dbUsers`).
3. **Konfigurasi Pengirim Email (`Utils.java`)**
   - Buka `app/src/main/java/com/example/asmaralokapreset/Utils.java` dan sesuaikan alamat email serta kredensial pengirim yang digunakan oleh `JavaMailAPI`.
   - > **Catatan Keamanan:** Jangan menyimpan kredensial email produksi secara langsung di dalam kode sumber atau repositori publik. Gunakan App Password / mekanisme konfigurasi yang aman untuk rilis produksi.
4. **Build & Run**
   - Buka proyek di Android Studio, tunggu Gradle Sync selesai, lalu klik **Run**, atau jalankan melalui terminal:
     ```bash
     ./gradlew assembleDebug
     ```
     *(Di Windows PowerShell/CMD gunakan `.\gradlew.bat assembleDebug`)*
