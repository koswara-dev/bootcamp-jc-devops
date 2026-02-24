Berikut **tujuan pembelajaran Docker, CI/CD, dan VPS Ubuntu selama 3 hari** yang terstruktur dan realistis untuk **bootcamp / pelatihan IT** (backend, DevOps, atau fullstack):

---

## 🗓 **Hari 1 – Docker & Containerization Fundamentals**

### 🎯 Tujuan Pembelajaran

Peserta mampu **memahami konsep container** dan **menjalankan aplikasi menggunakan Docker** secara mandiri.

### 🎯 Learning Outcomes

Peserta mampu:

* Memahami perbedaan **VM vs Container**
* Menjelaskan konsep **image, container, volume, network**
* Menggunakan **Docker CLI** dasar
* Membuat **Dockerfile** untuk aplikasi (Spring Boot / Node.js / React)
* Menjalankan aplikasi menggunakan **Docker Compose**

### 📌 Kompetensi Akhir

✔ Aplikasi berjalan di container lokal
✔ Peserta mampu membuat image sendiri
✔ Mengelola multi-container (app + database)

---

## 🗓 **Hari 2 – VPS Ubuntu & Deployment Server**

### 🎯 Tujuan Pembelajaran

Peserta mampu **men-deploy aplikasi Docker ke VPS Ubuntu** secara aman dan terstruktur.

### 🎯 Learning Outcomes

Peserta mampu:

* Mengakses VPS Ubuntu menggunakan **SSH key**
* Konfigurasi dasar **Ubuntu Server**
* Install & konfigurasi:

  * Docker & Docker Compose
  * Nginx sebagai reverse proxy
* Deploy aplikasi container ke VPS
* Konfigurasi:

  * Firewall (UFW)
  * Environment variable (.env)
* Basic **HTTPS readiness** (struktur SSL)

### 📌 Kompetensi Akhir

✔ Aplikasi online di VPS
✔ Domain/IP dapat diakses
✔ Server aman & siap produksi

---

## 🗓 **Hari 3 – CI/CD Automation (GitHub Actions)**

### 🎯 Tujuan Pembelajaran

Peserta mampu **mengotomatisasi proses build, test, dan deploy aplikasi** ke VPS menggunakan CI/CD.

### 🎯 Learning Outcomes

Peserta mampu:

* Memahami konsep **CI vs CD**
* Membuat pipeline **GitHub Actions**
* Automasi:

  * Build Docker Image
  * Push ke registry (Docker Hub)
  * Auto deploy ke VPS via SSH
* Mengelola **Secrets & Environment Variable**
* Rollback sederhana & monitoring container

### 📌 Kompetensi Akhir

✔ Push ke Git → auto deploy
✔ Deployment tanpa manual SSH
✔ Siap workflow DevOps profesional

---

## 🏁 **Tujuan Akhir Bootcamp (3 Hari)**

Setelah 3 hari, peserta mampu:

> 🚀 **Membangun, mengemas, dan men-deploy aplikasi ke server production dengan Docker dan CI/CD secara otomatis**

Berikut **daftar ceklis teknis (hands-on checklist)** yang **spesifik untuk Backend Java Spring Boot, Frontend ReactJS, dan Nginx Reverse Proxy di Ubuntu VPS**. Format ini cocok untuk **praktikum, ujian, atau evaluasi bootcamp 3 hari**.

---

# ✅ CHECKLIST PRAKTIKUM

**Docker · CI/CD · VPS Ubuntu**
(Stack: Spring Boot + ReactJS + Nginx)

---

## 🗓 **HARI 1 – Dockerization (Local Development)**

### ✅ Backend – Java Spring Boot

* [ ] JDK sesuai project (17 / 21)
* [ ] Aplikasi Spring Boot bisa jalan di lokal
* [ ] `application.yml/properties` siap untuk env variable
* [ ] Buat `Dockerfile` Spring Boot

  * [ ] Multi-stage build (maven → openjdk)
  * [ ] Port expose benar (contoh: 8080)
* [ ] Build image backend berhasil
* [ ] Container backend bisa dijalankan
* [ ] Endpoint bisa diakses via browser / curl

---

### ✅ Frontend – ReactJS

* [ ] Node.js & npm/yarn terinstall
* [ ] React app jalan di lokal
* [ ] Konfigurasi environment API URL
* [ ] Build production (`npm run build`)
* [ ] Buat `Dockerfile` React

  * [ ] Build React → static file
  * [ ] Serve via Nginx container
* [ ] Image frontend berhasil dibuat
* [ ] Container frontend berjalan

---

### ✅ Docker Compose

* [ ] File `docker-compose.yml` dibuat
* [ ] Service:

  * [ ] backend
  * [ ] frontend
* [ ] Network antar container berjalan
* [ ] Port mapping benar
* [ ] Semua container running tanpa error

---

## 🗓 **HARI 2 – VPS Ubuntu & Reverse Proxy**

### ✅ VPS Ubuntu & Security

* [ ] Login VPS via SSH key
* [ ] Update sistem (`apt update && upgrade`)
* [ ] User non-root dibuat
* [ ] Firewall (UFW):

  * [ ] Allow SSH
  * [ ] Allow HTTP (80)
  * [ ] Allow HTTPS (443)
* [ ] Docker & Docker Compose terinstall

---

### ✅ Deploy Docker ke VPS

* [ ] Source code di-pull ke VPS
* [ ] `.env` dibuat di server
* [ ] Docker Compose dijalankan di VPS
* [ ] Container backend & frontend running
* [ ] Test akses via IP VPS

---

### ✅ Nginx Reverse Proxy (Host-level)

* [ ] Nginx terinstall di Ubuntu
* [ ] Konfigurasi server block
* [ ] Reverse proxy ke:

  * [ ] Backend Spring Boot (8080)
  * [ ] Frontend React (3000 / static)
* [ ] Header proxy diset dengan benar
* [ ] Nginx reload tanpa error
* [ ] Akses via domain / IP berhasil

---

## 🗓 **HARI 3 – CI/CD Automation**

### ✅ Git Repository

* [ ] Backend & frontend satu repo / mono-repo
* [ ] Branch main / production tersedia
* [ ] `.dockerignore` dibuat
* [ ] Dockerfile final sudah fix

---

### ✅ CI – GitHub Actions

* [ ] Workflow YAML dibuat
* [ ] Trigger on push main
* [ ] Job:

  * [ ] Build backend image
  * [ ] Build frontend image
* [ ] Docker registry login (secret)
* [ ] Image berhasil di-push

---

### ✅ CD – Auto Deploy ke VPS

* [ ] SSH key disimpan di secrets
* [ ] Pipeline SSH ke VPS
* [ ] Pull image terbaru
* [ ] Restart container otomatis
* [ ] Aplikasi update tanpa manual SSH

---

### ✅ Validasi Akhir

* [ ] Push code → auto deploy
* [ ] Backend API aktif
* [ ] Frontend akses backend via domain
* [ ] Nginx routing benar
* [ ] Tidak ada downtime signifikan

---
