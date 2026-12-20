# Dasbor padi dan kekeringan

Situs statis (tanpa server): `index.html`, folder `data` (JSON dan GeoJSON), dan folder `lib` (Leaflet 1.9.4 dan Chart.js 4.4.1 beserta lisensinya).

## Unggah ke GitHub Pages

1. Buat repositori baru di GitHub, lalu unggah seluruh isi folder `dasbor` ke cabang `main`.
2. Buka Settings, lalu Pages. Pada Source pilih "Deploy from a branch", cabang `main`, folder `/ (root)`, lalu Save.
3. Situs tersedia di `https://<nama-pengguna>.github.io/<nama-repositori>/` setelah 1-2 menit.

Untuk mencoba di komputer sendiri: jalankan `python -m http.server` di folder ini lalu buka `http://localhost:8000`. Halaman tidak bisa dibuka langsung dari berkas karena data dimuat dengan `fetch`.

## Memperbarui peringatan dini

Setiap ada data CHIRPS bulan baru, jalankan dari folder proyek `padi`:

```
python3 code/01_unduh_chirps.py
python3 code/07_iklim_kab.py
python3 code/28_data_dasbor.py
```

Lalu unggah ulang folder `dasbor/data`.
