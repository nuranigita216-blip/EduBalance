# Pemetaan deliverable aplikasi berdasarkan pembagian tugas

Dokumen ini menerjemahkan delapan butir pekerjaan Gita pada workbook pembagian tugas ke artefak dalam folder proyek. `CAPSTONE.xlsx` digunakan sebagai acuan analisis dan sengaja tidak disertakan di paket final.

| Tahap tugas Gita | Artefak | Status setelah revisi |
|---|---|---|
| Sketsa Dashboard, Analisis, Clustering, Prediksi, Tentang | `notebooks/EDUBALANCE_DESAIN_UI.ipynb`, `output/ui/wireframe_5_halaman_edubalance.png` | Selesai |
| Daftar grafik, filter, batas kecamatan, fallback | `output/ui/daftar_grafik.csv`, `rencana_filter.csv`, `kebutuhan_data_peta.csv`, `fallback_visualisasi_tanpa_peta.png` | Selesai |
| Aplikasi awal, navigasi, layout, filter jenjang/periode/kecamatan | `app.py` | Selesai pada kode aplikasi |
| Tabel/plot kecamatan dan peta prototipe | Halaman Analisis dan Dashboard; GeoJSON 31 kecamatan | Selesai secara teknis; map join 31/31 |
| Halaman Streamlit untuk EDA dan indikator utama | Halaman Dashboard dan Analisis | Selesai pada aplikasi |
| Hasil clustering | Halaman Clustering membaca `output/clustering/hasil_clustering.csv` | Struktur integrasi siap; label/hasil aktual menunggu output K-Means anggota pemodelan |
| Peta/ranking dengan filter jenjang dan periode | Dashboard/Analisis, peta Folium, ranking dan heatmap fallback | Selesai pada aplikasi; peta memiliki opsi OSM atau batas wilayah saja |
| Tampilan final, navigasi, label, filter, pesan error | `app.py`, `.streamlit/config.toml` | Implementasi kode selesai; perlu uji akhir oleh tim pada komputer/akun deployment |
| Aplikasi di Streamlit Cloud dan URL dapat diakses | `docs/DEPLOYMENT_STREAMLIT_CLOUD.md` | Belum live; memerlukan repository GitHub, izin admin, dan proses deploy pemilik akun |

## Batasan yang perlu dinyatakan

- File sumber yang diperiksa belum memuat hasil K-Means final maupun output prediksi final. Halaman Clustering dan Prediksi telah memiliki mekanisme pembacaan file hasil model, tetapi tidak mengarang label cluster, prediksi, atau metrik.
- Aplikasi dan dependensi disiapkan untuk Streamlit Community Cloud. URL publik belum dapat dibuat tanpa menghubungkan akun GitHub/Streamlit pemilik repository dan menyelesaikan deployment.
- Peta memakai `WADMKC` dari GeoJSON BIG karena field `KDCBPS` pada file yang diperiksa kosong. Nama kecamatan dinormalisasi dan divalidasi 31/31 sebelum peta ditampilkan.
