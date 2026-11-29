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
