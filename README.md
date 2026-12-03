# Katia Plugin Store

Contratos iniciales del catálogo y de publicación de plugins de Katia.

## Estado

**Misión 016 — separación entre solicitud del publicador y registro del catálogo.** Define qué puede enviar un cliente y qué campos debe generar el servidor. No implementa una tienda web, API, instalación, descarga ni ejecución.

## Contratos

- Registro del catálogo: `schemas/catalog-entry.v1.schema.json`
- Solicitud del publicador: `schemas/publisher-submission.v1.schema.json`
- Guía: `docs/catalog-contract.md`
- SDK compatible: `katia.plugin/v1`

## Principios

- El cliente nunca puede asignar su propio estado de aprobación.
- El servidor deriva la identidad del publicador desde el principal autenticado.
- El servidor calcula hash y tamaño del archivo; no confía en valores declarados por el cliente.
- El esquema del catálogo es una representación de servidor, no un esquema de entrada de publicación.
- El catálogo no ejecuta código ni considera confiable un paquete por estar listado.
- Los permisos se muestran como información y no se conceden automáticamente.
- No almacenar secretos ni datos personales en metadatos públicos.

## Pendiente antes de producción

Persistencia, autenticación de publicadores, revisión administrativa, verificación criptográfica de paquetes, API, descarga controlada, auditoría, revocación y pruebas de seguridad.
