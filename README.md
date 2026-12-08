# ConectaVoluntariado CR

Aplicación web full-stack para centralizar oportunidades de voluntariado en Costa Rica. Permite consultar actividades, publicar nuevas oportunidades y registrar solicitudes de inscripción. La solución integra un frontend con HTML5, CSS3 y JavaScript, un backend con Node.js y Express, y persistencia en MongoDB mediante Mongoose.

## Información académica

- **Universidad:** Universidad CENFOTEC
- **Escuela:** Ingeniería del Software
- **Curso:** Proyecto Integrador 1
- **Código:** SOFT-11
- **Sección:** SCV1
- **Periodo:** 2026-C3
- **Entrega:** Avance 3 — Entrega final (frontend, backend y MongoDB Atlas)
- **Etiqueta Git de entrega:** `entrega-final`

## Integrantes del equipo

- María Celeste Rodríguez Solano
- Yarelis Judith Rosales Leiva
- Drivan Cubero Gómez

## Documentación del proyecto

- **ERS en Word:** [Ver documento editable](docs/requirements/ERS-ConectaVoluntariado-Equipo5-v1.0.docx.docx)
- **ERS en PDF:** [Ver documento PDF](docs/requirements/ERS-ConectaVoluntariado-Equipo5-v1.0%20(1).pdf)
- **Matriz de trazabilidad:** [Ver matriz](docs/requirements/traceability-matrix.md)
- **Documento del Avance 2:** [Ver PDF](Avance-2-Equipo5.pdf)

> Comprueba que los documentos enlazados estén incluidos en el repositorio y que sus nombres coincidan exactamente con las rutas indicadas.

## Tecnologías utilizadas

- **Frontend:** HTML5, CSS3 y JavaScript.
- **Backend:** Node.js y Express.
- **Base de datos:** MongoDB Atlas.
- **ODM:** Mongoose.
- **Migración inicial:** script Node.js que importa las actividades desde JSON.

## Requisitos previos

Antes de instalar el proyecto se necesita:

- Node.js y npm instalados.
- Una cuenta y un clúster de MongoDB Atlas, o una instancia MongoDB compatible.
- Acceso a internet para conectar con la base de datos.

## Estructura del proyecto

```text
ConectaVoluntariado-CR/
├── backend/
│   ├── config/          # Conexión a MongoDB
│   ├── controllers/     # Lógica de actividades e inscripciones
│   ├── middleware/      # Manejo centralizado de errores
│   ├── models/          # Modelos Mongoose
│   ├── routes/          # Rutas REST y alias de lectura
│   └── server.js        # Configuración e inicio de Express
├── data/
│   └── actividades.json # Datos fuente para la migración inicial
├── frontend/
│   ├── css/             # Estilos
│   ├── js/              # Lógica del cliente
│   ├── index.html       # Página principal
│   ├── actividades.html # Catálogo y publicación de actividades
│   └── inscripcion.html # Formulario de inscripción
├── scripts/
│   └── migrateActivities.js
├── .env.example
├── .gitignore
├── package.json
├── package-lock.json
└── README.md
```

## Arquitectura y funcionamiento

La aplicación se organiza en las siguientes capas:

1. **Frontend:** presenta las páginas y formularios. JavaScript consulta la API y muestra las actividades y respuestas al usuario.
2. **Servidor Express:** sirve los archivos del frontend, recibe las solicitudes HTTP y conecta las rutas de la API con sus controladores.
3. **Rutas y controladores:** las rutas definen los endpoints; los controladores procesan las solicitudes, aplican validaciones y coordinan las operaciones de datos.
4. **Modelos Mongoose:** `Actividad` e `Inscripcion` definen la estructura y validaciones de los documentos almacenados.
5. **MongoDB Atlas:** conserva las actividades y las inscripciones.

El modelo `Inscripcion` contiene una referencia a `Actividad`, de modo que cada solicitud queda asociada con la actividad seleccionada. El endpoint público de inscripciones limita los datos devueltos a nombre, actividad y estado; no expone correo, teléfono ni motivación.

## Instalación y configuración

Ejecuta los siguientes comandos desde la carpeta raíz del proyecto.

### 1. Instalar dependencias

En Windows PowerShell:

```powershell
npm.cmd install
```

### 2. Crear el archivo de entorno

```powershell
Copy-Item .env.example .env
```

### 3. Configurar MongoDB Atlas

Abre el archivo `.env` y completa las variables:

```env
PORT=3000
MONGODB_URI=<URI_DE_CONEXION_DE_MONGODB_ATLAS>
```

En MongoDB Atlas se debe crear un usuario de base de datos y configurar el acceso de red para el entorno desde el que se ejecutará la aplicación. Sustituye los marcadores de la URI por los datos del clúster y codifica los caracteres especiales de la contraseña cuando sea necesario.

**Seguridad:** el archivo `.env` contiene credenciales y no debe compartirse ni subirse a GitHub. El repositorio incluye `.env.example` como plantilla sin credenciales reales; `.gitignore` excluye `.env` y `node_modules/`.

## Migración inicial de actividades

Si se desea cargar o actualizar en MongoDB las actividades de `data/actividades.json`, ejecuta:

```powershell
npm.cmd run migrate:activities
```

El script realiza la migración usando el identificador de origen para evitar duplicar actividades cuando se vuelve a ejecutar. En los registros existentes conserva los cupos disponibles actuales. La migración no crea inscripciones.

## Ejecución

Inicia el backend desde la raíz:

```powershell
npm.cmd start
```

Para desarrollo, con reinicio automático al detectar cambios:

```powershell
npm.cmd run dev
```

Cuando el servidor esté activo, abre:

```text
http://localhost:3000
```

Express sirve tanto la API como las páginas y recursos del frontend. Mantén abierta la terminal donde se ejecuta el servidor mientras utilizas la aplicación.

## API REST

Las rutas principales están organizadas por recurso.

| Método | Endpoint | Función |
|---|---|---|
| GET | `/api/health` | Comprueba que el servidor está activo. |
| GET | `/api/activities` | Consulta el catálogo de actividades. |
| GET | `/api/activities/:id` | Consulta una actividad por su identificador. |
| POST | `/api/activities` | Valida y registra una actividad. |
| GET | `/api/registrations` | Consulta el listado público de inscripciones. |
| POST | `/api/registrations` | Valida y registra una solicitud de inscripción. |

### Alias de consulta en español

También están disponibles los siguientes alias GET:

- `GET /api/actividades` — equivalente a `GET /api/activities`.
- `GET /api/actividades/:id` — equivalente a `GET /api/activities/:id`.
- `GET /api/inscripciones` — equivalente a `GET /api/registrations`.

Los alias en español son únicamente de lectura; las operaciones POST se realizan mediante las rutas en inglés.

### Datos de inscripción

El endpoint `POST /api/registrations` recibe un objeto JSON con los siguientes campos:

```json
{
  "nombre": "Nombre de ejemplo",
  "correo": "persona@example.com",
  "telefono": "88887777",
  "actividad": "IDENTIFICADOR_DE_ACTIVIDAD",
  "motivacion": "Me interesa participar y aportar a esta iniciativa comunitaria."
}
```

El campo `actividad` debe contener el identificador de una actividad existente. La API admite el identificador de MongoDB (`ObjectId`) o el identificador numérico de origen cuando corresponda.

La inscripción se guarda con estado inicial `Pendiente`. **Crear una inscripción no disminuye automáticamente los cupos disponibles** de la actividad.

### Respuestas y validaciones

- **200:** consulta completada correctamente.
- **201:** actividad o inscripción creada.
- **400:** datos inválidos o identificador con formato incorrecto.
- **404:** actividad solicitada no encontrada.
- **409:** conflicto, como una actividad sin cupos o una inscripción duplicada para la misma actividad.
- **413:** cuerpo de solicitud superior al límite configurado de 100 KB.
- **500:** error interno del servidor.

La API valida los datos antes de guardarlos. La respuesta pública del listado de inscripciones contiene únicamente el nombre de la persona, la actividad y el estado.

## Pruebas de la API

Con el servidor en ejecución, abre una segunda terminal de PowerShell.

### Consultar el estado del servidor

```powershell
Invoke-RestMethod http://localhost:3000/api/health
```

### Consultar las actividades

```powershell
Invoke-RestMethod http://localhost:3000/api/activities
```

### Consultar las inscripciones

```powershell
Invoke-RestMethod http://localhost:3000/api/registrations
```

### Probar la creación de una inscripción

Utiliza una actividad existente y su identificador real. No copies un identificador de ejemplo que no exista en tu base de datos.

```powershell
$body = @{
    nombre = "Nombre de prueba"
    correo = "persona@example.com"
    telefono = "88887777"
    actividad = "IDENTIFICADOR_REAL_DE_ACTIVIDAD"
    motivacion = "Me interesa participar y aportar a esta iniciativa comunitaria."
} | ConvertTo-Json

Invoke-RestMethod `
    -Uri "http://localhost:3000/api/registrations" `
    -Method POST `
    -ContentType "application/json" `
    -Body $body
```

Después, consulta nuevamente `GET /api/registrations` para comprobar el registro. También se puede verificar la persistencia desde MongoDB Atlas.

Para comprobar las validaciones, se pueden enviar datos inválidos, por ejemplo un correo con formato incorrecto, un teléfono que no cumpla la longitud requerida, una motivación demasiado corta o un identificador de actividad inexistente.

## Historial de avances y control de versiones

### Avance 1 — Especificación de Requisitos de Software (ERS)

Se definieron el alcance del sistema, los actores, las reglas de negocio, los requisitos funcionales y no funcionales y la matriz de trazabilidad.

- **Etiqueta Git:** `avance-1`

### Avance 2 — Implementación del frontend

Se construyeron las interfaces principales y las funcionalidades iniciales del lado del cliente.

- Página principal.
- Visualización de actividades desde un archivo JSON.
- Filtrado de actividades por categoría.
- Mensaje informativo cuando no hay resultados.
- Formulario de inscripción.
- Validación de campos obligatorios, correo electrónico y teléfono.
- Alertas mediante SweetAlert2.
- Diseño adaptable a computadoras, tabletas y dispositivos móviles.

**Tecnologías:** HTML5, CSS3, JavaScript, JSON y SweetAlert2.

- **Etiqueta Git:** `avance-2`

### Avance 3 — Entrega final full-stack

Se integró el frontend con un backend desarrollado en Node.js y Express, se implementaron rutas y controladores REST, se definieron los modelos Mongoose y se conectó la aplicación con MongoDB Atlas para almacenar actividades e inscripciones.

- **Etiqueta Git:** `entrega-final`

## Equipo y repositorio

Repositorio del proyecto: [ConectaVoluntariado CR en GitHub](https://github.com/yrosalesl-glitch/ConectaVoluntariado-CR)
