# FINORA — Personal Financial Management

Aplikasi PWA pengelolaan keuangan pribadi. Berjalan sebagai aplikasi web statis, menggunakan IndexedDB untuk penyimpanan lokal, dan memiliki dukungan offline melalui Service Worker.

## Fitur awal
- Dashboard ringkasan pemasukan, pengeluaran, saldo, dan arus kas.
- Transaksi pemasukan/pengeluaran.
- Dompet dan rekening.
- Anggaran, tabungan, utang/piutang, aset, investasi.
- Tagihan, langganan, kalender.
- Laporan cetak/simpan PDF melalui fitur Print browser.
- Ekspor transaksi CSV.
- Backup dan restore JSON.
- PWA installable dan offline-ready.

## Upload ke GitHub tanpa GitHub Actions / Workflows
1. Buat repository baru bernama `FINORA`.
2. Ekstrak ZIP ini.
3. Upload **isi folder FINORA**, bukan folder FINORA sebagai satu folder bersarang, ke halaman utama repository.
4. Pastikan `index.html` berada langsung di root repository.
5. Buka **Settings → Pages**.
6. Pada **Build and deployment**, pilih **Deploy from a branch**.
7. Pilih branch `main` dan folder `/(root)`, lalu Save.
8. Tunggu alamat GitHub Pages muncul. Buka alamat tersebut melalui Chrome Android.
9. Pilih menu Chrome (⋮) → **Install app** atau **Add to Home screen**.

> GitHub Pages tetap merupakan layanan hosting statis dari GitHub. Tidak ada workflow, build action, Firebase, Vercel, Netlify, atau backend dalam proyek ini.

## Penting
- Data disimpan pada browser/perangkat yang digunakan, bukan di akun GitHub.
- Data tidak otomatis tersinkronisasi antarperangkat.
- Lakukan backup JSON secara berkala melalui Pengaturan & Backup.
- Jangan hapus data situs/browser sebelum membuat backup.
- Service Worker dan instalasi PWA membutuhkan HTTPS. GitHub Pages menyediakan HTTPS.
- Untuk privasi, jangan memasukkan informasi rekening sensitif seperti PIN, password, atau kode OTP.

## Struktur
- `index.html` — halaman utama.
- `manifest.json` — metadata instalasi PWA.
- `sw.js` — cache offline.
- `css/style.css` — desain responsif.
- `js/database.js` — database IndexedDB.
- `js/app.js` — navigasi, fitur, dan interaksi.
- `assets/` — ikon aplikasi.
