# Katia Plugin Store

Contrato inicial del catálogo de plugins de Katia.

## Estado

**Misión 008 — contrato de catálogo v1 (documentación y esquema).** Define los metadatos que el Store podrá mostrar y las reglas de revisión. No implementa una tienda web, API, instalación, descarga ni ejecución.

## Contrato

- Esquema: `schemas/catalog-entry.v1.schema.json`
- Guía: `docs/catalog-contract.md`
- SDK compatible: `katia.plugin/v1`

## Principios

- Solo los registros aprobados por el servicio de revisión pueden publicarse.
- El cliente nunca puede asignar su propio estado de aprobación.
- El catálogo no ejecuta código ni considera confiable un paquete por estar listado.
- El hash SHA-256 identifica el archivo esperado; su verificación debe realizarse en el servidor antes de distribuirlo.
- Los permisos se muestran como información y no se conceden automáticamente.
- No almacenar secretos ni datos personales en metadatos públicos.

## Pendiente antes de producción

Persistencia, autenticación de publicadores, revisión administrativa, verificación criptográfica de paquetes, API, descarga controlada, auditoría, revocación y pruebas de seguridad.
