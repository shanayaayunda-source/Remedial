Nama: Shanaya Maudy Ayunda  
Kelas: 3C  
NIM: 1251170085

# Java OOP, Java Classes and Object, dan Java Classes Atribute

## A. Java Object Oriented Program  
   OOP adalah Object-Oriented Programming atau pemograman yang berorientasi objek. Jika pemograman prosedural berfokus pada penulisan langkah/fungsi untuk mengolah data, OOP menyusun program jadi objek yang menyimpan data sekaligus perilaku (method) di dalamnya. OOP memiliki beberapa kelebihan seperti memberi struktur program yang lebih jelas, membantu menerapkan prinsip DRY (Dont Repeat Yourselfl) atau jangan mengulang kode yang sama jadi kode lebih mudah dirawat, diubah dan didebug. juga ketika pembuatan aplikasi yang bisa dipakai ulang dengan kode yang lebih sedikit dan waktu pengembangan yang lebih singkat.   

Kelas (Class) dan Objek (Object) adalah 2 inti utama OOP dimana class adalah cetakan atau rancangan, tapi cetakannya sendiri belum berwujud sehingga nilainya masih kosong. Sedangkan objek adalah wujud nyata dari class tersebut yang ketika objek dibuat maka bakal mewarisi variael dan method dari classnya

## B. Java Classes and Object  
   Java adalah bahasa pemograman berorientasi objek jadi hampir semuanya berkaitan dengan class dan object serta atribut dan methodnya. Contohnya mobil di dunia nyata itu sebuah objek yang punya atribut seperti berat dan warna juga aksi/methodnya itu menyetir atau mengerem. Class berfungsi seperti blueprint untuk buat objek.  
1. Membuat Class 
   Untuk buat class pakai kata kunci class. nama class sebaiknya kapital pada huruf awalnya sana nama file .java harus sama dengan nama classnya. contohnya Main.java untuk public class main.

2. Membuat Object dan Banyak Object
   Setelah buat class objek dibuat pakai kata kunci new. Bisa juga buat lebih dari satu obje dari class yang sama.

3. Menggunakan Beberapa Class
   Class dan method main() bisa dipiah ke file yang beda supaya kode lebih rapi. Satu class nyimpan atribut/method misalnya main.java, class lain nyimpan main() untuk jalanin program misalnya second.java, setelah dikompilasi pakai javac Main. jawa dan javac Second.java jalani java second buat lihat hasilnya. 

## C. Java Class Atributes   
   Pada Java Class Attributes variabel yang dibuat didalam sebuah class disebut attributes (atribut) dengan nama lain dari atribut yaitu fields.  
1. Accesing Attributes (Mengakses Atribut)
   Untuk memgakses isi atribut, objek dibuat dari class, dan panggil atribut memakai tanda titik (.)

2. Modify Attributes (Mengubah Nilai Atribut)
   Nilai atribut diisi baru atau ditimpa (override) setelah objek dibuat. Dengan mengisi nilai awal yang belum ditentukan dan menimpa nilai yang sudah ada. Jika tidak ingin nilai atribut diubah yaitu dengan  mengunci nilai dengan final  nilai tetap seperti PI (3.14159…). Final tersebut termasuk modifier 

3. Multiple Objects (Banyak Objek)
   Membuat  beberapa objek dari satu class yaitu mengubah atribut di satu objek tidak mengubah di atribut objek lainnya.

4. Multiple Attributes (Banyak Atribut)
   Didalam satu class boleh memiliki banyak atribut dengan tipe data yang berbeda

## D.  Java Class Methods

   Java Class Methods dibuat didalam sebuah class dan dipakai untuk menjalankan aksi tertentu. Contohnhya, myMethod () mencetak jika teks dipanggil. Memanggil method yaitu ditulis namanya lalu tambhakan tanda kurung () dan titik koma ;.

1. Acces Methods With an  Objects (Mengakses Method Lewat Objek)
   Salah satu contohya yang di materi ini dibuat class Main dengan dua metthod:fullThottle() untuk nyetak pesan kecepatan penug dan speed(int maxSpeed) untuk nerima parameter angka lalu nyetak batas kecepatan. Setelah objek myCar dibuat dengan new, method dipanggil pakai tanda titik (.): myCar.fullThrottle(); dan myCar.s(200) ;. Outputnya adalah “The car is going as fast as it can!” dan "Max speed is 200". Hal yang perlu diingat adalah tanda titik (.) dipakai buat akses atribut ataupun method milik objek, memanggil method selalu memakai namaMethod(); dan nama class harus cocok dengan nama fileny misalnya Main di Main.java.

2. Using Multiple Classes (Menggunakan Banyak Class)
   Praktik yang umum adalah menyimpan definisi class di satu file, lalu membuat objek dan menjalankannya dari class lain di folder yang sama. (Main.Java dan Second.java)

## E. Contoh Penggunaan Program Java

**1. Membuat Class dan Object**

Membuat Class bernama buku dan membuat object dari class tersebut.

**Source Code**
```java
public class Main {
    static class Buku {
        String judul = "Laskar Pelangi";
    }

    public static void main(String[] args) {
        Buku bukuSaya = new Buku();

        System.out.println("Judul Buku: " + bukuSaya.judul);
    }
}
```

**Output:** Judul Buku: Laskar Pelangi

**Penjelasan:** Disini buku jadi class atau cetakan untuk buat object terus bukuSaya itu object yang dibuat pakai jata kunci new. Object tersebut bisa dipakai buat akses atribut judul yang ada di dalam class buku

   **2. Membuat Beberapa Object dari Satu Class**

Membuat beberapa object mahasiswa dari classs yang sama.

**Source Code**
```java
public class Main {
    static class Mahasiswa {
        String nama = "Andi";
    }

    public static void main(String[] args) {
        Mahasiswa mhs1 = new Mahasiswa();
        Mahasiswa mhs2 = new Mahasiswa();

        mhs2.nama = "Siti";

        System.out.println(mhs1.nama);
        System.out.println(mhs2.nama);
    }
}
```

**Output:** 

Andi

Siti

**Penjelasan:** Di contoh ini ada dua object mhs1 dan mhs2 yang dibuat dari class mahasiswa. Jadi walaupun dari class yang sama tiap object punya nilai atribut yang beda. Saat nama mhs2 diubah jadi Siti, nama mhs1 tetap Andi

**3. Mengakses dan Mengubah Class Atributes**

Menyimpan Informasi buku dan mengubah nilai atributnya.

**Source Code**
```java
public class Main {
    static class Buku {
        String judul = "Pemrograman Java";
        int harga = 50000;
    }

    public static void main(String[] args) {
        Buku bukuSaya = new Buku();

        bukuSaya.harga = 65000;

        System.out.println("Judul: " + bukuSaya.judul);
        System.out.println("Harga: " + bukuSaya.harga);
    }
}
```

**Output:** 

Judul: Pemograman Java

Harga: 65000

**Penjelasan:** Disini judul dan harga itu attributes yang ada di dalam class Buku. Object bukuSaya dipakai buat akses atribut dengan tanda titik (.) Nilai harga awal 50000 terus diubah jadi 65000 lewat perintah bukuSaya.harga = 65000



**4. Membuat dan Mengambil Class Method**

Contohnya membuat method yang nampilkan infromasi perpustakaan

**Source Code**
```java
public class Main {
    static voind informasiPerpustakaan(){
      System.out.printIn("Selamat Datang di Perpustakaan");
      System.out.printIn("Silakan menari buku yang dibutuhkan.");
    }

    public static void main(String[]args){
      informasiPerpustakaan();
    }
}
```

**Output:** 

Selamat Datang di Perpustakaan

Silakan mencari buku yang dibutuhkan.

**Penjelasan:** Disini informasiPerpustakaan() menjadi method yang dibuat di dalam class Main. Method tersebut berisi perintah buat nampilin infromasi perpustakaan. Supaya perintah di dalamnya bisa dijalankan method harus dipanggil lewat namanya di dalam main().

**5. Mengakses Method melalui Object dan Parameter**

Contoh berikut digunakan untuk menampilkan informasi buku berdasarkan judul dan jumlah halam yang diberikan.

**Source Code**
```java
public class Main {
  public void tampilkanBuku(String judul, int halaman) {
    System.out.printIn("Judul Buku: " + judul);
    System.out.printIn("Jumlah Halaman: " + halaman);
  }

  public static void main(String[] args) {
    Main bukuSaya = new Main ();

    bukuSaya.tampilkanbuku('Bumi",440);
  }
}
```

**Output:** 

Judul Buku: Bumi

Jumlah Halaman : 440

**Penjelasan:** Disini method tampilkanBuku() punya dua parameter, yaitu judul dengan tipe data String dan halaman dengan tipe data int. Object bukuSaya dibuat menggunakan kata kunci new, lalu dipakai untuk manggil method dengan tanda titik (.). Nilai "Bumi" dan 440 diberikan sebagai argumen ketika method dipanggil
