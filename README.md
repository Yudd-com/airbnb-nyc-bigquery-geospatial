# Analisis Listing Airbnb NYC 2019 (Google BigQuery + Folium)

Notebook: `airbnb_nyc_bigquery.ipynb`

## Masalah & Metode
Mengunggah 48.895 baris data listing Airbnb New York City 2019 (16 kolom) ke Google BigQuery lalu menjalankan 5 kueri SQL analitik: distribusi borough, top 10 neighbourhood, statistik harga per tipe kamar, top 15 host, dan segmentasi ketersediaan tahunan. Hasilnya dipetakan dengan Folium dan dilengkapi baseline prediksi harga (train 39.104, test 9.777).

## Hasil Utama
- **Dominasi borough (BigQuery):** Manhattan (`21.659` listing, rata-rata `$196,43`) dan Brooklyn (`20.094` listing, rata-rata `$123,95`) menyumbang mayoritas pasokan.
- **Harga per tipe kamar:** Entire home/apt `$211,04` (`25.405` listing), Private room `$89,37` (`22.318`), Shared room `$70,25` (`1.158`).
- **Neighbourhood terpadat:** Williamsburg (`3.919` listing), Bedford-Stuyvesant (`3.710`), Harlem (`2.658`).
- **Baseline prediksi harga (data uji):** Gradient Boosting terbaik (`R² = 0,1635`, `MAE = $65,81`, `RMSE = $206,26`), diikuti Random Forest (`R² = 0,1600`, `MAE = $67,33`) dan Ridge (`R² = 0,0977`, `MAE = $74,19`).

## Catatan Keterbatasan
Nilai `R²` regresi rendah karena dataset tidak memuat luas ruangan, jumlah kamar tidur, maupun daftar fasilitas. Kekuatan utama proyek ini ada pada analitik SQL BigQuery dan pemetaan geospasial.
