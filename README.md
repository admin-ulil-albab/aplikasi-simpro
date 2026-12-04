# Order Simpro (cangkang aplikasi)

Halaman kecil yang membuat web app Apps Script **Link Orderan Simpro 26-27** bisa dipasang di layar utama HP
dengan ikon logo simpro dan terbuka layar penuh. Semua logika dan data tetap di Apps Script dan Google Sheets.

- `index.html`: cangkang. Link Apps Script ada di `https://script.google.com/macros/s/AKfycbzu9LXvHE--6DBkrH-FiJebxz0Op-JTdQ-mvaA1u9aybYi52btNzwE5VLJapMYlhEgcAA/exec` (bagian script).
- `manifest.json`: nama dan ikon aplikasi.
- `sw.js`: menyimpan cangkang untuk pesan "tidak ada koneksi". Naikkan `VERSI` kalau berkas cangkang diubah.
- `icons/`: ikon aplikasi.

Kalau cangkang gagal menampilkan aplikasi, buka alamat cangkang dengan tambahan `?langsung` untuk membuka Apps Script tanpa cangkang.
