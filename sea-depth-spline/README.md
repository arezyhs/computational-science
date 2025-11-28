# 🌊 Aproksimasi Kedalaman Laut dengan Interpolasi Spline Polinomial

Proyek ini mengimplementasikan berbagai teknik **Interpolasi Spline Polinomial** untuk memodelkan profil kedalaman laut antara Teluk Suak dan Pulau Lemukutan menggunakan Python. Implementasi mencakup perbandingan spline linear, kuadratik, kubik, dan kuartik.

## 🎯 Tujuan Proyek

Mengembangkan dan membandingkan metode interpolasi spline untuk:
- Memodelkan topografi dasar laut dengan akurat
- Menganalisis efektivitas berbagai derajat spline
- Mengevaluasi error dan akurasi setiap metode
- Memberikan persamaan interval untuk analisis detail

## 🌍 Dataset Penelitian

**Lokasi**: Profil kedalaman laut antara Teluk Suak dan Pulau Lemukutan  
**Sumber Data**: Berdasarkan penelitian Hariski, M., Kusumastuti, N., & Yudhi, Y. (2024)  
**Referensi**: *"Cubic Spline Interpolation to Approximate Sea Depth Between Teluk Suak and Lemukutan Island"*  
**Publikasi**: EPSILON: Jurnal Matematika Murni dan Terapan, 18(1)

## 🔧 Metode Implementasi

### 1. Spline Linear
- **Deskripsi**: Interpolasi segmental linear antara titik data
- **Karakteristik**: Sederhana, kontinyu, tidak smooth pada titik sambung
- **Output**: Persamaan linear untuk setiap interval

### 2. Spline Kuadratik  
- **Deskripsi**: Polinomial derajat 2 untuk setiap segmen
- **Karakteristik**: Lebih fleksibel dari linear, smooth di turunan pertama
- **Aplikasi**: Cocok untuk data dengan perubahan gradual

### 3. Spline Kubik
- **Deskripsi**: Polinomial derajat 3 dengan kontinuitas hingga turunan kedua
- **Karakteristik**: Paling umum digunakan, memberikan kurva yang sangat halus
- **Output**: Persamaan kubik untuk setiap interval

### 4. Spline Kuartik
- **Deskripsi**: Polinomial derajat 4 menggunakan `UnivariateSpline`
- **Karakteristik**: Fleksibilitas tinggi, berisiko overfitting
- **Aplikasi**: Untuk data kompleks dengan variasi tinggi

## 📊 Fitur Utama

1. **Multi-Derajat Spline**: Implementasi 4 jenis spline berbeda
2. **Analisis Error Komprehensif**: MSE, RMSE, MAE, dan MAPE
3. **Persamaan Interval**: Output persamaan matematika untuk spline linear dan kubik
4. **Visualisasi Perbandingan**: Grafik overlay semua metode spline
5. **Evaluasi Kinerja**: Tabel perbandingan metrik error

## 🧮 Metrik Evaluasi

| Metode Spline | MSE    | RMSE   | MAE    | MAPE   |
|---------------|--------|--------|--------|--------|
| Linear        | 0.0000 | 0.0000 | 0.0000 | 0.00%  |
| Kuadratik     | 0.0462 | 0.2149 | 0.1439 | 2.87%  |
| Kubik         | 0.0515 | 0.2270 | 0.1513 | 3.02%  |
| Kuartik       | 1.0796 | 1.0390 | 0.7895 | 22.15% |

## 📈 Analisis Hasil

### Spline Linear
- **Kelebihan**: Error minimal, implementasi sederhana
- **Kekurangan**: Tidak smooth, transisi tajam antar segmen
- **Rekomendasi**: Untuk analisis akurasi tinggi dengan data stabil

### Spline Kubik (Optimal)
- **Kelebihan**: Keseimbangan antara akurasi dan smoothness
- **Karakteristik**: Kontinuitas hingga turunan kedua
- **Rekomendasi**: Pilihan terbaik untuk pemodelan kedalaman laut

### Spline Kuartik
- **Kekurangan**: Overfitting, error tinggi (MAPE 22.15%)
- **Penyebab**: Kompleksitas berlebihan untuk dataset ini
- **Kesimpulan**: Tidak cocok untuk data kedalaman laut

## 💻 Cara Penggunaan

1. **Load Data**: Import dataset kedalaman laut
2. **Run Notebook**: Execute semua cell secara berurutan  
3. **Analisis Output**: Lihat tabel perbandingan dan grafik
4. **Interpretasi**: Gunakan hasil untuk aplikasi oseanografi

## 📂 File dalam Proyek

- `Sea_Depth_Approximation_Using_Polynomial_Spline_Interpolation.ipynb`: Notebook utama
- `README.md`: Dokumentasi proyek (file ini)

## 🛠️ Dependencies

- **Python 3.x**
- **NumPy**: Komputasi numerik dan array
- **SciPy**: Algoritma spline dan interpolasi
- **Matplotlib**: Visualisasi dan plotting
- **Pandas**: Manipulasi data (opsional)

## 🔬 Aplikasi Praktis

- **Oseanografi**: Pemodelan topografi dasar laut
- **Navigasi**: Perencanaan rute kapal
- **Konstruksi Laut**: Desain infrastruktur pantai
- **Penelitian Kelautan**: Analisis perubahan morfologi

## 📖 Referensi Teori

### Spline Kubik Natural
Untuk n+1 titik data, spline kubik S(x) memenuhi:

$$S''(x_0) = S''(x_n) = 0$$

Dengan kondisi kontinuitas:
- $S(x_i) = y_i$
- $S'(x_i^-) = S'(x_i^+)$  
- $S''(x_i^-) = S''(x_i^+)$

### Error Spline
Error teoritis untuk spline kubik:

$$|f(x) - S(x)| \leq \frac{5h^4}{384} \max |f^{(4)}(x)|$$

dimana h adalah spacing maksimum antar titik.

## 📚 Referensi

Hariski, M., Kusumastuti, N., & Yudhi, Y. (2024). *Cubic Spline Interpolation to Approximate Sea Depth Between Teluk Suak and Lemukutan Island*. EPSILON: Jurnal Matematika Murni dan Terapan, 18(1). [ResearchGate](https://www.researchgate.net/publication/384757784_CUBIC_SPLINE_INTERPOLATION_TO_APPROXIMATE_SEA_DEPTH_BETWEEN_TELUK_SUAK_AND_LEMUKUTAN_ISLAND)

---

*Dikembangkan untuk penelitian oseanografi dan pembelajaran metode numerik*