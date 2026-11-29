# Propuesta técnica — versionado y vigencia de consentimientos

Fecha: 29-11-2026  
Estado: propuesta para revisión; no es migración ejecutada ni autorización de producción.

## Problema comprobado

El esquema actual de `public.consent_documents` tiene `tipo`, `version`, `sha256` y `vigente_desde`, con unicidad por (`tipo`, `version`). Las validaciones actuales comprueban que haya cuatro tipos distintos aceptados y que `vigente_desde <= now()`. No distinguen la versión vigente de versiones históricas.

Esto permite que una aceptación de una versión antigua siga contando como vigente después de publicar otra versión del mismo tipo.

## Objetivo

- Conservar íntegro el historial de documentos y aceptaciones.
- Identificar de forma inequívoca una única versión activa por tipo.
- No activar automáticamente documentos cuyo contenido o aprobación legal no se haya confirmado.
- Exigir la versión activa al crear el perfil, enviarlo a revisión y aprobarlo.
- No permitir que un miembro active, edite o retire documentos legales.

## Cambio de esquema propuesto

Añadir a `public.consent_documents` una columna `activo boolean not null default false` y un índice único parcial sobre `tipo` donde `activo = true`.

La migración no seleccionará automáticamente una versión existente. Todas las filas históricas quedan inactivas hasta que el responsable del proyecto confirme qué archivo/hash corresponde a la versión legal aprobada y se active mediante operación administrativa controlada. Esta decisión evita inferir validez legal a partir de la fecha más reciente.

La política de inserción en `user_consents` deberá exigir que el documento referenciado esté activo y que su fecha de inicio ya haya llegado. La lectura pública de documentos puede mantenerse si solo se exponen metadatos y textos que el proyecto decida publicar.

## Validaciones que deben cambiar juntas

1. `public.crear_perfil(text,text,text[],uuid[])`: los cuatro IDs recibidos deben corresponder exactamente a los cuatro tipos obligatorios, ser activos y estar vigentes.
2. `public.enviar_revision()`: las cuatro aceptaciones no retiradas deben referirse a documentos activos.
3. `private.guard_profile_update()`: la transición de borrador/rechazado a pendiente debe repetir la validación de documentos activos; el trigger es una segunda barrera.
4. `public.resolver_revision(uuid,profile_status,text)`: la aprobación debe fallar si falta una aceptación de la versión activa o si fue retirada.
5. Política `consents_self_insert`: impedir que el cliente registre una aceptación sobre un documento inactivo.

No basta con cambiar solo una función: las validaciones duplicadas son intencionales y deben permanecer coherentes.

## Activación controlada

La activación de documentos será una operación de despliegue separada, después de que el responsable confirme el texto final, la versión, el hash SHA-256 y la fecha efectiva. La operación debe:
- verificar que el hash corresponde al archivo exacto aprobado;
- desactivar la versión anterior del mismo tipo y activar la nueva en una transacción;
- dejar evidencia de quién autorizó la publicación y cuándo;
- no permitir dos versiones activas del mismo tipo;
- conservar todas las aceptaciones anteriores sin reescribirlas.

No se deben cargar textos legales ficticios ni activar documentos de prueba en la base real.

## Efecto sobre miembros existentes: decisión pendiente

Al activar una versión nueva, las aceptaciones anteriores dejan de satisfacer el requisito de versión activa. Antes de abrir el registro hay que decidir qué ocurre con miembros ya aprobados: solicitar nueva aceptación en el siguiente acceso, suspender temporalmente el perfil o establecer una fecha de transición. La base actual no define esta política; no se debe inventar en SQL.

La aplicación debe mostrar qué documento y versión está aceptando la persona, guardar la referencia exacta y presentar el texto completo antes de aceptar.

## Pruebas de regresión obligatorias

- Rechazar el registro si falta uno de los cuatro tipos obligatorios.
- Rechazar cuatro IDs que incluyan dos versiones del mismo tipo.
- Rechazar documento inactivo aunque su fecha sea pasada.
- Rechazar documento cuya fecha efectiva aún no llega.
- Aceptar exactamente una versión activa de cada tipo.
- Rechazar dos versiones activas del mismo tipo por la restricción única.
- Rechazar una nueva aceptación directa de documento inactivo bajo RLS.
- Si una versión se desactiva después de una aceptación, impedir envío a revisión y aprobación hasta aceptar la versión activa.
- Confirmar que la aceptación histórica y su hash no se alteran.
- Confirmar que anon no puede insertar ni modificar documentos.
- Confirmar que el administrador técnico no puede activar documentos ni leer datos privados.
- Confirmar que retirar una aceptación sigue siendo irreversible y que una aceptación retirada no cuenta como válida.

## Secuencia segura

1. Aprobar la regla de transición para miembros existentes.
2. Confirmar y revisar los cuatro textos legales reales y sus responsables.
3. Preparar migración aditiva con columna, índice y actualización de política/RPC/trigger.
4. Probar desde cero y sobre un clon representativo de esquema con PostgreSQL aislado.
5. Ejecutar pruebas de RLS/roles y comprobar que los triggers existentes siguen operando.
6. Comparar la migración propuesta con el catálogo real de Supabase en modo solo lectura.
7. Solicitar autorización explícita antes de aplicar a la base activa.

## Fuera de alcance

Esta propuesta no crea textos legales, no modifica documentos existentes, no activa versiones, no cambia consentimientos de miembros, no ejecuta DDL y no publica el piloto.
