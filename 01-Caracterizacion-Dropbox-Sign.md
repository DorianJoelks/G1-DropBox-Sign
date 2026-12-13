# 01. Caracterización de Dropbox Sign y su Operación

## 1. Hechos Documentados (Fuentes de Dropbox)

### Sector y Modelo de Negocio
* **Sector:** Software como Servicio (SaaS) enfocado en firma electrónica (*eSignature*), gestión de documentos firmados, almacenamiento en la nube y colaboración digital. Dropbox cuenta con más de **700 millones de usuarios registrados** a nivel mundial.
* **Planes comerciales de Dropbox Sign:**
  * **Cuenta gratuita:** Permite firmar hasta **3 documentos en línea al mes** (con prueba gratuita de 30 días en planes pagos).
  * **Planes de usuario/equipo:** Inician desde **$15 / usuario / mes** (facturación anual); los planes Pro o superiores habilitan documentos ilimitados.
  * **Planes de API (*Dropbox Sign API*):** Niveles **Essentials** (necesidades individuales), **Standard** (necesidades de equipo) y **Premium** (necesidades avanzadas), con precios desde **$75 / 50 solicitudes / mes** (facturación anual) y modo de prueba gratuito para desarrolladores.

### Procesos Relevantes del Sistema de Gestión de Documentos Firmados
1. **Preparación y plantillas:** Carga de documentos (incluidos PDF y Word), creación y estandarización de plantillas reutilizables, campos de combinación y validación de datos del firmante en tiempo real.
2. **Flujo de envío y firma:** Selección del documento (desde Dropbox o apps conectadas), asignación de firmantes y campos (firmas, texto, casillas, fechas), envío para firma (los destinatarios no requieren cuenta previa) y recordatorios automáticos por correo electrónico o herramientas de SMS.
3. **Modalidades de firma:** Permite escribir la firma, capturar una foto desde el teléfono, dibujarla en pantalla táctil o cargar una imagen; soporta 22 idiomas (incluido Español Latinoamérica) y aplicaciones móviles (iOS y Android).
4. **Custodia, auditoría y gestión documental:** Almacenamiento automático de copias completadas en la cuenta de Dropbox Sign o almacenamiento conectado, **registros de auditoría con marca de tiempo**, permisos de código de acceso y **documentos protegidos contra modificaciones** (a prueba de manipulaciones).

### Activos de Software e Integraciones
* **Plataforma web y móvil:** Aplicación web de Dropbox Sign y aplicaciones móviles para iOS y Android (anteriormente HelloSign).
* **API y SDKs:** Endpoints protegidos mediante **OAuth 2.0**, documentación para desarrolladores, flujo embebido mediante `iFrame` (solicitud, firma y plantillas integradas) y **SDK oficiales en 6 lenguajes** (Python, Ruby, PHP, Java, NodeJS y C#).
* **Integraciones de productividad:** Conexión directa con Dropbox, Google Drive, Salesforce, OneDrive, Slack y HubSpot.
* **Ecosistema Dropbox e IA:** En la suite general de Dropbox, los archivos pueden conectarse con asistentes externos de inteligencia artificial (OpenAI/ChatGPT, Anthropic/Claude, Google Gemini, SpaceXAI, Meta Muse y Microsoft Copilot) y productos complementarios (DocSend, Replay, Dash, Reclaim.ai).

### Seguridad, Certificaciones y Privacidad Declaradas
* **Cifrado y autenticación:** Cifrado **AES de 256 bits** para documentos almacenados en reposo, cifrado **SSL** en tránsito y autenticación de dos factores (**2FA**).
* **Estándares declarados:** Cumplimiento declarado con **SOC 2 Tipo II**, **ISO 27001**, **eIDAS** (incluidas firmas electrónicas calificadas — QES — con costo adicional) y **GDPR**.
* **Residencia de datos:** Opción para empresas de almacenar documentos completados en ubicaciones de residencia de datos globales.
* **Compromiso de datos:** Dropbox declara que **nunca vende los datos** de los usuarios.

### Personal, Terceros y Sectores Usuarios
* **Áreas de aplicación:** Ventas y desarrollo de negocios, Recursos Humanos (*onboarding*), Legal, Operaciones, TI, Startups, Tecnología Financiera, Inmobiliario y Servicios a la carta.
* **Terceros que intervienen:** Clientes remitentes, firmantes externos, proveedores de almacenamiento integrado (Google Drive, OneDrive, Salesforce), proveedores de autenticación/mensajería SMS y terceros proveedores de IA (cuando el usuario conecta su cuenta de Dropbox).

---

## 2. Inferencias del Grupo

* **Tipos de datos personales tratados:** Al gestionar solicitudes de firma en Ecuador, Dropbox Sign trata datos identificativos y de contacto de remitentes y firmantes (nombres, correos electrónicos, teléfonos para SMS, direcciones IP o metadatos en pistas de auditoría), datos financieros de facturación y el contenido de los contratos. En casos de uso de **Recursos Humanos** o **Educación**, los documentos pueden incluir **categorías especiales de datos** (datos de salud, antecedentes o datos de menores de edad).
* **Doble rol bajo la normativa ecuatoriana:**
  * Actúa como **Responsable del tratamiento** respecto a los datos de registro, autenticación, facturación y soporte de sus suscriptores.
  * Actúa como **Encargado del tratamiento** cuando empresas ecuatorianas utilizan Dropbox Sign para recabar firmas y custodiar documentos de sus propios empleados, clientes o proveedores.
* **Naturaleza de la firma en Ecuador:** Aunque Dropbox Sign ofrece QES bajo el estándar europeo eIDAS (con costo adicional) y afirma que sus firmas son vinculantes en EE. UU., la UE y el Reino Unido, su flujo estándar (dibujar, escribir o subir imagen de firma con registro de auditoría) no equivale automáticamente a una firma electrónica certificada por una entidad acreditada en Ecuador, salvo verificación o revalidación legal.
* **Transferencia internacional de datos:** Al ser un servicio en la nube internacional sin infraestructura confirmada en territorio ecuatoriano, el envío, procesamiento y archivo de documentos firmados implica **transferencia o comunicación internacional de datos personales**.

---

## 3. Información que Requeriría Confirmación de la Empresa

1. **Presencia jurídica en Ecuador:** Confirmar si Dropbox, Inc. posee sucursal, representante legal o domicilio tributario en Ecuador.
2. **Acreditación o integración de certificación local:** Confirmar si Dropbox Sign mantiene convenios o revalidación con alguna **Entidad de Certificación de Información acreditada** en Ecuador (Art. 28, 29 y Disposición General Primera de la Ley de Comercio Electrónico) o si sus certificados extranjeros están homologados ante la autoridad ecuatoriana competente.
3. **Ubicación exacta de servidores (Residencia de Datos):** Confirmar en qué jurisdicciones exactas se alojan los documentos firmados y las pistas de auditoría de usuarios ecuatorianos y si existen opciones regionales en Latinoamérica.
4. **Contrato de Encargo (DPA) y flujo con IA:** Confirmar si el Anexo de Tratamiento de Datos (DPA) de Dropbox Sign contempla cláusulas compatibles con la LOPDP ecuatoriana y si los documentos almacenados en Dropbox Sign están excluidos por defecto del acceso de integraciones de IA externas.
5. **Delegado de Protección de Datos (DPO):** Confirmar los datos de contacto de un DPO designado para atender requerimientos de titulares ecuatorianos y de la Autoridad de Protección de Datos Personales.

---

**Siguiente paso:** Revisar cómo impacta el marco jurídico ecuatoriano a esta operación en [[02-Marco-Regulatorio-Ecuador]].
