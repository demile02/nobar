# nobar: nonton bareng, satu detik yang sama

**nobar** adalah aplikasi nonton bareng. Buat room, bagikan kode 5 karakter,
dan semua orang di room menonton video yang sama pada posisi pemutaran yang
sama, di web maupun di aplikasi Android.

> Repositori ini **tidak merilis source code**. Isinya hanya penjelasan
> produk, cara pakai, dan tautan rilis aplikasi.

## Tampilan

![Tampilan web nobar](assets/web-lobby.webp)

![Room web nobar](assets/web-room.webp)

<img src="assets/native-lobby.webp" alt="Lobby aplikasi native nobar" width="320"> <img src="assets/native-room.webp" alt="Room aplikasi native nobar" width="320">

> Catatan: UI/UX versi web mungkin terasa belum optimal, karena pengembangan belakangan ini difokuskan ke versi native Android. Untuk pengalaman terbaik, pakai aplikasi native-nya.

## Cara pakai

1. Buka **https://nobar.demile.my.id**.
2. Tekan **Buat room baru**, atau join dengan kode.
3. Tempel tautan video: YouTube, Google Drive, atau stream `.m3u8` / `.mp4`.
4. Bagikan kode room (atau tautan undangan `/r/KODE`) ke teman-teman.
5. Klik video. Posisi putar, jeda, dan pergantian video ikut disinkronkan ke
   semua orang secara otomatis.

## Fitur

- **Sinkronisasi pemutar**: niat play, pause, dan seek dari siapa pun langsung
  menjadi acuan room. Yang buffering tidak menyeret room mundur.
- **Room ringan**: tanpa akun. Kode 5 karakter, tautan undangan, dan daftar
  room terakhir di perangkat.
- **Chat**: balas dan kutip pesan gaya WhatsApp. Lebih dari 1.900 emoji dengan
  pencarian. Ada indikator mengetik dan riwayat chat.
- **Antrean dan riwayat**: antrean video yang urutannya bisa diatur,
  playlist, dan riwayat pemutaran.
- **Peran**: Host mengatur mode kontrol, mengeluarkan, dan memblokir
  pengguna. Room bisa diberi PIN dan mode privat.
- **Timer tidur**: room berhenti otomatis sesuai jadwal.
- **Tema gelap dan terang**, dengan layout mobile-first.

### Aplikasi Android

Aplikasi native Android memakai mesin pemutar langsung (bukan iframe), jadi
lebih irit baterai. Fitur tambahannya: pemutar YouTube tanpa gangguan,
pencarian dan penelusuran dalam aplikasi, pemblokir iklan, unduh dan instal
pembaruan dari dalam aplikasi, serta penyimpanan terenkripsi.

## Rilis

Rilis Android tersedia di halaman **Releases** repositori ini, dan selalu bisa
diunduh langsung dari:

- `https://nobar.demile.my.id/nobar-native.apk` (versi terbaru)
- Dalam aplikasi: tombol **Perbarui aplikasi** memeriksa versi baru secara
  otomatis

APK versi terbaru juga dilampirkan langsung di repositori ini:
`nobar-native-49.apk` (rilis 1.0.49-native, metadata di `native-version.json`).

Setiap rilis ditandatangani dengan kunci yang sama, jadi pembaruan bisa
dipasang menimpa versi lama.

## Penyimpanan data

Room dan chat hanya tersedia selama room aktif di memori edge. Tidak ada
akun, tidak ada basis data pengguna: kode room dan pengaturan kecil (nama
tampilan, tema, room terakhir) disimpan di perangkat masing-masing.

## Lisensi

© 2026 Demile. Seluruh hak dilindungi.

Aplikasi Nobar, versi web maupun Android, boleh dipakai untuk keperluan pribadi. Dilarang membongkar, mengubah, menyebar ulang, atau menerbitkan ulang aplikasi ini tanpa izin tertulis dari pemilik.
