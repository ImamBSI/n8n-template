# n8n Docker Template

Template untuk menjalankan n8n menggunakan Docker Compose dan PostgreSQL.

## Requirements

- Docker
- Docker Compose

## Setup

Clone repository:

git clone <repository-url>

Masuk ke directory:

cd n8n-template

Copy environment:

cp .env.example .env

Edit `.env` sesuai kebutuhan.

## Run

docker compose up -d

n8n dapat diakses melalui:

http://localhost:5678

## Stop

docker compose down

## Logs

docker compose logs -f n8n

## Restart

docker compose restart

## Remove containers

docker compose down

## Remove containers + database/data

docker compose down -v