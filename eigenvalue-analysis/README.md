# 🔢 Analisis Eigenvalue dan Eigenvector

Proyek ini mengimplementasikan kalkulator **Eigenvalue dan Eigenvector** menggunakan MATLAB dan Python untuk menganalisis karakteristik matriks persegi. Implementasi mencakup perhitungan simbolik, visualisasi, dan aplikasi dalam berbagai bidang matematika dan teknik.

## 🎯 Tujuan Proyek

Mengembangkan tools analisis aljabar linear untuk:
- Menghitung eigenvalue dan eigenvector dari matriks persegi
- Memahami transformasi linear dan karakteristik matriks
- Memvisualisasikan hasil analisis dalam bentuk grafik
- Menerapkan konsep eigenvalue dalam masalah rekayasa

## 📊 Konsep Matematika

### Eigenvalue (λ) dan Eigenvector (v)
Untuk matriks A, eigenvalue λ dan eigenvector v memenuhi persamaan:

$$Av = \lambda v$$

### Persamaan Karakteristik
$$\det(A - \lambda I) = 0$$

Dimana I adalah matriks identitas dengan dimensi yang sama.

## 🔧 Implementasi

### 1. MATLAB Version (`calculatorEigen.m`)
- **Interface**: Command-line interactive
- **Input**: Matriks dalam format bracket notation
- **Processing**: Symbolic computation menggunakan Symbolic Math Toolbox
- **Output**: Eigenvalues dan eigenvectors dengan format yang rapi

### 2. Python Version (`eigenvector.ipynb`)
- **Library**: NumPy, SciPy, Matplotlib
- **Interface**: Jupyter Notebook dengan visualisasi
- **Features**: Plotting eigenvectors, analisis grafis
- **Advantage**: Visualisasi yang lebih komprehensif

## ⚙️ Fitur Utama

1. **Validasi Input**: Memastikan matriks berbentuk persegi (N×N)
2. **Perhitungan Simbolik**: Menggunakan exact arithmetic
3. **Multiple Eigenvalues**: Menangani eigenvalue kompleks dan real
4. **User-Friendly Interface**: Instruksi yang jelas untuk input
5. **Visualisasi**: Plot eigenvector direction (Python version)

## 💻 Cara Penggunaan

### MATLAB Version
```matlab
% Jalankan script
calculatorEigen

% Input contoh untuk matriks 2x2:
[3 0; 8 -1]

% Input contoh untuk matriks 3x3:
[0 0 -2; 1 2 1; 1 0 3]
```

### Python Version
1. Buka `eigenvector.ipynb` dalam Jupyter
2. Jalankan semua cell secara berurutan
3. Modifikasi matriks sesuai kebutuhan
4. Lihat visualisasi hasil

## 📋 Format Input

**Aturan Input Matriks:**
- Gunakan kurung siku `[ ]`
- Pisahkan elemen dengan spasi
- Pisahkan baris dengan titik koma `;`
- Matriks harus persegi (N×N)

**Contoh Valid:**
```
2x2: [4 2; 1 3]
3x3: [1 2 3; 0 1 4; 5 6 0]
4x4: [2 1 0 0; 1 2 1 0; 0 1 2 1; 0 0 1 2]
```

## 📂 File dalam Proyek

- `calculatorEigen.m`: Implementasi MATLAB dengan interface CLI
- `eigenvector.ipynb`: Notebook Python dengan visualisasi
- `README.md`: Dokumentasi proyek (file ini)

## 🛠️ Requirements

### MATLAB
- **MATLAB R2016b+**
- **Symbolic Math Toolbox**
- **Command Window** untuk interaksi

### Python
- **Python 3.x**
- **NumPy**: Komputasi matriks dan array
- **SciPy**: Algoritma linear algebra
- **Matplotlib**: Visualisasi dan plotting
- **Jupyter**: Environment untuk notebook

## 🔬 Aplikasi Praktis

- **Sistem Dinamis**: Analisis stabilitas dan mode normal
- **Mekanika Kuantum**: Fungsi gelombang dan energi eigen  
- **Data Science**: Principal Component Analysis (PCA)
- **Structural Engineering**: Mode getar dan frekuensi natural
- **Graphics**: Transformasi 3D dan rotasi
- **Control Systems**: Analisis kestabilan sistem

## 📈 Contoh Hasil Analisis

### Matriks 2×2
```
A = [4 2; 1 3]

Eigenvalues:
λ₁ = 5
λ₂ = 2

Eigenvectors:
v₁ = [2; 1]  (untuk λ₁ = 5)
v₂ = [1; -1] (untuk λ₂ = 2)
```

### Interpretasi Fisik
- **λ₁ = 5**: Arah eigenvector v₁ diperbesar 5 kali
- **λ₂ = 2**: Arah eigenvector v₂ diperbesar 2 kali

## 🧮 Algoritma Implementasi

### MATLAB Approach
1. **Input Validation**: Periksa dimensi matriks
2. **Symbolic Conversion**: Konversi ke symbolic matrix
3. **Eigenvalue Calculation**: Menggunakan `eig()` function
4. **Display Results**: Format output yang rapi

### Python Approach  
1. **Matrix Definition**: Definisi matriks NumPy
2. **Eigenanalysis**: `numpy.linalg.eig()` atau `scipy.linalg.eig()`
3. **Visualization**: Plot eigenvectors menggunakan Matplotlib
4. **Interactive Analysis**: Jupyter notebook environment

## 📖 Teori Pendukung

### Diagonalisasi Matriks
Jika matriks A memiliki n eigenvalue yang berbeda:
$$A = PDP^{-1}$$

Dimana:
- P: matriks eigenvector
- D: matriks diagonal eigenvalue

### Trace dan Determinan
$$\text{trace}(A) = \sum_{i=1}^{n} \lambda_i$$
$$\det(A) = \prod_{i=1}^{n} \lambda_i$$

---

*Dikembangkan untuk pembelajaran aljabar linear dan aplikasi komputasi ilmiah*
