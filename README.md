# 📘 Kuis 2 Sistem Berbasis Pengetahuan  
**Semester Genap 2025/2026**

## 📌 Deskripsi Proyek  
Proyek ini merupakan tugas **Kuis 2** pada mata kuliah **Sistem Berbasis Pengetahuan**.  

Pada proyek ini, kami melakukan analisis dan perbandingan metode pengambilan keputusan multikriteria untuk sistem rekomendasi wisata di Bali menggunakan metode:

- **Simple Additive Weighting (SAW)**
- **Evaluation Based on Distance from Average Solution (EDAS)**

Pendekatan yang digunakan adalah **Project-Based Learning (PBL)**.

---

## 👥 Anggota Kelompok  
- DANICA NASYWA PUTRINIAR – 2341760122  
- DINI ELMININGTYAS RAHAYU WILUJENG – 2341760180  
- IMEL THERESIA BR SEMBIRING – 2341760046  
- MOHAMMAD SYIFA'UL FAJ ISMUNIR – 2341760054  
- MUHAMMAD ULIL FAHMI MA'RIFATULLOH – 2341760194  

---

## 🎯 Tujuan  
- Mengolah dataset wisata menjadi data siap pakai  
- Mengimplementasikan metode SAW dan EDAS  
- Menghasilkan sistem rekomendasi wisata di Bali  
- Membandingkan hasil ranking dari kedua metode  
- Menganalisis karakteristik dan performa metode  

---

## 📂 Dataset  

- **Nama File**: `dataset_tempat_wisata_bali.xlsx`  
- **Jumlah Data**: 761  
- **Jumlah Fitur**: 8  

### Deskripsi Atribut:
- `nama` → Nama tempat wisata  
- `kategori` → Jenis wisata  
- `kabupaten_kota` → Lokasi wilayah  
- `rating` → Nilai rating wisata  
- `harga_wni` → Harga tiket wisatawan lokal  
- `harga_wna` → Harga tiket wisatawan asing  
- `fasilitas` → Jumlah fasilitas wisata  
- `link` → Referensi tempat wisata  

---

## ⚙️ Tahapan Pengerjaan  

### Data Preprocessing  
- Menghapus data kosong atau tidak valid  
- Transformasi data menjadi format numerik  
- Menghitung rata-rata rentang harga tiket  
- Mengubah fasilitas menjadi nilai numerik  
- Menentukan tipe kriteria benefit dan cost  
- Normalisasi data untuk proses perhitungan metode  

---

## 🧠 Metode yang Digunakan  

### Simple Additive Weighting (SAW)  
Metode SAW bekerja dengan melakukan normalisasi pada setiap kriteria, kemudian menjumlahkan nilai yang telah dikalikan dengan bobot masing-masing kriteria.

#### Kelebihan:
- Mudah diimplementasikan  
- Perhitungan sederhana  
- Cepat dalam menghasilkan ranking  

---

### Evaluation Based on Distance from Average Solution (EDAS)  
Metode EDAS bekerja dengan menghitung jarak positif dan negatif suatu alternatif terhadap nilai rata-rata solusi.

#### Kelebihan:
- Lebih stabil terhadap data ekstrem  
- Mempertimbangkan rata-rata seluruh alternatif  
- Hasil ranking lebih adaptif  

---

## 📊 Kriteria dan Bobot  

| Kriteria | Jenis | Bobot |
|---|---|---|
| Rating | Benefit | 0.35 |
| Harga WNI | Cost | 0.25 |
| Harga WNA | Cost | 0.20 |
| Fasilitas | Benefit | 0.20 |

---

## 📈 Analisis Hasil  

### Hasil Metode SAW
- Menghasilkan ranking berdasarkan penjumlahan nilai terbobot  
- Cocok untuk pengambilan keputusan sederhana  
- Sensitif terhadap nilai ekstrem  

### Hasil Metode EDAS
- Menghasilkan ranking berdasarkan jarak terhadap rata-rata solusi  
- Lebih stabil terhadap distribusi data  
- Memiliki pendekatan evaluasi yang lebih fleksibel  

---

## 🔍 Perbandingan Metode  

| Aspek | SAW | EDAS |
|---|---|---|
| Dasar Perhitungan | Normalisasi nilai | Jarak terhadap rata-rata |
| Kompleksitas | Sederhana | Lebih kompleks |
| Sensitivitas | Tinggi terhadap nilai ekstrem | Lebih stabil |
| Konsep | Penjumlahan terbobot | Positive & Negative Distance |

---

## ✅ Kesimpulan  

Metode SAW dan EDAS berhasil diterapkan pada sistem rekomendasi wisata di Bali.  

- **SAW** lebih sederhana dan mudah dipahami  
- **EDAS** lebih stabil terhadap variasi data dan nilai ekstrem  

Secara keseluruhan, kedua metode mampu menghasilkan rekomendasi wisata terbaik berdasarkan kriteria yang telah ditentukan.

---

## ▶️ Catatan  
Implementasi sistem tersedia dalam file Jupyter Notebook/Google Colab (`.ipynb`) pada repository ini.
