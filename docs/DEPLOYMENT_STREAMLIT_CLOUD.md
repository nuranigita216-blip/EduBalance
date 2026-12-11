# Panduan deployment Streamlit Community Cloud

## Prasyarat

1. Akun GitHub.
2. Repository yang berisi proyek ini.
3. Hak admin pada repository untuk membuat deployment Streamlit Community Cloud.
4. File `app.py` dan `requirements.txt` berada pada root repository.

Streamlit Community Cloud menggunakan repository GitHub sebagai sumber aplikasi. Dokumentasi resmi:

- https://docs.streamlit.io/deploy/streamlit-community-cloud/deploy-your-app/deploy
- https://docs.streamlit.io/deploy/streamlit-community-cloud/deploy-your-app/app-dependencies
- https://docs.streamlit.io/deploy/streamlit-community-cloud/get-started/connect-your-github-account

## Persiapan repository

1. Buat repository GitHub baru atau gunakan repository tim yang sudah ada.
2. Unggah isi folder proyek ini, kecuali folder `.venv` lokal jika ada. Paket ini memang tidak menyertakan `.venv`.
3. Pastikan `app.py`, `requirements.txt`, `data/geospatial/surabaya_kecamatan.geojson`, dan `output/app_data/long_edubalance.csv` ikut masuk repository.
4. Pastikan dataset mentah dan geometri boleh didistribusikan sesuai ketentuan sumbernya sebelum membuat repository publik. Jika belum jelas, gunakan repository privat atau keluarkan file yang tidak berlisensi untuk redistribusi.
5. Commit dan push ke branch utama (umumnya `main`).

## Deploy

1. Buka https://share.streamlit.io/ dan masuk menggunakan GitHub.
2. Pilih **Create app**.
3. Pilih repository, branch `main`, dan file utama `app.py`.
4. Pilih subdomain yang tersedia jika ingin mengatur URL aplikasi.
5. Klik **Deploy**.
6. Tunggu proses build. Jika gagal, buka log aplikasi dan periksa dependensi pada `requirements.txt`.
7. Setelah aplikasi berhasil berjalan, salin URL `https://....streamlit.app` dari halaman aplikasi dan uji melalui browser privat/perangkat lain.

## Verifikasi setelah deployment

- Dashboard menampilkan data dan KPI.
- Filter jenjang, periode, dan kecamatan mengubah semua visual relevan.
- Peta menunjukkan validasi 31/31 kecamatan.
- Peta dasar OpenStreetMap menampilkan atribusi; opsi `Batas wilayah saja` tetap tersedia jika tile server tidak dapat diakses.
- Halaman Clustering dan Prediksi menampilkan hasil hanya setelah file output final tersedia; jika tidak, pesan status harus jelas.
- Tidak ada file absolut dari komputer lokal pada path aplikasi.

## Status tautan publik

Paket ini disiapkan agar dapat dideploy, tetapi belum menghasilkan URL publik. Deployment aktual memerlukan repository GitHub yang dapat diakses dan otorisasi akun pemilik. Setelah deployment dilakukan, tautan `streamlit.app` perlu ditempelkan ke laporan proyek.
