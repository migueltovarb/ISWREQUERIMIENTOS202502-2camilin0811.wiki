# 3). Requerimientos de Interfaces Externas  
**Plataforma Web de Registro y Control de Eventos (PRCE)**  

---

## 3.1 Interfaz del Usuario  

La interfaz de usuario de la **PRCE** está diseñada bajo los principios de **usabilidad, claridad y accesibilidad**, permitiendo que cualquier usuario, sin importar su nivel técnico, pueda interactuar fácilmente con el sistema.  

El diseño general busca ofrecer una experiencia intuitiva, con menús claros, formularios simplificados y una navegación coherente entre módulos.  

### Características generales:
- Diseño **responsivo**, adaptable a pantallas de escritorio, tablet y móvil.  
- Paleta de colores institucional (personalizable según la organización).  
- Iconografía y etiquetas descriptivas en cada sección.  
- Retroalimentación visual para acciones (mensajes de éxito, error o advertencia).  
- Uso de botones grandes y tipografía legible para mejorar la accesibilidad.  

### Principales pantallas de la plataforma:
1. **Pantalla de inicio de sesión:** acceso para administradores, organizadores y asistentes.  
2. **Panel principal del administrador:** visualización de estadísticas, usuarios y eventos activos.  
3. **Gestión de eventos:** creación, edición y eliminación de eventos.  
4. **Registro e inscripción:** formulario para que los asistentes se registren y participen.  
5. **Control de asistencia:** interfaz con lector de código QR o lista manual.  
6. **Generación de certificados:** vista de descarga y validación de certificados emitidos.  
7. **Módulo de reportes:** gráficos y tablas con indicadores de participación y asistencia.  

---

### 📸 


| **Sección de la Plataforma** | **Descripción del boceto a incluir** | **Formato sugerido** |
|-------------------------------|-------------------------------------|----------------------|
| Inicio de sesión | Campos de usuario, contraseña y botón de acceso. | `![Login](bocetos/login.png)` |
| Panel del administrador | Dashboard con estadísticas de eventos, usuarios y asistencia. | `![Panel Admin](bocetos/panel_admin.png)` |
| Módulo de creación de eventos | Formulario para registrar nuevos eventos. | `![Crear Evento](bocetos/crear_evento.png)` |
| Registro de participantes | Página donde los asistentes se inscriben a los eventos. | `![Registro Asistente](bocetos/registro_asistente.png)` |
| Control de asistencia | Interfaz para escanear QR o marcar asistencia manual. | `![Asistencia](bocetos/control_asistencia.png)` |
| Certificados y reportes | Ejemplo de visualización de certificados generados y reportes. | `![Reportes](bocetos/reportes.png)` |

---

## 3.2 Interfaz de Hardware  

El sistema **PRCE** no requiere hardware especializado.  
Sin embargo, interactúa con algunos dispositivos externos básicos para la validación de asistencia y la visualización de reportes.  

**Requerimientos de hardware externo:**
- **Lector de códigos QR:** dispositivo opcional conectado por USB o cámara del teléfono.  
- **Servidor web:** máquina física o virtual donde se aloja la aplicación (mínimo 8 GB RAM).  
- **Dispositivo del usuario:** computador, tableta o teléfono con navegador moderno.  

**Compatibilidad:**
- Windows 10 o superior, macOS, Linux, Android, iOS.  
- Navegadores compatibles: Google Chrome, Mozilla Firefox, Microsoft Edge, Safari.  

---

## 3.3 Interfaz de Software  

El sistema se comunica con componentes de software externos para asegurar la funcionalidad completa del servicio.  

**Interacciones principales:**
- **Base de datos:** conexión con **MySQL o MongoDB** para el almacenamiento de usuarios, eventos y registros.  
- **Servidor de correos:** integración con servicios SMTP (como Gmail, SendGrid o Mailtrap) para el envío automático de notificaciones.  
- **Pasarela de pagos (opcional):** comunicación segura con APIs como **PayU** o **Wompi**.  
- **Generación de certificados:** integración con librerías de PDF (como **jsPDF** o **PDFKit**).  

**Compatibilidad de software:**  
- Backend compatible con Node.js v18 o superior.  
- Frontend optimizado para React 18+.  
- API REST bajo el protocolo HTTP/HTTPS con formato de respuesta JSON.  

---

## 3.4 Interfaz de Comunicación  

La plataforma utiliza un modelo de comunicación **cliente-servidor**, donde el intercambio de datos se realiza mediante **peticiones HTTP/HTTPS**.  

**Protocolos utilizados:**
- **HTTPS:** para transmisión segura de información.  
- **SMTP:** para el envío de correos automáticos.  
- **REST API:** para la comunicación entre el frontend y el backend.  

**Formato de intercambio de datos:**
- Solicitudes y respuestas en **JSON**.  
- Codificación de caracteres en **UTF-8**.  

**Ejemplo de estructura de comunicación (simplificada):**

```json
// Petición para obtener eventos activos
GET /api/eventos/activos
{
  "usuario": "organizador1",
  "token": "jwt_12345"
}

// Respuesta del servidor
{
  "eventos": [
    {"id": 101, "titulo": "Foro Educativo", "fecha": "2025-08-20"},
    {"id": 102, "titulo": "Seminario TIC", "fecha": "2025-09-05"}
  ]
}

---

## 3.5 Diseño Estético y Experiencia de Usuario

El diseño de la interfaz gráfica sigue un enfoque centrado en el usuario, priorizando la simplicidad, accesibilidad y consistencia visual.

Aspectos de diseño:

Tipografía moderna y legible (por ejemplo, Roboto o Open Sans).

Colores institucionales: tonos azules, grises y acentos naranjas.

Iconos vectoriales basados en la biblioteca Lucide o FontAwesome.

Transiciones suaves y botones con retroalimentación visual.

Accesibilidad:

Contraste adecuado entre texto y fondo.

Soporte para lectores de pantalla (etiquetas ARIA).

## 3.6 Conclusión de las Interfaces Externas

Los requerimientos de interfaz de la PRCE aseguran que el sistema sea intuitivo, accesible y seguro, garantizando una comunicación fluida entre los usuarios y las funcionalidades internas del sistema.
La integración de bocetos, maquetas y diagramas de navegación permitirá visualizar la estructura del sistema antes de su implementación final.