# 🌊 Shoreline Dynamics Tracking: Multi-Decadal Coastline Extraction, Abrasion, and Accretion Mapping in Demak (1990–2020)

Ekosistem skrip **Google Earth Engine (GEE)** interaktif untuk melacak perubahan garis pantai serta menghitung luasan abrasi dan akresi secara kuantitatif di kawasan pesisir Kabupaten Demak, Jawa Tengah. Proyek ini mengintegrasikan konsistensi data lintas generasi satelit dari **Landsat 4, 5, 7 (TM/ETM+)** hingga **Landsat 8 & 9 (OLI/TIRS)** dengan rentang pemantauan temporal setiap 5 tahun sejak 1990 hingga 2020.

---

## 📌 1. Alur Arsitektur Sistem

Pipeline skrip ini bekerja secara otomatis mengekstrak batas air dan daratan lewat skema komposit median bergerak berdurasi 4 tahun ($\pm 2$ tahun dari tahun target) untuk menghasilkan citra sintetik bebas awan sebelum melakukan aljabar logika pelacakan perubahan.

```metasql
🧭 PIPELINE DETEKSI DINAMIKA GARIS PANTAI DEMAK
├── 🛰️ Multi-Generation Landsat Harmonization
│   ├── Era < 2014 : Penggabungan Landsat 4, 5, dan 7 TM/ETM+ (Kanal Spektral Tersinkronisasi)
│   └── Era >= 2014: Penggabungan Landsat 8 dan 9 OLI/TIRS (Kanal Spektral Tersinkronisasi)
├── ☁️ Radiometric Scaling & Cloud Optimization
│   └── Masking piksel awan, bayangan awan, serta sirus via bitwise and internal dari band `QA_PIXEL`
├── 📐 Automated Coastline Extraction
│   ├── Kalkulasi Indeks NDWI berbasis kanal Hijau (*Green*) dan Inframerah Dekat (*NIR*)
│   ├── Segmentasi Thresholding Air-Darat ($\text{NDWI} < 0.1 \rightarrow \text{Daratan}$)
│   └── Operasi Morfologi Spasial (`focal_max`): Penapisan piksel perbatasan air-darat (Garis Pantai)
└── 📊 Temporal Change Engine (Iterasi Lintas Tahun)
    ├── Perhitungan Akresi: Transisi Piksel ($\text{Air}_{T1} \rightarrow \text{Daratan}_{T2}$)
    ├── Perhitungan Abrasi: Transisi Piksel ($\text{Daratan}_{T1} \rightarrow \text{Air}_{T2}$)
    └── Vektorisasi Poligon: Penghitungan total keliling panjang pantai (Meter) via `reduceToVectors`
```

---

## 🛠️ 2. Tautan Akses Skrip GEE

Skrip ini telah dilengkapi dengan panel legenda interaktif berbasis visualisasi GUI untuk mempermudah identifikasi pergeseran garis pantai langsung di peta:

* 🔗 **Akses GEE Code Editor:** [Buka Skrip Garis Pantai Demak](https://code.earthengine.google.com/bbdfcdcc2210bcc398115d422a17f14d)

---

## 📐 3. Formulasi Spektral & Logika Perubahan

Ekstraksi objek pembatas air-daratan di wilayah pesisir Demak yang rentan mengalami penurunan muka tanah (*land subsidence*) menggunakan landasan matematis berikut:

### A. Normalized Difference Water Index (NDWI)
Mengisolasi spektrum air laut dengan memanfaatkan reflektansi tinggi kanal hijau dan absorpsi kuat pada kanal NIR:
$$NDWI = \frac{\text{Green} - \text{NIR}}{\text{Green} + \text{NIR}}$$

### B. Aljabar Masking Perubahan Spasial Pesisir
Perhitungan komparasi matriks piksel antar-periode waktu menggunakan kondisi berpasangan (*conditional state*):

* **Matriks Akresi (Sedimentasi Baru):**
$$\text{Accretion} = \text{LandMask}_{T2} \cap \neg(\text{LandMask}_{T1})$$

* **Matriks Abrasi (Erosi Pantai):**
$$\text{Abrasion} = \text{LandMask}_{T1} \cap \neg(\text{LandMask}_{T2})$$

---

## 📊 4. Skema Visualisasi & Legenda Dinamis

Skrip ini menyajikan representasi visual komparatif yang kaya menggunakan dua pendekatan utama:
1. **Analisis Spasial Lokalan:** Menyediakan layer individual abrasi (warna **Merah**) dan akresi (warna **Hijau**) untuk setiap rentang periode 5 tahunan.
2. **Komposit Garis Pantai Maksimum (`coastalChange`):** Menggabungkan seluruh garis pantai historis ke dalam satu peta komposit dengan kode warna gradien kronologis dari ungu hingga merah.

| Tahun Analisis | Kode Palet Warna | Representasi Visual |
| :---: | :---: | :---: |
| **1990** | `#800080` | Ungu Tua |
| **1995** | `#0000FF` | Biru |
| **2000** | `#00FFFF` | Sian / Biru Muda |
| **2005** | `#228B22` | Hijau Hutan |
| **2010** | `#FFD700` | Emas / Kuning |
| **2015** | `#FF8C00` | Jingga |
| **2020** | `#FF0000` | Merah |

---

## 🚀 5. Panduan Operasional Run Skrip

1. **Definisikan Aset ROI:** Sebelum menjalankan skrip, pastikan Anda telah mengimpor berkas vektor batas administrasi atau membuat poligon cakupan area pantai Demak dan menamainya dengan variabel `roi`.
2. **Eksekusi:** Klik tombol **Run** pada bagian atas GEE Code Editor.
3. **Analisis Konsol Interaktif:** Periksa tab **Console** di panel kanan. Skrip secara otomatis mencetak:
   * Panjang garis pantai riil dalam satuan meter per tahun target.
   * Total luas wilayah yang mengalami dampak bencana abrasi dan penambahan lahan akresi dalam satuan **Meter Persegi ($\text{m}^2$)** di setiap periode perubahan.
4. **Eksplorasi Legenda:** Gunakan legenda warna interaktif di pojok kiri bawah peta GEE untuk menavigasi garis pantai dari tahun tertua hingga tahun terbaru secara visual.

---

## 👥 6. Kolaborasi & Sitasi Peneliti

Data deret waktu (*time-series*) hasil ekstraksi repositori ini sangat krusial digunakan sebagai data pendukung dalam penanggulangan bencana pesisir, perencanaan infrastruktur pelindung pantai (*building with nature*), serta kajian dampak perubahan iklim global.
Berteman di Linkedin https://www.linkedin.com/in/rosyid-paundra/
