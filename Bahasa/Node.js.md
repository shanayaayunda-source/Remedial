Nama: Shanaya Maudy Ayunda  
Kelas: 3C  
NIM: 1251170085

# Node.js API Aunthenticatication dan Node.js with Frontend Frameworks

**A. Node.js API Aunthentication (Keamanan dan Verifikasi API)**

   Autentikasi API itu proses memastikan siapa sebenarnya klien (aplikasi, browser, atau server) yang minta data ke API Node.js milik kita. Bertujuan untuk keamanan seperti membatasi akses, melindungi data, dan verifikasi identitas serta untuk kebutuhan bisnis seperti analitik pemakaian, penagihan berbasis penggunaan, dan kepatuhan aturan misalnya GDPR atau HIPAA.  

1. Perbandingan Metode Autentikasi   

| Metode | Paling Cocok Untuk | Kerumitan | Tingkat Keamanan |
| :---- | :---- | :---- | :---- |
| Session-Based | Aplikasi web tradisional | Rendah | Menengah |
| JWT (Token-Based) | SPA, aplikasi mobile | Menengah | Tinggi |
| API Keys | Komunikasi antar-server | Rendah | Rendah-Menengah |
| Oauth 2.0 | Akses pihak ketiga | Tinggi | Sangat Tinggi |

2. Jenis-Jenis Metode Autentikasi
    
- Session-Based (Berbasis Sesi): Disini server nyimpan status login pengguna dan ngirim ID sesi lewat cookie. Cocok dipakai pada web klasik, tapi butu penyimpanan sesi di server.  
- JWT/Token-Based: Setelah login si server membuat token berisi data pengguna seperti ID dan role. Klien ngirim token ini di header seperti Autorization: Bearer <token> tanpa server perlu menyimpan sesi  
- Outh 2.0: Standar delegasi login misalnya "Login dengan google", si penggunak bakal diarahain ke penyedia login, menyetujui izin, lalu aplikasi nukar kode jadi access token.  
- API Keys: Kunci rahasia sederhana dimana lewat header -api-key atau query buat ngenalin aplikasi/proyek pemanggil ini sering dipakai antar server dan bisa diatur hal aksesnya (read /write).  
- Basic Authentication: Mengirim username:password yang di-encode Based64 di header Authorizatiom: Basic ... 
- MFA (Multi-Factor Authentication): Menambah lapisan kedua (misalnya kode TOTP 6 digit dari aplikasi authenticator + QR code) selain password  

3. Praktik  Keamanan Utama dan Kombinasi  

- Kata Sandi: Jangan simpan teks polos, gunakan hashing seperti bcrypt atau Argon2, terapkan aturan sandi kuar, dan rotasi berkala.  
- Token: Gunakan acces token berumur pendek (misalnya 15-60 menot) dipandukan dengan refresh token serta daftar blokir (blacklist) saat logout.  
- Jaringan dan aplikasi: Wajib HTTPS, batasi percobaan login (rate limiting), validasi input, atur CORS. pasang seciroty headers (CSP, HSTS,dll), dan catat log audit  
- OAuth 2.0: Gunalan PKCE untuk klien publik, validasi redirect URI, dan simpan client secret dengan aman.  

4. Panduan Cepat Memilih Strategi  
- Public API: API Keys  
- Service-to-service API: JWT (stateless) atau Mutual TLS.  
- Mobile/ Web App API: OAuth 2.0 + JWT  
- Single-Page Application (SPA): JWT dengan refresh token  
- IoT Device API: Sertifikat klien atau API keys


**B. Node.js with Frontend Frameworks (Menghubungkan Backend & Fronted)**

   Memakai Node.js  di backend dan framework JavaScript di fronted memungkinkan satu ekosistem bahasa (JavaScript/TypeScript), berbagi validasi/tipe data, pengelolaan paket yang seragam (npm/yarn), serta pertukaran data JSON yang efisien.  

1. Pola Integrasi Umum  
- API-First Architecture: Backend [Node.js] menyediakan REST/GraphQL API, lalu frontend mengambil datanya.  
- Server-Side Rendering (SSR): Halaman awal dirender di server (misalnya [Next.js] agar SEO dan kecepatan awal lebih baik.  
- Micro-Fronteds: Beberapa aplikasi fronted digabung menjadi satu pengalaman (misalnya Module Federation).

  Contoh Intergrasi dengan 4 Framework:

- React: Pustaka UI berbasis komponen dan Virtual DOM; backend Express biasanya mengaktifkan cors () lalu react memanggil fetch di useEffect.  
- Angular: Framework lengkap berbasis  TypeScript dengan dependecy injection, modul, dan RxJS; komunikasi API memakai HttpClient dan Observable  
- Vue.js : Framework progresif dengan two-way data binding dan komponen .vue yang mengambil data API (misalnya di hook created)  
- Svelte: Mengomplikasi kode menjadi JavaScript murni saat build (tanpa Virtual DOM), ukuran bundle lebih kecil. dan reaktif secara bawaan  

2. Praktik Terbaik Proyek Full-Stack  
- Struktur: Pilih monorepo atau polyrepo, pisahkan folder backend dan fronted, gunakan metode HTTP yang tepat, beri versi API ( /api/v1/. . .), dan gunakan [Socket.io] untuk real-time.  
- Keamanan: Pasang middleware seperti helmet, cors dengan origin tertentu, pembatas ukuran JSON, sanitasi input, dan rate limiting  
- Performa: Di fronted gunakan code splitting, lazy loading, dan service worker, di backend gunakan caching (Redis/Memcached), indeks database, connection pooling, dan kompresi  
- Deploy: Simpan konfigurasi di .env (PORT, URI database, JWT_SECRET, FRONTED_URL), lalui gunakan pengujian otomatis, Docker, blue-greem deployment, serta monitoring.

**C. Contohnya**

**1. Membuat Server Sederhana**

**Source Code**
```javascript
const express = require('express');
const app = express();

app.get('/', (req, res) => {
    res.send('Selamat Datang di Website Saya!');
});

app.listen(3000, () => {
    console.log('Server berjalan di port 3000');
});
```
**Keterangan:**
- require('express'): memanggil library Express.
- express(): membuat aplikasi server.
- app.get(): menentukan respons ketika halaman diakses.
- res.send(): mengirimkan teks kepada pengguna.
- app.listen(): menjalankan server pada port 3000.

**2. Membuat API Daftar Buku**

Membuat API yang nampilkan daftar buku dalam format JSON

**Source Code**
```javascript
const express = require('express');
const app = express();

app.get('/api/buku', (req, res) => {
    res.json([
        {
            id: 1,
            judul: 'Dasar-Dasar Ilmu Perpustakaan',
            penulis: 'Andi'
        },
        {
            id: 2,
            judul: 'Pengantar Ilmu Informasi',
            penulis: 'Budi'
        }
    ]);
});

app.listen(3000, () => {
    console.log('Server berjalan di port 3000');
});
```
**Keterangan:**
- /api/buku merupakan alamat API yang dapat diakses.
- res.json() digunakan untuk mengirimkan data dalam format JSON.
- Data buku terdiri dari ID, judul, dan nama penulis.

**3. API Daftar Mahasiswa**

Menampilakkan data mahasiswa melalui API yang dibuat dengan Node.js

**Source Code**
```javascript
const express = require('express');
const app = express();

app.get('/api/mahasiswa', (req, res) => {
    res.json([
        {
            nim: '125001',
            nama: 'Andi',
            jurusan: 'Ilmu Perpustakaan'
        },
        {
            nim: '125002',
            nama: 'Siti',
            jurusan: 'Ilmu Perpustakaan'
        }
    ]);
});

app.listen(3000, () => {
    console.log('Server berjalan di port 3000');
});
```
**Keterangan:**

- app.get() digunakan untuk membuat alamat API mahasiswa.
- res.json() mengirimkan data mahasiswa kepada pengguna.
- Setiap mahasiswa memiliki NIM, nama, dan jurusan.

**4. Menghubungkan Backend dengan Frontend Menggunakan CORS**

Contoh yang berguna untuk mengizinkan aplikasi frontend mengakses data dari server Node.js

**Source Code**
```javascript
const express = require('express');
const cors = require('cors');
const app = express();

app.use(cors());

app.get('/api/informasi', (req, res) => {
    res.json({
        pesan: 'Data berhasil diambil dari server Node.js',
        status: 'Berhasil'
    });
});

app.listen(3000, () => {
    console.log('Server berjalan di port 3000');
});
```

**Keterangan** 

- require('cors') digunakan untuk memanggil library CORS.
- app.use(cors()) mengaktifkan CORS agar frontend dari origin lain dapat mengakses API.
- app.get() membuat alamat API informasi.
- res.json() mengirimkan data dalam bentuk JSON.

**5. Membuat API Daftar Produk**
Membuat API yang menampilkan daftar produk beserta harganya.

**Source Code**
```javascript
const express = require('express');
const app = express();

app.get('/api/produk', (req, res) => {
    res.json([
        {
            id: 1,
            nama: 'Buku Tulis',
            harga: 5000
        },
        {
            id: 2,
            nama: 'Pulpen',
            harga: 3000
        },
        {
            id: 3,
            nama: 'Penggaris',
            harga: 4000
        }
    ]);
});

app.listen(3000, () => {
    console.log('Server berjalan di port 3000');
});
```
**Keterangan:**
- /api/produk merupakan alamat untuk mengambil data produk.
- res.json() digunakan untuk mengirimkan daftar produk.
- Setiap produk memiliki ID, nama, dan harga
