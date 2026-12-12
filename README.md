# 360° Realtime Virtual Experience — Starter

Starter project untuk website virtual tour 360° + ruang live multi-user.

## Fitur yang sudah disiapkan
- Landing page responsif.
- Viewer panorama 360° berbasis Pannellum.
- Hotspot contoh dan pilihan area.
- Join room dengan nama dan room code.
- Signaling realtime menggunakan Socket.IO.
- Kerangka koneksi WebRTC untuk audio/video antarpeserta.
- Live chat per room.
- Status jumlah peserta.
- Tombol fullscreen.
- Host state broadcast untuk sinkronisasi area.

## Jalankan di komputer lokal
Butuh Node.js 20+.

```bash
npm install
cp .env.example .env
npm run dev
```

Buka http://localhost:5173. Untuk uji multi-user, buka URL tersebut di dua browser/perangkat pada jaringan yang sama.

## Pasang foto panorama 360°
Starter menyediakan lima panorama placeholder terpisah di `public/panoramas/` agar alur perpindahan scene bisa diuji. Ganti setiap file SVG dengan foto panorama equirectangular 2:1 (JPG/WebP) menggunakan nama yang sama, lalu sesuaikan ekstensi file pada `src/App.jsx`. Tombol area dan hotspot kini memanggil scene yang sesuai; perubahan scene host disiarkan ke peserta lain.

Untuk tiap area, tambahkan scene Pannellum dan hubungkan tombol area ke `loadScene()`. Contoh konfigurasi multi-scene tersedia di dokumentasi Pannellum: https://pannellum.org/documentation/

## Catatan penting sebelum online
1. Gunakan HTTPS.
2. Atur `CLIENT_ORIGIN` ke domain frontend produksi.
3. Tambahkan TURN server (misalnya coturn atau layanan TURN terkelola). STUN saja tidak cukup untuk semua jaringan.
4. Untuk skala besar, jangan gunakan mesh WebRTC P2P. Gunakan SFU seperti LiveKit, mediasoup, atau Janus.
5. Tambahkan autentikasi, moderasi chat, rate limiting, validasi room, logging, dan kebijakan privasi.
6. Batasi ukuran room. Starter ini cocok untuk uji coba kecil; belum production-hardened.
7. Implementasi kamera/mikrofon meminta izin browser. Uji melalui localhost atau HTTPS.

## Batasan starter
- Panorama yang disertakan adalah ilustrasi placeholder, bukan foto lokasi nyata.
- Tombol area saat ini menandai area terpilih dan menyiarkan status host; setiap area perlu foto 360° sendiri untuk perpindahan panorama nyata.
- Audio/video memerlukan izin pengguna. Pengguna yang masuk tanpa mengaktifkan mic/kamera tetap dapat chat.
- Role host/admin, database, booking, analytics, dan dashboard admin belum diaktifkan; ini tahap berikutnya.

## Arsitektur
Browser (React + Pannellum) ⇄ Socket.IO signaling server ⇄ WebRTC peer connections.
For production multi-party rooms, recommended architecture:
Browser ⇄ Socket.IO/API ⇄ LiveKit SFU ⇄ Participants.


## Build production
```bash
npm run build
npm start
```
Server Express menyajikan folder `dist` dan Socket.IO pada port yang sama. Set `CLIENT_ORIGIN` ke domain publik Anda. Untuk pengujian lokal, jalankan `npm run dev`.
