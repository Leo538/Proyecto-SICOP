# Proyecto SICOP

Sistema de Gestión de Proyectos de Software con arquitectura full-stack.

## Estructura del Proyecto

```
Proyecto-SICOP/
│
├── backend/          # Backend en ASP.NET Core (Arquitectura Hexagonal)
└── frontend/         # Frontend en Angular 20.1.0
```

## Backend

Backend desarrollado en **C# (.NET 8.0)** siguiendo **Arquitectura Hexagonal (Ports and Adapters)**.

### Tecnologías
- ASP.NET Core Web API
- Entity Framework Core
- SQL Server

### Estructura
- **Domain**: Entidades, Value Objects, Interfaces del dominio
- **Application**: Use Cases, DTOs, Interfaces de aplicación
- **Infrastructure**: Persistencia, Repositorios, Servicios externos
- **Presentation**: Controllers, API

### Configuración

1. Navegar a la carpeta `backend`:
```bash
cd backend
```

2. Restaurar dependencias:
```bash
dotnet restore
```

3. Configurar la cadena de conexión en `appsettings.json`

4. Ejecutar el proyecto:
```bash
dotnet run
```

El backend estará disponible en `http://localhost:5000` (o el puerto configurado).

### Endpoints

- `GET /api/blog` - Obtener todos los posts del blog
- `POST /api/blog` - Crear un nuevo post
- `GET /api/project` - Obtener todos los proyectos

## Frontend

Frontend desarrollado en **Angular 20.1.0** con Standalone Components, Signals y RxJS.

### Tecnologías
- Angular 20.1.0
- TypeScript 5.6
- SASS/SCSS
- RxJS 7.8.0
- Signals (Angular Signals)

### Estructura
- **components**: Componentes reutilizables (header, footer, hero, blog, projects)
- **pages**: Páginas/Views (home, blog, projects, services)
- **services**: Servicios HTTP
- **interfaces**: Interfaces TypeScript
- **shared**: Recursos compartidos (models, services)

### Configuración

1. Navegar a la carpeta `frontend`:
```bash
cd frontend
```

2. Instalar dependencias:
```bash
npm install
```

3. Ejecutar el proyecto:
```bash
npm start
```

El frontend estará disponible en `http://localhost:4200`.

## Integración

El frontend consume la API del backend mediante:
- `http://localhost:5000/api/blog`
- `http://localhost:5000/api/project`

Los servicios Angular usan **RxJS Observables** para manejar las peticiones HTTP.

## Desarrollo

### Backend
```bash
cd backend
dotnet watch run
```

### Frontend
```bash
cd frontend
npm start
```

## Características

- ✅ Arquitectura Hexagonal en el backend
- ✅ Standalone Components en Angular
- ✅ Signals para manejo de estado reactivo
- ✅ RxJS Observables para peticiones HTTP
- ✅ Separación clara de responsabilidades
- ✅ CORS configurado para comunicación frontend-backend

