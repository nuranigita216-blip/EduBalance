# EduBalance Surabaya

**Judul proyek:** *EduBalance Surabaya: Sistem Analisis, Pemetaan Ketimpangan, dan Prediksi Rasio Murid-Guru Antar Kecamatan di Kota Surabaya Menggunakan Machine Learning.*

Repository ini menata ulang proyek sumber menjadi tiga artefak yang terpisah: notebook pengolahan data, notebook rancangan UI/visualisasi, dan aplikasi Streamlit. Bagian 9–10 yang sebelumnya berada di notebook utama dipindahkan keluar agar pekerjaan UI tidak bercampur dengan pekerjaan data.

## Struktur proyek

```text
EduBalance_Surabaya/
├── app.py                              # aplikasi Streamlit lima halaman
├── requirements.txt                    # dependensi aplikasi / Streamlit Cloud
├── requirements_notebook.txt           # dependensi notebook pengolahan data
├── notebooks/
│   ├── CAPSTONE_EDUBALANCE.ipynb       # Bagian 1–8 + ekspor data bersih (8.3)
│   └── EDUBALANCE_DESAIN_UI.ipynb      # rancangan halaman, grafik, filter, peta, wireframe
├── data/
│   ├── raw/                            # dataset mentah, tidak diubah
│   └── geospatial/
│       ├── surabaya_kecamatan.geojson  # 31 batas kecamatan, disederhanakan
│       └── SUMBER_PETA.md
├── output/
│   ├── app_data/                       # CSV bersih yang digunakan app.py
│   ├── ui/                             # tabel rancangan, wireframe, fallback plot
│   ├── clustering/                     # output K-Means (menunggu model final)
│   └── predictions/                   # output prediksi (menunggu model final)
├── reports/                            # audit dataset dan laporan kualitas
├── src/audit_dataset.py                # utilitas audit awal
├── docs/                               # panduan integrasi, tugas, deployment
└── .streamlit/config.toml
```

File pembagian tugas `CAPSTONE.xlsx` sudah digunakan sebagai acuan, tetapi tidak disertakan kembali pada paket final. Folder `.venv` tidak disertakan agar repository bersih dan tidak terikat pada Python/Windows komputer tertentu.

## Ringkasan isi data yang disertakan

File hasil cleaning `output/app_data/long_edubalance.csv` pada paket yang diperiksa berisi 6.517 baris dan 12 kolom, mencakup 31 kecamatan, jenjang SD/SMP/MI/MTs, dan rentang Januari 2022–Oktober 2026. Terdapat 710 baris yang ditandai `imputed`. Tidak semua kecamatan memiliki MI/MTs dalam panel, sehingga beberapa sel pada heatmap dapat kosong.

Rasio selalu dihitung sebagai `murid / guru`. Rasio gabungan dihitung dari `total murid / total guru`, bukan rata-rata rasio tiap jenjang.

## 1. Menjalankan notebook utama

Notebook utama menyimpan proses audit, cleaning, EDA, rancangan target, feature engineering, dan temporal split pada Bagian 1–8. Bagian 9 dan 10 sudah dipindahkan ke file tersendiri.

1. Buka folder proyek ini di VS Code/Jupyter atau unggah folder ZIP ke lingkungan notebook.
2. Buka `notebooks/CAPSTONE_EDUBALANCE.ipynb`.
3. Jalankan cell dari atas ke bawah.
4. Pastikan cell konfigurasi menemukan file `data/raw/new-sekolah-murid-guru-dan-rasio-murid-guru-menurut-jenjang-pendidikan-per-kecamatan.csv`.
5. Pada Bagian 8.3, notebook mengekspor data bersih ke `output/app_data/long_edubalance.csv` dan metadata.

## Panduan Google Colab

Petunjuk lengkap untuk mengunggah ZIP ke Google Drive, mengekstrak proyek, menjalankan notebook utama dan notebook desain UI tersedia di `docs/PANDUAN_COLAB.md`. Notebook desain dapat dijalankan sendiri selama CSV hasil cleaning sudah tersedia.

## 2. Menjalankan notebook rancangan UI

1. Buka `notebooks/EDUBALANCE_DESAIN_UI.ipynb`.
2. Jalankan seluruh cell.
3. Notebook membaca `output/app_data/long_edubalance.csv` dan `data/geospatial/surabaya_kecamatan.geojson`.
4. Hasil disimpan ke `output/ui/`, termasuk:
   - `rancangan_halaman.csv`
   - `daftar_grafik.csv`
   - `rencana_filter.csv`
   - `kebutuhan_data_peta.csv`
   - `status_validasi_peta.csv`
   - `wireframe_5_halaman_edubalance.png`
   - `fallback_visualisasi_tanpa_peta.png`
   - `peta_preview_tanpa_tile.png` (choropleth statis dari geometri BIG, tanpa tile basemap)

Notebook UI terpisah tidak perlu menjalankan ulang seluruh proses cleaning selama file CSV hasil cleaning tersedia.

## 3. Menjalankan aplikasi Streamlit secara lokal

Gunakan Python 3.10 atau lebih baru. Dari terminal pada root proyek:

### Windows PowerShell

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install --upgrade pip
pip install -r requirements.txt
streamlit run app.py
```

Jika `.venv` sudah dibuat dan aktif, tidak perlu membuatnya kembali. Jika perintah `streamlit` tidak dikenali oleh PowerShell, gunakan:

```powershell
python -m streamlit run app.py
```

Buka alamat lokal yang ditampilkan, biasanya `http://localhost:8501`.

### macOS / Linux

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install --upgrade pip
pip install -r requirements.txt
streamlit run app.py
```

## 4. Isi aplikasi

Aplikasi memiliki navigasi lima halaman:

- **Dashboard:** KPI sekolah/murid/guru/rasio, tren bulanan, 10 kecamatan dengan rasio tertinggi, dan peta choropleth.
- **Analisis:** EDA, tren indikator, ranking, boxplot, heatmap kecamatan × jenjang, scatter murid-guru, tabel per kecamatan, dan peta.
- **Clustering:** membaca label K-Means, jumlah cluster, scatter PCA bila tersedia, profil indikator dan daftar anggota cluster.
- **Prediksi:** membaca hasil aktual-prediksi, pilihan kecamatan/jenjang/model, serta metrik evaluasi bila disediakan.
- **Tentang:** tujuan, sumber data/peta, definisi rasio, dan keterbatasan.

Filter global (kecuali halaman Tentang) adalah jenjang, rentang periode, dan kecamatan. Filter diterapkan secara konsisten ke tabel, grafik, dan peta.

## 5. Peta kecamatan dan atribusi

GeoJSON batas kecamatan sudah disertakan di `data/geospatial/surabaya_kecamatan.geojson`. File tersebut berisi 31 Polygon/MultiPolygon. Aplikasi mencocokkan nama `WADMKC` dari GeoJSON dengan `kecamatan` di CSV; validasi proyek menunjukkan kecocokan 31/31. Field `KDCBPS` pada GeoJSON ini kosong, sehingga aplikasi tidak menggunakannya untuk join.

Basemap dapat dipilih antara OpenStreetMap (tanpa API key, dengan atribusi) dan **Batas wilayah saja** (tanpa tile eksternal). Atribusi `© OpenStreetMap contributors` tetap wajib ditampilkan ketika OSM dipakai. Notebook desain juga menghasilkan `peta_preview_tanpa_tile.png`, pratinjau statis dari polygon GeoJSON tanpa tile pihak ketiga. Lihat `data/geospatial/SUMBER_PETA.md` dan kebijakan tile OSM: https://operations.osmfoundation.org/policies/tiles/.

## 6. Integrasi hasil clustering dan prediksi

ZIP sumber yang diperiksa belum memuat output K-Means atau file prediksi final. Pada lembar pembagian tugas, pekerjaan modelling tahap 3 masih berstatus Belum. Karena itu halaman Clustering dan Prediksi sudah disiapkan untuk membaca output model, tetapi tidak menampilkan angka contoh yang seolah-olah hasil final.

Skema file dan kolom wajib ada di:

- `output/clustering/README.md`
- `output/predictions/README.md`
- `docs/INTEGRASI_MODEL.md`

Setelah output dari anggota pemodelan tersedia, letakkan file pada folder yang sesuai lalu restart/rerun aplikasi.

## 7. Deployment Streamlit Community Cloud

Aplikasi sudah disiapkan untuk deployment: `app.py` berada di root dan `requirements.txt` berada di root. Langkah GitHub dan Streamlit Cloud dijelaskan di `docs/DEPLOYMENT_STREAMLIT_CLOUD.md`.

**Belum ada URL publik yang dibuat dalam paket ini.** Deployment aktual membutuhkan repository GitHub yang dapat diakses dan otorisasi pemilik/admin repository pada Streamlit Community Cloud. Setelah berhasil deploy, salin URL `streamlit.app` ke laporan akhir.

Dokumentasi resmi: https://docs.streamlit.io/deploy/streamlit-community-cloud/deploy-your-app/deploy.

## Catatan penggunaan sumber

Sumber dataset mentah berasal dari Satu Data Surabaya / Dinas Pendidikan Kota Surabaya. Sebelum repository dijadikan publik, pastikan lisensi/ketentuan redistribusi dataset dan geometri wilayah mengizinkan file tersebut dipublikasikan. Untuk sumber peta, cantumkan layer BIG; untuk basemap, pertahankan atribusi OpenStreetMap.
