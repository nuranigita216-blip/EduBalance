# Kontrak integrasi hasil model

Aplikasi menyediakan halaman Clustering dan Prediksi, tetapi ZIP sumber yang diperiksa belum memuat output model K-Means, Random Forest, atau XGBoost. File Excel pembagian tugas juga menandai pekerjaan model tahap 3 masih berstatus Belum. Oleh sebab itu halaman terkait dibuat siap-integrasi dan menampilkan pesan yang jelas sampai output model diserahkan.

## Clustering

Letakkan hasil label K-Means pada `output/clustering/hasil_clustering.csv` dengan kolom minimal `kecamatan,cluster`. Tambahkan `PC1,PC2` jika ingin menampilkan scatter PCA dan `jenjang,tanggal_snapshot` jika hasil cluster dibangun per jenjang/snapshot. File evaluasi opsional `evaluasi_clustering.csv` berisi `metrik,nilai`.

## Prediksi

Letakkan hasil prediksi pada `output/predictions/hasil_prediksi.csv` dengan kolom minimal `kecamatan,jenjang,tanggal_target,prediksi`. Jika aktual tersedia, tambahkan `aktual`. Untuk membedakan model dan split, tambahkan `model` dan `split`. File evaluasi opsional `evaluasi_model.csv` berisi `model,MAE,RMSE` dan bisa ditambah `sMAPE`.

## Aturan penting

- Nama kecamatan harus mengikuti nilai pada dataset bersih.
- Rasio tetap berarti murid dibagi guru.
- Periode target harus sesuai dengan definisi target pada notebook modelling.
- Metrik harus dihitung pada split validation/test yang benar, bukan pada data latih saja.
- Jangan menulis nilai prediksi/cluster dummy sebagai hasil final.
