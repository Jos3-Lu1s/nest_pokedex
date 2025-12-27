<p align="center">
  <a href="http://nestjs.com/" target="blank"><img src="https://nestjs.com/img/logo-small.svg" width="120" alt="Nest Logo" /></a>
</p>

# Ejecutar en desarrollo

1. Clonar el repositorio
2. Ejecutar

```bash
npm install
```

1. Tener Nest CLI Instalado

```bash
npm i -g @nestjs/cli
```

1. Levantar la base de datos

```bash
docker-compose up -d
```

1. Clonar .env.template, renombrar a .env y llenar las variables de entorno

2. Ejecutar con

```bash
npm run start:dev
```

1. Restaurar base de datos

```bash
http://localhost:3000/api/v2/seed
```

## Stack Usado

- MongoDB
- Nest

## Production Build

1. Crear el .env.prod y llenar las variables
2. Crear la nueva imagen

```bash
docker-compose -f docker-compose.prod.yaml --env-file .env.prod up --build
```
