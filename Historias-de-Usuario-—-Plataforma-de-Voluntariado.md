## Introducción
Las siguientes historias de usuario describen las funcionalidades esenciales de la *Plataforma de Voluntariado*, desde la perspectiva de los diferentes actores que interactúan con el sistema.  
Cada historia se formula utilizando el formato *Como / Quiero / Para*, y se complementa con criterios de aceptación claros que determinan cuándo la funcionalidad se considera completada correctamente.



## Historias de Usuario

| **IDENTIFICACIÓN** | **Historia de usuario** | **Criterios de Aceptación** |
|--------------------|--------------------------|------------------------------|
| **HU-01** | **Como voluntario**, quiero registrarme en la plataforma **para poder participar en actividades de voluntariado.** | - Se debe mostrar un formulario con campos obligatorios (nombre, correo, contraseña, habilidades). <br> - Validar que el correo no esté registrado. <br> - Enviar correo de verificación al registrarse. |
| **HU-02** | **Como voluntario**, quiero iniciar sesión con mi correo y contraseña **para acceder a mi perfil y actividades.** | - Validar credenciales correctamente. <br> - Redirigir al panel principal. <br> - Mostrar error si las credenciales son inválidas. |
| **HU-03** | **Como voluntario**, quiero editar mis datos personales **para mantener mi información actualizada.** | - Permitir modificar y guardar datos. <br> - Validar campos obligatorios. <br> - Mostrar mensaje de confirmación. |
| **HU-04** | **Como administrador**, quiero crear, editar y eliminar usuarios **para mantener actualizada la base de datos.** | - Solo accesible a administradores. <br> - Confirmar cada acción antes de ejecutarla. |
| **HU-05** | **Como usuario**, quiero recuperar mi contraseña **para acceder nuevamente a mi cuenta.** | - Enviar correo con enlace de recuperación. <br> - Validar token seguro. <br> - Permitir crear nueva contraseña. |
| **HU-06** | **Como administrador**, quiero crear nuevas actividades con descripción, fecha y cupos **para que los voluntarios puedan inscribirse.** | - Campos: nombre, descripción, ubicación, fecha y cupos. <br> - Validar datos antes de guardar. |
| **HU-07** | **Como voluntario**, quiero ver la lista de actividades disponibles **para elegir en cuál participar.** | - Mostrar nombre, fecha, lugar y cupos. <br> - Permitir filtrar por tipo o fecha. |
| **HU-08** | **Como voluntario**, quiero inscribirme en una actividad **para participar en ella.** | - No permitir inscripción si no hay cupos. <br> - Confirmar inscripción con mensaje o correo. |
| **HU-09** | **Como voluntario**, quiero cancelar mi inscripción **para liberar mi cupo si no puedo asistir.** | - Confirmar la cancelación. <br> - Actualizar cupos disponibles. |
| **HU-10** | **Como coordinador**, quiero registrar asistencia de los voluntarios **para llevar control de participación.** | - Marcar asistencia manual o con QR. <br> - Guardar registro en el historial. |
| **HU-11** | **Como voluntario**, quiero recibir notificaciones de nuevas actividades **para mantenerme informado.** | - Notificación automática al crear actividad. <br> - Opción para activar o desactivar notificaciones. |
| **HU-12** | **Como voluntario**, quiero recibir recordatorios de mis actividades **para no olvidar asistir.** | - Enviar recordatorio 24 horas antes. <br> - Incluir detalles del evento. |
| **HU-13** | **Como administrador**, quiero enviar comunicados a los voluntarios **para mantener una comunicación efectiva.** | - Permitir mensajes personalizados. <br> - Seleccionar destinatarios por rol. <br> - Guardar historial de mensajes. 
| **HU-14** | **Como voluntario**, quiero ver el historial de mis actividades pasadas **para llevar registro de mi participación.** | - Mostrar lista de actividades completadas. <br> - Permitir exportar historial. |
| **HU-16** | **Como administrador**, quiero exportar reportes de asistencia y participación **para analizarlos fuera del sistema.** | - Exportar en PDF o Excel. <br> - Filtros por fecha o tipo de actividad. |
| **HU-20** | **Como voluntario**, quiero ver mi informe individual **para conocer mi nivel de participación.** | - Mostrar total de horas y actividades. <br> - Permitir descargar informe en PDF. |
| **HU-21** | **Como administrador**, quiero visualizar estadísticas globales **para monitorear el desempeño del voluntariado.** | - Mostrar métricas de voluntarios, actividades y horas. <br> - Permitir filtrar por mes. |
| **HU-27** | **Como administrador**, quiero asignar roles a los usuarios **para controlar los niveles de acceso.** | - Roles: voluntario, coordinador, administrador. <br> - Registrar cambios de roles. |
| **HU-28** | **Como sistema**, quiero validar los permisos de cada rol **para proteger las funciones críticas.** | - Solo administradores pueden modificar datos sensibles. |
| **HU-29** | **Como administrador**, quiero tener un registro de las acciones importantes **para garantizar trazabilidad.** | - Registrar inicio de sesión, edición y eliminación de actividades. |
| **HU-30** | **Como usuario**, quiero que mi sesión se cierre automáticamente tras un tiempo de inactividad **para proteger mi cuenta.** | - Cierre automático tras tiempo definido. <br> - Requiere autenticación al volver. |
| **HU-31** | **Como administrador**, quiero generar copias de seguridad automáticas **para proteger la información.** | - Backup diario de la base de datos. <br> - Almacenamiento en la nube. <br> - Notificación ante errores. |
| **HU-32** | **Como administrador**, quiero registrar organizaciones **para agrupar voluntarios y actividades bajo diferentes ONG.** | - Permitir crear, editar y eliminar organizaciones. <br> - Asociar voluntarios y actividades a una ONG. <br> - Mostrar listado de organizaciones registradas. |
| **HU-33** | **Como administrador**, quiero integrar la plataforma con APIs externas (correo, mapas o redes sociales) **para mejorar la experiencia de usuario y automatizar procesos.** | - Conexión con Google Maps, Gmail API o Cloudinary. <br> - Validar claves de API antes de usarlas. <br> - Mostrar notificación en caso de error de conexión. |


## Desarrollado por
**Juan Manuel Ordoñez Armero**  
Ingeniería de Software - UCC  
Proyecto: *Plataforma de Voluntariado*  
2025
