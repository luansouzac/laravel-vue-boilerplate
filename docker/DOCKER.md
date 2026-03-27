# Docker — Vallore Gestões

## Estrutura

```
docker/
├── Dockerfile.backend      # PHP 8.2 + Laravel (multi-stage)
├── Dockerfile.frontend     # Node 20 + pnpm + Vue (multi-stage)
├── docker-compose.yml      # Desenvolvimento local
├── docker-compose.prod.yml # Sobrescrita para produção (VPS)
├── .env.example            # Variáveis necessárias
├── nginx/
│   └── frontend.conf       # Nginx: proxy API + SPA fallback
└── php/
    ├── php-dev.ini         # PHP config — desenvolvimento
    ├── php-prod.ini        # PHP config — produção (OPcache)
    └── xdebug.ini          # Xdebug — só desenvolvimento
```

---

## Desenvolvimento Local

### 1. Configurar variáveis
```bash
cp docker/.env.example .env
# edite o .env com seus valores
```

### 2. Subir os serviços
```bash
# Sobe backend + frontend + banco (Vite em localhost:5173)
docker compose up -d

# Se quiser testar com Nginx (localhost:8080)
docker compose --profile nginx up -d
```

### 3. Primeiro setup do Laravel
```bash
docker compose exec backend bash

# Dentro do container:
php artisan key:generate
php artisan migrate --seed
exit
```

### 4. Acessar
| Serviço | URL |
|---|---|
| Frontend (Vite HMR) | http://localhost:5173 |
| Frontend (via Nginx) | http://localhost:8080 |
| API Laravel | http://localhost:8080/api |
| Banco MySQL | localhost:3306 |

---

## Comandos úteis

```bash
# Ver logs em tempo real
docker compose logs -f

# Entrar no container do backend
docker compose exec backend bash

# Rodar migrations
docker compose exec backend php artisan migrate

# Rodar testes (Pest)
docker compose exec backend ./vendor/bin/pest

# Instalar pacote PHP
docker compose exec backend composer require pacote/nome

# Instalar pacote JS
docker compose exec frontend pnpm add nome-do-pacote

# Rebuild após mudanças no Dockerfile
docker compose build --no-cache backend
docker compose build --no-cache frontend
```

---

## Deploy na VPS

```bash
# 1. Na VPS, clonar o repositório
git clone git@github.com:org/vallore-gestoes.git
cd vallore-gestoes

# 2. Configurar .env de produção
cp docker/.env.example .env
# edite com valores de produção (senhas fortes, APP_DEBUG=false, etc.)

# 3. Subir com o compose de produção
docker compose -f docker-compose.yml -f docker-compose.prod.yml up -d --build

# 4. Setup inicial
docker compose exec backend php artisan key:generate
docker compose exec backend php artisan migrate --force
docker compose exec backend php artisan config:cache
docker compose exec backend php artisan route:cache
docker compose exec backend php artisan view:cache
```

---

## Atualizar em produção (deploy)

```bash
git pull origin main
docker compose -f docker-compose.yml -f docker-compose.prod.yml up -d --build
docker compose exec backend php artisan migrate --force
docker compose exec backend php artisan config:cache
docker compose exec backend php artisan route:cache
```
