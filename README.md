# Grupo Futuro — Plataforma de venta de lotes (bienes raíces)

Aplicación web **full-stack con arquitectura de microservicios** para la
comercialización de loteos: administración de proyectos, manzanas y lotes,
mapa interactivo para elegir el terreno, gestión de usuarios y autenticación.

![React](https://img.shields.io/badge/React-20232A?logo=react&logoColor=61DAFB)
![Node.js](https://img.shields.io/badge/Node.js-339933?logo=nodedotjs&logoColor=white)
![Express](https://img.shields.io/badge/Express-000000?logo=express&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?logo=postgresql&logoColor=white)
![PostGIS](https://img.shields.io/badge/PostGIS-008bb9?logo=postgresql&logoColor=white)
![Leaflet](https://img.shields.io/badge/Leaflet-199900?logo=leaflet&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?logo=docker&logoColor=white)
![Nginx](https://img.shields.io/badge/Nginx-009639?logo=nginx&logoColor=white)

### 🎥 Demo

▶️ **[Ver la plataforma en acción (video)](https://www.youtube.com/shorts/WN9NjOKCOIs)** — el mapa interactivo con los lotes dibujados sobre el plano real.

---

> ℹ️ **Sobre este repositorio.** Es una **versión pública y limpia** del proyecto,
> para mostrar el diseño y el código. **No incluye** credenciales, variables de
> entorno reales, el backup de la base de datos ni los archivos subidos por
> usuarios. Para correrlo hay que crear los `.env` a partir de los `.env.example`.

---

## Qué hace

- **Catálogo de emprendimientos**: proyectos → manzanas → lotes, con su estado
  (disponible / reservado / vendido).
- **Mapa interactivo georreferenciado**: cada proyecto, manzana, lote y calle se
  dibuja sobre el mapa real a partir de su **geometría guardada en PostGIS**. El
  cliente ve el loteo a escala y selecciona su lote sobre el plano.
- **Gestión de usuarios y roles**: alta de usuarios, panel de administración.
- **Autenticación con JWT**: login, registro y **recuperación de contraseña por
  email** (forgot / reset password con token).
- **Panel de administración**: ABM de proyectos, manzanas, lotes y calles.

## Arquitectura

Tres servicios independientes detrás de un **reverse proxy Nginx**, orquestados
con **Docker Compose**:

```
                    ┌─────────────┐
   navegador  ───►  │   Nginx     │  (reverse proxy)
                    └──────┬──────┘
          ┌────────────────┼────────────────┐
          ▼                ▼                 ▼
 ┌─────────────┐   ┌─────────────┐   ┌─────────────┐
 │  frontend   │   │ user-service│   │ map-service │
 │   (React)   │   │ (Node/Exp.) │   │ (Node/Exp.) │
 └─────────────┘   └──────┬──────┘   └──────┬──────┘
                          ▼                 ▼
                   ┌─────────────┐   ┌─────────────┐
                   │ PostgreSQL  │   │ PostgreSQL  │
                   │  (usuarios) │   │   (mapa)    │
                   └─────────────┘   └─────────────┘
```

| Servicio | Tecnología | Responsabilidad |
|---|---|---|
| **frontend-service** | React | Interfaz: landing, catálogo, mapa, panel admin |
| **user-services** | Node.js + Express + PostgreSQL | Autenticación (JWT), usuarios, recuperación de contraseña |
| **map-services** | Node.js + Express + PostgreSQL | Proyectos, manzanas, lotes, calles e imágenes del loteo |
| **nginx** | Nginx | Reverse proxy y ruteo entre servicios |

Cada servicio sigue un patrón **MVC** (`config` / `models` / `controllers` /
`routes` / `services`), con `middleware` de autenticación en el servicio de
usuarios.

## Datos geoespaciales (PostGIS)

El plano no son imágenes: cada entidad del loteo se guarda como **geometría real**
en **PostGIS** (extensión espacial de PostgreSQL) y se dibuja a escala sobre el mapa.

- **Tipos de geometría** (SRID **4326 / WGS84**): `geometry(Polygon, 4326)` para
  proyectos, manzanas y lotes; `geometry(LineString, 4326)` para las calles.
  Ver el esquema en [map-services/init.sql](map-services/init.sql).
- **Funciones espaciales** usadas en los controladores:
  - `ST_AsGeoJSON` — la base devuelve la geometría como GeoJSON, listo para el mapa.
  - `ST_GeomFromGeoJSON` + `ST_SetSRID` — al crear/editar, el polígono dibujado en
    el navegador se guarda como geometría con su sistema de coordenadas.
  - `ST_Transform` — reproyecta la geometría al sistema del mapa.
- **Render:** el frontend usa **Leaflet / react-leaflet** para pintar los polígonos
  (manzanas y lotes) y las polilíneas (calles) a partir de ese GeoJSON.

Flujo completo: *dibujo en el mapa → GeoJSON → PostGIS (geometría) → GeoJSON →
polígono en Leaflet*.

## CI/CD

Pipeline de despliegue automático con **GitHub Actions**
(el workflow está en [ci/deploy.yml](ci/deploy.yml)): al hacer push,
construye las imágenes Docker, las publica en Docker Hub y despliega en un
servidor **DigitalOcean** por SSH. Todas las credenciales se leen de
*GitHub Secrets*, nunca del código.

## Stack

- **Frontend:** React, React Router, Axios, **Leaflet / react-leaflet**
- **Backend:** Node.js, Express, JWT, PostgreSQL + **PostGIS** (`pg`)
- **Infra:** Docker, Docker Compose, Nginx
- **CI/CD:** GitHub Actions → Docker Hub → DigitalOcean

## Cómo correrlo

```bash
# 1. Crear los .env a partir de las plantillas
cp .env.example .env
cp frontend-service/.env.example frontend-service/.env
cp map-services/.env.example map-services/.env
# 2. Completar los valores (usuarios de BD, JWT_SECRET, etc.)

# 3. Levantar todo
docker compose up --build
```

## Autora

**Saida Subelza Martínez** — Ingeniera en Informática.
[LinkedIn](https://www.linkedin.com/in/saida-subelza-59ab6237b) · ssubelza23@gmail.com
