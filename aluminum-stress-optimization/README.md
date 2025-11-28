# 🔧 Optimisasi Stress-Strain Aluminium 6061-T651 dengan Golden Section Search

Proyek ini mengimplementasikan algoritma **Golden Section Search (GSS)** untuk menganalisis sifat mekanis material Aluminium 6061-T651 menggunakan MATLAB/Octave. Implementasi fokus pada pencarian titik tegangan maksimum (ultimate stress) melalui teknik optimisasi numerik.

## 🎯 Tujuan Proyek

Mengembangkan sistem optimisasi untuk:
- Menentukan titik tegangan maksimum material secara akurat
- Memodelkan hubungan stress-strain dengan regresi polinomial
- Membandingkan efektivitas algoritma GSS dengan metode built-in
- Menganalisis sifat mekanis material untuk aplikasi rekayasa

## 📊 Dataset Eksperimen

**Material**: Aluminium 6061-T651  
**Kondisi**: Uniaxial tension test pada 300K  
**File Data**: `T_300_F_1_171_133_31.csv`  
**Sumber**: [Mendeley Data Repository](https://doi.org/10.17632/rd6jm9tyb6.2)  
**Referensi**: Shields, M., et al. (2019) - Variability in thermo-mechanical behavior

## 🔧 Metode Implementasi

### 1. Pemodelan Polinomial
- **Derajat**: Regresi polinomial orde 4
- **Fungsi**: `polyfit` untuk fitting kurva stress-strain
- **Output**: Persamaan polinomial untuk karakteristik material

### 2. Golden Section Search
- **Algoritma**: Optimisasi berdasarkan rasio emas (φ = 1.618...)
- **Tujuan**: Mencari nilai strain di mana stress maksimum
- **Toleransi**: Presisi yang dapat disesuaikan
- **Iterasi**: Tracking konvergensi algoritma

### 3. Validasi dengan Built-in Method  
- **Fungsi**: `fminbnd` Octave untuk perbandingan
- **Verifikasi**: Cross-checking hasil optimisasi
- **Benchmark**: Evaluasi akurasi algoritma custom

## ⚙️ Fitur Utama

1. **Optimisasi GSS**: Implementasi algoritma Golden Section Search
2. **Model Polinomial**: Regresi derajat 4 untuk curve fitting
3. **Analisis Error**: Perhitungan RMSE dan MAE
4. **Perbandingan Metode**: Validasi dengan fungsi built-in
5. **Visualisasi**: Plot data asli, model, dan titik optimum

## 🧮 Algoritma Golden Section Search

### Prinsip Kerja
```matlab
function [x_opt, f_opt, iterasi] = golden_section_search(func, a, b, tol)
    phi = (1 + sqrt(5)) / 2;  % Rasio emas
    c = b - (b - a) / phi;
    d = a + (b - a) / phi;
    
    while abs(c - d) > tol
        if func(c) > func(d)
            b = d;
        else
            a = c;
        end
        % Update titik pencarian
        c = b - (b - a) / phi;
        d = a + (b - a) / phi;
        iterasi = iterasi + 1;
    end
    
    x_opt = (b + a) / 2;
    f_opt = func(x_opt);
end
```

### Keunggulan GSS
- **Konvergensi**: Guaranteed convergence untuk fungsi unimodal
- **Efisiensi**: Rasio pengurangan interval yang optimal
- **Robustness**: Tidak memerlukan informasi turunan
- **Simplicitas**: Implementasi yang straightforward

## 📈 Hasil Analisis

### Karakteristik Material
- **Ultimate Stress**: ~85.23 MPa
- **Strain pada UTS**: ~0.0185 
- **Modulus Elastisitas**: Dapat dihitung dari slope awal

### Metrik Evaluasi
- **RMSE**: 10.24 MPa (Root Mean Square Error)
- **MAE**: 6.61 MPa (Mean Absolute Error)
- **R²**: Koefisien determinasi untuk goodness of fit

### Perbandingan Algoritma
| Metode | Ultimate Stress (MPa) | Strain | Iterasi | Waktu Eksekusi |
|--------|----------------------|---------|---------|----------------|
| GSS Custom | 85.23 | 0.0185 | Variable | Fast |
| fminbnd Built-in | 85.23 | 0.0185 | N/A | Very Fast |

## 💻 Cara Penggunaan

1. **Setup Environment**: Pastikan MATLAB/Octave terinstall
2. **Load Data**: File CSV harus berada di working directory
3. **Run Script**: Execute `335_GSS.m`
4. **Analisis Output**: Lihat hasil optimisasi dan plot

## 📂 File dalam Proyek

- `335_GSS.m`: Script utama implementasi GSS
- `T_300_F_1_171_133_31.csv`: Dataset eksperimen material
- `README.md`: Dokumentasi proyek (file ini)

## 🛠️ Requirements

- **MATLAB R2016b+** atau **GNU Octave 4.0+**
- **CSV Reading Capability**: Fungsi `csvread`
- **Plotting Tools**: untuk visualisasi hasil
- **Optimization Toolbox**: untuk perbandingan dengan `fminbnd`

## 🔬 Aplikasi Praktis

- **Material Selection**: Pemilihan material untuk aplikasi struktur
- **Safety Factor**: Penentuan batas aman operasi
- **Quality Control**: Verifikasi sifat material produksi
- **Design Optimization**: Optimisasi komponen berbahan aluminium

## 📖 Teori Golden Section Search

### Rasio Emas (Golden Ratio)
$$\phi = \frac{1 + \sqrt{5}}{2} \approx 1.618$$

### Reduction Factor
Setiap iterasi mengurangi interval pencarian dengan faktor:
$$r = \frac{1}{\phi} \approx 0.618$$

### Konvergensi
Setelah n iterasi, panjang interval menjadi:
$$L_n = L_0 \times r^n$$

### Error Bound
Error maksimum setelah n iterasi:
$$\epsilon_n \leq \frac{L_0 \times r^n}{2}$$

## 📚 Referensi

1. Shields, M., et al. (2019). *Stress-strain data for aluminum 6061-T651 from uniaxial tension tests*. Mendeley Data. DOI: [10.17632/rd6jm9tyb6.2](https://doi.org/10.17632/rd6jm9tyb6.2)

2. Aakash, B. S., et al. (2019). *Variability in the thermo-mechanical behavior of aluminum 6061-T651*

3. Press, W. H., et al. (2007). *Numerical Recipes: The Art of Scientific Computing*. 3rd Edition.

## 🏆 Kontribusi Akademik

Proyek ini dikembangkan sebagai tugas akhir mata kuliah **Computational Science** untuk mendemonstrasikan:
- Implementasi algoritma optimisasi klasik
- Analisis data eksperimen material
- Validasi hasil dengan metode standar
- Aplikasi praktis dalam material science

---

*Dikembangkan untuk pembelajaran algoritma optimisasi dan analisis material engineering*