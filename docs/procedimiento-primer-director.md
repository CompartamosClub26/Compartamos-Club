# Procedimiento propuesto — primer Director de Compartamos Club

Fecha: 29-11-2026  
Estado: procedimiento de diseño; requiere validación contra la configuración real de Supabase antes de ejecutarse.

## Propósito y límite

Establecer una primera cuenta Director sin permitir autoasignación de privilegios, sin exponer credenciales y sin entregar facultades de moderación al administrador técnico. Este documento no crea usuarios, no asigna roles y no cambia la base activa.

## Principios obligatorios

1. **Identidad verificada antes del privilegio.** La persona que recibirá el rol debe ser identificada por el responsable legítimo del proyecto mediante un canal independiente del correo de invitación. No se debe confiar únicamente en que alguien controle una dirección de correo.
2. **Separación de funciones.** El alta de la cuenta Auth y la concesión del rol Director son pasos separados. Siempre que sea operativamente posible, dos personas autorizan la concesión: responsable del proyecto y segundo revisor designado. Si al inicio no existe una segunda persona, se documenta la excepción y se exige revisión posterior.
3. **Sin autoasignación.** Ningún formulario, RPC público, función ejecutable por anon/authenticated ni flujo de registro puede permitir que una persona se conceda director o cambie su propio rol.
4. **Mínimo privilegio.** El rol admin_tecnico no puede asignar, retirar, transferir ni suplantar el rol Director. Tampoco obtiene acceso a perfiles privados ni a la cola de moderación.
5. **Trazabilidad.** Toda concesión, revocación o cambio de Director deja un registro de auditoría con actor, objetivo, fecha, motivo y autorización, sin guardar contraseñas, tokens ni datos de autenticación.
6. **No compartir cuentas.** Cada persona usa su propia identidad y sesión. No se crean cuentas genéricas como “administrador” o “soporte”.

## Procedimiento de alta (solo después de aprobarlo)

### A. Preparación y autorización

- Confirmar quién es el responsable legal/operativo de Compartamos Club y quién puede autorizar el primer Director.
- Registrar el nombre de la persona, correo que usará, método independiente de verificación de identidad, motivo, fecha y aprobadores.
- Confirmar que el correo y el dispositivo de recuperación están bajo control exclusivo de esa persona.
- Definir quién custodia el procedimiento de emergencia y cómo se recupera el acceso si el Director queda bloqueado.

### B. Crear la identidad de autenticación

- Crear/invitar la cuenta mediante el flujo administrativo oficial de Supabase Auth o el mecanismo que se haya validado para el proyecto.
- La cuenta comienza sin privilegios de Director.
- La persona completa la verificación de correo y configura su acceso individual.
- No enviar contraseñas temporales por correo o chat; preferir invitación/enlace de configuración con vencimiento y uso único, según las capacidades comprobadas del proveedor.
- No copiar claves service_role, secretos, tokens OTP ni enlaces privados a GitHub, documentos del proyecto o conversaciones.

### C. Verificar MFA y sesión

- Exigir MFA para la cuenta Director antes de habilitar tareas sensibles. La forma exacta de imponerlo debe verificarse en la configuración y versión vigente de Supabase Auth y en las políticas de autorización de la aplicación; no asumir que habilitar MFA en la interfaz equivale por sí solo a bloquear todas las acciones sensibles.
- Probar que las operaciones de moderación y administración sensible rechazan sesiones que no satisfacen el nivel de autenticación requerido.
- Probar cierre de sesión, expiración, renovación de sesión, pérdida del segundo factor y recuperación controlada.
- Mantener los secretos de recuperación fuera del repositorio y bajo custodia segura del titular.

### D. Conceder el rol

- Solo después de completar A, B y C, una persona autorizada ejecuta el procedimiento controlado de concesión del rol en el esquema privado.
- La operación se realiza desde un canal administrativo seguro, nunca desde el navegador del usuario ni desde una función pública.
- Verificar que el identificador de Auth corresponde exactamente a la identidad aprobada.
- Registrar quién concedió el rol, quién lo autorizó, a quién, cuándo y por qué.
- No incluir valores secretos ni credenciales en el registro.
- No habilitar una RPC pública para esta tarea. La concesión debe requerir privilegio administrativo fuera del alcance de los usuarios de la aplicación.

### E. Verificación posterior

Con una sesión Director recién creada, comprobar:
- acceso a la cola de moderación y solo a las funciones autorizadas;
- capacidad de aprobar/rechazar según reglas y motivo obligatorio;
- imposibilidad de ver o modificar credenciales y secretos;
- registro de auditoría de cada decisión;
- MFA y nivel de autenticación requerido para operaciones sensibles;
- aislamiento de los perfiles de otros usuarios conforme a las políticas aprobadas.

Con sesiones anon, miembro autenticado y admin_tecnico, comprobar:
- no pueden asignar ni alterar roles;
- no pueden invocar operaciones exclusivas del Director;
- el técnico no puede consultar datos privados ni la cola de moderación;
- no pueden escribir directamente en tablas privadas.

## Recuperación, revocación y transferencia

- Definir dos vías independientes de recuperación antes de abrir el piloto. La recuperación no puede consistir en una cuenta compartida ni en una función pública que cree un Director nuevo.
- Ante pérdida de acceso, verificar identidad por el procedimiento independiente y dejar evidencia de la autorización.
- Revocar inmediatamente sesiones y factores comprometidos según el procedimiento probado; después restaurar el acceso por el canal administrativo seguro.
- Una transferencia de titularidad requiere autorización expresa del responsable del proyecto, verificación de la nueva persona, concesión auditada y revocación auditada del rol anterior.
- No eliminar registros históricos de auditoría ni reutilizar la identidad anterior.

## Pruebas de seguridad que deben pasar

1. El registro público no permite establecer staff_role.
2. Un usuario autenticado no puede insertarse ni actualizarse en private.user_roles.
3. admin_tecnico no puede conceder, revocar o transferir el rol Director.
4. anon no puede ejecutar operaciones de moderación ni conceder roles.
5. Solo la identidad Director autorizada puede ejecutar las operaciones de moderación.
6. Una sesión sin el nivel MFA exigido no puede ejecutar acciones sensibles.
7. La concesión y revocación quedan auditadas y no pueden ser alteradas por usuarios de la aplicación.
8. La recuperación no crea un segundo Director inadvertido ni permite una escalada de privilegios.
9. No aparecen contraseñas, tokens ni secretos en logs, respuestas de error, repositorio o registros de auditoría.

## Condiciones para considerar el procedimiento listo

- Revisar el esquema y las funciones reales de private.user_roles.
- Confirmar los permisos efectivos de cada rol y las políticas RLS.
- Verificar la configuración real de MFA y el nivel de autenticación requerido para operaciones sensibles.
- Ensayar el procedimiento completo en un proyecto/entorno aislado, con cuentas ficticias.
- Documentar el responsable y el canal seguro de ejecución.
- Obtener autorización expresa antes de crear la cuenta o conceder el primer rol en el proyecto activo.

**Estado actual:** pendiente. El catálogo activo ya mostró la tabla privada de roles y que RLS está habilitado, pero falta completar la revisión de ACL, funciones, políticas y configuración Auth. No ejecutar el alta ni conceder el rol hasta cerrar esas verificaciones.
