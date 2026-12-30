# Panduan memasang Gang Melati

Ikuti berurutan. Tidak perlu memasang program apa pun di laptop.

> Langkah 1 dan 2 sudah selesai untuk proyek **Cho-Project** (akun niCho). Mulai dari langkah 3.

## 1. Siapkan Firebase

1. Buka https://console.firebase.google.com, masuk dengan akun Google, lalu buat proyek baru. Google Analytics boleh dimatikan.
2. Buka **Authentication**, tekan **Get started**, pilih **Email/Password**, aktifkan, lalu simpan.
3. Buka **Realtime Database**, tekan **Create Database**, pilih lokasi **Singapore**, lalu pilih **locked mode**.
4. Di Realtime Database, buka tab **Rules**. Hapus isinya, tempel seluruh isi file `database.rules.json`, lalu tekan **Publish**.
5. Buka **Project settings** (ikon roda gigi). Di bagian **Your apps**, tekan ikon Web `</>`, beri nama Gang Melati, lalu daftar. Salin isi `firebaseConfig`.

## 2. Tempel firebaseConfig

Buka file `www/firebase-config.js` dengan Notepad. Isi sampai bentuknya seperti ini, dengan nilai milik Bapak:

```js
window.firebaseConfig = {
  apiKey: "...",
  authDomain: "...",
  databaseURL: "https://...firebasedatabase.app",
  projectId: "...",
  storageBucket: "...",
  messagingSenderId: "...",
  appId: "..."
};
```

Baris `databaseURL` wajib ada. Kalau tidak ikut tersalin, alamatnya terlihat di bagian atas halaman Realtime Database.

Begitu terisi, mode preview dan teman tiruan hilang otomatis. Isi `firebaseConfig` memang akan terlihat oleh pemain, dan itu wajar. Yang tidak boleh dibagikan adalah kata sandi dan file service account.

## 3. Naikkan ke GitHub untuk mendapat link dan APK

1. Buat akun di https://github.com, lalu buat repository baru bernama `gang-melati` dengan pilihan **Public**.
2. Buka **Settings**, lalu **Pages**. Di **Source**, pilih **GitHub Actions**.
3. Kembali ke halaman repository, tekan **uploading an existing file**, lalu seret **semua isi** folder ini, termasuk folder `.github`. Tekan **Commit changes**.
4. Buka tab **Actions** dan tunggu sampai selesai.
   - **Link game** ada di Settings > Pages. Bagikan link ini ke teman.
   - **APK** ada di bagian bawah halaman proses yang selesai, bernama `Gang-Melati-APK`. Unduh, ekstrak, lalu kirim ke HP.

Kalau tab Actions kosong, folder `.github` tidak ikut terunggah karena tersembunyi. Tekan **Add file > Create new file**, beri nama `.github/workflows/buat.yml`, lalu tempel isi file itu.

APK ini untuk Android 8 ke atas dan dipasang langsung, bukan lewat Play Store. HP akan meminta izin memasang dari sumber tidak dikenal. Kalau pembaruan APK ditolak HP, hapus versi lama lalu pasang yang baru. Akun dan rumah tetap aman karena tersimpan di Firebase.

## 4. Buat akun admin

1. Di Firebase, buka **Authentication > Users > Add user**. Isi email dan kata sandi admin.
2. Salin **User UID** akun itu.
3. Di **Realtime Database > Data**, tambahkan data `admin`, di dalamnya UID tadi, dengan nilai `true` (jenis boolean).
4. Di game, tekan **Masuk sebagai admin**.

## 5. Main bersama

1. Daftar dengan nama pengguna, lalu buat gang.
2. Buka **Menu > Salin kode gang**, lalu kirim kode dan link game ke teman.
3. Teman mendaftar, memasukkan kode, lalu memilih kavling. Satu gang berisi paling banyak 8 rumah.

Kode gang adalah kuncinya. Siapa pun yang tahu kodenya bisa masuk, jadi bagikan hanya ke teman.

## Kalau ada masalah

| Pesan | Yang diperiksa |
|---|---|
| Login Email/Password belum diaktifkan | Langkah 1 nomor 2 |
| Data gang tidak bisa dibaca | Aturan di langkah 1 nomor 4 belum ditempel atau belum di-Publish |
| Masih muncul Mode preview | `databaseURL` belum ada di `firebase-config.js` |
| Pemain lupa kata sandi | Minta ia membuat akun baru, lalu admin memindahkan rumahnya lewat menu Warga |

## Uji sebelum dibagikan luas

- [ ] Dua HP dengan akun berbeda saling melihat saat berjalan
- [ ] Obrolan dan chat pribadi sampai
- [ ] Rumah tetap ada setelah aplikasi ditutup dan dibuka lagi
- [ ] Mobil teman terlihat bergerak
- [ ] Lancar di HP yang paling sederhana
