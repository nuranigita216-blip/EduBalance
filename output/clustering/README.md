# Kontrak output clustering

Aplikasi membaca file opsional `hasil_clustering.csv` pada folder ini.

Kolom wajib:

- `kecamatan`: nama kecamatan yang sama dengan CSV bersih.
- `cluster`: label cluster dari hasil K-Means.

Kolom opsional:

- `jenjang`: jika model menghasilkan cluster per jenjang.
- `tanggal_snapshot`: tanggal snapshot indikator yang dipakai untuk clustering.
- `PC1` dan `PC2` (atau `pca_1` dan `pca_2`): koordinat proyeksi PCA untuk scatter plot.

File evaluasi opsional `evaluasi_clustering.csv` menggunakan kolom `metrik` dan `nilai`.

Jangan memasukkan label atau nilai evaluasi contoh. Hanya ekspor hasil pipeline K-Means yang sudah dijalankan dan diperiksa.
