# Estructura Simplificada del Backend

## 📁 Estructura de Carpetas

```
backend/
│
├── Domain/          # Núcleo del negocio
│   ├── Entities/    # Entidades del dominio
│   ├── Interfaces/  # Contratos (Ports)
│   ├── Services/    # Servicios de dominio
│   └── ValueObjects/# Objetos de valor
│
├── Application/      # Casos de uso
│   ├── DTOs/        # Objetos de transferencia
│   ├── Interfaces/  # Interfaces de aplicación
│   └── UseCases/    # Casos de uso
│
├── Infrastructure/   # Implementaciones técnicas
│   ├── Configurations/  # Configuraciones
│   ├── ExternalServices/# Servicios externos
│   ├── Persistence/     # Base de datos
│   └── Repositories/    # Repositorios
│
└── Presentation/    # API REST
    ├── API/         # Configuración de API
    ├── Controllers/ # Controladores REST
    └── Views/       # Vistas (si las necesitas)
```

## 🎯 Capas Principales

1. **Domain** → Lógica de negocio pura (sin dependencias)
2. **Application** → Casos de uso y orquestación
3. **Infrastructure** → Implementaciones técnicas (BD, APIs)
4. **Presentation** → Controllers REST

## ✅ Ventajas de esta Estructura

- ✅ Separación clara de responsabilidades
- ✅ Fácil de entender y mantener
- ✅ Testeable (Domain sin dependencias)
- ✅ Escalable (agregar código por capas)

