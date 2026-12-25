Nama: Shanaya Maudy Ayunda  
Kelas: 3C  
NIM: 1251170085

# MariaDB (Update)  

Perintah UPDATE dipakai untuk mengubah isi data yang sudah ada didalam tabel database MariaDB. Bagian utamanya adalah SET (kolom mana yang diubah dan nilainya) serta WHERE (baris mana yang boleh diubah). Kalau WHERE tidak ditulis, semua baris di tabel akan terubah.

**A. 3 Cara Penulisan (Sintaks)**

**1. Satu tabel (Single-table)**

- Mengubah data di satu tabel saja  

- Bisa pakai PARITITION (pilih partisi tertentu), FOR PORTION OF (ubah rentang periode waktu), ORDER BY (urutan pemrosesan), LIMIT (batas jumlah baris), dan RETURNING (menampilkan nilai lama/baru, tersedia mulai MariaDB 13.0)  

**2. Banyak Tabel (Multiple-table)** 

- Mengubah data di beberapa tabel sekaligus berdasarkan syarat atau relasi tertentu  

- Mendukung WHERE, ORDER BY, dan LIMIT.  

**3. Memakai CTE ( WITH. . . UPDATE)**  

- Tersedia mulai MariaDB 12.3 untuk membuat tabel sementara (SELECT) dili sebelum menjalankan UPDATE pada tabel asli  

- Tabel CTE bersifat read-only (tidak bisa langsung di UPDATE)  


**B. 2. Opsi Tambahan & Aturan Penting**

| Fituropsi | Maksud |
| ----- | ----- |
| DEFAULT | Mengembalikan kolom ke nilai bawaaanya |
| LOW_PRIORITY | Menunda eksekusi sampai tidak ada proses baca di tabel (berlaku pada storage engine dengan table-level locking seperti MyISAM, MEMORY, MERGE) |
| IGNORE | Tidak menghentikan perintah saat ada error: konflik duplikat dilewati, dan salah tipe data disesuaikan ke nilai valid terdekat |
| OLD_VALUE() | Dipakai di RETURNING untuk melihat nilai sebelum diubah (bersanding dengan nilai baru) |
| Urutan isi ulang | Pada satu tabel, nilai dihitung dari kiri ke kanan; pada banyak tabel, urutannya tidak dijamin kecuali SIMULTANEOUS-ASSIGMENT aktif. |
| Hak Akses | Membutuhkan izin UPDATE unruk kolom yang diubah, dan SELECT untuk kolom yang hanya dibaca |


  Contoh Singkat:

- Ubah satu tabel:  
   UPDATE table_name SET column1 = value1, column2 = value2 WHERE id=100;  

- Ubah dan lihat nilai lama vs baru (MariaDB 13,0+):  
  UPDATE t SET a=a+1 RETURNING OLD_VALUE (a) AS old, a AS new;  


- Ubah data yang merujuk ke tabel itu sendiri:  
  Misalnya menaikkan c1 sebesar 1 hanyq pada baris dengan c2 terbesar di tabel t1.  

- Ubah banyak tabel:  
  Menyamakan/mengaitkan kolom antar tabel (seperti tab1 dan tab2) lalu mengubah nilainya.  

- CTE satu/ banyak tabel:  
  Menyiapkan hasil SELECT di WITH cte1 . . . lalu memakainya untuk meperbarui tabel target


**C. Contoh MariaDB (UPDATE)**

Contoh database perpustakaan menggunakan dua tabel yaitu tabel buku dan tabel peminjaman  
Tabel buku

| id_buku | judul | stok | harga |
| :---- | :---- | :---- | :---- |
| 1 | Laskar Pelangi | 10 | 75000 |
| 2 | Bumi | 8 | 85000 |
| 3 | Laut Bercerita | 5 | 90000 |
| 4 | Negeri 5 Menara | 12 | 80000 |

Tabel Peminjaman

| id_peminjaman | id_buku | status |
| :---- | :---- | :---- |
| 1 | 1 | Dipinjam |
| 2 | 2 | Dikembalikan |
| 3 | 3 | Dikembalikan |

**1. Mengubah Satu Data  Menggunakan UPDATE**

Contoh untuk mengubah jumlah stok buku berdasarkan ID buku

**Source Code**

```sql
UPADTE buku
SET stok = 15
WHERE id_buku = 1;
```
**Lihat Hasilnya**

```sql
SELECT * FROM buku
WHERE id_buku = 1;
```

**Hasil** 

| id_buku | judul | stok | harga |
| :---- | :---- | :---- | :---- |
| 1 | Laskar Pelangi | 15 | 75000 |

**Penjelasan:** UPDATE digunakan untuk mengubah data yang sudah ada di dalam abel, pada bagian SET stok = 15 berarti jumlah stok diubah menjadi 15. Nah untuk WHERE id_buku = 1 untuk mastikan hanya buku dengan ID 1 yang diubah.

**2. Mengubah Beberapa Kolom Sekaligus**

Contoh mengubah stok dan harga buku dalam satu perintah UPDATE.

**Source Code**

```sql
UPADTE buku
SET stok = 20
    harga = 95000
WHERE id_buku = 2;
```
**Lihat Hasilnya**

```sql
SELECT * FROM buku
WHERE id_buku = 2;
```

**Hasil** 

| id_buku | judul | stok | harga |
| :---- | :---- | :---- | :---- |
| 2 | Bumi | 20 | 95000 |

**Penjelasan:** Disini SET berisi dua kolom yang mau diubah ada stok dan harga. Nah dua-duanta bisa diperbarui bersama-sama dengan satu perintah UPDATE. Disini kondisi WHERE memastikan perubahan hanya berlaku untuk buku dengan ID 2

**3. Mengubah Data Berdasarkan Kondisi WHERE**

Contoh pada perubahan harga semua buku yang memilki stok kurang dari 10.

**Source Code**

```sql
UPADTE buku
SET harga = 100000
WHERE stock < 10;
```
**Lihat Hasilnya**

```sql
SELECT * FROM buku
WHERE stok <10;
```

**Hasil** 


| id_buku | judul | stok | harga |
| :---- | :---- | :---- | :---- |
| 2 | Bumi | 12 | 100000 |
| 3 | Laut Bercerita | 5 | 100000 |

**Penjelasan:** WHERE stok < 10 dipakai untuk memilih buku yang jumlah stoknya kurang dari 10. Semua buku yang memenuhi kondisi tersebut akan terjadi perubahan harga menjadi 100000. Sehingga satu perintah UPDATE bisa mengubah beberapa baris sekaligus jika memenuhi kondisi yang ditentukan.

**4. Mengubah ORDER BY dan LIMIT**

Contoh untuk menaikkan stok satu buku dengan jumlah stok paling sedikit.

**Source Code**

```sql
UPADTE buku
SET stock = stock + 5
ORDER BY stock ASC
LIMIT 1;
```
**Lihat Hasilnya**

```sql
SELECT * FROM buku;
```

**Hasil**

| id_buku | judul | stok | harga |
| :---- | :---- | :---- | :---- |
| 1 | Laskar Pelangi | 15 | 75000 |
| 2 | Bumi | 8 | 95000 |
| 3 | Laut Bercerita | 10 | 100000 |
| 4 | Negeri 5 Menara | 12 | 80000 |

**Penjelasan:** Disini mengurutkan data dari jumlah stok paling sedikit dengan ORDER BY stock ASC. lalu membatasi perubahan yang hanya pada satu baris pertama dengan LIMIT 1. Perintah stok = stok + 5 bearti jumlah stok buku ditambah 5.

**5. Mengubah Data pada Dua Tabel (Multiple-table UPDATE)** 

Contoh untuk mengubah status peminjaman berdasarkan judul buku yang dipinjam

**Source Code**

```sql
UPDATE buku, peminjaman
SET peminjaman.status = 'Dikembalikan'
WHERE buku.id_buku = peminjaman.id_buku
AND buku.judul = 'Bumi';
```
**Lihat Hasilnya**

```sql
SELECT buku.judul, peminjaman.status
FROM buku
JOIN peminjaman
ON buku.id_buku + peminjaman.id_buku;
```

**Hasil**

| judul | status |
| :---- | :---- |
| Laskar Pelangi | Dipinjam |
| Bumi | Dikembalikan |
| Laut Bercerita | Dikembalikan |

**Penjelasan:** Pada contoh ini UPDATE digunakan untuk mengubah data yang melibatkan dua tabel, yaitu buku dan peminjaman. Kondisi buku.id_buku = peminjaman.id_buku menghubungkan kedua tabel berdasaran ID buku. Selanjutnya kondisi buku.judul = 'Bumi' nentuin data buku yang ingin diperbarui. Status peminjaman buku Bumi lalu diubah jadi dikembalikan.












  



  
