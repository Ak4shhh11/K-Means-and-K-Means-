# K-Means Clustering on Customer Data

## Deskripsi Proyek

Proyek ini adalah implementasi algoritma K-Means clustering untuk mengelompokkan data customer berdasarkan usia (Age) dan pendapatan (Income). Menggunakan dataset sederhana dengan 10 customer untuk mendemonstrasikan perbedaan antara inisialisasi centroid manual dan menggunakan K-Means++.

## Fitur

- Clustering dengan K=2
- Perbandingan antara centroid manual dan K-Means++
- Visualisasi hasil clustering menggunakan matplotlib
- Output tabel hasil dan centroid akhir

## Dependencies

- Python 3.x
- pandas
- numpy
- matplotlib
- scikit-learn

## Instalasi

```bash
pip install pandas numpy matplotlib scikit-learn
```

## Penggunaan

1. Buka file `T7-TI24J-20240040267-Daffa.ipynb` di Jupyter Notebook atau JupyterLab
2. Jalankan sel-sel secara berurutan
3. Lihat hasil clustering dan visualisasi

## Dataset

Dataset terdiri dari 10 customer dengan fitur:

- CustID: ID Customer
- Age: Usia
- Income: Pendapatan

## Hasil Clustering

### Dengan Centroid Manual

- Centroid Awal: [[33,57], [47,115]]
- Centroid Akhir: [[35.57, 44.86], [47, 156]]

### Dengan K-Means++

- Menggunakan inisialisasi otomatis untuk centroid awal
- Hasil clustering yang berbeda dari manual

## Visualisasi

Proyek menyediakan scatter plot untuk membandingkan hasil clustering antara metode manual dan K-Means++.

## Penulis

Daffa (Akash) - T7-TI24J-20240040267

## Catatan

Kode menggunakan alias nama seperti `akash_pd` untuk pandas dan `awenk_np` untuk numpy sebagai gaya personal.</content>
<parameter name="filePath">c:\Users\DeLima\Desktop\ml-testing\README.md
