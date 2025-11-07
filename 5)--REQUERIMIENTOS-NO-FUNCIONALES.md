## 5). Requerimientos No Funcionales

Los **Requerimientos No Funcionales (RNF)** establecen las condiciones de calidad, seguridad, rendimiento y mantenimiento que debe cumplir la **Plataforma Web de Registro y Control de Eventos (PRCE)**.  
Estos requisitos aseguran que el sistema sea confiable, accesible y adaptable, brindando una experiencia estable tanto a los administradores como a los usuarios finales.

---

### 5.1. Rendimiento y Disponibilidad

#### RNF-01: Alta Disponibilidad  
**Descripción:** La plataforma debe mantener un nivel de disponibilidad del 99% mensual.  
**Propósito:** Garantizar el funcionamiento continuo del sistema durante jornadas de eventos o inscripciones.  
**Validación:** Monitoreo de tiempo activo mediante herramientas de seguimiento del servidor.  
**Prioridad:** Alta  

#### RNF-02: Tiempo de Respuesta  
**Descripción:** Las operaciones del sistema (inicio de sesión, registro de evento, consulta de participantes, etc.) deben ejecutarse en menos de 3 segundos.  
**Propósito:** Evitar demoras que afecten la experiencia del usuario durante el uso del sistema.  
**Validación:** Pruebas de rendimiento en entorno controlado.  
**Prioridad:** Alta  

#### RNF-08: Capacidad Concurrente  
**Descripción:** La aplicación deberá soportar como mínimo 500 usuarios conectados de forma simultánea.  
**Propósito:** Asegurar un comportamiento estable durante eventos con alta demanda.  
**Validación:** Ensayos de carga con usuarios virtuales concurrentes.  
**Prioridad:** Alta  

---

### 5.2. Seguridad y Cumplimiento

#### RNF-03: Protección de Datos Personales  
**Descripción:** El sistema debe ajustarse a los lineamientos de la Ley 1581 de 2012 sobre protección de datos personales.  
**Propósito:** Garantizar la confidencialidad y correcto tratamiento de la información de los usuarios.  
**Validación:** Revisión de políticas internas, consentimiento informado y mecanismos de control de acceso.  
**Prioridad:** Alta (Legal)  

#### RNF-04: Cifrado de Contraseñas  
**Descripción:** Todas las contraseñas deben almacenarse utilizando algoritmos de cifrado seguro (por ejemplo, bcrypt o Argon2).  
**Propósito:** Evitar el acceso no autorizado a las credenciales de usuario.  
**Validación:** Inspección del código fuente y la base de datos.  
**Prioridad:** Alta (Crítica)  

#### RNF-07: Auditoría de Actividades  
**Descripción:** El sistema debe conservar un registro detallado de las acciones realizadas por usuarios y administradores.  
**Propósito:** Permitir el seguimiento de operaciones y la detección de incidentes o cambios no autorizados.  
**Validación:** Verificación de los logs generados y revisión de registros administrativos.  
**Prioridad:** Media  

---

### 5.3. Usabilidad y Experiencia del Usuario

#### RNF-06: Interfaz Accesible  
**Descripción:** La interfaz debe ser moderna, clara y navegable por cualquier tipo de usuario, independientemente de su nivel técnico.  
**Propósito:** Promover la inclusión digital y facilitar el uso de la plataforma sin asistencia externa.  
**Validación:** Evaluación de pruebas de usabilidad con usuarios de diferentes perfiles.  
**Prioridad:** Alta  

#### RNF-09: Actualización Modular  
**Descripción:** El sistema debe permitir realizar actualizaciones o mejoras parciales sin interrumpir las operaciones principales.  
**Propósito:** Favorecer la evolución tecnológica continua del sistema.  
**Validación:** Pruebas de despliegue de versiones en entorno de prueba.  
**Prioridad:** Media  

---

### 5.4. Mantenimiento y Respaldo

#### RNF-05: Copias de Seguridad  
**Descripción:** La base de datos debe respaldarse automáticamente cada 24 horas, almacenando los archivos en un entorno seguro y externo.  
**Propósito:** Evitar pérdida de información en caso de fallos o errores humanos.  
**Validación:** Prueba de recuperación de respaldo y registro de logs de respaldo.  
**Prioridad:** Alta  

#### RNF-10: Mantenimiento Técnico  
**Descripción:** El sistema deberá contar con mantenimiento preventivo trimestral y soporte técnico ante incidencias críticas.  
**Propósito:** Garantizar la estabilidad, actualización y buen funcionamiento del sistema en el tiempo.  
**Validación:** Registro de mantenimientos realizados y plan de soporte documentado.  
**Prioridad:** Media  

---

### Resumen de Categorías

| Categoría | IDs | Cantidad |
|------------|------|-----------|
| Rendimiento y Disponibilidad | RNF-01, RNF-02, RNF-08 | 3 |
| Seguridad y Cumplimiento | RNF-03, RNF-04, RNF-07 | 3 |
| Usabilidad y Experiencia | RNF-06, RNF-09 | 2 |
| Mantenimiento y Respaldo | RNF-05, RNF-10 | 2 |
| **Total** | **RNF-01 a RNF-10** | **10** |
