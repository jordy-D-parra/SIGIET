# SIGIET — Sistema de Gestión de Inventario de Equipos Tecnológicos

Plataforma web en producción desarrollada para centralizar el control de activos tecnológicos, la gestión de préstamos de equipos y la atención de soporte técnico en la **Dirección de Informática de la Gobernación del Estado Yaracuy**.

Reemplaza el seguimiento manual y disperso por un flujo auditado con control de acceso por roles, ingesta automatizada de incidencias por correo electrónico y generación de documentación institucional.

- **Demo en producción:** [sigiet.alwaysdata.net](https://sigiet.alwaysdata.net)
- **Credenciales de prueba:** Usuario `prueba` · Contraseña `prueba`

> ⚠️ **Sobre la cuenta de demo:** tiene permisos restringidos y opera sobre datos ficticios aislados del entorno real. La base de datos de demostración se reinicia periódicamente para evitar que se llene de información de prueba. Está pensada únicamente para que reclutadores y evaluadores puedan explorar el sistema.

---

## Características Principales

### 1. Inventario y Trazabilidad de Activos
- Registro detallado de equipos tecnológicos (hardware, periféricos, componentes y estado operativo).
- Historial completo de asignaciones, ubicaciones, cambios de estado y mantenimientos realizados.
- Control de disponibilidad en tiempo real para evitar conflictos en préstamos.

### 2. Gestión de Préstamos y Soporte Técnico
- Flujo estructurado para solicitudes de préstamo de equipos y órdenes de servicio técnico.
- **Ingesta automatizada vía IMAP:** Lectura periódica de correos electrónicos institucionales para convertir incidencias entrantes en tickets de soporte de forma automática.
- Seguimiento de estados desde la recepción hasta el cierre y entrega del equipo.

### 3. Seguridad, Roles y Auditoría
- **Alta controlada:** Sin registro público abierto; los administradores crean y gestionan las cuentas y credenciales del personal conforme a las políticas de seguridad institucional.
- **Control de Acceso Basado en Roles (RBAC):** Permisos granulares según el perfil operativo dentro de la dirección.
- **Auditoría de acciones:** Registro histórico de operaciones críticas (creación, edición, cambios de estado y movimientos de inventario).

### 4. Reportería Institucional y Actas Automatizadas
- **13 reportes descargables (PDF y Excel):** Estadísticas operativas, listados de inventario por estado/ubicación, historial de soporte técnico, métricas de préstamos y consolidados administrativos.
- **3 actas transaccionales vía correo electrónico:** Generación y envío automático en PDF de actas de entrega, recepción y conformidad directamente al correo del solicitante al aprobarse préstamos o cerrarse servicios técnicos.

---

## Stack Tecnológico

| Capa | Tecnologías |
| :--- | :--- |
| **Backend** | PHP 8.x · Laravel |
| **Base de Datos** | PostgreSQL (34 migraciones, integridad referencial y trazabilidad) |
| **Frontend** | Blade · Bootstrap · JavaScript |
| **Integraciones** | Cliente IMAP (ingesta de tickets) · Generación de PDF y hojas de cálculo Excel · SMTP transaccional |
| **Despliegue** | Entorno Linux en AlwaysData |

---

## Interfaz y Vistas del Sistema

La interfaz emplea una paleta institucional en tonos azul marino y azul real (`#1e3c72`, `#2a5298` y degradados translúcidos sobre `rgba(25, 42, 86, 0.85)` / `rgba(35, 58, 118, 0.75)`) combinada con superficies blancas (`#ffffff`) para mantener alto contraste y legibilidad en formularios, alertas y vistas operativas.


| Panel Principal | Gestión de Inventario y Soporte |
| :---: | :---: |
| ![Dashboard](docs/screenshots/dashboard.png) | ![Inventario](docs/screenshots/inventario.png) |

---

## Instalación y Despliegue Local

### Requisitos previos
- PHP >= 8.2 con extensiones `pdo_pgsql`, `pgsql`, `imap`, `gd`, `mbstring`, `xml`, `zip`
- Composer
- PostgreSQL >= 14
- Node.js y NPM (para compilación de assets)

### 1. Clonar el repositorio e instalar dependencias

```bash
git clone https://github.com/jordy-D-parra/back-laravel.git
cd back-laravel
composer install
npm install && npm run build
```

### 2. Configurar entorno, base de datos y arrancar servicios

Reemplaza `tu_usuario`, `tu_contraseña` y `sigiet` según tu PostgreSQL local, y revisa en `.env` tus variables de `MAIL_*` e `IMAP_*` antes o después de ejecutar el comando:

```bash
cp .env.example .env
php artisan key:generate
```

Edita el archivo `.env` con tus credenciales de PostgreSQL:

```env
DB_CONNECTION=pgsql
DB_HOST=127.0.0.1
DB_PORT=5432
DB_DATABASE=sigiet
DB_USERNAME=tu_usuario
DB_PASSWORD=tu_contraseña
```

Luego ejecuta migraciones, seeders y levanta el servidor:

```bash
php artisan migrate --seed
php artisan serve
```

En **otra terminal**, para que funcione la ingesta IMAP periódica y el envío automático de actas:

```bash
php artisan schedule:work
```

La aplicación quedará disponible en `http://localhost:8000`.

---

## Contexto y Autoría

Proyecto sociotecnológico desarrollado en el marco del Programa Nacional de Formación (PNF) en Ingeniería en Informática de la UPTYAB (Universidad Politécnica Territorial de Yaracuy "Arístides Bastidas"), implementado en producción para la Gobernación del Estado Yaracuy.

- **Equipo de desarrollo:** 5 integrantes (2 desarrolladores, 2 en modelado y diseño y 1 redactando documentacion).
- **Mi rol principal:** Arquitectura backend en Laravel, diseño y normalización del modelo de datos en PostgreSQL, implementación de RBAC y auditoría, ingesta IMAP, motor de reportes/actas y despliegue en producción.

---

## Estado del Proyecto

- ✅ Desplegado en producción en AlwaysData
- ✅ Módulos de inventario, préstamos, soporte técnico, RBAC y auditoría operativos
- ✅ Ingesta IMAP y generación automática de actas funcionando
---
## Decisiones Clave de Diseño

El sistema fue diseñado priorizando la trazabilidad, la seguridad institucional y la operatividad real en un entorno con recursos limitados. Estas son las decisiones técnicas más relevantes:

   - Modelo de datos normalizado en PostgreSQL (34 tablas) con integridad referencial: Se eligió PostgreSQL sobre MySQL por su soporte robusto para transacciones complejas, restricciones CHECK y tipos de datos estrictos. Esto garantiza que un movimiento de inventario o un cambio de estado en un préstamo no deje registros huérfanos ni inconsistentes, algo crítico para una institución pública auditable.

   - Control de Acceso Basado en Roles (RBAC) y auditoría desde el núcleo: En lugar de manejar permisos en la capa de presentación, el control de acceso está integrado en las políticas del backend (Policy/Gates) y respaldado por un registro inmutable (audit-log) de operaciones críticas. Esto responde a la necesidad institucional de saber quién hizo qué y cuándo.

   - Ingesta de tickets vía IMAP en lugar de formularios web pesados: Los reportes de incidencias suelen llegar por correo institucional. En lugar de obligar a los usuarios a llenar un formulario, el sistema lee el buzón vía IMAP y convierte los correos en tickets automáticamente. Esto reduce la fricción operativa y acelera los tiempos de respuesta.

   - Generación asíncrona de actas y reportes: La creación de PDFs y hojas de Excel se delega a tareas programadas y colas de trabajo, evitando bloquear la interfaz de usuario durante la generación de documentos extensos o el envío de correos SMTP.

   - Despliegue optimizado para hosting compartido: Aunque el sistema está diseñado para escalar, se desplegó en AlwaysData (entorno Linux gestionado) priorizando la sostenibilidad operativa y el bajo costo, usando el planificador nativo (schedule:work) para las tareas periódicas sin necesidad de infraestructura dedicada.

---

## Contacto

- **Autor:** Jordanys Parra
- **GitHub:** [github.com/jordy-D-parra](https://github.com/jordy-D-parra)
- **LinkedIn:** [![LinkedIn](https://img.shields.io/badge/Conectar_en_LinkedIn-0A66C2?style=flat-square)](https://www.linkedin.com/in/jordanys-parra-tigrera/)
- **Demo:** [sigiet.alwaysdata.net](https://sigiet.alwaysdata.net)

Desarrollado por Jordanys Parra · [GitHub](https://github.com/jordy-D-parra)
