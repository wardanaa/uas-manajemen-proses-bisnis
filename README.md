# Ujian Akhir Semester Manajemen Proses Bisnis

Nama

```txt
I Made Wardana 
```

NIM

```txt
2482421006
```

Jelaskan apa yang dimaksud Siklus hidup Manajemen Proses Bisnis (BPM Cycle)? Paparkan terkait fase-fase utama dalam BPM Cycle!

```txt
Manajemen Proses Bisnis (BPM Cycle) adalah siklus berkelanjutan untuk mengelola dan meningkatkan proses bisnis dalam suatu organisasi. Fase-fase utamanya (berdasarkan Dumas et al.) adalah:

1. **Process Identification**: Mengidentifikasi proses bisnis yang relevan dan mendefinisikan ruang lingkupnya.
2. **Process Discovery (As-Is)**: Memahami dan memodelkan kondisi proses saat ini.
3. **Process Analysis**: Menganalisis kelemahan dan inefisiensi pada proses saat ini (analisis kualitatif dan kuantitatif).
4. **Process Redesign (To-Be)**: Merancang perbaikan proses untuk mengatasi masalah yang ditemukan.
5. **Process Implementation**: Menerapkan perubahan proses (meliputi aspek teknologi dan organisasi).
6. **Process Monitoring and Controlling**: Memantau kinerja proses baru untuk perbaikan berkelanjutan.
```

Sebutkan, jelaskan, dan berikan contoh tujuh sumber pemborosan pada perusahaan!

```txt
Tujuh sumber pemborosan (7 Wastes - TIMWOOD) dalam konsep Lean adalah:

1. **Transportation**: Perpindahan barang atau material yang tidak perlu antar lokasi.
2. **Inventory**: Persediaan bahan baku, WIP (Work in Process), atau barang jadi yang berlebihan.
3. **Motion**: Gerakan pekerja/mesin yang tidak menambah nilai (misal: mencari alat).
4. **Waiting**: Waktu menganggur karena menunggu material, informasi, atau keputusan.
5. **Over-processing**: Melakukan proses kerja melebihi standar yang dibutuhkan pelanggan.
6. **Over-production**: Memproduksi lebih cepat, lebih awal, atau lebih banyak dari permintaan.
7. **Defects**: Produk cacat yang memerlukan pengerjaan ulang (rework) atau menjadi sampah.
```

Jelaskan arti simbol "O", "X", "+" pada diagram siklus (aliran) proses bisnis dan berikan contoh secara deskriptif ketiga simbol tersebut?

```txt
Simbol-simbol tersebut dalam BPMN (Business Process Model and Notation) diartikan sebagai berikut:

- **Simbol "O" (Event/Start/End)**: Biasanya digambarkan sebagai lingkaran. Menandakan sesuatu yang *terjadi* (bukan pekerjaan yang dilakukan). Contoh: "Pesanan Diterima" (Start Event) atau "Pesanan Selesai" (End Event).
- **Simbol "X" (Exclusive Gateway / XOR)**: Digambarkan sebagai belah ketupat dengan tanda 'X'. Menandakan percabangan di mana *hanya satu* jalur yang bisa dipilih. Contoh: Jika nilai kredit > 100 juta lari ke Manajer, jika < 100 juta lari ke Staff (pilih salah satu).
- **Simbol "+" (Parallel Gateway / AND)**: Digambarkan sebagai belah ketupat dengan tanda '+'. Menandakan percabangan di mana *semua* jalur dijalankan secara bersamaan (paralel). Contoh: Saat pesanan masuk, bagian Gudang menyiapkan barang DAN bagian Keuangan membuat faktur secara bersamaan.
```

Tuliskan formula waktu siklus (cycle time) dari setiap kategori berikut!

```mermaid
flowchart TB

%% 1) SEQUENCE
subgraph S1["1) Sequence"]
direction LR
s1_T1["T1"] --> s1_T2["T2"] --> s1_DOTS["..."] --> s1_TN["TN"]
end

%% 2) XOR (probabilistic choice)
subgraph S2["2) XOR-split / XOR-join (p1..pn)"]
direction LR
x_split{"X"} -->|p1| x_T1["T1"]
x_split -->|p2| x_T2["T2"]
x_split -->|pn| x_TN["TN"]
x_T1 --> x_join{"X"}
x_T2 --> x_join
x_TN --> x_join
x_mid["..."]:::ghost
x_split -.-> x_mid -.-> x_join
end

%% 3) AND (parallel)
subgraph S3["3) AND-split / AND-join (parallel)"]
direction LR
a_split{{"+"}} --> a_T1["T1"]
a_split --> a_T2["T2"]
a_split --> a_TN["TN"]
a_T1 --> a_join{{"+"}}
a_T2 --> a_join
a_TN --> a_join
a_mid["..."]:::ghost
a_split -.-> a_mid -.-> a_join
end

%% 4) LOOP
subgraph S4["4) Loop (repeat r, exit 1-r)"]
direction LR
l_gate{"X"} --> l_T["T"] --> l_dec{"X"}
l_dec -->|1-r| l_end["End"]
l_dec -->|r| l_gate
end

classDef ghost fill:none,stroke:none,color:#888;
```

Jawaban:

```txt
Formula Cycle Time (CT) untuk setiap pola:

1. **Sequence**: $CT = T_1 + T_2 + ... + T_N$ (Jumlahkan semua waktu aktivitas).
2. **XOR (Exclusive Choice)**: $CT = \sum (p_i \times T_i)$ (Rata-rata tertimbang berdasarkan probabilitas setiap jalur).
3. **AND (Parallel)**: $CT = \max(T_1, T_2, ..., T_N)$ (Ambil waktu terlama di antara jalur paralel).
4. **LOOP (Rework)**: $CT = \frac{T}{1-r}$ (Di mana $r$ adalah probabilitas pengulangan/rework).
```

Berapakah total waktu siklus untuk kasus berikut? (sertakan perhitungannya)

```txt
Tidak ada gambar kasus yang diberikan untuk pertanyaan ini. Mohon sertakan diagram prosesnya.
(Asumsi: Jika ini merujuk ke soal teori standar tanpa gambar spesifik di sini, jawabannya tidak dapat dihitung. Namun, jika merujuk ke gambar di bawah, lihat jawaban berikutnya).
```

Berapakah total waktu siklus untuk kasus berikut? (sertakan perhitungannya)

```mermaid
flowchart LR
  start((Application received)) --> g1{X}

  g1 --> c["Check completeness\n(1 hari)"] --> g2{X}

  g2 -->|40% incomplete| g1
  g2 -->|60% complete| g_and{{+}}

  g_and --> cr["Check credit history\n(5 hari)"]
  g_and --> inc["Check income sources\n(2 hari)"]

  cr --> g_andj{{+}}
  inc --> g_andj

  g_andj --> assess["Assess application\n(3 hari)"] --> g3{X}

  g3 -->|30% accepted| offer["Make credit offer\n(2 hari)"] --> g4{X}
  g3 -->|70% declined| reject["Notify rejection\n(1 hari)"] --> g4

  g4 --> end(("Application processed"))
```

```txt
**Perhitungan Cycle Time (CT):**

1.  **Loop "Check Completeness"**:
    - Aktivitas ini berpotensi diulang jika aplikasi "incomplete" (40% atau 0.4).
    - Rumus Loop: $CT_{loop} = \frac{T}{1-r} = \frac{1 \text{ hari}}{1 - 0.4} = \frac{1}{0.6} \approx 1.67 \text{ hari}$.

2.  **Parallel Gate (AND)**:
    - Jalur 1: Check credit history (5 hari).
    - Jalur 2: Check income sources (2 hari).
    - Rumus AND: $\max(5, 2) = 5 \text{ hari}$.

3.  **Assess Application**: Sequence biasa = 3 hari.

4.  **Decision Gate (XOR - hasil akhir)**:
    - Jalur Accept (30%): Make credit offer (2 hari).
    - Jalur Reject (70%): Notify rejection (1 hari).
    - Rumus XOR: $(0.3 \times 2) + (0.7 \times 1) = 0.6 + 0.7 = 1.3 \text{ hari}$.

**Total Cycle Time:**
$CT_{total} = CT_{loop} + CT_{parallel} + CT_{assess} + CT_{decision}$
$CT_{total} = 1.67 + 5 + 3 + 1.3 = 10.97 \text{ hari}$.
```

Sebutkan dan jelaskan empat jenis analisis data!

```txt
Empat jenis analisis data (Gartner Analytic Ascendancy Model):

1. **Descriptive Analysis**: Menjelaskan apa yang terjadi di masa lalu. (Contoh: Rata-rata waktu proses bulan lalu).
2. **Diagnostic Analysis**: Menjelaskan mengapa hal itu terjadi. (Contoh: Mengapa waktu proses bulan lalu lambat? Karena mesin X rusak).
3. **Predictive Analysis**: Memprediksi apa yang akan terjadi di masa depan. (Contoh: Estimasi jumlah order bulan depan berdasarkan tren).
4. **Prescriptive Analysis**: Memberikan rekomendasi tindakan apa yang harus diambil. (Contoh: Sebaiknya tambah stok barang Y sekarang untuk mengantisipasi lonjakan).
```

Jelaskan (berikan contoh) prinsip-prinsip dalam Business Process Reengineering!

```txt
Prinsip-prinsip Business Process Reengineering (BPR) menurut Hammer & Champy:

1. **Organize around outcomes, not tasks**: Fokus pada hasil akhir, bukan pecahan tugas kecil. Satu orang/tim mengerjakan proses dari awal sampai akhir.
2. **Have those who use the output of the process perform the process**: Biarkan user melakukan sendiri prosesnya (self-service) untuk mengurangi hand-off.
3. **Subsume information processing work into the real work**: Integrasikan pengolahan data langsung saat pekerjaan dilakukan, bukan dipisah.
4. **Treat geographically dispersed resources as though they were centralized**: Gunakan IT untuk membuat tim yang tersebar terasa seperti satu unit terpusat.
5. **Link parallel activities instead of integrating their results**: Koordinasikan aktivitas paralel selama proses berjalan, jangan hanya digabung di akhir.
6. **Put the decision point where the work is performed**: Berdayakan karyawan (empowerment) untuk mengambil keputusan sendiri tanpa menunggu atasan.
7. **Capture information once and at the source**: Input data hanya sekali di awal, jangan berulang-ulang.
```

Jelaskan perbedaan antara Transformation Redesign dan Transactional Redesign!

```txt
- **Transformation Redesign (BPR)**: Perubahan radikal dan mendasar. Mengubah struktur proses secara total ("do different things"). Berisiko tinggi namun potensi hasil (ROI) juga tinggi. Biasa dilakukan saat krisis atau butuh lompatan kinerja besar.
- **Transactional Redesign**: Perubahan inkremental/bertahap. Memperbaiki masalah-masalah kecil pada proses yang sudah ada tanpa mengubah struktur utamanya ("do things better"). Risiko rendah, hasil perbaikan lebih kecil tapi konsisten (contoh: Lean/Six Sigma).
```

Sebutkan dan jelaskan komponen dari business process management system (BPMS)!

```txt
Komponen utama Business Process Management System (BPMS):

1. **Process Modeling Tool**: Alat untuk mendesain dan memodelkan alur proses bisnis (misal: BPMN editor).
2. **Process Execution Engine**: Mesin utama yang menjalankan instance proses, mengatur aliran tugas, dan menjaga state proses.
3. **Worklist Handler / Client Application**: Antarmuka bagi pengguna (manusia) untuk menerima, melihat, dan menyelesaikan tugas (tasks).
4. **Administration & Monitoring Tools**: Dashboard untuk memantau kinerja proses (BAM), mengelola user, dan konfigurasi sistem.
```

Jelaskan dan berikan contoh terkait Spektrum Business Process Management Systems!

```txt
Spektrum BPMS berdasarkan fokus utamanya:

1. **Integration-Centric BPMS (System-centric)**: Fokus pada otomatisasi integrasi antar sistem/aplikasi. Minim keterlibatan manusia. Sangat terstruktur. (Contoh: SOA, ESB orchestrations).
2. **Human-Centric BPMS**: Fokus pada interaksi manusia. Mendukung routing tugas, approval, dan form input. Alurnya terstruktur tapi pelakunya manusia.
3. **Document-Centric BPMS**: Fokus pada pergerakan dokumen. Proses didorong oleh aliran dokumen dari satu meja ke meja lain.
4. **Case Management (Adaptive)**: Untuk proses yang tidak terstruktur/dinamis. Alur tidak kaku, user (knowledge worker) menentukan langkah selanjutnya berdasarkan situasi (knowledge-intensive).
```
