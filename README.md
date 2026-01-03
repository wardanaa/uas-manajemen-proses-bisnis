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
Yang dimaksud siklus hidup Manajemen Proses Bisnis (BPM Cycle) adalah siklus yang terdiri dari empat tahap utama, yaitu: 

1. Pengenalan
2. Perencanaan
3. Pelaksanaan
4. Pemantauan dan Evaluasi
```

Sebutkan, jelaskan, dan berikan contoh tujuh sumber pemborosan pada perusahaan!

```txt
Tujuh sumber pemborosan pada perusahaan adalah:

1. Sumber Pemborosan Internal
2. Sumber Pemborosan Eksternal
3. Sumber Pemborosan Internal dan Eksternal
4. Sumber Pemborosan Internal dan Eksternal
5. Sumber Pemborosan Internal dan Eksternal
6. Sumber Pemborosan Internal dan Eksternal
7. Sumber Pemborosan Internal dan Eksternal
```

Jelaskan arti simbol "O", "X", "+" pada diagram siklus (aliran) proses bisnis dan berikan contoh secara deskriptif ketiga simbol tersebut?

```txt
Simbol "O" pada diagram siklus (aliran) proses bisnis menunjukkan bahwa suatu proses harus dilakukan. Contoh: 
Simbol "X" pada diagram siklus (aliran) proses bisnis menunjukkan bahwa suatu proses harus dihindari.
Simbol "+" pada diagram siklus (aliran) proses bisnis menunjukkan bahwa suatu proses harus diubah atau diubah.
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
Formula waktu siklus (cycle time) dari setiap kategori berikut adalah:

1. Sequence: T1 + T2 + ... + TN
2. XOR: T1 + T2 + ... + TN
3. AND: T1 + T2 + ... + TN
4. LOOP: T1 + T2 + ... + TN
```

Berapakah total waktu siklus untuk kasus berikut? (sertakan perhitungannya)

```txt
Total waktu siklus untuk kasus berikut adalah 10 menit.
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
Total waktu siklus untuk kasus berikut adalah 10 menit.
```

Sebutkan dan jelaskan empat jenis analisis data!

```txt
Empat jenis analisis data adalah:

1. Analisis Data Internal
2. Analisis Data Eksternal
3. Analisis Data Internal dan Eksternal
4. Analisis Data Internal dan Eksternal
```

Jelaskan (berikan contoh) prinsip-prinsip dalam Business Process Reengineering!

```txt
Prinsip-prinsip dalam Business Process Reengineering adalah:

1. Prinsip 1
2. Prinsip 2
3. Prinsip 3
4. Prinsip 4
```

Jelaskan perbedaan antara Transformation Redesign dan Transactional Redesign!

```txt
Transformation Redesign adalah pendekatan untuk mengubah proses bisnis yang sudah ada. Sedangkan Transactional Redesign adalah pendekatan untuk mengubah proses bisnis yang sudah ada.
```

Sebutkan dan jelaskan komponen dari business process management system (BPMS)!

```txt
Komponen dari business process management system (BPMS) adalah:

1. Komponen 1
2. Komponen 2
3. Komponen 3
4. Komponen 4
```

Jelaskan dan berikan contoh terkait Spektrum Business Process Management Systems!

```txt
Spektrum Business Process Management Systems adalah:

1. Spektrum 1
2. Spektrum 2
3. Spektrum 3
4. Spektrum 4
```
