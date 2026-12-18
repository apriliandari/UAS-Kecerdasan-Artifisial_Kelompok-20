# Skills — Lima Metode Peminatan Laboratorium Geofisika Padat

## Identitas Proyek
- Tema: Implementasi dan kajian lima metode geofisika berbasis pemrosesan sinyal, pencitraan, dan pembelajaran mesin.
- Sumber utama: Lima makalah rujukan utama bidang Seismologi dan Elektromagnetik.
- Tujuan: Menguasai alur pemrosesan data dan pemodelan dari kelima metode serta membangun prototipe komputasi Python yang siap dikembangkan untuk data observasi.

---

## Kompetensi Teknis yang Dikembangkan

### 1. Evaluasi & Benchmarking Deep-Learning Seismic Phase Pickers
- Pemrosesan & Deteksi: Menerapkan standar evaluasi untuk tugas deteksi gempa (event detection), pemisahan fase P vs S (phase identification), dan penentuan waktu tiba gelombang (onset picking).
- Analisis Metrik: Mengukur kinerja model menggunakan kurva ROC-AUC, Matthews Correlation Coefficient (MCC), serta selisih waktu tiba prediksi terhadap waktu asli ($t_{\text{pred}} - t_{\text{true}}$).
- Generalisasi Lintas-Domain: Menganalisis penurunan performa saat model dipindahkan antar-wilayah (regional ke teleseismik) dan pengaruh penyesuaian sampling rate (resampling).
- Paper: Münchmeyer et al. (2022), Which Picker Fits My Data?

### 2. Deteksi Mikroseismisitas Borehole & Filter Fisika (LinMEF)
- Pra-pemrosesan Frekuensi Tinggi: Mengolah sinyal lubang bor (borehole array) 2000 Hz melalui rotasi komponen E-N-Z dan filter high-pass 50 Hz untuk menangkap gempa mikro bermagnitudo kecil ($M_w < 1$).
- Evaluasi Zero-Shot: Membandingkan kemampuan langsung tanpa pelatihan ulang (off-the-shelf) dari model GPD, U-GPD, EQTransformer, dan PhaseNet saat laju gempa tinggi.
- Validasi Moveout: Menerapkan regresi garis lurus norma-$L_1$ (Linear Moveout Event Filter / LinMEF) berbasis kecepatan gelombang-P batuan untuk membuang sinyal gangguan (tube waves dan zig-zag).
- Paper: Lim et al. (2025), Deep learning phase pickers...

### 3. BPMF: Backprojection dan Matched Filtering Terpadu
- Deteksi Awal Berbasis Array: Mengubah kurva probabilitas fase ML menjadi penumpukan sinyal (shift-and-stack / backprojection) pada grid 3D untuk menyusun katalog gempa awal.
- Pencarian Template: Menerapkan korelasi silang jaringan (matched filtering) memakai potongan gelombang contoh (waveform template) untuk mendeteksi gempa kecil yang berulang.
- Analisis Katalog: Menggabungkan katalog awal dengan hasil matched-filter, lalu mengevaluasi kelengkapan data gempa melalui magnitudo kelengkapan ($M_c$) dan nilai b-value Gutenberg-Richter.
- Paper: Beaucé et al. (2024), BPMF: A Backprojection and Matched-Filtering Workflow...

### 4. Inversi Magnetotelurik (MT) 3D Berbasis Deep Learning
- Pemodelan & Sintesis Data: Memahami hubungan tensor impedansi MT multi-frekuensi terhadap struktur tahanan jenis (resistivitas) bawah permukaan ($\log_{10}\rho$) melalui pembuatan model sintetis acak (random walk).
- Arsitektur & Pelatihan: Merancang pemetaan inversi dari data respons permukaan menjadi model volume 3D menggunakan jaringan encoder-decoder (3D U-Net) dan normalisasi fitur.
- Uji Ketahanan: Menguji kestabilan hasil rekonstruksi zona konduktif maupun resistif terhadap gangguan derau (Gaussian noise).
- Paper: Liu et al. (2024), Estimating Three-Dimensional Resistivity Distribution...

### 5. Eikonal Tomography dengan Physics-Informed Neural Networks (pinnET)
- Formulasi Fisika-ML: Memasukkan persamaan Eikonal ($|\nabla \tau|^2 - 1/c^2 = 0$) sebagai aturan kendala fisika langsung di dalam loss function jaringan saraf.
- Rekonstruksi Medan: Membentuk permukaan waktu tempuh (travel-time surface) dan gradien kecepatan fase lokal tanpa bergantung pada interpolasi spline konvensional.
- Validasi Resolusi: Menguji ketajaman pemulihan anomali kecepatan menggunakan simulasi papan catur (checkerboard) dan mengukur tingkat ketidakpastian lokal.
- Paper: Chen et al. (2022), Eikonal Tomography With Physics-Informed Neural Networks...

---

## Catatan Batas Implementasi
Notebook tugas (Geofisika_Padat_5_Metode.ipynb) memuat demonstrasi komputasi berbasis data sintetis untuk menjelaskan prinsip matematis dan alur kerja setiap metode. Demonstrasi ini bukan reproduksi skala penuh dari hasil paper, karena reproduksi penuh membutuhkan dataset observasi lapangan yang besar, perangkat lunak eksternal khusus, serta pelatihan bobot pretrained pada komputer GPU. Pada metode MT 3D, notebook menggunakan model surrogate sintetis sederhana agar komputasi tetap ringan tanpa menghilangkan alur perubahan input impedansi menjadi model resistivitas.