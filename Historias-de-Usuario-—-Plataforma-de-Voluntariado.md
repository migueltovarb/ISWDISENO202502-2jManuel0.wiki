## Introducción
Las siguientes historias de usuario describen las funcionalidades esenciales de la *Plataforma de Voluntariado*, desde la perspectiva de los diferentes actores que interactúan con el sistema.  
Cada historia se formula utilizando el formato *Como / Quiero / Para*, y se complementa con criterios de aceptación claros que determinan cuándo la funcionalidad se considera completada correctamente.

# Historias de Usuario 

| **ID** | **Historia de Usuario** | **Criterios de Aceptación** |
|:------:|--------------------------|------------------------------|
| **HU-01** | Como voluntario, quiero registrarme en la plataforma para poder participar en actividades de voluntariado. | - Formulario con nombre, correo, contraseña, habilidades.<br>- Validar que el correo no esté registrado.<br>- Enviar correo de verificación.<br>- Asignar automáticamente rol “voluntario” al registrarse. |
| **HU-02** | Como voluntario, quiero iniciar sesión con mi correo y contraseña para acceder a mi perfil y actividades. | - Validar credenciales correctamente.<br>- Redirigir al panel principal.<br>- Mostrar error si las credenciales son inválidas.<br>- Cifrar contraseñas y usar autenticación segura. |
| **HU-03** | Como voluntario, quiero editar mis datos personales para mantener mi información actualizada. | - Permitir modificar y guardar datos.<br>- Validar campos obligatorios.<br>- Mostrar mensaje de confirmación.<br>- Aplicar validación de privacidad conforme a la Ley de Protección de Datos. |
| **HU-04** | Como administrador, quiero crear, editar y eliminar usuarios para mantener actualizada la base de datos. | - Solo accesible a administradores.<br>- Confirmar cada acción antes de ejecutarla.<br>- Registrar las acciones en el historial de cambios (trazabilidad). |
| **HU-05** | Como usuario, quiero recuperar mi contraseña para acceder nuevamente a mi cuenta. | - Enviar correo con enlace de recuperación.<br>- Validar token seguro.<br>- Permitir crear nueva contraseña. |
| **HU-06** | Como coordinador, quiero crear nuevas actividades con descripción, fecha y cupos para que los voluntarios puedan inscribirse. | - Campos: nombre, descripción, ubicación, fecha y cupos.<br>- Validar datos antes de guardar.<br>- Definir cupo máximo por actividad. |
| **HU-07** | Como voluntario, quiero ver la lista de actividades disponibles para elegir en cuál participar. | - Mostrar nombre, fecha, lugar y cupos.<br>- Permitir filtrar por tipo o fecha.<br>- Ocultar actividades sin cupos disponibles. |
| **HU-08** | Como voluntario, quiero inscribirme en una actividad para participar en ella. | - No permitir inscripción si el cupo está completo.<br>- Confirmar inscripción con mensaje o correo.<br>- Registrar fecha y hora de inscripción. |
| **HU-09** | Como voluntario, quiero cancelar mi inscripción para liberar mi cupo si no puedo asistir. | - Confirmar cancelación antes de procesarla.<br>- Permitir cancelar solo si faltan al menos 24 horas para la actividad.<br>- Actualizar cupos disponibles automáticamente. |
| **HU-10** | Como coordinador, quiero registrar asistencia de los voluntarios para llevar control de participación. | - Marcar asistencia manual o con código QR.<br>- Guardar registro en el historial de cada voluntario.<br>- Permitir comentarios adicionales. |
| **HU-11** | Como voluntario, quiero recibir notificaciones de nuevas actividades para mantenerme informado. | - Notificación automática al crear actividad.<br>- Permitir activar o desactivar notificaciones.<br>- Enviar correo y alerta en la plataforma. |
| **HU-12** | Como voluntario, quiero recibir recordatorios de mis actividades para no olvidar asistir. | - Enviar recordatorio 24 horas antes.<br>- Incluir nombre, lugar y hora de la actividad.<br>- Notificar también si hay cambios de horario. |
| **HU-13** | Como administrador o coordinador, quiero enviar comunicados a los voluntarios para mantener una comunicación efectiva. | - Permitir mensajes personalizados.<br>- Seleccionar destinatarios por rol o actividad.<br>- Guardar historial de mensajes enviados. |
| **HU-14** | Como voluntario, quiero ver el historial de mis actividades pasadas para llevar registro de mi participación. | - Mostrar lista de actividades completadas, fechas y horas.<br>- Mostrar evaluaciones y calificaciones dadas por el coordinador.<br>- Permitir descargar historial en PDF. |
| **HU-15** | Como voluntario, quiero subir evidencias de participación (fotos o documentos) para respaldar mi asistencia. | - Permitir carga de archivos JPG, PNG o PDF.<br>- Guardar enlace en la base de datos.<br>- Solo accesible tras finalizar la actividad. |
| **HU-16** | Como administrador, quiero exportar reportes de asistencia y participación para analizarlos fuera del sistema. | - Exportar en PDF o Excel.<br>- Incluir datos: nombre, actividad, horas, evaluación.<br>- Filtros por fecha o tipo de actividad. |
| **HU-17** | Como coordinador, quiero filtrar actividades por estado o fecha para una mejor organización. | - Mostrar actividades activas, finalizadas o próximas.<br>- Permitir filtros combinados.<br>- Guardar últimas preferencias del usuario. |
| **HU-18** | Como voluntario, quiero buscar actividades por palabra clave o ubicación para encontrar oportunidades fácilmente. | - Barra de búsqueda funcional.<br>- Filtro por nombre, lugar o tipo de actividad.<br>- Mostrar resultados actualizados en tiempo real. |
| **HU-19** | Como sistema, quiero evitar registros duplicados para mantener la integridad de los datos. | - Validar correo electrónico único.<br>- Notificar si el usuario ya está registrado.<br>- Impedir duplicados en la base de datos. |
| **HU-20** | Como voluntario, quiero ver mi informe individual para conocer mi nivel de participación. | - Mostrar total de horas, evaluaciones y actividades completadas.<br>- Permitir descargar en PDF. |
| **HU-21** | Como administrador, quiero visualizar estadísticas globales para monitorear el desempeño del voluntariado. | - Mostrar métricas: número de actividades, voluntarios activos, horas acumuladas.<br>- Permitir filtrar por mes o rango de fechas.<br>- Mostrar gráficos visuales. |
| **HU-22** | Como coordinador, quiero evaluar la participación de los voluntarios al finalizar cada actividad. | - Asignar calificación y comentario.<br>- Guardar evaluación en el historial del voluntario.<br>- Solo editable por el coordinador. |
| **HU-23** | Como usuario, quiero comunicarme con mi coordinador o grupo de voluntarios para resolver dudas o compartir información. | - Chat o bandeja de mensajes internos.<br>- Permitir responder, eliminar o archivar mensajes.<br>- Notificación al recibir nuevos mensajes. |
| **HU-24** | Como administrador, quiero configurar los parámetros del sistema para ajustar horarios, notificaciones y límites. | - Modificar valores desde un panel seguro.<br>- Aplicar cambios sin reiniciar el sistema.<br>- Restringir acceso a administradores. |
| **HU-25** | Como voluntario, quiero recibir confirmación de mi inscripción o cancelación por correo. | - Enviar correo de confirmación inmediata.<br>- Incluir nombre y fecha de la actividad.<br>- Guardar registro del envío. |
| **HU-26** | Como sistema, quiero enviar alertas si una actividad alcanza su cupo máximo. | - Generar notificación automática.<br>- Informar al coordinador responsable.<br>- Bloquear nuevas inscripciones. |
| **HU-27** | Como administrador, quiero asignar roles a los usuarios para controlar los niveles de acceso. | - Roles: voluntario, coordinador, administrador.<br>- Registrar cambios de roles.<br>- Notificar al usuario del cambio. |
| **HU-28** | Como sistema, quiero validar los permisos de cada rol para proteger las funciones críticas. | - Solo administradores pueden modificar datos sensibles.<br>- Validar acceso a módulos según el rol. |
| **HU-29** | Como administrador, quiero tener un registro de las acciones importantes para garantizar trazabilidad. | - Registrar inicio de sesión, edición, eliminación y creación de actividades.<br>- Generar reporte de auditoría. |
| **HU-30** | Como usuario, quiero que mi sesión se cierre automáticamente tras un tiempo de inactividad para proteger mi cuenta. | - Cierre automático tras tiempo definido.<br>- Requiere autenticación al volver. |
| **HU-31** | Como administrador, quiero generar copias de seguridad automáticas para proteger la información. | - Backup diario de la base de datos.<br>- Almacenamiento seguro en la nube.<br>- Notificación en caso de error. |
| **HU-32** | Como administrador, quiero registrar organizaciones para agrupar voluntarios y actividades bajo diferentes ONG. | - Crear, editar y eliminar organizaciones.<br>- Asociar voluntarios y actividades a una ONG.<br>- Mostrar listado de organizaciones registradas. |
| **HU-33** | Como administrador, quiero integrar la plataforma con APIs externas (correo, mapas o almacenamiento) para mejorar la experiencia de usuario. | - Conexión con Gmail API, Google Maps o Cloudinary.<br>- Validar claves de API antes de usarlas.<br>- Mostrar error en caso de fallo. |
| **HU-34** | Como sistema, quiero garantizar que los datos personales de los usuarios se almacenen de forma segura y cifrada. | - Cifrado de contraseñas y datos sensibles.<br>- Cumplimiento de la Ley de Protección de Datos.<br>- Acceso solo autorizado mediante roles. |
| **HU-35** | Como usuario, quiero acceder a la plataforma desde cualquier dispositivo para facilitar mi participación. | - Diseño responsive y adaptable a móviles.<br>- Interfaz funcional en navegadores y tablets. |


>  **Notas finales:**  
Estas 35 Historias de Usuario cubren todas las funciones esenciales del sistema, alineadas con los requisitos funcionales, no funcionales y las observaciones del profesor.




## Desarrollado por
**Juan Manuel Ordoñez Armero**  
Ingeniería de Software - UCC  
Proyecto: *Plataforma de Voluntariado*  
2025
