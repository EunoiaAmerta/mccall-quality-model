# Panduan Komprehensif: McCall Software Quality Model (1977)

## 1. Sumber Kredibel & Konteks Sejarah

- **Dokumen Utama:** McCall, J. A., Richards, P. K., & Walters, G. F. (1977). *Factors in Software Quality (Volumes I, II, III)*. Rome Air Development Center (RADC) Technical Report RADC-TR-77-369 / Electronic Systems Division, US Air Force (Contract F30602-76-C-0417). Diterbitkan oleh National Technical Information Service (NTIS ADA049014/ADA049015).
- **Rujukan Buku Teks Standar:**
  - Roger S. Pressman, *Software Engineering: A Practitioner's Approach*.
  - Ian Sommerville, *Software Engineering*.
  - Stephen H. Kan, *Metrics and Models in Software Quality Engineering* (Addison-Wesley).
- **Tujuan Awal:** Menjembatani kesenjangan komunikasi antara pengguna akhir/akuisisi militer (yang melihat produk dari sisi luaran) dengan pengembang sistem/kontraktor (yang melihat struktur kode dan arsitektur internal).

---

## 2. Struktur Hierarkis 3 Tingkat (The McCall Triangle)

Model McCall dibangun secara berjenjang dari atas ke bawah:
1. **Quality Factors (Tingkat Tinggi - Pandangan Eksternal):** Menjelaskan *apa* yang diinginkan pengguna dan manajemen. Berorientasi pada kebutuhan bisnis dan pengalaman pengguna.
2. **Quality Criteria (Tingkat Menengah - Pandangan Internal):** Menjelaskan *bagaimana* pengembang membangun atribut teknis tersebut di dalam arsitektur perangkat lunak dan kode sumber.
3. **Quality Metrics (Tingkat Dasar - Pengukuran Kuantitatif):** Pengukuran langsung (skala, rasio, formula, atau checklist kepatuhan) untuk menilai apakah kriteria terpenuhi.

### Formula Matematis Agregasi Kualitas
Secara formal, skor suatu Faktor Kualitas ($F_q$) dihitung dengan kombinasi linier terbobot dari metrik-metrik kriteria terkait:
$$F_q = \sum_{i=1}^{n} c_i \cdot m_i$$
Di mana:
- $F_q$ = Skor faktor kualitas
- $m_i$ = Nilai metrik atau pemenuhan kriteria internal $i$
- $c_i$ = Koefisien pembobotan regresi/prioritas manajerial ($\sum c_i = 1$)

---

## 3. Tiga Dimensi & 11 Faktor Kualitas

McCall mengelompokkan 11 faktor kualitas ke dalam 3 dimensi siklus hidup perangkat lunak:

### A. Product Operation (Operasi Produk)
Karakteristik saat sistem sedang beroperasi secara langsung:
1. **Correctness (Kebenaran):** Sejauh mana software memenuhi spesifikasinya dan memuaskan sasaran misi pengguna.
2. **Reliability (Keandalan):** Sejauh mana software dapat diharapkan menjalankan fungsi yang dimaksudkan dengan presisi yang konsisten tanpa crash/failure.
3. **Efficiency (Efisiensi):** Kebutuhan sumber daya komputasi (waktu CPU, memori, I/O jaringan, ruang penyimpanan) yang digunakan untuk menyelesaikan fungsionalitas.
4. **Integrity / Security (Integritas/Keamanan):** Tingkat pengendalian akses terhadap perangkat lunak atau data agar tidak disusupi oleh pihak yang tidak memiliki otorisasi.
5. **Usability (Kegunaan):** Usaha yang dibutuhkan untuk mempelajari, mengoperasikan, menyiapkan input, dan menafsirkan output software.

### B. Product Revision (Revisi Produk)
Kemampuan software untuk bertahan terhadap perubahan dan pemeliharaan:
6. **Maintainability (Keterpeliharaan):** Usaha yang diperlukan untuk mencari, mengisolasi, dan memperbaiki galat (bugs/defects) dalam program operasional.
7. **Flexibility (Fleksibilitas):** Usaha yang diperlukan untuk memodifikasi program operasional guna menambah fitur baru atau mengubah alur bisnis.
8. **Testability (Keterujian):** Usaha yang diperlukan untuk menguji suatu program guna memastikan program menjalankan fungsi yang dimaksudkan dan bebas cacat.

### C. Product Transition (Transisi Produk)
Kemampuan software untuk berpindah dan beradaptasi ke lingkungan komputasi baru:
9. **Portability (Portabilitas):** Usaha yang diperlukan untuk memindahkan program dari satu konfigurasi hardware/OS/runtime ke konfigurasi lainnya.
10. **Reusability (Kebergunaan Ulang):** Sejauh mana modul atau kode program dapat digunakan kembali di aplikasi lain dengan sedikit atau tanpa modifikasi.
11. **Interoperability (Interoperabilitas):** Usaha yang diperlukan untuk menggabungkan atau menghubungkan satu sistem dengan sistem lain agar dapat bertukar informasi.

---

## 4. Pemetaan Lengkap Kriteria Internal (23 Quality Criteria)

Kriteria internal yang didefinisikan McCall untuk menopang 11 faktor:

| No | Kriteria Kualitas Internal | Definisi Teknis | Faktor McCall yang Didukung |
|:---|:---|:---|:---|
| 1 | **Traceability** | Kemampuan melacak kode kembali ke dokumen spesifikasi/kebutuhan | Correctness |
| 2 | **Completeness** | Seluruh fungsi yang dispesifikasikan telah diimplementasikan penuh | Correctness |
| 3 | **Consistency** | Keseragaman desain, terminologi, dan konvensi kode di seluruh proyek | Correctness, Reliability |
| 4 | **Accuracy** | Presisi perhitungan numerik dan ketepatan output data | Reliability |
| 5 | **Error Tolerance** | Kemampuan menangani input tak valid atau kegagalan tanpa crash fatal | Reliability |
| 6 | **Simplicity** | Kejelasan struktur logika kode; minim kompleksitas siklomatis | Reliability, Maintainability |
| 7 | **Execution Efficiency** | Optimalisasi waktu respon, algoritma, dan latensi komputasi | Efficiency |
| 8 | **Storage Efficiency** | Penggunaan alokasi memori heap/stack dan ruang disk yang hemat | Efficiency |
| 9 | **Access Control** | Mekanisme autentikasi, otorisasi RBAC/ABAC, dan isolasi hak akses | Integrity |
| 10 | **Access Audit** | Pencatatan log audit terhadap seluruh upaya akses dan modifikasi data | Integrity |
| 11 | **Operability** | Kemudahan prosedur pengoperasian dan penanganan kondisi operasional | Usability |
| 12 | **Training** | Ketersediaan panduan, tutorial, dan kemudahan bagi pemula untuk belajar | Usability |
| 13 | **Communicativeness** | Kejelasan pesan kesalahan, antarmuka input, dan output yang informatif | Usability |
| 14 | **Conciseness** | Keringkasan kode; tidak ada redundansi atau kode mati (dead code) | Maintainability |
| 15 | **Modularity** | Pemisahan fungsionalitas ke dalam modul-modul independen (low coupling) | Maintainability, Flexibility, Reusability, Portability |
| 16 | **Generality** | Desain komponen yang cukup luas cakupannya untuk berbagai skenario | Flexibility, Reusability |
| 17 | **Expandability** | Kemampuan arsitektur untuk ditingkatkan kapasitas data atau fungsinya | Flexibility |
| 18 | **Instrumentation** | Kode menyediakan fasilitas observabilitas (logs, traces, assertions) | Testability |
| 19 | **Self-Descriptiveness** | Kode dan antarmuka terdokumentasi mandiri dengan penjelasan yang gamblang | Maintainability, Flexibility, Testability, Reusability |
| 20 | **Machine Independence** | Tidak bergantung pada arsitektur CPU, register, atau instruksi hardware tertentu | Portability, Reusability |
| 21 | **Software System Independence** | Tidak terikat secara kaku pada OS atau DBMS non-standar | Portability, Reusability |
| 22 | **Communications Commonality** | Penggunaan standar protokol komunikasi bersama (mis. REST, gRPC, WebSocket) | Interoperability |
| 23 | **Data Commonality** | Penggunaan format pertukaran data standar (mis. JSON, XML, Protobuf) | Interoperability |

---

## 5. Analisis Matriks Trade-Off & Hubungan Antar Faktor

Dalam rekayasa arsitektur perangkat lunak, faktor kualitas sering kali saling berkompetisi (*conflicting quality attributes*):

1. **Efficiency vs. Maintainability & Flexibility:**
   - Optimasi efisiensi ekstrem (misal penggunaan *assembly inlining*, manipulasi memori tingkat rendah, *denormalisasi database*) sering kali merusak modularitas dan keterbacaan kode, sehingga menurunkan keterpeliharaan.
2. **Integrity vs. Usability & Efficiency:**
   - Menambahkan enkripsi berlapis, autentikasi multi-faktor (MFA), dan verifikasi otorisasi ketat meningkatkan integritas, tetapi dapat menambah latensi eksekusi dan friksi antarmuka pengguna.
3. **Portability vs. Efficiency:**
   - Lapisan abstraksi lintas-platform (seperti JVM, runtime Node, containerization, atau abstraction wrappers) memudahkan portabilitas, tetapi menimbulkan *runtime overhead* dibandingkan kode yang dikompilasi secara *bare-metal* spesifik arsitektur target.
4. **Reliability vs. Efficiency:**
   - Validasi data berulang, *redundant failover clusters*, dan penanganan galat defensif mengonsumsi memori dan CPU tambahan demi menjaga keandalan.

---

## 6. Evolusi Historis Model Kualitas Perangkat Lunak

```
[1977] McCall Model (US Air Force / GE)
   │   └─ 3 Dimensi, 11 Faktor, 23 Kriteria
   ▼
[1978] Boehm Model (Barry Boehm / TRW)
   │   └─ Menambahkan hierarki kebutuhan pengguna & faktor Utility
   ▼
[1987-1992] FURPS / FURPS+ (Robert Grady / Hewlett-Packard)
   │   └─ Functionality, Usability, Reliability, Performance, Supportability (+ Implementation, Interface, etc.)
   ▼
[1995] Dromey Quality Model
   │   └─ Menghubungkan karakteristik produk langsung dengan atribut kualitas struktural
   ▼
[1991-2001] ISO/IEC 9126
   │   └─ Standardisasi internasional: 6 Karakteristik Kualitas (Functionality, Reliability, Usability, Efficiency, Maintainability, Portability)
   ▼
[2011-2023] ISO/IEC 25010 (SQuaRE)
       └─ Model standar modern: 8 Karakteristik Kualitas Produk & Model Kualitas dalam Penggunaan (Quality in Use)
```

---

## 7. Kelebihan & Keterbatasan Model McCall

### Kelebihan:
1. **Pionir Struktur Hierarkis:** Model pertama yang secara formal mengurai kualitas software dari abstraksi tingkat manajerial hingga level kode sumber.
2. **Pandangan Menyeluruh Sepanjang Siklus Hidup:** Tidak hanya menilai software saat berjalan (*Operation*), tetapi juga masa depannya (*Revision* dan *Transition*).
3. **Fondasi Standar Internasional:** Menjadi basis langsung bagi perumusan standar ISO/IEC 9126 dan ISO/IEC 25010.

### Keterbatasan:
1. **Pengukuran Awal Cenderung Biner:** Metrik awal McCall tahun 1977 banyak yang mengandalkan kuesioner kualitatif Ya/Tidak (*checklist compliance*) yang rentan subjektivitas evaluator.
2. **Faktor Fungsionalitas Kurang Mendalam:** Aspek fungsional hanya dicakup secara umum dalam *Correctness*, belum memisahkan kesesuaian domain (*suitability* atau *completeness* spesifik).
3. **Belum Mengenal Konteks Modern:** Belum secara eksplisit memetakan aspek *Cloud-native*, *Scalability*, *Elasticity*, dan *DevOps Continuous Delivery* (yang baru diwadahi pada standar generasi ISO 25010).
