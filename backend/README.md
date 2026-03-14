# Backend - SICOP

Backend desarrollado en ASP.NET Core con Arquitectura Hexagonal simplificada.

## Estructura del Proyecto

```
backend
│
├── Domain          # Núcleo del negocio (Entidades, Interfaces)
├── Application     # Casos de uso y DTOs
├── Infrastructure   # Implementaciones técnicas (BD, Repositorios)
└── Presentation    # Controllers y API
```

## Tecnologías

- .NET 8.0
- ASP.NET Core Web API

## Configuración

1. Ejecutar el proyecto: `dotnet run`

## Arquitectura

Arquitectura Hexagonal simplificada con 4 capas principales:

- **Domain**: Entidades del negocio e interfaces (sin dependencias externas)
- **Application**: Casos de uso, DTOs y lógica de aplicación
- **Infrastructure**: Repositorios, base de datos y servicios externos
- **Presentation**: Controllers REST que exponen la API

