# Kontrak output prediksi

Aplikasi membaca file opsional `hasil_prediksi.csv` pada folder ini.

Kolom wajib:

- `kecamatan`
- `jenjang`
- `tanggal_target`
- `prediksi` atau `predicted`

Kolom untuk evaluasi aktual:

- `aktual` atau `actual`
- `model` (mis. Linear Regression, Random Forest, XGBoost)
- `split` (mis. validation/test), jika tersedia

File evaluasi opsional `evaluasi_model.csv` membutuhkan kolom `model`, `MAE`, dan `RMSE`. Kolom `sMAPE` boleh disertakan jika sudah dihitung dari data evaluasi final.

Aplikasi tidak membuat nilai prediksi atau skor model sendiri. File hanya diisi dari output pemodelan final.
