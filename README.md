# Kumamoto Backend

Backend del sistema Kumamoto para la gestión académica de instituciones educativas.

## Tecnologías Utilizadas

* ASP.NET Core
* C#
* Entity Framework
* SQL Server
* Supabase (según configuración del proyecto)

## Funcionalidades

* Autenticación de usuarios.
* Gestión de estudiantes.
* Gestión de docentes.
* Gestión de padres de familia.
* Registro de asistencia.
* Gestión de cursos.
* Gestión de calificaciones.
* Servicios REST API.

## Estructura

```text
Backend
├── Controllers
├── Models
├── DTOs
├── Services
├── Repositories
└── Database
```

## Configuración

Actualizar la cadena de conexión en:

```text
appsettings.json
```

según el entorno de ejecución.

## Ejecución

```bash
dotnet restore
dotnet build
dotnet run
```

## Base de Datos

El script de base de datos se encuentra dentro de la carpeta:

```text
Database/
```

## Autor

Proyecto académico desarrollado para el curso de Ingeniería de Sistemas Computacionales.
