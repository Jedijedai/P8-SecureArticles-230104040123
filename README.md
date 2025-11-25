# 🛡️ P8-SecureArticles-230104040123 | Secure & Observable RESTful API

## Informasi Proyek

| Keterangan | Detail |
| :--- | :--- |
| **Nama Mahasiswa** | **Husni Majedi** |
| **NIM** | **230104040123** |
| **Mata Kuliah** | Web Service Engineering |
| **Modul Praktikum** | #8 |
| **Dosen Pengampu** | **Muhayat, M.IT** |

---

## ✨ Fitur Utama (Deliverables)

API ini adalah implementasi tingkat lanjut dari RESTful CRUD API, yang menekankan pada kepatuhan REST, keamanan tingkat industri (JWT & RBAC), dan observabilitas.

* **RESTful Compliance:** Menerapkan 7 Prinsip REST (Resource-Oriented, HTTP Method Semantics, Proper Status Codes, Stateless, Layered System).
* **Authentication (JWT):** Implementasi JWT dengan alur lengkap **Register**, **Login**, **Refresh Token**, dan **Logout**.
* **Authorization (RBAC):** **Role-Based Access Control** (`admin` vs `user/author`) untuk membatasi akses ke *endpoint* Articles.
* **Hardening:** Input **Validation** (Joi), **Rate Limiting**, **Security Headers** (Helmet), CORS Whitelisting.
* **Querying:** Dukungan **Pagination**, **Filter**, **Search**, dan **Sort** pada *endpoint* `GET /api/articles`.
* **Observability:** **Structured Logging** (Pino) dan **Correlation ID** (`x-correlation-id`) untuk pelacakan *request*.
* **Dokumentasi:** **OpenAPI 3.1 Specification**, disajikan via Swagger UI.

---

## 🛠️ Cara Menjalankan Aplikasi

### A. Prasyarat

* Node.js (v18 atau v20 LTS)
* MongoDB Server (Lokal atau MongoDB Atlas)

### B. Setup Proyek

1.  **Clone Repositori:**
    ```bash
    git clone [URL_REPOSITORY_ANDA]
    cd P8-SecureArticles-230104040123
    ```

2.  **Instal Dependencies:**
    ```bash
    npm install
    ```

3.  **Konfigurasi Environment:**
    Buat file `.env` dan isi variabel-variabel berikut (ganti placeholder):
    ```env
    NODE_ENV=development
    PORT=3000
    # MongoDB Connection String Anda
    DB_URI=[GANTI DENGAN CONNECTION STRING MONGO ANDA] 
    
    # Logging
    LOG_LEVEL=debug
    
    # JWT SECRETS & EXPIRATION
    JWT_ACCESS_SECRET=supersecret_access_123
    JWT_REFRESH_SECRET=supersecret_refresh_123
    JWT_ACCESS_EXPIRES=15m
    JWT_REFRESH_EXPIRES=7d
    ```

### C. Menjalankan Server

* **Mode Development (dengan Nodemon):**
    ```bash
    npm run dev
    # Server running di http://localhost:3000
    ```
* **Mode Production:**
    ```bash
    npm start
    ```

---

## 🔗 Endpoint API

Berikut adalah tabel *endpoint* utama proyek ini:

| Method | Endpoint | Auth | Role | Deskripsi |
| :--- | :--- | :--- | :--- | :--- |
| `POST` | `/api/auth/register` | Public | user/admin | Mendaftarkan pengguna baru |
| `POST` | `/api/auth/login` | Public | - | Login dan mendapatkan Access + Refresh Token |
| `POST` | `/api/auth/refresh` | Public | - | Mendapatkan Access Token baru menggunakan Refresh Token |
| `GET` | `/api/auth/me` | Access Token | - | Mengambil profil user saat ini (dari JWT) |
| `POST` | `/api/auth/logout` | Access Token | - | Logout & meng-invalidate Refresh Token |
| `GET` | `/api/articles` | Public | public | List articles (pagination, search, sort) |
| `POST` | `/api/articles` | Access Token | user/admin | Create article (author otomatis dari JWT) |
| `PUT` | `/api/articles/:id` | Access Token | owner/admin | Memperbarui artikel |
| `DELETE` | `/api/articles/:id` | Access Token | **admin** | Menghapus artikel |
| `GET` | `/health` | Public | - | Cek status kesehatan server |
| `GET` | `/docs` | Public | - | Swagger UI (Dokumentasi interaktif) |

---

## 📷 Bukti Implementasi (Deliverables)

**[GANTI SELURUH TEKS DI BAWAH INI DENGAN SCREENSHOT ANDA]**

Berikut adalah *screenshot* sebagai bukti fungsionalitas utama API (gunakan Postman/Insomnia):

### A. Authentication & Authorization (Langkah 4)

1.  **Register User:**
    [SCREENSHOT REGISTER (Response 201 Created)]

2.  **Login & Mendapatkan Token:**
    [SCREENSHOT LOGIN (Response 200 OK, menampilkan accessToken & refreshToken)]

3.  **Create Article (Akses 'user'):**
    [SCREENSHOT POST /api/articles menggunakan Access Token (Response 201 Created)]

4.  **Update Article (RBAC):**
    [SCREENSHOT PUT /api/articles/:id, menunjukkan bahwa hanya owner atau admin yang bisa update (Response 200 OK)]

### B. Hardening & Querying (Langkah 3)

5.  **Validasi Input (Joi):**
    [SCREENSHOT POST /api/articles dengan data invalid (Response **422 Unprocessable Entity**)]

6.  **Rate Limiting:**
    [SCREENSHOT GET /health atau endpoint lain setelah 60 requests (Response **429 Too Many Requests**)]

7.  **Querying (Pagination/Search):**
    [SCREENSHOT GET /api/articles dengan query parameter seperti `?page=2&limit=5` atau `?q=keyword` (Response 200 OK, menampilkan total, page, limit, dan results)]

### C. Observability & System

8.  **Dokumentasi:**
    [SCREENSHOT SWAGGER UI di http://localhost:3000/docs]

9.  **Log dengan Correlation ID:**
    [SCREENSHOT TERMINAL yang menunjukkan log dengan field `cid` (Correlation ID) untuk satu request (Langkah J.6)]

---