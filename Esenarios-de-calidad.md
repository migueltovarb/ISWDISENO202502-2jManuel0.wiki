# 1.Esenarios de calidad

| Nº | Atributo de Calidad | Estímulo | Respuesta Esperada | Medida |
|----|----------------------|-----------|--------------------|---------|
| 1 | **Seguridad** | Un usuario intenta acceder con credenciales incorrectas. | El sistema rechaza el acceso, muestra un mensaje de error y registra el intento fallido. | No se expone información sensible; tres intentos fallidos bloquean temporalmente la cuenta. |
| 2 | **Usabilidad** | Un nuevo voluntario accede por primera vez a la plataforma. | La interfaz guía al usuario con mensajes claros y navegación intuitiva. | El usuario debe poder registrarse y acceder a su panel sin ayuda en menos de 3 minutos. |
| 3 | **Disponibilidad** | Un voluntario intenta ingresar al sistema durante alta demanda (más de 100 usuarios simultáneos). | El sistema mantiene el tiempo de respuesta por debajo de 2 segundos. | 99.5% de disponibilidad mensual. |
| 4 | **Rendimiento** | El sistema recibe múltiples solicitudes de inscripción a una misma actividad. | Se procesan en paralelo sin duplicar registros ni afectar otros módulos. | Soporta al menos 200 solicitudes concurrentes sin errores. |
| 5 | **Escalabilidad** | La ONG agrega 5 nuevas organizaciones y 100 voluntarios adicionales. | La base de datos y backend soportan el crecimiento sin reconfiguración crítica. | Incremento sin degradar el rendimiento más del 10%. |
| 6 | **Mantenibilidad** | El equipo técnico necesita agregar un nuevo tipo de rol o módulo. | El cambio se implementa sin afectar funcionalidades existentes. | No supera 2 horas de despliegue ni interrumpe el servicio. |
| 7 | **Portabilidad** | Un usuario accede desde un dispositivo móvil o tableta. | La interfaz se adapta al tamaño de pantalla y mantiene la funcionalidad completa. | El diseño responsive conserva el 100% de funciones en móviles y tablets. |
| 8 | **Confiabilidad** | Se produce un corte de energía o desconexión del servidor. | El sistema restaura el servicio con la información intacta gracias a copias de seguridad automáticas. | Pérdida de datos ≤ 0%. |
| 9 | **Interoperabilidad** | La plataforma se conecta con APIs externas (correo, mapas, almacenamiento). | La integración se ejecuta sin errores de compatibilidad. | 100% de operaciones con respuesta válida del API. |
| 10 | **Privacidad y cumplimiento legal** | Un usuario solicita la eliminación de sus datos personales. | El sistema elimina o anonimiza la información conforme a la Ley de Protección de Datos. | Proceso completado en menos de 48 horas. |
