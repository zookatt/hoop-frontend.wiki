# Frontend - HOOP

## Descripción

El frontend de HOOP es una aplicación web desarrollada con Vue 3 y Vite para la gestión interna de incidencias de un hotel.

La aplicación permite iniciar sesión, redirigir al usuario según su rol y consultar o crear incidencias desde una interfaz mobile-first y responsive.

## Tecnologías utilizadas

- Vue 3
- Vite
- Vue Router
- Axios
- Tailwind CSS 4
- JavaScript
- HTML / CSS

## Funcionalidades implementadas

- Login de usuarios.
- Almacenamiento del token JWT.
- Redirección según rol.
- Layout privado para usuarios autenticados.
- Dashboard reutilizable para:
  - Administrador
  - Recepción
  - Mantenimiento
  - Limpieza
- Resumen de incidencias por estado.
- Listado de incidencias.
- Filtros por estado.
- Vista de detalle de una incidencia en modal.
- Creación de incidencias.
- Logout.
- Interfaz mobile-first.

## Roles

La aplicación contempla los siguientes roles:

- `ADMIN`
- `RECEPTION`
- `MAINTENANCE`
- `CLEANING`

Cada usuario accede a un dashboard correspondiente a su rol.

## Rutas principales

| Ruta | Descripción |
|---|---|
| `/login` | Pantalla de inicio de sesión |
| `/admin` | Dashboard de administrador |
| `/reception` | Dashboard de recepción |
| `/maintenance` | Dashboard de mantenimiento |
| `/cleaning` | Dashboard de limpieza |
| `/incidents` | Listado de incidencias |

Las rutas privadas requieren autenticación.

## Arquitectura del frontend

El proyecto está organizado separando responsabilidades para mantener el código limpio y fácil de mantener.

```txt
src/
├── assets/
│   ├── images/
│   └── styles/
├── components/
│   ├── dashboard/
│   ├── incidents/
│   ├── layout/
│   └── ui/
├── composables/
├── core/
│   ├── api/
│   └── auth/
├── router/
├── shared/
│   ├── constants/
│   └── utils/
└── views/

Separé la lógica de negocio y comunicación con API de los componentes visuales. Las vistas solo coordinan componentes, los servicios llaman al backend y los composables gestionan estado.

views/              -> pantallas y composición
components/         -> UI reutilizable
core/api/           -> llamadas HTTP
core/auth/          -> token, usuario, rutas por rol
composables/        -> lógica de estado: loading, errores, filtros
shared/utils/       -> formatters, labels, reglas visuales

