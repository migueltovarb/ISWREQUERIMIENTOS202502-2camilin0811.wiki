# 3). Requerimientos de Interfaces Externas  
**Plataforma Web de Registro y Control de Eventos (PRCE)**  

---

## 3.1 Interfaz del Usuario  

La interfaz de usuario de la **PRCE** está diseñada bajo los principios de **usabilidad, claridad y accesibilidad**, permitiendo que cualquier usuario, sin importar su nivel técnico, pueda interactuar fácilmente con el sistema.  

<img width="1500" height="1250" alt="GuiaEstilosPRCE (1)" src="https://github.com/user-attachments/assets/bd62ff51-f0d2-4996-8ef7-246fd6b6907a" />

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

## 3.4 Diseño Estético y Experiencia de Usuario

El diseño de la interfaz gráfica sigue un enfoque centrado en el usuario, priorizando la simplicidad, accesibilidad y consistencia visual.

Aspectos de diseño:

Tipografía moderna y legible (por ejemplo, Roboto o Open Sans).

Colores institucionales: tonos azules, grises y acentos naranjas.

Iconos vectoriales basados en la biblioteca Lucide o FontAwesome.

Transiciones suaves y botones con retroalimentación visual.

Accesibilidad:

Contraste adecuado entre texto y fondo.

Soporte para lectores de pantalla (etiquetas ARIA).

## 3.5 Conclusión de las Interfaces Externas

Los requerimientos de interfaz de la PRCE aseguran que el sistema sea intuitivo, accesible y seguro, garantizando una comunicación fluida entre los usuarios y las funcionalidades internas del sistema.
La integración de bocetos, maquetas y diagramas de navegación permitirá visualizar la estructura del sistema antes de su implementación final.

## 3.6 Interfaz de Comunicación  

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

