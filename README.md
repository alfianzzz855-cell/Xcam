# Xcam — kamera Android native (Kotlin, Camera2, OpenGL ES)

Android 8.1 (API 27) ke atas.

> **Status: belum pernah dikompilasi maupun diuji di perangkat.** Kode ditulis tanpa Android SDK.
> Build pertama kemungkinan masih memunculkan error kompilasi. Salin pesan errornya untuk diperbaiki.

## Cara membuat APK

**Android Studio:** buka folder ini → tunggu Gradle Sync → Run ▶, atau Build → Build APK(s).

**Tanpa komputer (GitHub Actions):** buat repositori, unggah seluruh isi folder ini (termasuk `.github`),
buka tab Actions → "Build APK" → Run workflow. APK ada di bagian Artifacts setelah build berhasil.

**Terminal:** `./gradlew assembleDebug` (perlu JDK 17 dan Android SDK 35).

## Fitur

Semua fitur hardware dideteksi otomatis; yang tidak didukung disembunyikan atau diberi keterangan.

### Sudah ditulis
- Foto JPEG, RAW/DNG, RAW+JPEG, HEIC, Ultra HDR (sesuai hardware), rasio 4:3 / 16:9 / 1:1
- Mode HDR kamera, Mode Malam (rata-rata beberapa frame), Live Photo (klip MP4 pendamping)
- Fokus otomatis, sentuh-fokus, fokus manual, focus peaking, ISO, shutter, EV, white balance, kunci AE/AWB
- Video 720p–4K, H.264/HEVC, bitrate & audio, slow motion high-speed, time-lapse, HLG 10-bit
- Stabilisasi: EIS kamera, OIS, gyro EIS, optical flow, hybrid, Horizon Lock, log gyro `.gcsv`
- Lensa sesuai perangkat, pilih Camera ID, zoom halus dengan 3 kurva
- LUT `.cube` / `.png` / `.zip`, film look, penyesuaian warna
- Watermark: Leica, Film, Glass, Polaroid, Custom; logo, tanggal, model, lokasi opsional
- AI (ML Kit, offline): portrait untuk foto, deteksi objek, deteksi adegan
- Info sensor, cek kompatibilitas, laporan, log, manajemen penyimpanan

### Berbeda dari permintaan
| Diminta | Yang ada |
|---|---|
| Apple Log / Fake LOG | "Log simulasi". Apple Log hanya milik perangkat Apple. |
| Apple Log 2 Restore | Impor LUT konversi `.cube` sendiri. |
| White balance Kelvin | Dipetakan ke preset white balance kamera. |
| AI Enhancement / Noise Reduction | Filter GPU (tajam & reduksi noise), bukan model neural. |
| Post-Processing Stabilization | Lewat aplikasi Gyroflow di komputer memakai log `.gcsv`. |

### Tidak ada
- HDR+ (milik Google, tertutup)
- Depth Anything V2 dan MiDaS (file model tidak dibundel), Rack Focus
- LUT `.xmp` Adobe (format preset terenkode; aplikasi menampilkan pesan penjelasan)

## Batasan
- Grading, watermark, dan portrait hanya untuk JPEG; tidak untuk RAW, HEIC, Ultra HDR.
- HLG merekam langsung dari kamera, tanpa LUT, watermark, atau stabilisasi aplikasi.
- Slow motion tidak distabilkan dan tidak bersuara.
- Foto yang diproses dibatasi sekitar 4096 px sisi panjang agar hemat RAM. Tanpa efek apa pun
  (dan rasio sama dengan sensor), JPEG disimpan dengan resolusi asli.

## Yang paling perlu diuji di HP
1. Arah gambar pratinjau, foto, dan video (belakang dan depan, tegak dan mendatar).
2. Arah koreksi stabilisasi gyro dan Horizon Lock, serta sumbu log `.gcsv`.
3. Slow motion, HLG, dan lensa fisik (perilaku berbeda antar merek).
4. Sentuh-fokus tepat di titik yang disentuh.
