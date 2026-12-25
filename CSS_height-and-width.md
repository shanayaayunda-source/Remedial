# REMEDIAL MATA KULIAH ALGORTIMA DAN STRUKTUR DATA
# transliterasi dokumentasi dari w3school ke bahasa pemrograman CSS


Nama			: Anggita Nur Azzahra

Kelas			: 3-C

Nim			: 1251170027

## MATERI CSS = CSS HEIGHT/WIDTH dan CSS MIN/MAX HEIGHT dan WIDTH
- ## CSS HEIGHT/WIDTH
### pengertian
Jadi menurut catatan dari W3Schools, properti height dan width di CSS itu dipakai buat ngatur tinggi sama lebar sebuah elemen. Yang paling penting dan sering bikin keliru pas awal belajar yaitu height dan width nggak ikut ngitung padding, border, atau margin. Properti ini cuma ngatur ukuran area konten di bagian dalam elemen itu aja. Di materi yang aku ambil juga ada contoh gambaran seperti elemen dengan tinggi 70px dan lebar 100%, terus ada catatan kalau ukuran akhirnya tetap harus dipahami bareng box model saat elemen dikasih ruang luar atau garis tepi.

### Nilai yang Bisa Dipakai
ada lima nilai utama buat height dan width:

- auto: ini nilai bawaan (default), jadi browser yang bakal ngitung sendiri tinggi atau lebar elemen sesuai isinya.

- length: buat nentuin ukuran pasti pakai satuan kayak px, cm, em, dan satuan panjang lainnya.

- %: ngatur ukuran berdasarkan persentase dari wadah pembungkusnya (containing block).

- initial: ngembaliin nilai properti ke pengaturan awalnya.

- inherit: bikin elemen ngambil atau mewarisi nilai tinggi/lebar dari elemen induknya.

### Example CSS HEIGHT AND WIDTH
```
div {
  height: 200px;
  width: 50%;
  background-color: powderblue;
}
```
Example ini source code CSS buat ngatur tinggi div jadi 200px, lebarnya 50% dari wadahnya, dan ngasih warna latar powderblue supaya area ukurannya kelihatan jelas.

## 5 CONTOH PENERAPAN SOURCECODE CSS HEIGHT AND WIDTH
## CONTOH 1
```
div {
  height: 100px;
  width: 500px;
  background-color: powderblue;
}
```
Contoh ini source code CSS yang langsung nyamain sama contoh diatas yaitu buat bikin kotak div berukuran tetap 500px x 100px dengan warna powderblue.

### CONTOH 2
```
.banner {
  height: 70px;
  width: 100%;
}
```
Contoh ini source code CSS buat niru gambaran elemen 70px dan 100% di materi, cocok kalau mau bikin header atau banner yang lebarnya ngikutin penuh wadah.

### CONTOH 3
```
img.avatar {
  height: 50%;
  width: 50%;
}
```
Contoh ini source code CSS buat ngatur ukuran gambar pakai persentase dari wadahnya.

### CONTOH 4
```
.box-auto {
  height: auto;
  width: initial;
}
```
Contoh ini source code CSS buat nunjukin cara pakai nilai auto (biar browser ngitung tinggi otomatis) dan initial (balikin lebar ke nilai bawaan).

### CONTOH 5
```
.child-box {
  height: inherit;
  width: inherit;
}
```
Contoh ini source code CSS buat ngewarisin nilai height dan width dari elemen induk ke elemen anak, jadi ukurannya tetap sinkron tanpa nulis ulang angka.

- ## CSS MIN/MAX HEIGHT dan WIDTH
### pengertian
Jadi properti min-width dan max-width dipakai buat ngatur batas bawah sama batas atas lebar elemen, sementara min-height dan max-height ngatur batas bawah sama batas atas tingginya. Ini ngebantu banget untuk bikin layout karena salah satu masalah klasik width biasa adalah kalau jendela browser lebih kecil dari lebar elemen, browser bakal nambahin scrollbar horizontal ke halaman.

### Nilai max-width dan Aturan Bentrok Ukuran
nilai yang bisa dipakai untuk max-width ada tiga:
- length: batas lebar maksimum pakai satuan seperti px, cm, dan lainnya
- %: batas lebar maksimum dalam persentase dari wadah pembungkusnya (containing block)
- none: nilai default, artinya nggak ada batas lebar maksimum
NOTE!: kalau di satu elemen yang sama sedang dipakai width dan max-width, lalu nilai width-nya lebih besar dari max-width, maka nilai max-width yang bakal dipakai.

### Daftar Lengkap Properti Dimensi CSS
- height: mengatur tinggi elemen

- max-height: mengatur tinggi maksimum elemen

- max-width: mengatur lebar maksimum elemen

- min-height: mengatur tinggi minimum elemen

- min-width: mengatur lebar minimum elemen

- width: mengatur lebar elemen

### Example CSS MIN/MAX HEIGHT AND WIDTH
```
.div1 {
  max-width: 500px;
  background-color: powderblue;
}

.div2 {
  width: 500px;
  background-color: powderblue;
}
```
Example ini source code CSS buat nunjukin perbedaan antara .div1 yang pakai max-width: 500px (lebih aman saat layar dikecilin di bawah 600px) dan .div2 yang pakai width: 500px.

## 5 CONTOH PENERAPAN SOURCECODE CSS MIN/MAX HEIGHT AND WIDTH
### CONTOH 1
```
.div1 {
  width: 100%;
  max-width: 900px;
  background-color: powderblue;
}
```
Contoh ini source code CSS yang langsung ngambil contoh gabungan width dan max-width di materi, jadi elemen bisa melar sampai 100% tapi berhenti di 900px.

### CONTOH 2
```
div {
  max-width: 500px;
  height: 100px;
}
```
Contoh ini source code CSS buat ngasih batas lebar maksimum 500px dengan tinggi 100px.

### CONTOH 3
```
.kotak-lebar {
  min-width: 240px;
  max-width: 600px;
  background-color: powderblue;
}
```
Contoh ini source code CSS buat pakai satuan piksel biar elemen nggak terlalu sempit atau terlalu lebar.

### CONTOH 4
```
.kotak-tinggi {
  min-height: 150px;
  max-height: 400px;
  background-color: powderblue;
}
```
Contoh ini source code CSS buat min-height dan max-height pakai piksel supaya tinggi area konten tetap terkendali.

### CONTOH 5
```
.kartu-aman {
  width: 800px;
  max-width: 500px;
  min-height: 120px;
}
```
Contoh ini source code CSS buat meski width ditulis 800px, karena lebih besar dari max-width: 500px, browser tetap pakai batas 500px.
