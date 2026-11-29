# Diseño de autenticación SSR — Compartamos Club

Fecha: 29-11-2026
Estado: diseño técnico en rama aislada; no es implementación ejecutable ni autorización de despliegue.

## Objetivo

Preparar el piloto Buscar pareja Bogotá para autenticación por código de correo (OTP), con sesión gestionada mediante cookies en servidor y operaciones sensibles ejecutadas en TanStack Start. El formulario demostrativo actual debe permanecer intacto.

## Evidencia de partida

- Proyecto Lovable original: `8e498b0d-9873-4052-b258-d4775c2429cc`, último commit observado `d6f11d5711d56d64bed1e6c2a8eeb642135e730a`.
- Lovable usa TanStack Start/Router, React 19, TypeScript, Vite y Zod.
- El código fuente Lovable inspeccionado no tiene integración Supabase, OTP ni `createServerFn`; que la base esté habilitada no prueba que la aplicación esté conectada.
- El repositorio portable contiene `@supabase/supabase-js` y un OTP que invoca Supabase desde el navegador con persistencia de sesión local. Ese módulo no satisface el patrón SSR previsto.
- `@supabase/ssr` no aparece entre las dependencias confirmadas del proyecto Lovable. Su versión/API debe validarse antes de adoptarla.

## Decisión de arquitectura

1. Mantener el frontend original y sus rutas actuales; añadir rutas nuevas de forma aditiva.
2. Separar cliente Supabase de navegador y cliente Supabase de servidor. El cliente de servidor leerá/escribirá cookies mediante las utilidades compatibles con la versión instalada de TanStack Start.
3. No persistir la sesión sensible en almacenamiento accesible desde JavaScript. No incluir claves `service_role` ni secretos en el bundle del navegador.
4. Encapsular solicitud OTP, verificación OTP, lectura de usuario y cierre de sesión en server functions. Cada handler debe validar entrada, sesión y autorización; la protección visual de rutas no constituye control de acceso.
5. Mantener RLS como defensa adicional. Las decisiones de estado y moderación seguirán en PostgreSQL y funciones seguras, no en valores enviados por el navegador.
6. OTP de correo solo autentica el correo; no reemplaza la verificación telefónica manual del Director.
7. La creación de perfiles debe fijar en servidor el alcance del piloto: ciudad Bogotá y objetivo Buscar pareja. El cliente no puede escoger otras ciudades/modalidades durante este piloto.

## Contratos funcionales propuestos

- `requestEmailCode({ email })`: normaliza y valida el correo; solicita OTP; devuelve un mensaje neutral que no confirma si existe una cuenta.
- `verifyEmailCode({ email, token })`: valida formato, verifica OTP en servidor y establece cookies de sesión seguras.
- `getSessionUser()`: obtiene el usuario mediante el cliente SSR y valida la sesión en servidor.
- `logout()`: revoca la sesión y elimina cookies.
- `requireAuthenticatedUser()`: helper interno para server functions protegidas; no confía en identificadores de usuario enviados por el cliente.

Los nombres son contratos de diseño; todavía no están implementados en la aplicación Lovable.

## Pruebas obligatorias antes de integrar

### Unitarias
- Correo inválido, espacios y normalización.
- Código vacío, demasiado corto, demasiado largo y caracteres no permitidos.
- Respuesta neutral al solicitar OTP.
- Propagación segura de errores sin filtrar tokens ni secretos.

### SSR y cookies
- Solicitud OTP y verificación desde navegador real.
- Cookie de sesión con atributos seguros apropiados al entorno (HttpOnly cuando corresponda, Secure en HTTPS, SameSite y Path).
- Renovación/expiración de sesión.
- Cierre de sesión y rechazo posterior de rutas protegidas.
- Ausencia de tokens de sesión en localStorage/sessionStorage y en logs.

### Autorización y flujo
- Usuario no autenticado no puede leer ni modificar perfiles.
- Usuario A no puede leer/modificar el perfil de B.
- OTP no marca el teléfono como verificado.
- El usuario no puede cambiar ciudad ni objetivo del piloto.
- El administrador técnico no obtiene acceso a perfiles ni cola de moderación.
- Solo el Director autorizado puede realizar la verificación telefónica manual y moderar terceros.

## Secuencia de implementación

1. Obtener el manifiesto y lockfile reales del proyecto Lovable y fijar versiones compatibles de TanStack Start, Supabase JS y SSR.
2. Confirmar la API vigente de cookies del servidor TanStack Start y compatibilidad de `@supabase/ssr`; no asumir ejemplos de otras versiones.
3. Implementar los clientes browser/server en una rama aislada.
4. Implementar server functions OTP, sesión y logout.
5. Añadir pruebas unitarias y pruebas de integración SSR con Supabase de prueba, nunca con datos reales.
6. Añadir rutas nuevas sin alterar portada, registro demostrativo, condiciones, convivencia/seguridad ni privacidad.
7. Ejecutar typecheck, build, pruebas y revisión de seguridad.
8. Comparar el esquema real de Supabase activo en modo lectura; preparar una migración compatible solo después de conocer el estado real.
9. Presentar evidencia y solicitar autorización separada antes de fusionar, aplicar migraciones activas o publicar.

## Bloqueos explícitos

- No se dispone todavía de una verificación completa de privilegios/ACL, políticas, triggers, funciones y secuencia de migraciones de Supabase activo.
- No hay Director designado y probado.
- No hay prueba end-to-end del flujo real.
- No se ha confirmado la configuración de proveedor, plantilla, límites ni entrega de OTP.
- Los documentos legales deben aprobarse y versionarse antes de aceptar consentimientos reales.

## Criterio de salida

Este trabajo solo podrá llamarse listo cuando el flujo OTP, las cookies SSR, las pruebas de aislamiento A/B, la autorización Director/administrador, la revisión legal y la integración completa estén demostrados con evidencia reproducible. No equivale a lanzamiento público.


## Anexo — verificación del proyecto Lovable (29-11-2026)

Lectura realizada en modo solo lectura sobre el commit Lovable `d6f11d5711d56d64bed1e6c2a8eeb642135e730a`. No se editaron archivos del proyecto.

### Versiones confirmadas en `package.json`

- `@tanstack/react-start`: `1.168.60` (fijada).
- `@tanstack/react-router`: `1.170.41` (fijada).
- `@tanstack/router-plugin`: `1.168.42` (fijada).
- `react`: `^19.2.0`.
- `zod`: `^3.25.76`.
- `nitro`: `3.0.260603-beta`.
- Gestor y lockfile: Bun, `bun.lock`.
- `@supabase/supabase-js` y `@supabase/ssr`: no están declarados en dependencias.

### Comprobaciones del código

- `src/start.ts` ya registra `createStart`, middleware de errores y `createCsrfMiddleware` para server functions. La protección CSRF existente debe conservarse.
- `src/server.ts` es el adaptador de entrada SSR y normaliza errores; no implementa autenticación.
- `src/router.tsx` crea el router y no contiene guardas de sesión.
- Búsqueda literal en el árbol del proyecto: no hay uso de `createServerFn`, cliente Supabase, ni utilidades `getCookie`/`setCookie` en código ejecutable. Las coincidencias de `createServerFn`/Supabase son documentación o pruebas que verifican su ausencia.
- `src/lib/registro.ts` mantiene el esquema demostrativo actual y contempla las tres modalidades. No se modifica para el piloto; la nueva ruta debe restringir en servidor a Bogotá y Buscar pareja.

### Decisión técnica tras la verificación

No añadir todavía una versión arbitraria de `@supabase/ssr` ni copiar el módulo OTP portable. Antes de escribir el adaptador de cookies hay que contrastar la API exacta de TanStack Start `1.168.60` y la compatibilidad de versiones de Supabase SSR con este runtime Nitro. La primera implementación debe ser pequeña y aislada: cliente de servidor, cliente de navegador si realmente se necesita, y pruebas de cookies/sesión. Mantener sin cambios `src/start.ts`, `src/server.ts`, `src/router.tsx` salvo modificaciones justificadas por pruebas.

### Estado después de esta revisión

- Proyecto original: sin cambios.
- Base de datos Lovable: sin consultas ni escrituras en esta revisión.
- Publicación: sigue despublicado.
- Siguiente paso técnico: validar compatibilidad de paquetes y API de cookies en una rama de trabajo aislada; después implementar OTP SSR y pruebas, sin fusionar ni desplegar.


## Anexo — contraste con documentación oficial (29-11-2026)

Se contrastó el diseño con la guía oficial vigente de Supabase para TanStack Start y las guías de server functions/autenticación de TanStack.

- Supabase publica un quickstart específico para TanStack Start. Propone `@supabase/ssr` con `createServerClient`, leer cookies con `getCookies()`, escribirlas con `setCookie()`, y encapsular consultas del servidor en `createServerFn`. Esto confirma que la arquitectura propuesta corresponde al framework, no es una adaptación improvisada.
- TanStack indica expresamente que una guarda de ruta solo mejora la navegación: cada server function que accede a datos privados debe comprobar autenticación y autorización dentro del handler.
- TanStack documenta `createCsrfMiddleware` para server functions y, si existe `src/start.ts`, exige instalarlo explícitamente. El proyecto ya lo tiene; se conserva.
- La guía de TanStack recomienda cookies HttpOnly, Secure en producción, SameSite y Path; la guía de Supabase exige implementar correctamente `getAll` y `setAll` en el cliente SSR para evitar sesiones inestables.
- El quickstart de Supabase advierte que sus pasos son para poner una app en marcha, no una configuración lista para producción. Por eso no se copiará literalmente su ejemplo de consulta pública ni se relajarán las políticas RLS del piloto.

### Regla de implementación

El adaptador SSR se escribirá contra las APIs exportadas por las versiones fijadas en el lockfile del proyecto. El cliente Supabase se creará por petición, nunca como singleton global. Se probará la rotación de refresh tokens y la escritura de múltiples cookies sin reemplazar cabeceras Set-Cookie previas. Las server functions de OTP usarán validación Zod, respuestas neutras contra enumeración y limitación de intentos; las funciones de perfil/moderación verificarán el usuario y el rol en servidor y en PostgreSQL.

### Fuentes oficiales contrastadas

- Supabase, quickstart específico de TanStack Start: https://supabase.com/docs/guides/getting-started/quickstarts/tanstack
- Supabase, creación de clientes SSR: https://supabase.com/docs/guides/auth/server-side/creating-a-client
- TanStack Start, primitivas de autenticación del servidor: https://tanstack.com/start/latest/docs/framework/react/guide/authentication-server-primitives
- TanStack Start, server functions y CSRF: https://tanstack.com/start/latest/docs/framework/react/guide/server-functions


## Anexo — inventario de Supabase activo en solo lectura (29-11-2026)

Se consultaron únicamente catálogos del sistema mediante `SELECT` en el proyecto Lovable. No se leyeron filas de miembros, no se insertó, actualizó ni eliminó información y no se ejecutó DDL.

### Esquema observado

- Tablas públicas: `profiles`, `profile_interests`, `profile_goals`, `consent_documents`, `user_consents`.
- Tablas internas: `private.user_roles`, `private.audit_log`.
- Las siete tablas anteriores reportaron RLS habilitada. Ninguna reportó `FORCE ROW LEVEL SECURITY`.
- En las tablas públicas se observaron políticas de lectura propia, escritura propia y acceso público de solo lectura a documentos de consentimiento. Las funciones públicas de revisión están limitadas a `authenticated`.
- El perfil tiene ciudad por defecto Bogotá y el objetivo de base de datos está restringido al valor `pareja`, consistente con el piloto.
- Se observaron los enums de estados, tipos de consentimiento, roles privilegiados y métodos de verificación esperados.
- Se observaron funciones `SECURITY DEFINER` de revisión/moderación con `search_path` vacío y disparadores de protección/auditoría sobre perfiles.

### Hallazgo para endurecimiento

La inspección de privilegios reportó `EXECUTE` efectivo para `anon` en las funciones internas `private.audit_profile_status()` y `private.guard_profile_update()`. Son funciones de disparador, no funciones de negocio invocables normalmente; además, la migración base revoca el uso del esquema `private` a `anon`. Por tanto, esto no demuestra por sí solo una ruta explotable. Aun así, el principio de mínimo privilegio exige revocar explícitamente `EXECUTE` de `PUBLIC`, `anon` y `authenticated` sobre ambas funciones de disparador, dejando la ejecución ligada a sus triggers. Antes de preparar una migración correctiva se debe confirmar el ACL efectivo y probar que los triggers siguen funcionando después de la revocación.

### Límite de esta revisión

El servicio de consultas de Lovable alcanzó su límite temporal de acciones de base de datos durante las consultas adicionales de detalle. Por ello quedaron pendientes la lectura de definiciones/ACL exactos desde el catálogo activo, el privilegio `USAGE` del esquema y la revisión de triggers/funciones adicionales. No se debe presentar este inventario como auditoría exhaustiva ni aplicar cambios hasta completar esas comprobaciones.

### Acción segura siguiente

Cuando vuelva a estar disponible la consulta de catálogos, completar solo lectura: privilegios del esquema `private`, ACL de funciones y tablas, definiciones de funciones, políticas internas, triggers, extensiones, migraciones y configuración de Auth/OTP. Después comparar con las 11 migraciones versionadas y proponer cualquier ajuste como migración nueva, reversible y probada en PostgreSQL aislado antes de solicitar autorización para producción.

## Anexo — auditoría de las 11 migraciones y cobertura de pruebas (29-11-2026)

Se leyeron en GitHub las 11 migraciones completas y el archivo supabase/tests/security_integration.sql, además de los dos workflows de CI. Esta revisión fue estática; no ejecutó SQL ni modificó la base activa.

### Lo que sí queda respaldado por el código y las pruebas

- La secuencia versionada 0001–0011 aplica de forma ordenada el esquema, RLS, endurecimiento de perfiles, retiro de consentimientos, congelamiento de intereses/objetivos y privilegios por columna.
- La prueba de integración crea usuarios ficticios en PostgreSQL aislado, aplica las migraciones en orden y verifica aislamiento A/B, bloqueo de cambios mientras el perfil está pendiente, protección de estados, cola del Director, verificación telefónica manual, auto-moderación bloqueada, limitaciones del administrador técnico y retiro de consentimiento.
- La prueba también comprueba que un perfil aprobado vuelve a pendiente cuando el titular modifica datos personales.
- CI separa typecheck/pruebas de aplicación y prueba SQL en PostgreSQL 16. La base usada por ese workflow es desechable; no es el proyecto Supabase activo.

### Hallazgo funcional que debe resolverse antes de consentimientos reales

La tabla consent_documents contiene tipo, version, sha256 y vigente_desde, pero el esquema inspeccionado no define fecha de fin, estado de retiro ni una regla única para identificar la versión vigente de cada tipo. Las funciones crear_perfil, enviar_revision y resolver_revision comprueban que existan cuatro tipos distintos con vigente_desde <= now(); no comprueban que cada documento sea la última versión aprobada por el negocio.

Consecuencia: si se conserva una versión anterior con fecha de inicio pasada, el sistema puede aceptar esa versión aunque ya se haya publicado otra más reciente. Antes de recopilar aceptaciones reales, definir una regla inequívoca de versión vigente (por ejemplo, vigencia con intervalo/estado y restricción para que haya una sola versión activa por tipo), actualizar las tres validaciones y añadir pruebas de rechazo de versiones retiradas/obsoletas. No se deben inventar ni cargar textos legales para resolverlo.

### Otros pendientes identificados

1. **Provisionamiento del Director:** 0001 deja los roles sin semillas y comenta que el primer Director debe crearse mediante operación SQL controlada después de verificar identidad. Falta documentar y ensayar el procedimiento de alta, MFA, recuperación y auditoría sin exponer credenciales ni permitir autoasignación.
2. **Bitácora:** hoy se registra cambio de estado y verificación telefónica. No se encontró cobertura equivalente para cambios de datos personales, retiros de consentimiento ni eventos de seguridad. Definir qué eventos y metadatos deben auditarse, evitando guardar datos sensibles innecesarios.
3. **Pruebas de privilegios:** la integración no verifica de forma exhaustiva el acceso anon a todas las RPC, el acceso directo a private.user_roles/private.audit_log, las ACL de funciones de disparador, ni la inmutabilidad de la bitácora. Deben añadirse pruebas específicas tras confirmar ACL y comportamiento en PostgreSQL.
4. **OTP y sesión web:** no existen pruebas de entrega/verificación OTP, cookies SSR, renovación de sesión, logout, limitación de intentos o ausencia de tokens en almacenamiento/logs. Es una fase separada todavía no implementada.
5. **Retiro de consentimiento:** la operación está probada para retiro único y bloqueo de reactivación; falta definir la experiencia y el efecto de retirar un consentimiento obligatorio sobre un perfil ya aprobado (suspensión, baja o bloqueo de acceso) y probar la regla acordada.
6. **Estado de baja solicitada:** existe el valor baja_solicitada en el enum, pero no se encontró en estas migraciones un flujo funcional completo que lo solicite, tramite y cierre. No habilitar esa opción en interfaz hasta definir su tratamiento.

### Resultado de la auditoría estática

- **Aprobable como base de pruebas aisladas:** sí, con el alcance descrito y sin confundirlo con producción.
- **Aprobable para recibir perfiles/consentimientos reales:** todavía no.
- **Aprobable para publicar el piloto:** todavía no; falta autenticación OTP SSR, pruebas de sesión, definición de documentos legales vigentes, provisionamiento del Director, cobertura de auditoría y comparación exhaustiva con el esquema activo.

### Siguiente trabajo seguro

Preparar una propuesta técnica aditiva para versionado/vigencia de documentos y ampliar pruebas de ACL/auditoría en PostgreSQL aislado. Mantenerla en esta rama de diseño. No aplicar migraciones al Supabase activo, no fusionar PR #6 y no publicar sin revisión y autorización separadas.
