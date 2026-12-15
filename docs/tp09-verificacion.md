# Verificación de Entrega — TP09: Protección de AppServices y Bearer en Swagger

- **Issue asociado:** `#18`
- **PR interno mergeado a `main`:** `#20` (*Proteger AppServices con autenticacion y agregar Bearer a Swagger*)
- **Estado de integración:** Código promovido previamente a `stg` en `#23`; este documento formaliza la instancia de revisión docente en `stg`.

## Qué se implementó
- **Protección de servicios de aplicación (`SmartPantry.Application`):** Se incorporó `[Authorize]` a nivel de clase en los `AppService` correspondientes a los requisitos funcionales (`RF-04`, `RF-05`, `RF-08`) y filtrado estricto de propiedad por usuario autenticado mediante `ICurrentUser`.
- **Autenticación Bearer en Swagger (`SmartPantry.HttpApi.Host`):** Se configuró el esquema de seguridad `Bearer` (OAuth2 / JWT) en `SmartPantryHttpApiHostModule` para permitir autenticación directa desde Swagger UI.
- **Pruebas de seguridad y aislamiento (`SmartPantry.EntityFrameworkCore.Tests`):** Se verificó mediante tests automatizados que cada usuario solo opera sobre sus propios datos y que las peticiones anónimas o sobre recursos ajenos son rechazadas.

## Matriz de resultados observados (RF-05, RF-08 y RF-04)

| Requisito | Endpoint / Operación | Sin sesión (Anónimo) | Con sesión válida (`Bearer` Usuario A) | Usuario ajeno (`Bearer` Usuario B) | Resultado observado |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **RF-04** (Gestión de despensa / ítems) | `GET / POST / PUT / DELETE /api/app/pantry-item` | `401 Unauthorized` (redirige a `/Account/Login`) | `200 OK` / `204 No Content` sobre ítems propios | `404 Not Found` (`EntityNotFoundException`) al intentar leer, editar o eliminar ítem de Usuario A | Cumple aislamiento por `ICurrentUser` y bloqueo anónimo |
| **RF-05** (Consulta de producto por código de barras) | `GET /api/app/product/by-barcode/{barcode}` | `401 Unauthorized` | `200 OK` con datos del catálogo / producto | `200 OK` (consulta autenticada permitida) | Cumple restricción `[Authorize]` para consultas de catálogo |
| **RF-08** (Alertas / vencimientos de productos) | `GET /api/app/pantry-item/expiring` (o listado filtrado por vencimiento) | `401 Unauthorized` | `200 OK` devolviendo únicamente vencimientos del Usuario A | `200 OK` devolviendo solo vencimientos del Usuario B (sin fuga de datos de A) | Cumple filtrado por usuario autenticado sin exposición cruzada |
