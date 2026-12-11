# n8n + PostgreSQL (Docker Compose)

Template menjalankan n8n self-hosted dengan database PostgreSQL, plus dua workflow contoh untuk belajar.

- n8n     : http://localhost:5678
- Database: PostgreSQL 16 (hanya bisa diakses dari dalam Docker, port 5432 tidak dibuka ke Windows)

## Requirements

- Docker Desktop (harus **running**)
- Docker Compose

## Setup

```powershell
Copy-Item .env.example .env
```

Edit `.env`:

- `POSTGRES_PASSWORD` - ganti dengan password sendiri
- `N8N_ENCRYPTION_KEY` - kunci enkripsi credential. Generate dengan:
  ```powershell
  openssl rand -hex 32
  ```
  **Jangan ganti key ini setelah ada credential tersimpan.** Kalau diganti, semua credential (API key, token) tidak bisa dibuka lagi.

`.env` sudah masuk `.gitignore`, jangan di-commit.

## Run

```powershell
docker compose up -d
docker compose logs -f n8n
```

Tunggu sampai muncul:

```
Editor is now accessible via:
http://localhost:5678
```

Buka http://localhost:5678 lalu buat akun owner (email/password hanya tersimpan di database lokal).

## Workflow contoh

Ada dua file di folder `workflows/`:

| File | Isi |
|---|---|
| `hello-n8n.json` | Manual Trigger -> Edit Fields. 2 node, tanpa internet/akun. |
| `item-dan-if.json` | Manual Trigger -> Code (3 order) -> IF (total > 100) -> 2 cabang. |

### Cara import lewat UI

1. Buka n8n -> menu **...** di kanan atas -> **Import from clipboard** (atau **Import from File**)
2. Tempel isi file JSON
3. Klik **Execute workflow**

Atau lewat terminal (langsung masuk ke database, tanpa klik):

```powershell
docker compose exec n8n n8n import:workflow --separate --input=/workflows
```

### Yang dipelajari

`hello-n8n.json`

- Trigger = node paling kiri, yang memulai workflow
- Data mengalir kiri ke kanan sebagai **item**
- Klik node -> panel **Input** dan **Output** menunjukkan data sebelum/sesudah diproses

`item-dan-if.json`

- Satu node (Code) bisa menghasilkan banyak item
- Expression `{{ $json.total }}` mengambil nilai dari item
- Node **IF** memecah data ke cabang `true` dan `false`

## Stop

```powershell
docker compose down
```

## Reset total (hapus semua workflow, credential, database)

```powershell
docker compose down -v
```

## Backup

Database dan folder data n8n harus di-backup bersamaan.

```powershell
docker compose exec postgres pg_dump -U n8n n8n > n8n-backup.sql
docker run --rm -v n8n_n8n_data:/data -v ${PWD}:/backup alpine tar czf /backup/n8n-data.tar.gz -C /data .
```

## Troubleshooting

**Login gagal / "secure cookie"**
Pastikan `N8N_SECURE_COOKIE=false` ada di `.env`, lalu `docker compose up -d --force-recreate`.

**Port 5678 sudah dipakai**
Ubah `N8N_PORT` di `.env` (misal `N8N_PORT=5679`), lalu `docker compose up -d`. N8N_PORT hanya mengubah port di Windows, port di dalam container tetap 5678.

**n8n tidak mau start**
```powershell
docker compose logs postgres
docker compose logs n8n
```
Paling sering: `POSTGRES_*` di `.env` kosong, atau password DB diubah setelah database pertama kali dibuat (password hanya dipakai saat inisialisasi; kalau berubah, reset dengan `docker compose down -v`).
