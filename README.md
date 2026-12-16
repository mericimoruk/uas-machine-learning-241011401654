# UAS Machine Learning: K-Means, PCA, dan Q-Learning

- **Nama:** Anggela Merici Moruk
- **NIM:** 241011401654
- **Kelas:** Reg B
- **random_state:** 54

## Isi repositori

- `tugas_UAS.ipynb`: notebook jawaban (sudah dijalankan, lengkap dengan output)
- `Kopi_Data.csv`, `Smartphone_Data.csv`, `Maze_Map.csv`: dataset

## Ringkasan hasil

### Bagian A: K-Means (data kopi)
- K terpilih: **4** (elbow dan silhouette sama-sama menunjuk K = 4)
- Inertia K = 4: **23,691**, silhouette: **0,6325**
- Cluster: Pelanggan Premium, Pemula, Harian, dan Reguler
- Pelanggan paling meragukan: P5 (jarak ke Centroid 0 = 0,833 dan Centroid 3 = 1,002)

### Bagian B: PCA + K-Means (smartphone)
- Explained variance: PC1 = 44,52%, PC2 = 34,43%, total 2 komponen = **78,95%** (3 komponen = 85,81%)
- K terpilih: **4**, silhouette pada data PCA: **0,7101**
- Segmen: Mid-range Ringkas, Performa Baterai Jumbo, Flagship, dan Entry-level
- Hanya 2 dari 120 smartphone yang dikelompokkan berbeda antara data PCA dan data 7 fitur

### Bagian C: Q-Learning (labirin)
- Rata-rata total reward: 50 episode pertama = **-50,4**, 50 episode terakhir = **9,24**
- Jalur yang dipelajari: **10 langkah**, total reward **+11**, tidak melewati lumpur
- Jalur lewat lumpur hanya 8 langkah dengan total reward +4
- Reward lumpur -1 dan -2: lewat lumpur. Reward lumpur -5 dan -10: memutar. Reward lumpur -3: kedua jalur sama (total reward 11)

### Bagian D dan Bonus
- Bagian D: jawaban konsep ada di notebook
- Bonus: hasil scikit-learn sama dengan implementasi sendiri (inertia kopi 23,691 dan silhouette kopi 0,6325). Pada smartphone, inertia 57,9624 (sendiri) dan 57,9853 (sklearn), dan loading PCA sama persis.
