# Quick Setup — InsightStream

Hanya butuh 2 langkah: isi `GROQ_API_KEY`, lalu jalankan Docker Compose.

## Prasyarat

- Docker Desktop (atau Docker Engine + Compose v2)
- Groq API key gratis — buat di https://console.groq.com → **API Keys** → **Create API Key**

## 0. Clone semua repo

Setiap service ada di repo terpisah. Clone ke **dalam** folder repo infra ini:

```bash
git clone git@github.com:ryanprtma/insightream-infra.git insightstream
cd insightstream
git clone git@github.com:ryanprtma/insightstream-ai.git ai
git clone git@github.com:ryanprtma/insightstream-be.git backend
git clone git@github.com:ryanprtma/insightsream-fe.git  frontend
```

## 1. Set GROQ_API_KEY

Buat file `.env` di root project (sejajar `docker-compose.yml`):

```bash
echo "GROQ_API_KEY=gsk_xxxxxxxxxxxxxxxxxxxxx" > .env
```

> Hanya variabel ini yang wajib — semua env var lain sudah punya default di
> `docker-compose.yml`. File `.env` di dalam folder `ai/`, `backend/`, `frontend/`
> tidak diperlukan untuk Docker (itu untuk mode development manual).

## 2. Jalankan

```bash
docker compose up --build
```

Tunggu sampai ketiga service siap (backend otomatis migrate + seed database saat start).

## Akses

| Service  | URL                   |
|----------|-----------------------|
| **Frontend (UI chat)** | http://localhost:3000 |
| Backend API            | http://localhost:4000 |
| AI Service             | http://localhost:8000 |

Buka **http://localhost:3000** dan coba tanyakan, misalnya:

- `Produk skincare apa saja yang di bawah 100k?`
- `Top 5 kampanye dengan budget tertinggi`
- `Kampanye mana yang punya konversi tertinggi?`

## Berhenti

```bash
docker compose down        # stop
docker compose down -v     # stop + hapus volume database
```
