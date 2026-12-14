# Shot — Suara Indonesia

Medsos ringan satu file HTML (`index.html`, tanpa pustaka berat) untuk GitHub Pages Heri.
Beranda Untuk Anda/Mengikuti, posting teks+foto+video, suka, komentar, repost, kutip,
bagikan, bookmark, cari, ikuti, notifikasi, DM terenkripsi + VN, Space suara langsung,
komunitas, daftar, jelajah/trending, Studio Kreator (analitik, Hadiah Konten Asli,
Langganan), Premium (centang biru, posting panjang, edit), pengaturan mode gelap.

Backend: relay Nostr publik yang sama dengan TemanDekat62 (relay.damus.io, nos.lol,
relay.primal.net, relay.nostr.band). Akun terenkripsi kata sandi, login biasa lintas
perangkat, sesi awet. Coin pengguna baru 200; beli coin manual GoPay + kode aktivasi
pemilik (panel ACC Heri62 di Studio Kreator). Hadiah kreator dibayar pemilik setelah
syarat terpenuhi dan terverifikasi.

Batas jujur: video maks 6 MB (dipecah potongan lewat relay); Space pembicara kecil
tanpa server media; saldo coin lokal per perangkat.

## Verifikasi email asli (Firebase Authentication)

Shot sudah terhubung ke Firebase Authentication untuk verifikasi email resmi
dan lupa kata sandi lewat email. Pengiriman email asli aktif begitu pemilik
mengisi konfigurasi Firebase di bagian atas `index.html`
(`window.SHOT_FIREBASE_CONFIG`). Selama masih kosong, aplikasi jujur
menampilkan "Verifikasi email belum diaktifkan pemilik" dan tidak
pura-pura mengirim email; daftar tetap jalan mode awal dengan tanda
email belum terverifikasi di profil.

Langkah Heri mengaktifkan (gratis, dari HP, ±10 menit):

1. Buka https://console.firebase.google.com lalu masuk dengan akun Google.
2. Ketuk **Add project / Tambah proyek**, beri nama `Shot`, lanjutkan
   sampai selesai (Google Analytics boleh dimatikan).
3. Di menu kiri pilih **Build → Authentication**, ketuk **Get started**.
4. Tab **Sign-in method**: aktifkan **Email/Password**, simpan.
5. Tab **Settings → Authorized domains**: tambahkan domain
   `heri502.github.io` (domain `localhost` biasanya sudah ada).
6. Kembali ke halaman utama proyek, ketuk ikon **Web `</>`** untuk
   mendaftarkan aplikasi web, beri nama `Shot`, daftarkan.
7. Firebase menampilkan `firebaseConfig` berisi `apiKey`, `authDomain`,
   `projectId`, `appId`. Salin 4 nilai itu ke
   `window.SHOT_FIREBASE_CONFIG` di bagian atas `index.html`, lalu upload
   ulang ke GitHub. Nilai ini memang untuk browser dan aman dipublikasikan.
8. Tes: daftar akun baru pakai email asli → email verifikasi masuk →
   ketuk tautannya → kembali ke Shot dan tekan **Masuk**. Akun baru aktif
   setelah email terverifikasi. Lupa kata sandi juga lewat email resmi.

Catatan: paket gratis Firebase (Spark) cukup untuk awal. Email verifikasi
dikirim dari alamat Firebase; nama pengirim dan isi email bisa diubah di
Authentication → Templates. Akun lama sebelum verifikasi email tetap bisa
masuk dan berstatus email belum terverifikasi.
