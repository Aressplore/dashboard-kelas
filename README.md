# Dashboard Kelas Video Editing

Dashboard admin dan guru untuk kelas video editing. Tampilan di-hosting gratis di GitHub Pages, data disimpan di Google Sheet lewat Google Apps Script.

- `index.html`: dashboard asli (login email + password).
- `simulasi.html`: versi simulasi dengan data contoh, tidak tersambung ke Google Sheet.

## Cara kerja

1. Guru dan admin membuka `index.html` di GitHub Pages lalu login.
2. Halaman mengirim permintaan ke web app Apps Script (`window.API_URL` di `index.html`).
3. Apps Script membaca dan menulis Google Sheet atas nama pemilik Sheet. Sheet tidak perlu dibagikan ke guru.

Akun login diatur di tab **Users** Google Sheet (Email, Nama, Role, Aktif, Password).

## Mengganti link web app

Kalau Apps Script di-deploy ulang dengan link baru, buka `index.html` di GitHub, klik ikon pensil, ganti nilai `window.API_URL`, lalu Commit changes.
Kalau hanya memperbarui kode Apps Script, pakai **Deploy → Manage deployments → edit → Version: New version** supaya linknya tetap sama.
