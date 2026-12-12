# Integrasi output model EduBalance

## Output yang dibaca Streamlit

- `output/app_data/long_edubalance.csv`: data observasi aktual untuk dashboard dan analisis.
- `output/clustering/hasil_clustering.csv`: label cluster final Agglomerative Ward, label pembanding K-Means, fitur cluster, dan koordinat PCA.
- `output/clustering/evaluasi_clustering.csv`: ringkasan metrik clustering dalam format `metrik,nilai`.
- `output/predictions/hasil_prediksi.csv`: hasil test dalam format panjang (long), satu baris per observasi, horizon, dan model.
- `output/predictions/evaluasi_model.csv`: metrik test untuk Linear Regression, Random Forest, dan XGBoost.
- `output/predictions/forecast_nov2026_apr2027.csv`: forecast enam bulan ke depan.
- `output/predictions/ringkasan_forecast_per_jenjang.csv`: ringkasan forecast per jenjang.

## Model

Clustering yang ditampilkan: Agglomerative Ward (K=3), dengan K-Means sebagai pembanding. Predictive modeling: Linear Regression, Random Forest, dan XGBoost. Pemilihan model predictive dilakukan berdasarkan validation; metrik test ditampilkan untuk evaluasi akhir.

## Menjalankan aplikasi

1. Instal dependensi dari `requirements.txt`.
2. Jalankan `streamlit run app.py`.
3. Pastikan seluruh file output di atas tersedia pada jalur yang sama.

## Catatan

Forecast merupakan estimasi model, bukan data aktual. Label Agglomerative digunakan untuk 31 kecamatan yang menjadi unit analisis tetap; Agglomerative tidak menyediakan `predict` untuk kecamatan baru tanpa proses clustering ulang.
