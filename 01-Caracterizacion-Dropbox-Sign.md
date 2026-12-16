# 01. Caracterización de Dropbox Sign (Sistema de Gestión de Documentos Firmados)

## 1. Descripción General y Sector
**Dropbox Sign** forma parte del ecosistema de productividad en la nube de **Dropbox** (plataforma con más de 700 millones de usuarios registrados). Opera en el sector de **tecnología SaaS (Software as a Service)** especializado en **gestión documental, flujos de aprobación y firma electrónica en línea**, permitiendo preparar, enviar, firmar y custodiar acuerdos digitales desde computadora, tablet o teléfono móvil, sin necesidad de impresora, escáner o fax.

---

## 2. Procesos Relevantes
1. **Creación y preparación de documentos:** Uso de plantillas reutilizables, galería de plantillas, campos avanzados de firmante (menús desplegables, botones de radio, enlaces) y personalización de marca (correos, páginas de firmantes y logos).
2. **Solicitud y ejecución de firma electrónica:** Envío de solicitudes de firma electrónica (plan gratuito de hasta 3 documentos/mes y planes de pago ilimitados), reasignación de firmantes, firmantes variables y recolección de archivos adjuntos del firmante.
3. **Autenticación y validación:** Autenticación de firma, permisos de código de acceso, verificación en dos pasos (**2FA**) y validación de datos del firmante en tiempo real.
4. **Custodia, auditoría y protección:** Cifrado en tránsito (**SSL**) y en reposo (**AES de 256 bits**), documentos protegidos contra modificaciones, **registros de auditoría con marca de tiempo** asociados a cada transacción, historial de versiones y almacenamiento automático en la cuenta de Dropbox Sign o almacenamiento conectado.
5. **Integración vía API y aplicaciones:** Integración nativa con herramientas de trabajo (Dropbox, Google Drive, Salesforce, OneDrive, HubSpot, Slack) e implementación mediante **Dropbox Sign API** para incrustar flujos de firma en sitios web o aplicaciones de terceros.

---

## 3. Personal y Terceros que Intervienen
* **Personal interno de Dropbox:** Equipos de ingeniería, seguridad de la información, soporte técnico, ventas y administración de plataforma.
* **Usuarios y administradores clientes:** Remitentes (equipos de Ventas, RR. HH., TI, Creativos, Servicios Profesionales, Construcción, Bienes Raíces, Educación) y administradores de cuentas corporativas.
* **Firmantes externos:** Personas naturales o representantes jurídicos que reciben solicitudes de firma (en 22 idiomas disponibles, incluido Español Latinoamérica).
* **Terceros integrados:**
  * Proveedores de almacenamiento y CRM conectados (Google Drive, Salesforce, OneDrive, HubSpot, Slack).
  * Proveedores externos de inteligencia artificial conectados al ecosistema general de Dropbox (OpenAI/ChatGPT, Anthropic/Claude, Google Gemini, Microsoft Copilot, SpaceXAI, Meta Muse) cuando el usuario habilita flujos de análisis sobre archivos almacenados.
  * Proveedores de identificación electrónica (**eID**) para firmas electrónicas calificadas (**QES**) bajo el reglamento europeo **eIDAS**.

---

## 4. Activos de Software y Tipos de Datos Manejados

### Activos de Software
* Plataforma web de **Dropbox Sign** (`sign.dropbox.com/es-LA/` y `app.sign.dropbox.com`).
* Aplicaciones móviles (iOS / App Store).
* **Dropbox Sign API** (planes *Essentials*, *Standard* y *Premium*) y herramientas de desarrollador.
* Motor de plantillas, editor PDF, registro de auditoría (*audit trail*) y módulos de cifrado/autenticación.

### Tipos de Datos Manejados
* **Datos identificativos y de contacto:** Nombres, correos electrónicos, credenciales de acceso y datos de facturación de remitentes y firmantes.
* **Datos de trazabilidad y auditoría:** Registros de transacciones, marcas de tiempo (*timestamps*), historial de acciones y metadatos de verificación.
* **Contenido de los documentos firmados:** Contratos comerciales, acuerdos de confidencialidad (NDA), acuerdos de consultoría, formularios laborales o tributarios, autorizaciones y anexos cargados por los firmantes (que pueden incluir **datos personales**, **datos financieros**, **datos sensibles** o **secretos comerciales**).

---

## 5. Clasificación de la Información (Exigencia Metodológica)

### A. Hechos Documentados en las Fuentes
* Dropbox ofrece planes individuales y corporativos; **Dropbox Sign** inicia en **\$15 / usuario / mes** (facturación anual) y **Dropbox Sign API** inicia en **\$75 / 50 solicitudes / mes** (facturación anual), además de una cuenta gratuita con **3 documentos gratuitos para firmar por mes** y prueba gratuita de 30 días.
* Cumple con estándares y certificaciones declaradas: **SOC 2 Tipo II, ISO 27001, eIDAS, GDPR**, cifrado en reposo **AES-256**, cifrado **SSL**, autenticación de dos factores (**2FA**) y **firmas electrónicas calificadas (QES)** en virtud de **eIDAS**.
* Dispone de opciones de **residencia de datos** globales para almacenar documentos completados y ofrece soporte en **22 idiomas**, incluido Español (Latinoamérica).
* Declara que sus firmas son legalmente vinculantes en Estados Unidos (Ley ESIGN), Unión Europea, Reino Unido y otros países, respaldadas por registros de transacciones con marca de tiempo.
* Dropbox declara expresamente que **nunca vende los datos de sus usuarios**.

### B. Inferencias del Grupo
* Al ofertar servicios en español de Latinoamérica accesibles desde Ecuador (incluyendo versión gratuita y planes pagos), Dropbox Sign realiza **tratamiento de datos personales de titulares residentes en Ecuador** (remitentes y firmantes).
* En relaciones B2B con empresas ecuatorianas, Dropbox Sign actúa como **Encargado del tratamiento** respecto de los documentos firmados y como **Responsable** respecto de los datos de cuenta y facturación del suscriptor.
* Los acuerdos de RR. HH., salud o educación gestionados en la plataforma pueden contener **categorías especiales de datos** (datos sensibles o de menores de edad).
* Si una entidad pública ecuatoriana o una persona jurídica privada que maneje recursos públicos o preste servicios públicos utiliza Dropbox Sign para generar o custodiar documentos públicos, dicha documentación queda alcanzada por el régimen de la **LOTAIP (2023)**.

### C. Información que Requeriría Confirmación de la Empresa
1. **Acreditación o revalidación en Ecuador:** Confirmar si Dropbox Sign posee acreditación ante **ARCOTEL** como Entidad de Certificación de Información (ECI) o convenio de revalidación de certificados extranjeros con alguna ECI acreditada en Ecuador.
2. **Domicilio y representación local:** Confirmar si Dropbox cuenta con sucursal, representante legal o apoderado domiciliado en Ecuador.
3. **Ubicación exacta de servidores (Residencia de datos):** Confirmar si las opciones de residencia de datos incluyen centros de datos en Ecuador o Sudamérica, y bajo qué garantías se realizan transferencias internacionales desde Ecuador.
4. **Cláusulas contractuales y DPO:** Confirmar si ofrece anexos de encargo de tratamiento (DPA) adaptados a la **LOPDP** y si ha designado un Delegado de Protección de Datos (DPO) accesible para titulares ecuatorianos.
5. **Alcance de la IA sobre documentos firmados:** Confirmar si las integraciones de IA del ecosistema Dropbox tienen acceso técnico a los documentos en flujo de firma o custodiados en Dropbox Sign.
