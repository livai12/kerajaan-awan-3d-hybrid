# ☁️ Kerajaan Awan 3D — Hybrid Metaheuristic Comparison (`BFO-VNS` vs `PSO-MinMin`)

**Laboratorium Perbandingan & Sintesis Hibrida untuk Penjadwalan Tugas Cloud Computing (WebGL 3D Interactive Presentation)**

Repositori ini merupakan edisi khusus penugasan **Perbandingan Algoritma Hybrid Metaheuristic** (*Hybrid Metaheuristic Comparison*), membandingkan secara menyeluruh **Hybrid 1: Memetic `BFO-VNS` (Pola D — Low-Level Relay Hybrid)** dan **Hybrid 2: `PSO-MinMin` (Pola B — High-Level Relay Hybrid)** pada kasus *Heterogeneous Cloud Task Scheduling* (minimasi Makespan, keseimbangan beban / *Degree of Imbalance*, dan utilisasi VM).

> **Catatan Pemisahan Repositori:**
> - **Presentasi 1 (Metaheuristik):** [`livai12/kerajaan-awan-3d`](https://github.com/livai12/kerajaan-awan-3d) · [`https://livai12.github.io/kerajaan-awan-3d/`](https://livai12.github.io/kerajaan-awan-3d/)
> - **Presentasi 2 (Hybrid Comparison — Repo Ini):** [`livai12/kerajaan-awan-3d-hybrid`](https://github.com/livai12/kerajaan-awan-3d-hybrid) · [`https://livai12.github.io/kerajaan-awan-3d-hybrid/`](https://livai12.github.io/kerajaan-awan-3d-hybrid/)

---

## 👥 Identitas Kelompok 1 & Data Spreadsheet

| No | NRP | Nama Anggota | Algoritma (Kategori: **Hybrid**) | GitHub Pages | GitHub Repo |
| :-: | :--- | :--- | :--- | :--- | :--- |
| 1 | `5027241005` | Nadia Kirana Afifah Prahandita | **Hybrid (`BFO-VNS` & `PSO-MinMin`)** | https://livai12.github.io/kerajaan-awan-3d-hybrid/ | https://github.com/livai12/kerajaan-awan-3d-hybrid |
| 2 | `5027241094` | Nadia Fauziazahra Kusumastuti | | | |
| 3 | `5027241108` | Naufal Ardhana | | | |
| 4 | `5027241078` | Naila Raniyah Hanan | | | |
| 5 | `5027241057` | Ananda Fitri Wibowo | | | |

---

## 🔬 Perbandingan Teknis Komprehensif: `Memetic BFO-VNS` vs `PSO-MinMin`

Bagian ini merangkum analisis teknis dari seluruh aspek arsitektur, formulasi matematis, kompleksitas komputasi, sensitivitas parameter, perilaku konvergensi, hingga hasil uji empiris langsung dari modul [`src/engine-hybrid-memetic.js`](src/engine-hybrid-memetic.js), [`src/engine-hybrid-pso-minmin.js`](src/engine-hybrid-pso-minmin.js), [`src/problem.js`](src/problem.js), dan [`src/benchmark-ablation.js`](src/benchmark-ablation.js).

### 1. Taksonomi & Arsitektur Hibridisasi (Taksonomi Talbi 2002 / 2009)

| Aspek Arsitektur | **Hybrid 1: Memetic `BFO-VNS`** (`MemeticBFOVNSEngine`) | **Hybrid 2: `PSO-MinMin`** (`PSOMinMinEngine`) |
| :--- | :--- | :--- |
| **Klasifikasi Talbi** | **LRH (Low-Level Relay Hybrid)** / **Pola D (Memetic)** | **HRH (High-Level Relay Hybrid)** / **Pola B (Heuristic-Seeded)** |
| **Komponen Pembentuk** | **Metaheuristik Global (BFO)** + **Metaheuristik Lokal (VNS)** | **Heuristik Deterministik (Min-Min / Max-Min)** $\to$ **Metaheuristik Swarm (PSO)** |
| **Arah Aliran Data** | Siklik berulang setiap generasi: Global *Chemotaxis* $\to$ *Elite VNS Local Descent* $\to$ Reproduksi/Dispersi | Sekuensial satu arah di fase awal (*one-shot seeding* saat `reset()`), lalu iterasi murni PSO |
| **Level Integrasi** | **Low-Level**: VNS langsung memodifikasi individu elit di dalam loop evolusi BFO | **High-Level**: Min-Min/Max-Min berjalan terpisah sebagai pembangkit partikel awal sebelum PSO mulai |
| **Koordinasi Agen** | *Selfish swarm* + seleksi reproduksi 50% terburuk diganti 50% terbaik | Kognitif ($pBest$) + Sosial ($gBest$) di seluruh partikel |

---

### 2. Representasi Solusi, Encoding & Pemetaan Ruang Pencarian

| Aspek Representasi | **Memetic `BFO-VNS`** | **`PSO-MinMin`** |
| :--- | :--- | :--- |
| **Tipe Ruang Solusi** | **Diskrit langsung**: vektor bilangan bulat $x \in \{0, 1, \dots, m-1\}^n$ | **Dual (Kontinu + Diskrit)**: posisi kontinu $x \in \mathbb{R}^n$, kecepatan $v \in [-v_{\max}, v_{\max}]^n$, dipetakan ke $x_{\text{disc}} = \text{clamp}(\text{round}(x), 0, m-1)$ |
| **Risiko Hilangnya Informasi (*Discretization Loss*)** | **Tidak ada (0%)** — setiap perpindahan langsung mengubah penugasan task ke VM secara eksak | **Ada** — operasi penjumlahan kecepatan kontinu diikuti `Math.round()` bisa menyebabkan stagnasi bila langkah kecil tidak melewati ambang `0.5` |
| **Keselarasan Struktur Masalah** | Alami untuk masalah kombinatorial diskrit (task $\to$ VM bersifat kategorikal, bukan ordinal) | Mengasumsikan indeks VM berurutan kontinu (`VM 0, 1, 2`), padahal secara semantik VM tidak selalu berjarak linear |

---

### 3. Mekanisme Eksplorasi (*Diversification*) vs Eksploitasi (*Intensification*)

| Mekanisme | **Memetic `BFO-VNS`** | **`PSO-MinMin`** |
| :--- | :--- | :--- |
| **Eksplorasi Global** | 1. **Tumble BFO**: mutasi acak 1 task ke VM lain pada tiap bakteri<br>2. **VNS Shaking bertingkat ($k=1 \dots k_{\max}$)**: mengguncang $k$ task secara acak dari VM terpadat ke VM lain<br>3. **Eliminasi-Dispersi ($P_{ed} = 0.2$ tiap 3 generasi)**: reset bakteri acak untuk keluar dari jebakan lokal | 1. **Perturbed Seeds + Random Swarm**: 40% partikel diinisialisasi acak murni, sisanya mutasi ringan Min-Min<br>2. **Stokastik Sosial**: koefisien acak $r_1, r_2 \sim U(0,1)$ dalam pembaruan kecepatan |
| **Eksploitasi Lokal** | 1. **Swim BFO (`maxSwimSteps = 2`)**: meneruskan perpindahan task ke VM yang terbukti menurunkan Makespan<br>2. **Bottleneck First-Improvement Descent**: memindahkan task spesifik dari **VM tersibuk (*busiest VM*)** ke **VM paling luang (*idlest VM*)** | Tarikan inersia $\omega = 0.72$, memori personal ($c_1 = 1.49$ menuju $pBest$), dan tarikan global ($c_2 = 1.49$ menuju $gBest$) |
| **Kelebihan Mekanisme** | **Domain-aware**: VNS tahu persis VM mana yang menjadi *bottleneck* sehingga pencarian lokal fokus tepat sasaran | **Konvergensi awal ekstrem cepat**: langsung berada di cekungan solusi bagus sejak `NFE = 1–2` berkat Min-Min & Max-Min |
| **Titik Lemah Mekanisme** | Jika *cold-start* tanpa seed bagus, fase awal `BFO` sempat menghabiskan NFE untuk memperbaiki solusi acak | Jika seluruh swarm terlalu cepat tertarik ke $gBest$ awal dari Min-Min (*premature convergence*), sulit keluar tanpa operator mutasi lokal |

---

### 4. Strategi Inisialisasi (*Cold-Start* vs *Warm-Start*)

- **`Memetic BFO-VNS`**: Pada default benchmark (`reset()`), seluruh $S = 6$ bakteri diinisialisasi **acak seragam** (mendukung injeksi seed opsional pada `i = 0`). Mengandalkan ketahanan VNS + Reproduksi BFO untuk menurunkan Makespan dari kondisi acak.
- **`PSO-MinMin`**: Menerapkan **Multi-Heuristic Warm-Start**:
  - Partikel `0`: Solusi deterministik **Min-Min** (`scheduleMinMin` — memprioritaskan task dengan completion time terkecil).
  - Partikel `1`: Solusi deterministik **Max-Min** (`scheduleMaxMin` — menempatkan task terberat lebih awal ke VM tercepat).
  - Partikel `2 .. ⌊0.6P⌋-1`: *Perturbed Min-Min* (mutasi 1–2 task dari seed Min-Min).
  - Partikel sisanya (`40%`): Inisialisasi acak murni untuk menjaga keragaman kawanan.

---

### 5. Kompleksitas Komputasi & Penggunaan Memori

Misalkan $n = |\text{tasks}|$, $m = |\text{VMs}|$, $P$ = ukuran populasi/swarm, $E = \text{maxNFE}$, dan $T_{\text{eval}} = O(n + m)$ untuk evaluasi Makespan (`calculateMakespan`).

| Metrik Kompleksitas | **Memetic `BFO-VNS`** | **`PSO-MinMin`** |
| :--- | :--- | :--- |
| **Waktu Inisialisasi** | $O(P \cdot n)$ | $O(n^2 \cdot m + P \cdot n)$ *(karena loop seleksi kuadratik Min-Min & Max-Min)* |
| **Biaya per Iterasi** | $O(P \cdot T_{\text{eval}} + e_{\text{elite}} \cdot n \cdot T_{\text{eval}})$ | $O(P \cdot (n + T_{\text{eval}}))$ *(pembaruan $v$ dan $x$ di seluruh $n$ dimensi untuk $P$ partikel)* |
| **Konsumsi Memori** | $O(P \cdot n)$ *(hanya menyimpan vektor diskrit & health per bakteri)* | $O(4 \cdot P \cdot n) \approx O(P \cdot n)$ *(menyimpan `position`, `velocity`, `discreteSolution`, dan `pBestSolution` per partikel)* |
| **Alokasi NFE per Langkah** | Dinamis per step (Tumble + Swim + VNS Descent + Dispersi) hingga tepat menyentuh `maxNFE = 600` | Tetap `P = 10` evaluasi per iterasi PSO ($\approx 59$ iterasi penuh pada anggaran `600 NFE`) |

---

### 6. Parameter & Sensitivitas Konfigurasi

| Parameter Implementasi | **Memetic `BFO-VNS`** (`src/engine-hybrid-memetic.js`) | **`PSO-MinMin`** (`src/engine-hybrid-pso-minmin.js`) |
| :--- | :--- | :--- |
| **Ukuran Populasi** | `populationSize = 6` bakteri | `numParticles = 10` partikel |
| **Hyperparameter Inti** | `maxSwimSteps = 2`, `eliminationProb = 0.2`, `kMax = 3`, `vnsInterval = 1` | `omega = 0.72`, `c1 = 1.49`, `c2 = 1.49`, `vMax = (m - 1) * 0.5` |
| **Sensitivitas Parameter** | Moderat — `kMax` dan `eliminationProb` menjaga keseimbangan *escape* vs kestabilan; `vnsInterval = 1` menjamin intensifikasi konsisten | Tinggi pada rasio ($\omega, c_1, c_2$) dan `vMax` — jika $\omega$ terlalu besar partikel berosilasi melewati batas VM; jika terlalu kecil langsung terjebak di $gBest$ seed |

---

### 7. Formulasi Matematis Objektif & Metrik Evaluasi ([`src/problem.js`](src/problem.js))

Kedua algoritma dievaluasi pada fungsi objektif dan metrik kualitas yang identik di bawah **paritas ketat `maxNFE = 600`**:

1. **Waktu Eksekusi VM (`loads`):** $L_j = \sum_{i : \text{sol}[i] = j} \frac{\text{length}_i}{\text{speed}_j}$
2. **Makespan ($C_{\max}$):** $C_{\max} = \max_{j=1..m} L_j$ *(fungsi objektif utama yang diminimalkan)*
3. **Batas Bawah Teoretis Ideal ($LB_{\text{ideal}}$):** $LB_{\text{ideal}} = \frac{\sum_{i=1}^{n} \text{length}_i}{\sum_{j=1}^{m} \text{speed}_j}$
4. **Degree of Imbalance (DI):** $\text{DI} = \frac{\max_j L_j - \min_j L_j}{\bar{L}}$ *(makin mendekati `0` makin seimbang)*
5. **Average Resource Utilization (ARU %):** $\text{ARU} = \frac{\sum_{j=1}^{m} L_j}{m \cdot C_{\max}} \times 100\%$ *(makin mendekati `100%` makin optimal)*

---

### 8. Validasi Empiris: Hasil Benchmark Studi Ablasi (`30× Run`, Paritas `600 NFE`)

Pengujian dijalankan langsung menggunakan [`src/benchmark-ablation.js`](src/benchmark-ablation.js) (`30` run independen per algoritma metaheuristik, `maxNFE = 600`) pada dua skala beban kerja heterogen:

#### A. Skenario Standar: `12 Task × 3 VM` (`LB_ideal = 103.33`)
| Algoritma | Kategori / Pola | Makespan Best | Makespan Mean ± Std Dev | Degree of Imbalance (DI) | ARU (%) | Waktu Komputasi |
| :--- | :--- | :---: | :---: | :---: | :---: | :---: |
| **Min-Min** | Baseline Heuristik | `116.50` | `116.50 ± 0.00` | `0.389` | `85.0%` | `0.58 ms` |
| **VNS Murni** | Trajectory Metaheuristic | `103.50` | `104.18 ± 0.55` | `0.019` | `99.1%` | `1.84 ms` |
| **BFO Murni** | Swarm Metaheuristic | `104.00` | `109.65 ± 4.45` | `0.150` | `93.9%` | `1.13 ms` |
| **Hybrid 2: `PSO-MinMin`** | **Pola B (HRH)** | `104.00` | **`104.78 ± 0.36`** | **`0.027`** | **`98.3%`** | `2.33 ms` |
| **Hybrid 1: `Memetic BFO-VNS`** | **Pola D (LRH)** | `104.00` | `105.32 ± 1.27` | `0.046` | `98.0%` | **`1.03 ms`** |

- *Welch's t-test*: `Memetic BFO-VNS` vs `BFO Murni` $\to$ **`p = 0.00010`** (peningkatan sangat signifikan); `Memetic BFO-VNS` vs `PSO-MinMin` $\to$ `p = 0.02723`.

#### B. Skenario Skala Menengah: `30 Task × 6 VM` (`LB_ideal = 130.22`)
| Algoritma | Kategori / Pola | Makespan Best | Makespan Mean ± Std Dev | Degree of Imbalance (DI) | ARU (%) | Waktu Komputasi |
| :--- | :--- | :---: | :---: | :---: | :---: | :---: |
| **Min-Min** | Baseline Heuristik | `140.00` | `140.00 ± 0.00` | `0.153` | `93.1%` | `0.06 ms` |
| **VNS Murni** | Trajectory Metaheuristic | `131.00` | `132.84 ± 1.12` | `0.060` | `97.9%` | `3.21 ms` |
| **BFO Murni** | Swarm Metaheuristic | `136.00` | `170.38 ± 20.35` | `0.678` | `78.8%` | `0.68 ms` |
| **Hybrid 2: `PSO-MinMin`** | **Pola B (HRH)** | **`131.50`** | **`131.50 ± 0.00`** | **`0.050`** | **`98.6%`** | `1.24 ms` |
| **Hybrid 1: `Memetic BFO-VNS`** | **Pola D (LRH)** | `132.00` | `133.74 ± 1.34` | `0.069` | `97.2%` | **`1.15 ms`** |

- *Welch's t-test*: `Memetic BFO-VNS` menurunkan rata-rata Makespan `BFO Murni` dari `170.38 → 133.74` (**`-21.5%`**, **`p = 0.00010`**) dan memangkas `DI` dari `0.678 → 0.069`.

#### Kesimpulan Teknis dari Data Empiris
1. **Efek Hibridisasi ($1 + 1 > 2$) Terbukti Nyata:** Pada 30 task × 6 VM, `BFO Murni` runtuh ke `170.38 ± 20.35` akibat ketiadaan local search dan inisialisasi acak; menggabungkannya dengan *Bottleneck VNS* (`Memetic BFO-VNS`) langsung menstabilkan konvergensi menjadi `133.74 ± 1.34` dengan utilisasi naik ke `97.2%`.
2. **`PSO-MinMin` Unggul di Kestabilan & Budget Ketat (`600 NFE`):** Berkat injeksi *Min-Min + Max-Min* pada inisialisasi, `PSO-MinMin` mencapai rata-rata terendah (`104.78` dan `131.50`) serta varians sangat kecil (`Std Dev = 0.00–0.36`), karena tidak membuang NFE awal pada solusi acak.
3. **`Memetic BFO-VNS` Lebih Cepat Eksekusinya & Lebih Adaptif:** Waktu komputasi CPU `Memetic BFO-VNS` lebih singkat (`1.03–1.15 ms` vs `1.24–2.33 ms`) karena tidak perlu memelihara array kecepatan kontinu $v \in \mathbb{R}^n$ di semua partikel, dan operasi *Bottleneck VNS* lebih efektif menyelamatkan kualitas solusi bila kondisi awal buruk atau struktur VM mengalami perubahan beban (*dynamic perturbation*).
4. **Rekomendasi Pemilihan:**
   - Pilih **`PSO-MinMin` (Pola B)** bila prioritas utama adalah *warm-start* deterministik cepat pada batch tugas statis dengan NFE terbatas (`<= 600`).
   - Pilih **`Memetic BFO-VNS` (Pola D)** (atau kombinasikan dengan *seeded initialization* seperti di `HeuristicSeededBFOEngine`) bila butuh eksplorasi diskrit murni, efisiensi CPU loop yang ringan, dan kemampuan perbaikan bottleneck agresif tanpa ketergantungan penuh pada heuristik awal.

---

## 🌟 Fitur Utama Aplikasi WebGL 3D

- **Dual-Mode Switcher (`⚔️ Persaingan` ↔ `⚛️ Reaktor Hibrida`):** Memvisualisasikan kolaborasi Magma-Kocorock (VNS) dan Aqua-Pipimon (BFO) secara real-time di koordinat 3D.
- **Studi Ablasi 30× Run Live (`[A]`):** Menjalankan langsung perbandingan 5 algoritma (`Min-Min`, `VNS`, `BFO`, `PSO-MinMin`, `Memetic BFO-VNS`) di browser dengan uji *Welch's t-test*.
- **Pusat Belajar Edukatif (`[E]`):** 4 tab interaktif mencakup Taksonomi Talbi, 5 Pola Hibridisasi, anatomi Memetic BFO-VNS, dan rubrik tanya-jawab sidang.
- **Cloud Dispatcher Challenge (`[G]`):** Game penjadwalan 10 tugas ke 3 VM heterogen dengan uji tanding AI melawan 5 mesin optimasi termasuk `PSO-MinMin` dan `Memetic BFO-VNS`.
- **Jelajah Kastil 3D POV (`W/A/S/D`, `V` untuk orbit) & Slide Deck 12 Halaman (`presentasi.html`).**

---

## 🚀 Cara Menjalankan

1. **Menggunakan Node Local Server (Direkomendasikan):**
   ```bash
   node server.js
   ```
   Atau klik ganda `run_demo.bat`, lalu buka `http://localhost:3000`.
2. **Buka Langsung Tanpa Server:** Buka `index.html` atau `presentasi.html` langsung di peramban modern (100% aset lokal).

---

## 📚 Referensi Ilmiah Utama
1. **Talbi, E.-G. (2002 / 2009).** *A Taxonomy of Hybrid Metaheuristics*, Journal of Heuristics, 8(5), 541–564.
2. **Silva-Muñoz, M., et al. (2026).** *A hybrid bacterial foraging optimization algorithm for makespan minimization*, International Journal of Industrial Engineering Computations (`DOI: 10.5267/j.ijiec.2026.6.005`).
3. **Mokhtari, H., et al. (2025).** *GA-PSO-MIN: A Hybrid Heuristic Algorithm for Multi-Objective Job Scheduling* (`DOI: 10.70102/afts.2025.1833.022`).
