# architecture_case_study_week5

## Architecture Case Study 
Awalnya beberapa file itu merah. Lalu saya menghapus resolution: workspace yang ada di pubspec.yaml lalu coba jalankan flutter pub get dan mendapatkan konflik  antara versi freezes di dev_dependencies dan freezed_annotation di dependencies. Jadi saya coba jalankan flutter pub add freezed_annotation:^3.1.0, lalu semua error yang menghilang.
Tidak bisa jika kita hanya memindahkan folder App saja ke folder project pribadi kita, project Compass membutuhkan analysis_defaults
Saat awal buka, halaman langsung terbawa ke halaman home, padahal ada folder login. Bukan router.dart dan pastikan kalau initialLocation: Routes.login
