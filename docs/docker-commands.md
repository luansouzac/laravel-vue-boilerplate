# Desenvolvimento (a partir da raiz do projeto)
  docker compose -f docker/docker-compose.yml up --build

  # Produção
  docker compose -f docker/docker-compose.yml -f docker/docker-compose.prod.yml up --build
