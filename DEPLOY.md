# CI/CD — GitHub Actions + Railway

Setiap service punya repo, CI, dan deploy sendiri:

```
insightstream-ai  ─ push ─▶ GitHub Actions: pytest      + docker build ─▶ Railway service "ai"
insightstream-be  ─ push ─▶ GitHub Actions: build+vitest + docker build ─▶ Railway service "backend"
insightsream-fe   ─ push ─▶ GitHub Actions: next build   + docker build ─▶ Railway service "frontend"
```

- **CI** — `.github/workflows/ci.yml` di masing-masing repo service, berjalan di setiap PR
  dan push ke `main`.
- **CD** — Railway terhubung langsung ke tiap repo GitHub, auto-deploy dari `main`, dan
  menunggu CI hijau dulu ("Wait for CI").
- **Repo ini (`insightream-infra`)** hanya berisi Docker Compose + dokumentasi, tidak
  di-deploy.

Tidak perlu token Railway di GitHub Secrets — integrasi GitHub bawaan Railway yang menangani deploy.

### Muat di akun gratis Railway

Semuanya berjalan di **satu project** dengan **3 service** + **1 volume** — pas dengan
batas Free plan (1 project, maks. 3 service, 1 volume 0.5 GB, 0.5 GB RAM per service).
Batas ini bisa berubah; cek https://railway.com/pricing.

- Jangan tambah service keempat (mis. database terpisah) — SQLite di volume backend sudah cukup.
- Domain `*.up.railway.app` dari **Generate Domain** dipakai apa adanya (custom domain tidak tersedia di Free).
- Kalau kredit bulanan habis, service berhenti sampai siklus berikutnya.

---

## Setup sekali saja

### 1. Buat project di Railway

Di [railway.com](https://railway.com) → **New Project** → **Empty Project**, lalu tambahkan
**3 service** (**+ Create → GitHub Repo**), masing-masing dari repo-nya sendiri:

| Nama service | Repo                          |
|--------------|-------------------------------|
| `ai`         | `ryanprtma/insightstream-ai`  |
| `backend`    | `ryanprtma/insightstream-be`  |
| `frontend`   | `ryanprtma/insightsream-fe`   |

Root Directory dibiarkan kosong — `Dockerfile` dan `railway.json` ada di root tiap repo,
dan Railway membacanya otomatis.

Nama service harus persis `ai`, `backend`, `frontend` supaya referensi variabel di bawah jalan.

> Kalau repo tidak muncul di daftar, beri akses Railway ke repo tersebut di
> GitHub → Settings → Applications → Railway → Configure.

### 2. Variables (tab **Variables** di tiap service)

**ai**
```
GROQ_API_KEY=gsk_...
PORT=8000
```

**backend**
```
DATABASE_URL=/app/data/insightstream.db
AI_SERVICE_URL=http://${{ai.RAILWAY_PRIVATE_DOMAIN}}:${{ai.PORT}}
```

**frontend**
```
NEXT_PUBLIC_BACKEND_URL=https://${{backend.RAILWAY_PUBLIC_DOMAIN}}
```

> `NEXT_PUBLIC_BACKEND_URL` dipakai saat **build** (di-inline ke bundle JS). Dockerfile
> frontend sudah mendeklarasikannya sebagai `ARG`, jadi Railway otomatis mengopernya.
> Kalau domain backend berubah, redeploy frontend.

### 3. Volume untuk SQLite

Backend → klik kanan → **Attach Volume** → mount path **`/app/data`**.
Tanpa volume, database hilang setiap redeploy.

> Catatan: service yang punya volume akan mengalami downtime singkat saat redeploy
> (Railway tidak bisa menjalankan dua instance yang memakai volume yang sama).

### 4. Domain publik

Settings → Networking → **Generate Domain** untuk **backend** dan **frontend**.
Service `ai` tidak perlu domain publik — backend memanggilnya lewat private network
(`ai.railway.internal`).

### 5. Aktifkan "Wait for CI"

Di service **ai**, **backend**, dan **frontend**: Settings → Source → pastikan branch
`main`, lalu nyalakan **Wait for CI**. Toggle ini muncul setelah workflow GitHub Actions
pernah berjalan di repo tersebut.

Kalau CI merah, Railway menandai deploy sebagai *skipped* dan versi lama tetap jalan.

---

## Alur kerja sehari-hari

1. Di repo service yang diubah: buat branch → push → buka PR. CI berjalan di PR.
2. Merge ke `main` → CI berjalan lagi → kalau hijau, Railway deploy service itu.
3. Rollback: Railway → service → **Deployments** → pilih deploy lama → **Redeploy**.

> Perubahan yang menyentuh lebih dari satu service (mis. kontrak API backend ↔ ai):
> deploy service yang dipanggil dulu (`ai`), baru pemanggilnya (`backend`), supaya
> tidak ada jeda di mana backend memanggil endpoint yang belum ada.

## Opsional: PR preview environment (butuh plan berbayar)

> Di Free plan sebaiknya **jangan** diaktifkan: setiap PR environment menduplikasi
> service dan volume, sehingga melewati batas 3 service / 1 volume.

Railway → Project Settings → Environments → **Enable PR Environments**. Setiap PR
mendapat environment sementara sendiri (ingat: buat volume dan isi `GROQ_API_KEY`
juga di environment itu, atau pakai shared variables).
