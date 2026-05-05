# Docker WordPress + MySQL + Redis

## Cara Menjalankan

1. Jalankan docker compose
sudo docker compose up -d

2. Buka browser
http://localhost:8000

---

## Services
- WordPress
- MySQL
- Redis

---

## Screenshot

### WordPress Instal
![WordPress](screenshots/instal_wordpres.jpeg)

### WordPress Dashboard
![WordPress](screenshots/dashboard.jpeg)

### Docker Containers
![Docker](screenshots/docker_ps.jpeg)

### Redis Test
![Redis](screenshots/redis.jpeg)

---

## Jawaban

### 1. Kenapa perlu volume untuk MySQL?
Agar data tidak hilang saat container dihentikan.

### 2. Apa fungsi depends_on?
Mengatur urutan startup container.

### 3. Cara WordPress connect ke MySQL?
Menggunakan hostname "mysql".

### 4. Keuntungan Redis?
Mempercepat website dengan caching.