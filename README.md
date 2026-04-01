# Harisenin-BooKil---Data-Analyst-Sesi-2
Harisenin-BooKil---Data-Analyst-Sesi-2

# Bootcamp Data Analyst - Sesi 2: Analisis Superstore

## 📋 Tentang Proyek
Proyek ini merupakan tugas kedua dalam program Bootcamp Data Analyst yang berfokus pada analisis data penjualan Superstore menggunakan Python dan Pandas. Analisis mencakup seluruh alur data dari pembersihan hingga visualisasi.

## 📊 Dataset
Dataset berisi **10.014 transaksi penjualan** dengan informasi:
- Order ID: ID unik pesanan
- Customer Name: Nama pelanggan
- Segment: Segmen pelanggan (Consumer, Corporate, Home Office)
- Category: Kategori produk (Furniture, Office Supplies, Technology)
- Sub-Category: Sub-kategori produk (Bookcases, Chairs, Labels, dll)
- Sales: Total penjualan ($)
- Quantity: Jumlah barang
- Discount: Diskon yang diberikan
- Profit: Keuntungan
- Region: Wilayah (East, West, Central, South)
- Order Date & Ship Date: Tanggal pesan dan kirim

## 🎯 Tujuan Analisis
1. Analisis Awal - Import data dan cek tipe data
2. Pembersihan Data - Handle missing values, duplikasi, inkonsistensi format
3. Outlier Detection - Identifikasi nilai ekstrim pada Sales, Quantity, Profit
4. Feature Engineering - Binning (Performance Level & Shipping Status)
5. Univariate Analysis - Analisis distribusi Sales dan Profit
6. Correlation Analysis - Hubungan antar variabel numerik
7. Cross Tabulation - Analisis silang kategori dengan region, shipping, performa
8. Data Visualization - 6 visualisasi untuk menjawab misi bisnis

## 🛠️ Tools yang Digunakan
- Google Colab - Lingkungan eksekusi
- Python 3 - Bahasa pemrograman
- Pandas - Manipulasi dan analisis data
- NumPy - Operasi numerik
- Matplotlib & Seaborn - Visualisasi data

## 📈 Hasil Analisis
| Metrik | Nilai |
|--------|-------|
| Mean | 229.85 |
| Median | 54.48 |
| Skewness | 12.97 (Positif) |

##  📈 Hasil Visualisasi
- Heatmap Korelasi - Sales memiliki korelasi positif dengan Profit (0.15)
- Boxplot Sales per Kategori - Deteksi transaksi paus (outlier) di setiap kategori
- Tren Penjualan Bulanan - Pola musiman penjualan dari 2014-2017
- Donut Chart Segmen - Proporsi penjualan: Consumer ~50%
- Scatter Plot Diskon vs Profit - Dampak diskon terhadap profitabilitas
- 100% Stacked Bar - Evolusi mode pengiriman per tahun
- Heatmap Regional - Profitabilitas per sub-kategori dan region

