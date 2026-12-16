# 03. Hallazgos, Decisión Prioritaria y Trazabilidad

Este documento consolida los **cuatro hallazgos** del expediente de debida diligencia para **Dropbox Sign** en Ecuador. Cada hallazgo está sincronizado palabra por palabra con su ficha individual (`H01`–`H04`) y con los nodos y conexiones de [[Mapa-de-debida-diligencia.canvas]].

---

## 1. Matriz Unificada de Hallazgos

### Hallazgo 1 (`H01`): Brecha de validez probatoria y ausencia de presunción legal de las firmas electrónicas en Ecuador

* **Ficha vinculada:** [[H01-Validez-Firma-Electronica]]
* **Proceso de la empresa:** Generación, envío y suscripción de contratos en línea mediante el flujo estándar de Dropbox Sign (firma dibujada, escrita o imagen con *audit trail* y *hash* PDF) bajo la promesa comercial de ser *"legalmente vinculantes"*.
* **Obligación legal aplicable:** **Ley de Comercio Electrónico, Firmas Electrónicas y Mensajes de Datos (LCE)**, **Arts. 14, 15, 28, 29, 52, 53, 55 y Disposición General Primera**; **Resolución N.º ARCOTEL-2024-0176**; y **Constitución Arts. 52 y 54**. Solo las firmas certificadas por una **Entidad de Certificación de Información (ECI) acreditada ante ARCOTEL** (o certificados extranjeros revalidados por una ECI local) gozan de la **presunción legal** de autoría e integridad del **Art. 53** y habilitan la desmaterialización de documentos solemnes.
* **Riesgo identificado:** Que contratos críticos firmados en Ecuador (laborales, mercantiles, financieros o con el sector público) sean impugnados judicialmente por carecer de certificado acreditado/revalidado ante ARCOTEL, perdiendo la presunción legal del **Art. 53** (quedando sujetos a libre valoración judicial y peritaje técnico bajo los Arts. 52 y 55), además de exponer a Dropbox Sign a reclamos por información insuficiente al consumidor (**Art. 50 LCE** y **Art. 54 Constitución**).
* **Acción propuesta:**
  1. Publicar una **advertencia legal localizada para Ecuador** en la interfaz en español (ES-LA) y en los Términos de Servicio diferenciando claramente entre firma electrónica simple/avanzada (válida como mensaje de datos entre partes que la acuerden conforme al Art. 28 inc. 3 LCE, pero sin presunción del Art. 53) y firma electrónica certificada acreditada en Ecuador.
  2. Integrar mediante **Dropbox Sign API** un conector compatible con certificados emitidos o revalidados por **ECI acreditadas ante ARCOTEL** (p. ej., Banco Central del Ecuador, Security Data, Consejo de la Judicatura), validando los documentos resultantes mediante **FirmaEC**.
* **Responsable de ejecución:** Dirección de Producto (Localización LATAM), Ingeniería de Integraciones (Dropbox Sign API) y Departamento Legal.
* **Evidencia verificable de cumplimiento:**
  1. Captura y URL de los Términos de Servicio y pantalla de envío en español mostrando la distinción expresa entre firma simple y firma certificada acreditada en Ecuador.
  2. Convenio técnico o documentación publicada de integración API con al menos una ECI activa en el registro oficial de ARCOTEL.
  3. Acta de prueba funcional con un PDF firmado mediante certificado ecuatoriano a través de Dropbox Sign y verificado positivamente en **FirmaEC** (integridad del *hash* y cadena de confianza).

---

### Hallazgo 2 (`H02`): Ausencia de Anexo de Tratamiento de Datos (DPA) adaptado a la LOPDP e información previa incompleta al firmante

* **Ficha vinculada:** [[H02-Proteccion-Datos-Personales]]
* **Proceso de la empresa:** Alta de firmantes externos y carga de expedientes contractuales por parte de empresas ecuatorianas (RR. HH., Ventas, Legal, Educación), recabando nombres, correos, teléfonos SMS, trazas de auditoría y documentos con posibles datos sensibles o de menores.
* **Obligación legal aplicable:** **LOPDP** (**Art. 3.3** ámbito extraterritorial; **Art. 12** derecho a información previa; **Arts. 34 y 35** contrato escrito de encargo y subencargados; **Art. 47.10** acuerdos de confidencialidad con el personal; **Art. 48** designación de DPD); **Resolución N.º SPDP-SPD-2026-0004-R** (**Art. 23**: el encargo de tratamiento no constituye transferencia internacional y debe regularse mediante contrato de encargo conforme al Art. 34 LOPDP); y **Resoluciones SPDP-SPD-2025-0028-R y SPDP-SPD-2026-0005-R** (registro e independencia del DPD en tratamientos a gran escala).
* **Riesgo identificado:** Incurrir en infracciones graves bajo la LOPDP (**Art. 68 num. 9** y **Art. 70 nums. 2, 3 y 6**), sancionables con multas del **0,7 % al 1 % del volumen de negocio** (**Art. 72 LOPDP**), por prestar servicios de encargo sin contrato adaptado a la legislación ecuatoriana, omitir información previa del Art. 12 al firmante o carecer de DPD inscrito e independiente.
* **Acción propuesta:** Publicar un **Anexo de Tratamiento de Datos (DPA) específico para Ecuador** alineado con los Arts. 34 y 35 de la LOPDP (incluyendo instrucciones documentadas, confidencialidad y devolución o destrucción certificada de datos al término del servicio), incorporar un enlace visible al **aviso de privacidad del Art. 12** en español en el correo y pantalla de firma antes de que el destinatario envíe sus datos, y registrar formalmente el contacto del **DPD independiente** conforme a la Resolución SPDP-SPD-2025-0028-R.
* **Responsable de ejecución:** Delegado de Protección de Datos (DPD), Departamento Legal/Privacidad y Equipo de Producto de Dropbox Sign.
* **Evidencia verificable de cumplimiento:**
  1. Texto vigente del DPA para Ecuador publicado y registros electrónicos de aceptación por clientes corporativos ecuatorianos.
  2. Captura de flujo funcional de invitación y firma mostrando el aviso de privacidad del Art. 12 en español previo al envío de datos.
  3. Constancia de inscripción del DPD en el Registro Nacional de Protección de Datos Personales (dentro del término de 15 días hábiles) y verificación de ausencia de conflicto de intereses (Art. 15 Res. SPDP-SPD-2025-0028-R).

---

### Hallazgo 3 (`H03`): Desalineación del protocolo de respuesta a incidentes (plazos en días hábiles ante SPDP/CSIRT), transferencias internacionales e integraciones de IA

* **Ficha vinculada:** [[H03-Seguridad-y-Transferencias]]
* **Proceso de la empresa:** Almacenamiento en la nube de documentos firmados fuera de Ecuador, sincronización con integraciones externas de IA (ChatGPT, Claude, Gemini, Copilot) y gestión de incidentes de seguridad (process crítico evidenciado por el compromiso de una cuenta de servicio en producción en abril de 2024).
* **Obligación legal aplicable:** **LOPDP Art. 37** (seguridad integral), **Art. 39** (privacidad desde el diseño y por defecto), **Art. 43** (reformado el 22 de mayo de 2026 por el Art. 14 de la Ley de Ciberseguridad: notificación de brechas en **2 días término** del encargado al responsable, y en **5 días término** del responsable a la **SPDP**, al **organismo de control competente** y al **CSIRT correspondiente**), **Art. 46** (**3 días término** al titular si hay riesgo) y **Arts. 56–59** (garantías vinculantes para transferencias internacionales); **Resolución N.º SPDP-SPD-2026-0004-R**; y **Ley Orgánica para el Fortalecimiento de la Ciberseguridad** (**Arts. 2.17, 20-H, 20-I y 20-R**).
* **Riesgo identificado:** Exposición a sanciones de máxima gravedad por notificación tardía u omisión de reporte de incidentes o por transferencia/comunicación no autorizada a terceros (IA o servidores extranjeros sin garantías): multas del **0,7 % al 1 % del volumen de negocio** bajo la LOPDP (**Art. 72**) y del **1 % al 1,5 % del volumen de negocio** por infracciones muy graves bajo la Ley de Ciberseguridad (**Arts. 20-R y 20-U**), además de restricciones temporales para contratar con el Estado (**Art. 20-W**).
* **Acción propuesta:**
  1. Actualizar el *Incident Response Plan* (IRP) de Dropbox Sign incorporando los plazos legales de **2, 3 y 5 días término (días hábiles)** y los canales técnicos de reporte hacia la SPDP, el organismo de control competente y el **CSIRT Nacional / EcuCERT**.
  2. Formalizar instrumentos jurídicos vinculantes para transferencias internacionales (Art. 57 LOPDP y Res. SPDP-SPD-2026-0004-R) y mantener **desactivadas por defecto (*opt-out* predeterminado)** todas las integraciones de IA externas sobre repositorios de documentos firmados (Art. 39 LOPDP).
  3. Endurecer el control de cuentas de servicio no humanas (*service accounts*), rotación periódica de claves API/OAuth y principio de mínimo privilegio en producción.
* **Responsable de ejecución:** Oficial de Seguridad de la Información (CISO / SOC) y Delegado de Protección de Datos (DPD).
* **Evidencia verificable de cumplimiento:**
  1. Manual actualizado del *Incident Response Plan* con matriz de plazos en días hábiles (2, 3 y 5 días término) y plantillas de notificación a SPDP y CSIRT Nacional, más acta de simulacro anual.
  2. Instrumento jurídico de transferencia internacional registrado ante la SPDP (Art. 59 LOPDP) e inventario de ubicaciones de almacenamiento.
  3. Captura de consola administrativa confirmando que las integraciones de IA de terceros requieren activación explícita (*opt-in*) y registro de auditoría de permisos de cuentas de servicio.

---

### Hallazgo 4 (`H04`): Exposición a delitos informáticos (*phishing* / intrusión) y obligaciones de transparencia ante custodia de archivos públicos

* **Ficha vinculada:** [[H04-Delitos-Informaticos-y-LOTAIP]]
* **Proceso de la empresa:** Envío de enlaces de firma por correo electrónico/SMS, ejecución de auditorías de seguridad y eventual contratación con entidades públicas o privadas que manejen recursos públicos en Ecuador.
* **Obligación legal aplicable:** **COIP Arts. 178, 180, 229, 230, 232 (reforma mayo 2026 sobre *pentesting* consentido), 234 y 476**; **Constitución Arts. 18.2 y 91**; **LOTAIP vigente (R.O. Segundo Suplemento N.º 245, 7-feb-2023)** (**Arts. 1–3, 7, 10, 14, 34 y 35**); y **Reglamento General a la LOTAIP (R.O.S. 484, 24-ene-2024)** (**Arts. 2, 15, 22, 23 y 26**).
* **Riesgo identificado:** Suplantación de enlaces de firma (*phishing* tipificado en el Art. 230.2 del COIP) o acceso no consentido a expedientes confidenciales (Art. 234 COIP); y, en caso de contratación con sujetos obligados por la LOTAIP 2023, imposibilidad de entregar información pública dentro del plazo legal de **10 días (prorrogable por 5 días)** del Art. 34, generando quejas ante la **Defensoría del Pueblo** (Art. 26 Reglamento) y acciones constitucionales de acceso a la información pública (Art. 91 Constitución).
* **Acción propuesta:** Habilitar autenticación reforzada (2FA y códigos de acceso por SMS/PIN) para enlaces de firma de alto valor, documentar el consentimiento expreso y registro técnico previo a toda prueba de penetración (*hacking* ético) conforme al Art. 232 reformado del COIP, e incorporar una **cláusula de exportación y transparencia LOTAIP** en contratos con entidades del sector público o depositarias de fondos públicos.
* **Responsable de ejecución:** Equipo de Ingeniería de Seguridad (AppSec) y Gerencia de Cuentas Corporativas / Sector Público.
* **Evidencia verificable de cumplimiento:**
  1. Políticas de seguridad y capturas de configuración que habilitan códigos de acceso/2FA en flujos de firma sensibles.
  2. Contratos de autorización expresa e informes de remediación de pruebas de penetración (*pentesting*) alineados con el Art. 232 del COIP.
  3. Cláusula contractual estándar para clientes sujetos a la LOTAIP 2023 garantizando exportación íntegra en formatos abiertos dentro del plazo de 10 días.

---

## 2. Decisión Prioritaria (Pregunta Clave de Exposición)

> **¿Qué debería hacer primero la empresa, por qué y cómo comprobarían que lo hizo?**

### 1. Hallazgo único seleccionado como prioridad #1
Se selecciona exclusivamente el **Hallazgo 1 (`H01` — Adecuación jurídica y técnica de la validez probatoria de la firma electrónica en Ecuador)** como primera intervención obligatoria antes de escalar operaciones comerciales en el país.

### 2. Comparación formal de dos acciones posibles para `H01`

| Criterio de Evaluación | Opción A: Operar solo con firma simple + acuerdo entre partes (Art. 28.3 LCE) y *disclaimer* | Opción B: Aviso diferenciado + integración API / revalidación con ECI acreditada ante ARCOTEL |
| :--- | :--- | :--- |
| **Descripción operativa** | Mantener el flujo actual de firma simple con *audit trail*, añadiendo una cláusula contractual de aceptación mutua del método de firma (Art. 28 inc. 3 LCE) y un aviso en español indicando que no cuenta con certificado acreditado en Ecuador. | Mantener la firma simple para actos privados internos de bajo riesgo (bajo acuerdo del Art. 28.3 LCE con aviso expreso) **e integrar vía API** la firma/revalidación con certificados emitidos por una **ECI acreditada ante ARCOTEL** (Art. 28 inc. 1, Art. 29 y Disp. Gen. 1ª LCE). |
| **Validez jurídica y probatoria** | Válida como mensaje de datos entre las partes que lo acuerden (Arts. 28.3 y 52 LCE), pero **carece de la presunción legal del Art. 53** y es inapta para desmaterialización formal o contratación pública/regulada. | Habilita la **presunción legal automática de autoría e integridad (Art. 53 LCE)**, cumple exigencias de sectores financiero, inmobiliario y público, y elimina el riesgo de publicidad engañosa (Art. 50 LCE / Art. 54 Constitución). |
| **Costo, tiempo y viabilidad** | Costo casi nulo y despliegue inmediato, pero restringe severamente el mercado objetivo en Ecuador a acuerdos informales de bajo valor. | Requiere desarrollo de integración API y convenio técnico con una ECI local, pero habilita todo el mercado corporativo y regulado ecuatoriano con seguridad jurídica plena. |

### 3. Justificación de la elección (por qué `H01` — Opción B va antes que `H02` y `H03`)

* **Precedencia funcional del producto:** Aunque `H02` y `H03` conllevan multas administrativas porcentuales sobre el volumen de negocio (hasta 1 % en LOPDP y 1,5 % en Ley de Ciberseguridad), **ambos dependen de que exista una prestación contractual válida del servicio principal**. Si Dropbox Sign comercializa en Ecuador su producto estrella bajo la promesa de *"firmas legalmente vinculantes"* sin ofrecer soporte para certificados acreditados ante ARCOTEL, el núcleo mismo de su propuesta de valor falla en juicio al carecer de la presunción del Art. 53 de la LCE y expone a la empresa a reclamos directos por prestación deficiente o información engañosa (Art. 54 de la Constitución y Art. 50 de la LCE).
* **Por qué se elige la Opción B sobre la Opción A:** La Opción A deja a los clientes corporativos sin presunción legal del Art. 53 frente a impugnaciones de terceros o autoridades; la Opción B combina la agilidad del acuerdo entre partes (Art. 28.3 LCE) para flujos internos con el respaldo criptográfico acreditado ante ARCOTEL para contratos críticos.

### 4. Cómo comprobarían que lo hizo (Verificación objetiva)

1. **Revisión documental y registral:** Verificar el convenio vigente o documentación técnica de interoperabilidad con al menos una **Entidad de Certificación de Información (ECI)** activa en el listado oficial publicado por **ARCOTEL**.
2. **Prueba técnica de extremo a extremo:** Ejecutar en modo *sandbox*/producción la firma de un contrato PDF usando un certificado ecuatoriano acreditado a través de Dropbox Sign y someter el archivo resultante a validación en **FirmaEC**, verificando que el sistema confirme integridad del documento (*hash* intacto) y validez de la cadena de confianza del certificado.
3. **Inspección de interfaz y términos:** Verificar en la interfaz web en español (ES-LA) y en los Términos de Servicio la inclusión de la advertencia diferenciada entre firma simple con *audit trail* y firma electrónica certificada ecuatoriana.
