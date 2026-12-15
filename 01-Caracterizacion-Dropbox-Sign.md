# 01. Caracterización de Dropbox y Dropbox Sign

## 1. Hechos Documentados (Fuentes Oficiales de la Empresa)

### Sector y Modelo de Negocio
* **Sector:** Tecnología / Software como Servicio (SaaS) de almacenamiento en la nube, colaboración documental y firma electrónica.
* **Escala:** El ecosistema Dropbox cuenta con más de **700 millones de usuarios registrados** a nivel mundial, con presencia multiplataforma (aplicaciones web, de escritorio y móviles para iOS y Android).
* **Producto focalizado — Dropbox Sign:** Plataforma diseñada para solicitar, agregar, gestionar y almacenar documentos firmados electrónicamente en línea sin necesidad de impresoras, escáneres ni cambio de aplicación.

### Oferta Comercial y Precios Documentados
* **Dropbox Sign (Web/Equipos):** Cuenta gratuita con **3 documentos gratuitos al mes** para firmar en línea; planes pagos desde **$15 / usuario / mes** (facturación anual) con prueba gratuita de 30 días y firmas ilimitadas en planes Pro o superiores.
* **Dropbox Sign API:** Para integrar flujos de firma en sitios web o aplicaciones de terceros (planes *Essentials*, *Standard* y *Premium*), desde **$75 / 50 solicitudes / mes** (facturación anual), con modo de prueba gratuito.
* **Ecosistema complementario Dropbox:** Planes *Plus, Professional, Business* y *Enterprise*, junto con *DocSend*, *Replay*, *Dash* y *Reclaim.ai*.

### Procesos Operativos Relevantes
1. **Gestión del ciclo de vida de acuerdos:** Carga de documentos (incluidos PDF y plantillas reutilizables), arrastre y colocación de campos de firmante (firmas, texto, casillas de verificación, fechas), validación de campos en tiempo real y envío de solicitudes de firma (individuales o masivas) sin que el destinatario requiera crear cuenta.
2. **Autenticación y trazabilidad:** Seguimiento de estado en tiempo real, notificaciones automáticas, autenticación de firma, permisos por código de acceso, **registros de auditoría con marca de tiempo** (*audit trails*) y almacenamiento automático de copias completadas.
3. **Resguardo e integridad:** Protección de documentos individuales contra modificaciones (*documentos protegidos / a prueba de manipulaciones*), historial de versiones y recuperación de archivos.
4. **Integraciones y automatización:**
   * Conexión con herramientas de productividad y CRM: **Dropbox, Google Drive, Salesforce, OneDrive, Slack y HubSpot**.
   * Integraciones con asistentes externos de Inteligencia Artificial en la plataforma Dropbox: **OpenAI (ChatGPT), Anthropic (Claude), Google Gemini (Chat y Spark), Microsoft Copilot, SpaceXAI y Meta Muse**.
   * **API y SDKs:** SDKs oficiales en **Python, Ruby, PHP, Java, NodeJS y C#**, autenticación **OAuth 2.0**, soporte de *iFrame* (solicitud, firma y plantillas integradas) y herramientas de autenticación/envío por **SMS**.

### Activos de Software y Seguridad Declarada
* **Activos:** Aplicación web (`sign.dropbox.com`), aplicaciones móviles (*HelloSign, a Dropbox company* / Dropbox Sign en iOS y Android), API REST de Dropbox Sign, SDKs en 6 lenguajes, galería de plantillas y motor de registros de auditoría.
* **Estándares y controles declarados:**
  * Cifrado en tránsito (**SSL**) y cifrado en reposo **AES de 256 bits** ("seguridad a nivel bancario").
  * Cumplimiento declarado con **SOC 2 Tipo II, ISO 27001, eIDAS** (incluyendo Firmas Electrónicas Calificadas - QES), **GDPR** y la Ley **ESIGN** de EE. UU.
  * Autenticación de dos factores (**2FA**) y opciones de **residencia de datos globales** para almacenar documentos completados.
  * Política expresa declarada de que Dropbox **nunca vende los datos** de sus usuarios.

### Usuarios, Áreas y Sectores Objetivo
* **Áreas empresariales:** Ventas y desarrollo de negocios, Recursos Humanos (*onboarding* de empleados), Legal, Operaciones, TI y Marketing.
* **Industrias:** Startups, Tecnología financiera (*fintech*), Inmobiliario, Servicios a la carta, Construcción (CAD, BIM, PDF), Medios, Fabricación, Servicios profesionales y Educación (*Dropbox Education*).
* **Alcance legal declarado por la empresa:** Señala que sus firmas electrónicas son legalmente vinculantes en **Estados Unidos, la Unión Europea, el Reino Unido y muchos países del mundo**, sin mencionar acreditación específica en Ecuador.

---

## 2. Inferencias del Grupo

1. **Tratamiento de datos personales de titulares en Ecuador:** Aunque Dropbox Sign no declare domicilio en el país, al ofrecer su interfaz en español (Latinoamérica) y permitir contrataciones y firmas desde Ecuador, trata datos personales identificativos (nombres, correos electrónicos, direcciones IP, marcas de tiempo, teléfonos para SMS, trazas de auditoría) y contenido contractual de residentes ecuatorianos.
2. **Doble rol bajo la normativa ecuatoriana de datos:**
   * Actúa como **Responsable del tratamiento** respecto a los datos de registro, facturación, soporte y telemetría de sus suscriptores.
   * Actúa como **Encargado del tratamiento** cuando empresas o entidades en Ecuador usan Dropbox Sign para gestionar contratos laborales, comerciales o académicos de sus empleados, clientes o estudiantes.
3. **Presencia potencial de datos sensibles y de menores:** En flujos de Recursos Humanos (*onboarding*), servicios financieros o *Dropbox Education*, los documentos cargados para firma pueden incluir datos de salud, financieros o de niñas, niños y adolescentes.
4. **Flujos transfronterizos y comunicación a terceros:** El almacenamiento en la nube internacional, la integración con CRM externos (Salesforce, HubSpot) y el uso de asistentes de IA conectados implican transferencias internacionales de datos y comunicaciones a subencargados o terceros.
5. **Brecha jurídica de la firma en Ecuador:** La afirmación comercial de que sus firmas son "legalmente vinculantes" se apoya en estándares extranjeros (ESIGN, eIDAS), pero en Ecuador la presunción de autenticidad e integridad procesal (Art. 53 de la Ley de Comercio Electrónico) está reservada a firmas certificadas por una **Entidad de Certificación de Información acreditada** ante ARCOTEL (o revalidadas localmente).

---

## 3. Información que Requeriría Confirmación de la Empresa

1. **Presencia societaria y representación local:** Confirmar si Dropbox, Inc. planea constituir una sucursal, filial o centro de datos físico en territorio ecuatoriano, o si operará exclusivamente como proveedor transfronterizo.
2. **Acreditación o revalidación ante ARCOTEL:** Confirmar si Dropbox Sign cuenta con autorización de ARCOTEL como Entidad de Certificación de Información (ECI) o si tiene convenios de revalidación de certificados extranjeros con alguna ECI acreditada en Ecuador.
3. **Ubicación exacta de servidores y residencia de datos:** Confirmar qué regiones geográficas están disponibles en su opción de "residencia de datos globales" y si garantizan estándares equivalentes o adecuados bajo la LOPDP.
4. **Flujos de datos hacia integraciones de IA:** Confirmar si los documentos firmados o almacenados en Dropbox Sign quedan excluidos por defecto de lectura o entrenamiento por parte de los modelos de IA integrados (ChatGPT, Claude, Gemini, Copilot, etc.).
5. **Delegado de Protección de Datos (DPO) y DPA local:** Confirmar si han designado un DPO para la región y si su *Data Processing Addendum* (DPA) contempla los plazos de notificación ecuatorianos (2 días del encargado al responsable; 5 días a la Autoridad/CSIRT) y la devolución/destrucción de datos bajo la LOPDP.
