# 03. Hallazgos, Priorización y Guía del Mapa en Canvas

## 1. Matriz de Hallazgos Trazables

### Hallazgo 1: Brecha de validez probatoria y presunción legal de las firmas electrónicas en Ecuador
* **Proceso de la empresa:** Generación, envío y archivo de contratos firmados electrónicamente mediante la interfaz web o API de Dropbox Sign bajo la promesa comercial de ser "legalmente vinculantes en muchos países del mundo".
* **Obligación legal aplicable:** Ley de Comercio Electrónico, Firmas Electrónicas y Mensajes de Datos (**Arts. 14, 15, 28, 29, 52, 53 y Disposición General Primera**) y regulación de **ARCOTEL** (Norma Técnica ARCOTEL-2024-0176). Solo las firmas certificadas por una Entidad de Certificación de Información (ECI) acreditada —o revalidadas localmente— gozan de la **presunción legal** de integridad y autoría del **Art. 53** y habilitan la desmaterialización de documentos que por ley requieren instrumento físico.
* **Riesgo identificado:** Riesgo jurídico y comercial de que contratos firmados en Ecuador (especialmente laborales, inmobiliarios, financieros o con el sector público) sean impugnados en juicio por carecer de certificado acreditado/revalidado ante ARCOTEL, perdiendo la presunción del Art. 53 y trasladando la carga probatoria al cliente; además de eventual responsabilidad por información insuficiente al consumidor (Art. 50).
* **Acción propuesta:**
  1. Integrar mediante la API o flujo de firma un módulo compatible con certificados de ECI acreditadas en Ecuador (como FirmaEC / proveedores autorizados por ARCOTEL) o gestionar la revalidación de certificados bajo el Art. 28.
  2. Incluir un aviso claro en español (Ecuador) diferenciando entre firma electrónica simple/avanzada (con *audit trail*) y firma electrónica certificada bajo normativa ecuatoriana.
* **Quién ejecuta:** Dirección de Producto / Alianzas Estratégicas y Departamento Legal de Dropbox Sign.
* **Evidencia de cumplimiento:** Convenio técnico/comercial de interoperabilidad o revalidación con una ECI acreditada en el listado oficial de ARCOTEL, documentación técnica de la API con soporte de firma certificada local y captura de los Términos/avisos diferenciados en español.

---

### Hallazgo 2: Ausencia de Anexo de Tratamiento de Datos (DPA) y garantías de transferencia internacional adaptados a la LOPDP
* **Proceso de la empresa:** Almacenamiento en la nube de documentos firmados (contratos laborales, NDA, fichas financieras o educativas) y conexión con integraciones externas (CRM e IA).
* **Obligación legal aplicable:** LOPDP (**Art. 3.3** ámbito extraterritorial; **Art. 12** derecho a información; **Art. 34 y 35** contrato de encargo y subencargados; **Arts. 55–60** transferencias internacionales; **Art. 47.10** confidencialidad del personal).
* **Riesgo identificado:** Infracción grave sancionable con multa de **0.7% a 1% del volumen de negocio** (LOPDP **Arts. 68, 70 y 72**) por tratar o transferir datos de residentes ecuatorianos fuera del país sin garantías adecuadas acreditadas, sin contrato de encargo ajustado a la ley ecuatoriana o sin consentimiento informado previo para comunicaciones a terceros.
* **Acción propuesta:** Publicar un **Anexo de Tratamiento de Datos (DPA) específico para Ecuador** alineado con los Arts. 34 y 35 de la LOPDP, respaldar las transferencias internacionales mediante garantías adecuadas o Normas Corporativas Vinculantes (Arts. 57–58) y mantener desactivadas por defecto las integraciones de IA sobre repositorios de documentos firmados.
* **Quién ejecuta:** Delegado de Protección de Datos (DPO) y Equipo Legal/Privacidad de Dropbox.
* **Evidencia de cumplimiento:** Texto vigente del DPA publicado con cláusulas LOPDP, registro de aceptación contractual por parte de clientes corporativos en Ecuador, configuración por defecto verificable en el panel de administración y registro ante la Autoridad de Protección de Datos (Art. 51).

---

### Hallazgo 3: Desalineación del protocolo de respuesta a incidentes frente a los plazos duales (LOPDP + Ley de Ciberseguridad 2026)
* **Proceso de la empresa:** Monitoreo de seguridad, custodia de *audit trails* y gestión de vulneraciones sobre documentos firmados (o eventual operación de un centro de datos en Ecuador).
* **Obligación legal aplicable:** LOPDP **Art. 43** (reformado por el **Art. 14 de la Ley Orgánica para el Fortalecimiento de la Ciberseguridad**, R.O. 290 de 22-may-2026) y **Art. 46**; Ley de Ciberseguridad **Arts. 20-G, 20-H, 20-I y 20-R**. Exige notificar en **2 días** del encargado al responsable, **5 días** a la Autoridad de Protección de Datos, organismo de control y **CSIRT correspondiente**, y **3 días** al titular si existe riesgo.
* **Riesgo identificado:** Exposición a sanciones acumuladas o de máxima gravedad: en LOPDP multa de **0.7% a 1%** por no notificar brechas (Art. 68), y en la Ley de Ciberseguridad infracción **muy grave** sancionable con **1% a 1.5% del volumen de negocio** (Arts. 20-R y 20-U) por no informar ciberataques o brechas que afecten derechos de terceros, además de prohibición temporal de contratar con el Estado (Art. 20-W).
* **Acción propuesta:** Actualizar el *Incident Response Plan* (IRP) de Dropbox Sign incorporando los flujos y plazos obligatorios de **2, 3 y 5 días** y los canales de reporte hacia el CSIRT Nacional / EcuCERT y la Autoridad de Protección de Datos de Ecuador.
* **Quién ejecuta:** Equipo de Seguridad de la Información (SOC / CISO) y DPO.
* **Evidencia de cumplimiento:** Manual actualizado de respuesta a incidentes con matriz de plazos para Ecuador, plantillas oficiales de notificación al CSIRT/Autoridad y actas de simulacros anuales de ciberseguridad.

---

### Hallazgo 4: Exposición a responsabilidad penal y contractual por accesos indebidos o custodia de archivos públicos
* **Proceso de la empresa:** Envío de enlaces de firma por correo/SMS y eventual contratación con entidades públicas o concesionarias ecuatorianas que custodien archivos públicos en Dropbox Sign.
* **Obligación legal aplicable:** **COIP Arts. 229, 230, 232 y 234** (prevención de interceptación, *phishing*, revelación de bases de datos y acceso no consentido); **LOTAIP Arts. 3, 4 y 23** (custodia y acceso a archivos públicos por privados depositarios); y **Ley de Comercio Electrónico Arts. 3 y 49–50**.
* **Riesgo identificado:** Compromiso de enlaces de firma (*phishing* tipificado en COIP Art. 230.2) o imposibilidad de entregar documentación pública solicitada bajo LOTAIP (multa de **$100 a $500 USD diarios** al representante legal en caso de incumplimiento judicial, Art. 23).
* **Acción propuesta:** Exigir autenticación reforzada (2FA / código de acceso / SMS) para documentos de alto valor, habilitar auditorías periódicas (*pentesting* autorizado bajo la exención del Art. 232 reformado del COIP) y establecer cláusulas específicas de exportación y acceso público para clientes del sector público bajo LOTAIP.
* **Quién ejecuta:** Equipo de Ingeniería de Seguridad y Gerencia de Cuentas Públicas/Legales.
* **Evidencia de cumplimiento:** Registros de configuración obligatoria de 2FA/códigos de acceso, contratos de autorización de pruebas de penetración (*hacking ético*) con informes de remediación y adenda contractual para entidades sujetas a LOTAIP.

---

## 2. Decisión Prioritaria (Pregunta Clave de Exposición)

> **¿Qué debería hacer primero la empresa, por qué y cómo comprobarían que lo hizo?**

### Hallazgo elegido para atender primero: **Hallazgo 1 (Validez probatoria y adecuación de firma electrónica ante ARCOTEL) junto con el marco habilitante de contratación (Hallazgo 2 - DPA)**
Dentro de los cuatro hallazgos, la prioridad número uno para **Dropbox Sign** en Ecuador es **resolver la adecuación jurídica de la firma electrónica bajo la Ley de Comercio Electrónico (Hallazgo 1)** antes de escalar comercialmente en el país.

### Comparación de dos acciones posibles
| Criterio | Opción A: Operar solo con firma electrónica simple + *audit trail* y aviso de descargo | Opción B: Integrar soporte/revalidación con ECI acreditada ante ARCOTEL + aviso diferenciado por tipo de firma |
| :--- | :--- | :--- |
| **Descripción** | Mantener el producto tal como opera globalmente, agregando un *disclaimer* indicando que la firma no cuenta con certificado acreditado en Ecuador. | Permitir mediante API/flujo que los clientes en Ecuador firmen con certificados emitidos o revalidados por una ECI acreditada ante ARCOTEL (Art. 28 y Disp. Gen. 1ª), manteniendo la firma simple solo para acuerdos de bajo riesgo con aviso expreso. |
| **Impacto jurídico** | Mantiene la validez básica como mensaje de datos (Art. 52), pero **no otorga la presunción legal del Art. 53** ni sirve para desmaterialización formal ni contratación pública/regulada. | Habilita la **presunción legal de autoría e integridad (Art. 53)**, cumple estándares del sector público, financiero e inmobiliario y elimina el riesgo de publicidad engañosa al consumidor (Art. 50). |
| **Costo y tiempo** | Muy bajo costo y rápida implementación, pero limita severamente el mercado B2B/B2G en Ecuador. | Requiere alianza técnica con una ECI local y desarrollo de integración en la API, pero desbloquea el mercado corporativo y regulado con plena seguridad jurídica. |

### Justificación de la elección
Se elige la **Opción B**. Porque el *core* del negocio de Dropbox Sign es ofrecer acuerdos "legalmente vinculantes"; si el producto principal carece de presunción probatoria en el país donde opera (Art. 53 Ley de Comercio Electrónico) y sus clientes descubren en un litigio que su firma puede ser impugnada con carga de prueba invertida, la propuesta de valor colapsa y expone a Dropbox a reclamos bajo el Art. 50 y la Ley de Defensa del Consumidor. La Opción B convierte una barrera regulatoria en ventaja competitiva inmediata.

### Cómo comprobarían que lo hizo
1. Verificando la publicación del **convenio o integración técnica** con al menos una Entidad de Certificación de Información (ECI) vigente en el **listado oficial de ARCOTEL**.
2. Ejecutando una **prueba funcional de extremo a extremo** en la plataforma/API firmando un PDF con certificado ecuatoriano y validando el documento resultante en **FirmaEC** (verificando integridad criptográfica y cadena de confianza).
3. Revisando en los Términos de Servicio y en la interfaz de usuario en español la **advertencia clara** sobre cuándo se utiliza firma simple vs. firma certificada en Ecuador.

---

## 3. Guía de Conexiones para `Mapa-de-debida-diligencia.canvas`
Para construir el archivo Canvas en Obsidian, cree tarjetas vinculadas a las notas anteriores y utilice exactamente estas etiquetas en las flechas:

* `[Proceso: Firma y custodia en Dropbox Sign]` $\xrightarrow{\text{se sustenta en}}$ `[Norma: Ley Comercio Electrónico Arts. 14, 15, 53]`
* `[Proceso: Firma sin ECI acreditada ARCOTEL]` $\xrightarrow{\text{genera un riesgo de}}$ `[Hallazgo 1: Pérdida de presunción probatoria]`
* `[Acción: Integración ECI / FirmaEC + aviso]` $\xrightarrow{\text{reduce el riesgo de}}$ `[Hallazgo 1: Pérdida de presunción probatoria]`
* `[Acción: Integración ECI / FirmaEC + aviso]` $\xrightarrow{\text{se verifica mediante}}$ `[Evidencia: Validación en FirmaEC y convenio ECI]`
* `[Proceso: Almacenamiento cloud e IA]` $\xrightarrow{\text{genera un riesgo de}}$ `[Hallazgo 2: Sanción LOPDP 0.7%-1% por transferencia/DPA]`
* `[Acción: DPA Ecuador + IA desactivada por defecto]` $\xrightarrow{\text{reduce el riesgo de}}$ `[Hallazgo 2: Sanción LOPDP 0.7%-1%]`
* `[Proceso: Gestión de incidentes / Data Center]` $\xrightarrow{\text{se sustenta en}}$ `[Norma: Ley Ciberseguridad 2026 Art. 20-I / LOPDP Art. 43]`
* `[Proceso: Gestión de incidentes]` $\xrightarrow{\text{genera un riesgo de}}$ `[Hallazgo 3: Multa 1%-1.5% por no reportar al CSIRT]`
* `[Acción: Protocolo 2-3-5 días al CSIRT y Autoridad]` $\xrightarrow{\text{se verifica mediante}}$ `[Evidencia: IRP actualizado y actas de simulacro]`
