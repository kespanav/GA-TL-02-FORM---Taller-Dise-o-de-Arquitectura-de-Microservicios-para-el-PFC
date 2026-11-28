# ADR-003: Refinamiento de la descomposición en microservicios (C4 Nivel 3)

- **Estado:** Propuesto (pendiente de confirmar tras la revisión de diseño GA-TL-02)
- **Fecha:** 2026-11-27
- **Autor:** Luis Jeremy Jaramillo Acosta (Arquitecto)
- **Reemplaza parcialmente a:** ADR-001 (lista de servicios)

## Contexto
ADR-001 definió cinco microservicios: `Perfiles`, `Ofertas y Validación`, `Postulaciones`, `Ingesta Externa` y `Notificaciones`. Al bajar al nivel de componentes (C4 Nivel 3) y aplicar el principio de responsabilidad única (SRP: un servicio, un solo motivo para cambiar) aparecieron tres problemas:

1. **Perfiles tenía dos motivos para cambiar.** Por un lado, el perfil académico y la hoja de vida (RF-01). Por otro, las credenciales, el hash de contraseñas, el 2FA y la emisión de tokens (RNF-04). Una nueva política de seguridad (por ejemplo, cambiar Argon2 por otro algoritmo o agregar TOTP) obligaba a redesplegar el servicio que atiende las verificaciones de elegibilidad (RF-02), que es crítico.
2. **La auditoría y los reportes no tenían dueño.** En el C4 Nivel 2, la `BD Ofertas` guardaba "vacantes y auditoría", pero RF-09 y RNF-06 exigen auditar acciones de **todos** los servicios (validaciones, cambios de estado de postulaciones, bajas de cuentas). Si Ofertas guardara la auditoría de los demás, otros servicios tendrían que escribir en su base de datos, lo que viola *database per service*.
3. **El taller exige clientes web y móvil.** El C4 Nivel 2 solo incluía la SPA web.

## Opciones consideradas
1. **Mantener los cinco servicios** y agregar módulos internos a Perfiles y Ofertas. Es más simple de desplegar, pero conserva los dos motivos de cambio en Perfiles y el acoplamiento de datos de la auditoría.
2. **Separar Identidad y Acceso, y crear Reportes y Auditoría** (siete servicios). Cada servicio tiene un solo motivo de cambio y su propia base de datos.
3. **Delegar la identidad a un proveedor externo** (Keycloak o Auth0). Reduce el código propio, pero agrega un contenedor pesado (Keycloak) o una dependencia SaaS, y el PO pidió explícitamente separar autenticación, cifrado y autorización (E4, R1 [02:13–03:32]) con control institucional.

## Decisión tomada
Se adopta la **opción 2**:

| Servicio | Cambio respecto a E1 |
|---|---|
| **Identidad y Acceso** (nuevo) | Credenciales (Argon2id), emisión de JWT RS256 con roles RBAC, 2FA TOTP y códigos de recuperación. Base de datos propia `BD Identidad`. |
| **Reportes y Auditoría** (nuevo) | Consume eventos `auditoria.*`, `postulacion.*`, `oferta.*` y `perfil.*`. Mantiene un registro de auditoría de solo inserción y proyecciones de empleabilidad por carrera (patrón CQRS de lectura). Base de datos propia `BD Reportes y Auditoría`. |
| **Perfiles** | Queda solo con el perfil académico, la hoja de vida (MinIO), los favoritos (RF-04) y la elegibilidad (RF-02). |
| **Ofertas y Validación** | Deja de guardar la auditoría y la publica como evento. |
| **Ingesta Externa** y **Notificaciones** | Pasan a tener base de datos propia (hashes de deduplicación y preferencias replicadas con historial de envíos, respectivamente). |
| **Aplicación Móvil** (nuevo cliente) | Consume el mismo API Gateway que la SPA. |

## Consecuencias
- **Positivas:** cada servicio tiene un único motivo de cambio. La auditoría deja de acoplar bases de datos. Un fallo en Reportes no afecta a postulaciones, porque solo consume eventos. Se puede escalar Identidad durante los picos de inicio de sesión sin tocar Perfiles.
- **Negativas:** se pasa de cinco a siete contenedores de negocio, lo que aumenta el trabajo de Docker Compose en PE-U2 y E2. Los reportes son eventualmente consistentes (pueden mostrar datos con segundos de retraso). Hay dos contratos `.proto` adicionales (`IdentidadService` y `ReporteService`).
- **Mitigación:** una plantilla común de servicio en Python (servidor gRPC, repositorio y publicador outbox) reduce el costo de los servicios nuevos.
