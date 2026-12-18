# Paper Note — Ringkasan 5 Paper Peminatan Laboratorium Geofisika Padat

## Identitas Catatan
- Cakupan: Lima makalah rujukan utama bidang Seismologi dan Elektromagnetik.
- Tujuan: Merangkum masalah utama, alur metode, serta temuan kuantitatif kunci dari masing-masing paper sebagai acuan pengerjaan proyek dan pengembangan kode.

---

## Ringkasan Literatur

### 1. Benchmark Model Deep Learning untuk Phase Picking (SeisBench)
- Judul: Which Picker Fits My Data? A Quantitative Evaluation of Deep Learning Based Seismic Pickers
- Penulis & Jurnal: Münchmeyer et al. (2022) — JGR: Solid Earth (DOI: 10.1029/2021JB023499)
- Masalah yang Diselesaikan: Model deep learning (DL) untuk deteksi gempa umumnya dilatih pada satu jenis dataset saja dengan aturan evaluasi berbeda, sehingga sulit dibandingkan secara adil maupun dipindahkan ke wilayah lain (cross-domain).
- Alur Metode:
  - Menguji 6 model DL (PhaseNet, EQTransformer, GPD, CRED, BasicPhaseAE, DPP) dan 1 metode klasik (Baer-Kradolfer) pada 8 dataset global (6 lokal/regional seperti STEAD & INSTANCE; 2 teleseismik: GEOFON & NEIC) di framework SeisBench pada sampling rate 100 Hz.
  - Mengevaluasi tiga tugas utama: deteksi kejadian (event detection), pemisahan gelombang P vs S (phase identification), dan ketepatan waktu tiba (onset picking).
- Temuan Utama:
  - Performa Wilayah Asal (In-Domain): PhaseNet unggul dalam deteksi (AUC 0.977) dan akurasi waktu tiba P regional (MAE 0.05–0.20 s), diikuti EQTransformer (AUC 0.964, skor pemisahan fase P/S tertinggi MCC 0.95). Metode klasik jauh tertinggal saat rasio sinyal terhadap noise (SNR) rendah.
  - Transfer Lintas-Wilayah (Cross-Domain): Model regional dapat dipindahkan ke wilayah regional lain dengan baik (AUC PhaseNet 0.954), terutama jika dilatih memakai dataset besar dan beragam (INSTANCE & STEAD). Namun, model regional gagal saat langsung diterapkan ke gempa jarak jauh/teleseismik (AUC < 0.77) akibat perbedaan frekuensi—masalah ini teratasi dengan menurunkan sampling rate data uji ke 20–40 Hz (AUC GPD naik hingga 0.908).
  - Kecepatan: Pemrosesan data 24 jam (100 Hz) di GPU hanya memakan waktu ~1 detik pada PhaseNet dan EQTransformer, sedangkan GPD butuh 29 detik.

---

### 2. Deteksi Mikroseismisitas Lubang Bor & Filter Moveout (LinMEF)
- Judul: Deep learning phase pickers: how well can existing models detect hydraulic-fracturing induced microseismicity from a borehole array?
- Penulis & Jurnal: Lim et al. (2025) — Geophysical Journal International (DOI: 10.1093/gji/ggae386)
- Masalah yang Diselesaikan: Model phase picker standar (100 Hz permukaan) belum teruji jika langsung dipakai tanpa pelatihan ulang (off-the-shelf) pada data gempa mikro frekuensi tinggi (2000 Hz) dari sensor di dalam lubang bor (borehole array).
- Alur Metode:
  - Menguji PhaseNet, U-GPD, GPD, dan EQTransformer pada data rekahan hidrolik di sumur Preston New Road, Inggris (24 geofon lubang bor, magnitudo $M_w$ -2.8 hingga 1.1) dibandingkan katalog pembanding CMM (38.452 kejadian).
  - Melakukan rotasi komponen sensor (E, N, Z), filter high-pass 50 Hz, penentuan lokasi via NonLinLoc, serta mengusulkan LinMEF (Linear Moveout Event Filter)—yakni regresi garis lurus norma-$L_1$ terhadap waktu tiba versus kedalaman sensor untuk menyaring sinyal sesuai kecepatan gelombang P batuan serpih ($V_p \approx 4700\text{ m/s}$).
- Temuan Utama:
  - Kinerja Deteksi: PhaseNet meraih skor F1 tertinggi (0.96), menangkap kembali 94.6% katalog lama sekaligus menemukan 15.835 kejadian baru (+41.2%, total >52.000 gempa).
  - Efektivitas Filter LinMEF: Hampir separuh (44.4%) deteksi mentah PhaseNet ternyata sinyal gangguan (seperti zig-zag permukaan 34.8% dan tube waves 2.8%). LinMEF berhasil membuang 93.7% sinyal gangguan tersebut hingga kontaminasi tersisa hanya 2.8%.
  - Saat Kejadian Sangat Padat: Ketika laju injeksi tinggi dan gempa terjadi beruntun, U-GPD mengungguli PhaseNet (recall 99.5% vs 91.6%) karena jendela analisisnya jauh lebih pendek (0.2 detik vs 1.5 detik) dan berjalan 12,75x lebih cepat dari real-time.

---

### 3. Deteksi & Relokasi Gempa Otomatis (BPMF)
- Judul: BPMF: A Backprojection and Matched-Filtering Workflow for Automated Earthquake Detection and Location
- Penulis & Jurnal: Beaucé et al. (2024) — Seismological Research Letters (DOI: 10.1785/0220230230)
- Masalah yang Diselesaikan: Katalog gempa standar sering melewatkan gempa-gempa kecil karena sinyalnya tenggelam dalam noise. Dibutuhkan alur kerja otomatis yang menggabungkan metode berbasis fisika dan machine learning untuk membangun katalog lengkap dari rekaman panjang.
- Alur Metode:
  - Tahap 1 (Backprojection): Mengubah rekaman kontinu (1–12 Hz, 50 Hz) menjadi kurva probabilitas P dan S via PhaseNet, menumpuk sinyal pada grid 3D (PyKonal & Beampower) untuk membentuk katalog awal, lalu melokasinya dengan NonLinLoc.
  - Tahap 2 (Matched Filtering): Memilih gempa terbaik sebagai template (8 detik) untuk memindai seluruh rekaman memakai korelasi silang berbasis GPU (Fast Matched Filter, ambang $8 \times \text{rms}$), dilanjutkan relokasi presisi dengan HypoDD.
  - Diterapkan pada data 8 stasiun selama ~10,5 tahun (2009–2019) menjelang gempa besar Ridgecrest ($M_w$ 6.4 & 7.1) di California.
- Temuan Utama:
  - Lonjakan Jumlah Gempa: Tahap awal mendeteksi 44.717 kejadian (13.594 dijadikan template). Setelah pemindaian matched filtering, katalog akhir BPMF memuat 151.229 gempa—meningkat 39x dibanding katalog resmi SCSN (3.863 gempa) dan 13x dibanding katalog template matching terdahulu QTM (9.403 gempa).
  - Peningkatan Resolusi Struktur Sesar: Ambang magnitudo kelengkapan turun drastis ke $M_c = -0.34$ (dengan b-value $0.96 \pm 0.006$), dan hasil relokasi HypoDD menajamkan sebaran titik gempa hingga mengungkap jalur sesar aktif berarah timur laut–barat daya (NE–SW) yang sebelumnya tidak terlihat.

---

### 4. Inversi Magnetotelurik (MT) 3D dengan 3D U-Net
- Judul: Estimating Three-Dimensional Resistivity Distribution with Magnetotelluric Data and a Deep Learning Algorithm
- Penulis & Jurnal: Liu et al. (2024) — Remote Sensing (DOI: 10.3390/rs16183400)
- Masalah yang Diselesaikan: Inversi magnetotelurik (MT) 3D konvensional membutuhkan iterasi berulang yang sangat lambat, bergantung pada tebakan model awal, dan sering menghasilkan solusi yang tidak unik.
- Alur Metode:
  - Membuat 15.000 model bumi sintetik 3D ($17 \times 17 \times 25$ sel) memakai generator Random Walk (rentang resistivitas $1 - 1000\,\Omega\text{m}$) dan menghitung respons impedansi MT pada 32 frekuensi ($0.001 - 100\text{ Hz}$) menggunakan ModEM.
  - Melatih jaringan 3D U-Net (4 tingkat encoder-decoder, konvolusi $3 \times 3 \times 3$, blok residual, dropout 0.3) dengan loss RMSE dan optimizer Adam (learning rate $5 \times 10^{-5}$).
  - Diuji pada model sintetik standar, data dengan tambahan noise (0%–10%), dan data lapangan 35 stasiun di kawasan geotermal Mount Meager, Kanada.
- Temuan Utama:
  - Ketahanan terhadap Noise: Pada data sintetik, 3D U-Net merekonstruksi geometri dan kedalaman anomali konduktor maupun resistor dengan sangat stabil, baik tanpa noise (RMSE = 0.0420, $R^2 = 0.899$) maupun saat diberi noise 10% (RMSE = 0.0438, $R^2 = 0.893$).
  - Validasi Lapangan: Meski proses pelatihan memakan waktu ~40 jam pada GPU, prediksi inversi berjalan instan dan berhasil mencitrakan zona konduktif dangkal (sistem hidrotermal) serta zona konduktif dalam pada 5.0–8.0 km (tubuh magma), selaras dengan hasil inversi iteratif ModEM.

---

### 5. Tomografi Eikonal Berbasis Fisika (pinnET)
- Judul: Eikonal Tomography With Physics-Informed Neural Networks: Rayleigh Wave Phase Velocity in the Northeastern Margin of the Tibetan Plateau
- Penulis & Jurnal: Chen et al. (2022) — Geophysical Research Letters (DOI: 10.1029/2022GL099053)
- Masalah yang Diselesaikan: Tomografi Eikonal klasik memakai interpolasi matematis biasa (seperti spline) untuk memetakan waktu tempuh gelombang antar-stasiun, sehingga sering meratakan anomali secara artifisial atau menimbulkan distorsi di tepi jaringan sensor.
- Alur Metode:
  - Memperkenalkan pinnET (PINN Eikonal Tomography) menggunakan dua jaringan saraf terpisah (pustaka SciAnn): $N_\tau$ (10 layer x 20 neuron) untuk waktu tempuh dan $N_c$ (10 layer x 5 neuron) untuk kecepatan fase lokal.
  - Memasukkan residual persamaan fisika Eikonal ($|\nabla N_\tau|^2 - 1/N_c^2$) langsung ke dalam loss function pelatihan.
  - Diuji pada data gelombang Rayleigh periode 25 detik dari 676 stasiun ChinArray II di Tibet, namun hanya memakai 10 stasiun sebagai sumber (dibandingkan seluruh 676 sumber pada cara konvensional).
- Temuan Utama:
  - Resolusi & Akurasi: Uji checkerboard ($8 \times 8$ anomali, variasi $\pm 2\%$) membuktikan pinnET mampu memulihkan bentuk anomali bawah permukaan dengan tajam meski terdapat noise.
  - Efisiensi Sumber Data: Peta kecepatan fase yang dihasilkan hanya dari 10 sumber memiliki selisih sangat kecil ($\pm 0.1\text{ km/s}$) dibanding metode konvensional berbasis 676 sumber, berhasil memetakan zona kecepatan rendah (Songpan-Ganzi, Qilian, Qinling Barat) tanpa distorsi tepi, dengan ketidakpastian di bawah $0.02\text{ km/s}$.

---

## Catatan Keterkaitan dengan Implementasi Kode
- Kelima ringkasan di atas menjadi dasar konseptual untuk demonstrasi komputasi di dalam notebook tugas (Geofisika_Padat_5_Metode.ipynb).
- Angka performa dan arsitektur di atas merujuk pada eksperimen penuh penulis menggunakan dataset observasi skala besar dan komputasi GPU, sedangkan notebook tugas berfokus pada simulasi alur kerja metode menggunakan data sintetis/skala kecil.