# MyRecyclerView

Demo RecyclerView di Android (Java): daftar presiden Indonesia dalam bentuk daftar, grid, dan kartu.

## Yang bisa dicoba

- Pilih **List**, **Grid**, atau **with CardView** dari menu untuk mengganti bentuk daftar.
- Ketuk **Favorite** atau **Share** pada tampilan kartu.

## Isi proyek

- `MainActivity.java`: mengganti bentuk tampilan
- `ListPresidentAdapter.java`: tampilan daftar
- `GridPresidentAdapter.java`: tampilan grid
- `CardPresidentAdapter.java`: tampilan kartu
- `PresidentData.java`: data presiden dan alamat fotonya
- `ItemClickSupport.java`: menangani ketukan pada RecyclerView

## Kebutuhan

- Android Studio 3.1 sampai Arctic Fox (2020.3.1), bisa diunduh dari [arsip Android Studio](https://developer.android.com/studio/archive)
- JDK 8
- Android SDK Platform 27
- Ponsel atau emulator Android 5.0 (API 21) ke atas
- Koneksi internet saat aplikasi dipakai

## Cara menjalankan

1. Unduh repo ini:

   ```bash
   git clone https://github.com/adammb86/MyRecyclerView.git
   ```

2. Buka foldernya di Android Studio, lalu pilih JDK 8 di **Settings > Build, Execution, Deployment > Build Tools > Gradle > Gradle JDK**.
3. Tunggu sinkronisasi Gradle selesai, pilih emulator atau ponsel, lalu tekan **Run**.

Dari terminal, dengan JDK 8 dan perangkat yang sudah tersambung:

```bash
cd MyRecyclerView
./gradlew installDebug
```

Di Windows, pakai `gradlew.bat installDebug`.

## Catatan

- Foto dimuat dari internet. Kalau alamat fotonya sudah tidak aktif, gambarnya kosong.
- Proyek ini dibuat pada 2018 dengan Android Gradle Plugin 3.1.4. Android Studio yang lebih baru dari versi di atas meminta plugin itu diperbarui dulu, dan kodenya mungkin perlu disesuaikan.
