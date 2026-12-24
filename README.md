# 🎬 API Manajemen Film

REST API untuk mengelola data film dan sutradara yang dikembangkan menggunakan **Node.js dan Express.js**. Project ini menyediakan fitur CRUD (Create, Read, Update, Delete), autentikasi pengguna menggunakan JSON Web Token (JWT), serta implementasi penyimpanan data menggunakan PostgreSQL, MongoDB, dan SQLite.

Project ini dibuat sebagai sarana pembelajaran dan penerapan pengembangan REST API, pengelolaan database, serta sistem autentikasi dan otorisasi.

## 🚀 Fitur Utama

- **Manajemen Film:** Menampilkan, melihat detail, menambahkan, mengubah, dan menghapus data film.
- **Manajemen Sutradara:** Mengelola data sutradara beserta tahun kelahirannya.
- **Registrasi Pengguna:** Membuat akun pengguna baru.
- **Login:** Autentikasi pengguna menggunakan username dan password.
- **JWT Authentication:** Melindungi endpoint tertentu menggunakan token JWT.
- **Role-Based Authorization:** Pembatasan akses berdasarkan peran pengguna (User dan Admin).
- **Multi-Database:** Tersedia implementasi menggunakan PostgreSQL, MongoDB, dan SQLite.

## 🛠️ Teknologi yang Digunakan

| Teknologi | Kegunaan |
|---|---|
| Node.js | Runtime JavaScript |
| Express.js | Framework backend dan REST API |
| PostgreSQL | Database utama |
| MongoDB | Implementasi database alternatif |
| SQLite | Implementasi database alternatif |
| JSON Web Token | Autentikasi dan otorisasi |
| bcryptjs | Hashing password |
| Mongoose | Integrasi MongoDB |
| pg | Koneksi PostgreSQL |
| sqlite3 | Integrasi SQLite |
| dotenv | Pengelolaan environment variable |
| Vercel | Deployment API |

## 🗄️ Implementasi Database

Project ini memiliki tiga implementasi database yang dapat dijalankan melalui file server berbeda.

| Database | File Implementasi |
|---|---|
| PostgreSQL | `server.js` |
| MongoDB | `server_mongo.js` |
| SQLite | `server_sqlite.js` |

**Catatan:** PostgreSQL merupakan implementasi yang digunakan sebagai konfigurasi utama pada deployment Vercel. MongoDB dan SQLite tersedia sebagai alternatif implementasi.

## 🌐 Deployment

API telah dikonfigurasikan untuk deployment menggunakan Vercel.

**Base URL:**
```text
https://api-manajemen-film-izza.vercel.app
```

**Endpoint pengecekan status:**
```http
GET /status
```

## 📌 API Endpoint

Seluruh endpoint menggunakan format response JSON.

### 1. Authentication

| Method | Endpoint | Keterangan |
|---|---|---|
| POST | `/auth/register` | Registrasi pengguna |
| POST | `/auth/login` | Login pengguna |

**Contoh request registrasi:**

```json
{
  "username": "izzah",
  "password": "password123"
}
```

**Contoh request login:**

```json
{
  "username": "izzah",
  "password": "password123"
}
```

Login berhasil akan menghasilkan token JWT yang digunakan untuk mengakses endpoint yang memerlukan autentikasi.

### 2. Movies

| Method | Endpoint | Keterangan | Akses |
|---|---|---|---|
| GET | `/movies` | Menampilkan semua film | Public |
| GET | `/movies/:id` | Menampilkan detail film | Public |
| POST | `/movies` | Menambahkan film | User |
| PUT | `/movies/:id` | Mengubah data film | Admin |
| DELETE | `/movies/:id` | Menghapus film | Admin |

**Contoh request menambahkan film:**

```json
{
  "title": "Interstellar",
  "director_id": 1,
  "year": 2014
}
```

### 3. Directors

| Method | Endpoint | Keterangan | Akses |
|---|---|---|---|
| GET | `/directors` | Menampilkan semua sutradara | Public |
| GET | `/directors/:id` | Menampilkan detail sutradara | Public |
| POST | `/directors` | Menambahkan sutradara | User |
| PUT | `/directors/:id` | Mengubah data sutradara | Admin |
| DELETE | `/directors/:id` | Menghapus sutradara | Admin |

**Contoh request menambahkan sutradara:**

```json
{
  "name": "Christopher Nolan",
  "birthYear": 1970
}
```

### 🔐 Autentikasi API

Untuk mengakses endpoint yang dilindungi, gunakan token JWT yang diperoleh setelah login.

Tambahkan token pada bagian Authorization di Postman:

```http
Authorization: Bearer <token>
```

Sistem memiliki dua peran pengguna:

- **User:** Dapat mengakses endpoint penambahan data setelah login.
- **Admin:** Memiliki akses untuk menambahkan, mengubah, dan menghapus data sesuai hak aksesnya.

## 💻 Instalasi dan Menjalankan Project

### 1. Clone Repository

```bash
git clone https://github.com/izzah-oss/api-manajemen-film-izza.git
```

### 2. Masuk ke Folder Project

```bash
cd api-manajemen-film-izza
```

### 3. Install Dependencies

```bash
npm install
```

### 4. Konfigurasi Environment

Buat file `.env` pada direktori utama project.

```env
PORT=3300
DATABASE_URL=your_postgresql_connection_string
JWT_SECRET=your_jwt_secret
```

Sesuaikan konfigurasi dengan database yang digunakan. Jangan membagikan file `.env` atau kredensial database ke repository publik.

### 5. Jalankan Server

```bash
npm start
```

Jika berhasil, server akan berjalan pada:

```text
http://localhost:3300
```

### 6. Pengujian API

Pengujian endpoint dapat dilakukan menggunakan Postman dengan memilih HTTP method, memasukkan URL endpoint, mengatur request body jika diperlukan, kemudian mengirimkan request.

## 📂 Struktur Repository

```text
api-manajemen-film-izza/
│
├── config/
│   └── database.js
│
├── middleware/
│   └── auth.js
│
├── models/
│   ├── Movies.js
│   └── Directors.js
│
├── mongodb/
│
├── db.js
├── server.js
├── server_mongo.js
├── server_sqlite.js
├── package.json
├── package-lock.json
├── vercel.json
└── README.md
```

## 🧪 Pengujian API

Pengujian dilakukan menggunakan Postman untuk memastikan setiap endpoint dapat menerima request dan memberikan response sesuai fungsi yang diharapkan.

Dokumentasi hasil pengujian dan screenshot response API akan ditambahkan pada bagian ini.

## 👩‍💻 Pengembang

**Faizatul Izzah**

Mahasiswa Teknologi Rekayasa Perangkat Lunak yang tertarik pada pengembangan aplikasi backend dan full-stack development.

- GitHub: [izzah-oss](https://github.com/izzah-oss)
- Repository: [API Manajemen Film](https://github.com/izzah-oss/api-manajemen-film-izza)

---

*Project ini dikembangkan sebagai bagian dari pembelajaran pengembangan REST API menggunakan Node.js, Express.js, dan berbagai teknologi database.*
