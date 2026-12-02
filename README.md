# ☕ Sistem Pakar Audit Kualitas & Diagnosis Cacat Pascapanen Biji Kopi Specialty (Standar CQI Q-Grader)

Sistem pakar berbasis **Hybrid *Forward Chaining* + *Certainty Factor (CF)*** yang dirancang untuk mengaudit mutu fisik dan sensori (*cupping*) biji kopi Arabika berdasarkan protokol **Coffee Quality Institute (CQI)** dan **Specialty Coffee Association (SCA)**. Sistem ini menganalisis parameter laboratorium serta hasil uji cita rasa untuk mendiagnosis akar permasalahan pada proses pascapanen sekaligus memberikan rekomendasi Standar Operasional Prosedur (SOP) perbaikannya.

---

## 📋 Daftar Isi
1. [Arsitektur & Algoritma](#1-arsitektur--algoritma)
2. [Sumber Dataset Nyata](#2-sumber-dataset-nyata)
3. [Dependensi & Kebutuhan Sistem](#3-dependensi--kebutuhan-sistem)
4. [Struktur Basis Pengetahuan (*Knowledge Base*)](#4-struktur-basis-pengetahuan-knowledge-base)
5. [Contoh Input & Output Simulasi](#5-contoh-input--output-simulasi)
6. [Instruksi Menjalankan Program](#6-instruksi-menjalankan-program)

---

## 1. Arsitektur & Algoritma

Sistem ini menggabungkan dua pendekatan kecerdasan buatan klasik untuk menangani aturan deterministik maupun ketidakpastian penilaian manusia (*cupper*):

* ***Forward Chaining* (Runut Maju):** Melakukan penelusuran berbasis data (*data-driven*) dari fakta parameter fisik dan skor *cupping* menjadi kode gejala aktif (`G01`–`G12`), lalu mencocokkannya dengan aturan produksi (*IF-THEN rules*) untuk menarik kesimpulan diagnosis (`P01`–`P05`).
* ***Certainty Factor* (CF):** Menghitung tingkat keyakinan diagnosis ketika beberapa gejala cacat muncul secara bersamaan:
  * **Bobot Pakar:**
    $$CF_{pakar} = MB(H, E) - MD(H, E)$$
  * **Bobot Gejala Terpicu:**
    $$CF_{gejala} = CF_{user} \times CF_{pakar}$$
  * **Kombinasi Multi-Gejala:**
    $$CF_{combine}(CF_1, CF_2) = CF_1 + CF_2 \times (1 - CF_1)$$

---

## 2. Sumber Dataset Nyata

Proyek ini menggunakan dataset asli (bukan *dummy*) dari **CQI Arabica Coffee Quality Database** yang berisi **1.311 sampel lot kopi terverifikasi** dari berbagai negara produsen dunia dengan 44 variabel uji fisik dan sensori Q-Grader.

* **Direct Raw CSV (diakses otomatis oleh notebook):**
  `https://raw.githubusercontent.com/jldbc/coffee-quality-database/master/data/arabica_data_cleaned.csv`
* **Repositori Sumber GitHub:**
  `https://github.com/jldbc/coffee-quality-database`

---

## 3. Dependensi & Kebutuhan Sistem

Pastikan lingkungan Python Anda (versi **Python 3.8+**) telah terpasang pustaka berikut:

| Pustaka | Versi Disarankan | Fungsi dalam Sistem |
| :--- | :--- | :--- |
| `pandas` | `>= 1.5.0` | Akuisisi dataset CSV dari GitHub, pembersihan data, dan audit massal |
| `numpy` | `>= 1.23.0` | Operasi numerik & perhitungan probabilitas/CF |
| `matplotlib` | `>= 3.6.0` | Visualisasi grafik batang distribusi hasil diagnosis 1.311 lot kopi |
| `jupyter` / `notebook` | `>= 6.5.0` | Menjalankan file interaktif `.ipynb` secara lokal (opsional jika memakai Google Colab) |

Instalasi cepat melalui terminal/CMD:
```bash
pip install pandas numpy matplotlib notebook
```

---

## 4. Struktur Basis Pengetahuan (*Knowledge Base*)

### A. Daftar Indikator Gejala (`G01` – `G12`)
Sistem mengonversi nilai laboratorium dan lembar *cupping* menjadi fakta gejala berikut:

| Kode | Kategori | Indikator Gejala & Ambang Batas | Kolom Rujukan Dataset |
| :--- | :--- | :--- | :--- |
| **G01** | Fisik Biji | Kadar air biji terlalu tinggi (`Moisture > 12.5%`) | `Moisture` |
| **G02** | Fisik Biji | Kadar air biji terlalu rendah / *over-dried* (`Moisture < 9.5%`) | `Moisture` |
| **G03** | Fisik Biji | Terdapat cacat primer / *full black-sour* (`Category One Defects >= 1`) | `Category.One.Defects` |
| **G04** | Fisik Biji | Terdapat cacat sekunder tinggi (`Category Two Defects > 5`) | `Category.Two.Defects` |
| **G05** | Fisik Biji | Ditemukan biji mentah pucat saat sangrai (`Quakers >= 1`) | `Quakers` |
| **G06** | Fisik Biji | Warna biji memudar / kekuningan / kecokelatan (*Past-Crop Color*) | `Color` |
| **G07** | Sensori | Skor *Clean Cup* di bawah standar sempurna (`< 10.0`) | `Clean.Cup` |
| **G08** | Sensori | Skor *Uniformity* antar cangkir tidak konsisten (`< 10.0`) | `Uniformity` |
| **G09** | Sensori | Skor *Sweetness* rendah (`< 10.0`) | `Sweetness` |
| **G10** | Sensori | Rata-rata skor *Aroma* & *Flavor* lemah (`< 7.25`) | `Aroma`, `Flavor` |
| **G11** | Sensori | Rata-rata skor *Aftertaste* & *Balance* kurang harmonis (`< 7.25`) | `Aftertaste`, `Balance` |
| **G12** | Pascapanen | Metode proses *Natural / Pulped Natural* (risiko fermentasi) | `Processing.Method` |

### B. Daftar Kelas Diagnosis & Aturan Produksi (`P01` – `P05`)

| Kode | Nama Diagnosis | Gejala Pemicu Utama | Dampak Mutu |
| :--- | :--- | :--- | :--- |
| **P01** | Kegagalan Pengeringan & Penyimpanan Lembap (*Over-Moisture & Mold Risk*) | `G01`, `G03`, `G07`, `G12` | Risiko jamur *Ochratoxin* & bau apek (*Off-Grade*) |
| **P02** | Panen Buah Mentah & Sortasi *Cherry* Buruk (*Unripe & Quaker Defect*) | `G05`, `G09`, `G04`, `G11` | Penurunan grade ke *Commercial/Exchange* (`Skor < 80`) |
| **P03** | Penuaan Biji & Oksidasi Gudang (*Past-Crop / Woody-Baggy Taint*) | `G02`, `G06`, `G10`, `G11` | Hilangnya kompleksitas aroma & muncul rasa kayu/kertas |
| **P04** | Kontaminasi Fermentasi & Inkonsistensi Lot (*Stinker / Uneven Lot*) | `G03`, `G07`, `G08`, `G04` | Diskualifikasi *Specialty Grade* (`SCA < 80.0`) |
| **P05** | Lolos Standar *Specialty Grade* Ekspor (*Prime Specialty Lot*) | Bebas cacat primer & sensori sempurna | Memenuhi kualifikasi ekspor *Specialty Grade* (`Skor >= 80.0`) |

---

## 5. Contoh Input & Output Simulasi

### Contoh Input Fakta (Mode Konsultasi / Ekstraksi Baris Data)
Misalkan sebuah lot kopi hasil uji memiliki parameter berikut:
* `Moisture`: `13.2%` $\rightarrow$ memicu **`G01`** ($CF_{user} = 0.74$)
* `Category.One.Defects`: `2` $\rightarrow$ memicu **`G03`** ($CF_{user} = 0.85$)
* `Clean.Cup`: `8.0` $\rightarrow$ memicu **`G07`** ($CF_{user} = 0.95$)
* `Processing.Method`: `Natural / Dry` $\rightarrow$ memicu **`G12`** ($CF_{user} = 0.70$)

```python
contoh_fakta = {
    "G01": 0.74,
    "G03": 0.85,
    "G07": 0.95,
    "G12": 0.70
}
hasil = mesin_inferensi_cf(contoh_fakta)
```

### Contoh Output Diagnosis Sistem Pakar
```text
==============================================================================
🎯 DIAGNOSIS UTAMA: [P01] Kegagalan Pengeringan & Penyimpanan Lembap (Over-Moisture & Mold Risk)
📊 Tingkat Keyakinan (Certainty Factor): 96.48% (CF = 0.9648)
🔎 Aturan Terpicu: G01 (CF=0.63), G03 (CF=0.64), G07 (CF=0.71), G12 (CF=0.39)
🛠️ Rekomendasi SOP Pascapanen:
   - Lakukan pengeringan ulang (re-drying) suhu maks 40°C hingga kadar air 10.5%–11.5%.
   - Simpan dalam kemasan hermetik (GrainPro/Ecotact) pada kelembapan gudang < 60%.
   - Karantina lot yang menunjukkan gejala bau apek atau jamur.
```

---

## 6. Instruksi Menjalankan Program

### Opsi A: Menggunakan Google Colab (Direkomendasikan — Tanpa Instalasi Lokal)
1. Buka [Google Colab](https://colab.research.google.com).
2. Pilih menu **File $\rightarrow$ Upload notebook**, lalu unggah file `Sistem_Pakar_Kualitas_Kopi_CQI.ipynb`.
3. Pastikan perangkat terhubung ke internet (dibutuhkan pada Sel 1 untuk mengunduh dataset asli CQI dari GitHub).
4. Klik menu **Runtime $\rightarrow$ Run all** (`Ctrl + F9`) untuk menjalankan seluruh tahapan mulai dari pemuatan data, pengujian studi kasus, hingga visualisasi grafik audit 1.311 sampel.
5. *(Opsional)* Untuk mencoba mode tanya-jawab manual, buka **Sel 6**, hapus tanda `#` pada baris `# konsultasi_interaktif()`, lalu jalankan sel tersebut (`Shift + Enter`).

### Opsi B: Menggunakan Jupyter Notebook di Komputer Lokal
1. Ekstrak file `Sistem_Pakar_Kualitas_Kopi_CQI.zip` ke dalam folder kerja Anda.
2. Buka Terminal / Command Prompt di folder tersebut dan jalankan:
   ```bash
   jupyter notebook Sistem_Pakar_Kualitas_Kopi_CQI.ipynb
   ```
3. Browser akan terbuka otomatis; jalankan setiap sel secara berurutan dari atas ke bawah menggunakan tombol **Run** atau pintasan **`Shift + Enter`**.
