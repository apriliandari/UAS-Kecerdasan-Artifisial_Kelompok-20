# Handover — Tugas Kelompok Geofisika Padat (5 Paper)

Dokumen serah terima (handover) ini disusun sebagai panduan operasional lengkap untuk memahami struktur folder proyek, menjalankan simulasi kode Python, mengganti data sintetis dengan data observasi lapangan, serta melanjutkan pengembangan riset maupun penyusunan bahan presentasi.

---

## 1. Struktur Folder & Inventaris Berkas

Seluruh keluaran proyek disimpan di dalam direktori utama Tugas_Kelompok_Geofisika_Padat_5_Paper/ dan dipisahkan secara modular ke dalam lima berkas:

```text
Tugas_Kelompok_Geofisika_Padat_5_Paper/
├── Geofisika_Padat_5_Metode.ipynb
├── Handover.md
├── Implementation_Plan.md
├── Paper_Note.md
└── Skills.md
```

| Nama Berkas | Peran & Cakupan Isi | Status |
| :--- | :--- | :--- |
| Skills.md | Daftar kompetensi teknis, konsep geofisika, dan algoritma yang dipelajari dari 5 paper. | Selesai |
| Implementation_Plan.md | Tahapan kerja komputasi dari persiapan data, pemodelan, hingga validasi hasil. | Selesai |
| Paper_Note.md | Ringkasan komprehensif latar belakang, metodologi, dan hasil kuantitatif 5 paper. | Selesai |
| Handover.md | Panduan operasional menjalankan proyek, parameter kunci, batasan, dan pengembangan lanjut. | Selesai |
| Geofisika_Padat_5_Metode.ipynb | Notebook Python berisi demonstrasi komputasi dan visualisasi untuk kelima metode. | Selesai |

---

## 2. Peta Perbandingan Cepat 5 Metode

Tabel ini merangkum inti dari kelima metode agar penerima tugas dapat langsung memahami gambaran besar proyek:

| No | Metode & Referensi | Fokus Kajian | Model / Algoritma | Output & Metrik Utama |
| :--- | :--- | :--- | :--- | :--- |
| 1 | SeisBench Benchmark (Münchmeyer et al., 2022) | Evaluasi & transfer lintas-wilayah detektor gempa otomatis | PhaseNet, EQTransformer, GPD, CRED, BasicPhaseAE, DPP vs Baer-Kradolfer | Kurva ROC-AUC, MCC, dan distribusi galat waktu tiba ($t_{\text{pred}} - t_{\text{true}}$) |
| 2 | Borehole Microseismic & LinMEF (Lim et al., 2025) | Deteksi gempa mikro lubang bor (2000 Hz) & filter gangguan | PhaseNet, U-GPD, GPD, EQT (Zero-Shot) + Regresi Norma-$L_1$ | Wiggle 24 sensor, grafik moveout kedalaman, dan pemisahan slowness |
| 3 | BPMF Workflow (Beaucé et al., 2024) | Pembangunan katalog gempa otomatis dari rekaman kontinu | PhaseNet + Backprojection (Beampower) + Matched Filtering (FMF) | Puncak daya beam, korelasi jaringan $CC(t)$, dan kurva Gutenberg-Richter ($M_c, b$-value) |
| 4 | 3D MT Inversion (Liu et al., 2024) | Pemetaan struktur resistivitas bawah permukaan secara 3D | 3D U-Net + Generator Model Random Walk + ModEM | Kurva konvergensi pelatihan (RMSE) dan irisan model resistivitas 3D |
| 5 | PINN Eikonal Tomography (Chen et al., 2022) | Pemetaan kecepatan gelombang permukaan berbasis fisika | pinnET (Dual DNN $N_\tau, N_c$ + Residual PDE Eikonal) | Peta kecepatan fase checkerboard dan peta ketidakpastian lokal |

---

## 3. Panduan Menjalankan Notebook (Geofisika_Padat_5_Metode.ipynb)

### A. Persyaratan Sistem & Instalasi
1. Lingkungan Eksekusi: Buka file Geofisika_Padat_5_Metode.ipynb di VS Code, Jupyter Notebook, JupyterLab, atau Google Colab.
2. Instalasi Pustaka Dasar: Pastikan paket ilmiah standar sudah terpasang sebelum menjalankan cell:
   ```bash
   pip install numpy scipy pandas matplotlib scikit-learn
   ```
3. Dukungan PyTorch (Opsional untuk Modul 5 — PINN):
   - Jika PyTorch tersedia (`pip install torch`), modul PINN akan menjalankan pelatihan jaringan saraf berbasis automatic differentiation.
   - Jika PyTorch tidak terpasang atau perangkat tidak memiliki GPU, cell kode sudah dirancang agar tetap aman dilewati atau menggunakan fallback numerik tanpa menghentikan cell lainnya.

### B. Alur & Isi Setiap Modul dalam Notebook
Jalankan cell secara berurutan dari atas ke bawah (Run All). Setiap modul menghasilkan visualisasi kunci yang merepresentasikan gambar utama pada paper aslinya:
- Modul 1 (Münchmeyer et al., 2022): Simulasi evaluasi deteksi dan distribusi residual picking (membandingkan sebaran simetris deep learning vs keterlambatan picker klasik).
- Modul 2 (Lim et al., 2025): Simulasi rekaman 24 geofon lubang bor frekuensi tinggi (2000 Hz), penentuan waktu tiba P/S, serta garis regresi norma-$L_1$ (LinMEF) untuk memisahkan gempa target dari sinyal gangguan (tube waves dan zig-zag).
- Modul 3 (Beaucé et al., 2024): Simulasi penumpukan sinyal (shift-and-stack) berbasis probabilitas PhaseNet, deteksi korelasi silang harian ($CC(t)$) di atas ambang $8 \times \text{rms}$, serta perbandingan kelengkapan katalog ($M_c$ dan b-value).
- Modul 4 (Liu et al., 2024): Pembuatan blok resistivitas 3D sintetis acak (Random Walk), simulasi pelatihan model pengganti (surrogate), uji ketahanan terhadap noise (0%, 5%, 10%), serta visualisasi penampang anomali konduktif.
- Modul 5 (Chen et al., 2022): Simulasi rekonstruksi permukaan waktu tempuh dan peta kecepatan fase menggunakan uji resolusi papan catur (checkerboard test $8 \times 8$) dengan kendala persamaan Eikonal ($|\nabla \tau|^2 = 1/c^2$).

---

## 4. Panduan Penggantian Data Sintetis ke Data Observasi

Apabila proyek ini dilanjutkan menggunakan data lapangan asli dari laboratorium, lakukan penyesuaian pada masing-masing modul di dalam Geofisika_Padat_5_Metode.ipynb:

1. Paper 1 (SeisBench):
   - Ganti generator data sintetis dengan dataset format SeisBench atau file miniSEED/SAC lokal.
   - Sediakan tabel label pick referensi (`trace_p_arrival_sample`, `trace_s_arrival_sample`), pastikan sampling rate diseragamkan ke 100 Hz (atau 20–40 Hz untuk data teleseismik), dan sesuaikan toleransi matching waktu tiba.
2. Paper 2 (LinMEF Borehole):
   - Muat data waveform lubang bor asli (format SEG-Y atau miniSEED) yang sudah dikoreksi metadata koordinat kedalaman geofon dan sampling rate (2000 Hz).
   - Pastikan rotasi komponen (E, N, Z) dan filter Butterworth high-pass 50 Hz sudah diterapkan sebelum memasukkan data ke model pretrained, serta kalibrasi ulang batas slowness sesuai kecepatan gelombang-P formasi batuan setempat.
3. Paper 3 (BPMF):
   - Siapkan rekaman kontinu multistasiun (minimal 3 komponen), file koordinat stasiun, model kecepatan 1D/3D wilayah kajian untuk menghitung tabel waktu tempuh (PyKonal), serta katalog template awal.
4. Paper 4 (3D U-Net MT):
   - Siapkan pasangan file respons tensor impedansi MT ($Z_{xx}, Z_{xy}, Z_{yx}, Z_{yy}$) dalam format EDI/ModEM beserta model resistivitas 3D pasangannya.
   - Terapkan normalisasi Z-score yang identik dengan tahap pelatihan, dan ganti model surrogate pada notebook dengan arsitektur penuh 3D U-Net berbasis PyTorch/TensorFlow di lingkungan GPU.
5. Paper 5 (pinnET):
   - Siapkan file koordinat pasangan sumber–stasiun, data waktu tempuh (travel-time) gelombang permukaan pada periode target, dan atur batas domain spasial serta bobot loss fisika ($\epsilon_e$) sesuai skala wilayah kajian.

---

## 5. Troubleshooting Umum & Batasan Penting

### Antisipasi Masalah Teknis (Troubleshooting)
- Error ModuleNotFoundError: Jalankan perintah `pip install` pada bagian 3A, lalu restart kernel Jupyter/VS Code sebelum menjalankan ulang cell.
- Grafik tidak muncul / bertumpuk: Pastikan magic command `%matplotlib inline` aktif di bagian atas notebook dan `plt.tight_layout()` dipanggil di setiap gambar.
- Keterbatasan Memori (RAM): Jika memperbesar ukuran grid 3D (Modul 3, 4, atau 5) pada laptop standar, kurangi resolusi grid atau jumlah iterasi epoch agar tidak terjadi Out of Memory.

### Batasan Kejujuran Ilmiah (Disclaimer)
- Sifat Demonstratif: Notebook Geofisika_Padat_5_Metode.ipynb dirancang untuk menjelaskan alur logika dan prinsip matematis setiap metode menggunakan data sintetis skala kecil, sehingga tidak memuat data lapangan asli maupun bobot pretrained dari penulis paper.
- Penyederhanaan Arsitektur: Pada metode inversi MT 3D (Paper 4), kode menggunakan pendekatan surrogate sintetis sederhana karena pelatihan 3D U-Net penuh memerlukan 15.000 model 3D dan waktu komputasi GPU puluhan jam.
- Aturan Presentasi: Hasil grafik dari simulasi notebook harus dijelaskan sebagai hasil demonstrasi/replikasi alur metode, dan tidak boleh diklaim sebagai hasil eksperimen lapangan asli dari kelima penulis paper.

---

## 6. Rekomendasi Langkah Pengembangan Selanjutnya

1. Tahap Presentasi (PPT): Gunakan ringkasan pada Paper_Note.md sebagai landasan teori dan tampilkan grafik hasil eksekusi Geofisika_Padat_5_Metode.ipynb sebagai bukti implementasi alur kerja metode.
2. Tahap Uji Coba Data Lokal: Pilih satu atau dua metode yang paling relevan dengan ketersediaan data di Laboratorium Geofisika Padat (misalnya modul SeisBench untuk data seismik lokal atau pinnET untuk tomografi) guna diuji menggunakan data observasi riil.

---

## 7. Referensi Utama

1. Münchmeyer, J., Woollam, J., Rietbrock, A., Tilmann, F., Lange, D., Bornstein, T., Diehl, T., Giunchi, C., Haslinger, F., Jozinović, D., Michelini, A., Saul, J., & Soto, H. (2022). Which Picker Fits My Data? A Quantitative Evaluation of Deep Learning Based Seismic Pickers. Journal of Geophysical Research: Solid Earth, 127(1), e2021JB023499. https://doi.org/10.1029/2021JB023499
2. Lim, C. S. Y., Lapins, S., Segou, M., Werner, M. J., Baptie, B., & Kendall, J. M. (2025). Deep learning phase pickers: how well can existing models detect hydraulic-fracturing induced microseismicity from a borehole array? Geophysical Journal International, 240(1), 535–549. https://doi.org/10.1093/gji/ggae386
3. Beaucé, E., Frank, W. B., Seydoux, L., Poli, P., Groebner, N., van der Hilst, R. D., & Campillo, M. (2024). BPMF: A Backprojection and Matched-Filtering Workflow for Automated Earthquake Detection and Location. Seismological Research Letters, 95(2A), 1030–1042. https://doi.org/10.1785/0220230230
4. Liu, X., Craven, J. A., Tschirhart, V., & Grasselli, G. (2024). Estimating Three-Dimensional Resistivity Distribution with Magnetotelluric Data and a Deep Learning Algorithm. Remote Sensing, 16(18), 3400. https://doi.org/10.3390/rs16183400
5. Chen, Y., de Ridder, S. A. L., Rost, S., Guo, Z., Wu, X., & Chen, Y. (2022). Eikonal Tomography With Physics-Informed Neural Networks: Rayleigh Wave Phase Velocity in the Northeastern Margin of the Tibetan Plateau. Geophysical Research Letters, 49(21), e2022GL099053. https://doi.org/10.1029/2022GL099053