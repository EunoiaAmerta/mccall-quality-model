---
name: mccall-quality-model
description: Evaluate software with McCall's 11 quality factors.
version: 0.1.0
author: Eunoia_Amerta, Hermes Agent
license: MIT
platforms: [linux, macos, windows]
metadata:
  hermes:
    tags: [software-quality, mccall-model, sqa, software-architecture, evaluation]
    related_skills: [codebase-inspection, systematic-debugging]
---

# McCall Quality Model (1977)

## Overview

McCall Software Quality Model (dikembangkan oleh Jim McCall, Paul Richards, dan Gene Walters pada tahun 1977 untuk US Air Force RADC / GE) adalah model kualitas perangkat lunak hierarkis pionir. Model ini menjembatani sudut pandang pengguna (eksternal) dan pengembang perangkat lunak (internal) melalui 3 pilar dimensi, 11 faktor kualitas, serta 23 kriteria teknis pendukung.

Panduan teoritis lengkap, formulasi metrik, dan pemetaan 23 kriteria tersedia di `references/mccall-detailed-guide.md`.

## Hierarki 3 Level

1. **Faktor Kualitas (Quality Factors):** Pandangan eksternal (manajer, end-user) tentang *"apa yang diinginkan dari perangkat lunak"*.
2. **Kriteria Kualitas (Quality Criteria):** Pandangan internal teknis (arsitek, developer) tentang *"bagaimana membangun atribut tersebut dalam kode/sistem"*.
3. **Metrik Kualitas (Quality Metrics):** Pengukuran kuantitatif dan checklist objektif untuk menilai ketercapaian kriteria.

---

## 3 Pilar Dimensi & 11 Faktor Kualitas

### 1. Product Operation (Operasi Produk)
Fokus pada karakteristik operasional saat perangkat lunak dijalankan:
- **Correctness:** Sejauh mana perangkat lunak memenuhi spesifikasi fungsional dan kebutuhan pengguna tanpa cacat logika.
- **Reliability:** Kemampuan perangkat lunak untuk beroperasi bebas kegagalan dalam kondisi dan periode waktu yang ditentukan.
- **Efficiency:** Penggunaan sumber daya perangkat keras (CPU, memori, bandwidth, disk I/O) secara optimal saat menjalankan tugas.
- **Integrity (Security):** Perlindungan terhadap akses tidak sah ke program atau data, otorisasi peran, dan audit trail.
- **Usability:** Tingkat kemudahan bagi pengguna dalam mempelajari, mengoperasikan, menginput data, dan memahami output.

### 2. Product Revision (Revisi Produk)
Fokus pada kemudahan memelihara, mengubah, dan menguji perangkat lunak:
- **Maintainability:** Kemudahan dalam mendeteksi, mengisolasi, dan memperbaiki bug atau kesalahan kode.
- **Flexibility:** Kemudahan dalam memodifikasi sistem untuk menambah fitur baru atau menyesuaikan kebutuhan bisnis.
- **Testability:** Kemudahan dalam memvalidasi dan menguji software untuk memastikan tidak ada regresi dan syarat terpenuhi.

### 3. Product Transition (Transisi Produk)
Fokus pada kemampuan perangkat lunak beradaptasi dan berpindah ke lingkungan baru:
- **Portability:** Kemudahan memindahkan aplikasi lintas platform (OS, hardware, container, database engine).
- **Reusability:** Sejauh mana modul atau komponen dapat digunakan kembali pada sistem/aplikasi lain tanpa modifikasi besar.
- **Interoperability:** Kemudahan sistem bertukar data dan berintegrasi dengan sistem atau layanan eksternal (API, protocols).

---

## Hubungan Kriteria Internal (Criteria) dan Faktor (Factors)

Kriteria teknis mencakup:
- **Traceability & Completeness:** Mendukung *Correctness*.
- **Consistency & Accuracy & Error Tolerance:** Mendukung *Reliability*.
- **Execution Efficiency & Storage Efficiency:** Mendukung *Efficiency*.
- **Access Control & Access Audit:** Mendukung *Integrity*.
- **Operability, Communicativeness, Training:** Mendukung *Usability*.
- **Modularity, Simplicity, Conciseness:** Mendukung *Maintainability*.
- **Generality & Expandability:** Mendukung *Flexibility*.
- **Instrumentation & Self-Descriptiveness:** Mendukung *Testability*.
- **Machine Independence & Software System Independence:** Mendukung *Portability*.
- **Independence & Generality:** Mendukung *Reusability*.
- **Communications Commonality & Data Commonality:** Mendukung *Interoperability*.

---

## Trade-offs & Konflik Faktor Kualitas

Dalam rekayasa sistem, peningkatan satu faktor sering kali berdampak negatif pada faktor lain:
- **Efficiency vs. Maintainability/Flexibility:** Kode modular dan berabstraksi tinggi lebih mudah dirawat tetapi dapat menambah overhead overhead eksekusi.
- **Integrity vs. Usability/Efficiency:** Enkripsi, hashing, dan otorisasi berlapis meningkatkan keamanan namun membebani latensi dan langkah UX.
- **Portability vs. Efficiency:** Menghindari fitur native platform membuat aplikasi portabel tetapi berpotensi kehilangan optimasi hardware khusus.

---

## When to Use

- Melakukan audit arsitektur atau evaluasi Non-Functional Requirements (NFR).
- Menyusun Software Quality Assurance (SQA) plan atau Definition of Done (DoD).
- Menilai kesiapan sistem sebelum rilis produksi (operability, maintainability, scalability).
- Membandingkan trade-off arsitektur ketika memilih pola desain atau dependensi.

---

## Prosedur Evaluasi Arsitektur dengan Model McCall

1. **Identifikasi Kebutuhan Stakeholder:** Tentukan bobot prioritas pada masing-masing dari 3 pilar (Operation, Revision, Transition).
2. **Petakan NFR ke 11 Faktor:** Kelompokkan kebutuhan non-fungsional ke faktor McCall terkait.
3. **Pilih Kriteria & Metrik Pengukuran:** Definisikan metrik terukur (misal: Code Coverage untuk Testability, MTBF untuk Reliability, P95 Latency untuk Efficiency).
4. **Analisis Konflik & Trade-off:** Dokumentasikan kompromi teknis yang diambil secara sadar.
5. **Rekomendasi Tindakan Perbaikan:** Susun backlog perbaikan arsitektur terstruktur.

---

## Menerapkan McCall pada PRD / NFR (pola yang terbukti)

1. **Tiga kolom wajib per faktor:** Faktor | Keputusan teknis | Metrik/bukti. Faktor yang hanya
diisi deskripsi tanpa keputusan teknis dan angka adalah dekorasi.
2. **Tetapkan bobot lebih dulu** (mis. "prioritas v1: Correctness, Reliability, Integrity") supaya
konflik belakangan bisa diputuskan tanpa debat ulang.
3. **Setiap metrik harus punya mekanisme ukur:** jendela waktu, sumber data, dan pemicu. Sebutkan
dari mana angka diambil (log ingest, tabel rekonsiliasi, Battery Historian, statistik crash).
4. **Tulis trade-off yang benar-benar diambil** ke tabel konflik (mis. Reliability vs Efficiency:
foreground service permanen dipilih meski baterai naik), bukan trade-off teoretis dari buku.
5. **Hubungkan ke rilis:** metrik menjadi Definition of Done per versi, bukan lampiran sekali baca.

## Pitfalls saat memakai McCall di dokumen

- **Metrik tanpa rentang waktu = klaim.** "Time-to-fix ≤24 jam" tidak terukur; rumuskan sebagai
  selang "kegagalan terdeteksi → perbaikan terverifikasi aktif di pengguna", lengkap dengan
  ambang deteksinya. Tanpa mekanisme, angka itu hanya harapan.
- **Jangan pakai nama faktor sebagai kata sifat.** "Sistem ini maintainable" tidak bisa dinilai;
  ganti dengan keputusan teknis (aturan parser sebagai data + hot-reload) dan metriknya
  (waktu perbaikan ≤24 jam tanpa rilis APK).
- **Jangan pilih metrik yang butuh data yang tak akan pernah dikumpulkan** (survei kepuasan,
  wawancara pengguna). Pakai yang sudah terbit di sistem: log, tabel status, hitungan harian.
- **Periksa apakah metrik masih valid setelah asumsi teknis berubah.** Metrik rekonsiliasi berbasis
  saldo gugur kalau sumber datanya ternyata tidak memuat saldo; revisi dokumen, bukan metriknya
dibiarkan menggantung.
