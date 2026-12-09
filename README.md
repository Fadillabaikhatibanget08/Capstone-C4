# SIGAP PESISIR — versi pengembangan GIS

## Paket
- `index.html`: peta web interaktif dengan layer jalan, grid 50 m, penggunaan lahan, titik asal, tujuan horizontal/vertikal, raster skenario, dan rute hasil GIS.
- `manifest.webmanifest`, `sw.js`, `icon.svg`, `icons/`: dukungan PWA dasar.
- `data/gis/`: data vektor dikonversi ke EPSG:4326 untuk Leaflet; GeoTIFF asli ikut disimpan.

## Cara uji lokal
Jangan membuka `index.html` langsung dengan file:// karena browser membatasi fetch data lokal. Jalankan server lokal dari folder ini:
`python -m http.server 8000`
Kemudian buka `http://localhost:8000`.

## Deploy GitHub Pages
Upload isi folder paket ini ke repositori website. Jika ingin mempertahankan website lama, backup `index.html` lama dan `sw.js` dahulu, atau uji paket ini pada branch terpisah. File `siaga_ujung_genteng_demo.html` lama dapat dipertahankan untuk referensi grafik water level demo.

## Data & batasan
- Data vektor berasal dari file GIS pengguna; proyeksi disesuaikan ke EPSG:4326.
- File grid bernama “grid 50 meter”, tetapi atribut left/right/top/bottom dan geometri mayoritas menunjukkan sel 200 × 200 m. Ini perlu dikonfirmasi di QGIS dengan sumber analisis sebelum dipakai sebagai klaim resolusi 50 m; aplikasi menampilkan geometri apa adanya.
- Rute yang ditampilkan adalah rute precomputed dari data. Jarak/waktu hanya tampil jika kolom tersedia. `total_cost` tidak disamakan dengan jarak/waktu.
- Dataset penggunaan lahan memiliki `gridcode`; field `Lahan` kosong pada data sumber. Peta menampilkan gridcode, tidak mengarang label kelas.
- Raster `Tsunami12Class1.tif` dipertahankan. PNG overlay hanya visualisasi warna sederhana untuk web, bukan klasifikasi bahaya resmi. Batas tampilan tercatat pada `data/gis/metadata.json`.
- Peta dasar OpenStreetMap, Leaflet, dan browser install prompt memerlukan internet/dukungan browser. Cache offline terbatas; tidak mengklaim seluruh basemap tersedia offline.
- Prototipe bukan sistem peringatan resmi BMKG/BPBD dan rute belum diverifikasi aman di lapangan.
