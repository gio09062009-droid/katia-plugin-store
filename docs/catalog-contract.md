# Contrato del catálogo v1

## Alcance

Este documento define una representación estable de una entrada del catálogo y una representación distinta para la solicitud de publicación de un usuario. No define todavía endpoints ni una interfaz de usuario. El manifiesto del plugin sigue el contrato `katia.plugin/v1` del SDK.

## Dos representaciones, dos límites de confianza

### Solicitud del publicador

Esquema: `schemas/publisher-submission.v1.schema.json`.

El cliente solo puede enviar:
- `apiVersion: katia.store.submit/v1`.
- `manifest`, sujeto a validación estructural y a `validatePluginManifest`.

El archivo ZIP se envía como contenido binario separado del JSON. El cliente no declara el hash, tamaño final, publicador, propietario, estado de revisión ni fecha de aprobación.

El servidor obtiene la identidad del publicador desde el principal autenticado y calcula el tamaño y SHA-256 leyendo el archivo recibido. No confía en metadatos declarados por el navegador.

### Entrada del catálogo

Esquema: `schemas/catalog-entry.v1.schema.json`.

Es una representación de servidor que incluye:
- Identidad y nombre público del publicador.
- Manifiesto validado.
- Digest, tamaño y tipo del paquete calculados por el servidor.
- Estado de revisión administrado por el servicio.

Este esquema describe el registro almacenado/devuelto; no debe reutilizarse como esquema de entrada de una solicitud de publicador. El backend debe rechazar campos de servidor enviados por el cliente.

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
9. La identidad del publicador y el estado de revisión se derivan de registros confiables del servidor, no de la solicitud.

## Límites de confianza

El JSON Schema comprueba estructura, no autenticidad. No verifica firmas, identidad de publicadores, malware, comportamiento del código ni seguridad del paquete. Un registro aprobado tampoco convierte el plugin en seguro para ejecutarlo.

No incluir URLs de descarga arbitrarias en el registro: el servicio debe resolver los objetos desde almacenamiento propio para evitar SSRF y enlaces externos manipulados.

## Flujo previsto

`solicitud válida → draft/pending → approved | rejected`

Un registro aprobado puede pasar a `suspended` por revocación o investigación. Volver a aprobar requiere una acción administrativa auditada. Las transiciones y permisos de cada actor se implementarán en el backend, no en el cliente.

## Estado de implementación

Solo existen documentación y esquemas de validación estructural. No existe todavía API de catálogo, almacenamiento, publicación, revisión administrativa ni descarga.

## Límites de permisos del SDK

El manifiesto v1 permite hasta 100 permisos declarados y hasta 100 permisos requeridos por acción. Los esquemas JSON de solicitud y catálogo aplican el mismo límite mediante `maxItems: 100`, para mantener la validación estructural alineada con el SDK.
