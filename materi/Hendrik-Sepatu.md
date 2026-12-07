# Messy Shoe CV (ShoeSense) — Dokumentasi Lengkap Proyek

Dokumentasi komprehensif *end-to-end* untuk proyek **Messy Shoe CV (ShoeSense)**: sistem *Computer Vision* untuk mengklasifikasikan kondisi susunan rak sepatu menjadi dua kelas (**`berantakan`** vs **`tidak_berantakan` / rapi**), mulai dari perumusan masalah, eksplorasi dataset, eksperimen ekstraksi fitur manual hingga *deep learning* YOLOv8, adaptasi kamera **ESP32-CAM (Model 2.1)**, serta *deployment* menggunakan **FastAPI**, firmware **ESP32-CAM universal**, dan **Docker**.

---

## Ringkasan Evolusi Sistem

| Fase / Versi | Pendekatan Fitur & Model | Dataset & Skenario Uji | Capaian Utama |
| :--- | :--- | :--- | :--- |
| **Model 1.0** *(PRD Base)* | 14 Fitur Manual (9 Statistik RGB + 5 GLCM) + **K-NN (`k=11`, Manhattan)** | 194 citra HP (`158` train / `36` holdout) | CV `72,79%`, Holdout **`75,00%`** |
| **Model Interim** *(`model.yolo`)* | 33 Fitur Hybrid (RGB + GLCM + HOG + LBP) + **SVM (RBF)** | 194 citra HP (`155` train / `39` holdout) | CV `81,94%`, Holdout **`71,79%`** *(overfitting)* |
| **Model 2.0** *(Deep Learning Shift)* | **256 YOLOv8 Deep Embeddings + LogReg** & **Pure YOLOv8n-cls v1** | 194 citra HP (`158` train / `36` holdout) | Holdout Asli **`100,00%`**, tetapi turun ke **`58,33%–61,11%`** pada foto ESP32 blur+pucat |
| **Model 2.1** *(ESP32-Ready, Terbaru)* | **Pure YOLOv8n-cls v2 (Default)** & **256 Embeddings + SVM RBF (`C=2.0`)** | 740 citra simulasi (`632` train multi-skenario / `3×36` holdout) | **`100,00%`** pada citra asli, *low-res*, maupun simulasi ESP32 blur+pucat *(CV ML: `92,90%`)* |

---

# 1. Business Understanding

## 1.1 Latar Belakang & Konteks Permasalahan

Kerapian area penyimpanan alas kaki di ruang publik maupun bersama — seperti laboratorium, musala, asrama, atau ruang kelas — sering sulit dipantau secara konsisten. Sepatu dan sandal yang diletakkan di luar slot rak atau berserakan di lantai mengganggu estetika, menghalangi akses jalan, dan membutuhkan pemeriksaan manual oleh pengelola atau petugas kebersihan.

Beberapa fakta konteks teknis dan operasional yang melatarbelakangi proyek **Messy Shoe CV (ShoeSense)** ini:

- **Pemantauan kondisi susunan bersifat spasial-semantik, bukan sekadar warna**: Citra rak sepatu yang **berantakan** dan **rapi (`tidak_berantakan`)** sering kali diambil di ruangan yang sama dengan warna lantai, dinding, dan sepatu yang identik. Pendekatan ekstraksi fitur klasik berbasis statistik warna (RGB) dan tekstur lokal (GLCM) dari jurnal acuan Hallur & Gavade (2025) kesulitan membedakan apakah sepatu tersusun sejajar di dalam kompartemen rak atau berserakan di lantai.
- **Risiko kebocoran data (*data leakage*) pada dataset pengumpulan kelompok**: Foto dataset dikumpulkan oleh banyak mahasiswa/kontributor dengan mengambil beberapa foto berturut-turut dari rak yang sama (ditandai kode `group_id` pada nama file). Pembagian acak (*random split*) berisiko menaruh foto rak yang sama di data latih dan uji sekaligus.
- **Kesenjangan kualitas antara kamera HP dan kamera mikrokontroler (ESP32-CAM)**: Model berbasis *Deep Learning* (Model 2.0) yang mencapai akurasi sempurna pada foto ponsel tajam ternyata mengalami penurunan akurasi drastis hingga **58,33%** ketika dihadapkan pada gambar beresolusi rendah, buram (*blur*), bernoise, dan berwarna pudar khas sensor kamera **ESP32-CAM (`OV2640`/`OV3660`)**.
- **Kebutuhan penggunaan bersama di kelas (multi-kelompok)**: Praktik implementasi *Computer Vision* berbasis IoT membutuhkan perangkat kamera ESP32-CAM yang cukup di-*flash* **satu kali** dan dapat langsung diakses oleh laptop tiap kelompok secara lokal/offline tanpa konflik alamat IP atau harus mem-*flash* ulang firmware.

## 1.2 Tujuan Proyek

### Tujuan Bisnis (Business Objectives)

1. Menyediakan sistem visi komputer otomatis yang mampu membedakan kondisi susunan rak sepatu **berantakan** dan **rapi (`tidak_berantakan`)** secara cepat dan konsisten.
2. Menghadirkan antarmuka web interaktif (**ShoeSense**) serta integrasi kamera mikrokontroler **ESP32-CAM** dengan indikator peringatan fisik (LED) sebagai purwarupa pemantauan ruang otomatis.
3. Menyediakan perangkat lunak siap pakai yang dikemas dalam **Docker** serta firmware **ESP32-CAM universal** yang mudah digunakan oleh seluruh kelompok di kelas.

### Tujuan Teknis (Technical / Data Science Objectives)

1. Membangun *baseline* ekstraksi fitur citra manual (9 fitur statistik warna RGB dan 5 fitur tekstur GLCM) sesuai rumus jurnal Hallur & Gavade (2025) beserta eksperimen fitur *hybrid* (HOG dan LBP), dan membandingkannya dengan pendekatan representasi *deep learning* **YOLOv8 (`yolov8n-cls`)**.
2. Menjaga integritas evaluasi dengan **Stratified Group Split** (`group_id`) agar tidak terjadi kebocoran data antar-foto dari sesi/rak yang sama.
3. Mengembangkan **Model 2.1** dengan dataset simulasi degradasi kamera ESP32-CAM (632 citra *train* multi-skenario dan $3 \times 36$ citra *holdout*) untuk memulihkan ketahanan model terhadap blur, resolusi rendah, desaturasi, dan *noise* sensor.
4. Mengimplementasikan backend **FastAPI** yang mendukung inferensi multi-model, deteksi ketajaman/blur otomatis (*Laplacian variance*), *auto-discovery* ESP32-CAM (AP `192.168.4.1`, UDP port `4210`, mDNS), dan *containerization* Docker pada port `8087`.

## 1.3 Manfaat

- **Bagi pengelola fasilitas / ruangan**: Memberikan purwarupa sistem deteksi kerapian rak sepatu otomatis berbasis kamera berbiaya rendah (ESP32-CAM) yang dapat menyalakan indikator peringatan saat kondisi terdeteksi berantakan.
- **Bagi pembelajaran praktik kelas & mahasiswa**: Memperlihatkan secara empiris mengapa fitur *handcrafted* (RGB/GLCM/HOG/LBP) kalah oleh *deep latent embeddings* (YOLOv8) pada masalah pemahaman tata letak objek, sekaligus menyediakan firmware ESP32 universal yang aman dipakai bersama tanpa *flash* ulang.
- **Bagi pengembangan sistem CV/IoT lanjutan**: Arsitektur *Pull Mode + Auto-Discovery* antara backend FastAPI dan ESP32-CAM bersifat modular, sehingga mudah diadaptasi untuk kasus klasifikasi visual ruangan lain (mis. deteksi sampah, keterisian meja, atau kerapian parkir).
- **Bagi dokumentasi rekayasa *end-to-end***: Menunjukkan siklus lengkap CRISP-DM dari perumusan masalah berbasis PRD akademik hingga *deployment* produksi dalam kontainer Docker.

## 1.4 Rencana Proyek

Proyek ini dijalankan mengikuti tahapan **CRISP-DM** lintas beberapa iterasi pengembangan:

| Tahap | Kegiatan | Artefak / Output Utama |
| :--- | :--- | :--- |
| 1. Business Understanding | Merumuskan kebutuhan fitur klasik (PRD) hingga kebutuhan adaptasi IoT ESP32-CAM & web app | `PRD_Ekstraksi_Fitur_Citra.md`, Bagian 1 dokumen ini |
| 2. Data Understanding | Mengumpulkan 194 citra (2 kelas seimbang), audit resolusi, deteksi gambar rusak & duplikat MD5, serta EDA fitur | `dataset/`, `model1.0/citra-sepatu.ipynb`, `model.yolo/citra-sepatu.ipynb` |
| 3. Data Preparation & Feature Extraction | Pemisahan anti-*leakage* per `group_id`; ekstraksi RGB+GLCM (`14` fitur), HOG+LBP (`33` fitur), YOLO embeddings (`256` fitur); serta generator simulasi ESP32 (`740` citra) | `fitur_warna.csv`, `fitur_lengkap.csv`, `dataset_splits.csv`, `yolo_features_simulasi.csv` |
| 4. Modeling & Evaluation | Pelatihan dan evaluasi 5-Fold CV & Holdout Test lintas generasi: Model 1.0 (K-NN), Interim (SVM), Model 2.0 (LogReg & Pure YOLO v1), Model 2.1 (SVM RBF & Pure YOLO v2) | `best_model2_ml.pkl`, `best_model21_ml.pkl`, `pure_yolo_v2_best.pt`, `benchmark_summary.csv` |
| 5. Deployment | Membangun Web UI FastAPI (`webapp/`), firmware ESP32-CAM universal (`esp32/`), dan paket Docker (`Dockerfile`, `docker-compose.yml`) | Layanan web port `8087`, firmware ESP32 |

## 1.5 Batasan Proyek (Scope & Limitations)

- **Ukuran dataset asli relatif terbatas**: Dataset awal terdiri dari **194 citra** (97 per kelas) yang berasal dari 58 `group_id` pengumpul. Karena jumlah sampel belum berskala ribuan, stabilitas generalisasi tetap perlu dipantau lewat skor *Cross-Validation* (`94,29%` pada Model 2.0; `92,90%` pada Model 2.1 ML).
- **Adanya duplikat identik lintas ID pengumpul**: Audit MD5 pada `model.yolo` menemukan **9 grup file duplikat (19 file)** yang diunggah dengan kode mahasiswa berbeda; **6 grup di antaranya** beririsan antara split `train` dan `test` meskipun sudah dipisah per `group_id`. Hal ini membuat skor *holdout* `100%` perlu dibaca secara kritis bersama skor *Cross-Validation*.
- **Simulasi ESP32-CAM pada Model 2.1 bersifat sintetis**: Skenario `lowres`, `blur_gray`, dan `esp32_combo` dihasilkan melalui transformasi perangkat lunak (*downscale*, *Gaussian blur*, desaturasi, *noise* Gaussian, kompresi JPEG) untuk meniru karakteristik sensor OV3660, bukan dari ratusan foto fisik langsung yang diambil oleh kamera ESP32-CAM.
- **Klasifikasi tingkat citra (*image-level*), bukan deteksi objek per sepatu**: Model mengklasifikasikan kondisi keseluruhan gambar ke dalam 2 label (`berantakan` atau `tidak_berantakan`), sehingga belum menghitung jumlah sepatu atau memetakan koordinat *bounding box* masing-masing sepatu.
- **Penyimpanan riwayat bersifat sementara (*in-memory*)**: Backend Web App menyimpan log tangkapan ESP32-CAM maksimal **20 entri terakhir** di memori (tanpa basis data permanen), sehingga riwayat terhapus saat server dimulai ulang.

## 1.6 Kriteria Keberhasilan

Proyek dianggap berhasil apabila memenuhi indikator berikut:

1. Seluruh 194 citra dataset valid berhasil diekstraksi tanpa nilai kosong (*missing value*/NaN), baik untuk fitur manual PRD (14 fitur) maupun *deep embeddings* YOLOv8 (256 fitur).
2. Pemisahan data *train* dan *holdout test* menggunakan `StratifiedGroupKFold` / pengelompokan `group_id` sehingga nol grup yang tumpang tindih antara latih dan uji.
3. Model akhir (**Pure YOLO v2** dan **Model 2.1 ML**) mampu mempertahankan akurasi tinggi sekaligus mengatasi keruntuhan akurasi pada skenario degradasi kamera ESP32-CAM (meningkat dari `58,33%–61,11%` menjadi `100,00%` pada set uji `val_esp32`, dengan skor CV ML `92,90%`).
4. Aplikasi web **ShoeSense** berhasil dijalankan (baik lokal maupun lewat Docker di port `8087`), terhubung ke kamera **ESP32-CAM** tanpa perlu *flash* ulang per kelompok, dan mengendalikan LED indikator sesuai hasil klasifikasi.

---

# 2. Data Understanding

## 2.1 Sumber & Struktur Dataset Asli

Dataset mentah proyek tersimpan di direktori `dataset/` dan dikumpulkan secara kolaboratif oleh mahasiswa/kontributor menggunakan kamera ponsel dengan kondisi pencahayaan serta sudut pengambilan gambar yang beragam.

- **Total citra terdaftar**: **194 citra**
- **Distribusi kelas (seimbang sempurna 50:50)**:
  - `berantakan`: **97 citra** (`dataset/berantakan/`) — memperlihatkan sepatu/sandal berserakan di lantai atau menumpuk di luar slot rak.
  - `tidak_berantakan` / `rapi`: **97 citra** (`dataset/rapi/`) — memperlihatkan sepatu tertata rapi pada kompartemen rak atau kondisi rak kosong yang bersih dan tertata.
- **Format berkas**: `.jpg`, `.jpeg`, dan `.png`.
- **Identitas grup (`group_id`)**: Penamaan file memuat awalan identitas pengumpul atau sesi pemotretan (seperti `24-003`, `24-006`, `kosong`, `IMG_20261106`), yang membentuk **58 grup unik**.

## 2.2 Eksplorasi Resolusi, Rasio Aspek, & Kelengkapan

Berdasarkan validasi pada `model1.0/citra-sepatu.ipynb`, seluruh **194 citra** berhasil dimuat tanpa ada gambar korup atau gagal baca (**0 citra dilewati**). Karena berasal dari berbagai kamera ponsel, resolusi aslinya sangat heterogen:

| Kelas | Jumlah | Lebar (`width`) Min – Maks | Rata-rata Lebar | Tinggi (`height`) Min – Maks | Rata-rata Tinggi | Rasio Aspek Min – Maks (Mean) |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| **`berantakan`** | 97 | 590 – 4.608 px | 2.527,82 px | 899 – 4.608 px | 2.252,39 px | 0,45 – 1,78 (1,14) |
| **`tidak_berantakan`** | 97 | 590 – 4.608 px | 2.781,67 px | 372 – 4.608 px | 2.395,76 px | 0,45 – 1,78 (1,17) |

Keragaman resolusi dari 372 px hingga 4.608 px serta perbedaan orientasi (potret `0,45` hingga lanskap `1,78`) menuntut penyeragaman ukuran (*resize*) sebelum ekstraksi fitur agar nilai statistik citra tidak bias oleh jumlah piksel.

## 2.3 Deteksi Anomali & Kualitas Data

### A. Temuan File Duplikat (Audit Hash MD5)
Pemeriksaan integritas berkas berbasis *hash* MD5 di `model.yolo/citra-sepatu.ipynb` mengungkap adanya file yang identik secara byte:

- Ditemukan **9 grup file duplikat** yang mencakup **19 file** (menghasilkan 21 baris fitur identik di `model.yolo`).
- Kebijakan `DROP_DUPLICATE_FILES = False` mempertahankan seluruh file agar tetap sesuai dengan 194 daftar awal.
- **Implikasi kritis pada split**: Beberapa duplikat diunggah dengan awalan kode mahasiswa yang berbeda (misalnya `24-115 berantakan 1.jpg` identik dengan `24-131 berantakan 3.jpg`, serta `24-145 Rapi 3.jpg` identik dengan `24-115 Rapi 2.jpg` dan `24-081 Rapi 3.jpg`). Akibatnya, ketika data dipecah berdasarkan `group_id` di `dataset_splits.csv`, terdapat **6 grup MD5 duplikat** yang salinannya terpisah antara split `train` dan `test`. Fakta ini penting dicatat saat menafsirkan angka akurasi *holdout test*.

### B. Eksplorasi Nilai Fitur Warna & Tekstur (Mengapa Fitur Manual Kesulitan)
Pada `model1.0/citra-sepatu.ipynb`, seluruh 14 fitur dasar (9 warna RGB + 5 tekstur GLCM) diperiksa terhadap nilai kosong (`0 missing value` di semua kolom). Namun perbandingan rata-rata fitur antar kelas menunjukkan **tumpang tindih yang sangat tinggi**:

| Fitur | Rata-rata `berantakan` | Rata-rata `tidak_berantakan` | Implikasi Domain |
| :--- | :---: | :---: | :--- |
| `mean_R` | 137,727 | 138,268 | Kecerahan merah rata-rata nyaris identik |
| `mean_G` | 127,558 | 128,620 | Kecerahan hijau nyaris identik |
| `mean_B` | 118,773 | 121,955 | Sedikit lebih tinggi pada kelas rapi |
| `std_R` / `std_G` / `std_B` | 58,68 / 59,55 / 59,74 | 56,08 / 59,44 / 61,79 | Varians warna global tidak cukup memisahkan kelas |
| `energy` | 0,002 | 0,001 | Nilai sangat kecil & berdekatan |
| `entropy` | 12,304 | 12,390 | Kompleksitas tekstur hampir sama |
| `contrast` | 442,401 | 441,808 | Kontras lokal nyaris tidak berbeda ($\Delta < 0,6$) |
| `correlation` | 0,935 | 0,933 | Korelasi spasial piksel bertetangga identik |
| `homogeneity` | 0,347 | 0,343 | Kehomogenan tekstur nyaris identik |

Hasil eksplorasi ini membuktikan secara kuantitatif bahwa **statistik warna dan tekstur global tidak menangkap tata letak objek sepatu**. Latar ruangan dan warna sepatu yang sama membuat nilai GLCM dan momen RGB kedua kelas saling berhimpitan.

## 2.4 Dataset Simulasi Multi-Skenario ESP32-CAM (Model 2.1)

Untuk menjawab tantangan penggunaan kamera mikrokontroler **ESP32-CAM (OV3660)**, iterasi **Model 2.1** memperluas 194 citra asal menjadi **740 citra simulasi** yang disimpan dalam `model2.1/dataset_simulasi/` dan dicatat pada `model2.1/outputs/features/simulation_manifest.csv`:

| Split | Skenario | Jumlah Citra | Label (`berantakan` / `tidak_berantakan`) | Dimensi Dominan | Rata-rata Ukuran File |
| :--- | :--- | :---: | :---: | :--- | :---: |
| `train` | `orig` | 158 | 77 / 81 | `640×480`, `360×480`, `640×360` | 66,80 KB |
| `train` | `lowres` | 158 | 77 / 81 | `640×480`, `360×480`, `640×360` | 12,77 KB |
| `train` | `blur_gray` | 158 | 77 / 81 | `640×480`, `360×480`, `640×360` | 11,98 KB |
| `train` | `esp32_combo` | 158 | 77 / 81 | `640×480`, `360×480`, `640×360` | 9,33 KB |
| `val_orig` | `val_orig` | 36 | 20 / 16 | `640×360`, `640×480`, `637×480` | 68,65 KB |
| `val_lowres` | `val_lowres` | 36 | 20 / 16 | `640×360`, `640×480`, `637×480` | 12,44 KB |
| `val_esp32` | `val_esp32` | 36 | 20 / 16 | `640×360`, `640×480`, `637×480` | 9,40 KB |
| **Total** | **7 kondisi** | **740** | **368 / 372** | Maks `640×480` | **9,33 – 68,65 KB** |

Dataset simulasi menghadirkan penurunan ukuran berkas hingga **7× lebih kecil** pada skenario `esp32_combo` (`9,33 KB` dibanding `66,80 KB`), merefleksikan hilangnya detail frekuensi tinggi akibat kompresi JPEG berat, blur optik lensa kecil, dan pengurangan saturasi warna sensor ESP32-CAM.

---

# 3. Ekstraksi Fitur & Data Preparation

## 3.1 Pemisahan Data Anti-Leakage (Stratified Group Split)

Karena satu rak sepatu yang sama dapat difoto beberapa kali oleh kontributor yang sama dari sudut sedikit berbeda, pemisahan acak standar berisiko menyebabkan *data leakage*. Oleh karena itu, sejak Model 1.0 hingga Model 2.1, pembagian data menggunakan **pengelompokan berbasis `group_id`** dan dikunci dalam `model2.0/outputs/features/dataset_splits.csv`:

| Split | Jumlah Citra | Jumlah Grup Unik (`group_id`) | `berantakan` | `tidak_berantakan` |
| :--- | :---: | :---: | :---: | :---: |
| **Train** | 158 (81,4%) | 45 | 77 | 81 |
| **Holdout Test** | 36 (18,6%) | 13 | 20 | 16 |
| **Total** | **194** | **58** | **97** | **97** |

- **Verifikasi isolasi grup**: Irisan `group_id` antara `train` dan `test` dipastikan **0**.
- **Validasi silang internal (*Cross-Validation*)**: Seluruh pemilihan model ML pada data latih menggunakan **5-Fold `StratifiedGroupKFold`** agar foto dari `group_id` yang sama (termasuk keempat variasi simulasinya pada Model 2.1) selalu berada di fold yang sama.

## 3.2 Preprocessing & Generator Simulasi ESP32-CAM (Model 2.1)

### A. Preprocessing Standar (Model 1.0, Interim, & Model 2.0)
- Seluruh citra divalidasi keterbacaannya menggunakan Pillow (`PIL.Image`) dan diseragamkan ukurannya menjadi **`256 × 256` piksel** agar perhitungan fitur warna dan tekstur tidak dipengaruhi resolusi kamera asli.
- Untuk perhitungan fitur tekstur (GLCM, HOG, LBP), citra RGB dikonversi ke *grayscale* memakai bobot *luminance* standar:

$$
\text{Gray} = 0{,}299\,R + 0{,}587\,G + 0{,}114\,B
$$

### B. Generator Simulasi Multi-Skenario ESP32-CAM (Model 2.1)
Pada `model2.1/citra-sepatu.ipynb`, setiap citra mula-mula diperbaiki orientasi EXIF-nya (`ImageOps.exif_transpose`), dikonversi ke RGB, dan diperkecil proporsional ke batas maksimal **`640 × 480` piksel** (`LANCZOS`) untuk menyamai resolusi mode VGA pada ESP32-CAM. Selanjutnya diterapkan **4 fungsi transformasi deterministik** (`SEED = 42`):

1. **`orig`** *(Asli tajam)*: Salinan langsung citra maks `640×480` (JPEG quality `92`).
2. **`lowres`** *(Resolusi rendah + artefak JPEG)*: *Downscale* bilinear ke lebar acak `140–260 px`, *upscale* kembali ke dimensi semula (`BILINEAR`), lalu dikompresi JPEG quality `22–42` (disimpan quality `40`).
3. **`blur_gray`** *(Lensa buram + warna pucat)*: *Gaussian blur* (`radius 1,8–4,0`), pengurangan saturasi warna (`ImageEnhance.Color` faktor `0,20–0,55`), variasi kecerahan (`0,78–1,20`) & kontras (`0,75–1,08`), serta kompresi JPEG quality `45–70` (disimpan `60`).
4. **`esp32_combo`** *(Gabungan realistis sensor OV3660)*: *Horizontal flip* acak (`p = 0,5` khusus *train*; dimatikan pada `val_esp32`), *downscale* `170–300 px` $\rightarrow$ *upscale*, *Gaussian blur* (`1,6–3,6`), desaturasi (`0,22–0,55`), variasi kecerahan/kontras, penambahan *Gaussian sensor noise* ($\sigma = 3{,}0\text{–}7{,}0$), serta kompresi JPEG berat quality `18–38` (disimpan `35` di *train*, `32` di *val*).

![Perbandingan 4 Skenario Simulasi ESP32-CAM](model2.1/outputs/evaluations/simulasi_samples.png)

## 3.3 Ekstraksi Fitur Manual (*Handcrafted Features* — Model 1.0 & Interim)

Mengacu pada dokumen kebutuhan `PRD_Ekstraksi_Fitur_Citra.md` dan rumus jurnal **Hallur & Gavade (2025)** (*Image feature extraction techniques: A comprehensive review*, Franklin Open 12, 100366, Eq. 2–9), dibangun pipeline ekstraksi fitur tabular klasik:

### 1. Fitur Statistik Warna RGB (9 Fitur — `fitur_warna.csv`)
Dihitung pada masing-masing channel $C \in \{R, G, B\}$:

- **Mean** (Eq. 2):
  $$\mu_C = \frac{1}{M \times N} \sum_{i=1}^{M}\sum_{j=1}^{N} C(i,j)$$
- **Standard Deviation** (Eq. 3, pembagi populasi $N$ / `ddof=0`):
  $$\sigma_C = \sqrt{\frac{1}{M \times N} \sum_{i=1}^{M}\sum_{j=1}^{N} \bigl(C(i,j) - \mu_C\bigr)^2}$$
- **Skewness** (Eq. 4, tanpa koreksi sampel):
  $$\text{Skew}_C = \frac{1}{M \times N} \sum_{i=1}^{M}\sum_{j=1}^{N} \left(\frac{C(i,j) - \mu_C}{\sigma_C}\right)^3$$

### 2. Fitur Tekstur GLCM (5 Fitur — `fitur_lengkap.csv`)
Citra *grayscale* 256 level dihitung matriks kookurensinya pada jarak $d = 1$, simetrik, dinormalisasi menjadi probabilitas $P(i,j)$, dan dirata-ratakan pada empat orientasi ($0^\circ, 45^\circ, 90^\circ, 135^\circ$). Seluruh fitur dihitung secara manual dari matriks $P(i,j)$ agar persis sesuai jurnal (termasuk perbedaan definisi *Energy* dan *Homogeneity* dibanding `graycoprops` bawaan `scikit-image`):

- **Entropy** (Eq. 5): $-\sum_{i}\sum_{j} P(i,j)\log_2 P(i,j)$
- **Contrast** (Eq. 6): $\sum_{i}\sum_{j} (i-j)^2\,P(i,j)$
- **Correlation** (Eq. 7): $\sum_{i}\sum_{j} \frac{(i-\mu_i)(j-\mu_j)P(i,j)}{\sigma_i \sigma_j}$ *(fallback `1.0` jika $\sigma_i\sigma_j = 0$)*
- **Energy / ASM** (Eq. 8): $\sum_{i}\sum_{j} P(i,j)^2$ *(bukan $\sqrt{\text{ASM}}$)*
- **Homogeneity** (Eq. 9): $\sum_{i}\sum_{j} \frac{P(i,j)}{1 + |i-j|}$ *(memakai $|i-j|$, bukan $(i-j)^2$)*

### 3. Fitur Tekstur Lanjutan pada Tahap Interim (`model.yolo` — 19 Fitur Tambahan)
Pada eksperimen *hybrid* (`model.yolo/citra-sepatu.ipynb`), 14 fitur dasar ditambah dengan:
- **HOG (*Histogram of Oriented Gradients*) — 9 fitur** (`fitur_hog.csv`): 9 bin orientasi gradien tepi untuk menangkap arah kontur.
- **LBP (*Local Binary Patterns*) — 10 fitur** (`fitur_lbp.csv`): $P=8$ tetangga, radius $R=1$, metode `uniform` untuk pola mikro tekstur permukaan $\rightarrow$ total **33 fitur baseline** (`RGB + GLCM + HOG + LBP`).

## 3.4 Ekstraksi *Deep Latent Embeddings* YOLOv8 (Model 2.0 & Model 2.1)

Karena fitur manual gagal menangkap konteks spasial objek sepatu, Model 2.0 dan Model 2.1 menggantinya dengan representasi laten dari tulang punggung (*backbone*) konvolusional **`yolov8n-cls.pt`**:

```text
Citra Input (RGB)
  ├─ Layer 0–8: Blok berjenjang Conv & C2f (3 -> 16 -> 32 -> 64 -> 128 -> 256 channel, aktivasi SiLU)
  └─ Global Average Pooling -> Vektor Representasi Laten 256-Dimensi (f_0 .. f_255)
```

- **Model 2.0 (`model2.0/outputs/features/yolo_features.csv`)**: Dimensi `194 × 259` (`filename`, 256 fitur embeddings, `label`, `split`).
- **Model 2.1 (`model2.1/outputs/features/yolo_features_simulasi.csv`)**: Dimensi **`740 × 262`** (6 kolom metadata + 256 kolom fitur `f_0 .. f_255`, **0 missing value**):
  - Rentang nilai fitur: **`-0,2628` s.d. `4,9685`** *(nilai negatif berasal dari fungsi aktivasi SiLU)*.
  - Rata-rata & simpangan baku global: `mean = 0,1583`, `std = 0,5046`.
  - Norma $L_2$ per vektor citra: `7,6153 – 9,2964` (rata-rata `8,4564`).

> **Catatan Pra-Pemodelan**: Untuk algoritma berbasis jarak dan margin (**SVM RBF**, **Logistic Regression**, **K-NN**, dan **MLP**), fitur 256 dimensi dinormalisasi menggunakan `StandardScaler` di dalam `sklearn.pipeline.Pipeline` agar perhitungan mean dan varians hanya dipelajari pada data latih di setiap lipatan (*fold*).

---

# 4. Modeling & Evaluasi

## 4.1 Evolusi Pemodelan Lintas Iterasi

Pengembangan model berjalan melalui 4 tahap evolusi yang masing-masing menjawab keterbatasan tahap sebelumnya:

| Iterasi | Fitur Input | Model Terbaik | Validasi Silang (CV) | Holdout Asli (HP) | Holdout Simulasi ESP32 |
| :--- | :--- | :--- | :---: | :---: | :---: |
| **Model 1.0** | 14 Fitur (RGB + GLCM) | K-NN (`k=11, p=1, weights='distance'`) | 72,79% *(baseline 71,38%)* | 75,00% *(27/36)* | — |
| **Model Interim** | 33 Fitur (RGB + GLCM + HOG + LBP) | SVM RBF (`C=100, gamma=0.01`) | 81,94% ± 10,52% | 71,79% *(28/39)* | — |
| **Model 2.0 ML** | 256 YOLO Embeddings (Frozen) | `StandardScaler` + `LogisticRegression` | **94,29% ± 3,12%** | **100,00%** *(36/36)* | **58,33%** *(21/36)* |
| **Pure YOLO v1** | Piksel `256×256` (End-to-End 25 epoch) | `YOLOv8n-cls` (~14,56 MB) | 97,2% – 100% *(Val)* | **100,00%** *(36/36)* | **61,11%** *(22/36)* |
| **Model 2.1 ML** | 256 YOLO Embeddings (Frozen, 632 citra) | `StandardScaler` + **`SVC(C=2.0, rbf)`** | **92,90% ± 3,58%** | **100,00%** *(36/36)* | **100,00%** *(36/36)* |
| **Pure YOLO v2** *(Default)* | Piksel `224×224` (End-to-End 6 epoch) | **`YOLOv8n-cls` Fine-Tuned** (~2,96 MB) | 97,22% – 100% *(Val)* | **100,00%** *(36/36)* | **100,00%** *(36/36)* |

## 4.2 Hasil Pelatihan & Seleksi Model per Tahap

### A. Tahap Baseline Klasik (Model 1.0 & Model Interim)
- **Model 1.0** (`model1.0/citra-sepatu.ipynb`): Menguji 5 model baseline dengan 5-Fold Group CV pada 158 data train. **K-NN (k=5)** unggul (`71,38% ± 6,73%`) dibanding Extra Trees (`68,47%`), Random Forest (`68,28%`), SVM RBF (`58,27%`), dan Logistic Regression (`57,03%`). Setelah *GridSearchCV* (`72,79%`), akurasi *holdout test* mencapai **75,00%** (Macro Precision `74,8%`, Recall `74,4%`, F1 `74,5%`). Penambahan HOG (1.778 fitur) dan LBP (24 fitur) justru menurunkan akurasi CV ke `66,23%` dan `60,88%`.
- **Model Interim** (`model.yolo/citra-sepatu.ipynb`): Menguji 7 model pada 5 eksperimen ablasi (`E1`–`E6`; eksperimen berbasis bounding box YOLO `E4` & `E6` dilewati karena bobot COCO standar tidak memiliki kelas `shoe`). Kombinasi `E5` (33 fitur: RGB + GLCM + HOG + LBP) dengan `SVM (RBF)` mencapai CV `81,94% ± 10,52%`, namun turun ke **`71,79%`** pada 39 citra uji (28 benar, 4 FP, 7 FN — tanda *overfitting* dimensi).

![Matriks Konfusi Model Interim](model.yolo/outputs/evaluations/confusion_matrix.png)

### B. Pergeseran ke Deep Learning (Model 2.0)
Dengan mengganti 14–33 fitur manual menjadi **256 *deep latent embeddings* YOLOv8**:
- Seleksi 6 model ML (5-Fold CV): **Logistic Regression (`94,29% ± 3,12%`)** terpilih karena lebih stabil dibanding Extra Trees (`94,29% ± 4,63%`), Random Forest (`93,65% ± 5,32%`), SVM RBF (`92,40% ± 5,51%`), K-NN (`91,15% ± 3,63%`), dan Gradient Boosting (`87,98% ± 3,62%`).
- Baik **Model 2.0 ML** (`best_model2_ml.pkl`, ~9,5 KB) maupun **Pure YOLO v1** (`pure_yolo_best.pt`, ~14,56 MB, 25 epoch) mencetak **100,00%** (36/36) pada data *holdout* kamera HP tajam.

### C. Adaptasi ESP32-CAM (Model 2.1 — Iterasi Terbaru)

#### 1. Model 2.1 ML (`best_model21_ml.pkl`)
Dievaluasi dengan **5-Fold `StratifiedGroupKFold`** pada **632 citra *train* simulasi** (45 grup) terhadap 10 konfigurasi kandidat:

| Peringkat | Kandidat Classifier | CV Mean Accuracy | CV Std | CV Macro F1 |
| :---: | :--- | :---: | :---: | :---: |
| 🥇 | **`SVM RBF (C=2.0)`** *(Terpilih)* | **92,90%** | ±3,58% | **92,86%** |
| 🥈 | `MLP (64, alpha=1.0)` | 92,89% | ±4,08% | 92,85% |
| 🥉 | `SVM RBF (C=5.0)` | 92,75% | ±3,64% | 92,71% |
| 4 | `ExtraTrees (300)` | 91,98% | ±3,66% | 91,94% |
| 5 | `LogReg (C=0.2)` | 91,98% | ±5,73% | 91,95% |
| 6–10 | `LogReg (0.05/0.01/1.0)`, `SVM (0.5)`, `RandomForest (300)` | 90,88% – 91,80% | ±3,62%–5,29% | 90,83%–91,77% |

*Catatan*: Skor CV `92,90%` lebih menantang dibanding `94,29%` pada Model 2.0 karena 75% data latih Model 2.1 (474 dari 632 citra) merupakan citra dengan degradasi blur, desaturasi, resolusi rendah, dan *noise*. Pada kondisi data terdegradasi tersebut, batas keputusan antar kelas di ruang laten 256-D menjadi **non-linier**, sehingga kernel **RBF SVM** mengungguli Logistic Regression linier.

#### 2. Pure YOLO v2 (`pure_yolo_v2_best.pt`)
*Fine-tuning* *end-to-end* dari `yolov8n-cls.pt` (`156/158` layer weights ditransfer, head diubah ke `nc=2`) selama **6 epoch** pada 632 citra *train* (`imgsz=224`, `batch=16`, `dropout=0,15`, `hsv_s=0,7`, `hsv_v=0,4`, `fliplr=0,5`, `erasing=0,25`, `optimizer=auto` $\rightarrow$ `AdamW lr=0,001667`):

| Epoch | `train/loss` | `val/loss` | `val/top1_acc` (108 citra) |
| :---: | :---: | :---: | :---: |
| 1 | 0,55369 | 0,13286 | 98,15% |
| 2 | 0,21971 | 0,05185 | 98,15% |
| 3 | 0,17742 | 0,01757 | 100,00% |
| 4 | 0,09893 | 0,03178 | 97,22% |
| 5 | 0,09188 | 0,02134 | 98,15% |
| 6 | **0,07725** | **0,00939** | **100,00%** |

Arsitektur inferensi setelah *layer fusion* memiliki **30 layer**, **1.437.442 parameter**, **3,3 GFLOPs**, dengan ukuran file bobot hanya **2,96 MB** (menyusut ~80% dibanding Pure YOLO v1 karena *optimizer state* di-*strip*).

## 4.3 Evaluasi Holdout Multi-Skenario & Analisis Kesalahan

Hasil pengujian pada 3 set *holdout* independen (`val_orig`, `val_lowres`, `val_esp32`, masing-masing 36 citra dari 13 grup) dari `model2.1/outputs/evaluations/benchmark_summary.csv`:

| Model | `val_orig` (Asli HP) | `val_lowres` (Low-Res) | `val_esp32` (Blur + Abu) | Rata-rata Semua | Rata-rata Simulasi ESP32 |
| :--- | :---: | :---: | :---: | :---: | :---: |
| **Pure YOLO v2 (ESP32-Ready)** | **100,00%** | **100,00%** | **100,00%** | **100,00%** | **100,00%** |
| **Model 2.1 ML (SVM RBF C=2.0)** | **100,00%** | **100,00%** | **100,00%** | **100,00%** | **100,00%** |
| **Pure YOLO v1 (Lama)** | 100,00% | 100,00% | 61,11% | 87,04% | 80,56% |
| **Model 2.0 (Lama - ML)** | 100,00% | 88,89% | 58,33% | 82,41% | 73,61% |

![Perbandingan Akurasi Holdout pada 3 Skenario](model2.1/outputs/evaluations/benchmark_comparison.png)

### Analisis Matriks Konfusi pada Skenario Tersulit (`val_esp32`)

![Matriks Konfusi ESP32 Comparison](model2.1/outputs/evaluations/confusion_esp32_comparison.png)

- **Kegagalan Model 2.0 Lama (`58,33%`)**: Mengalami **15 *False Negatives*** dari 20 foto `berantakan` (*Recall* berantakan hanya 25%). Blur dan warna pudar mengaburkan detail tepi sepatu yang berserakan sehingga model lama keliru menganggap kondisi tersebut rapi/halus.
- **Pemulihan Model 2.1 ML & Pure YOLO v2 (`100,00%`)**: Keduanya mengklasifikasikan seluruh **20 citra `berantakan`** dan **16 citra `tidak_berantakan`** tanpa satu pun kesalahan (`FP = 0`, `FN = 0`, Macro F1 = `100,00%`).

## 4.4 Pemilihan Model Akhir & Catatan Kritis Evaluasi

1. **Model Default Produksi — `Pure YOLO v2` (`pure_yolo_v2_best.pt`)**:
   - Dipilih sebagai model *default* pada aplikasi Web App ShoeSense karena paling ringkas dalam implementasi (*single dependency* `ultralytics`), berukuran kompak (**~2,96 MB**), cepat pada CPU (`35,7 ms` *pure inference* / `72,8–100,7 ms` loop evaluasi), serta *backbone* konvolusinya terlatih langsung menghadapi blur dan desaturasi.
2. **Alternatif Ringan untuk *Feature-Based Pipeline* — `Model 2.1 ML` (`best_model21_ml.pkl`, ~653,5 KB)** atau **`Model 2.0 ML` (~9,5 KB)**:
   - Berguna ketika ingin melatih ulang *classifier* tabular secara cepat di atas 256-dim embedding tanpa melatih ulang jaringan konvolusi, namun membutuhkan `yolov8n-cls.pt` (~5,56 MB) sebagai ekstraktor fitur dan `scikit-learn==1.6.1`.
3. **Catatan Metodologis**:
   - Angka **CV `92,90%`** pada Model 2.1 ML merupakan indikator ketahanan generalisasi yang lebih realistis dan konservatif daripada angka `100,00%` pada *holdout*, mengingat ukuran *holdout* hanya 36 citra (dan 6 citra di dalamnya memiliki salinan identik MD5 di split *train* di bawah kode pengumpul yang berbeda).
   - Pada `Pure YOLO v2`, bobot `best.pt` dipilih berdasarkan performa pada folder validasi (`val`), sehingga pengujian lanjutan pada foto kamera ESP32 fisik secara langsung tetap disarankan sebagai validasi lapangan akhir.

---

# 5. Deployment (WebApp, ESP32-CAM, & Docker)

## 5.1 Aplikasi Web ShoeSense (Backend FastAPI + Frontend)

Antarmuka web produksi dibangun di direktori `webapp/` menggunakan **FastAPI** (`webapp/app.py`, versi `2.1.0`) serta frontend statis HTML/CSS/Vanilla JavaScript (`webapp/static/index.html`, `style.css`, `app.js`).

### Fitur Utama Web App
- **Pemilihan Multi-Model Dinamis (`MODEL_REGISTRY`)**: Pengguna dapat memilih 3 model langsung dari dropdown header UI atau parameter `?model=`:
  - `pure_yolo_v2` *(Default)*: `model2.1/outputs/models/pure_yolo_v2_best.pt`
  - `model21_ml`: `model2.0/yolov8n-cls.pt` + `model2.1/outputs/models/best_model21_ml.pkl`
  - `model20_ml`: `model2.0/yolov8n-cls.pt` + `model2.0/outputs/models/best_model2_ml.pkl`
- **Tiga Sumber Pengambilan Gambar**:
  1. **Unggah File**: *Drag & drop* atau pilih berkas gambar (`JPG`, `PNG`, `WEBP`, batas `10 MB`), otomatis dilakukan koreksi rotasi EXIF dan diperkecil proporsional ke maksimal `1.600 px` pada sisi terpanjang (`LANCZOS`), disertai tombol sampel acak dari data validasi (`/api/samples`).
  2. **Kamera Browser**: Mengambil gambar langsung dari webcam laptop atau kamera ponsel menggunakan `navigator.mediaDevices.getUserMedia` (mendukung tombol ganti kamera depan/belakang; memerlukan `localhost` atau `HTTPS`).
  3. **Tab ESP32-CAM**: Koneksi langsung ke kamera IoT melalui tombol **Cari Otomatis**, **Cek** status & pratinjau, **Jepret & Analisis**, mode **Otomatis** tiap `5 detik`, dan riwayat tangkapan (*in-memory*, maks `20` item).
- **Deteksi Kualitas / Blur Otomatis (`_measure_sharpness`)**:
  - Sebelum atau bersamaan dengan inferensi, backend menghitung varians operator *Laplacian* diskrit menggunakan NumPy murni (`< 2 ms`) pada thumbnail *grayscale* maks `320×320`.
  - Jika skor ketajaman di bawah ambang `BLUR_SHARPNESS_THRESHOLD = 45.0`, UI menampilkan peringatan kuning agar pengguna memfokuskan lensa atau menambah pencahayaan.

### Daftar Endpoint API (`webapp/app.py`)

| Method | Endpoint | Fungsi |
| :--- | :--- | :--- |
| `GET` | `/` | Mengembalikan halaman antarmuka web (`index.html`) |
| `GET` | `/api/health` | Status kesehatan server, daftar model termuat, IP LAN, jumlah ESP32 online |
| `GET` | `/api/info` | Metadata model aktif dan daftar `available_models` |
| `GET` | `/api/samples` & `/api/samples/{label}/{filename}` | Mengambil hingga 6 sampel acak seimbang dari `model2.0/dataset_yolo_cls/val` |
| `POST` | `/api/predict` | Menerima unggahan `multipart/form-data` (`file`) + opsional query `model` |
| `GET` | `/api/esp32/discover` | Pencarian otomatis perangkat ESP32-CAM via UDP broadcast (`4210`), AP (`192.168.4.1`), dan mDNS |
| `GET` | `/api/esp32/camera/status` | Memeriksa status & telemetri ESP32 (`?url=http://...`) |
| `GET` | `/api/esp32/camera/snapshot` | Proxy pratinjau JPEG langsung dari endpoint `/capture` ESP32 |
| `POST` | `/api/esp32/camera/analyze` | Menarik foto dari ESP32, menjalankan prediksi model terpilih, dan memperbarui LED ESP32 |
| `POST`/`GET` | `/api/esp32/predict`, `/heartbeat`, `/command`, `/trigger`, `/latest` | Endpoint mode *Push/Polling* opsional untuk ESP32 (mendukung proteksi `ESP32_API_KEY`) |

## 5.2 Integrasi Perangkat Keras ESP32-CAM Universal

Firmware kamera tersimpan di `esp32/shoe_sense_esp32s3/` (`shoe_sense_esp32s3.ino`, `config.h`, `camera_pins.h`) dan profil build PlatformIO di `esp32/platformio.ini`. Desainnya berfokus pada arsitektur **Flash 1x — Pull Mode + Auto-Discovery** agar satu unit perangkat bisa dipakai bergantian oleh seluruh kelompok di kelas tanpa perlu *upload* ulang kode.

```text
+--------------------------------------+   GET /capture (JPEG)    +-----------------------------------+
|  Laptop / Docker (Web UI + Model)    | -----------------------> |  ESP32-CAM Universal (Flash 1x)   |
|  - Tombol "Cari Otomatis" (UDP 4210) | <----------------------- |  - Hotspot AP: ShoeSense-CAM      |
|  - Pure YOLO v2 (100% Holdout ESP32) |   GET /led?state=messy   |    IP Tetap: 192.168.4.1          |
|  - Berjalan 100% lokal / offline     | -----------------------> |  - mDNS: shoesense-cam.local      |
+--------------------------------------+                          +-----------------------------------+
```

### Spesifikasi Firmware & Perangkat Keras
- **Tanpa dependensi library eksternal**: Hanya memakai paket board resmi `esp32` Espressif.
- **Dukungan 3 profil board (`config.h` & `camera_pins.h`)**:
  - `CAMERA_MODEL_AI_THINKER` *(aktif default — modul ESP32-S + OV2640/OV3660, LED GPIO `33` active LOW)*
  - `CAMERA_MODEL_ESP32S3_EYE` *(Freenove ESP32-S3-WROOM / N16R8)*
  - `CAMERA_MODEL_XIAO_ESP32S3` *(Seeed Studio XIAO ESP32S3 Sense)*
- **Auto-Tuning Kamera (`initCamera`)**:
  - Menggunakan resolusi **`FRAMESIZE_VGA` (`640×480`, 2 frame buffer)** apabila PSRAM aktif, atau fallback **`FRAMESIZE_QVGA` (`320×240`)** jika tidak ada PSRAM.
  - Apabila sensor terdeteksi sebagai **`OV3660_PID`**, firmware otomatis menyesuaikan orientasi vertikal (`vflip=1`), menaikkan kecerahan (`+1`), dan menurunkan saturasi (`-2`) agar warna tidak terlalu pekat.
- **3 Jalur Koneksi Tanpa Menebak IP**:
  1. **Hotspot Bawaan (AP Mode)**: SSID `ShoeSense-CAM`, password `shoesense`, alamat IP selalu tetap **`http://192.168.4.1`** (bebas dari pemblokiran *Client Isolation* Wi-Fi kampus).
  2. **UDP Auto-Discovery (Port `4210`)**: Saat tombol *Cari Otomatis* ditekan, backend mengirimkan paket broadcast `SHOESENSE_DISCOVER`; ESP32 membalas JSON status beserta IP terbarunya.
  3. **mDNS & Pengaturan Wi-Fi NVS**: Mendukung hostname `http://shoesense-cam.local`, halaman web bawaan (`GET /`) untuk menyimpan kredensial Wi-Fi ruangan ke memori non-volatil (`Preferences`/NVS), serta perintah Serial Monitor `115200` (`s` cek status, `w SSID PASS` atur Wi-Fi, `r` hapus Wi-Fi).
- **Indikator Fisik (`GET /led`)**: Menerima parameter `state=messy|berantakan|on` untuk menyalakan LED peringatan (dan memicu buzzer opsional bila `BUZZER_PIN >= 0`), atau `clean|rapi|off` untuk mematikannya.

## 5.3 Containerization dengan Docker & Docker Compose

Untuk mempermudah distribusi aplikasi lintas mesin, repositori dilengkapi `Dockerfile`, `docker-compose.yml`, `.dockerignore`, dan `requirements.txt` di direktori root:

- **Base Image**: `python:3.11-slim-bookworm` dengan paket sistem minimal OpenCV (`libgl1`, `libglib2.0-0`, `libgomp1`, `libsm6`, `libxext6`, `libxrender1`).
- **Instalasi Efisien**: Memasang PyTorch dan TorchVision versi **CPU-only** dari repositori roda resmi PyTorch sebelum memasang dependensi aplikasi (`fastapi`, `uvicorn[standard]`, `ultralytics>=8.3.70`, `scikit-learn==1.6.1`, `pillow`, `numpy>=2.0.0,<3`).
- **Artefak yang Dikemas (`.dockerignore` + `Dockerfile`)**: Hanya menyalin kode `webapp/`, bobot model aktif (`yolov8n-cls.pt`, `best_model2_ml.pkl`, `best_model21_ml.pkl`, `pure_yolo_v2_best.pt`), dan sampel uji (`model2.0/dataset_yolo_cls/val`), sehingga citra mentah dataset, `model1.0/`, `model.yolo/`, dan file CSV/PDF tidak membebani ukuran container.
- **Port & Healthcheck**: Layanan `shoesense` berjalan pada port **`8087`** dengan pemeriksaan kesehatan berkala ke `http://127.0.0.1:8087/api/health`.

### Menjalankan Aplikasi

#### Via Docker Compose (Direkomendasikan)
```bash
docker compose up -d --build
```
Akses aplikasi di `http://localhost:8087` (cek status di `http://localhost:8087/api/health`).

#### Via Python Lokal (Tanpa Docker)
```powershell
pip install -r requirements.txt
python -m uvicorn webapp.app:app --host 0.0.0.0 --port 8087
```

> **Catatan Konsistensi Pengembang**: Disarankan memasang dependensi dari `requirements.txt` di root proyek (bukan `webapp/requirements.txt`) karena file root mengunci `scikit-learn==1.6.1` sesuai versi yang dipakai saat menyimpan `best_model2_ml.pkl` dan `best_model21_ml.pkl`.
