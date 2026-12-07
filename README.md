# UAS Machine Learning: K-Means, PCA, & Q-Learning

- **Nama**  : MUHAMAD FATIR
- **NIM**   : 241011402714
- **Kelas** : Reg B
- **random_state** : 14 (2 digit terakhir NIM)

Notebook: [`tugas_UAS.ipynb`](tugas_UAS.ipynb) (sudah dijalankan lengkap dengan output). Hanya memakai `numpy`, `pandas`, `matplotlib` (scikit-learn hanya pada soal Bonus).

## Ringkasan Hasil

### Bagian A: K-Means (Kopi_Data.csv)
- K terpilih = **4** (elbow di K=4, silhouette tertinggi 0,6325, inertia 23,69).
- Dengan 10 `random_state` berbeda, inertia ada 4 nilai (23,69 sampai 45,41), sehingga dipakai `kmeans_best` (n_init=10).
- Cluster: Reguler Menengah (31), Premium Santai (24), Pengunjung Sesekali (30), Harian Hemat (35).
- Pelanggan baru paling meragukan: **P5** (selisih jarak dua centroid terdekat 0,169).

### Bagian B: PCA + K-Means (Smartphone_Data.csv)
- Explained variance: PC1 44,52%, PC2 34,43%; 2 komponen = **78,95%**, 3 komponen = 85,81% (butuh 3 komponen untuk >= 80%).
- K terpilih = **4** (silhouette 0,7091 pada ruang PCA).
- Segmen: Flagship Kamera (27), Mid-range Ringan (33), Baterai Jumbo & Performa (30), Entry-level (30).
- Perbandingan dengan K-Means 7 fitur tanpa PCA: hanya **3 dari 120** smartphone berbeda kelompok.
- HP baru: H1 Entry-level, H2 Flagship Kamera, H3 Baterai Jumbo & Performa, H4 Mid-range Ringan.

### Bagian C: Q-Learning (Maze_Map.csv)
- Jalur manual: lewat lumpur 8 langkah (reward 4), memutar 10 langkah (reward 11).
- Training (alpha 0,1; gamma 0,9; 500 episode): rata-rata reward 50 episode pertama -48,34, 50 terakhir 8,56.
- Jalur yang dipelajari: **10 langkah, total reward 11, tidak melewati lumpur** (sama dengan perhitungan manual).
- Eksperimen reward lumpur: -1 dan -2 lewat lumpur; -5 dan -10 memutar; reward -3 membuat total reward kedua jalur sama (11).
- Hyperparameter: alpha 0,01 gagal mencapai goal; epsilon_decay 0,999 membuat reward training rendah (-22,66) walau jalur akhir benar.

### Bonus: scikit-learn
Hasil K-Means (Kopi) dan PCA identik; K-Means pada PCA smartphone berbeda pada 1 dari 120 data karena inisialisasi/konvergensi berbeda.
