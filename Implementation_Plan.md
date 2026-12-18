# Implementation Plan — Alur Kerja Komputasi 5 Metode Geofisika Padat

## Identitas Rencana Kerja
- Cakupan: Rencana langkah demi langkah dari persiapan data, pemodelan, hingga validasi hasil untuk lima metode utama.
- Tujuan: Menjadi panduan praktis dalam membangun skrip komputasi maupun memahami alur pemrosesan penuh dari masing-masing metode.

---

## Tahapan Implementasi per Metode

### Fase 1: Evaluasi Deep-Learning Seismic Pickers (SeisBench)
Referensi: Münchmeyer et al. (2022)
1. Persiapan Data: Mengunduh dataset gempa regional (ETHZ, INSTANCE, STEAD, dll.) dan teleseismik (GEOFON, NEIC) via SeisBench, menyeragamkan sampling rate ke 100 Hz, lalu membagi data menjadi Train, Dev, dan Test.
2. Pelatihan Model: Melatih 6 model DL (PhaseNet, EQTransformer, GPD, CRED, BasicPhaseAE, DPP) dari bobot acak menggunakan optimizer Adam (batch size 1024, maksimal 100 epoch), serta menyiapkan baseline klasik (Baer-Kradolfer).
3. Evaluasi & Uji Transfer: Mengukur akurasi deteksi (ROC-AUC), pemisahan fase P/S (MCC), dan galat waktu tiba (MAE, RMSE). Dilanjutkan uji silang antar-wilayah serta downsampling (20–40 Hz) untuk menguji performa pada gempa jarak jauh.

### Fase 2: Deteksi Mikroseismisitas Lubang Bor & Filter LinMEF
Referensi: Lim et al. (2025)
1. Pra-pemrosesan Data 2000 Hz: Memuat rekaman kontinu 3-komponen dari 24 geofon lubang bor sumur PNR-2 (spasi 30 m), memutar orientasi sensor ke arah (E, N, Z), dan memasang filter Butterworth high-pass 50 Hz.
2. Deteksi Tanpa Pelatihan Ulang (Zero-Shot): Menjalankan PhaseNet (jendela 1.5 s), GPD/U-GPD (0.2 s), dan EQTransformer (3 s) langsung pada data 2000 Hz dengan ambang probabilitas 0.3 (0.1 untuk EQT).
3. Asosiasi Fase & Penyaringan LinMEF: Menggabungkan sinyal P ($\ge 4$ stasiun dalam 0.2 s) dan S, menentukan waktu asal gempa dengan NonLinLoc, lalu menerapkan regresi garis lurus norma-$L_1$ (LinMEF) untuk mempertahankan sinyal sesuai kecepatan batuan serpih ($V_p \approx 4700\text{ m/s}$) dan membuang sinyal gangguan.

### Fase 3: Deteksi & Relokasi Gempa Otomatis (BPMF)
Referensi: Beaucé et al. (2024)
1. Persiapan Jaringan & Tabel Waktu Tempuh: Memuat rekaman kontinu (contoh: 8 stasiun di Ridgecrest, filter 1–12 Hz, 50 Hz) ke BPMF.dataset.Data dan menghitung waktu tempuh P/S pada grid 3D menggunakan persamaan Eikonal (PyKonal).
2. Pencarian Awal (Backprojection): Mengubah rekaman menjadi probabilitas fase P dan S memakai PhaseNet, lalu menumpuk sinyal di seluruh titik grid (Beampower) untuk mendeteksi kejadian awal di atas ambang 1.25.
3. Relokasi & Pembuatan Template: Melokasi kejadian awal dengan NonLinLoc, menyaring berdasarkan batas ketidakpastian lokasi, dan mengambil potongan sinyal berkualitas tinggi (jendela 8 s) sebagai template.
4. Pemindaian Lanjutan (Matched Filtering) & Analisis Katalog: Memindai seluruh rekaman kontinu memakai korelasi silang berbasis GPU (Fast Matched Filter, ambang $8 \times \text{rms}$), menghapus deteksi ganda, memperhalus lokasi relatif dengan HypoDD, serta menghitung magnitudo kelengkapan ($M_c$) dan b-value Gutenberg-Richter.

### Fase 4: Inversi Magnetotelurik (MT) 3D dengan 3D U-Net
Referensi: Liu et al. (2024)
1. Pembuatan Data Latih Sintetik: Membuat grid 3D ($17 \times 17 \times 25$ sel, 49 stasiun, 32 frekuensi $0.001 - 100\text{ Hz}$), menghasilkan 15.000 model resistivitas ($1 - 1000\,\Omega\text{m}$) memakai algoritma Random Walk, menghitung respons impedansinya dengan ModEM, lalu melakukan normalisasi Z-score (rasio 80% latih / 20% validasi).
2. Pelatihan 3D U-Net: Merancang jaringan encoder-decoder 4 tingkat dengan konvolusi $3 \times 3 \times 3$, blok residual, dan dropout 0.3. Model dilatih memakai loss RMSE dan optimizer Adam (learning rate $5 \times 10^{-5}$, batch size 32).
3. Pengujian & Aplikasi Lapangan: Menguji akurasi pada model anomali sintetik (dike, bentuk-T) dengan tambahan noise (0%–10%), lalu menerapkan model terlatih pada data lapangan 35 stasiun di kawasan geotermal Mount Meager dan membandingkannya dengan hasil inversi iteratif ModEM.

### Fase 5: Tomografi Eikonal Berbasis Fisika (pinnET)
Referensi: Chen et al. (2022)
1. Persiapan Data Gelombang Rayleigh: Mengambil data waktu tempuh gelombang Rayleigh periode 25 s dari 676 stasiun ChinArray II, memilih 10 stasiun sebagai sumber acak, dan menghapus titik dalam radius $<1\text{ km}$ dari sumber untuk menghindari singularitas.
2. Arsitektur & Pre-training: Membangun dua jaringan saraf dengan aktivasi arctan (SciAnn)—$N_\tau$ (10 layer x 20 neuron) untuk waktu tempuh dan $N_c$ (10 layer x 5 neuron) untuk kecepatan—lalu melatih keduanya dengan tebakan awal kecepatan homogen ($c_0$).
3. Pelatihan Fisika & Validasi: Melatih jaringan memakai Adam (learning rate 0.0002, 2000 epoch) dengan menggabungkan galat data dan residual persamaan Eikonal ($|\nabla N_\tau|^2 - 1/N_c^2$). Hasil peta diekstrak dengan trimmed geometric mean dan divalidasi lewat uji checkerboard ($8 \times 8$ anomali, variasi $\pm 2\%$).

---

## Catatan Skala Eksekusi
- Skala Penuh (Paper): Membutuhkan akses dataset observasi berkapasitas besar, perangkat lunak eksternal khusus (seperti ModEM, NonLinLoc, HypoDD), serta komputasi GPU berdurasi puluhan jam.
- Skala Demonstrasi (Notebook Tugas): Menyederhanakan tahapan di atas menggunakan data sintetis skala kecil dan model pengganti (surrogate) agar seluruh alur logika dapat dijalankan dengan cepat di lingkungan Python standar.