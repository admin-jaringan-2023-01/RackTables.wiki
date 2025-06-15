### Rencana Pembelajaran Semester (RPS)  
**Mata Kuliah**: Dasar Sistem Komputasi  
**Kode Mata Kuliah**: IF-101  
**SKS**: 3 SKS (14 Pertemuan)  
**Program Studi**: Teknik Informatika  
**Dosen**: [Nama Dosen]  

---

### **Capaian Pembelajaran**  
1. **Pengetahuan**:  
   - Memahami sejarah dan evolusi komputer.  
   - Menguasai sistem bilangan (biner, oktal, desimal, heksadesimal) dan operasinya.  
   - Menguasai konsep logika matematika dan aljabar Boolean.  
   - Memahami desain rangkaian logika kombinasional dan sekuensial.  
   - Menjelaskan arsitektur dasar CPU Z80 dan sistem memori.  

2. **Keterampilan**:  
   - Menerapkan konversi sistem bilangan dalam komputasi.  
   - Merancang rangkaian logika menggunakan gerbang dasar.  
   - Menganalisis fungsi CPU dan interaksinya dengan memori.  

3. **Sikap**:  
   - Menunjukkan ketelitian dalam perhitungan numerik dan desain logika.  
   - Kolaboratif dalam diskusi teknis.  

---

### **Diagram Alur Pembelajaran**  
```mermaid
graph TD
    A[Pertemuan 1-2<br>Sejarah & Sistem Bilangan] --> B[Pertemuan 3-4<br>Operasi Bilangan & Konversi]
    B --> C[Pertemuan 5-7<br>Matematika Logika]
    C --> D[Pertemuan 8-10<br>Rangkaian Logika]
    D --> E[Pertemuan 11-12<br>CPU Z80]
    E --> F[Pertemuan 13<br>Memory]
    F --> G[Pertemuan 14<br>Review & UAS]
```

---

### **Rencana Pembelajaran per Pertemuan**  

| **Minggu** | **Topik**                               | **Subtopik**                                                                 | **Metode**       | **Durasi** | **Referensi**                  |
|------------|-----------------------------------------|------------------------------------------------------------------------------|------------------|------------|--------------------------------|
| **1**      | Pengantar & Sejarah Komputer            | - Evolusi komputer (Generasi 0-5)<br>- Konsep komputasi modern              | Ceramah + Diskusi | 100 menit  | [1], [2]                      |
| **2**      | Sistem Bilangan                         | - Biner, Oktal, Desimal, Heksadesimal<br>- Representasi data                | Ceramah + Demo   | 100 menit  | [1], [3]                      |
| **3**      | Konversi Sistem Bilangan                | - Konversi antar basis<br>- Aritmetika biner                                | Workshop + Quiz  | 100 menit  | [1], [3]                      |
| **4**      | Operasi Aritmetika Biner                | - Penjumlahan, pengurangan, komplemen 2<br>- Overflow                      | Praktikum        | 100 menit  | [1], [3]                      |
| **5**      | Matematika Logika: Proposisi            | - Operator logika (AND, OR, NOT)<br>- Tabel kebenaran                      | Ceramah + Demo   | 100 menit  | [1], [4]                      |
| **6**      | Aljabar Boolean                         | - Hukum Boolean<br>- Penyederhanaan fungsi                                 | Workshop         | 100 menit  | [1], [4]                      |
| **7**      | Bentuk Kanonik & Peta Karnaugh          | - SOP/POS<br>- Minimisasi fungsi                                           | Praktikum        | 100 menit  | [1], [4]                      |
| **8**      | Rangkaian Logika Dasar                  | - Gerbang logika (AND, OR, XOR, NAND, NOR)<br>- Implementasi IC            | Demo + Simulasi  | 100 menit  | [1], [5]                      |
| **9**      | Rangkaian Kombinasional                 | - Adder, Multiplexer, Decoder                                              | Praktikum        | 100 menit  | [1], [5]                      |
| **10**     | Rangkaian Sekuensial                    | - Flip-flop (SR, D, JK)<br>- Counter & Register                            | Simulasi         | 100 menit  | [1], [5]                      |
| **11**     | Arsitektur CPU Z80: Bagian 1            | - Struktur dasar CPU<br>- Instruction set                                  | Ceramah + Video  | 100 menit  | [1], [6]                      |
| **12**     | Arsitektur CPU Z80: Bagian 2            | - Siklus fetch-decode-execute<br>- Interupsi                               | Diskusi + Studi Kasus | 100 menit  | [1], [6]        |
| **13**     | Sistem Memori                           | - Jenis memori (RAM, ROM, Cache)<br>- Hierarki memori                      | Ceramah + Demo   | 100 menit  | [1], [7]                      |
| **14**     | Review & Ujian Akhir Semester (UAS)     | - Diskusi komprehensif<br>- UAS                                            | Evaluasi         | 100 menit  | [1]                           |

---

### **Penilaian**  
| **Komponen**       | **Bobot (%)** | **Deskripsi**                                  |
|--------------------|---------------|-----------------------------------------------|
| Kehadiran & Partisipasi | 10%         | Diskusi aktif dan kehadiran ≥ 80%             |
| Tugas              | 20%           | Tiap minggu (konversi bilangan, desain logika)|
| Ujian Tengah Semester (UTS) | 30%      | Materi minggu 1-7                            |
| Ujian Akhir Semester (UAS) | 40%      | Materi minggu 8-14                           |

---

### **Referensi**  
1. **Wajib**:  
   - Mano, M. M. (2018). *Digital Design*. Pearson.  
2. **Pendukung**:  
   - Null, L. (2018). *The Essentials of Computer Organization and Architecture*. Jones & Bartlett.  
   - Tanenbaum, A. S. (2016). *Structured Computer Organization*. Pearson.  
   - [Simulator CPU Z80](https://www.z80.info/z80code.htm)  
   - Logisim (Software Simulasi Rangkaian Logika).  

---

### **Kebijakan**  
1. **Toleransi Keterlambatan**: Maksimal 15 menit.  
2. **Plagiarisme**: Tugas plagiat diberi nilai 0.  
3. **Ruang Diskusi**: Grup Telegram/Forum LMS.  

---
**Catatan**:  
- Setiap praktikum menggunakan simulator Logisim/Proteus.  
- **Diagram alur** menggambarkan integrasi materi: dimulai dari konsep dasar (bilangan) hingga aplikasi (CPU & memori).  

Dokumen ini disusun pada **15 Juni 2025**.  
```markdown
**Tanda Tangan Dosen**,  
[Nama Lengkap Dosen]  
NIDN: [Nomor Induk]  
```