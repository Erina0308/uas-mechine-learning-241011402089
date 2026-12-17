Tugas UAS: K-Means, PCA, & Q-Learning

Identitas Mahasiswa 
Nama: Erina ardian prasasti 
NIM: 241011402089 
Kelas: 05TPLE005 (Reg C)
# Tugas UAS Machine Learning — Unsupervised Learning (NumPy From Scratch)

Implementasi mandiri algoritma unsupervised learning menggunakan NumPy (StandardScaler, PCA, dan KMeans dengan RANDOM_STATE = 89) tanpa bergantung pada scikit-learn sebagai pipeline utama, dijalankan di Jupyter/VS Code melalui tugas_UAS.ipynb.

## 1. Struktur Folder Proyek
uas_mechine learning_241011402089/
├── Kopi_Data.csv
├── Smartphone_Data.csv
├── Maze_Map.csv
├── tugas_UAS.ipynb
└── README.md

## 2. Metodologi & Komponen Utama
- Standardisasi Fitur (StandardScaler): Menormalkan setiap fitur numerik ke skala seragam (rata-rata 0 dan standar deviasi 1) sebelum reduksi dimensi dan clustering.
- Reduksi Dimensi (PCA): Menghitung covariance matrix, eigenvalue dan eigenvector, explained variance ratio, cumulative variance, scree plot, serta proyeksi 2 dimensi (PC1 vs PC2) untuk visualisasi data dan centroid.
- Klasterisasi (KMeans & Evaluasi K): Menentukan jumlah klaster terbaik melalui Elbow Method (inertia / WCSS) dan Silhouette Score, lalu menyusun profil tiap klaster pada skala fitur/data aslinya.

## 3. Ringkasan Hasil Analisis per Dataset
- Kopi_Data.csv (120 sampel, K = 4): Terbagi menjadi 4 klaster dengan distribusi jumlah anggota yang cukup merata (24 hingga 35 sampel per klaster) dan karakteristik fitur yang terdiferensiasi antar kelompok.
- Smartphone_Data.csv (120 sampel, 7 fitur numerik, K = 3, Silhouette Score = 0.4565): Data lengkap tanpa missing value pada fitur Harga, RAM, Storage, Kamera, Baterai, Berat, dan Layar, membentuk 3 segmen perangkat dengan pemisahan yang cukup jelas dan diproyeksikan ke ruang PC1 vs PC2.
- Maze_Map.csv (7 baris x 9 kolom, K = 3, Silhouette Score = 0.3021): Simbol grid (W, H, M, ., S, G) dikonversi ke nilai numerik dan distandarisasi per baris:
  - Cluster 0 (Baris 0, 2, 4, 6): didominasi ruang kosong (.) serta memuat titik awal (S) dan tujuan (G).
  - Cluster 1 (Baris 5): kombinasi ruang kosong (.) dan dinding (W) tanpa simbol rintangan bahaya/monster.
  - Cluster 2 (Baris 1, 3): kepadatan dinding (W) lebih tinggi serta memuat simbol bahaya (H) dan monster (M).

## 4. Validasi Numerik (Pengujian Silang vs scikit-learn)
Sebagai uji ketepatan perhitungan from scratch pada Smartphone_Data.csv:
- StandardScaler: selisih maksimum 0.0
- PCA (Explained Variance Ratio 2D): selisih maksimum 5.551115123125783e-17
- KMeans (K = 3): inertia NumPy 333.2635 identik dengan scikit-learn (333.2635)

## 5. Cara Menjalankan
1. Buka tugas_UAS.ipynb di VS Code atau Jupyter Notebook.
2. Pastikan seluruh sel definisi kelas (StandardScaler, PCA, KMeans / kmeans_best) dan RANDOM_STATE = 89 berada di atas sel analisis.
3. Jalankan Restart & Run All dari awal hingga akhir agar seluruh tabel, grafik, dan ringkasan klaster tersimpan.
