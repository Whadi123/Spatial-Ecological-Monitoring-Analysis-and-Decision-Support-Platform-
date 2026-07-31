# Spatial Ecological Monitoring, Analysis, and Decision Support Platform

WebGIS statis yang dapat langsung dipasang pada GitHub Pages.

## Fitur
- Unggah SHP dalam ZIP atau GeoJSON.
- Basemap OpenStreetMap, citra satelit Esri, topografi, terang, dan gelap.
- Raster demo kontinu/terklasifikasi untuk NDVI, EVI, SAVI, NDMI, NBR, dan LST.
- Statistik deskriptif, histogram, luas per kelas, korelasi, regresi, dan indikator ekologi.
- Grid koordinat interaktif.
- Layout cetak A4 dengan grid, label koordinat, legenda, skala, arah utara, serta inset Pulau Kalimantan dan Provinsi Kalimantan Selatan.
- Tampilan responsif untuk desktop dan HP.

## Cara memasang di GitHub Pages
1. Ekstrak seluruh isi ZIP.
2. Unggah `index.html`, `styles.css`, dan `app.js` ke root repository GitHub.
3. Buka **Settings → Pages**.
4. Pilih **Deploy from a branch**, branch `main`, folder `/root`.
5. Tunggu hingga alamat `https://NAMA-AKUN.github.io/NAMA-REPOSITORY/` aktif.

## Catatan penting
GitHub Pages hanya menjalankan frontend. Versi ini menggunakan raster demo sintetis untuk menunjukkan antarmuka dan alur analisis. Untuk analisis Sentinel-2/Landsat aktual, sambungkan aplikasi ke Google Earth Engine, Sentinel Hub, atau backend geospasial sendiri.
