# Manual Técnico — Protección Inmediata SC

| Campo | Valor |
|---|---|
| Sistema | Protección Inmediata SC |
| Tipo | Aplicación web Full Stack (SPA + API REST + WebSocket) |
| Frontend | Angular 22 (TypeScript 6, SCSS, Vitest) |
| Backend | Django 6.1 + Django REST Framework 3.18 + Django Channels 4.3 |
| Base de datos | PostgreSQL (producción) / SQLite (desarrollo) |
| Despliegue | Backend en Railway (Daphne/ASGI) · Frontend en Netlify |
| Versión del documento | 1.0 — diciembre de 2026 |

---

## Tabla de contenido

1. [Introducción](#1-introducción)
2. [Arquitectura del sistema](#2-arquitectura-del-sistema)
3. [Requisitos de hardware y software](#3-requisitos-de-hardware-y-software)
4. [Backend](#4-backend)
5. [Modelo de datos](#5-modelo-de-datos)
6. [API REST — referencia de endpoints](#6-api-rest--referencia-de-endpoints)
7. [Chat en tiempo real (WebSocket)](#7-chat-en-tiempo-real-websocket)
8. [Frontend](#8-frontend)
9. [Seguridad](#9-seguridad)
10. [Reglas de negocio](#10-reglas-de-negocio)
11. [Configuración (variables de entorno)](#11-configuración-variables-de-entorno)
12. [Instalación y ejecución local](#12-instalación-y-ejecución-local)
13. [Despliegue en producción](#13-despliegue-en-producción)
14. [Pruebas automatizadas](#14-pruebas-automatizadas)
15. [Mantenimiento y operación](#15-mantenimiento-y-operación)
16. [Solución de problemas](#16-solución-de-problemas)
17. [Limitaciones conocidas y trabajo futuro](#17-limitaciones-conocidas-y-trabajo-futuro)
18. [Glosario](#18-glosario)

---

## 1. Introducción

### 1.1 Propósito

Este manual describe la arquitectura, los componentes, la configuración, la instalación, el
despliegue y el mantenimiento de **Protección Inmediata SC**. Está dirigido a desarrolladores,
administradores de sistemas y evaluadores técnicos que necesiten entender, ejecutar, mantener o
extender el sistema.

### 1.2 Descripción del sistema

Protección Inmediata SC es una plataforma web que permite:

- Registrar denuncias de **violencia intrafamiliar, abuso, acoso u otras situaciones**, en
  modalidad **pública** o **anónima**.
- Hacer **seguimiento** del estado de cada denuncia con un historial (línea de tiempo).
- Recibir **acompañamiento profesional** mediante un **chat privado en tiempo real** entre la
  persona denunciante y el profesional asignado.
- Consultar **contenidos informativos**: noticias, pódcast (enlaces externos) y un foro comunitario.
- **Administrar** usuarios, roles, casos y contenidos.

### 1.3 Alcance

El sistema cubre las historias de usuario HU-01 a HU-08:

| HU | Descripción |
|----|-------------|
| HU-01 | Registro e inicio de sesión |
| HU-02 | Consulta y gestión del perfil |
| HU-03 | Denuncias públicas o anónimas |
| HU-04 | Consulta y seguimiento de denuncias |
| HU-05 | Gestión y atención de denuncias |
| HU-06 | Comunicación mediante chat |
| HU-07 | Noticias, pódcast y foro |
| HU-08 | Administración de contenidos |

### 1.4 Principio de diseño central

> **La seguridad se aplica en el backend, no en la interfaz.** Los guards y la ocultación de
> campos en Angular son solo de experiencia de usuario; Django vuelve a comprobar cada rol,
> propiedad, asignación y regla de anonimato en cada solicitud HTTP y en cada mensaje WebSocket.

---

## 2. Arquitectura del sistema

### 2.1 Vista general

```
┌──────────────────────────┐        HTTPS / JSON + JWT          ┌─────────────────────────────┐
│  Navegador               │ ─────────────────────────────────▶ │  Django REST Framework      │
│  Angular 22 (SPA)        │                                    │  (config.asgi → Daphne)     │
│  Netlify (estático)      │ ── WSS /ws/chat/{id}/?token=… ───▶ │  Django Channels            │
└──────────────────────────┘                                    │  ChatConsumer               │
                                                                └───────┬───────────┬─────────┘
                                                                        │ ORM       │ Channel layer
                                                                        ▼           ▼
                                                              ┌──────────────┐ ┌────────────┐
                                                              │ PostgreSQL / │ │ Redis      │
                                                              │ SQLite       │ │ (memoria   │
                                                              └──────────────┘ │ en local)  │
                                                                               └────────────┘
```

### 2.2 Estilo arquitectónico

- **Cliente–servidor desacoplado**: SPA Angular que consume una API REST stateless (JWT).
- **Backend modular por dominio**: una app Django por dominio funcional (`usuarios`, `denuncias`,
  `chat`, …), cada una con sus propios modelos, serializers, vistas, rutas, admin, migraciones y
  pruebas.
- **Frontend por capas**: `core` (transversal, sin UI), `shared` (componentes reutilizables) y
  `features` (pantallas por dominio, cargadas de forma diferida).
- **Tiempo real** mediante ASGI (Daphne) + Django Channels; el canal REST sirve como respaldo
  persistente.

### 2.3 Repositorios y estructura raíz

El proyecto está compuesto por dos repositorios Git independientes:

```
ProteccionInmediataSC/
├── README.md            Documentación funcional general
├── MANUAL_TECNICO.md    Este documento
├── backend/             API Django (repositorio backendProteccionSC)
└── frontEnd/            Cliente Angular (repositorio frontendProteccionSC)
```

---

## 3. Requisitos de hardware y software

### 3.1 Entorno de desarrollo

| Componente | Versión mínima / probada |
|---|---|
| Sistema operativo | Windows 10/11, Linux o macOS |
| Python | 3.14+ |
| Node.js | 20+ (probado con 22 en Netlify y 26 en local) |
| npm | 11+ |
| Git | 2.x |
| PostgreSQL | 14+ (opcional en local; SQLite por defecto) |
| Redis | 6+ (opcional en local; obligatorio en producción) |
| Navegador | Chrome, Edge, Firefox o Safari actualizados |

Hardware recomendado para desarrollo: CPU de 2 núcleos, 8 GB de RAM y 2 GB libres en disco
(principalmente por `node_modules` y el entorno virtual de Python).

### 3.2 Dependencias del backend (`backend/requirements.txt`)

| Paquete | Versión | Uso |
|---|---|---|
| Django | >=6.1,<6.2 | Framework web y ORM |
| djangorestframework | >=3.18,<3.19 | API REST |
| djangorestframework-simplejwt | >=5.5,<5.6 | Autenticación JWT y lista negra de tokens |
| django-cors-headers | >=4.9,<5.0 | CORS |
| channels | >=4.3,<4.4 | WebSockets |
| channels-redis | >=4.2,<5.0 | Channel layer distribuido |
| daphne | >=4.2,<4.3 | Servidor ASGI |
| psycopg[binary] | >=3.3,<3.4 | Driver de PostgreSQL |
| dj-database-url | >=2.2,<3.0 | Lectura de `DATABASE_URL` |
| whitenoise | >=6.7,<7.0 | Archivos estáticos en producción |
| python-dotenv | >=1.2,<2.0 | Carga de `.env` |
| Pillow | >=13.0,<14.0 | Validación de imágenes |
| django-anymail | >=11,<12 | Envío de correo por API HTTP (Resend, SendGrid, …) |

### 3.3 Dependencias del frontend (`frontEnd/package.json`)

| Paquete | Versión | Uso |
|---|---|---|
| @angular/* (core, common, router, forms, platform-browser, compiler) | ^22.2 | Framework SPA |
| rxjs | ~7.8 | Programación reactiva |
| sweetalert2 | ^11.26 | Diálogos y alertas |
| motion | ^14.10 | Animaciones (MIT) |
| @fontsource/inter | ^5.3 | Tipografía Inter local |
| typescript (dev) | ~6.0 | Lenguaje |
| vitest + jsdom (dev) | ^5.0 / ^30.0 | Pruebas unitarias |
| @angular/cli, @angular/build (dev) | ^22.2 | Compilación |
| prettier (dev) | ^3.8 | Formato de código |

---

## 4. Backend

### 4.1 Estructura de carpetas

```
backend/
├── manage.py
├── requirements.txt
├── railway.json                 Configuración de build/deploy en Railway
├── config/
│   ├── settings.py              Configuración por variables de entorno
│   ├── urls.py                  Rutas raíz (/admin, /api/*, /media/*)
│   ├── asgi.py                  HTTP + WebSocket con JWTAuthMiddleware
│   └── wsgi.py
└── apps/
    ├── core/                    Base compartida
    ├── usuarios/                Usuario, roles, auth, recuperación, admin de cuentas
    ├── perfiles/                Perfil propio
    ├── denuncias/               Denuncias, seguimiento, asignación
    ├── chat/                    Conversaciones, mensajes, consumer WebSocket
    ├── noticias/                Noticias
    ├── podcasts/                Pódcast por enlace externo
    ├── foro/                    Publicaciones y respuestas
    └── notificaciones/          Notificaciones internas
```

Cada app contiene `models.py`, `serializers.py`, `views.py`, `urls.py`, `admin.py`,
`migrations/` y `tests/`.

### 4.2 Responsabilidad de cada app

| App | Responsabilidad | Archivos clave |
|---|---|---|
| `core` | Modelo abstracto `TimeStampedModel`, `StoredFile` (archivos en BD), permisos por rol, paginación, throttling, excepción 409, validadores, almacenamiento en BD, comando `seed_demo` | `permissions.py`, `validators.py`, `pagination.py`, `throttling.py`, `exceptions.py`, `storage.py`, `management/commands/seed_demo.py` |
| `usuarios` | Usuario personalizado (email como identificador), roles, registro, login JWT, `/me/`, recuperación de contraseña, gestión administrativa de cuentas | `models.py`, `views.py`, `recovery_views.py`, `services.py` |
| `perfiles` | Lectura y edición del perfil propio (siempre `request.user`) | `views.py`, `serializers.py` |
| `denuncias` | Denuncia, `SeguimientoDenuncia`, serializers separados por rol, asignación automática y manual, bloqueo de casos finalizados | `models.py`, `serializers.py`, `services.py`, `views.py` |
| `chat` | `Conversacion` y `Mensaje`, API REST, `ChatConsumer` WebSocket, permisos de participación | `models.py`, `views.py`, `consumers.py`, `permissions.py`, `routing.py` |
| `noticias` | Noticias con categoría, portada y destacado; lectura pública, CRUD admin | `models.py`, `views.py` |
| `podcasts` | Episodios alojados externamente (enlace HTTPS) con portada; lectura pública, CRUD admin | `models.py`, `views.py` |
| `foro` | Publicaciones y respuestas; el autor o el administrador gestionan su contenido | `models.py`, `views.py` |
| `notificaciones` | Notificaciones internas por usuario y servicio `notificar(...)` | `models.py`, `services.py`, `views.py` |

### 4.3 Configuración global de Django REST Framework

| Parámetro | Valor |
|---|---|
| Autenticación por defecto | `JWTAuthentication` (encabezado `Authorization: Bearer <access>`) |
| Permiso por defecto | `IsAuthenticated` |
| Paginación | `StandardPagination` — 10 por página, `?page_size=` hasta 100 |
| Formato de listados | `{ "count", "next", "previous", "results" }` |
| Filtro por defecto | `SearchFilter` (`?search=` sobre `search_fields` de cada vista) |
| Idioma / zona horaria | `es-co` / `America/Bogota`, `USE_TZ=True` |

### 4.4 Autenticación JWT (SimpleJWT)

| Parámetro | Valor |
|---|---|
| Vida del access token | `JWT_ACCESS_MINUTES` (por defecto 60 min) |
| Vida del refresh token | `JWT_REFRESH_DAYS` (por defecto 7 días) |
| Rotación de refresh | Desactivada |
| Lista negra | `rest_framework_simplejwt.token_blacklist` (se usa al restablecer contraseña) |
| Claims adicionales | `role`, `email` |

El login (`POST /api/auth/login/`) devuelve `access`, `refresh` y el objeto `user` con su rol.

### 4.5 Permisos reutilizables (`apps/core/permissions.py`)

| Clase | Regla |
|---|---|
| `RolePermission` | Base: usuario autenticado con `role` igual al requerido. **Sin bypass de superusuario.** |
| `IsUsuario` | `role == "USUARIO"` |
| `IsProfesional` | `role == "PROFESIONAL"` |
| `IsAdministrador` | `role == "ADMINISTRADOR"` |
| `IsOwnerOrReadOnly` | Lectura libre; escritura solo para el dueño del objeto |
| `EsParticipanteDeConversacion` (chat) | Solo el denunciante o el profesional **actualmente asignado**; administrador siempre denegado |
| `EsAutorOAdministrador` (foro) | Lectura para autenticados; edición/borrado para el autor o el administrador |

### 4.6 Servicios de negocio

**`apps/denuncias/services.py`**

| Función | Descripción |
|---|---|
| `profesionales_habilitados()` | Profesionales activos anotados con `casos_activos` (asignados y no finalizados), ordenados por carga y luego `id`. |
| `asignar_profesional_automatico(denuncia)` | En transacción y con `select_for_update` (si el motor lo soporta) elige al profesional con menos casos activos; pasa la denuncia de `PENDIENTE` a `EN_PROCESO` y registra un seguimiento de "Sistema". Devuelve `None` si no hay profesionales. |
| `registrar_pendiente_de_asignacion(denuncia)` | Registra en el historial que no hay profesionales disponibles. |
| `asegurar_editable(denuncia)` | Lanza `ConflictoDeEstado` (HTTP 409) si la denuncia está `FINALIZADA`. |
| `refrescar_seguimientos(denuncia)` | Invalida el caché de `prefetch_related` para que la respuesta incluya el historial recién creado. |

**`apps/notificaciones/services.py`**

| Función | Descripción |
|---|---|
| `notificar(usuario, titulo, mensaje, tipo, url)` | Crea una notificación interna. |
| `notificar_mensaje(mensaje)` | Notifica a los participantes del chat excepto al remitente; nunca al administrador. |

### 4.7 Validadores (`apps/core/validators.py`)

| Validador | Regla |
|---|---|
| `validar_fecha_sucesos` | La fecha de los hechos no puede ser posterior a `timezone.localdate()`. Opcional. |
| `validar_fecha_nacimiento` | No futura y edad mínima de **10 años** (calculada por día y mes). Opcional. |
| `validar_telefono` | Solo dígitos, entre 7 y 10 caracteres. Opcional. |
| `validar_enlace_https` | El enlace debe comenzar con `https://`. |
| `validar_imagen` | Extensión JPG/JPEG/PNG/WEBP, MIME `image/jpeg|png|webp`, tamaño ≤ `MAX_IMAGE_UPLOAD_MB` y bytes decodificables por Pillow (`Image.verify()`). |

### 4.8 Almacenamiento de archivos multimedia

| Modo | Configuración | Comportamiento |
|---|---|---|
| Sistema de archivos (por defecto) | `MEDIA_ROOT` | Archivos en disco, servidos en `/media/…`. En producción requiere un volumen persistente. |
| Base de datos | `MEDIA_STORAGE=db` | `DatabaseStorage` guarda los bytes en el modelo `StoredFile`; se sirven con `apps.core.views.servir_media`. Persiste sin volumen ni servicio externo. |

Al reemplazar o eliminar una imagen se borra el archivo anterior.

### 4.9 Correo electrónico

- **Desarrollo**: `console.EmailBackend` (el mensaje se imprime en la consola).
- **SMTP**: `EMAIL_HOST`, `EMAIL_PORT`, `EMAIL_USE_TLS` / `EMAIL_USE_SSL` (mutuamente excluyentes).
- **Proveedor HTTP (producción)**: Railway bloquea los puertos SMTP salientes, por lo que se usa
  `django-anymail` con `EMAIL_PROVIDER` (`resend`, `sendgrid`, `brevo`, `mailgun`, `postmark`,
  `mailjet`) y `EMAIL_API_KEY`.
- Si el envío real falla, la API responde **503** en lugar de simular éxito.

### 4.10 Comando de datos de demostración

```bash
python manage.py seed_demo
```

Idempotente (se puede ejecutar varias veces sin duplicar). Crea tres cuentas (una por rol),
denuncias públicas y anónimas con seguimiento, noticias, pódcast, hilos del foro y una
conversación con mensajes. Cada contraseña se valida con `validate_password`; si no cumple, el
comando falla en lugar de crear una cuenta débil. Las credenciales de demostración están
documentadas en el `README.md` y **no deben usarse en producción**.

### 4.11 Panel de administración de Django

Disponible en `/admin/`. `Mensaje` **no** está registrado a propósito, para que el chat privado
no sea accesible ni siquiera desde el panel. Los superusuarios creados con `createsuperuser`
reciben el rol `ADMINISTRADOR` y deben indicar un `documento`.

---

## 5. Modelo de datos

### 5.1 Diagrama entidad–relación

```
                         ┌────────────────────┐
                         │      Usuario       │
                         │ email (único)      │
                         │ documento (único)  │
                         │ role               │
                         └─────────┬──────────┘
     ┌──────────────┬──────────────┼──────────────┬──────────────┬────────────────┐
     │1:N           │1:N           │M:N           │1:N           │1:N             │1:N
     ▼ denunciante  ▼ profesional  ▼              ▼              ▼                ▼
┌──────────┐  (asignado, SET_NULL)┌────────────┐ ┌────────────┐ ┌──────────────┐ ┌─────────────────┐
│ Denuncia │◀─────────────────────│Conversacion│ │Notificacion│ │Noticia/Podcast│ │Publicacion foro │
└────┬─────┘        1:N           └─────┬──────┘ └────────────┘ └──────────────┘ └───────┬─────────┘
     │1:N                               │1:N                                             │1:N
     ▼                                  ▼                                                ▼
┌────────────────────┐            ┌──────────┐                                     ┌───────────┐
│SeguimientoDenuncia │            │ Mensaje  │                                     │ Respuesta │
└────────────────────┘            └──────────┘                                     └───────────┘

Usuario ─1:N─ TokenRecuperacion        StoredFile (independiente, multimedia en BD)
```

Todos los modelos de dominio heredan de `TimeStampedModel` (`creado_en`, `actualizado_en`).

### 5.2 Diccionario de datos

#### `usuarios.Usuario` (modelo de autenticación, `AUTH_USER_MODEL`)

| Campo | Tipo | Restricciones | Descripción |
|---|---|---|---|
| id | BigAutoField | PK | Identificador |
| email | EmailField | único, obligatorio, normalizado a minúsculas | Usuario de login (`USERNAME_FIELD`) |
| nombre_completo | CharField(150) | obligatorio | Nombre |
| telefono | CharField(30) | opcional, 7–10 dígitos | Teléfono |
| documento | CharField(40) | **único, obligatorio, inmutable** | Documento de identidad (texto, conserva ceros) |
| direccion | CharField(200) | opcional | Dirección |
| fecha_nacimiento | DateField | opcional, no futura, edad ≥ 10 | Fecha de nacimiento |
| role | CharField(20) | `USUARIO` · `PROFESIONAL` · `ADMINISTRADOR` | Rol exclusivo |
| is_active | Boolean | por defecto `True` | Cuenta habilitada |
| is_staff | Boolean | por defecto `False` | Acceso al admin de Django |
| date_joined | DateTime | por defecto ahora | Fecha de registro |
| password | (AbstractBaseUser) | hash | Contraseña |

#### `usuarios.TokenRecuperacion`

| Campo | Tipo | Descripción |
|---|---|---|
| usuario | FK → Usuario (CASCADE) | Dueño del token |
| token_hash | CharField(64), único | **Solo el hash SHA-256** del token |
| creado_en / expira_en | DateTime | Vigencia |
| usado | Boolean | Un solo uso |

#### `denuncias.Denuncia`

| Campo | Tipo | Restricciones | Descripción |
|---|---|---|---|
| codigo | UUID | único, no editable | Código; `identificador` = primer bloque en mayúsculas |
| denunciante | FK → Usuario (CASCADE) | obligatorio | Vínculo interno con el autor (nunca expuesto en anónimas) |
| modalidad | CharField(10) | `PUBLICA` · `ANONIMA` | Modalidad |
| tipo_situacion | CharField(30) | `VIOLENCIA_INTRAFAMILIAR` · `ABUSO` · `ACOSO` · `OTRO` | Tipo |
| descripcion | Text | obligatorio | Descripción de los hechos |
| ubicacion | CharField(200) | opcional | Lugar |
| fecha_hechos | Date | opcional, no futura | Fecha de los sucesos |
| estado | CharField(15) | `PENDIENTE` · `EN_PROCESO` · `FINALIZADA` (mostrado "Completada") | Estado |
| profesional_asignado | FK → Usuario (SET_NULL) | opcional, solo rol PROFESIONAL | Profesional responsable |

#### `denuncias.SeguimientoDenuncia`

| Campo | Tipo | Descripción |
|---|---|---|
| denuncia | FK → Denuncia (CASCADE) | Denuncia |
| autor | FK → Usuario (SET_NULL), opcional | `null` = acción del Sistema |
| estado_anterior / estado_nuevo | CharField(15) | Transición |
| observacion | Text | Observación |

#### `chat.Conversacion` y `chat.Mensaje`

| Modelo | Campo | Descripción |
|---|---|---|
| Conversacion | denuncia (FK, CASCADE) | Toda conversación pertenece a una denuncia |
| Conversacion | participantes (M2M → Usuario) | Participantes registrados (la autorización real se calcula desde la asignación actual) |
| Mensaje | conversacion (FK), remitente (FK) | Hilo y autor |
| Mensaje | contenido (Text), leido (Bool) | Contenido y estado de lectura |

#### `noticias.Noticia`

| Campo | Tipo | Descripción |
|---|---|---|
| titulo | CharField(200) | Título |
| resumen | CharField(300) | Resumen opcional |
| contenido | Text | Cuerpo |
| categoria | `PREVENCION` · `ACOMPANAMIENTO` · `DERECHOS` · `COMUNIDAD` · `INSTITUCIONAL` | Categoría |
| imagen | ImageField (`noticias/portadas/`) | Portada validada |
| destacada / publicado | Boolean | Destacada y visibilidad |
| autor | FK → Usuario (SET_NULL) | Autor |
| fecha_publicacion | DateTime | Orden: destacadas primero, luego más recientes |

#### `podcasts.Podcast`

| Campo | Tipo | Descripción |
|---|---|---|
| titulo, descripcion, programa | Texto | Datos del episodio |
| plataforma | `SPOTIFY` · `YOUTUBE` · `APPLE_PODCASTS` · `OTRA` | Plataforma |
| enlace | URLField(500), **HTTPS obligatorio** | Enlace oficial del episodio |
| portada | ImageField (`podcasts/portadas/`) | Portada validada |
| autor, publicado, fecha_publicacion | — | Igual que noticias |

#### `foro.Publicacion` y `foro.Respuesta`

| Modelo | Campos |
|---|---|
| Publicacion | titulo (200), contenido, autor (FK, CASCADE) |
| Respuesta | publicacion (FK, CASCADE), autor (FK, CASCADE), contenido |

#### `notificaciones.Notificacion`

| Campo | Descripción |
|---|---|
| usuario (FK, CASCADE) | Destinatario |
| titulo (150), mensaje | Texto |
| tipo | `DENUNCIA` · `ESTADO` · `MENSAJE` · `SISTEMA` |
| url (255) | Ruta del frontend a la que lleva la notificación |
| leida | Estado de lectura |

#### `core.StoredFile`

| Campo | Descripción |
|---|---|
| name (único), content (binario), content_type, size, creado_en | Archivo multimedia almacenado en la base de datos (`MEDIA_STORAGE=db`) |

### 5.3 Migraciones

| App | Migraciones |
|---|---|
| usuarios | `0001_initial`, `0002_tokenrecuperacion`, `0003_alter_usuario_documento` (único/obligatorio), `0004_alter_usuario_fecha_nacimiento` |
| denuncias | `0001_initial`, `0002_alter_denuncia_estado_and_more`, `0003_alter_denuncia_fecha_hechos` |
| noticias | `0001_initial`, `0002_…categoria…` |
| podcasts | `0001_initial`, `0002_external_links`, `0003_alter_podcast_options` |
| core, chat, foro, notificaciones | `0001_initial` |

Verificar que no hay cambios sin migrar: `python manage.py makemigrations --check --dry-run`.

---

## 6. API REST — referencia de endpoints

URL base local: `http://localhost:8000/api`. Todas las rutas requieren
`Authorization: Bearer <access>` salvo las marcadas como **Público**.

### 6.1 Autenticación y usuarios — `/api/auth/`

| Método | Ruta | Acceso | Descripción |
|---|---|---|---|
| POST | `/auth/register/` | Público | Registro; la cuenta nace con rol `USUARIO`. Documento obligatorio y único. |
| POST | `/auth/login/` | Público | Devuelve `access`, `refresh` y `user`. |
| POST | `/auth/refresh/` | Público | Renueva el `access` a partir del `refresh`. |
| GET | `/auth/me/` | Autenticado | Datos del usuario actual. |
| POST | `/auth/password-reset/` | Público, limitado por IP | Solicita el enlace; respuesta **siempre genérica**. |
| GET | `/auth/password-reset/validate/?token=…` | Público | Indica si el token sigue vigente. |
| POST | `/auth/password-reset/confirm/` | Público, limitado por IP | Cambia la contraseña, quema el token y revoca los refresh tokens. |
| GET | `/auth/usuarios/` | ADMINISTRADOR | Lista usuarios (excluye al admin actual). `?search=` por email/nombre. |
| GET | `/auth/usuarios/{id}/` | ADMINISTRADOR | Detalle. |
| PUT/PATCH | `/auth/usuarios/{id}/` | ADMINISTRADOR | Cambia rol / estado. No puede desactivarse a sí mismo. Documento y correo inmutables. |

Ejemplo de login:

```http
POST /api/auth/login/
Content-Type: application/json

{ "email": "usuario@ejemplo.com", "password": "********" }
```

```json
{
  "access": "eyJ...",
  "refresh": "eyJ...",
  "user": { "id": 3, "email": "usuario@ejemplo.com", "nombre_completo": "…", "role": "USUARIO" }
}
```

### 6.2 Perfil — `/api/perfiles/`

| Método | Ruta | Acceso | Descripción |
|---|---|---|---|
| GET | `/perfiles/mi-perfil/` | Autenticado | Perfil propio. |
| PUT/PATCH | `/perfiles/mi-perfil/` | Autenticado | Edita el perfil propio; `id`, `email`, `role`, `documento` y `date_joined` son de solo lectura. |

### 6.3 Denuncias — `/api/denuncias/`

| Método | Ruta | Acceso | Descripción |
|---|---|---|---|
| GET | `/denuncias/mis-denuncias/` | USUARIO | Solo las denuncias propias. |
| POST | `/denuncias/mis-denuncias/` | USUARIO | Crea la denuncia, seguimiento inicial, **asignación automática** y notificaciones. |
| GET | `/denuncias/mis-denuncias/{id}/` | Dueño | Detalle con historial. |
| GET | `/denuncias/profesional/` | PROFESIONAL | **Solo los casos asignados al profesional**. Filtros `?estado=`, `?modalidad=`. |
| GET | `/denuncias/profesional/{id}/` | PROFESIONAL asignado | Detalle anonimizado (404 si no está asignado). |
| POST | `/denuncias/profesional/{id}/cambiar_estado/` | PROFESIONAL asignado | Body `{ "estado", "observacion" }`. Devuelve la denuncia con el historial actualizado. 409 si está finalizada. |
| GET | `/denuncias/admin/` | ADMINISTRADOR | Supervisión. Filtros `?estado=`, `?asignacion=pendientes|asignadas`. |
| GET | `/denuncias/admin/{id}/` | ADMINISTRADOR | Detalle (serializer seguro para anonimato). |
| GET | `/denuncias/admin/profesionales/` | ADMINISTRADOR | Profesionales activos con su número de casos activos. |
| POST | `/denuncias/admin/{id}/asignar/` | ADMINISTRADOR | Body `{ "profesional": id }`. Asigna o reasigna; registra seguimiento. 409 si está finalizada. |

Ejemplo de creación:

```http
POST /api/denuncias/mis-denuncias/
{
  "modalidad": "ANONIMA",
  "tipo_situacion": "ACOSO",
  "descripcion": "Descripción de los hechos…",
  "ubicacion": "Bogotá",
  "fecha_hechos": "2026-11-30"
}
```

Respuesta `201 Created`:

```json
{ "detail": "Denuncia registrada correctamente.", "denuncia": { "id": 12, "identificador": "3F2A9C1B", "estado": "EN_PROCESO", "seguimientos": [ … ] } }
```

### 6.4 Chat — `/api/chat/`

| Método | Ruta | Acceso | Descripción |
|---|---|---|---|
| GET | `/chat/conversaciones/` | Denunciante / profesional asignado | Conversaciones accesibles. |
| POST | `/chat/conversaciones/` | Denunciante / profesional asignado | Abre u obtiene la conversación de una denuncia. |
| GET | `/chat/conversaciones/{id}/` | Participante | Detalle. |
| GET | `/chat/conversaciones/{id}/mensajes/` | Participante | Historial paginado. |
| POST | `/chat/conversaciones/{id}/mensajes/` | Participante | Envía un mensaje (respaldo si no hay WebSocket); también lo difunde al grupo. 409 si la denuncia está finalizada. |
| POST | `/chat/conversaciones/{id}/marcar_leidos/` | Participante | Marca como leídos los mensajes recibidos. |

El administrador recibe **403** en todo el módulo.

### 6.5 Contenidos

| Método | Ruta | Acceso | Descripción |
|---|---|---|---|
| GET | `/noticias/` · `/noticias/{id}/` | Público | Noticias publicadas. Filtros `?search=`, `?categoria=`, `?destacada=`; el admin además `?publicado=`. |
| POST/PUT/PATCH/DELETE | `/noticias/…` | ADMINISTRADOR | CRUD (`multipart/form-data` para la portada; `imagen=null` la elimina). |
| GET | `/podcasts/` · `/podcasts/{id}/` | Público | Pódcast publicados. `?search=`; admin `?publicado=`. |
| POST/PUT/PATCH/DELETE | `/podcasts/…` | ADMINISTRADOR | CRUD; `enlace` debe ser HTTPS (si no, 400). |
| GET/POST | `/foro/publicaciones/` | Autenticado | Lista (`?search=`) y creación. |
| GET/PUT/PATCH/DELETE | `/foro/publicaciones/{id}/` | Lectura: autenticado; escritura: autor o ADMIN | Detalle con respuestas. |
| POST | `/foro/publicaciones/{id}/responder/` | Autenticado | Agrega una respuesta. |
| DELETE | `/foro/respuestas/{id}/` | Autor o ADMIN | Elimina una respuesta. |

### 6.6 Notificaciones — `/api/notificaciones/`

| Método | Ruta | Descripción |
|---|---|---|
| GET | `/notificaciones/` | Notificaciones propias (paginadas). |
| GET | `/notificaciones/no_leidas/` | `{ "no_leidas": n }` |
| POST | `/notificaciones/{id}/marcar_leida/` | Marca una como leída. |
| POST | `/notificaciones/marcar_todas_leidas/` | Marca todas como leídas. |

### 6.7 Códigos de respuesta

| Código | Significado en el sistema |
|---|---|
| 200 / 201 / 204 | Éxito / creado / eliminado |
| 400 | Error de validación (`{ "campo": ["mensaje"] }`) |
| 401 | Token ausente, inválido o expirado (el frontend intenta renovar una vez) |
| 403 | Rol sin permiso (p. ej. admin en chat o atención) |
| 404 | Recurso inexistente **o fuera del alcance del usuario** (no revela existencia) |
| 409 | `denuncia_completada`: escritura sobre una denuncia `FINALIZADA` |
| 429 | Límite de solicitudes de recuperación excedido |
| 503 | Fallo real del envío de correo |

---

## 7. Chat en tiempo real (WebSocket)

### 7.1 Conexión

```
ws://localhost:8000/ws/chat/{conversacion_id}/?token=<access>      (local)
wss://<backend>/ws/chat/{conversacion_id}/?token=<access>         (producción)
```

El token viaja en la query string porque los navegadores no permiten encabezados personalizados
en el handshake WebSocket.

### 7.2 Pila ASGI (`config/asgi.py`)

```
ProtocolTypeRouter
 ├─ "http"      → get_asgi_application()
 └─ "websocket" → AllowedHostsOriginValidator
                    → JWTAuthMiddleware (valida ?token= con database_sync_to_async)
                       → URLRouter → ChatConsumer
```

### 7.3 Ciclo de vida del `ChatConsumer`

| Evento | Comprobación | Resultado |
|---|---|---|
| `connect` | ¿Es el denunciante o el profesional **actualmente** asignado? | Acepta y se une al grupo `chat_<id>`; si no, cierra con código **4403**. |
| `receive_json` | Re-verifica acceso; verifica si la denuncia está finalizada | Persiste el mensaje, genera notificación y lo difunde. Si está finalizada responde `{tipo:"error", code:"denuncia_completada"}` sin persistir. |
| `chat_message` (entrega) | Re-verifica acceso **en cada entrega** | Una reasignación revoca de inmediato al profesional anterior. Enmascara el nombre del denunciante anónimo ("Denunciante anónimo") para todos salvo él mismo. |

### 7.4 Mensajes

Cliente → servidor:

```json
{ "contenido": "Hola, necesito ayuda" }
```

Servidor → cliente:

```json
{
  "tipo": "mensaje",
  "mensaje": {
    "id": 41,
    "remitente": { "id": 3, "nombre_completo": "Denunciante anónimo", "role": "USUARIO" },
    "contenido": "Hola, necesito ayuda",
    "leido": false,
    "creado_en": "2026-12-10T15:20:11-05:00"
  }
}
```

### 7.5 Channel layer

| Entorno | Backend |
|---|---|
| Desarrollo (`DEBUG=True`, sin `REDIS_URL`) | `InMemoryChannelLayer` |
| Producción | `RedisChannelLayer` — **obligatorio**: si `DEBUG=False` y no hay `REDIS_URL`, Django lanza `ImproperlyConfigured` al iniciar. |

### 7.6 Cliente (`ChatSocketService`)

- Estados de conexión expuestos como signal (`conectado`, `desconectado`, …).
- Reconexión con **backoff exponencial** (1 s, 2 s, 4 s, 8 s… máximo 15 s) y hasta 5 intentos.
- Reintento inmediato al recuperar la red; nunca se abren sockets duplicados.
- Un cierre `4403` no se reintenta (el usuario no es participante).
- Si el WebSocket no está disponible, el envío cae al endpoint REST (persistencia garantizada).

---

## 8. Frontend

### 8.1 Estructura de carpetas

```
frontEnd/
├── angular.json, package.json, netlify.toml, .prettierrc, .editorconfig
├── scripts/set-env.mjs            Genera environment.ts de producción
├── public/                        logoSC.png, favicon, fotos .webp, ilustraciones .svg
└── src/
    ├── main.ts, index.html, styles.scss
    ├── styles/                    _variables.scss, _mixins.scss, _base.scss
    ├── environments/              environment.ts, environment.development.ts
    └── app/
        ├── app.ts/.html/.scss     Shell: nav-bar + side-nav + router-outlet + footer
        ├── app.config.ts          Proveedores globales
        ├── app.routes.ts          Rutas con carga diferida
        ├── core/                  guards, interceptors, services, models, nav,
        │                          directives, validators, animations
        ├── shared/                components (nav-bar, side-nav, footer, modal, paginador,
        │                          image-uploader, empty-state, toast-host), pipes (labels)
        └── features/              public, auth, usuario, profesional, admin,
                                   contenido, chat, notificaciones
```

Cada componente tiene sus archivos `.ts`, `.html` y `.scss` separados (sin plantillas ni estilos
inline).

### 8.2 Convenciones técnicas

- **Componentes standalone** (sin NgModules) y nuevo control de flujo `@if` / `@for` / `@switch`.
- **Signals** para el estado y `ChangeDetectionStrategy.OnPush` en todos los componentes.
- **Formularios reactivos** con validadores propios.
- **Carga diferida** (`loadComponent`) en todas las rutas.
- **Locale `es-CO`** registrado globalmente (fechas `dd/MM/yyyy`).
- `withInMemoryScrolling`: cada navegación vuelve al inicio de la página.

### 8.3 Configuración de la aplicación (`app.config.ts`)

| Proveedor | Función |
|---|---|
| `provideAppInitializer(AuthService.inicializar)` | Hidrata la sesión desde `localStorage` antes del enrutamiento, para que los guards vean el rol real al recargar. |
| `provideRouter(routes, withComponentInputBinding(), withInMemoryScrolling(...))` | Rutas; parámetros de ruta como `@Input`. |
| `provideHttpClient(withInterceptors([auth, refresh, error]))` | Interceptores en ese orden. |
| `LOCALE_ID = 'es-CO'` | Formato regional. |

### 8.4 Mapa de rutas

| Ruta | Componente | Guards |
|---|---|---|
| `/` | LandingComponent | — |
| `/login`, `/register` | Login / Register | `publicOnlyGuard` |
| `/recuperar`, `/restablecer` | Recuperación de contraseña | — |
| `/noticias`, `/noticias/:id`, `/podcasts` | Contenido público | — |
| `/foro`, `/foro/:id` | Foro | `authGuard` |
| `/chat`, `/chat/:id` | Lista y sala de chat | `authGuard` + `roleGuard(['USUARIO','PROFESIONAL'])` |
| `/notificaciones` | Notificaciones | `authGuard` |
| `/usuario` (+ `perfil`, `denuncias`, `denuncias/nueva`, `denuncias/:id`) | Panel del usuario | `authGuard` + `roleGuard(['USUARIO'])` |
| `/profesional` (+ `denuncias`, `denuncias/:id`, `perfil`) | Panel profesional | `authGuard` + `roleGuard(['PROFESIONAL'])` |
| `/admin` (+ `denuncias`, `usuarios`, `noticias`, `podcasts`, `foro`, `perfil`) | Panel administrativo | `authGuard` + `roleGuard(['ADMINISTRADOR'])` |
| `**` | Redirige a `/` | — |

### 8.5 Guards

| Guard | Comportamiento |
|---|---|
| `authGuard` | Sin sesión → `/login?redirectTo=<url>`. |
| `publicOnlyGuard` | Con sesión → ruta de inicio del rol (`AuthService.rutaInicio()`). |
| `roleGuard(roles)` | Rol no permitido → aviso de error y redirección a la ruta de inicio del rol. |

### 8.6 Interceptores HTTP (en orden de ejecución)

| Interceptor | Función |
|---|---|
| `authInterceptor` | Adjunta `Authorization: Bearer <access>` si hay token. |
| `refreshInterceptor` | Ante un 401, renueva el token **una sola vez** (single-flight) y reintenta la solicitud original. Excluye `/auth/login/`, `/auth/register/`, `/auth/refresh/` y `/auth/password-reset/`. |
| `errorInterceptor` | Traduce errores DRF a mensajes legibles; ante un 401 no recuperable limpia la sesión y redirige a `/login` con el aviso "Tu sesión expiró". |

### 8.7 Servicios (`core/services`)

| Servicio | Responsabilidad |
|---|---|
| `AuthService` | Estado de sesión (signals `usuarioActual`, `role`, `autenticado`), login, registro, logout, refresh, ruta de inicio por rol. |
| `TokenService` | Guarda el par JWT en `localStorage` (`pi_access`, `pi_refresh`). |
| `PerfilService` | `GET/PATCH /perfiles/mi-perfil/`. |
| `DenunciaService` | Denuncias del usuario, del profesional y administración (asignación). |
| `ChatService` | REST del chat (conversaciones, mensajes, marcar leídos). |
| `ChatSocketService` | Cliente WebSocket con reconexión y estado de conexión. |
| `NoticiaService`, `PodcastService`, `ForoService` | Contenidos (incluye `FormData` para portadas). |
| `NotificacionService` | Notificaciones y contador de no leídas. |
| `AdminUsuarioService` | Gestión de usuarios por el administrador. |
| `AlertaService` | Envoltorio de SweetAlert2 (confirmaciones y diálogos). |
| `NotificationService` | Toasts breves (mostrados por `ToastHostComponent`). |

### 8.8 Validadores y directivas del cliente

| Elemento | Regla |
|---|---|
| `validators/telefono.ts` | Solo dígitos, 7–10 (igual que el backend). |
| `validators/fecha-nacimiento.ts` | No futura y edad ≥ 10 años. |
| `validators/fecha-sucesos.ts` | No posterior a hoy; el input usa `[max]=hoy`. |
| `SoloDigitosDirective` | Impide escribir caracteres no numéricos en el teléfono. |
| `appInView`, `appParallax` | Animaciones con Motion; respetan `prefers-reduced-motion` y se limpian en `ngOnDestroy`. |

Las búsquedas de las tablas administrativas usan `debounceTime(400)` +
`distinctUntilChanged()` + `switchMap()` y solo consultan con ≥ 2 caracteres (o campo vacío).

### 8.9 Componentes compartidos

| Componente | Uso |
|---|---|
| `nav-bar` | Barra superior sticky, menú de recursos, menú de usuario, menú móvil, contador de notificaciones. |
| `side-nav` | Navegación lateral según el rol (configurada en `core/nav/navegacion.ts`). |
| `footer` | Pie de página con logo institucional. |
| `modal` | Diálogos reutilizables. |
| `paginador` | Paginación sobre `{count, next, previous, results}`. |
| `image-uploader` | Arrastrar y soltar, vista previa, reemplazo y borrado; valida formato y tamaño. |
| `empty-state` | Estado vacío de listados. |
| `toast-host` | Contenedor de toasts. |
| `labels.pipe` | Etiquetas en español de enumeraciones (rol, estado, modalidad, …). |

### 8.10 Sistema de diseño

Definido en `src/styles/_variables.scss`.

| Token | Valor | Uso |
|---|---|---|
| `$rojo` | `#ff5657` | Color principal, botones y acciones |
| `$blanco` | `#ffffff` | Superficies |
| `$gris` | `#d9d9d8` | Bordes y separadores |
| `$rojo-suave` | `#ff8f8f` | Fondos suaves |
| `$rosa-claro` | `#ffcaca` | Fondos decorativos |
| `$carbon` | `#2b2929` | Texto principal |
| Tipografía | Inter (local, `@fontsource/inter`) | — |
| Breakpoints | 640 px (móvil), 900 px (tableta), 1200 px (escritorio) | Diseño responsive |

Activos estáticos: `public/logoSC.png` (logo institucional, usado con `object-fit: contain`),
fotografías locales en WebP (`public/photos/`, origen Unsplash) e ilustraciones SVG.

### 8.11 Variables de entorno del frontend

| Archivo | `apiUrl` | `wsUrl` |
|---|---|---|
| `environment.development.ts` | `http://localhost:8000/api` | `ws://localhost:8000` |
| `environment.ts` (producción) | Generado por `scripts/set-env.mjs` desde `API_URL` | Generado desde `WS_URL` |

`set-env.mjs` **detiene el build** si faltan las variables, si no usan `https://` / `wss://` o si
apuntan a `localhost`.

---

## 9. Seguridad

### 9.1 Matriz de roles y permisos

| Funcionalidad | USUARIO | PROFESIONAL | ADMINISTRADOR |
|---|:---:|:---:|:---:|
| Registrarse / iniciar sesión / perfil propio | ✅ | ✅ | ✅ |
| Crear denuncias | ✅ | ❌ | ❌ |
| Ver denuncias | Solo propias | Solo asignadas | Todas (identidad anónima oculta) |
| Cambiar estado de una denuncia | ❌ | Solo asignadas | ❌ |
| Asignar / reasignar profesional | ❌ | ❌ | ✅ |
| Chat privado | Sus denuncias | Casos asignados actualmente | ❌ (403) |
| Leer noticias y pódcast | ✅ | ✅ | ✅ (también anónimo) |
| CRUD de noticias y pódcast | ❌ | ❌ | ✅ |
| Foro: leer / publicar / responder | ✅ | ✅ | ✅ |
| Foro: editar / eliminar | Lo propio | Lo propio | Todo |
| Gestionar usuarios y roles | ❌ | ❌ | ✅ (no a sí mismo) |

### 9.2 Protección del anonimato

- La identidad vive **solo** en `Denuncia.denunciante`; la serialización decide qué se expone.
- `DenunciaProfesionalSerializer` (usado por profesional y administrador) devuelve
  `solicitante: null` en denuncias anónimas; nunca serializa nombre, correo, teléfono ni documento.
- En el historial, el autor de un seguimiento del denunciante anónimo aparece como
  "Denunciante anónimo".
- En el WebSocket, el nombre se enmascara **por cada entrega**, de modo que un cambio de
  modalidad se respeta incluso con el socket ya abierto.
- Pruebas automáticas recorren el JSON serializado y verifican que no aparezca ningún dato
  identificativo.

### 9.3 Aislamiento de datos

- El usuario solo consulta sus denuncias (`denunciante = request.user`); un id ajeno devuelve 404.
- El profesional solo consulta las denuncias con `profesional_asignado = request.user`.
- El perfil siempre resuelve `request.user`; no existe edición de perfiles ajenos.
- `role` e `is_active` solo se modifican desde el endpoint administrativo.
- `documento` y `email` son inmutables por API (perfil y administración).

### 9.4 Recuperación de contraseña

1. `POST /password-reset/` responde siempre con el mismo mensaje (evita enumerar cuentas).
2. El token se genera con `secrets.token_urlsafe` y **solo se almacena su hash SHA-256**.
3. Expira según `PASSWORD_RESET_TIMEOUT_MINUTES` (30 por defecto) y es de un solo uso.
4. La validez la decide el backend (`/validate/`), nunca el frontend.
5. Al confirmar se aplican los validadores de contraseña de Django, se quema el token y se envían
   a la lista negra **todos** los refresh tokens del usuario.
6. Limitado por IP con `PasswordResetThrottle` (`PASSWORD_RESET_RATE`, 5/hora por defecto).

### 9.5 Contraseñas

Validadores de Django activos: similitud con atributos del usuario, longitud mínima, contraseñas
comunes y contraseñas solo numéricas. Se almacenan con el hash por defecto de Django (PBKDF2).

### 9.6 Seguridad de transporte y configuración

| Medida | Configuración |
|---|---|
| CORS restringido | `CORS_ALLOWED_ORIGINS` |
| CSRF | `CSRF_TRUSTED_ORIGINS`, cookies seguras fuera de DEBUG |
| HTTPS detrás de proxy | `SECURE_PROXY_SSL_HEADER`, `SECURE_SSL_REDIRECT` |
| WebSocket | `AllowedHostsOriginValidator` + JWT + verificación de participación |
| Archivos subidos | Validación de extensión, MIME, tamaño y contenido real |
| Enlaces externos | Solo HTTPS; se abren con `rel="noopener noreferrer"` |
| Secretos | `.env`, `db.sqlite3`, `media/` y `.venv/` en `.gitignore`; nunca versionados |
| Clickjacking | `XFrameOptionsMiddleware` |

### 9.7 Consideraciones

- El JWT se almacena en `localStorage`; esto lo expone a ataques XSS. Angular escapa las
  plantillas por defecto, lo que mitiga el riesgo, pero es un punto a evaluar si se endurece la
  plataforma (p. ej. cookies `HttpOnly`).
- `DJANGO_SECRET_KEY` tiene un valor por defecto inseguro solo para desarrollo; **debe**
  definirse en producción.

---

## 10. Reglas de negocio

### 10.1 Ciclo de vida de una denuncia

```
           creación (USUARIO)
                  │
                  ▼
           ┌────────────┐   ¿hay profesionales activos?
           │ PENDIENTE  │──── No ──▶ queda PENDIENTE + seguimiento "Pendiente de asignación"
           └─────┬──────┘
                 │ Sí: asignación automática (menor carga, desempate por id)
                 ▼
           ┌────────────┐
           │ EN_PROCESO │◀── asignación manual del administrador (si estaba PENDIENTE)
           └─────┬──────┘
                 │ cambiar_estado (profesional asignado)
                 ▼
           ┌────────────┐
           │ FINALIZADA │  → solo lectura: toda escritura responde 409
           └────────────┘
```

### 10.2 Reglas

| # | Regla |
|---|---|
| R1 | Toda denuncia se crea para `request.user`; el cliente no puede elegir denunciante ni profesional. |
| R2 | La asignación automática es transaccional y usa bloqueo de filas para evitar condiciones de carrera. |
| R3 | Cada creación, asignación, reasignación y cambio de estado genera un `SeguimientoDenuncia`. Las acciones automáticas tienen autor `null` (Sistema). |
| R4 | El profesional solo ve y gestiona sus casos asignados; no existe autoasignación. |
| R5 | Una denuncia `FINALIZADA` permite consultar detalle, historial y mensajes, pero rechaza cambios de estado, asignación y nuevos mensajes (REST 409 / WS error `denuncia_completada`). |
| R6 | El chat es exclusivo del denunciante y del profesional asignado **actual**; una reasignación revoca el acceso del anterior de inmediato. |
| R7 | El administrador nunca lee chats ni recibe notificaciones de mensajes. |
| R8 | La fecha de los sucesos no puede ser futura; la fecha de nacimiento exige edad ≥ 10 años. |
| R9 | El documento es obligatorio, único e inmutable. |
| R10 | Notificaciones automáticas: denuncia registrada (usuario), caso asignado (profesional), cambio de estado (usuario), nuevo mensaje (otros participantes). |
| R11 | Los pódcast solo se publican por enlace HTTPS externo; no se almacenan audios. |

---

## 11. Configuración (variables de entorno)

### 11.1 Backend (`backend/.env`)

| Variable | Por defecto | Descripción |
|---|---|---|
| `DJANGO_SECRET_KEY` | valor inseguro de desarrollo | Clave secreta (obligatoria en producción) |
| `DJANGO_DEBUG` | `True` | Modo depuración |
| `DJANGO_ALLOWED_HOSTS` | `localhost,127.0.0.1` | Hosts permitidos |
| `CORS_ALLOWED_ORIGINS` | `http://localhost:4200,http://127.0.0.1:4200` | Orígenes del frontend |
| `CSRF_TRUSTED_ORIGINS` | vacío | Orígenes de confianza CSRF |
| `DATABASE_URL` | vacío | Cadena PostgreSQL; prioritaria cuando `DEBUG=False` o `USE_DATABASE_URL=True` |
| `USE_DATABASE_URL` | `False` | Forzar `DATABASE_URL` en local |
| `DB_ENGINE` | `sqlite` | `sqlite` o `postgres` |
| `POSTGRES_DB/USER/PASSWORD/HOST/PORT` | `proteccion_inmediata` / `postgres` / — / `localhost` / `5432` | Conexión cuando `DB_ENGINE=postgres` |
| `POSTGRES_SSL_REQUIRE` | `False` | Exigir SSL a PostgreSQL |
| `JWT_ACCESS_MINUTES` | `60` | Vida del access token |
| `JWT_REFRESH_DAYS` | `7` | Vida del refresh token |
| `REDIS_URL` | vacío | Channel layer Redis (obligatorio en producción) |
| `EMAIL_BACKEND` | consola (DEBUG) / SMTP | Backend de correo |
| `EMAIL_HOST/PORT/HOST_USER/HOST_PASSWORD` | — | SMTP |
| `EMAIL_USE_TLS` / `EMAIL_USE_SSL` | `True` / `False` | Excluyentes |
| `EMAIL_PROVIDER` / `EMAIL_API_KEY` | vacío | Proveedor HTTP vía Anymail |
| `MAILGUN_SENDER_DOMAIN` | vacío | Solo para Mailgun |
| `DEFAULT_FROM_EMAIL` | `Protección Inmediata SC <no-responder@…>` | Remitente |
| `FRONTEND_URL` | `http://localhost:4200` | Base del enlace de recuperación |
| `PASSWORD_RESET_TIMEOUT_MINUTES` | `30` | Vigencia del token |
| `PASSWORD_RESET_RATE` | `5/hour` | Límite por IP |
| `MAX_IMAGE_UPLOAD_MB` | `5` | Tamaño máximo de imagen |
| `MEDIA_ROOT` / `STATIC_ROOT` | `backend/media` / `backend/staticfiles` | Rutas de archivos |
| `MEDIA_STORAGE` | vacío | `db` para guardar multimedia en la base de datos |
| `SECURE_SSL_REDIRECT` | `False` | Redirigir a HTTPS |
| `SESSION_COOKIE_SECURE` / `CSRF_COOKIE_SECURE` | `not DEBUG` | Cookies seguras |

> El archivo `.env` está en `.gitignore` y **nunca** debe subirse al repositorio.

### 11.2 Frontend (variables del sitio en Netlify)

| Variable | Ejemplo | Descripción |
|---|---|---|
| `API_URL` | `https://<backend>/api` | URL de la API (HTTPS obligatorio) |
| `WS_URL` | `wss://<backend>` | URL del WebSocket (WSS obligatorio) |

---

## 12. Instalación y ejecución local

### 12.1 Backend

```bash
cd backend
python -m venv .venv
# Windows:      .venv\Scripts\activate
# Linux/macOS:  source .venv/bin/activate
pip install -r requirements.txt
# Crear backend/.env con las variables de la sección 11.1
python manage.py migrate
python manage.py seed_demo        # datos de demostración (opcional)
python manage.py runserver        # http://localhost:8000 (ASGI vía Daphne, incluye WebSocket)
```

Crear un administrador manualmente (opcional):

```bash
python manage.py createsuperuser  # pedirá email, nombre_completo, documento y contraseña
```

### 12.2 Frontend

```bash
cd frontEnd
npm install
npm start                         # http://localhost:4200
```

### 12.3 Uso con PostgreSQL en local

1. Crear la base de datos `proteccion_inmediata`.
2. En `.env`: `DB_ENGINE=postgres` y las variables `POSTGRES_*`.
3. Ejecutar `python manage.py migrate`.

### 12.4 Verificación rápida

| Comprobación | Resultado esperado |
|---|---|
| `GET http://localhost:8000/api/noticias/` | 200 con JSON paginado |
| `http://localhost:8000/admin/` | Pantalla de login del admin de Django |
| `http://localhost:4200` | Landing de la aplicación |
| Iniciar sesión con una cuenta de demostración | Redirección al panel del rol |

---

## 13. Despliegue en producción

### 13.1 Topología

| Componente | Plataforma | Detalle |
|---|---|---|
| Backend (API + WebSocket) | Railway | Nixpacks, Daphne en `$PORT` |
| Base de datos | Railway PostgreSQL | `DATABASE_URL` |
| Channel layer | Railway Redis | `REDIS_URL` |
| Multimedia | PostgreSQL (`MEDIA_STORAGE=db`) o volumen en `MEDIA_ROOT` | Nunca el sistema de archivos efímero |
| Correo | Proveedor HTTP (p. ej. Resend) vía Anymail | Railway bloquea SMTP |
| Frontend | Netlify | Sitio estático con fallback SPA |

### 13.2 Backend en Railway (`backend/railway.json`)

| Fase | Comando |
|---|---|
| Build | `pip install -r requirements.txt && python manage.py collectstatic --noinput` |
| Start | `python manage.py migrate --noinput && daphne -b 0.0.0.0 -p $PORT config.asgi:application` |
| Healthcheck | `GET /api/noticias/` (timeout 120 s) |
| Reinicio | `ON_FAILURE`, máximo 5 reintentos |

Variables mínimas de producción: `DJANGO_SECRET_KEY`, `DJANGO_DEBUG=False`,
`DJANGO_ALLOWED_HOSTS`, `DATABASE_URL`, `REDIS_URL`, `CORS_ALLOWED_ORIGINS`,
`CSRF_TRUSTED_ORIGINS`, `FRONTEND_URL`, `EMAIL_PROVIDER`, `EMAIL_API_KEY`, `DEFAULT_FROM_EMAIL`,
`SECURE_SSL_REDIRECT=True` y `MEDIA_STORAGE=db` (o un volumen en `MEDIA_ROOT`).

Los archivos estáticos (admin de Django, DRF) se sirven con **WhiteNoise**
(`CompressedStaticFilesStorage`).

### 13.3 Frontend en Netlify (`frontEnd/netlify.toml`)

| Parámetro | Valor |
|---|---|
| Comando de build | `node scripts/set-env.mjs && npm run build` |
| Carpeta publicada | `dist/proteccion-inmediata-sc/browser` |
| Node | 22 |
| Redirección SPA | `/*` → `/index.html` (200) |

### 13.4 Lista de verificación posterior al despliegue

- [ ] `GET https://<backend>/api/noticias/` responde 200.
- [ ] El frontend carga y las llamadas a la API no fallan por CORS.
- [ ] Inicio de sesión de cada rol.
- [ ] Chat: dos sesiones (usuario y profesional asignado) reciben mensajes en tiempo real por `wss://`.
- [ ] Subida de una portada de noticia y visualización tras un redeploy.
- [ ] Recuperación de contraseña: el correo llega y el enlace funciona una sola vez.

---

## 14. Pruebas automatizadas

### 14.1 Backend

Framework: `APITestCase` de Django/DRF y `WebsocketCommunicator` de Channels. ~236 casos de
prueba distribuidos por app (última ejecución registrada: **235/235 OK**).

```bash
cd backend
python manage.py test apps                 # suite completa
python manage.py test apps.denuncias       # una app
python manage.py makemigrations --check --dry-run
```

| Área | Archivos representativos | Qué verifica |
|---|---|---|
| Autenticación | `usuarios/tests/test_auth.py`, `test_password_reset.py` | Registro, login, roles, recuperación (respuesta genérica, hash, expiración, reutilización, revocación, rate limit) |
| Datos de usuario | `test_documento.py`, `test_telefono.py`, `test_fecha_nacimiento.py`, `test_admin_usuarios.py` | Documento único/inmutable, validaciones, escalada de privilegios |
| Perfiles | `perfiles/tests/test_perfil.py` | Solo perfil propio |
| Denuncias | `test_denuncias.py`, `test_asignacion.py`, `test_finalizada.py`, `test_historial_estado.py`, `test_fecha_hechos.py`, `test_concurrencia_postgres.py`, `test_admin.py` | Anonimato sin fugas, aislamiento, asignación equilibrada y concurrente, bloqueo 409, historial inmediato |
| Chat | `chat/tests/test_rest.py`, `test_websocket.py`, `test_reasignacion.py` | Permisos, entrega en tiempo real, revocación por reasignación, código 4403 |
| Contenidos | `noticias/…`, `podcasts/…` (incl. `test_portadas.py`), `foro/…` | CRUD, validación de imágenes y enlaces HTTPS |
| Transversal | `core/tests/test_flujos_integracion.py`, `test_permisos_fase8.py`, `test_validators.py`, `test_seed_demo.py` | Flujos de extremo a extremo, matriz de permisos, idempotencia del seed |

> `test_concurrencia_postgres.py` requiere PostgreSQL para validar el bloqueo de filas
> (`select_for_update`); con SQLite se omite automáticamente
> (`@skipUnlessDBFeature("has_select_for_update")`).

### 14.2 Frontend

Framework: Vitest + jsdom. ~99 casos (última ejecución registrada: **99/99 OK**).

```bash
cd frontEnd
npm test                        # o: npx ng test --watch=false
npm run build                   # valida además tipos y plantillas
```

Cubren: token y sesión, mapeo rol → ruta, `roleGuard`, `refreshInterceptor`, `ChatSocketService`,
validadores (teléfono, fechas), directiva de solo dígitos, registro y sus errores, filtros
administrativos y navegación por rol.

---

## 15. Mantenimiento y operación

### 15.1 Tareas comunes

| Tarea | Procedimiento |
|---|---|
| Agregar un campo a un modelo | Editar `models.py` → `makemigrations` → `migrate` → actualizar serializer, tipos en `core/models/api.models.ts` y pruebas. |
| Agregar un endpoint | Vista/acción en `views.py` de la app → registrar en `urls.py` → permiso adecuado de `core/permissions.py` → método en el servicio Angular correspondiente. |
| Agregar una pantalla | Componente standalone en `features/<dominio>/` → ruta con `loadComponent` y guards en `app.routes.ts` → entrada en `core/nav/navegacion.ts` si aplica. |
| Cambiar un rol | Panel `/admin/usuarios` o `PATCH /api/auth/usuarios/{id}/`. |
| Desactivar un profesional | `is_active=false`; deja de recibir asignaciones automáticas. Reasignar sus casos activos desde `/admin/denuncias`. |

### 15.2 Respaldo y restauración

**SQLite (local):**

```bash
python manage.py dumpdata --natural-foreign --natural-primary \
  --exclude contenttypes --exclude auth.permission --indent 2 > datos.json
# copiar también db.sqlite3 y la carpeta media/
python manage.py loaddata datos.json    # restaurar
```

El proyecto conserva respaldos fechados en `backups/local-<fecha>/` (BD, `datos.json`, `media/`
y un `MANIFEST.sha256` para verificar integridad).

**PostgreSQL (producción):**

```bash
pg_dump  "$DATABASE_URL" -Fc -f respaldo.dump
pg_restore -d "$DATABASE_URL" --clean respaldo.dump
```

Con `MEDIA_STORAGE=db`, las imágenes quedan incluidas en el respaldo de PostgreSQL.

### 15.3 Convenciones de código y versionado

- Python: código y docstrings en inglés, dominio y mensajes al usuario en español.
- Angular: Prettier (`.prettierrc`) y `.editorconfig`.
- Commits según **Conventional Commits** (`feat(...)`, `fix(...)`, `test(...)`, `docs(...)`).

---

## 16. Solución de problemas

| Síntoma | Causa probable | Solución |
|---|---|---|
| Error CORS en el navegador | Origen del frontend no listado | Agregar el origen a `CORS_ALLOWED_ORIGINS` (y `CSRF_TRUSTED_ORIGINS` en producción). |
| `ImproperlyConfigured: REDIS_URL es obligatorio en producción` | `DEBUG=False` sin Redis | Definir `REDIS_URL` o, solo en local, `DJANGO_DEBUG=True`. |
| El chat no conecta (cierre 4403) | El usuario no es el denunciante ni el profesional asignado actual | Verificar la asignación de la denuncia. |
| El chat no es en tiempo real | Backend ejecutado sin ASGI o Redis caído | Usar `runserver` con Daphne o `daphne config.asgi:application`; revisar `REDIS_URL`. Los mensajes siguen guardándose por REST. |
| 409 al cambiar estado o enviar mensaje | Denuncia `FINALIZADA` | Comportamiento esperado (solo lectura). |
| 401 constante tras un tiempo | Refresh token expirado o revocado | Iniciar sesión de nuevo. |
| El build de Netlify falla en `set-env` | Faltan `API_URL`/`WS_URL` o usan `http`/`localhost` | Definirlas con `https://` y `wss://`. |
| Las imágenes desaparecen tras un redeploy | Multimedia en el sistema de archivos efímero | Usar `MEDIA_STORAGE=db` o un volumen persistente en `MEDIA_ROOT`. |
| No llega el correo de recuperación | Backend de consola o SMTP bloqueado | Configurar `EMAIL_PROVIDER` + `EMAIL_API_KEY`; en local revisar la consola. |
| 429 en recuperación | Límite por IP alcanzado | Esperar o ajustar `PASSWORD_RESET_RATE`. |
| `IntegrityError` en `documento` | Documento duplicado o vacío | El documento es obligatorio y único; usar un valor distinto. |
| Denuncia queda en `PENDIENTE` | No hay profesionales activos | Crear/activar un profesional y asignarla desde `/admin/denuncias`. |

---

## 17. Limitaciones conocidas y trabajo futuro

| Limitación | Detalle / mejora propuesta |
|---|---|
| Reportes y exportación a Excel | Fuera del MVP; la arquitectura por apps y servicios permite agregarlos. |
| Notificaciones en tiempo real | Se consultan por REST; el contador del navbar se carga al iniciar o cambiar la sesión. Mejora: entregarlas por WebSocket. |
| Pódcast | Solo por enlace externo; sin reproductor embebido ni almacenamiento de audio (decisión de diseño). |
| Almacenamiento del JWT | `localStorage`; evaluar cookies `HttpOnly` para mayor resistencia a XSS. |
| `marcar_leidos` en denuncias finalizadas | Permitido intencionalmente (no es una nueva interacción). |
| Channel layer en memoria | Solo válido para una instancia en desarrollo; producción exige Redis. |

---

## 18. Glosario

| Término | Definición |
|---|---|
| **ASGI** | Interfaz asíncrona de servidor de Python que soporta HTTP y WebSocket. |
| **Channel layer** | Mecanismo de Channels para enviar mensajes entre procesos (grupos de chat). |
| **Daphne** | Servidor ASGI usado para ejecutar Django Channels. |
| **Denuncia anónima** | Denuncia cuya identidad nunca se expone a profesionales ni administradores. |
| **DRF** | Django REST Framework. |
| **JWT** | JSON Web Token; par `access` (corta duración) y `refresh` (larga duración). |
| **Seguimiento** | Registro inmutable de un cambio de estado, asignación u observación. |
| **Signal (Angular)** | Primitiva reactiva de estado de Angular. |
| **SPA** | Single Page Application. |
| **Standalone component** | Componente Angular que no requiere NgModule. |
| **Throttling** | Limitación de la frecuencia de solicitudes. |
