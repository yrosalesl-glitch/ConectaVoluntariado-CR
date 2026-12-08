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
- **Entrega:** Avance 3 — Entrega final: Frontend + Backend + MongoDB Atlas (`entrega-final`)

## Integrantes del equipo

- María Celeste Rodríguez Solano
- Yarelis Judith Rosales Leiva
- Drivan Cubero Gómez

## Documentación

- **ERS en Word:** [Ver documento editable](docs/requirements/ERS-ConectaVoluntariado-Equipo5-v1.0.docx.docx)
- **ERS en PDF:** [Ver documento PDF](docs/requirements/ERS-ConectaVoluntariado-Equipo5-v1.0%20(1).pdf)
- **Matriz de trazabilidad:** [Ver matriz](docs/requirements/traceability-matrix.md)
- **Avance 2 en PDF:** [Ver documento](Avance-2-Equipo5.pdf)

> Los enlaces anteriores requieren que los archivos correspondientes estén incluidos en el repositorio con esos nombres y rutas.

## Tecnologías utilizadas

- **Frontend:** HTML5, CSS3 y JavaScript.
- **Backend:** Node.js y Express.
- **Base de datos:** MongoDB Atlas.
- **ODM:** Mongoose.
- **Alertas del frontend:** SweetAlert2.
- **Migración inicial:** script Node.js para cargar actividades desde JSON.

## Requisitos previos

- Node.js y npm instalados en el equipo.
- Un clúster de MongoDB Atlas o una instancia de MongoDB compatible.
- Conexión a internet para conectarse a MongoDB Atlas y cargar recursos externos.

## Archivos del repositorio

En la raíz del repositorio se encuentran los documentos de entrega y el archivo comprimido con el código fuente completo:

- `ConectaVoluntariado-CR-Codigo.zip`: contiene el frontend, el backend, los scripts, los archivos de configuración de ejemplo y los archivos de dependencias.
- `Entregable - Ultimo Avance.pdf`: evidencia/documentación de la entrega final.
- `Avance-2-Equipo5.pdf`: documentación correspondiente al avance 2.
- `docs/requirements/`: especificación de requisitos y matriz de trazabilidad.
- `README.md`: instrucciones de instalación, configuración y pruebas.

### Estructura del código fuente dentro del ZIP

Al extraer `ConectaVoluntariado-CR-Codigo.zip`, se obtiene la estructura del proyecto:

```text
ConectaVoluntariado-CR/
├── backend/
│   ├── config/
│   ├── controllers/
│   ├── middleware/
│   ├── models/
│   ├── routes/
│   └── server.js
├── frontend/
│   ├── css/
│   ├── js/
│   ├── index.html
│   ├── actividades.html
│   └── inscripcion.html
├── data/
│   └── actividades.json
├── scripts/
│   ├── migrateActivities.js
│   └── run-migrate-activities.ps1
├── .env.example
├── .gitignore
├── package.json
└── package-lock.json
```

**Importante:** las carpetas `backend/`, `frontend/`, `data/` y `scripts/` están dentro del ZIP de código fuente. Para instalar y ejecutar la aplicación, primero extrae ese ZIP y abre una terminal en la carpeta extraída que contiene `package.json`.

## Instalación y configuración

Ejecuta los comandos desde la carpeta raíz del proyecto.

### 1. Instalar dependencias

En Windows PowerShell:

```powershell
npm.cmd install
```

### 2. Crear el archivo `.env`

```powershell
Copy-Item .env.example .env
```

### 3. Configurar las variables de entorno

Abre el archivo `.env` y configura los valores correspondientes:

```env
PORT=3000
MONGODB_URI=<TU_URI_DE_MONGODB_ATLAS>
```

En MongoDB Atlas, crea un usuario de base de datos y configura el acceso de red para permitir la conexión desde el entorno donde se ejecutará la aplicación. Sustituye el marcador por la URI de conexión de tu clúster.

**Seguridad:** no subas ni compartas el archivo `.env`, ya que puede contener credenciales reales. El repositorio debe incluir únicamente `.env.example` con valores de ejemplo. El archivo `.gitignore` excluye `.env` y `node_modules/`.

## Ejecución del proyecto (backend y frontend)

### 1. Migración inicial (opcional)

Para cargar las actividades del archivo `data/actividades.json` en MongoDB:

```powershell
npm.cmd run migrate:activities
```

Ejecuta la migración cuando sea necesario preparar los datos iniciales. No es necesario repetirla en cada inicio del servidor.

### 2. Iniciar el servidor

```powershell
npm.cmd start
```

Para desarrollo con reinicio automático al detectar cambios:

```powershell
npm.cmd run dev
```

### 3. Abrir la aplicación

Con el servidor en ejecución, abre:

```text
http://localhost:3000
```

El servidor Express atiende las rutas de la API y sirve los archivos del frontend. Mantén abierta la terminal donde se ejecuta el servidor.

## Arquitectura y persistencia de datos

La aplicación se organiza en las siguientes capas:

1. **Frontend:** páginas HTML, estilos CSS y JavaScript para mostrar el catálogo, enviar formularios y consumir la API.
2. **Backend:** servidor Node.js con Express que recibe las solicitudes HTTP.
3. **Rutas y controladores:** las rutas definen los endpoints y los controladores procesan las operaciones y validaciones.
4. **Modelos Mongoose:** los modelos `Actividad` e `Inscripcion` representan los datos que se almacenan.
5. **MongoDB Atlas:** almacena las actividades y las inscripciones.

Cada inscripción queda asociada con una actividad mediante la referencia correspondiente al documento de actividad. La consulta pública de inscripciones devuelve el nombre, la actividad y el estado, sin exponer correo electrónico, teléfono ni motivación.

La creación de una inscripción guarda el registro con estado inicial `Pendiente`. **El registro de una inscripción no disminuye automáticamente los cupos disponibles de la actividad.**

## Endpoints principales (GET / POST)

| Método | Endpoint | Descripción |
|---|---|---|
| GET | `/api/health` | Comprueba que el servidor está activo. |
| GET | `/api/activities` | Obtiene el catálogo de actividades desde MongoDB. |
| GET | `/api/activities/:id` | Consulta una actividad por su identificador. |
| POST | `/api/activities` | Valida y registra una actividad en MongoDB. |
| GET | `/api/registrations` | Devuelve el listado público de inscripciones: nombre, actividad y estado. |
| POST | `/api/registrations` | Valida y crea una inscripción con estado `Pendiente`. |

También se ofrecen alias GET en español:

- `GET /api/actividades` — equivalente a `GET /api/activities`.
- `GET /api/actividades/:id` — equivalente a `GET /api/activities/:id`.
- `GET /api/inscripciones` — equivalente a `GET /api/registrations`.

### Códigos de respuesta

- **200:** consulta realizada correctamente.
- **201:** recurso creado correctamente.
- **400:** solicitud o datos inválidos.
- **404:** actividad o recurso solicitado no encontrado.
- **409:** conflicto de registro, por ejemplo una inscripción duplicada o una condición de disponibilidad que impida el registro.
- **413:** cuerpo de la solicitud demasiado grande.
- **500:** error interno del servidor.

## Pruebas GET / POST y datos de demostración

### Datos de ejemplo para una actividad

Estos valores son ilustrativos para probar la creación de una actividad mediante `POST /api/activities`:

- **Título:** Limpieza de Senderos Comunales
- **Categoría:** Ambiente
- **Provincia:** San José
- **Fecha / hora:** 2026-12-15 / 08:00 AM - 12:00 PM
- **Organización:** Red de Acción Comunitaria CR
- **Cupos disponibles:** 10

La solicitud debe incluir los campos y el formato que valida el endpoint.

### Datos de ejemplo para una inscripción

- **Nombre:** Camila Morales Rojas
- **Correo:** camila.morales@example.com
- **Teléfono:** 88445566
- **Actividad:** identificador real de una actividad existente en MongoDB.
- **Motivación:** Me gustaría participar activamente en la jornada comunitaria y aportar mi tiempo libre.

El identificador de actividad debe sustituirse por un `ObjectId` real devuelto por `GET /api/activities` o por el identificador numérico de origen admitido por la aplicación. No se debe utilizar el valor `1` como si fuera un identificador universal.

### 1. Probar GET /api/health

En una segunda terminal de PowerShell:

```powershell
Invoke-RestMethod http://localhost:3000/api/health
```

### 2. Probar GET /api/activities

```powershell
Invoke-RestMethod http://localhost:3000/api/activities
```

### 3. Probar POST /api/registrations

Reemplaza `IDENTIFICADOR_REAL_DE_ACTIVIDAD` por el identificador de una actividad existente:

```powershell
$body = @{
    nombre = "Camila Morales Rojas"
    correo = "camila.morales@example.com"
    telefono = "88445566"
    actividad = "IDENTIFICADOR_REAL_DE_ACTIVIDAD"
    motivacion = "Me gustaría participar activamente en la jornada comunitaria y aportar mi tiempo libre."
} | ConvertTo-Json

Invoke-RestMethod `
    -Uri "http://localhost:3000/api/registrations" `
    -Method POST `
    -ContentType "application/json" `
    -Body $body
```

### 4. Probar GET /api/registrations y verificar persistencia

```powershell
Invoke-RestMethod http://localhost:3000/api/registrations
```

Verifica que la inscripción aparezca con estado `Pendiente`. También puedes comprobar que el documento se almacenó en MongoDB Atlas.

Para probar las validaciones, envía datos incorrectos, por ejemplo un correo inválido, un teléfono incompleto, una motivación demasiado corta o un identificador de actividad inexistente. La API debe responder con el código de error correspondiente.

## Historial de avances y control de versiones

### Avance 1 — Especificación de Requisitos de Software (ERS)

Se definieron el alcance, los actores, las reglas de negocio, los requisitos funcionales y no funcionales, el modelo de entidades, la priorización MoSCoW y la matriz de trazabilidad.

- **Etiqueta Git:** `avance-1`

### Avance 2 — Implementación del frontend

Se desarrolló la estructura inicial de la aplicación web y las principales funcionalidades del lado del cliente.

**Funcionalidades implementadas:**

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

**Tecnologías:** HTML5, CSS3, JavaScript, JSON y SweetAlert2.

- **Etiqueta Git:** `avance-2`

### Avance 3 — Entrega final: aplicación full-stack y persistencia

Se integró el frontend con el backend Node.js/Express, se implementaron rutas y controladores, se definieron los modelos Mongoose y se conectó la aplicación con MongoDB Atlas para almacenar actividades e inscripciones.

- **Etiqueta Git:** `entrega-final`

## Repositorio

[ConectaVoluntariado CR — GitHub](https://github.com/yrosalesl-glitch/ConectaVoluntariado-CR)
