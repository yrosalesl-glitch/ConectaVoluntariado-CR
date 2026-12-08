# ConectaVoluntariado CR

## Descripción del proyecto

ConectaVoluntariado CR es una aplicación web full-stack que centraliza la gestión de oportunidades de voluntariado en Costa Rica, facilitando la publicación de actividades, la consulta del catálogo, el registro de inscripciones y el seguimiento de las personas voluntarias mediante un frontend en HTML5, CSS3 y JavaScript, un backend en Node.js con Express y persistencia en MongoDB Atlas con Mongoose.

## Información académica

- **Universidad:** CENFOTEC
- **Escuela:** Ingeniería del Software
- **Curso:** Proyecto Integrador 1
- **Código:** SOFT-11
- **Sección:** SCV1
- **Periodo:** 2026-C3
- **Entrega:** Entrega final — Frontend + Backend + MongoDB Atlas (`entrega-final`)

## Integrantes del equipo

- Maria Celeste Rodríguez Solano
- Yarelis Judith Rosales Leiva
- Drivan Cubero Gómez

## Documentación

- **ERS en Word:** [Ver documento editable](docs/requirements/ERS-ConectaVoluntariado-Equipo5-v1.0.docx.docx)
- **ERS en PDF:** [Ver documento PDF](docs/requirements/ERS-ConectaVoluntariado-Equipo5-v1.0%20(1).pdf)
- **Matriz de trazabilidad:** [Ver matriz](docs/requirements/traceability-matrix.md)
- **Avance 2 en PDF:** [Ver documento](Avance-2-Equipo5.pdf)

## Requisitos previos

- **Node.js** y **npm** instalados en el equipo.
- Un clúster de **MongoDB Atlas** (o instancia MongoDB compatible con soporte de transacciones / replica set).
- Conexión a internet para conectarse a MongoDB Atlas y cargar recursos externos.

## Instalación y configuración

1. Instala las dependencias desde la raíz del proyecto:
   npm install

2. Crea el archivo `.env` a partir de `.env.example`:
   cp .env.example .env
   (En Windows PowerShell: Copy-Item .env.example .env)

3. Configura las variables dentro de `.env` (nunca subas `.env` con credenciales reales al repositorio):
   PORT=3000
   MONGODB_URI=<TU_URI_DE_MONGODB_ATLAS>

## Ejecución del proyecto (Backend y Frontend)

1. (Opcional / carga inicial) Migra las actividades desde `data/actividades.json` a MongoDB:
   npm run migrate:activities

2. Inicia el servidor Node.js / Express (que sirve el backend y el frontend):
   npm start
   Para desarrollo con reinicio al detectar cambios:
   npm run dev

3. Abre `http://localhost:3000` en el navegador.

## Endpoints principales (GET / POST)

- `GET /api/health` — Comprueba que el servidor está activo (HTTP 200).
- `GET /api/activities` (y alias `GET /api/actividades`) — Obtiene el catálogo de actividades desde MongoDB (HTTP 200).
- `GET /api/activities/:id` (y alias `GET /api/actividades/:id`) — Consulta una actividad por su `ObjectId` (HTTP 200, 400 o 404).
- `POST /api/activities` — Registra una actividad validada en MongoDB (HTTP 201).
- `GET /api/registrations` (y alias `GET /api/inscripciones`) — Devuelve el listado público de inscripciones (`nombre`, `actividad`, `estado`) sin exponer datos sensibles (HTTP 200).
- `POST /api/registrations` — Crea una inscripción con estado `Pendiente` (HTTP 201; valida campos y responde HTTP 400, 404, 409, 413 o 500 según el caso).

## Pruebas GET / POST y datos de demostración

### Datos de demostración

- **Actividad de demostración (`POST /api/activities`):**
  - **Título:** Limpieza de Senderos Comunales
  - **Categoría:** Ambiente
  - **Provincia:** San José
  - **Fecha / Hora:** 2026-12-15 / 08:00 AM - 12:00 PM
  - **Organización:** Red de Acción Comunitaria CR
  - **Cupos disponibles:** 10
- **Inscripción de demostración (`POST /api/registrations`):**
  - **Nombre:** Camila Morales Rojas
  - **Correo:** camila.morales@example.com
  - **Teléfono:** 88445566 (8 dígitos)
  - **Actividad:** `1` (o el identificador/`ObjectId` correspondiente de la actividad)
  - **Motivación:** Me gustaría participar activamente en la jornada comunitaria y aportar mi tiempo libre. (mínimo 20 caracteres)

### Pasos para probar GET y POST

1. **Probar `GET /api/health` y `GET /api/activities`:**
   Con el servidor en ejecución en `http://localhost:3000`, consulta ambas rutas en el navegador o en terminal:
   curl http://localhost:3000/api/health
   curl http://localhost:3000/api/activities

2. **Probar `POST /api/registrations`:**
   curl -X POST http://localhost:3000/api/registrations -H "Content-Type: application/json" -d '{"nombre":"Camila Morales Rojas","correo":"camila.morales@example.com","telefono":"88445566","actividad":1,"motivacion":"Me gustaría participar activamente en la jornada comunitaria y aportar mi tiempo libre."}'

3. **Probar `GET /api/registrations` y verificar persistencia:**
   Abre `http://localhost:3000/api/registrations` (o revisa la interfaz web y MongoDB Atlas) para comprobar que la inscripción quedó registrada con estado `Pendiente`. También puedes probar datos inválidos (teléfono incompleto, correo inválido, motivación corta, cupos agotados o correo duplicado en la misma actividad) para validar los códigos de error.

## Historial de avances y control de versiones

### Avance 1 — Especificación de Requisitos de Software (ERS)

Definición de alcance, actores, reglas de negocio, requisitos funcionales y no funcionales, modelo de entidades, priorización MoSCoW y matriz de trazabilidad.

- **Etiqueta Git:** `avance-1`

### Avance 2 — Implementación del frontend

Se desarrolló la estructura inicial de la aplicación web ConectaVoluntariado CR, incorporando las principales interfaces y funcionalidades del lado del cliente.

#### Funcionalidades implementadas

- Página principal de la plataforma.
- Visualización dinámica de actividades mediante un archivo JSON.
- Filtrado de actividades por categoría.
- Mensaje informativo cuando no se encuentran actividades.
- Formulario de inscripción a oportunidades de voluntariado.
- Validación de campos obligatorios.
- Validación de correo electrónico y teléfono mediante expresiones regulares (Regex).
- Alertas de validación y confirmación mediante SweetAlert2.
- Generación de un objeto de inscripción visible en la consola del navegador.
- Diseño adaptable a computadoras, tabletas y dispositivos móviles.

#### Tecnologías utilizadas

- HTML5
- CSS3
- JavaScript
- JSON
- SweetAlert2
- **Etiqueta Git:** `avance-2`

### Entrega Final — Aplicación Full-Stack y Persistencia

Integración completa de frontend y backend con Node.js/Express, modelos y rutas con Mongoose, conexión a MongoDB Atlas y documentación final del proyecto.

- **Etiqueta Git:** `entrega-final`
