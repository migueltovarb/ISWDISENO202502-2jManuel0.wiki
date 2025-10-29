## Descripción General
Este documento define los **requerimientos funcionales y no funcionales** del sistema **Plataforma de Voluntariado**, cuyo propósito es facilitar el registro, gestión y seguimiento de voluntarios y sus actividades dentro de una organización sin fines de lucro.



## Requerimientos Funcionales (RF)

Los requerimientos funcionales describen las funciones que el sistema **debe realizar** para cumplir con los objetivos del proyecto.

| **ID** | **Requerimiento Funcional** | **Descripción** |
|:------:|:-----------------------------|:----------------|
| RF01 | Login de usuario | El sistema debe permitir el inicio de sesión para garantizar la seguridad y personalización del acceso. |
| RF02 | Roles de usuario | Deben existir roles (administrador, coordinador y voluntario), cada uno con permisos distintos. |
| RF03 | Registro de voluntarios | El voluntario podrá registrarse en la plataforma con sus datos personales. |
| RF04 | Actualización de perfil | El voluntario podrá modificar y actualizar su información personal. |
| RF05 | Inscripción a actividades | El voluntario podrá inscribirse en las actividades disponibles. |
| RF06 | Historial de participación | El voluntario podrá consultar su historial de participación en actividades. |
| RF07 | Certificados de participación | El voluntario podrá descargar certificados de sus actividades completadas. |
| RF08 | Creación de actividades | El coordinador podrá crear nuevas actividades con nombre, fecha, lugar y cupos. |
| RF09 | Modificación de actividades | El administrador o coordinador podrá editar o eliminar actividades existentes. |
| RF10 | Aprobación de inscripciones | El coordinador podrá aprobar o rechazar las inscripciones de voluntarios. |
| RF11 | Registro de asistencia | El coordinador podrá registrar la asistencia de los voluntarios en las actividades. |
| RF12 | Generación de reportes | El administrador o coordinador podrá generar reportes de participación. |
| RF13 | Notificaciones automáticas | Los voluntarios recibirán notificaciones sobre nuevas actividades y recordatorios. |
| RF14 | Cancelación de participación | El voluntario podrá cancelar su participación antes del inicio de la actividad. |
| RF15 | Subida de evidencias | El voluntario podrá subir fotos o documentos como evidencia de su participación. |
| RF16 | Control de cupos | Cada actividad tendrá un límite de participantes definido por el coordinador. |
| RF17 | Validación de inscripciones | El sistema impedirá nuevas inscripciones una vez se alcance el cupo máximo. |
| RF18 | Confirmación de asistencia | Se incluirá un mecanismo digital o manual para verificar asistencia. |
| RF19 | Evaluación de voluntarios | El coordinador podrá calificar y comentar la participación de los voluntarios. |
| RF20 | Reporte individual | Los voluntarios podrán ver un informe con horas, evaluaciones y actividades completadas. |
| RF21 | Estadísticas globales | El administrador podrá visualizar estadísticas generales de participación. |
| RF22 | Comunicación interna | Los usuarios podrán comunicarse mediante un chat o bandeja de mensajes. |
| RF23 | Registro de evidencias | El sistema permitirá a los coordinadores registrar observaciones y notas adicionales. |
| RF24 | Autenticación segura | El sistema implementará un método de autenticación interna para todos los usuarios. |
| RF25 | Trazabilidad | El sistema registrará las acciones importantes para mantener un historial de auditoría. |



## Requerimientos No Funcionales (RNF)

Los requerimientos no funcionales describen las **características de calidad** del sistema, como rendimiento, seguridad, usabilidad y mantenimiento.

| **ID** | **Requerimiento No Funcional** | **Descripción** |
|:------:|:-------------------------------|:----------------|
| RNF01 | Seguridad de datos | Los datos personales deben ser protegidos mediante cifrado y protocolos seguros. |
| RNF02 | Cumplimiento legal | La información se gestionará conforme a la Ley de Protección de Datos Personales. |
| RNF03 | Usabilidad | La interfaz debe ser intuitiva, simple y accesible para todos los usuarios. |
| RNF04 | Compatibilidad multiplataforma | El sistema debe funcionar correctamente en dispositivos móviles, tabletas y computadoras. |
| RNF05 | Diseño responsive | La interfaz debe adaptarse automáticamente a distintos tamaños de pantalla. |
| RNF06 | Disponibilidad | El sistema debe tener una disponibilidad mínima del 95%. |
| RNF07 | Rendimiento | El tiempo de respuesta ante acciones del usuario no debe superar los 3 segundos. |
| RNF08 | Registro de actividad | El sistema debe guardar un log de todas las acciones realizadas por los usuarios. |
| RNF09 | Seguridad de la base de datos | La información debe almacenarse en una base de datos protegida y optimizada. |
| RNF10 | Integración con APIs | El sistema debe poder conectarse con servicios externos (correo, mapas, almacenamiento). |
| RNF11 | Escalabilidad | La arquitectura debe permitir el crecimiento sin afectar el rendimiento. |
| RNF12 | Mantenibilidad | El código fuente debe estar documentado y estructurado para facilitar futuras mejoras. |

## Notas Finales
Estos requerimientos servirán como base para el **diseño, desarrollo y validación** de la plataforma.  
Cada historia de usuario y módulo del sistema debe estar alineado con uno o más de estos requerimientos.