# LKP 4A: RESTful API Sederhana dengan Express

Aplikasi back-end RESTful API menggunakan Node.js dan Express.js dengan penyimpanan data sementara (*in-memory array*).

## Cara Menjalankan
1. Masuk ke folder `lpk-4a`:
   ```bash
   cd lpk-4a
   
Install dependencies:
Bash
npm install

Jalankan server development:
Bash
npm run dev
Server berjalan di http://localhost:3000.

Dokumentasi Endpoint
Method,Endpoint,Deskripsi,Request Body (JSON),Status Code
GET,/api/items,Mengambil semua data item,-,200 OK
GET,/api/items/:id,Mengambil 1 data item berdasarkan ID,-,200 OK / 404 Not Found
POST,/api/items,Menambahkan data item baru,"{ ""nama"": ""Keyboard"", ""harga"": 300000 }",201 Created / 400 Bad Request
PUT,/api/items/:id,Memperbarui data item berdasarkan ID,"{ ""harga"": 7500000 }",200 OK / 404 Not Found
DELETE,/api/items/:id,Menghapus data item berdasarkan ID,-,200 OK / 404 Not Found
---

### LKP 4B — RESTful API dengan MongoDB Atlas & Mongoose (`lpk-4b/`)
- **Endpoint Utama:** `/api/items` (`GET`, `GET /:id`, `POST`, `PUT /:id`, `DELETE /:id`)
- **Database:** MongoDB Atlas (`pbp_db`) menggunakan ODM Mongoose dengan validasi schema (`nama`, `harga`, `kategori`, serta `timestamps`).
- **Keamanan Konfigurasi:** Kredensial `MONGODB_URI` dan `PORT` dikelola melalui `dotenv` (`.env`) dan dikecualikan dari Git melalui `.gitignore`.