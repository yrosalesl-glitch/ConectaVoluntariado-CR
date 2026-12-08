# Matriz de trazabilidad — Entrega final

**Proyecto:** ConectaVoluntariado CR  
**Curso:** Proyecto Integrador I (SOFT-11)  
**Sección:** SCV1  
**Equipo:** 5  
**Versión:** Entrega final — Frontend, backend y persistencia en MongoDB Atlas  
**Etiqueta de versión:** `entrega-final`

## Propósito

Relacionar los requisitos funcionales y no funcionales definidos en la Especificación de Requisitos de Software (ERS) con los componentes implementados en la versión final de ConectaVoluntariado CR. La matriz identifica dónde se atiende cada requisito dentro de la aplicación y distingue las funciones del frontend de las operaciones respaldadas por la API y MongoDB.

## Matriz de trazabilidad

| ID / área | Requisito o capacidad | Implementación en la entrega final | Evidencia técnica |
|---|---|---|---|
| RF — Actividades | Consultar oportunidades de voluntariado | El frontend obtiene y presenta el catálogo de actividades desde la API. | `frontend/actividades.html`, `frontend/js/actividades.js`, `GET /api/activities` |
| RF — Actividades | Consultar una actividad por identificador | La API permite recuperar una actividad específica. | `GET /api/activities/:id`, controlador de actividades y modelo `Actividad` |
| RF — Actividades | Registrar actividades | El backend valida la solicitud y persiste nuevas actividades en MongoDB. | `POST /api/activities`, controlador de actividades y modelo `Actividad` |
| RF — Inscripciones | Capturar solicitudes de inscripción | El formulario recopila los datos de la persona y la actividad seleccionada. | `frontend/inscripcion.html`, `frontend/js/inscripcion.js` |
| RF — Inscripciones | Validar y registrar inscripciones | El backend valida los datos y guarda la inscripción asociada a una actividad, con estado inicial `Pendiente`. | `POST /api/registrations`, controlador de inscripciones y modelo `Inscripcion` |
| RF — Inscripciones | Consultar inscripciones | La API devuelve la información pública de las inscripciones: nombre, actividad y estado. | `GET /api/registrations` |
| RNF — Persistencia | Conservar actividades e inscripciones | Los modelos Mongoose permiten almacenar y consultar los registros en MongoDB Atlas. | `backend/models/Actividad.js`, `backend/models/Inscripcion.js`, configuración de base de datos |
| RNF — Seguridad de datos | No exponer datos personales innecesarios en la consulta pública | El listado público de inscripciones no devuelve correo electrónico, teléfono ni motivación. | Controlador de inscripciones y `GET /api/registrations` |
| RNF — Integración | Separar presentación, lógica de negocio y persistencia | La solución utiliza frontend, rutas, controladores, modelos y base de datos. | Carpetas `frontend/` y `backend/` |
| RNF — Usabilidad | Facilitar la navegación y el uso de formularios | Las páginas permiten navegar por la plataforma, consultar actividades y enviar solicitudes. | `frontend/index.html`, `frontend/actividades.html`, `frontend/inscripcion.html` |
| RNF — Responsividad | Adaptar la interfaz a distintos tamaños de pantalla | Los estilos organizan la presentación para computadoras y dispositivos móviles. | `frontend/css/styles.css` |
| Operación — API | Comprobar que el servidor está disponible | El endpoint de salud permite verificar el estado del backend. | `GET /api/health` |

## Reglas de negocio relevantes

- Toda inscripción nueva se registra con estado inicial `Pendiente`.
- La consulta pública de inscripciones muestra únicamente el nombre de la persona, la actividad y el estado.
- La creación de una inscripción **no reduce automáticamente** los cupos disponibles de la actividad, conforme a la aclaración del alcance final del proyecto.
- Las solicitudes deben cumplir las validaciones definidas por el backend antes de persistirse.

## Alcance y verificación

Esta matriz describe las capacidades contempladas en la entrega final y sus puntos de implementación. La presencia de un endpoint o componente identifica la evidencia técnica correspondiente; las pruebas funcionales deben ejecutarse en el entorno configurado con MongoDB para confirmar el comportamiento en ejecución.

Para ejecutar las pruebas, consultar el apartado **“Pruebas GET / POST y datos de demostración”** del archivo `README.md`.

## Historial de versiones

| Versión | Descripción |
|---|---|
| Avance 2 | Matriz inicial enfocada en los requisitos implementados en el frontend. |
| Entrega final | Actualización para incluir frontend, API REST, backend Node.js/Express, modelos Mongoose y persistencia en MongoDB Atlas. |
