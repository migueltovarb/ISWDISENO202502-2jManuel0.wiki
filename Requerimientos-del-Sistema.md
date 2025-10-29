## Descripción General
Este documento define los **requerimientos funcionales y no funcionales** del sistema **Plataforma de Voluntariado**, cuyo propósito es facilitar el registro, gestión y seguimiento de voluntarios y sus actividades dentro de una organización sin fines de lucro.



## Requerimientos Funcionales (RF)

Los requerimientos funcionales describen las funciones que el sistema **debe realizar** para cumplir con los objetivos del proyecto.

| ID | Requerimiento Funcional | Descripción |
|----|--------------------------|--------------|
| **RF01** | Registro de usuarios voluntarios | Permitir el registro de nuevos voluntarios con nombre, documento, correo, contraseña y habilidades. |
| **RF02** | Validación de correo electrónico | El sistema debe enviar un correo de verificación al registrarse para confirmar la cuenta. |
| **RF03** | Inicio de sesión y autenticación segura | Permitir a los usuarios iniciar sesión con sus credenciales verificadas y cifradas. |
| **RF04** | Recuperación de contraseña | Permitir recuperar el acceso mediante enlace de restablecimiento enviado por correo. |
| **RF05** | Gestión de voluntarios (Administrador) | El administrador puede crear, editar, eliminar o suspender cuentas de voluntarios. |
| **RF06** | Gestión de actividades | Permitir crear, editar y eliminar actividades con nombre, descripción, lugar, fecha, hora y cupo. |
| **RF07** | Inscripción en actividades | Los voluntarios pueden visualizar y unirse a actividades disponibles. |
| **RF08** | Confirmación de participación | El sistema debe solicitar confirmación del voluntario antes del evento. |
| **RF09** | Control de asistencia | El administrador puede marcar asistencia de los voluntarios en las actividades realizadas. |
| **RF10** | Historial de voluntariado | Guardar un registro de las actividades realizadas, fechas y horas de servicio. |
| **RF11** | Evaluación de actividades | Permitir a los voluntarios calificar las actividades o dejar comentarios. |
| **RF12** | Gestión de roles y permisos | Diferenciar permisos entre administrador, coordinador y voluntario. |
| **RF13** | Notificaciones automáticas | Enviar correos o alertas sobre nuevas actividades, recordatorios o cambios. |
| **RF14** | Notificaciones internas (in-app) | Mostrar notificaciones dentro del panel de usuario. |
| **RF15** | Gestión de categorías de actividades | Clasificar actividades por tipo (ambiental, social, educativo, etc.). |
| **RF16** | Búsqueda de actividades | Permitir filtrar actividades por palabra clave, categoría o fecha. |
| **RF17** | Calendario de actividades | Visualizar todas las actividades en un calendario interactivo. |
| **RF18** | Panel de administración | Mostrar métricas de voluntarios activos, actividades realizadas y horas totales. |
| **RF19** | Exportar reportes | Permitir exportar los reportes en formato PDF o Excel. |
| **RF20** | Gestión de comunicación | Enviar mensajes o correos directos desde la plataforma a los voluntarios. |
| **RF21** | Gestión de organizaciones asociadas | Permitir registrar varias ONG o grupos bajo un mismo sistema. |
| **RF22** | Multisesión controlada | Prevenir el acceso simultáneo desde múltiples dispositivos con la misma cuenta. |
| **RF23** | Gestión de perfil de voluntario | El usuario puede modificar sus datos personales, habilidades y foto de perfil. |
| **RF24** | Carga de documentos | Permitir subir documentos como certificados, hojas de vida o permisos. |
| **RF25** | Validación de datos obligatorios | El sistema debe validar los campos requeridos antes de guardar información. |
| **RF26** | Sistema de comentarios y feedback | Permitir al administrador recibir sugerencias o reclamos de los voluntarios. |
| **RF27** | Historial de notificaciones | Guardar y mostrar todas las notificaciones enviadas a cada usuario. |
| **RF28** | Auditoría del sistema | Registrar en logs todas las acciones críticas (inicio de sesión, cambios, eliminaciones). |
| **RF29** | Gestión de sesiones activas | Cerrar automáticamente sesiones inactivas tras un tiempo definido. |
| **RF30** | Integración con APIs externas | Permitir conectarse a APIs de correo, mapas (Google Maps), o redes sociales para difusión. |



## Requerimientos No Funcionales (RNF)

Los requerimientos no funcionales describen las **características de calidad** del sistema, como rendimiento, seguridad, usabilidad y mantenimiento.

| ID | Requerimiento No Funcional | Descripción |
|----|-----------------------------|--------------|
| **RNF01** | Usabilidad | La interfaz debe ser sencilla, clara y fácil de usar para usuarios sin conocimientos técnicos. |
| **RNF02** | Accesibilidad | Cumplir pautas de accesibilidad (WCAG 2.1) para personas con discapacidad visual o motora. |
| **RNF03** | Rendimiento | El sistema debe responder en menos de 3 segundos para operaciones comunes. |
| **RNF04** | Seguridad de datos | Las contraseñas deben almacenarse cifradas (bcrypt, JWT). |
| **RNF05** | Disponibilidad | La plataforma debe estar disponible el 99% del tiempo mensual. |
| **RNF06** | Escalabilidad | Permitir agregar nuevas funcionalidades sin reestructurar el código base. |
| **RNF07** | Compatibilidad | Debe funcionar correctamente en los principales navegadores (Chrome, Firefox, Edge, Safari). |
| **RNF08** | Mantenibilidad | El código debe estar documentado y seguir una arquitectura MVC o similar. |
| **RNF09** | Confiabilidad | El sistema debe recuperarse ante fallos menores sin pérdida de datos. |
| **RNF10** | Backup automático | Se deben realizar copias de seguridad automáticas de la base de datos cada 24 horas. |
| **RNF11** | Portabilidad | El sistema debe poder desplegarse fácilmente en servicios como Vercel, Render o AWS. |
| **RNF12** | Privacidad | Cumplir la Ley de Protección de Datos Personales (Ley 1581 de 2012 - Colombia). |
| **RNF13** | Auditabilidad | El sistema debe permitir rastrear cambios importantes mediante logs de auditoría. |
| **RNF14** | Escalabilidad horizontal | La arquitectura debe permitir balanceo de carga si la cantidad de usuarios crece. |
| **RNF15** | Integración continua (CI/CD) | El sistema debe soportar integración y despliegue continuo mediante GitHub Actions o similar. |
| **RNF16** | Respaldo en la nube | Los archivos subidos deben almacenarse en un servicio seguro (Cloudinary o AWS S3). |
| **RNF17** | Soporte multilenguaje (opcional) | El sistema debe poder traducirse fácilmente a otros idiomas. |
| **RNF18** | Tolerancia a fallos | El sistema debe seguir operativo ante fallos parciales en el backend o base de datos. |
| **RNF19** | Autenticación moderna | Implementar OAuth 2.0 o JWT para sesiones seguras. |
| **RNF20** | Pruebas automatizadas | El sistema debe tener tests unitarios y de integración con Jest o Mocha. |



## Notas Finales
Estos requerimientos servirán como base para el **diseño, desarrollo y validación** de la plataforma.  
Cada historia de usuario y módulo del sistema debe estar alineado con uno o más de estos requerimientos.