# Sistema de Gestión Logística — Microservicios

Trabajo Práctico Integrador desarrollado para la materia **Backend** en la **UTN Facultad Regional Córdoba**.

## Descripción

Sistema de gestión logística basado en una arquitectura de microservicios. Permite gestionar camiones, depósitos y pedidos de forma independiente, integrando la API de Google Maps para el procesamiento de datos de localización.

## Microservicios

| Servicio | Descripción |
|---|---|
| `camiones-service` | Gestión de la flota de camiones |
| `depositos-service` | Administración de depósitos y stock |
| `pedidos-service` | Registro y seguimiento de pedidos |
| `gateway` | API Gateway centralizado para enrutamiento |
| `commonlib` | Librería compartida entre servicios |

## Tecnologías

- Java
- Spring Boot
- Docker / Docker Compose
- API Gateway
- Google Maps API
- REST API

## Cómo correrlo

1. Clonar el repositorio
```bash
git clone https://github.com/zecchinvalentino8-boop/tp.git
```
2. Ir a la carpeta de Docker
```bash
cd compose-docker
```
3. Levantar los servicios
```bash
docker-compose up
```

## Autor

Valentino Zecchin — UTN FRC
