# Clustering Zona Gempa Bumi Global dengan K-Means

Proyek *unsupervised learning* untuk mengelompokkan kejadian gempa bumi global ke dalam beberapa zona seismik menggunakan algoritma **K-Means Clustering**, berdasarkan data **USGS Earthquake Catalog** (2000–2024).

Berbeda dengan proyek klasifikasi yang membutuhkan label target, proyek ini murni mencari pola pengelompokan alami dari data — tanpa informasi "jawaban benar" sebelumnya.

## Dataset

Data bersumber dari katalog resmi **USGS (United States Geological Survey)**, mencakup **166.464 kejadian gempa bumi** dengan magnitude ≥ 4,5 secara global dari tahun 2000 hingga 2024.

Fitur yang digunakan untuk clustering:

| Fitur | Keterangan |
|---|---|
| `latitude` | Garis lintang lokasi episentrum |
| `longitude` | Garis bujur lokasi episentrum |
| `depth` | Kedalaman pusat gempa (km) |
| `mag` | Magnitude (kekuatan gempa) |

Dataset tidak memiliki missing value pada keempat kolom di atas.

## Metodologi

1. **Eksplorasi data** — distribusi magnitude dan sebaran geografis seluruh kejadian gempa
2. **Preprocessing (Scaling)** — menggunakan `StandardScaler`, karena K-Means bekerja berdasarkan jarak antar titik. Tanpa scaling, fitur dengan rentang nilai besar seperti `depth` (0–700 km) akan mendominasi perhitungan jarak dibanding `mag` (3,4–9,1)
3. **Penentuan jumlah cluster optimal** — menggunakan **Elbow Method** dan **Silhouette Score**. Untuk efisiensi komputasi pada data besar (166 ribuan baris), Silhouette Score dihitung dari sampel acak 10.000 data
4. **Training K-Means** — dengan k=4, dipilih karena menghasilkan Silhouette Score tertinggi (0,3705) dibanding nilai k lainnya (2–10)
5. **Visualisasi** — hasil cluster diplot langsung pada peta sebaran (latitude-longitude), tanpa perlu reduksi dimensi karena data sudah dalam bentuk koordinat geografis
6. **Profiling cluster** — menghitung rata-rata `depth` dan `mag` per cluster, serta lokasi (`place`) yang paling sering muncul di tiap cluster sebagai validasi kontekstual

## Hasil

| Cluster | Jumlah Kejadian | Contoh Lokasi Dominan |
|---|---|---|
| 0 | 91.166 | Bonin Islands, Izu Islands, Kuril Islands (Jepang) |
| 1 | 19.610 | South Sandwich Islands, Loyalty Islands, Mid-Atlantic Ridge |
| 2 | 7.561 | Fiji, Kermadec Islands |
| 3 | 48.127 | South Sandwich Islands, Kermadec Islands |

**Temuan utama:**
- Cluster yang dihasilkan K-Means selaras dengan pola geologis nyata — sebagian besar lokasi dominan tiap cluster berada di sepanjang **Cincin Api Pasifik (Pacific Ring of Fire)**, kawasan yang memang dikenal memiliki aktivitas seismik tinggi
- Perbedaan rata-rata kedalaman (`depth`) antar cluster mengindikasikan adanya perbedaan karakteristik zona subduksi — beberapa kawasan menghasilkan gempa dengan kedalaman jauh lebih besar dibanding kawasan lain
- Validasi menggunakan kolom `place` menunjukkan bahwa pengelompokan berbasis angka murni (lat, long, depth, mag) ternyata cukup koheren secara geografis

## Struktur Repository

```
├── earthquake_kmeans_clustering.ipynb   # Notebook utama (EDA, clustering, visualisasi, profiling)
├── earthquake.csv                       # Dataset (USGS Earthquake Catalog, magnitude ≥ 4.5, 2000-2024)
└── README.md
```

## Cara Menjalankan

1. Clone repo ini
   ```bash
   git clone https://github.com/username/earthquake-kmeans-clustering.git
   cd earthquake-kmeans-clustering
   ```
2. Install dependency
   ```bash
   pip install pandas numpy matplotlib seaborn scikit-learn jupyter
   ```
3. Jalankan notebook
   ```bash
   jupyter notebook earthquake_kmeans_clustering.ipynb
   ```

Atau langsung buka di [Google Colab](https://colab.research.google.com/) dengan mengunggah notebook dan dataset.

## Keterbatasan

- K-Means mengasumsikan cluster berbentuk bulat (*spherical*), sementara zona seismik nyata cenderung memanjang mengikuti garis batas lempeng tektonik — bentuk yang lebih cocok ditangkap oleh algoritma seperti **DBSCAN**
- Koordinat `longitude` bersifat siklikal (nilai -180° dan +180° sebenarnya berdekatan secara geografis), namun diperlakukan sebagai nilai linear biasa oleh K-Means maupun `StandardScaler`
- Silhouette Score dihitung dari sampel data, bukan keseluruhan populasi, sehingga hanya bersifat estimasi

## Rencana Pengembangan Lanjutan

- Membandingkan hasil dengan **DBSCAN**, yang tidak memerlukan penentuan jumlah cluster di awal dan lebih sesuai untuk pola geospasial memanjang
- Menggunakan jarak **Haversine** (jarak permukaan bumi) alih-alih jarak Euclidean biasa untuk data koordinat geografis
- Menambahkan dimensi waktu untuk menganalisis pola temporal (musiman/tren jangka panjang) dalam tiap cluster
- Validasi hasil cluster terhadap data batas lempeng tektonik untuk konfirmasi ilmiah lebih lanjut

## Sumber Data

Data diperoleh dari **USGS Earthquake Catalog**, dikompilasi oleh komunitas open-source pada repository [SeismicDataWorldwide](https://github.com/nadeeshafdo/SeismicDataWorldwide).
