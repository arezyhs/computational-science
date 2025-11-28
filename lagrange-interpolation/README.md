# 📈 Implementasi Interpolasi Polinomial Lagrange

Proyek ini mengimplementasikan **Interpolasi Polinomial Lagrange** untuk memprediksi nilai berdasarkan data diskrit menggunakan Python. Implementasi mencakup dua studi kasus: prediksi emisi CO₂ dan analisis laju erosi pipa dengan berbagai orde interpolasi.

## 🎯 Tujuan Proyek

Mengembangkan dan mengevaluasi algoritma interpolasi Lagrange untuk:
- Memprediksi nilai di titik target berdasarkan data historis
- Menganalisis error dan akurasi prediksi
- Membandingkan performa berbagai orde interpolasi
- Memvisualisasikan hasil interpolasi dan batas error

## 📊 Studi Kasus

### 1. Prediksi Emisi CO₂
- **Data**: Emisi CO₂ tahunan dari berbagai sumber
- **Target**: Prediksi emisi pada tahun tertentu
- **Aplikasi**: Perencanaan kebijakan lingkungan

### 2. Analisis Laju Erosi Pipa
- **Data**: Tingkat erosi terhadap faktor-faktor tertentu
- **Target**: Estimasi laju erosi pada kondisi baru
- **Aplikasi**: Maintenance dan desain infrastruktur

## 🔧 Fitur Utama

1. **Interpolasi Multi-Orde**: Mendukung berbagai orde interpolasi (1-n)
2. **Estimasi Error**: Menghitung batas error dengan dua metode berbeda
3. **Analisis Akurasi**: Evaluasi menggunakan MAPE, MAE, RMSE, dan R²
4. **Visualisasi Komprehensif**: Grafik polinomial, titik data, dan batas error
5. **Perbandingan Metode**: Analisis performa antar orde interpolasi

## 🧮 Metode Implementasi

### Fungsi `lagrange_polynomial`
Membuat polinomial Lagrange simbolik berdasarkan titik-titik data yang diberikan.

**Parameter:**
- `x_values`: Array titik data independen
- `y_values`: Array nilai dependen yang bersesuaian

### Fungsi `lagrange_interpolation`
Melakukan interpolasi pada titik target dengan orde yang ditentukan.

**Parameter:**
- `x_values`, `y_values`: Data interpolasi
- `x_target`: Titik target untuk prediksi
- `order`: Orde interpolasi yang diinginkan

### Estimasi Error
1. **Metode Finite Difference**: Berdasarkan turunan dan jarak antar titik
2. **Metode Smooth Curve**: Menggunakan aproksimasi kurva halus

### Metrik Evaluasi
- **MAPE**: Mean Absolute Percentage Error
- **MAE**: Mean Absolute Error  
- **RMSE**: Root Mean Square Error
- **R²**: Koefisien determinasi

## 📈 Visualisasi Hasil

Grafik output menampilkan:
- **Titik data asli** (lingkaran biru)
- **Kurva interpolasi** untuk setiap orde (garis berwarna)
- **Titik prediksi** pada target (marker khusus)
- **Batas error** untuk setiap metode estimasi

## 💻 Cara Penggunaan

1. **Siapkan Data**: Definisikan array `X` dan `Y`
2. **Tentukan Target**: Set nilai `x_target` untuk prediksi
3. **Pilih Orde**: Tentukan `set_order` untuk interpolasi
4. **Jalankan Kode**: Execute notebook untuk hasil dan visualisasi

## 📂 File dalam Proyek

- `Lagrange_Interpolation_Emisi CO2.ipynb`: Implementasi untuk kasus emisi CO₂
- `Lagrange_Interpolation_Laju Erosi Pipa.ipynb`: Implementasi untuk kasus erosi pipa
- `README.md`: Dokumentasi proyek (file ini)

## 📋 Output Program

- Tabel prediksi untuk setiap orde interpolasi
- Metrik error dan akurasi
- Grafik perbandingan visual
- Analisis performa model

## 🛠️ Dependencies

- **Python 3.x**
- **NumPy**: Komputasi array dan matematika
- **Matplotlib**: Visualisasi dan plotting
- **SymPy**: Komputasi simbolik untuk polinomial
- **Pandas**: Manipulasi data (opsional)

## 🔬 Aplikasi Praktis

- **Forecasting**: Prediksi data time-series
- **Data Smoothing**: Menghaluskan data dengan noise
- **Missing Value Imputation**: Mengisi data yang hilang
- **Engineering Design**: Interpolasi dalam desain teknik

## 📖 Referensi Teori

Interpolasi Lagrange menggunakan formula:

$$P(x) = \sum_{i=0}^{n} y_i \prod_{j=0, j \neq i}^{n} \frac{x - x_j}{x_i - x_j}$$

Dengan error bound teoretis:

$$E(x) = \frac{f^{(n+1)}(\xi)}{(n+1)!} \prod_{i=0}^{n} (x - x_i)$$

---

*Dikembangkan untuk pembelajaran metode numerik dalam computational science*
