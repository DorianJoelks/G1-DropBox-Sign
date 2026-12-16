# 01. Caracterización de Dropbox Sign y su Operación

## 1. Hechos Documentados (Fuentes Oficiales y Registros Públicos)

### Sector y Modelo de Negocio

* **Sector:** Tecnología / Software como Servicio (SaaS) enfocado en firma electrónica (*eSignature*), gestión de documentos firmados, almacenamiento en la nube y colaboración documental. El ecosistema matriz Dropbox cuenta con más de **700 millones de usuarios registrados** a nivel mundial, con presencia multiplataforma (web, escritorio y aplicaciones móviles para iOS y Android).
* **Producto focalizado — Dropbox Sign:** Plataforma (anteriormente denominada *HelloSign*) diseñada para preparar, enviar, firmar, auditar y almacenar documentos electrónicos en línea sin necesidad de impresión ni escaneo.

### Oferta Comercial Documentada

* **Planes Web y de Equipos:**
  * **Cuenta gratuita:** Permite firmar hasta **3 documentos en línea al mes**, con prueba gratuita de 30 días en planes pagos.
  * **Planes pagos de usuario/equipo:** Inician desde **USD 15 / usuario / mes** (facturación anual); los planes Pro o superiores habilitan envíos ilimitados.
* **Dropbox Sign API (integración embebida):**
  * Planes **Essentials**, **Standard** y **Premium**, desde **USD 75 / 50 solicitudes / mes** (facturación anual), con modo de prueba (*sandbox*) gratuito para desarrolladores.
* **Ecosistema complementario Dropbox:** Planes *Plus, Professional, Business* y *Enterprise*, junto con *DocSend*, *Replay*, *Dash* y *Reclaim.ai*.

### Procesos Operativos Relevantes

1. **Preparación y plantillas:** Carga de documentos (PDF, Word y formatos compatibles), creación de plantillas reutilizables, campos de combinación y validación de datos en tiempo real.
2. **Envío y modalidad de firma:** Asignación de firmantes y campos (firma, iniciales, texto, fechas, casillas), envío por correo electrónico o mensajería SMS (los destinatarios no requieren crear una cuenta previa) y recordatorios automáticos. Permite dibujar la firma en pantalla táctil, escribirla tipográficamente, capturar una foto o subir una imagen, con soporte en **22 idiomas** (incluido Español Latinoamérica).
3. **Autenticación, auditoría y resguardo:** Seguimiento de estado en tiempo real, permisos por código de acceso, **registros de auditoría con marca de tiempo (*audit trails*)** que incorporan una huella criptográfica (*hash*) del PDF para detectar alteraciones posteriores, historial de versiones y almacenamiento automático de copias completadas. *(Nota técnica documentada en Dropbox Help: los documentos autofirmados por un único usuario no generan pista de auditoría).*
4. **Integraciones y automatización:**
   * Conectores de productividad y CRM: **Dropbox, Google Drive, Salesforce, OneDrive, Slack y HubSpot**.
   * Integraciones con asistentes de Inteligencia Artificial en el ecosistema Dropbox: **OpenAI (ChatGPT), Anthropic (Claude), Google Gemini, Microsoft Copilot, SpaceXAI y Meta Muse**.
   * **API y SDKs:** Endpoints con autenticación **OAuth 2.0**, flujos embebidos mediante `iFrame` y SDKs oficiales en **Python, Ruby, PHP, Java, NodeJS y C#**.

### Activos de Software y Controles de Seguridad Declarados

* **Activos:** Aplicación web (`sign.dropbox.com`), aplicaciones móviles iOS y Android, API REST, SDKs en 6 lenguajes, galería de plantillas y motor de pistas de auditoría.
* **Estándares y controles declarados:**
  * Cifrado en tránsito (**SSL/TLS**) y cifrado en reposo **AES de 256 bits**.
  * Certificaciones y marcos declarados: **SOC 2 Tipo II**, **ISO 27001**, **eIDAS** (incluidas Firmas Electrónicas Calificadas — QES — con costo adicional en Europa), **GDPR** y Ley **ESIGN** de EE. UU.
  * Autenticación multifactor (**2FA**), opciones de **residencia de datos globales** para almacenar documentos completados y política expresa de que Dropbox **nunca vende los datos** de sus usuarios.

### Antecedente Histórico Documentado de Seguridad (Incidente de Abril de 2024)

* **Hecho verificado (Formulario 8-K de Dropbox, Inc. ante la SEC, presentado el 1 de mayo de 2024):** El **24 de abril de 2024**, Dropbox detectó un acceso no autorizado al entorno de producción de Dropbox Sign mediante el compromiso de una **cuenta de servicio automatizada (no humana)** del *back-end* con privilegios elevados sobre la configuración del sistema.
* **Alcance de la exposición:** El atacante accedió a la base de datos de clientes exponiendo correos electrónicos, nombres de usuario, números de teléfono, contraseñas *hasheadas*, configuraciones generales de cuenta, claves API (*API keys*), tokens OAuth y datos de autenticación multifactor (MFA), así como nombres y correos electrónicos de destinatarios/firmantes sin cuenta. Dropbox reportó que **no se halló evidencia de acceso al contenido de los documentos o contratos firmados ni a información de pagos**, ni afectación a otros productos de Dropbox.
* **Remediación ejecutada:** Restablecimiento forzoso de contraseñas, cierre de sesiones activas en todos los dispositivos, rotación de claves API y tokens OAuth, y notificación a autoridades de protección de datos y fuerzas del orden.

### Personal, Terceros y Sectores Usuarios

* **Áreas empresariales y sectores:** Ventas, Recursos Humanos (*onboarding*), Legal, Operaciones, TI, Startups, *Fintech*, Inmobiliario, Construcción, Servicios profesionales y Educación.
* **Terceros intervinientes:** Clientes remitentes, firmantes externos, proveedores de nube/CRM integrados (Google Drive, OneDrive, Salesforce, HubSpot), proveedores de pasarela SMS y proveedores externos de IA (cuando el usuario habilita integraciones).

---

## 2. Inferencias del Grupo

1. **Tratamiento efectivo de datos de residentes en Ecuador:** Al ofrecer interfaz en Español Latinoamérica, planes gratuitos (3 firmas/mes) y contratación abierta desde Ecuador, Dropbox Sign trata datos personales identificativos (nombres, correos, teléfonos, direcciones IP, marcas de tiempo) y contenido contractual de residentes ecuatorianos.
2. **Doble rol jurídico bajo la LOPDP:**
   * Actúa como **Responsable del tratamiento** respecto de los datos de registro, autenticación, facturación y soporte de sus suscriptores directos.
   * Actúa como **Encargado del tratamiento** cuando empresas o instituciones ecuatorianas emplean Dropbox Sign para gestionar contratos laborales, comerciales o académicos de sus empleados, clientes o estudiantes.
3. **Presencia de categorías especiales de datos:** En flujos de Recursos Humanos, salud, servicios financieros o educación, los PDF cargados para firma pueden contener datos de salud, financieros o de niñas, niños y adolescentes.
4. **Flujos transfronterizos de información:** Sin infraestructura de centro de datos confirmada en territorio ecuatoriano, el procesamiento y almacenamiento de expedientes firmados implica transferencias internacionales de datos personales hacia centros de datos en el extranjero.
5. **Brecha de validez probatoria en Ecuador:** La afirmación comercial de que sus firmas son *"legalmente vinculantes"* se sustenta en marcos extranjeros (ESIGN, eIDAS), pero en Ecuador la **presunción legal de autenticidad e integridad** (Art. 53 de la Ley de Comercio Electrónico) requiere certificados emitidos o revalidados por una **Entidad de Certificación de Información (ECI) acreditada ante ARCOTEL**.

---

## 3. Información que Requeriría Confirmación de la Empresa

1. **Presencia societaria o infraestructura local:** Confirmar si Dropbox, Inc. proyecta constituir sucursal, representación legal o centro de datos físico en Ecuador, o si operará exclusivamente como proveedor SaaS transfronterizo.
2. **Interoperabilidad o revalidación ante ARCOTEL:** Confirmar si Dropbox Sign dispone de convenios técnicos de revalidación de certificados extranjeros (Art. 28 y Disposición General Primera de la LCE) o integración API con alguna ECI acreditada en Ecuador.
3. **Regiones exactas de residencia de datos:** Confirmar qué jurisdicciones ofrece su opción de *"residencia de datos globales"* para cuentas corporativas y si alguna cuenta con declaración de nivel adecuado por parte de la Superintendencia de Protección de Datos Personales (SPDP).
4. **Aislamiento de documentos frente a integraciones de IA:** Confirmar contractual y técnicamente que los documentos almacenados en Dropbox Sign están excluidos por defecto (*opt-out* predeterminado) de lectura o procesamiento por asistentes de IA conectados al ecosistema Dropbox.
5. **Delegado de Protección de Datos (DPD) y DPA local:** Confirmar la designación y datos de contacto de un DPD accesible para titulares ecuatorianos y si su *Data Processing Addendum* (DPA) incorpora las cláusulas y términos legales de la LOPDP.

---

**Siguiente paso:** Revisar la aplicabilidad normativa detallada en [[02-Marco-Regulatorio-Ecuador]].
