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
Siklus hidup Manajemen Proses Bisnis (BPM Cycle) adalah siklus berkelanjutan untuk mengelola dan meningkatkan proses bisnis dalam suatu organisasi. Fase-fase utama dalam BPM Cycle adalah sebagai berikut. Yang pertama adalah Process Identification, yaitu mengidentifikasi proses bisnis yang relevan dan mendefinisikan ruang lingkupnya. Yang kedua adalah Process Discovery (As-Is), yaitu memahami dan memodelkan kondisi proses saat ini. Yang ketiga adalah Process Analysis, yaitu menganalisis kelemahan dan inefisiensi pada proses saat ini, baik dengan analisis kualitatif maupun kuantitatif. Yang keempat adalah Process Redesign (To-Be), yaitu merancang perbaikan proses untuk mengatasi masalah yang ditemukan. Yang kelima adalah Process Implementation, yaitu menerapkan perubahan proses yang meliputi aspek teknologi dan organisasi. Yang terakhir adalah Process Monitoring and Controlling, yaitu memantau kinerja proses baru untuk perbaikan berkelanjutan.
```

Sebutkan, jelaskan, dan berikan contoh tujuh sumber pemborosan pada perusahaan!

```txt
Tujuh sumber pemborosan pada perusahaan adalah sebagai berikut. Yang pertama adalah Transportation, yaitu perpindahan barang atau material yang tidak perlu antar lokasi. Yang kedua adalah Inventory, yaitu persediaan bahan baku, WIP (Work in Process), atau barang jadi yang berlebihan. Yang ketiga adalah Motion, yaitu gerakan pekerja/mesin yang tidak menambah nilai (misal: mencari alat). Yang keempat adalah Waiting, yaitu waktu menganggur karena menunggu material, informasi, atau keputusan. Yang kelima adalah Over-processing, yaitu melakukan proses kerja melebihi standar yang dibutuhkan pelanggan. Yang keenam adalah Over-production, yaitu memproduksi lebih cepat, lebih awal, atau lebih banyak dari permintaan. Yang terakhir adalah Defects, yaitu produk cacat yang memerlukan pengerjaan ulang (rework) atau menjadi sampah.
```

Jelaskan arti simbol "O", "X", "+" pada diagram siklus (aliran) proses bisnis dan berikan contoh secara deskriptif ketiga simbol tersebut?

```txt
Simbol-simbol tersebut dalam BPMN (Business Process Model and Notation) diartikan sebagai berikut. Yang pertama adalah Simbol "O" (Event/Start/End), yaitu biasanya digambarkan sebagai lingkaran. Menandakan sesuatu yang terjadi (bukan pekerjaan yang dilakukan). Contohnya: "Pesanan Diterima" (Start Event) atau "Pesanan Selesai" (End Event). Yang kedua adalah Simbol "X" (Exclusive Gateway / XOR), yaitu digambarkan sebagai belah ketupat dengan tanda 'X'. Menandakan percabangan di mana hanya satu jalur yang bisa dipilih. Contohnya: Jika nilai kredit > 100 juta lari ke Manajer, jika < 100 juta lari ke Staff (pilih salah satu). Yang ketiga adalah Simbol "+" (Parallel Gateway / AND), yaitu digambarkan sebagai belah ketupat dengan tanda '+'. Menandakan percabangan di mana semua jalur dijalankan secara bersamaan (paralel). Contohnya: Saat pesanan masuk, bagian Gudang menyiapkan barang DAN bagian Keuangan membuat faktur secara bersamaan.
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
Formula Cycle Time (CT) untuk setiap pola adalah sebagai berikut.

1. Sequence: $CT = T_1 + T_2 + ... + T_N$ (Jumlahkan semua waktu aktivitas).
2. XOR (Exclusive Choice): $CT = \sum (p_i \times T_i)$ (Rata-rata tertimbang berdasarkan probabilitas setiap jalur).
3. AND (Parallel): $CT = \max(T_1, T_2, ..., T_N)$ (Ambil waktu terlama di antara jalur paralel).
4. LOOP (Rework): $CT = \frac{T}{1-r}$ (Di mana $r$ adalah probabilitas pengulangan/rework).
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

  g4 --> finish((Application processed))
```

```txt
Total waktu siklus untuk kasus tersebut adalah 10.97 hari, atau sekitar 11 hari. Berikut adalah perhitungannya. Pertama, hitung dulu waktu siklus untuk setiap aktivitas. Aktivitas yang pertama adalah "Check Completeness", yaitu aktivitas yang berpotensi diulang jika aplikasi "incomplete" (40% atau 0.4). Karena ini adalah aktivitas yang berpotensi diulang, maka kita perlu menghitung waktu siklusnya dengan menggunakan rumus Loop: $CT_{loop} = \frac{T}{1-r} = \frac{1 \text{ hari}}{1 - 0.4} = \frac{1}{0.6} \approx 1.67 \text{ hari}$. Selanjutnya, hitung waktu siklus untuk aktivitas "Check Credit History" dan "Check Income Sources". Karena ini adalah aktivitas paralel, maka kita perlu menghitung waktu siklusnya dengan menggunakan rumus AND: $CT_{and} = \max(T_1, T_2, ..., T_N) = \max(5, 2) = 5 \text{ hari}$. Aktivitas yang ketiga adalah "Assess Application", yaitu aktivitas single yang berdurasi 3 hari. Sehingga, $CT_{assess} = 3 \text{ hari}$. Aktivitas yang terakhir adalah "Make Credit Offer" dan "Notify Rejection", yaitu aktivitas XOR. Karena ini adalah aktivitas XOR, maka kita perlu menghitung waktu siklusnya dengan menggunakan rumus XOR: $CT_{xor} = \sum (p_i \times T_i) = (0.3 \times 2) + (0.7 \times 1) = 0.6 + 0.7 = 1.3 \text{ hari}$. Total waktu siklus = $CT_{loop} + $CT_{and} + $CT_{assess} + $CT_{xor} = 1.67 + 5 + 3 + 1.3 = 10.97 \text{ hari}$.
```

Sebutkan dan jelaskan empat jenis analisis data!

```txt
Empat jenis analisis data adalah sebagai berikut. Yang pertama adalah Descriptive Analysis, yaitu menjelaskan apa yang terjadi di masa lalu. Contoh: Rata-rata waktu proses bulan lalu. Yang kedua adalah Diagnostic Analysis, yaitu menjelaskan mengapa hal itu terjadi. Contoh: Mengapa waktu proses bulan lalu lambat? Karena mesin X rusak. Yang ketiga adalah Predictive Analysis, yaitu memprediksi apa yang akan terjadi di masa depan. Contoh: Estimasi jumlah order bulan depan berdasarkan tren. Yang keempat adalah Prescriptive Analysis, yaitu memberikan rekomendasi tindakan apa yang harus diambil. Contoh: Sebaiknya tambah stok barang Y sekarang untuk mengantisipasi lonjakan.
```

Jelaskan (berikan contoh) prinsip-prinsip dalam Business Process Reengineering!

```txt
Prinsip-prinsip Business Process Reengineering adalah sebagai berikut. Prinsip pertama adalah "Organize around outcomes, not tasks", yang artinya fokus pada hasil akhir, bukan pecahan tugas kecil. Satu orang/tim mengelola proses dari awal sampai akhir. Prinsip kedua adalah "Have those who use the output of the process perform the process", yang artinya biarkan user melakukan sendiri prosesnya (self-service) untuk mengurangi hand-off. Prinsip ketiga adalah "Subsume information processing work into the real work", yang artinya integrasi pengolahan data langsung saat pekerjaan dilakukan, bukan dipisah. Prinsip keempat adalah "Treat geographically dispersed resources as though they were centralized", yang artinya gunakan IT untuk membuat tim yang tersebar terasa seperti satu unit terpusat. Prinsip kelima adalah "Link parallel activities instead of integrating their results", yang artinya koordinasikan aktivitas paralel selama proses berjalan, jangan hanya digabung di akhir. Prinsip keenam adalah "Put the decision point where the work is performed", yang artinya berdayakan karyawan (empowerment) untuk mengambil keputusan sendiri tanpa menunggu atasan. Prinsip terakhir adalah "Capture information once and at the source", yang artinya input data hanya sekali di awal, jangan berulang-ulang.
```

Jelaskan perbedaan antara Transformation Redesign dan Transactional Redesign!

```txt
Perbedaan antara Transformation Redesign dan Transactional Redesign adalah sebagai berikut. Transformation Redesign (BPR) adalah perubahan radikal dan mendasar, sedangkan Transactional Redesign adalah perubahan inkremental/bertahap. Transformation Redesign mengubah struktur proses secara total ("do different things"), sedangkan Transactional Redesign memperbaiki masalah-masalah kecil pada proses yang sudah ada tanpa mengubah struktur utamanya ("do things better"). Transformation Redesign berisiko tinggi namun potensi hasil (ROI) juga tinggi, sedangkan Transactional Redesign berisiko rendah, hasil perbaikan lebih kecil tapi konsisten (contoh: Lean/Six Sigma). Transformation Redesign biasa dilakukan saat krisis atau butuh lompatan kinerja besar, sedangkan Transactional Redesign biasa dilakukan saat perbaikan masalah kecil.
```

Sebutkan dan jelaskan komponen dari business process management system (BPMS)!

```txt
Komponen dari Business Process Management System (BPMS) adalah sebagai berikut. Yang pertama adalah Process Modeling Tool, yaitu alat untuk mendesain dan memodelkan alur proses bisnis, misalnya BPMN editor. Yang kedua adalah Process Execution Engine, yaitu mesin utama yang menjalankan instance proses, mengatur aliran tugas, dan menjaga state proses. Yang ketiga adalah Worklist Handler / Client Application, yaitu antarmuka bagi pengguna (manusia) untuk menerima, melihat, dan menyelesaikan tugas (tasks). Yang terakhir adalah Administration & Monitoring Tools, yaitu dashboard untuk memantau kinerja proses (BAM), mengelola user, dan konfigurasi sistem.
```

Jelaskan dan berikan contoh terkait Spektrum Business Process Management Systems!

```txt
Yang dimaksud dengan Spektrum Business Process Management Systems adalah perbedaan fokus utama antara BPMS. Contoh terkait Spektrum BPMS berdasarkan fokus utamanya adalah sebagai berikut. Yang pertama adalah Integration-Centric BPMS (System-centric), yaitu fokus pada otomatisasi integrasi antar sistem/aplikasi. Minim keterlibatan manusia. Sangat terstruktur. Contoh: SOA, ESB orchestrations. Yang kedua adalah Human-Centric BPMS, yaitu fokus pada interaksi manusia. Mendukung routing tugas, approval, dan form input. Alurnya terstruktur tapi pelakunya manusia. Contoh: CRM, ERP. Yang ketiga adalah Document-Centric BPMS, yaitu fokus pada pergerakan dokumen. Proses didorong oleh aliran dokumen dari satu meja ke meja lain. Contoh: Document Management System (DMS). Yang terakhir adalah Case Management (Adaptive), yaitu untuk proses yang tidak terstruktur/dinamis. Alur tidak kaku, user (knowledge worker) menentukan langkah selanjutnya berdasarkan situasi (knowledge-intensive). Contoh: CRM, ERP.
```
