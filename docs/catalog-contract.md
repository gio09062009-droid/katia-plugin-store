# Contrato del catálogo v1

## Alcance

Este documento define una representación estable de una entrada pública del catálogo. No define todavía endpoints ni una interfaz de usuario. El manifiesto del plugin sigue el contrato `katia.plugin/v1` del SDK.

## Identificadores

- `pluginId`: debe coincidir exactamente con `manifest.id`.
- `version`: debe coincidir exactamente con `manifest.version`.
- `package.sha256`: digest hexadecimal SHA-256 del archivo exacto que el servidor almacena y distribuye.
- `publisher.id`: identificador interno asignado por el servicio; no es una prueba de identidad por sí solo.

## Estados de revisión

- `draft`: borrador privado del publicador.
- `pending`: enviado a revisión; no aparece en el catálogo público.
- `approved`: aprobado por un proceso administrativo confiable.
- `rejected`: rechazado; no es público.
- `suspended`: ocultado temporalmente por revisión o incidente.

El publicador puede crear o actualizar su borrador, pero nunca puede asignar directamente `approved` ni cambiar el historial de revisión. Esa transición debe ocurrir en un servicio autenticado y autorizado del lado servidor.

## Reglas de consistencia

1. `pluginId` y `version` deben coincidir con el manifiesto.
2. El manifiesto debe pasar `validatePluginManifest` del SDK.
3. El paquete debe estar limitado por tamaño y tipo permitido antes de procesarlo.
4. El servidor debe calcular el SHA-256 del contenido recibido; no confiar en el digest declarado por el cliente.
5. El hash calculado debe volver a comprobarse antes de distribuir el archivo.
6. Una versión publicada debe ser inmutable. Una actualización crea una nueva versión.
7. Una suspensión o revocación debe impedir nuevas instalaciones y descargas según la política del servicio.
8. Los permisos son datos declarativos; nunca equivalen a consentimiento ni autorización efectiva.

## Límites de confianza

El JSON Schema comprueba estructura, no autenticidad. No verifica firmas, identidad de publicadores, malware, comportamiento del código ni seguridad del paquete. Un registro aprobado tampoco convierte el plugin en seguro para ejecutarlo.

No incluir URLs de descarga arbitrarias en el registro: el servicio debe resolver los objetos desde almacenamiento propio para evitar SSRF y enlaces externos manipulados.

## Flujo previsto

`draft → pending → approved | rejected`

Un registro aprobado puede pasar a `suspended` por revocación o investigación. Volver a aprobar requiere una acción administrativa auditada. Las transiciones y permisos de cada actor se implementarán en el backend, no en el cliente.

## Estado de implementación

Solo se han añadido documentación y un esquema de validación estructural. No existe todavía API de catálogo, almacenamiento, publicación, revisión administrativa ni descarga.
