# Panduan menjalankan notebook di Google Colab

## File yang digunakan

- `notebooks/CAPSTONE_EDUBALANCE.ipynb`: notebook utama untuk Bagian 1–8 (audit, cleaning, EDA, rancangan target, feature engineering, temporal split, dan ekspor data bersih).
- `notebooks/EDUBALANCE_DESAIN_UI.ipynb`: notebook terpisah untuk Bagian 9 (sketsa lima halaman, daftar grafik, filter, kebutuhan peta, fallback, preview peta, dan ekspor spesifikasi).

Kedua notebook membaca file data dari struktur proyek. Seluruh dataset mentah, data bersih, dan GeoJSON batas kecamatan sudah ada di ZIP proyek.

## A. Cara termudah memakai Google Drive

1. Unggah `EduBalance_Surabaya_Final.zip` ke Google Drive.
2. Buka Google Colab dan buat notebook kosong.
3. Jalankan:

```python
from google.colab import drive
drive.mount('/content/drive')
```

4. Ekstrak ZIP ke `/content` (ubah path Drive sesuai lokasi file Anda):

```python
import zipfile
from pathlib import Path

zip_path = Path('/content/drive/MyDrive/EduBalance_Surabaya_Final.zip')
extract_to = Path('/content')

with zipfile.ZipFile(zip_path, 'r') as z:
    z.extractall(extract_to)

PROJECT = Path('/content/EduBalance_Surabaya_Final')
print('Folder proyek:', PROJECT)
```

5. Instal dependensi notebook:

```python
%cd /content/EduBalance_Surabaya_Final
!pip install -r requirements_notebook.txt
```

6. Di Google Colab, pilih **File → Upload notebook** dan unggah notebook yang ingin dijalankan dari folder `notebooks/`:
   - Jalankan `CAPSTONE_EDUBALANCE.ipynb` dahulu jika ingin mengulang proses audit dan cleaning dari CSV mentah.
   - Jalankan `EDUBALANCE_DESAIN_UI.ipynb` untuk membuat ulang wireframe, daftar grafik/filter, fallback, status peta, dan preview peta.

7. Pada notebook, jalankan **Runtime → Run all**. Notebook utama menulis data bersih ke `output/app_data/long_edubalance.csv`; notebook desain membaca file itu.

**Catatan:** Jika Anda hanya ingin mengulang desain UI, tidak perlu menjalankan notebook utama dari awal karena `output/app_data/long_edubalance.csv` dan GeoJSON sudah disertakan di ZIP.

## B. Cara menjalankan Streamlit dari komputer (VS Code)

1. Ekstrak ZIP ke komputer.
2. Buka folder `EduBalance_Surabaya_Final` di VS Code.
3. Buka Terminal pada folder utama proyek.
4. Jalankan:

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install --upgrade pip
pip install -r requirements.txt
python -m streamlit run app.py
```

5. Buka URL lokal yang muncul, biasanya `http://localhost:8501`.

Jika virtual environment sudah ada dan aktif, cukup jalankan `pip install -r requirements.txt` dan `python -m streamlit run app.py`.

## C. Output rancangan UI

Setelah notebook desain dijalankan, hasil berada di `output/ui/`:

- `wireframe_5_halaman_edubalance.png`
- `daftar_grafik.csv`
- `rencana_filter.csv`
- `rancangan_halaman.csv`
- `kebutuhan_data_peta.csv`
- `status_validasi_peta.csv`
- `fallback_visualisasi_tanpa_peta.png`
- `peta_preview_tanpa_tile.png`

## D. Catatan dataset dan peta

File data bersih memuat 6.517 baris, 31 kecamatan, empat jenjang, dan rentang Januari 2022–Oktober 2026. GeoJSON berisi 31 geometri valid. Pada file peta, nilai `KDCBPS` kosong; karena itu join dilakukan melalui nama kecamatan `WADMKC` setelah normalisasi dan divalidasi 31/31.
