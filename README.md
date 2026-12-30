# KosKuy Mobile

Aplikasi mobile **KosKuy** berbasis **Flutter** untuk pencarian kos, pemesanan kamar, *thrift checkout*, monitoring kamar untuk *owner*, dan chat real-time.

## Repository & Demo Terkait
- **Backend & Web (Laravel):** [Musakings/KosKuy](https://github.com/Musakings/KosKuy)
- **Live Web / API (Wasmer):** [https://koskuy.wasmer.app](https://koskuy.wasmer.app)
- **API Base URL:** `https://koskuy.wasmer.app/api/v1`

## Fitur Utama
- **Listing & Pencarian Kos:** Menjelajahi daftar kos beserta detail kamar dan informasi fasilitas.
- **Booking & Dukungan Offline:** Pemesanan kamar dengan *offline cache*, `client_ref` UUID, dan *sync queue* untuk sinkronisasi otomatis saat kembali online.
- **Thrift Marketplace:** Fitur *thrift checkout* dan ulasan produk.
- **Owner Monitoring:** Dashboard pengelolaan dan pemantauan status kamar untuk pemilik kos.
- **Real-time Chat:** Komunikasi real-time menggunakan Laravel Reverb (`pusher_channels_flutter`).

## Tech Stack
- **Mobile Framework:** Flutter & Dart
- **Backend API:** Laravel (hosted di Wasmer)
- **Real-time:** Laravel Reverb (`pusher_channels_flutter`)
- **Testing:** Flutter Integration Test (`test/p12_integration_test.dart`)

## Menjalankan Proyek

```bash
# Ambil dependensi
flutter pub get

# Jalankan aplikasi
flutter run

# Jalankan integration test

flutter test test/p12_integration_test.dart

# Build release APK
flutter build apk --release
```
## Download APK
Unduh versi rilis terbaru melalui halaman [GitHub Releases](https://github.com/Musakings/KosKuy-Mobile/releases/latest).
