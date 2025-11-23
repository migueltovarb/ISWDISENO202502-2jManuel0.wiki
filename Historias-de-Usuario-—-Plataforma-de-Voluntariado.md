## Introducción
Las siguientes historias de usuario describen las funcionalidades esenciales de la *Plataforma de Voluntariado*, desde la perspectiva de los diferentes actores que interactúan con el sistema.  
Cada historia se formula utilizando el formato *Como / Quiero / Para*, y se complementa con criterios de aceptación claros que determinan cuándo la funcionalidad se considera completada correctamente.

# Historias de Usuario 

| **ID** | **Historia de Usuario** | **Criterios de Aceptación** |
|:------:|--------------------------|------------------------------|
| **HU-01** | Como voluntario, quiero registrarme en la plataforma para poder participar en actividades de voluntariado. | - Formulario con nombre, correo, contraseña, habilidades.<br>- Validar que el correo no esté registrado.<br>- Enviar correo de verificación.<br>- Asignar automáticamente rol “voluntario” al registrarse. |
-----------------------------------------------------
|                 REGISTRO DE VOLUNTARIO            |
-----------------------------------------------------
| Nombre:           [__________________________]    |
| Correo:           [__________________________]    |
| Contraseña:       [__________________________]    |
| Habilidades:      [__________________________]    |
|                                                     |
|         |
|                                                     |
|                 [   REGISTRARME   ]                 |
-----------------------------------------------------
| ¿Ya tienes cuenta?  [ Iniciar sesión ]              |
-----------------------------------------------------


| **HU-02** | Como voluntario, quiero iniciar sesión con mi correo y contraseña para acceder a mi perfil y actividades. | - Validar credenciales correctamente.<br>- Redirigir al panel principal.<br>- Mostrar error si las credenciales son inválidas.<br>- Cifrar contraseñas y usar autenticación segura. |
-----------------------------------------------------
|                     INICIAR SESIÓN                  |
-----------------------------------------------------
| Correo:           [______________________]          |
| Contraseña:       [______________________]          |
|                                                     |
|        [  INGRESAR  ]                               |
-----------------------------------------------------
|                                                     |
| ¿No tienes cuenta?        [ Registrarme ]           |
-----------------------------------------------------


| **HU-03** | Como voluntario, quiero editar mis datos personales para mantener mi información actualizada. | - Permitir modificar y guardar datos.<br>- Validar campos obligatorios.<br>- Mostrar mensaje de confirmación.<br>- Aplicar validación de privacidad conforme a la Ley de Protección de Datos. |
-----------------------------------------------------
|                 EDITAR PERFIL                      |
-----------------------------------------------------
| Nombre:           [__________________________]     |
| Correo:           [juan@mail.com] (no editable)    |
| Teléfono:         [__________________________]     |
| Habilidades:      [__________________________]     |
| Ciudad:           [__________________________]     |
-----------------------------------------------------
|          [  GUARDAR CAMBIOS  ]                     |
-----------------------------------------------------

| **HU-04** | Como administrador, quiero crear, editar y eliminar usuarios para mantener actualizada la base de datos. | - Solo accesible a administradores.<br>- Confirmar cada acción antes de ejecutarla.<br>- Registrar las acciones en el historial de cambios (trazabilidad). |
--------------------------------------------------------------
|                  ADMINISTRACIÓN DE USUARIOS                 |
--------------------------------------------------------------
| Buscar: [_____________________] (lupa)                      |
--------------------------------------------------------------
|  NOMBRE       | CORREO             | ROL      | ACCIONES    |
--------------------------------------------------------------
|  Juan Pérez   | juan@mail.com      | Volunt.  | Edit | X     |
|  Ana Gómez    | ana@mail.com       | Coord.   | Edit | X     |
--------------------------------------------------------------
|                        [  CREAR USUARIO  ]                  |
--------------------------------------------------------------





| **HU-05** | Como usuario, quiero recuperar mi contraseña para acceder nuevamente a mi cuenta. | - Enviar correo con enlace de recuperación.<br>- Validar token seguro.<br>- Permitir crear nueva contraseña. |


-----------------------------------------------------
|              RECUPERAR CONTRASEÑA                 |
-----------------------------------------------------
| Ingresa tu correo: [________________________]     |
|                                                     |
|           [   ENVIAR ENLACE   ]                     |
-----------------------------------------------------

-----------------------------------------------------
|             NUEVA CONTRASEÑA                       |
-----------------------------------------------------
| Nueva contraseña:        [___________________]     |
| Confirmar contraseña:    [___________________]     |
-----------------------------------------------------
|         [   GUARDAR   ]                             |
-----------------------------------------------------


| **HU-06** | Como coordinador, quiero crear nuevas actividades con descripción, fecha y cupos para que los voluntarios puedan inscribirse. | - Campos: nombre, descripción, ubicación, fecha y cupos.<br>- Validar datos antes de guardar.<br>- Definir cupo máximo por actividad. |

--------------------------------------------------------------
|                    CREAR ACTIVIDAD                         |
--------------------------------------------------------------
| Nombre:              [_______________________________]     |
| Descripción:         [_______________________________]     |
| Ubicación:           [_______________________________]     |
| Fecha:               [  ____/____/______  ]                |
| Cupos:               [___]                                 |
--------------------------------------------------------------
|                    [   GUARDAR ACTIVIDAD   ]               |
--------------------------------------------------------------





| **HU-07** | Como voluntario, quiero ver la lista de actividades disponibles para elegir en cuál participar. | - Mostrar nombre, fecha, lugar y cupos.<br>- Permitir filtrar por tipo o fecha.<br>- Ocultar actividades sin cupos disponibles. |
--------------------------------------------------------------
|                     ACTIVIDADES DISPONIBLES                |
--------------------------------------------------------------
| Filtros:  Fecha [____]  | Tipo [____]  | (Botón Filtrar)  |
--------------------------------------------------------------
|  ● Recolección de Ropa                 (Cupos: 10/20)      |
|     Lugar: Centro Pasto   Fecha: 12/02/2025               |
|     [ Ver detalles ]                                       |
--------------------------------------------------------------
|  ● Jornada Ambiental                      (Cupos: 0/15)    |
|     Lugar: Plaza del Carnaval  Fecha: 15/02/2025           |
|     [ Sin cupos ]                                          |
--------------------------------------------------------------



| **HU-08** | Como voluntario, quiero inscribirme en una actividad para participar en ella. | - No permitir inscripción si el cupo está completo.<br>- Confirmar inscripción con mensaje o correo.<br>- Registrar fecha y hora de inscripción. |

--------------------------------------------------------------
|                    DETALLES DE ACTIVIDAD                   |
--------------------------------------------------------------
| Nombre: Jornada Ambiental                                  |
| Fecha: 15/02/2025                                          |
| Lugar: Plaza del Carnaval                                  |
| Cupos disponibles: 5                                       |
| Descripción: Limpieza de parque central.                   |
--------------------------------------------------------------
|                 [   INSCRIBIRME   ]                        |
--------------------------------------------------------------




| **HU-09** | Como voluntario, quiero cancelar mi inscripción para liberar mi cupo si no puedo asistir. | - Confirmar cancelación antes de procesarla.<br>- Permitir cancelar solo si faltan al menos 24 horas para la actividad.<br>- Actualizar cupos disponibles automáticamente. |
--------------------------------------------------------------
|                     MI INSCRIPCIÓN                         |
--------------------------------------------------------------
| Actividad: Jornada Ambiental                               |
| Fecha: 15/02/2025                                          |
| Estado: Inscrito                                           |
--------------------------------------------------------------
| ¿Deseas cancelar tu inscripción?                            |
| ( Solo si faltan > 24h )                                   |
--------------------------------------------------------------
|           [  CANCELAR INSCRIPCIÓN  ]                        |
--------------------------------------------------------------






| **HU-10** | Como coordinador, quiero registrar asistencia de los voluntarios para llevar control de participación. | - Marcar asistencia manual o con código QR.<br>- Guardar registro en el historial de cada voluntario.<br>- Permitir comentarios adicionales. |
--------------------------------------------------------------
|                  REGISTRO DE ASISTENCIA                    |
--------------------------------------------------------------
| Actividad: Jornada Ambiental                               |
| Fecha: 15/02/2025                                          |
--------------------------------------------------------------
|  Nombre del voluntario       | Asistió | Comentarios       |
--------------------------------------------------------------
|  Juan Pérez                   | [✓]     | [___________]     |
|  Ana López                    | [ ]     | [___________]     |
--------------------------------------------------------------
|                    [  GUARDAR REGISTRO  ]                  |
--------------------------------------------------------------
--------------------------------------------------------------
|            ESCANEAR CÓDIGO QR PARA ASISTENCIA             |
--------------------------------------------------------------
|  [  CUADRADO GRANDE PARA CÁMARA / QR  ]                   |
--------------------------------------------------------------





| **HU-11** | Como voluntario, quiero recibir notificaciones de nuevas actividades para mantenerme informado. | - Notificación automática al crear actividad.<br>- Permitir activar o desactivar notificaciones.<br>- Enviar correo y alerta en la plataforma. |
--------------------------------------------------------------
|                       NOTIFICACIONES                       |
--------------------------------------------------------------
| (✓) Recibir avisos de nuevas actividades                   |
| ( ) Recibir avisos por correo                              |
--------------------------------------------------------------
|  ● Nueva actividad: Jornada Ambiental                      |
|     Hace 2 horas                                            |
--------------------------------------------------------------
|  ● Cambio en horario: Recolección de alimentos             |
|     Ayer                                                    |
--------------------------------------------------------------



| **HU-12** | Como voluntario, quiero recibir recordatorios de mis actividades para no olvidar asistir. | - Enviar recordatorio 24 horas antes.<br>- Incluir nombre, lugar y hora de la actividad.<br>- Notificar también si hay cambios de horario. |

--------------------------------------------------------------
|                  RECORDATORIOS ACTIVOS                     |
--------------------------------------------------------------
| (✓) Enviar recordatorio 24 horas antes                     |
--------------------------------------------------------------
| Próximas actividades:                                      |
|  - Jornada Ambiental (15/02/2025, 9:00 AM)                 |
--------------------------------------------------------------





| **HU-13** | Como administrador o coordinador, quiero enviar comunicados a los voluntarios para mantener una comunicación efectiva. | - Permitir mensajes personalizados.<br>- Seleccionar destinatarios por rol o actividad.<br>- Guardar historial de mensajes enviados. |
--------------------------------------------------------------
|                       ENVIAR COMUNICADO                    |
--------------------------------------------------------------
| Destinatarios:                                             |
| [ Voluntarios ] [ Coordinadores ] [ Actividad específica ] |
| Mensaje:                                                   |
| [______________________________________________________]   |
--------------------------------------------------------------
|                 [   ENVIAR MENSAJE   ]                     |
--------------------------------------------------------------






| **HU-14** | Como voluntario, quiero ver el historial de mis actividades pasadas para llevar registro de mi participación. | - Mostrar lista de actividades completadas, fechas y horas.<br>- Mostrar evaluaciones y calificaciones dadas por el coordinador.<br>- Permitir descargar historial en PDF. |

--------------------------------------------------------------
|                   MI HISTORIAL DE ACTIVIDADES              |
--------------------------------------------------------------
| ● Jornada Ambiental – 15/02/2025                           |
|     Horas: 4   | Calificación: 5/5                         |
|     [ Ver detalles ]                                       |
--------------------------------------------------------------
| ● Recolección de Ropa – 05/12/2024                         |
|     Horas: 3   | Calificación: 4/5                         |
--------------------------------------------------------------
|                  [ DESCARGAR PDF ]                         |
--------------------------------------------------------------


| **HU-15** | Como voluntario, quiero subir evidencias de participación (fotos o documentos) para respaldar mi asistencia. | - Permitir carga de archivos JPG, PNG o PDF.<br>- Guardar enlace en la base de datos.<br>- Solo accesible tras finalizar la actividad. |
--------------------------------------------------------------
|                   SUBIR EVIDENCIAS                         |
--------------------------------------------------------------
| Actividad: Jornada Ambiental                               |
| Fecha: 15/02/2025                                          |
--------------------------------------------------------------
| Adjuntar archivo (JPG, PNG, PDF):                          |
| [  SELECCIONAR ARCHIVO  ]                                  |
--------------------------------------------------------------
|                   [   SUBIR EVIDENCIA   ]                  |
--------------------------------------------------------------

| **HU-16** | Como administrador, quiero exportar reportes de asistencia y participación para analizarlos fuera del sistema. | - Exportar en PDF o Excel.<br>- Incluir datos: nombre, actividad, horas, evaluación.<br>- Filtros por fecha o tipo de actividad. |
--------------------------------------------------------------
|                    EXPORTAR REPORTES                       |
--------------------------------------------------------------
| Filtros: Fecha [____]  Tipo [____]                         |
--------------------------------------------------------------
| Datos incluidos:                                           |
| (✓) Nombre voluntario                                      |
| (✓) Horas                                                  |
| (✓) Evaluaciones                                           |
--------------------------------------------------------------
| Exportar:   [ PDF ]   [ EXCEL ]                            |
--------------------------------------------------------------

| **HU-17** | Como coordinador, quiero filtrar actividades por estado o fecha para una mejor organización. | - Mostrar actividades activas, finalizadas o próximas.<br>- Permitir filtros combinados.<br>- Guardar últimas preferencias del usuario. |
--------------------------------------------------------------
|                   FILTROS DE ACTIVIDADES                   |
--------------------------------------------------------------
| Estado:  [ Activas ▾ ]                                     |
| Fecha:   [ ____ ]                                          |
| Tipo:    [ ____ ]                                          |
--------------------------------------------------------------
|                [  APLICAR FILTROS  ]                       |
--------------------------------------------------------------
| Lista filtrada…                                            |
--------------------------------------------------------------



| **HU-18** | Como voluntario, quiero buscar actividades por palabra clave o ubicación para encontrar oportunidades fácilmente. | - Barra de búsqueda funcional.<br>- Filtro por nombre, lugar o tipo de actividad.<br>- Mostrar resultados actualizados en tiempo real. |
--------------------------------------------------------------
|                   BUSCAR ACTIVIDADES                       |
--------------------------------------------------------------
| Buscar: [ ____________________ ] (lupa)                    |
--------------------------------------------------------------
| Resultados:                                                |
| ● Jornada Ambiental – Pasto                                |
| ● Reforestación – Sandoná                                  |
--------------------------------------------------------------


| **HU-19** | Como sistema, quiero evitar registros duplicados para mantener la integridad de los datos. | - Validar correo electrónico único.<br>- Notificar si el usuario ya está registrado.<br>- Impedir duplicados en la base de datos. |

--------------------------------------------------------------
|                 REGISTRO DE VOLUNTARIO                     |
--------------------------------------------------------------
| Correo:  [ juan@gmail.com ]                                |
--------------------------------------------------------------
|   ⚠ Ya existe una cuenta con este correo.                  |
|     [  Iniciar sesión  ]                                   |
--------------------------------------------------------------



| **HU-20** | Como voluntario, quiero ver mi informe individual para conocer mi nivel de participación. | - Mostrar total de horas, evaluaciones y actividades completadas.<br>- Permitir descargar en PDF. |
--------------------------------------------------------------
|                   MI INFORME DE PARTICIPACIÓN              |
--------------------------------------------------------------
| Total de horas:  42                                        |
| Actividades completadas:  18                               |
| Promedio de evaluación:  4.8/5                             |
--------------------------------------------------------------
| Gráfico de barras / pastel (placeholder)                   |
| [   GRAFICO   ]                                            |
--------------------------------------------------------------
|                   [ DESCARGAR PDF ]                        |
--------------------------------------------------------------



| **HU-21** | Como administrador, quiero visualizar estadísticas globales para monitorear el desempeño del voluntariado. | - Mostrar métricas: número de actividades, voluntarios activos, horas acumuladas.<br>- Permitir filtrar por mes o rango de fechas.<br>- Mostrar gráficos visuales. |
--------------------------------------------------------------
|                  ESTADÍSTICAS GLOBALS                      |
--------------------------------------------------------------
| Filtros: Mes [____]   Rango de fechas [____ - ____]        |
--------------------------------------------------------------
| ● Total actividades: 54                                    |
| ● Voluntarios activos: 235                                |
| ● Horas acumuladas: 1780                                   |
--------------------------------------------------------------
| [   GRÁFICA 1   ]   [   GRÁFICA 2   ]   [   GRÁFICA 3   ] |
--------------------------------------------------------------


| **HU-22** | Como coordinador, quiero evaluar la participación de los voluntarios al finalizar cada actividad. | - Asignar calificación y comentario.<br>- Guardar evaluación en el historial del voluntario.<br>- Solo editable por el coordinador. |
--------------------------------------------------------------
|                   EVALUACIÓN DE VOLUNTARIO                 |
--------------------------------------------------------------
| Voluntario: Juan Pérez                                     |
| Actividad: Jornada Ambiental                               |
--------------------------------------------------------------
| Calificación (1–5):  [ ★★☆☆☆ ]                             |
| Comentario:                                                |
| [_____________________________________________]            |
--------------------------------------------------------------
|                   [  GUARDAR EVALUACIÓN ]                  |
--------------------------------------------------------------



| **HU-23** | Como usuario, quiero comunicarme con mi coordinador o grupo de voluntarios para resolver dudas o compartir información. | - Chat o bandeja de mensajes internos.<br>- Permitir responder, eliminar o archivar mensajes.<br>- Notificación al recibir nuevos mensajes. |
--------------------------------------------------------------
|                          MENSAJES                          |
--------------------------------------------------------------
| [ Lista de conversaciones ]   |   [ Chat seleccionado ]    |
| Juan Pérez                    | -------------------------- |
| Coordinador General           | | Hola Juan, recuerda…   | |
| Grupo Ambiental               | |                         | |
|                               | -------------------------- |
|                               | [ Escribe un mensaje... ] |
|                               | [      ENVIAR          ]  |
--------------------------------------------------------------



| **HU-24** | Como administrador, quiero configurar los parámetros del sistema para ajustar horarios, notificaciones y límites. | - Modificar valores desde un panel seguro.<br>- Aplicar cambios sin reiniciar el sistema.<br>- Restringir acceso a administradores. |


--------------------------------------------------------------
|                    CONFIGURACIÓN DEL SISTEMA               |
--------------------------------------------------------------
| Tiempo de sesión:        [ 30 min ▾ ]                      |
| Enviar notificaciones:   (✓) Sí     ( ) No                 |
| Cupo máximo por defecto: [___]                              |
| Horarios:                [__________________]               |
--------------------------------------------------------------
|                 [   GUARDAR CAMBIOS   ]                    |
--------------------------------------------------------------

| **HU-25** | Como voluntario, quiero recibir confirmación de mi inscripción o cancelación por correo. | - Enviar correo de confirmación inmediata.<br>- Incluir nombre y fecha de la actividad.<br>- Guardar registro del envío. |

--------------------------------------------------------------
|               INSCRIPCIÓN EXITOSA                          |
--------------------------------------------------------------
| Te has inscrito en: Jornada Ambiental                      |
| Fecha: 15/02/2025                                           |
| Se envió un correo de confirmación a: juan@gmail.com       |
--------------------------------------------------------------
|                 [   IR A MIS ACTIVIDADES   ]               |
--------------------------------------------------------------

--------------------------------------------------------------
|              CANCELACIÓN REGISTRADA                        |
--------------------------------------------------------------
| Cancelaste tu inscripción a: Jornada Ambiental             |
| Se envió un correo de notificación.                        |
--------------------------------------------------------------

| **HU-26** | Como sistema, quiero enviar alertas si una actividad alcanza su cupo máximo. | - Generar notificación automática.<br>- Informar al coordinador responsable.<br>- Bloquear nuevas inscripciones. |

--------------------------------------------------------------
|                      ALERTA DEL SISTEMA                    |
--------------------------------------------------------------
| La actividad "Jornada Ambiental" alcanzó su cupo máximo.   |
| Nuevas inscripciones han sido bloqueadas.                  |
--------------------------------------------------------------
|                 [   ENTENDIDO   ]                          |
--------------------------------------------------------------



| **HU-27** | Como administrador, quiero asignar roles a los usuarios para controlar los niveles de acceso. | - Roles: voluntario, coordinador, administrador.<br>- Registrar cambios de roles.<br>- Notificar al usuario del cambio. |
--------------------------------------------------------------
|                     ASIGNAR ROLES                          |
--------------------------------------------------------------
| Usuario:  [ Juan Pérez ▾ ]                                 |
| Rol actual: Voluntario                                     |
| Nuevo rol:  [ Administrador ▾ ]                            |
--------------------------------------------------------------
|         [   ACTUALIZAR ROL   ]                             |
--------------------------------------------------------------


| **HU-28** | Como sistema, quiero validar los permisos de cada rol para proteger las funciones críticas. | - Solo administradores pueden modificar datos sensibles.<br>- Validar acceso a módulos según el rol. |

--------------------------------------------------------------
|                     ACCESO DENEGADO                        |
--------------------------------------------------------------
| No tienes permiso para acceder a esta sección.             |
| Solo usuarios con rol: Administrador.                      |
--------------------------------------------------------------
|                 [   REGRESAR   ]                           |
--------------------------------------------------------------


| **HU-29** | Como administrador, quiero tener un registro de las acciones importantes para garantizar trazabilidad. | - Registrar inicio de sesión, edición, eliminación y creación de actividades.<br>- Generar reporte de auditoría. |
--------------------------------------------------------------
|                      AUDITORÍA DEL SISTEMA                 |
--------------------------------------------------------------
|  Usuario      | Acción               | Fecha / Hora         |
--------------------------------------------------------------
|  admin01      | Creó actividad       | 12/02/2025 14:33     |
|  coord02      | Editó usuario        | 12/02/2025 09:20     |
|  juan         | Inicio de sesión     | 11/02/2025 20:58     |
--------------------------------------------------------------
|              [ EXPORTAR PDF ]  [ EXPORTAR EXCEL ]          |
--------------------------------------------------------------


| **HU-30** | Como usuario, quiero que mi sesión se cierre automáticamente tras un tiempo de inactividad para proteger mi cuenta. | - Cierre automático tras tiempo definido.<br>- Requiere autenticación al volver. |
--------------------------------------------------------------
|                     SESIÓN EXPIRADA                        |
--------------------------------------------------------------
| Tu sesión ha sido cerrada por inactividad.                |
| Vuelve a iniciar sesión para continuar.                    |
--------------------------------------------------------------
|                [   INICIAR SESIÓN   ]                      |
--------------------------------------------------------------


| **HU-31** | Como administrador, quiero generar copias de seguridad automáticas para proteger la información. | - Backup diario de la base de datos.<br>- Almacenamiento seguro en la nube.<br>- Notificación en caso de error. |
--------------------------------------------------------------
|                  COPIAS DE SEGURIDAD                       |
--------------------------------------------------------------
| Estado del último backup:  ✔ Correcto                      |
| Fecha: 12/02/2025 – 03:30 AM                               |
--------------------------------------------------------------
| Próximo backup programado:  13/02/2025 – 03:30 AM          |
--------------------------------------------------------------
| ( ) Notificar fallos por correo                            |
--------------------------------------------------------------
|                  [   EJECUTAR BACKUP AHORA   ]             |
--------------------------------------------------------------

| **HU-32** | Como administrador, quiero registrar organizaciones para agrupar voluntarios y actividades bajo diferentes ONG. | - Crear, editar y eliminar organizaciones.<br>- Asociar voluntarios y actividades a una ONG.<br>- Mostrar listado de organizaciones registradas. |
--------------------------------------------------------------
|                   ORGANIZACIONES REGISTRADAS               |
--------------------------------------------------------------
|  Nombre               |  Acciones                          |
--------------------------------------------------------------
|  Cruz Roja            | Edit | Eliminar                     |
|  Pasto Solidario      | Edit | Eliminar                     |
--------------------------------------------------------------
|                [  CREAR ORGANIZACIÓN  ]                    |
--------------------------------------------------------------



| **HU-33** | Como administrador, quiero integrar la plataforma con APIs externas (correo, mapas o almacenamiento) para mejorar la experiencia de usuario. | - Conexión con Gmail API, Google Maps o Cloudinary.<br>- Validar claves de API antes de usarlas.<br>- Mostrar error en caso de fallo. |
--------------------------------------------------------------
|                   INTEGRACIONES DEL SISTEMA                |
--------------------------------------------------------------
| Gmail API Key:        [_______________________]  ( Validar )|
| Google Maps API Key:  [_______________________]  ( Validar )|
| Cloudinary Key:       [_______________________]  ( Validar )|
--------------------------------------------------------------
|                     [   GUARDAR CAMBIOS   ]                |
--------------------------------------------------------------



| **HU-34** | Como sistema, quiero garantizar que los datos personales de los usuarios se almacenen de forma segura y cifrada. | - Cifrado de contraseñas y datos sensibles.<br>- Cumplimiento de la Ley de Protección de Datos.<br>- Acceso solo autorizado mediante roles. |
--------------------------------------------------------------
|                  SEGURIDAD Y PRIVACIDAD                    |
--------------------------------------------------------------
| Tus datos personales se almacenan cifrados.                |
| Solo personal autorizado puede acceder a ellos.            |
| Cumplimos la Ley de Protección de Datos.                  |
--------------------------------------------------------------
|                 [   ENTENDIDO   ]                          |
--------------------------------------------------------------



| **HU-35** | Como usuario, quiero acceder a la plataforma desde cualquier dispositivo para facilitar mi participación. | - Diseño responsive y adaptable a móviles.<br>- Interfaz funcional en navegadores y tablets. |
-------------------------------------
|  MENU ☰                           |
|         Plataforma Voluntariado   |
-------------------------------------
| [ Actividades ]                   |
| [ Mi Perfil ]                     |
| [ Historial ]                     |
-------------------------------------


>  **Notas finales:**  
Estas 35 Historias de Usuario cubren todas las funciones esenciales del sistema, alineadas con los requisitos funcionales, no funcionales y las observaciones del profesor.




## Desarrollado por
**Juan Manuel Ordoñez Armero**  
Ingeniería de Software - UCC  
Proyecto: *Plataforma de Voluntariado*  
2025
