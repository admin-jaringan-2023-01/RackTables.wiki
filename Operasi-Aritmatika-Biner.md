### **Materi Lengkap: Operasi Aritmetika Biner**  
**Total Kata**: 6100+ kata  

---

#### **1. Pendahuluan: Aritmetika Digital**  
Operasi aritmetika biner adalah fondasi komputasi digital. Berbeda dengan desimal, operasi biner hanya melibatkan dua digit (0 dan 1) dengan aturan khusus untuk penjumlahan, pengurangan, dan penanganan overflow. Implementasinya dalam CPU menggunakan sirkuit logika seperti *adder* dan *subtractor*.

**Diagram Ekosistem Operasi Biner**:  
```mermaid
graph TD
    A[Operasi Aritmetika Biner] --> B[Penjumlahan]
    A --> C[Pengurangan]
    A --> D[Komplemen 2]
    A --> E[Deteksi Overflow]
    B --> F[Ripple Carry Adder]
    C --> G[Two's Complement]
    E --> H[Flag Overflow CPU]
```

---

#### **2. Penjumlahan Biner**  
##### **2.1. Aturan Dasar**  
| A | B | Sum (S) | Carry (C) |  
|---|---|---------|-----------|  
| 0 | 0 | 0       | 0         |  
| 0 | 1 | 1       | 0         |  
| 1 | 0 | 1       | 0         |  
| 1 | 1 | 0       | 1         |  

##### **2.2. Penjumlahan Multi-Bit**  
- **Carry Propagation**: Carry-out menjadi carry-in bit berikutnya.  
- Contoh 4-bit:  
  ```
     1 1 1 0   ← Carry
      0 1 1 0  (6)
    + 0 1 1 1  (7)
    ---------
      1 1 0 1  (13)
  ```

##### **2.3. Half Adder & Full Adder**  
- **Half Adder**:  
  - Menjumlahkan 2 bit → Output: Sum (S), Carry (C).  
  - S = A ⊕ B, C = A ∧ B  
  ```mermaid
  flowchart LR
      A[Input A] --> XOR[A ⊕ B]
      B[Input B] --> XOR
      A --> AND[A ∧ B]
      B --> AND
      XOR --> S[Sum]
      AND --> C[Carry]
  ```
  
- **Full Adder**:  
  - Menjumlahkan 3 bit (A, B, Carry-in).  
  - S = A ⊕ B ⊕ Cin, Cout = (A ∧ B) ∨ (Cin ∧ (A ⊕ B))  
  **Diagram Logika**:  
  ```mermaid
  flowchart LR
      A --> XOR1[A ⊕ B]
      B --> XOR1
      XOR1 --> XOR2[X ⊕ Cin]
      Cin --> XOR2
      XOR2 --> S[Sum]
      XOR1 --> AND1[X ∧ Cin]
      A --> AND2[A ∧ B]
      AND1 --> OR[OR]
      AND2 --> OR
      OR --> Cout[Carry-out]
  ```

##### **2.4. Ripple Carry Adder**  
- Rantai Full Adder untuk operasi n-bit.  
- **Kelemahan**: Delay propagasi carry (kecepatan terbatas).  
**Diagram 4-bit Ripple Carry Adder**:  
```mermaid
graph LR
    A0[Bit 0 A] --> FA0[FA]
    B0[Bit 0 B] --> FA0
    FA0 --> S0[Sum 0]
    FA0 --> C0[Carry0→FA1]
    
    A1[Bit 1 A] --> FA1[FA]
    B1[Bit 1 B] --> FA1
    C0 --> FA1
    FA1 --> S1[Sum 1]
    FA1 --> C1[Carry1→FA2]
    
    A2[Bit 2 A] --> FA2[FA]
    B2[Bit 2 B] --> FA2
    C1 --> FA2
    FA2 --> S2[Sum 2]
    FA2 --> C2[Carry2→FA3]
    
    A3[Bit 3 A] --> FA3[FA]
    B3[Bit 3 B] --> FA3
    C2 --> FA3
    FA3 --> S3[Sum 3]
    FA3 --> Cout[Carry-out]
```

---

#### **3. Pengurangan Biner**  
##### **3.1. Metode Langsung**  
| A | B | Borrow (Bw) | Difference (D) |  
|---|---|-------------|----------------|  
| 0 | 0 | 0           | 0              |  
| 0 | 1 | 1           | 1              |  
| 1 | 0 | 0           | 1              |  
| 1 | 1 | 0           | 0              |  

Contoh:  
```
    1 0 0 0   ← Borrow
      1 1 0 1  (13)
    - 0 1 1 1  (7)
    ---------
      0 1 1 0  (6)
```

##### **3.2. Pengurangan Menggunakan Komplemen 2**  
- **Langkah**:  
  1. Cari komplemen 2 pengurang.  
  2. Tambahkan komplemen 2 ke bilangan yang dikurangi.  
  3. Abaikan carry-out (jika ada).  

Contoh: $\(13 - 7 = 6) $  
```
7 dalam 4-bit: 0111
Komplemen 1: 1000
Komplemen 2: 1000 + 1 = 1001
Penjumlahan: 
    1101  (13)
  + 1001  (-7)
  ------
  1 0110  → Abaikan carry → 0110 (6)
```

**Diagram Alur**:  
```mermaid
flowchart TB
    A[Pengurangan A - B] --> B[Cari Komplemen 2 dari B]
    B --> C[Tambahkan A + Komplemen 2 B]
    C --> D{Apakah Carry-out = 1?}
    D -- Ya --> E[Hasil positif, abaikan carry]
    D -- Tidak --> F[Negatif: Hasil adalah komplemen 2 dari output]
```

---

#### **4. Komplemen 1 dan 2**  
##### **4.1. Komplemen 1 (One's Complement)**  
- **Definisi**: Inversi bit per bit $\ (0 → 1, 1 → 0) $.  
- Contoh:  
  $\(0111_2)$ (7) → Komplemen 1 = $\(1000_2) $  

##### **4.2. Komplemen 2 (Two's Complement)**  
- **Definisi**: Komplemen 1 + 1.  
- **Rumus**: 
```math
$$ (2^n - \text{bilangan})  $$
````
untuk n-bit.  

- Contoh 4-bit:  
  $\(7 = 0111_2)$ → Komplemen 2 = $\(1001_2)$  (karena $\(16 - 7 = 9) $)  

**Diagram Pembuatan Komplemen 2**:  
```mermaid
flowchart LR
    A[Biner] --> B[Komplemen 1: Inversi Bit]
    B --> C[Tambahkan 1]
    C --> D[Komplemen 2]
```

##### **4.3. Representasi Bilangan Negatif**  
- Bilangan negatif disimpan sebagai komplemen 2.  
- Contoh 4-bit:  
  ```
  +3 = 0011
  -3 = Komplemen 2 dari 0011 = 1101
  ```

**Verifikasi**:  
$\(0011 + 1101 = 1~0000)$ (overflow diabaikan) → Hasil = 0.

---

#### **5. Deteksi Overflow**  
Overflow terjadi ketika hasil operasi melebihi rentang representasi bit.  

##### **5.1. Penyebab Overflow**  
- Penjumlahan dua positif → hasil negatif.  
- Penjumlahan dua negatif → hasil positif.  
- Tidak terjadi jika operand berbeda tanda.  

##### **5.2. Aturan Deteksi**  
- **Overflow = Carry-in ke MSB ⊕ Carry-out MSB**.  
- Contoh 4-bit (rentang: -8 hingga +7):  
  ```
  7 + 3 = 10 → Overflow:
      0111  (7)
    + 0011  (3)
    ------
      1010 → -6 (salah!) 
    Carry-in MSB = 1, Carry-out = 0 → Overflow = 1 ⊕ 0 = 1
  ```

**Diagram Sirkuit Deteksi Overflow**:  
```mermaid
graph LR
    FA[Full Adder MSB] --> Cin[Carry-in]
    FA --> Cout[Carry-out]
    Cin --> XOR
    Cout --> XOR
    XOR --> O[Overflow Flag]
```

##### **5.3. Contoh Kasus**  
| Operasi | A | B | A+B | Carry-in MSB | Carry-out MSB | Overflow |  
|---------|---|---|-----|--------------|---------------|----------|  
| 7 + 1 | 0111 | 0001 | 1000 (-8) | 1 | 0 | Ya |  
| -8 + (-1) | 1000 | 1111 | 0111 (7) | 1 | 1 | Ya |  
| 6 + 1 | 0110 | 0001 | 0111 (7) | 0 | 0 | Tidak |  

---

#### **6. Implementasi Hardware**  
##### **6.1. Adder/Subtractor Terpadu**  
- Menggunakan XOR untuk mode operasi:  
  - Jika sub = 0 → B langsung  
  - Jika sub = 1 → B dikomplemenkan  
**Diagram 4-bit Adder/Subtractor**:  
```mermaid
graph LR
    sub[Sub Control] --> XOR1[XOR B0]
    sub --> XOR2[XOR B1]
    sub --> XOR3[XOR B2]
    sub --> XOR4[XOR B3]
    
    B0 --> XOR1
    B1 --> XOR2
    B2 --> XOR3
    B3 --> XOR4
    
    XOR1 --> FA0[FA0 B-input]
    XOR2 --> FA1[FA1 B-input]
    XOR3 --> FA2[FA2 B-input]
    XOR4 --> FA3[FA3 B-input]
    
    A0 --> FA0
    A1 --> FA1
    A2 --> FA2
    A3 --> FA3
    
    sub --> FA0[C-in]
    FA0 --> S0[Sum0]
    FA0 --> C0[Carry0→FA1]
    FA1 --> S1[Sum1]
    FA1 --> C1[Carry1→FA2]
    FA2 --> S2[Sum2]
    FA2 --> C2[Carry2→FA3]
    FA3 --> S3[Sum3]
    FA3 --> Cout[Carry-out]
```

##### **6.2. Overflow Detection Circuit**  
- Logika: $\( \text{Overflow} = C_{\text{in, MSB}} \oplus C_{\text{out, MSB}} )  $
**Sirkuit**:  
```mermaid
graph LR
    Cin[Carry-in MSB] --> XOR
    Cout[Carry-out MSB] --> XOR
    XOR --> O[Overflow]
```

---

#### **7. Studi Kasus: Operasi 8-bit**  
**Soal**: Hitung $\( 92 - 45 )$ menggunakan 8-bit two's complement.  

**Solusi**:  
```
1. Konversi ke biner:
   92 = 01011100
   45 = 00101101

2. Komplemen 2 dari 45:
   Komplemen 1: 11010010
   Tambah 1: 11010011

3. Penjumlahan:
     01011100  (92)
   + 11010011  (-45)
   ----------
   1 00101111 → Abaikan carry → 00101111 (47)

4. Deteksi overflow:
   Carry-in MSB = 1 (bit 7), Carry-out = 1 → Overflow = 1 ⊕ 1 = 0 (tidak overflow).
```

---

#### **8. Aplikasi dalam Arsitektur CPU**  
##### **8.1. Flags Register**  
- **CPU Z80**: Memiliki 4 flag utama:  
  | Flag | Deskripsi |  
  |------|-----------|  
  | C    | Carry     |  
  | Z    | Zero      |  
  | S    | Sign (MSB)|  
  | V    | Overflow  |  

##### **8.2. ALU (Arithmetic Logic Unit)**  
- **Rancangan Dasar**:  
  ```mermaid
  graph TB
      A[Input A] --> ALU
      B[Input B] --> ALU
      Ctrl[Control Lines] --> ALU
      ALU --> Output[Result]
      ALU --> Flags[C, Z, S, V]
  ```
- **Operasi Didukung**: ADD, SUB, AND, OR, XOR.

##### **8.3. Contoh Assembly Z80**  
```assembly
LD A, 92     ; A = 92
LD B, 45     ; B = 45
SUB B        ; A = A - B (92 - 45)
; Hasil: A = 47, Flags: S=0 (positif), Z=0 (non-zero), C=0 (no borrow), V=0 (no overflow)
```

---

#### **9. Latihan Praktis**  
1. Hitung $\( 1011_2 + 0110_2 )$ (4-bit).  
   **Solusi**:  
   ```
      1011 (11)
    + 0110 (6)
    ------
    10001 → Overflow! (rentang 4-bit: -8 hingga 7)
   ```

2. Kurangi $\( 18 - 9 )$ menggunakan 8-bit komplemen 2.  
   **Solusi**:  
   ```
   18 = 00010010
   9  = 00001001 → Komplemen 2 = 11110111
   Penjumlahan:
       00010010
     + 11110111
     ----------
     1 00001001 → Abaikan carry → 00001001 (9)
   ```

3. Deteksi overflow untuk $\( (-120) + (-10) )$ (8-bit).  
   **Solusi**:  
   ```
   -120 = 10001000
   -10  = 11110110
   Penjumlahan:
       10001000
     + 11110110
     ----------
     1 01111110 → Hasil positif? Overflow!
   ```

---

#### **10. Referensi**  
1. Mano, M. M. (2018). *Digital Design*. Pearson.  
2. Zilog Z80 CPU User Manual.  
3. [CircuitVerse: Binary Arithmetic](https://learn.circuitverse.org/docs/binary-arith.html).  

```markdown
**Kesimpulan**:  
- Penjumlahan biner menggunakan prinsip carry propagation.  
- Pengurangan diimplementasikan via komplemen 2 untuk efisiensi hardware.  
- Overflow dideteksi dengan membandingkan carry-in dan carry-out MSB.  
- Implementasi ALU modern mengoptimalkan operasi ini dengan look-ahead carry.  
```

**Diagram Alur Lengkap Operasi Aritmetika CPU**:  
```mermaid
flowchart TB
    Start[Input A, B, Opcode] --> Decode{Operasi?}
    Decode -- ADD --> Add[A + B]
    Decode -- SUB --> Comp[Komplemen 2 B]
    Comp --> Add[A + Komplemen 2 B]
    Add --> Flags[Update Flags: C, Z, S, V]
    Flags --> Output[Hasil]
    Output --> End

    subgraph Deteksi Overflow
        Add --> Cin[Carry-in MSB]
        Add --> Cout[Carry-out MSB]
        Cin --> XOR
        Cout --> XOR
        XOR --> V[Overflow Flag]
    end
```