# TOPSIS - Pemilihan Laptop Terbaik

![TOPSIS](https://img.shields.io/badge/Method-TOPSIS-blue)
![Python](https://img.shields.io/badge/Python-3.8+-green)
![Status](https://img.shields.io/badge/Status-Complete-success)

## 📋 Deskripsi

Project ini mengimplementasikan metode **TOPSIS (Technique for Order Preference by Similarity to Ideal Solution)** untuk membantu dalam pengambilan keputusan pemilihan laptop terbaik. TOPSIS adalah salah satu metode **MADM (Multiple Attribute Decision Making)** yang menggunakan konsep jarak geometris untuk menentukan alternatif terbaik.

### 🎯 Prinsip Dasar TOPSIS

- **Alternatif terbaik** adalah yang paling **dekat** dengan **solusi ideal positif (A⁺)**
- Dan paling **jauh** dari **solusi ideal negatif (A⁻)**

## 📊 Studi Kasus

### Kandidat Laptop

Analisis dilakukan terhadap 5 laptop dengan karakteristik berbeda:

1. **Laptop A (Gaming)** - Fokus pada performa tinggi
2. **Laptop B (Ultrabook)** - Portable dengan battery life panjang
3. **Laptop C (Budget)** - Pilihan ekonomis
4. **Laptop D (Workstation)** - Spesifikasi maksimal untuk profesional
5. **Laptop E (Balanced)** - Keseimbangan semua aspek

### Kriteria Penilaian

| Kriteria | Tipe | Bobot | Keterangan |
|----------|------|-------|------------|
| **Harga** | Cost (↓) | 25% | Dalam jutaan rupiah (minimize) |
| **Processor** | Benefit (↑) | 25% | Skor performa 1-100 (maximize) |
| **RAM** | Benefit (↑) | 15% | Dalam GB (maximize) |
| **Storage** | Benefit (↑) | 15% | Dalam GB (maximize) |
| **Battery Life** | Benefit (↑) | 10% | Dalam jam (maximize) |
| **Weight** | Cost (↓) | 10% | Dalam kg (minimize) |

**Total Bobot:** 100%

## 🔬 Metodologi

### Langkah-langkah TOPSIS

1. **Membuat Decision Matrix**
   - Menyusun matriks alternatif × kriteria

2. **Normalisasi Matrix**
   - Menggunakan Vector Normalization
   - Formula: $r_{ij} = \frac{x_{ij}}{\sqrt{\sum_{i=1}^{m} x_{ij}^2}}$

3. **Weighted Normalized Matrix**
   - Mengalikan nilai ternormalisasi dengan bobot
   - Formula: $v_{ij} = w_j \times r_{ij}$

4. **Menentukan Solusi Ideal**
   - **A⁺ (Positif)**: Max untuk benefit, Min untuk cost
   - **A⁻ (Negatif)**: Min untuk benefit, Max untuk cost

5. **Menghitung Jarak Euclidean**
   - $D_i^+ = \sqrt{\sum_{j=1}^{n} (v_{ij} - v_j^+)^2}$
   - $D_i^- = \sqrt{\sum_{j=1}^{n} (v_{ij} - v_j^-)^2}$

6. **Menghitung Closeness Coefficient**
   - Formula: $C_i = \frac{D_i^-}{D_i^+ + D_i^-}$
   - Nilai: 0 ≤ C ≤ 1

7. **Ranking Alternatif**
   - Urutkan berdasarkan C (tertinggi = terbaik)

## 🏆 Hasil Analisis

### Ranking Final

| Rank | Laptop | Closeness Score | Persentase |
|------|--------|----------------|------------|
| 🥇 1 | **Laptop E (Balanced)** | 0.543124 | 54.31% |
| 🥈 2 | Laptop B (Ultrabook) | 0.532487 | 53.25% |
| 🥉 3 | Laptop C (Budget) | 0.490625 | 49.06% |
| 4 | Laptop A (Gaming) | 0.444721 | 44.47% |
| 5 | Laptop D (Workstation) | 0.340752 | 34.08% |

### 🎯 Rekomendasi

**Laptop E (Balanced)** adalah pilihan terbaik dengan skor preferensi **54.31%**

**Keunggulan:**
- Harga moderate (12 juta)
- Processor solid (skor 80)
- RAM cukup (16 GB)
- Storage memadai (512 GB)
- Battery life baik (8 jam)
- Weight ringan (1.6 kg)

Laptop ini menawarkan **keseimbangan terbaik** dari semua kriteria yang dinilai!

## 📁 Struktur Project

```
TOPSIS-Technique-for-Order-Preference-by-Similarity-to-Ideal-Solution/
│
├── TOPSIS_Laptop_Selection.ipynb    # Notebook analisis lengkap dengan visualisasi
├── generate_topsis_report.py        # Script generator laporan Word
├── TOPSIS_Report.docx               # Laporan hasil analisis (output)
└── README.md                        # Dokumentasi project
```

## 🚀 Cara Menggunakan

### Prerequisites

```bash
# Install dependencies
pip install numpy pandas matplotlib seaborn python-docx
```

### Menjalankan Analisis

#### 1. Menggunakan Jupyter Notebook

```bash
# Buka notebook
jupyter notebook TOPSIS_Laptop_Selection.ipynb

# Atau menggunakan VS Code dengan Jupyter extension
code TOPSIS_Laptop_Selection.ipynb
```

Jalankan semua cell secara berurutan untuk melihat:
- Perhitungan step-by-step
- Visualisasi interaktif (bar chart, pie chart, heatmap, radar chart)
- Analisis detail

#### 2. Generate Laporan Word

```bash
# Jalankan script generator
python generate_topsis_report.py
```

Output: `TOPSIS_Report.docx` - Laporan lengkap siap print!

## 📊 Visualisasi

Notebook menyediakan 6 jenis visualisasi:

1. **Bar Chart** - Closeness Coefficient setiap laptop
2. **Pie Chart** - Distribusi bobot kriteria
3. **Comparison Chart** - Perbandingan jarak D⁺ vs D⁻
4. **Heatmap** - Decision matrix
5. **Radar Chart** - Perbandingan top 3 laptop
6. **Ranking Chart** - Final ranking horizontal bar

## 🔧 Modifikasi

### Mengubah Bobot Kriteria

Edit di notebook cell atau script:

```python
# Contoh: Prioritas harga dan processor
weights = np.array([0.35, 0.30, 0.15, 0.10, 0.05, 0.05])
#                   Harga Proc  RAM  Storage Batt Weight
```

### Menambah Alternatif

Tambahkan data laptop baru di `decision_matrix`:

```python
decision_matrix = np.array([
    # ... existing data
    [20, 92, 32, 1024, 6, 2.2],  # Laptop F (New)
])

laptop_names.append('Laptop F (New)')
```

### Menambah Kriteria

1. Tambahkan kolom di `decision_matrix`
2. Update `criteria_names`
3. Tambahkan bobot di `weights`
4. Tambahkan tipe di `criteria_types`

## ✅ Kelebihan TOPSIS

- ✅ **Sederhana dan mudah dipahami** - Konsep jarak geometris intuitif
- ✅ **Objektif** - Berbasis perhitungan matematis
- ✅ **Mempertimbangkan best & worst case** - Menggunakan A⁺ dan A⁻
- ✅ **Cocok untuk data kuantitatif** - Bekerja baik dengan angka
- ✅ **Hasil terukur** - Closeness coefficient 0-1
- ✅ **Fleksibel** - Bisa handle banyak kriteria dan alternatif

## ⚠️ Keterbatasan

- ❌ **Sensitif terhadap bobot** - Perubahan bobot dapat mengubah ranking
- ❌ **Tidak ada consistency check** - Berbeda dengan AHP
- ❌ **Compensation effect** - Nilai tinggi di satu kriteria bisa menutupi nilai rendah
- ❌ **Memerlukan data kuantitatif** - Sulit untuk kriteria kualitatif

## 📚 Referensi

1. Hwang, C.L. and Yoon, K. (1981), "Multiple Attribute Decision Making: Methods and Applications", Springer-Verlag, New York
2. Yoon, K. (1987), "A reconciliation among discrete compromise situations", Journal of the Operational Research Society, Vol. 38, pp. 277-286
3. Tzeng, G.H. and Huang, J.J. (2011), "Multiple Attribute Decision Making: Methods and Applications", CRC Press

## 🔍 Perbandingan dengan Metode Lain

| Aspek | TOPSIS | SAW | AHP | ELECTRE |
|-------|--------|-----|-----|---------|
| Kompleksitas | Sedang | Mudah | Kompleks | Kompleks |
| Consistency Check | ❌ | ❌ | ✅ | ❌ |
| Pairwise Comparison | ❌ | ❌ | ✅ | ✅ |
| Best/Worst Case | ✅ | ❌ | ❌ | ✅ |
| Interpretasi | Mudah | Mudah | Sedang | Sulit |

## 💡 Use Cases Lain

Metode TOPSIS dapat diaplikasikan untuk berbagai kasus:

- 🏢 **Pemilihan vendor/supplier**
- 👨‍💼 **Seleksi karyawan**
- 🏠 **Pemilihan lokasi properti**
- 📱 **Pemilihan smartphone**
- 🚗 **Pemilihan kendaraan**
- 🎓 **Evaluasi mahasiswa**
- 🏭 **Pemilihan teknologi/mesin**
- 💼 **Evaluasi investasi**

## 📝 Lisensi

Project ini dibuat untuk keperluan edukasi dan pembelajaran.

## 👨‍💻 Kontributor

- Dibuat untuk: Bu Arna Session
- Institusi: PENS (Politeknik Elektronika Negeri Surabaya)
- Semester: 3.0
- Mata Kuliah: Evolusioner

## 📧 Kontak

Untuk pertanyaan atau saran, silakan buat issue atau hubungi pembuat project.

---

**⭐ Jika project ini membantu, jangan lupa beri star!**

Last Updated: November 2, 2025
