# Prediksi Artis Populer 2024

Analisis lagu dan artis terpopuler di Spotify tahun 2023, disertai prediksi artis populer tahun 2024 dengan regresi linear. Proyek ini merupakan tugas besar mata kuliah Kecerdasan Buatan.

## Tahapan Analisis

- Pembersihan data dan analisis korelasi
- Identifikasi 10 lagu dan 10 artis dengan jumlah streams tertinggi
- Pelatihan model regresi linear dari data playlist dan chart
- Perbandingan pembagian data 80:20 dan 50:50 dengan Mean Squared Error

## Teknologi

- Python
- pandas dan scikit-learn
- Matplotlib
- Jupyter Notebook atau Google Colab

## Cara Menjalankan

1. Unduh dataset [Most Streamed Spotify Songs 2023](https://www.kaggle.com/code/adhamtarek147/most-streamed-spotify-songs-2023/) dari Kaggle.
2. Buka `Tubes_Kecerdasan_Buatan.ipynb` di Google Colab atau Jupyter.
3. Sesuaikan lokasi berkas pada variabel `path_file`, lalu jalankan semua sel.

## Catatan

- MSE pengujian lebih rendah pada pembagian 80:20 (3,21 × 10^17) dibandingkan 50:50 (4,47 × 10^17).
- Model dilatih dengan data satu periode, sehingga hasil untuk tahun 2024 merupakan estimasi dari pola tahun 2023, bukan proyeksi deret waktu.
