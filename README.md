# 🔧 PERSIAPAN PRAKTIK DEVOPS (CHECKLIST)

## 1️⃣ Persiapan Lingkungan Peserta (Local)

### Wajib Terinstall

* [ ] Git
* [ ] Docker & Docker Compose
* [ ] JDK 17 / 21
* [ ] Node.js LTS (18+)
* [ ] Code Editor (VS Code)
* [ ] Akun GitHub
* [ ] Akun Docker Hub

---

## 2️⃣ Persiapan VPS Ubuntu

### Spesifikasi Minimum

* OS: Ubuntu 22.04 LTS
* RAM: 2 GB (ideal 4 GB)
* Storage: 20 GB
* Public IP
* Domain (opsional tapi direkomendasikan)

### Konfigurasi Awal

* [ ] Login SSH pakai key
* [ ] Update system
* [ ] Buat user non-root
* [ ] Firewall:

  * [ ] SSH (22)
  * [ ] HTTP (80)
  * [ ] HTTPS (443)
* [ ] Docker & Docker Compose terinstall
* [ ] Nginx terinstall

---

# 📦 SAMPLE PROJECT DEVOPS (REAL CASE)

## 🎯 Studi Kasus

**Aplikasi Manajemen Produk**

* Backend: REST API
* Frontend: Admin Dashboard
* Database: PostgreSQL
* Deployment: Docker + Nginx + VPS
* CI/CD: GitHub Actions

---

## 🧩 ARSITEKTUR SEDERHANA

```
User
 ↓
Nginx (Reverse Proxy)
 ├── ReactJS (Frontend)
 └── Spring Boot API
       ↓
   PostgreSQL
```

---

# ⚙️ BACKEND – SPRING BOOT

### Fitur

* CRUD Product
* CRUD Category
* Pagination & Search
* Validation
* CORS Config

### Struktur Backend

```
backend/
 ├── src/main/java/...
 ├── src/main/resources/
 │   └── application.yml
 ├── Dockerfile
 └── pom.xml
```

### Environment Variable

```env
SPRING_DATASOURCE_URL=jdbc:postgresql://db:5432/devopsdb
SPRING_DATASOURCE_USERNAME=devops
SPRING_DATASOURCE_PASSWORD=devops123
```

---

# 🗄 DATABASE – POSTGRESQL

### Konfigurasi Docker

* Image: postgres:16
* Volume untuk data persistence
* Init database otomatis

```yaml
db:
  image: postgres:16
  environment:
    POSTGRES_DB: devopsdb
    POSTGRES_USER: devops
    POSTGRES_PASSWORD: devops123
```

---

# 🎨 FRONTEND – REACTJS

### Fitur

* List Product
* Create / Edit / Delete
* Consume API Backend
* Env-based API URL

### Struktur Frontend

```
frontend/
 ├── src/
 ├── public/
 ├── Dockerfile
 └── nginx.conf
```

### Environment

```env
VITE_API_URL=http://domain-anda/api
```

---

# 🐳 DOCKER & DOCKER COMPOSE

### docker-compose.yml (Ringkas)

```yaml
services:
  backend:
    build: ./backend
    depends_on:
      - db

  frontend:
    build: ./frontend

  db:
    image: postgres:16

networks:
  default:
    name: devops-network
```

---

# 🌐 NGINX REVERSE PROXY (HOST VPS)

### Routing

* `/` → ReactJS
* `/api` → Spring Boot

```nginx
location /api {
    proxy_pass http://localhost:8080;
}
```

---

# 🔄 CI/CD – GITHUB ACTIONS

### Pipeline Flow

1. Push ke `main`
2. Build backend & frontend image
3. Push ke Docker Hub
4. SSH ke VPS
5. Pull image terbaru
6. Restart container

### Secrets Wajib

* `DOCKER_USERNAME`
* `DOCKER_PASSWORD`
* `VPS_HOST`
* `VPS_USER`
* `VPS_SSH_KEY`

---

# ✅ TARGET PRAKTIKUM (KELULUSAN)

Peserta dinyatakan **LULUS** jika:

* [ ] Backend API berjalan di VPS
* [ ] Frontend bisa akses API
* [ ] PostgreSQL persistent
* [ ] Nginx routing benar
* [ ] Push code → auto deploy
* [ ] Tidak deploy manual via SSH

---

# 🧪 OPSIONAL (NILAI TAMBAH)

* [ ] HTTPS (Certbot)
* [ ] Health check container
* [ ] Log monitoring
* [ ] Backup database
* [ ] Rollback image

---

Jika Anda mau, saya bisa:

* 📁 Menyediakan **template repo GitHub (siap clone)**
* 🧪 Membuat **soal ujian praktik + rubrik nilai**
* 📊 Menyusun **diagram arsitektur visual**
* 🧑‍🏫 Menyesuaikan level **basic / intermediate / advance**

Tinggal bilang mau dipakai untuk **bootcamp, ujian, atau workshop internal**.
