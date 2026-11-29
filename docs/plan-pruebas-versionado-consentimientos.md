# Plan de pruebas aisladas — versionado de consentimientos

Fecha: 29-11-2026  
Estado: especificación de pruebas; no contiene una migración ejecutable y no se ha probado contra la base activa.

## Alcance

Validar la propuesta de versionado descrita en docs/propuesta-versionado-consentimientos.md cuando exista una migración aditiva implementada. Las pruebas deben ejecutarse en PostgreSQL aislado, reconstruyendo el esquema desde las migraciones del repositorio. No usar perfiles, consentimientos ni cuentas reales.

## Datos ficticios mínimos

Preparar cuatro tipos obligatorios de documento (condiciones, convivencia, privacidad y mayoría de edad), cada uno con:
- una versión anterior con fecha efectiva pasada;
- una versión nueva con fecha efectiva pasada;
- una versión futura para probar vigencia;
- hash SHA-256 de contenido de prueba inequívoco.

Crear usuarios ficticios A y B y los roles anon, authenticated, admin_tecnico y director según los mecanismos de test existentes. No reutilizar identificadores ni datos personales reales.

## Matriz de pruebas

| ID | Escenario | Resultado esperado |
|---|---|---|
| CV-01 | No se presenta uno de los cuatro tipos obligatorios | Rechazar creación/envío/aprobación |
| CV-02 | Se presentan cuatro IDs, pero dos pertenecen al mismo tipo | Rechazar; no contar duplicados como tipos distintos |
| CV-03 | Se acepta una versión inactiva con fecha pasada | Rechazar |
| CV-04 | Se acepta una versión activa cuya fecha efectiva es futura | Rechazar |
| CV-05 | Se acepta una versión activa y vigente de cada tipo | Aceptar y guardar el ID exacto de cada versión |
| CV-06 | Se intenta activar dos versiones del mismo tipo | Rechazar por índice único, incluso ante solicitudes concurrentes |
| CV-07 | Usuario A inserta directamente una aceptación para un documento inactivo | Rechazar por RLS/política y validación de servidor |
| CV-08 | Usuario A intenta insertar aceptación para usuario B | Rechazar |
| CV-09 | Una versión aceptada se desactiva y hay una nueva activa | El envío a revisión y la aprobación exigen la nueva aceptación |
| CV-10 | Se retira una aceptación | No vuelve a contar como válida; la retirada no se puede revertir mediante UPDATE |
| CV-11 | Se crea nueva versión activa | Las aceptaciones históricas permanecen intactas y conservan sus referencias |
| CV-12 | anon intenta insertar, actualizar o activar documentos | Rechazar |
| CV-13 | admin_tecnico intenta activar documentos o consultar datos privados | Rechazar |
| CV-14 | Director no autorizado intenta alterar texto/hash/fecha de documento | Rechazar; la autorización de publicación es operación separada |
| CV-15 | Se activa una nueva versión mientras otro proceso registra aceptación | Resultado serializado y consistente; nunca dos versiones activas del mismo tipo |
| CV-16 | Se ejecuta cada transición por RPC y por actualización directa permitida | Ambas rutas aplican las mismas reglas; no hay bypass por omisión de una capa |

## Capas que deben probarse por separado

1. **Restricción de datos:** unicidad de una sola versión activa por tipo y referencias válidas.
2. **RLS y privilegios SQL:** inserción/lectura/actualización de documentos y aceptaciones por cada rol.
3. **RPC de negocio:** creación del perfil, envío a revisión y resolución de moderación.
4. **Trigger de protección:** transiciones de estado y cambios de perfil deben volver a validar las aceptaciones activas.
5. **Retirada:** comprobar que el estado de retirada es irreversible y se respeta en todos los caminos.
6. **Concurrencia:** activar dos versiones del mismo tipo simultáneamente y registrar aceptación durante el cambio de versión.
7. **Historial:** ninguna migración o activación debe reescribir aceptaciones anteriores ni cambiar el hash del texto que se aceptó.

## Regla de compatibilidad para miembros existentes

La prueba CV-09 no define por sí sola la política de producto. Antes de implementar debe decidirse qué ocurre con perfiles ya aprobados cuando se activa una versión nueva: solicitar nueva aceptación en el siguiente acceso, suspender temporalmente el perfil o aplicar un periodo de transición. Implementar y probar únicamente la opción aprobada por el responsable del proyecto.

## Criterios de aprobación

- Todas las pruebas CV-01 a CV-16 pasan en una base limpia reconstruida desde cero.
- La misma batería pasa en un clon aislado del esquema representativo, sin datos personales.
- Las pruebas existentes de aislamiento A/B, RLS, transiciones, Director y admin_tecnico siguen pasando.
- Se demuestra que las reglas no dependen solo de la interfaz.
- Se conserva el historial de aceptaciones y su integridad criptográfica.
- La migración puede repetirse en un entorno nuevo y tiene un plan de reversión probado que no borra evidencia histórica.
- El resultado CI queda asociado al commit exacto de la migración y los tests.

## Secuencia de ejecución cuando exista implementación

1. Revisar la migración propuesta y comprobar que actualiza de forma coherente las cuatro capas de validación indicadas en la propuesta.
2. Añadir los fixtures ficticios al entorno aislado de pruebas, no a Supabase activo.
3. Implementar la batería siguiendo el estilo del test SQL de integración existente.
4. Ejecutar PostgreSQL aislado y toda la CI.
5. Revisar los fallos y repetir desde base limpia.
6. Comparar el esquema propuesto con el catálogo activo en modo solo lectura.
7. Solicitar autorización expresa antes de cualquier DDL en Supabase activo.

## Fuera de alcance

No redactar ni aprobar textos legales; no activar documentos; no cambiar consentimientos existentes; no suspender perfiles; no desplegar ni publicar; no ejecutar migraciones sobre la base activa.
