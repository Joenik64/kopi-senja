# Kopi Senja – Website Kedai Kopi

Website statis satu halaman (HTML, CSS, JavaScript) untuk kedai kopi fiktif "Kopi Senja". Tanpa framework dan tanpa proses build, jadi bisa langsung dipasang di GitHub Pages.

## Cara deploy ke GitHub Pages

1. Buat repository baru di GitHub, misalnya `kopi-senja` (Public).
2. Upload `index.html`, `style.css`, `script.js`, dan `README.md` ke repository itu.
   Atau lewat terminal:
   ```bash
   git init
   git add .
   git commit -m "Website Kopi Senja"
   git branch -M main
   git remote add origin https://github.com/USERNAME/kopi-senja.git
   git push -u origin main
   ```
3. Buka **Settings → Pages**.
4. Pada **Source**, pilih **Deploy from a branch**, lalu branch `main` dan folder `/ (root)`, kemudian **Save**.
5. Tunggu 1–2 menit. Situs akan aktif di `https://USERNAME.github.io/kopi-senja/`.

## Yang bisa kamu ubah

- Nama, alamat, dan jam buka: `index.html`
- Menu dan harga: bagian `#menu` di `index.html`
- Nomor WhatsApp: ganti `6281234567890` di `index.html` dan `script.js`
- Warna: variabel di bagian atas `style.css`
