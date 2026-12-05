# GA-TL-03 · Contrato REST del SGRA

Entrega individual de **Coronel Gomez Khriz Alexander** para Aplicaciones Distribuidas, séptimo semestre, paralelo A. El contrato de **servicio-refuerzos** cubre el registro, seguimiento, decisión y programación inicial de solicitudes de refuerzo académico.

El [catálogo de requisitos del PFC-SGRA](https://github.com/Yukisan-uwo/PFC-SGRA/blob/main/docs/secciones/06-requisitos.tex) y el [ADR-002](https://github.com/Yukisan-uwo/PFC-SGRA/blob/main/docs/adr/ADR-002-mecanismo-comunicacion.md) son las referencias de requisitos y comunicación.

| Operación | Requisitos |
| --- | --- |
| POST /api/v1/solicitudes | RF01 |
| GET /api/v1/asignaturas/{asignaturaId}/solicitudes | RF02, RF06 |
| GET /api/v1/solicitudes/{solicitudId} | RF02, RF04, RF06 |
| PATCH /api/v1/solicitudes/{solicitudId} | RF03, RF06 |
| PUT /api/v1/solicitudes/{solicitudId}/sesiones/vigente | RF06, RF07 |

## Entregables

- [Contrato OpenAPI 3.0](docs/api/openapi.yaml) y [captura de Swagger Editor](docs/api/validacion-swagger.jpg).
- [Colección Postman](docs/api/sgra.postman_collection.json) y [entorno SGRA local](docs/api/sgra-local.postman_environment.json).
- [Informe LaTeX](docs/diseno-api.tex) y [PDF compilado](docs/diseno-api.pdf).

En [Swagger Editor](https://editor.swagger.io/), elegir **File → Import File** y abrir el YAML. Para regenerar el informe, ejecutar `tectonic docs/diseno-api.tex` desde la raíz.

## Postman

1. Importar la colección y el entorno. Seleccionar **SGRA local**.
2. Consultar los ejemplos guardados junto a cada solicitud. Para enviar el ejemplo multipart, seleccionar un archivo local permitido.
3. Cuando el servicio esté implementado, ajustar **baseUrl** y asignar localmente a **token** un JWT del usuario y rol del caso. El entorno se entrega con el token vacío.

El contrato y los ejemplos describen el comportamiento previsto para PE-U2.

La colección de Postman identifica al estudiante responsable de la entrega. Una vez que el docente publique la retroalimentación en un issue, el estudiante actualizará los entregables y responderá indicando los cambios antes de PE-U2.

