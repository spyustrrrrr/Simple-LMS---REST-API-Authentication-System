# 📚 Simple LMS - REST API & Authentication System

## 📌 Deskripsi Proyek

Simple LMS (Learning Management System) adalah aplikasi backend berbasis REST API yang dibangun menggunakan Django. Sistem ini dirancang untuk mengelola data course serta menyediakan layanan API yang dapat digunakan oleh frontend atau aplikasi lain.

Aplikasi ini menggunakan Django Ninja untuk pembuatan API yang cepat dan efisien, serta PostgreSQL sebagai database utama. Seluruh sistem dijalankan menggunakan Docker untuk memastikan konsistensi environment.

---

## ⚙️ Fitur Utama

* 🔐 Authentication system (basic setup)
* 📘 Manajemen Course (CRUD)
* 🌐 REST API menggunakan Django Ninja
* 🐘 Database PostgreSQL
* 🐳 Containerized dengan Docker
* 🔄 Auto reload saat development

---

## 🧱 Arsitektur Sistem

Aplikasi ini menggunakan arsitektur berbasis modular Django Apps:

* **lms** → konfigurasi utama project
* **courses** → menangani logic terkait course dan API

Alur sistem:

1. Client mengirim request ke endpoint API
2. Django URL dispatcher mengarahkan ke app `courses`
3. Django Ninja menangani request API
4. Data diproses dan disimpan ke PostgreSQL
5. Response dikembalikan ke client dalam format JSON

---

## 🗂️ Struktur Direktori

```
.
├── code/
│   ├── lms/
│   ├── courses/
│   ├── manage.py
│   └── requirements.txt
├── docker-compose.yml
├── Dockerfile
```

---

## 🛠️ Teknologi yang Digunakan

* Python 3.11
* Django 5
* Django Ninja
* PostgreSQL
* Docker & Docker Compose

---

## 🚀 Cara Menjalankan Project

### 1. Clone Repository

```
git clone <repo-url>
cd <project-folder>
```

### 2. Jalankan dengan Docker

```
docker compose up --build
```

### 3. Jalankan Migrasi (jika pertama kali)

```
docker compose exec app python manage.py migrate
```

### 4. Akses Aplikasi

* API: http://localhost:8003
* Admin: http://localhost:8003/admin

---

## 🔌 API Endpoint

Contoh endpoint yang tersedia:

```
GET     /api/courses      → mengambil semua data course
POST    /api/courses      → menambahkan course baru
GET     /api/courses/{id} → detail course
PUT     /api/courses/{id} → update course
DELETE  /api/courses/{id} → hapus course
```

Dokumentasi otomatis (Swagger UI):

```
http://localhost:8003/api/docs
```

---

## 📊 Model / Entitas

Beberapa entitas utama dalam sistem:

* **Course**

  * id
  * title
  * description
  * created_at

---

## 🧪 Testing

API dapat diuji menggunakan:

* Browser
* Postman
* Swagger UI

---

## ⚠️ Known Issues

* Pastikan semua dependency di `requirements.txt` sudah terinstall
* Error seperti:
  ImportError: cannot import name 'CourseIn'
  terjadi jika schema belum didefinisikan di `courses/schemas.py`

---

## 🐳 Kenapa Menggunakan Docker?

Docker digunakan untuk:

* Menjamin environment konsisten
* Mempermudah setup project
* Menghindari konflik dependency
* Memudahkan deployment

---

## 👨‍💻 Author

Sulthan Yustr Suwardhi
Teknik Informatika

---

## 📌 Catatan

Project ini dikembangkan untuk keperluan pembelajaran dan dapat dikembangkan lebih lanjut menjadi sistem LMS yang lebih kompleks.
