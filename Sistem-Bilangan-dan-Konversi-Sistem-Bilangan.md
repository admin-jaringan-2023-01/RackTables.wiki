### **Materi Lengkap: Sistem Bilangan dengan Fokus Representasi Biner**  
---

#### **1. Pendahuluan: Konsep Dasar Sistem Bilangan**  
Sistem bilangan adalah cara merepresentasikan nilai kuantitatif menggunakan simbol-simbol terstandarisasi. Dalam komputasi, sistem biner (basis 2) menjadi fondasi karena sesuai dengan karakteristik elektronik digital (ON/OFF = 1/0).  

**Diagram Hierarki Sistem Bilangan**:  
```mermaid
graph TD
    A[Sistem Bilangan] --> B[Desimal<br>Basis 10]
    A --> C[Biner<br>Basis 2]
    A --> D[Oktal<br>Basis 8]
    A --> E[Heksadesimal<br>Basis 16]
```

---

#### **2. Sistem Bilangan Desimal (Basis 10)**  
- **Simbol**: 0, 1, 2, 3, 4, 5, 6, 7, 8, 9  
- **Nilai Tempat**:  
  - Setiap digit memiliki bobot \(10^n\)  
  - Contoh: \(10932_{(10)} = 1 \times 10^4 + 0 \times 10^3 + 9 \times 10^2 + 3 \times 10^1 + 2 \times 10^0\)  

**Diagram Nilai Tempat**:  
```
| Ribuan (10³) | Ratusan (10²) | Puluhan (10¹) | Satuan (10⁰) |
|--------------|---------------|---------------|--------------|
|      1       |       0       |       9       |      3       |  → 1093? 
```

---

#### **3. Sistem Bilangan Biner (Basis 2)**  
- **Simbol**: 0, 1  
- **Nilai Tempat**: Setiap bit memiliki bobot \(2^n\)  
- **Contoh**:  
  \(10101_{(2)} = 1 \times 2^4 + 0 \times 2^3 + 1 \times 2^2 + 0 \times 2^1 + 1 \times 2^0 = 21_{(10)}\)  

**Keunggulan dalam Komputasi** ([CircuitVerse](https://learn.circuitverse.org/docs/binary-representation/)):  
- **Stabilitas Sinyal**: Hanya dua keadaan (0V = 0, 5V = 1) mengurangi noise.  
- **Operasi Logika**: Gerbang AND/OR/XOR diimplementasikan secara efisien.  
- **Kepadatan Penyimpanan**: 1 bit = 1 sel memori dalam RAM/SSD.  

**Diagram Konversi Desimal → Biner**:  
```mermaid
flowchart TB
    A[Desimal] --> B{Bagi dengan 2}
    B --> C[Catat Sisa]
    C --> D{Hasil Bagi = 0?}
    D -- Tidak --> B
    D -- Ya --> E[Susun Sisa dari Bawah ke Atas]
```

**Contoh Konversi**:  
\(83_{(10)}\) ke biner:  
```
83 ÷ 2 = 41 sisa 1 ↑
41 ÷ 2 = 20 sisa 1 ↑
20 ÷ 2 = 10 sisa 0 ↑
10 ÷ 2 = 5  sisa 0 ↑
5  ÷ 2 = 2  sisa 1 ↑
2  ÷ 2 = 1  sisa 0 ↑
1  ÷ 2 = 0  sisa 1 ↑ → 1010011₂
```

---

#### **4. Sistem Bilangan Oktal (Basis 8)**  
- **Simbol**: 0, 1, 2, 3, 4, 5, 6, 7  
- **Nilai Tempat**: Bobot \(8^n\)  
- **Contoh**:  
  \(3174_{(8)} = 3 \times 8^3 + 1 \times 8^2 + 7 \times 8^1 + 4 \times 8^0 = 1660_{(10)}\)  

**Hubungan dengan Biner**:  
Setiap digit oktal ≡ 3 bit biner (karena \(2^3 = 8\)).  
**Konversi Cepat**:  
\(4327_{(8)} = \underbrace{4}_{100} \underbrace{3}_{011} \underbrace{2}_{010} \underbrace{7}_{111} = 100011010111_2\)  

---

#### **5. Sistem Bilangan Heksadesimal (Basis 16)**  
- **Simbol**: 0-9, A(10), B(11), C(12), D(13), E(14), F(15)  
- **Nilai Tempat**: Bobot \(16^n\)  
- **Contoh**:  
  \(2AF3_{(16)} = 2 \times 16^3 + 10 \times 16^2 + 15 \times 16^1 + 3 \times 16^0 = 10995_{(10)}\)  

**Hubungan dengan Biner**:  
Setiap digit heksadesimal ≡ 4 bit biner (karena \(2^4 = 16\)).  
**Konversi Cepat**:  
\(B3C9_{(16)} = \underbrace{B}_{1011} \underbrace{3}_{0011} \underbrace{C}_{1100} \underbrace{9}_{1001} = 1011001111001001_2\)  

---

#### **6. Konversi Antar Basis**  
##### **6.1. Desimal → Basis Lain (Metode Pembagian)**  
- **Algoritma**:  
  1. Bagi bilangan desimal dengan basis target.  
  2. Catat sisa pembagian.  
  3. Ulangi dengan hasil bagi sampai hasil bagi = 0.  
  4. Susun sisa dari **bawah ke atas**.  

**Contoh**: \(1059_{(10)}\) ke oktal:  
```
1059 ÷ 8 = 132 sisa 3 ↑
132  ÷ 8 = 16  sisa 4 ↑
16   ÷ 8 = 2   sisa 0 ↑
2    ÷ 8 = 0   sisa 2 ↑ → 2043₈
```

##### **6.2. Basis Lain → Desimal (Metode Ekspansi)**  
- **Rumus**: \(\sum (\text{digit} \times \text{basis}^{\text{posisi}})\)  
- **Contoh**: \(10101010_2 = 1 \times 2^7 + 0 \times 2^6 + \cdots + 0 \times 2^0 = 170_{(10)}\)  

##### **6.3. Biner ⇄ Oktal/Heksadesimal**  
```mermaid
graph LR
    Biner -->|Kelompok 3 bit| Oktal
    Biner -->|Kelompok 4 bit| Heksadesimal
    Oktal -->|1 digit = 3 bit| Biner
    Heksadesimal -->|1 digit = 4 bit| Biner
```

**Contoh**:  
- Biner → Heksadesimal:  
  \(1101111100101110_2 = \underbrace{1101}_{D} \underbrace{1111}_{F} \underbrace{0010}_{2} \underbrace{1110}_{E} = \text{DF2E}_{16}\)  

---

#### **7. Bilangan Pecahan**  
##### **7.1. Desimal Pecahan → Biner**  
- **Algoritma**:  
  1. Kalikan bagian pecahan dengan 2.  
  2. Catat bagian integer (0 atau 1).  
  3. Ulangi dengan bagian pecahan hasil kali sampai pecahan = 0 atau mencapai presisi.  

**Contoh**: \(0.4375_{(10)}\) ke biner:  
```
0.4375 × 2 = 0.875 → integer 0
0.875  × 2 = 1.75  → integer 1
0.75   × 2 = 1.5   → integer 1
0.5    × 2 = 1.0   → integer 1 → 0.0111₂
```

##### **7.2. Biner Pecahan → Desimal**  
- **Rumus**: \(\sum (\text{bit} \times 2^{-\text{posisi}})\)  
- **Contoh**:  
  \(0.101_2 = 1 \times 2^{-1} + 0 \times 2^{-2} + 1 \times 2^{-3} = 0.5 + 0 + 0.125 = 0.625_{(10)}\)  

**Diagram Proses**:  
```mermaid
flowchart LR
    A[Pecahan Desimal] --> B[Kalikan dengan 2]
    B --> C[Ambil Integer]
    C --> D{Pecahan = 0?}
    D -- Tidak --> B
    D -- Ya --> E[Susun Integer dari Atas ke Bawah]
```

---

#### **8. Bilangan Negatif (Two's Complement)**  
##### **8.1. Konsep**  
- **Bit Sign**: MSB (Most Significant Bit) sebagai penanda:  
  - 0 = positif  
  - 1 = negatif  
- **Range Nilai 8-bit**:  
  - Positif: \(0\) hingga \(2^{7}-1 = 127\)  
  - Negatif: \(-1\) hingga \(-2^7 = -128\)  

##### **8.2. Konversi Desimal → Two's Complement**  
1. Untuk bilangan positif: konversi langsung ke biner.  
2. Untuk bilangan negatif:  
   a. Konversi nilai absolut ke biner.  
   b. Inversi semua bit (0 jadi 1, 1 jadi 0).  
   c. Tambahkan 1.  

**Contoh**: \(-9_{(10)}\) dalam 8-bit:  
```
Nilai absolut: 9 = 00001001₂
Inversi: 11110110
Tambahkan 1: 11110110 + 1 = 11110111₂
```

**Diagram Two's Complement**:  
```mermaid
graph LR
    A[Bilangan Negatif] --> B[Konversi Nilai Absolut ke Biner]
    B --> C[Inversi Bit]
    C --> D[Tambah 1]
    D --> E[Two's Complement]
```

##### **8.3. Contoh Representasi 8-bit**  
| Desimal | Biner         | 
|---------|---------------|
| +127    | 01111111      |
| +1      | 00000001      |
| 0       | 00000000      |
| -1      | 11111111      |
| -128    | 10000000      |

---

#### **9. Representasi Kode (Code Forms)**  
##### **9.1. BCD (Binary-Coded Decimal)**  
- Setiap digit desimal diwakili 4 bit biner.  
- **Contoh**: \(317_{(10)} = \underbrace{3}_{0011} \underbrace{1}_{0001} \underbrace{7}_{0111} = 001100010111_{\text{BCD}}\)  

##### **9.2. BCO (Binary-Coded Octal)**  
- Setiap digit oktal diwakili 3 bit biner.  
- **Contoh**: \(634_{(8)} = \underbrace{6}_{110} \underbrace{3}_{011} \underbrace{4}_{100} = 110011100_{\text{BCO}}\)  

##### **9.3. BCH (Binary-Coded Hexadecimal)**  
- Setiap digit heksadesimal diwakili 4 bit biner.  
- **Contoh**: \(31AF_{(16)} = \underbrace{3}_{0011} \underbrace{1}_{0001} \underbrace{A}_{1010} \underbrace{F}_{1111} = 0011000110101111_{\text{BCH}}\)  

**Diagram Konversi Heksadesimal → Biner via BCH**:  
```mermaid
flowchart TB
    Heksa[Heksadesimal] --> BCH[Pecah per Digit]
    BCH --> Kode[Konversi ke 4-bit Biner]
    Kode --> Gabung[Gabungkan Semua Bit]
```

---

#### **10. ASCII Code**  
- Standar pengkodean karakter (huruf, angka, simbol) menggunakan 7/8 bit.  
- **Contoh**:  
  - 'A' = \(65_{(10)} = 1000001_2\)  
  - '0' = \(48_{(10)} = 0110000_2\)  

**Tabel ASCII Singkat**:  
| Karakter | Kode Biner | Heksadesimal |
|----------|------------|--------------|
| A        | 1000001    | 41           |
| a        | 1100001    | 61           |
| CR       | 0001101    | 0D           |

---

#### **11. Aplikasi dalam Arsitektur Komputer**  
##### **11.1. CPU Z80**  
- **Register 8-bit**: Menyimpan data dalam format two's complement.  
- **Instruksi ADD**: Operasi aritmetika langsung pada biner.  
  Contoh: \(00000011_2 + 11111101_2 = 00000000_2\) (3 + (-3) = 0)  

##### **11.2. Memori**  
- **Alamat Memori**: Direpresentasikan dalam heksadesimal (contoh: 0x1A3F).  
- **Data Penyimpanan**: Disimpan sebagai biner, dibaca sebagai heksadesimal untuk debugging.  

**Diagram Interaksi CPU-Memori**:  
```mermaid
sequenceDiagram
    CPU->>Memori: Kirim Alamat (Heksa)
    Memori-->>CPU: Kirim Data (Biner)
    CPU->>ALU: Proses Data (Two's Complement)
```

---

#### **12. Studi Kasus: Konversi Kompleks**  
**Soal**: Konversi \(4B2.1A6_{16}\) ke biner, oktal, dan desimal.  

**Solusi**:  
1. **Heksadesimal → Biner (via BCH)**:  
   \(4_{16} = 0100\), \(B_{16} = 1011\), \(2_{16} = 0010\), \(1_{16} = 0001\), \(A_{16} = 1010\), \(6_{16} = 0110\)  
   → \(0100  1011  0010.0001  1010  0110_2\)  

2. **Biner → Oktal (via BCO)**:  
   Kelompok 3 bit: \(010 \ 010 \ 110 \ 010.000 \ 110 \ 100 \ 110\)  
   → \(2 \ 2 \ 6 \ 2.0 \ 6 \ 4 \ 6_8 = 2262.0646_8\)  

3. **Oktal → Desimal**:  
   \(2262.0646_8 = 2 \times 8^3 + \cdots + 6 \times 8^{-4} = 1202.103_{(10)}\)  

---

#### **13. Latihan Praktis**  
1. Konversi \(11001100_2\) ke desimal.  
   **Jawab**: \(204_{(10)}\)  
2. Representasi two's complement dari \(-120_{(10)}\) dalam 8-bit.  
   **Jawab**: \(10001000_2\)  
3. Konversi \(0.65625_{(10)}\) ke biner pecahan.  
   **Jawab**: \(0.10101_2\)  

---

#### **14. Referensi**  
1. Dokumen PDF: *Sistem Bilangan* (Teknik Mikroprosessor).  
2. [CircuitVerse: Binary Representation](https://learn.circuitverse.org/docs/binary-representation/).  
3. Mano, M. M. (2018). *Digital Design*. Pearson.  

```markdown
**Kesimpulan**:  
- Sistem biner adalah tulang punggung komputasi digital.  
- Konversi antar basis memerlukan pemahaman nilai tempat dan algoritma pembagian/perkalian.  
- Representasi two's complement menyederhanakan operasi aritmetika pada hardware.  
```
**Diagram Final: Ekosistem Sistem Bilangan dalam Komputasi**  
```mermaid
graph TD
    User[Input User] -->|Desimal/Heksa| CPU
    CPU -->|Konversi ke Biner| ALU[Arithmetic Logic Unit]
    ALU -->|Operasi Biner| Memori
    Memori -->|Output Biner| Konversi[Konversi ke Desimal/Heksa]
    Konversi --> Output[Output User]
```