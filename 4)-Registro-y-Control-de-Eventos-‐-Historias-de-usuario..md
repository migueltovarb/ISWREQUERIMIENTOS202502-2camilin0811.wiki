# 4). Historias de Usuario  
**Plataforma Web de Registro y Control de Eventos (PRCE)**  

---

## 4.1 Introducción a las Historias de Usuario  

Las historias de usuario de la **PRCE** reflejan los requerimientos funcionales desde la perspectiva de los distintos roles del sistema (Administrador, Organizador, Asistente y el propio Sistema).  
Cada historia está redactada bajo la estructura estándar ágil:  

> **Yo como [rol]**, **deseo [acción o necesidad]**, **para [beneficio o resultado esperado]**.  

Además, cada historia incluye **criterios de aceptación** que definen las condiciones mínimas para su validación exitosa.  
Las historias están agrupadas por áreas de funcionalidad para facilitar la lectura y priorización del desarrollo.  

---

## 4.2 Historias del Módulo de Administración del Sistema  

### **HU-01 — Creación de usuarios**
- **Yo como:** administrador del sistema  
- **Deseo:** registrar nuevos usuarios en la plataforma  
- **Para:** otorgar acceso al sistema según el rol asignado.  

**Criterios de aceptación:**  
- El formulario debe permitir registrar nombre, correo y rol.  
- Se debe validar que el correo no esté repetido.  
- El sistema mostrará un mensaje de confirmación al finalizar el registro.

---

### **HU-02 — Edición y eliminación de usuarios**
- **Yo como:** administrador  
- **Deseo:** editar o eliminar usuarios existentes  
- **Para:** mantener actualizada la información y evitar duplicados.  

**Criterios de aceptación:**  
- El sistema debe listar todos los usuarios activos.  
- Solo los administradores pueden editar o eliminar usuarios.  
- Las modificaciones deben reflejarse inmediatamente.  

---

### **HU-03 — Gestión de roles y permisos**
- **Yo como:** administrador  
- **Deseo:** asignar roles (Administrador, Organizador, Asistente)  
- **Para:** definir los niveles de acceso en el sistema.  

**Criterios de aceptación:**  
- Los roles deben tener permisos predefinidos.  
- El sistema debe restringir funciones según el rol.  
- Solo el administrador puede cambiar roles.

---

### **HU-04 — Gestión de respaldos**
- **Yo como:** administrador  
- **Deseo:** generar copias de seguridad de la base de datos  
- **Para:** proteger la información del sistema ante pérdidas.  

**Criterios de aceptación:**  
- El sistema debe permitir generar respaldos manuales y automáticos.  
- El respaldo incluirá usuarios, eventos, asistencias y certificados.  
- Se notificará al usuario cuando el respaldo finalice.  

---

### **HU-05 — Consulta de reportes globales**
- **Yo como:** administrador  
- **Deseo:** visualizar reportes de eventos, usuarios y asistencia  
- **Para:** monitorear la actividad general del sistema.  

**Criterios de aceptación:**  
- Los reportes deben incluir filtros por fechas y tipo de evento.  
- El sistema generará gráficos y tablas resumidas.  
- Se podrá exportar el reporte en formato PDF o Excel.  

---

## 4.3 Historias del Módulo de Gestión de Eventos  

### **HU-06 — Creación de eventos**
- **Yo como:** organizador  
- **Deseo:** crear eventos con información detallada  
- **Para:** permitir la inscripción de los participantes.  

**Criterios de aceptación:**  
- El formulario debe incluir nombre, fecha, lugar, modalidad y descripción.  
- El sistema debe validar la fecha y evitar solapamientos.  
- El evento debe quedar visible en la lista pública.  

---

### **HU-07 — Edición de eventos**
- **Yo como:** organizador  
- **Deseo:** modificar la información de un evento creado  
- **Para:** actualizar datos sin crear un nuevo registro.  

**Criterios de aceptación:**  
- Solo el creador o un administrador puede editar.  
- Los cambios se reflejarán en tiempo real.  
- Los usuarios inscritos recibirán notificación del cambio.  

---

### **HU-08 — Eliminación de eventos**
- **Yo como:** organizador  
- **Deseo:** eliminar eventos innecesarios o cancelados  
- **Para:** mantener actualizada la lista de actividades.  

**Criterios de aceptación:**  
- El sistema pedirá confirmación antes de eliminar.  
- Los eventos con asistentes deben marcarse como “cancelados”.  
- Se notificará a los inscritos por correo.  

---

### **HU-09 — Publicación de eventos**
- **Yo como:** organizador  
- **Deseo:** publicar un evento creado  
- **Para:** hacerlo visible para inscripciones.  

**Criterios de aceptación:**  
- Solo eventos completos podrán publicarse.  
- Debe aparecer en el portal público y en el panel de asistentes.  
- Se enviará un correo de anuncio a los usuarios registrados.  

---

## 4.4 Historias del Módulo de Registro y Participación  

### **HU-10 — Registro de asistentes**
- **Yo como:** usuario externo  
- **Deseo:** registrarme en la plataforma  
- **Para:** acceder e inscribirme a los eventos.  

**Criterios de aceptación:**  
- El formulario debe incluir nombre, correo y contraseña.  
- El sistema validará que el correo no esté registrado.  
- Se enviará un correo de confirmación.  

---

### **HU-11 — Inicio de sesión**
- **Yo como:** usuario registrado  
- **Deseo:** acceder al sistema con mis credenciales  
- **Para:** visualizar mis eventos e historial.  

**Criterios de aceptación:**  
- Se validará el correo y contraseña.  
- Si los datos son incorrectos, mostrará un mensaje de error.  
- El usuario accederá a su panel según su rol.  

---

### **HU-12 — Inscripción a eventos**
- **Yo como:** asistente  
- **Deseo:** inscribirme a un evento disponible  
- **Para:** participar y recibir notificaciones.  

**Criterios de aceptación:**  
- Solo los eventos activos deben mostrarse.  
- El sistema confirmará la inscripción.  
- No se permitirá duplicidad de registro.  

---

### **HU-13 — Cancelar inscripción**
- **Yo como:** asistente  
- **Deseo:** cancelar mi inscripción a un evento  
- **Para:** liberar mi cupo si no podré asistir.  

**Criterios de aceptación:**  
- Debe poder cancelarse antes de la fecha del evento.  
- Se actualizará el número de cupos disponibles.  
- Se enviará confirmación por correo.  

---

## 4.5 Historias del Módulo de Control de Asistencia  

### **HU-14 — Registro de asistencia**
- **Yo como:** organizador  
- **Deseo:** registrar la asistencia de los participantes  
- **Para:** llevar un control real de los asistentes al evento.  

**Criterios de aceptación:**  
- El registro puede hacerse mediante QR o manualmente.  
- Debe guardarse la hora exacta del registro.  
- El sistema marcará el estado de asistencia.  

---

### **HU-15 — Validación con código QR**
- **Yo como:** asistente  
- **Deseo:** validar mi asistencia escaneando mi código QR  
- **Para:** agilizar el proceso de registro al evento.  

**Criterios de aceptación:**  
- Cada QR será único por participante y evento.  
- El sistema mostrará confirmación al escanear.  
- El organizador podrá visualizar los registros en tiempo real.  

---

### **HU-16 — Visualización de lista de asistentes**
- **Yo como:** organizador  
- **Deseo:** visualizar la lista de asistentes por evento  
- **Para:** verificar quiénes se registraron y asistieron.  

**Criterios de aceptación:**  
- La lista debe poder exportarse en PDF o Excel.  
- Debe incluir nombre, correo y estado de asistencia.  

---

## 4.6 Historias del Módulo de Certificados  

### **HU-17 — Generación de certificados automáticos**
- **Yo como:** organizador  
- **Deseo:** generar certificados para los asistentes validados  
- **Para:** reconocer su participación en el evento.  

**Criterios de aceptación:**  
- Solo los asistentes con asistencia validada deben recibir certificado.  
- El PDF debe incluir nombre, evento, fecha y firma digital.  
- Se debe almacenar una copia en la base de datos.  

---

### **HU-18 — Descarga de certificados**
- **Yo como:** asistente  
- **Deseo:** descargar mis certificados de eventos completados  
- **Para:** guardar evidencia de participación.  

**Criterios de aceptación:**  
- El sistema debe listar los certificados disponibles.  
- Cada descarga generará un archivo único.  
- El certificado debe ser verificable digitalmente.  

---

## 4.7 Historias del Módulo de Comunicación  

### **HU-19 — Envío de notificaciones**
- **Yo como:** organizador  
- **Deseo:** enviar notificaciones a los asistentes  
- **Para:** informarles sobre horarios o cambios.  

**Criterios de aceptación:**  
- Las notificaciones deben enviarse por correo.  
- El sistema debe registrar la fecha de envío.  
- Debe permitir mensajes personalizados.  

---

### **HU-20 — Recordatorios automáticos**
- **Yo como:** sistema  
- **Deseo:** enviar recordatorios antes del evento  
- **Para:** evitar ausencias de los participantes.  

**Criterios de aceptación:**  
- Se enviarán 24 horas antes del inicio.  
- El mensaje incluirá nombre del evento, fecha y enlace.  

---

## 4.8 Historias de Seguridad y Auditoría  

### **HU-21 — Registro de actividad**
- **Yo como:** sistema  
- **Deseo:** guardar un registro de todas las acciones realizadas  
- **Para:** garantizar trazabilidad y seguridad.  

**Criterios de aceptación:**  
- Se registrará usuario, acción y fecha.  
- Solo el administrador podrá visualizar los registros.  

---

### **HU-22 — Validación de acceso**
- **Yo como:** sistema  
- **Deseo:** validar los accesos con autenticación segura  
- **Para:** proteger la información de los usuarios.  

**Criterios de aceptación:**  
- El sistema usará tokens de sesión (JWT).  
- Las contraseñas deben almacenarse encriptadas.  

---

## 4.9Conclusión  

Las historias de usuario descritas abarcan los requerimientos principales de la **Plataforma Web de Registro y Control de Eventos (PRCE)**, garantizando la trazabilidad entre las necesidades de los usuarios y las funcionalidades del sistema.  
Este conjunto servirá como base para los **requerimientos funcionales** y el **plan de desarrollo ágil** del proyecto.

---

## 4.10 Historias del Módulo de Pagos y Confirmaciones  

### **HU-23 — Integración con pasarela de pagos**
- **Yo como:** organizador  
- **Deseo:** habilitar el pago de eventos con costo mediante una pasarela segura  
- **Para:** facilitar el cobro de inscripciones de forma transparente y confiable.  

**Criterios de aceptación:**  
- El sistema debe permitir configurar PayU, Wompi o Stripe.  
- Los datos de transacción deben cifrarse y registrarse en la base de datos.  
- Se debe generar una confirmación automática tras el pago exitoso.  

---

### **HU-24 — Confirmación de pago e inscripción**
- **Yo como:** asistente  
- **Deseo:** recibir confirmación de mi pago e inscripción  
- **Para:** tener la certeza de que mi participación fue procesada correctamente.  

**Criterios de aceptación:**  
- El sistema debe enviar un correo con el recibo y los datos del evento.  
- Debe actualizar el estado del participante a “Inscrito – Pago confirmado”.  
- En caso de error, se mostrará un mensaje con instrucciones de soporte.  

---

### **HU-25 — Reembolso o cancelación de pago**
- **Yo como:** organizador  
- **Deseo:** realizar devoluciones en caso de cancelación del evento  
- **Para:** cumplir con las políticas de participación y transparencia.  

**Criterios de aceptación:**  
- Solo los administradores pueden autorizar reembolsos.  
- El sistema debe registrar el motivo y fecha de reembolso.  
- El usuario recibirá un correo con la confirmación del proceso.  

---

## 4.11 Historias del Módulo de Reportes y Análisis  

### **HU-26 — Generación de reportes de asistencia**
- **Yo como:** administrador  
- **Deseo:** generar reportes de asistencia por evento  
- **Para:** evaluar la participación de los usuarios.  

**Criterios de aceptación:**  
- El sistema debe mostrar asistentes registrados y presentes.  
- Los reportes deben exportarse en PDF o Excel.  
- Los datos deben actualizarse automáticamente tras cada evento.  

---

### **HU-27 — Reporte de participación general**
- **Yo como:** administrador  
- **Deseo:** visualizar estadísticas globales de participación  
- **Para:** conocer la cantidad de eventos y asistentes activos.  

**Criterios de aceptación:**  
- El dashboard debe mostrar gráficos de barras y torta.  
- Los datos deben ser filtrables por mes y tipo de evento.  
- Los resultados deben reflejarse en tiempo real.  

---

### **HU-28 — Informe de certificados generados**
- **Yo como:** organizador  
- **Deseo:** conocer cuántos certificados se han emitido por evento  
- **Para:** evaluar el impacto de las actividades realizadas.  

**Criterios de aceptación:**  
- El sistema mostrará cantidad de certificados emitidos y pendientes.  
- Debe incluir nombre del evento, fecha y número de asistentes.  
- Permite exportar el informe en PDF o Excel.  

---

## 4.12 Historias del Módulo de Comunicación Avanzada  

### **HU-29 — Chat interno organizador-asistente**
- **Yo como:** organizador  
- **Deseo:** comunicarme con los asistentes desde la plataforma  
- **Para:** resolver dudas antes o durante el evento.  

**Criterios de aceptación:**  
- El chat debe ser privado y mantener registro de mensajes.  
- Los usuarios solo pueden comunicarse en eventos compartidos.  
- Debe mostrar notificaciones de nuevos mensajes.  

---

### **HU-30 — Mensajería masiva**
- **Yo como:** administrador  
- **Deseo:** enviar mensajes a todos los usuarios o por rol  
- **Para:** anunciar novedades o actualizaciones del sistema.  

**Criterios de aceptación:**  
- Debe permitir filtrar destinatarios por rol (Administrador, Organizador, Asistente).  
- Los mensajes deben poder programarse.  
- Se guardará un historial de los envíos realizados.  

---

### **HU-31 — Envío de certificados por correo**
- **Yo como:** sistema  
- **Deseo:** enviar automáticamente los certificados generados  
- **Para:** que los asistentes los reciban sin ingresar manualmente al sistema.  

**Criterios de aceptación:**  
- El envío se realizará tras la validación final del evento.  
- El correo incluirá el PDF adjunto y un mensaje personalizado.  
- El sistema registrará los envíos exitosos y fallidos.  

---

## 4.13 Historias del Módulo de Seguridad y Privacidad  

### **HU-32 — Recuperación de contraseña**
- **Yo como:** usuario registrado  
- **Deseo:** recuperar mi contraseña mediante correo electrónico  
- **Para:** restablecer el acceso a mi cuenta de forma segura.  

**Criterios de aceptación:**  
- El sistema debe enviar un enlace de restablecimiento temporal.  
- El enlace tendrá una vigencia máxima de 30 minutos.  
- La nueva contraseña debe cumplir los requisitos de seguridad.  

---

### **HU-33 — Cierre de sesión automático**
- **Yo como:** sistema  
- **Deseo:** cerrar la sesión después de un tiempo de inactividad  
- **Para:** proteger la cuenta del usuario ante accesos no autorizados.  

**Criterios de aceptación:**  
- La sesión se cerrará automáticamente tras 15 minutos de inactividad.  
- Aparecerá una alerta antes de cerrar sesión.  
- Los datos de la sesión deben eliminarse del navegador.  

---

### **HU-34 — Autenticación con doble factor**
- **Yo como:** usuario  
- **Deseo:** activar un segundo método de autenticación (código por correo)  
- **Para:** aumentar la seguridad de mi cuenta.  

**Criterios de aceptación:**  
- El usuario podrá habilitar o deshabilitar el 2FA en su perfil.  
- El sistema enviará un código de verificación por correo.  
- La autenticación solo se completará al ingresar el código correcto.  

---

### **HU-35 — Encriptación de datos sensibles**
- **Yo como:** sistema  
- **Deseo:** cifrar contraseñas y datos personales  
- **Para:** proteger la información almacenada en la base de datos.  

**Criterios de aceptación:**  
- El cifrado se aplicará a contraseñas, correos y tokens de sesión.  
- Los datos no podrán visualizarse en texto plano.  
- Se empleará algoritmo bcrypt o AES-256.  

---

## 4.14 Historias del Módulo de Configuración y Personalización  

### **HU-36 — Personalización del tema visual**
- **Yo como:** administrador  
- **Deseo:** personalizar colores y logotipos del sistema  
- **Para:** adaptarlo a la imagen institucional.  

**Criterios de aceptación:**  
- Debe permitir subir logotipo e íconos.  
- Los cambios deben reflejarse en todas las vistas.  
- Se guardará un historial de configuraciones aplicadas.  

---

### **HU-37 — Configuración de correo institucional**
- **Yo como:** administrador  
- **Deseo:** configurar el servidor SMTP institucional  
- **Para:** enviar notificaciones desde una cuenta oficial.  

**Criterios de aceptación:**  
- El sistema debe permitir ingresar host, puerto y credenciales.  
- Se debe probar la conexión antes de guardar los cambios.  
- Solo usuarios con rol de administrador pueden modificar esta configuración.  

---

### **HU-38 — Definición de políticas de privacidad**
- **Yo como:** administrador  
- **Deseo:** publicar las políticas de tratamiento de datos personales  
- **Para:** cumplir con la Ley 1581 de 2012.  

**Criterios de aceptación:**  
- El texto debe ser visible en la página de registro y en el pie de página.  
- El usuario debe aceptar las políticas antes de crear una cuenta.  
- El sistema debe registrar la aceptación de cada usuario.  

---

## 4.15 Historias del Módulo de Soporte y Mantenimiento  

### **HU-39 — Centro de ayuda y preguntas frecuentes**
- **Yo como:** asistente  
- **Deseo:** acceder a una sección de ayuda dentro del sistema  
- **Para:** resolver dudas sin depender del soporte técnico.  

**Criterios de aceptación:**  
- Debe incluir una lista de preguntas frecuentes.  
- Permitir búsqueda por palabra clave.  
- El contenido debe ser editable por el administrador.  

---

### **HU-40 — Envío de solicitudes al soporte técnico**
- **Yo como:** usuario  
- **Deseo:** enviar un ticket de soporte al equipo técnico  
- **Para:** reportar errores o incidentes del sistema.  

**Criterios de aceptación:**  
- El formulario debe incluir asunto, descripción y prioridad.  
- El sistema generará un número de ticket único.  
- El usuario recibirá un correo de confirmación con el seguimiento.  

---

## 4.16 Conclusión General  

Con estas **40 historias de usuario**, la **Plataforma Web de Registro y Control de Eventos (PRCE)** cubre de manera integral los módulos de:
- Administración del sistema  
- Gestión de eventos  
- Registro y asistencia  
- Certificación  
- Comunicación  
- Seguridad  
- Configuración y soporte  

Estas historias servirán como **base de trazabilidad** para los requerimientos funcionales y la planificación de entregas del proyecto, asegurando que cada desarrollo responda a una necesidad real del usuario.

---
