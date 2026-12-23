# Layanan Digital Pelacakan Jejak Karbon & Pengelolaan Limbah Rumah Tangga Berbasis Aplikasi di Indonesia

- **Mata Kuliah:** Pengantar Pemasaran
- **Penyusun:** Kezia Isabel Sitompul (21S25052)
- **Kelas:** 12MR2
- **Tahun Akademik:** 2026/2027
- **Jalur Utama:** A — Jasa/Layanan Digital (Konteks: B2C — Rumah Tangga Perkotaan di Indonesia)

## 1. Ringkasan Proyek
Proyek ini merancang strategi dan evaluasi pemasaran untuk layanan digital berbasis aplikasi yang membantu rumah tangga perkotaan mencatat timbulan limbah rumah tangga, memperkirakan jejak karbon berbasis faktor rujukan, serta memantau konsistensi pengelolaan dari waktu ke waktu. Penyusunan mengacu pada data sekunder publik (SIPSN KLH/KLHK dan survei APJII) serta literatur pendukung dengan pemisahan label status data yang jelas (*Observasi Sekunder*, *Proksi*, *Estimasi*, *Asumsi*, dan *Simulasi*) agar batas antara data faktual dan model perencanaan tetap transparan.

Alur empat tahap yang menjadi acuan proyek:
- **Tahap 1 (Intelligence):** pemetaan timbulan sampah nasional/rumah tangga serta kesiapan akses internet perkotaan berbasis data sekunder dengan catatan cakupan pelaporan.
- **Tahap 2 (STP & Consumer Insights):** evaluasi segmentasi dan skoring tertimbang prioritas segmen rumah tangga perkotaan peduli lingkungan dibanding segmen lain.
- **Tahap 3 (Marketing Strategy):** perumusan posisi layanan digital berbasis aplikasi pencatatan cepat, kalkulator jejak karbon, serta model freemium bertingkat.
- **Tahap 4 (Analytics & Operations):** perancangan KPI (*CTR*, *Activation Rate*, *Cohort Retention*, *Churn Rate*), skenario permintaan (*Rendah*, *Dasar*, *Tinggi*), simulasi unit ekonomi, dan kendali operasi digital.

## 2. Struktur Folder & Berkas Proyek
```text
Proyek UAS_21S25052-Kezia Isabel Sitompul/
|-- Dashboard_Workbook UAS_21S25052_Kezia Isabel Sitompul-v2.xlsx
|-- docs/
|-- visual/
|-- references/
```

## 3. Workbook, Laporan & Tautan Dashboard
File Workbook (.xlsx): Dashboard_WorkbookUAS_Kezia Isabel Sitompul_21S25052-v2.xlsx (memuat lembar Ringkasan & Identitas, Kamus & Sumber Data, KPI & Skenario, serta Asumsi & Operasi dengan formula, skenario permintaan, simulasi unit ekonomi, dan ambang kendali operasi).

Laporan / Ringkasan: berkas laporan utama atau ringkasan eksekutif ditempatkan di folder docs/ (misalnya docs/Laporan UAS_Kezia Isabel Sitompul_21S25052.pdf atau .docx).

Tautan Dashboard Eksternal: apabila tautan dashboard daring belum tersedia atau belum dapat dibuka, berkas Dashboard Workbook UAS_Kezia Isabel Sitompul_21S25052-v2.xlsx digunakan sebagai rujukan kerja utama.

## 4. Ringkasan Visual & Sumber Data
Visual & Diagram: seluruh grafik dan matriks (termasuk grafik persentase indikator sumber sampah dan penetrasi internet, skoring segmen tertimbang, serta grafik proyeksi MAU dan estimasi input bulanan) ditempatkan di folder visual/ dan dilengkapi keterangan satuan, periode, serta status data.

Sumber Utama & Keterbatasan:

SIPSN KLH/KLHK (2024–2025): rujukan timbulan sampah, proporsi sampah rumah tangga, serta tingkat sampah terkelola/tidak terkelola; cakupan jumlah kabupaten/kota pelapor berbeda antar-periode sehingga tidak disandingkan langsung tanpa catatan cakupan.

APJII (2024–2025): rujukan penetrasi pengguna internet nasional dan perkotaan/desa sebagai proksi kesiapan kanal digital; survei memiliki potensi bias pelaporan mandiri dan akses internet tidak otomatis berarti niat menggunakan atau membayar aplikasi.

Angka Simulasi & Asumsi: skenario pertumbuhan MAU, activation rate, harga paket berbayar, tingkat konversi, biaya variabel/tetap, serta ambang kendali sistem bersifat hipotetis untuk pengujian keputusan dan bukan hasil uji lapangan aktual.

Format Sitasi: seluruh rujukan sekunder dan literatur disusun mengikuti kaidah APA 7th Edition dan dilengkapi rinciannya di folder references/ serta laporan utama.

## 5. Ringkasan Memo Kendali Operasi Digital
Pemantauan layanan digital difokuskan pada stabilitas sistem dan kualitas pengalaman pengguna dengan tindakan korektif terukur apabila ambang batas terlewati:

Service Uptime: ambang pemicu di bawah 99,5% -> pemantauan rutin, pemeriksaan layanan, dan pencadangan konfigurasi.

API Latency (p95): ambang pemicu di atas 1.500 ms -> aktifkan cache serta optimasi kueri dan alur permintaan.

Error Rate Penyimpanan: ambang pemicu di atas 1,0% -> tahan promosi berbayar sementara dan perbaiki endpoint penyimpanan data.

Lonjakan Tiket Bantuan: ambang pemicu di atas 2,0x baseline -> perbarui FAQ/panduan dalam aplikasi serta prioritaskan perbaikan bug yang paling banyak dilaporkan.

## 6. Kode / Notebook & Aturan Etika Unggah
Kode / Notebook: skrip atau notebook yang dipakai untuk mengolah data atau menghasilkan berkas dan grafik disertakan bersama catatan cara menjalankan serta paket yang digunakan.

Aturan Keamanan & Lisensi: dilarang mengunggah data pribadi (PII), data mentah responden individu, kredensial atau kunci akses, maupun data atau berkas yang lisensinya melarang distribusi.