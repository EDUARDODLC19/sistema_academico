# Sistema Académico

Proyecto Django mínimo dockerizado.

Requisitos:
- Docker y Docker Compose

Comandos útiles (PowerShell):

# Construir y levantar contenedores
docker compose build
docker compose up

# Detener
docker compose down

# Inicializar git y subir a GitHub (usar tu repo)
git init
git add .
git commit -m "Proyecto inicial Django con Docker"
git branch -M main
git remote add origin https://github.com/tuusuario/sistema_academico.git
git push -u origin main


Acceder a la app:

http://localhost:8000
