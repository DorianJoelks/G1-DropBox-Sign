# 03. Hallazgos, Acciones Propuestas y Decisión Prioritaria

---

## Hallazgos de Debida Diligencia

### Hallazgo 1: Validez jurídica y probatoria de las firmas electrónicas simples de Dropbox Sign frente a la Ley de Comercio Electrónico
* **Proceso de la empresa:** Envío y suscripción de contratos en línea mediante el flujo estándar de **Dropbox Sign** (dibujar, escribir o cargar imagen de firma con registro de auditoría y cifrado SSL/AES-256).
* **Obligación legal:** Conforme a la **Ley de Comercio Electrónico, Firmas Electrónicas y Mensajes de Datos** (Arts. 15, 28, 29, 53 y Disposición General Primera), una firma electrónica debe permitir verificar inequívocamente la autoría mediante dispositivos técnicos reconocidos por la ley; además, solo las firmas certificadas por una **entidad de certificación acreditada** en Ecuador (o extranjera debidamente revalidada) gozan de la **presunción legal** de no alteración y autoría del **Art. 53**.
* **Riesgo identificado:** Que contratos sensibles firmados en Ecuador mediante Dropbox Sign (laborales, mercantiles o de alto valor) sean **impugnados judicialmente** por una de las partes, perdiendo la presunción legal del Art. 53 y obligando a costosas pericias técnicas bajo los Arts. 54 y 55, o que se interprete publicidad engañosa (Constitución Art. 54) si se promociona como "legalmente vinculante" sin advertir la diferencia frente a la firma certificada ecuatoriana.
* **Acción propuesta:** Implementar una **advertencia legal localizada para Ecuador** en los flujos de envío de Dropbox Sign diferenciando firma electrónica simple vs. firma certificada (y ofreciendo integración vía API con entidades de certificación acreditadas en Ecuador o revalidación bajo el Art. 28).
* **Responsable de ejecución:** Departamento Legal / Producto (Localización LATAM) e Ingeniería de Integraciones (Dropbox Sign API).
* **Evidencia de cumplimiento (qué se revisaría):**
  1. Aviso legal publicado en la interfaz en español (ES-LA) y en los Términos del Servicio sobre alcance probatorio en Ecuador.
  2. Documentación técnica o conector API habilitado para adjuntar o validar certificados emitidos por entidades acreditadas ante ARCOTEL/CONATEL.

---

### Hallazgo 2: Ausencia de Contrato de Encargo de Tratamiento (DPA) adaptado a la LOPDP para clientes corporativos y falta de información previa al firmante
* **Proceso de la empresa:** Empresas ecuatorianas (RR. HH., Ventas, Legal) cargan documentos con datos personales (incluidos datos sensibles) en **Dropbox Sign** y recaban datos de firmantes externos (nombre, correo, teléfono para SMS, registros de auditoría).
* **Obligación legal:**
  * La **LOPDP** exige que la relación entre responsable (empresa cliente) y encargado (Dropbox Sign) se regule mediante un **contrato** que fije instrucciones, prohíba usos distintos y ordene devolver o destruir los datos al finalizar el servicio (**Art. 34**), además de contratos de confidencialidad con todo el personal (**Art. 47 num. 10**).
  * Asimismo, el **Art. 12** de la LOPDP y los **Arts. 48–49** de la Ley de Comercio Electrónico exigen informar previamente al titular/usuario de manera clara y comprobable sobre finalidades, tiempo de conservación, transferencias internacionales y mecanismos para ejercer derechos (acceso, rectificación, eliminación en 15 días, Art. 13).
* **Riesgo identificado:** Incurrir en **infracciones graves** bajo la LOPDP (**Art. 68 num. 9** y **Art. 70 num. 2, 3 y 6**), sancionables con multas de **0.7% a 1%** del volumen de negocio (**Art. 71–72**), así como invalidez del consentimiento electrónico.
* **Acción propuesta:** Incorporar un **Anexo de Tratamiento de Datos (DPA) específico para Ecuador** en los planes Business/Enterprise y API de Dropbox Sign, y añadir un enlace visible al aviso de privacidad conforme al Art. 12 en el correo y pantalla de firma del destinatario.
* **Responsable de ejecución:** Departamento Legal y Privacidad, y Equipo de Producto de Dropbox Sign.
* **Evidencia de cumplimiento (qué se revisaría):**
  1. Texto del DPA publicado y registros electrónicos de aceptación por parte de clientes corporativos.
  2. Captura y flujo funcional de la pantalla de firma mostrando el aviso de privacidad del Art. 12 en español antes de enviar la firma.
  3. Registros de acuerdos de confidencialidad firmados con el personal con acceso a sistemas.

---

### Hallazgo 3: Transferencia internacional de documentos firmados, eventual exposición a integraciones de IA y plazos de notificación de brechas
* **Proceso de la empresa:** Almacenamiento de documentos firmados en servidores fuera de Ecuador (opción de residencia de datos global), sincronización con la nube de Dropbox (donde existen integraciones de IA de terceros como ChatGPT, Claude, Gemini, Copilot) y gestión de incidentes de seguridad.
* **Obligación legal:**
  * La **LOPDP** exige que toda **transferencia internacional** cuente con país de nivel adecuado (**Art. 56**), garantías adecuadas vinculantes (**Art. 57**) o Normas Corporativas Vinculantes (**Art. 58**), y que la comunicación a terceros (como plataformas de IA) cuente con consentimiento informado y contrato (**Arts. 33 y 35**).
  * Ante una vulneración de seguridad, el **Art. 43** impone un plazo máximo de **2 días** para que el encargado notifique al responsable y **5 días** para que el responsable notifique a la Autoridad de Protección de Datos y ARCOTEL (y **3 días** al titular según el **Art. 46**).
* **Riesgo identificado:** Transferencia o comunicación ilícita de contratos confidenciales y datos personales hacia terceros sin base habilitante (**Art. 68 num. 3** y **Art. 70 num. 7**), o sanción grave por notificación tardía de brechas (**Art. 68 num. 7–8** y **Art. 70 num. 9**), con multas de **0.7% a 1%** del volumen de negocio.
* **Acción propuesta:** Formalizar garantías contractuales vinculantes para transferencias internacionales desde Ecuador, mantener **desactivadas por defecto** las integraciones de IA externas sobre carpetas de documentos firmados (protección por defecto, **Art. 39**), y adecuar el protocolo de respuesta a incidentes (SOC) a los plazos de **2, 3 y 5 días**.
* **Responsable de ejecución:** Oficial de Seguridad de la Información (CISO / SOC) y Delegado de Protección de Datos (DPO).
* **Evidencia de cumplimiento (qué se revisaría):**
  1. Instrumento jurídico de transferencia internacional y registro en el Registro Nacional de Protección de Datos Personales (Art. 51 y 59).
  2. Configuración predeterminada del panel de administración verificando que las apps de IA de terceros requieren autorización explícita (*opt-in*).
  3. Manual de respuesta a incidentes con flujos de alerta temprana ajustados a 48 horas (2 días) y 72/120 horas (3 y 5 días).

---

## Decisión Prioritaria (Pregunta Clave de Exposición)

> **¿Qué debería hacer primero la empresa, por qué y cómo comprobarían que lo hizo?**

### 1. Hallazgo priorizado
Se prioriza atender en primer lugar el **Hallazgo 1 (Adecuación de validez jurídica de firma en Ecuador)** de forma conjunta con la **base contractual del Hallazgo 2 (DPA y aviso Art. 12)**, destacando como **acción #1 inmediata** la **adecuación legal y técnica de la firma electrónica para Ecuador**.

### 2. Comparación de dos acciones posibles para el Hallazgo 1
* **Acción A — Operar únicamente con firma electrónica simple y advertencia informativa en los Términos de Servicio:**
  * *Ventajas:* Despliegue inmediato sin desarrollo técnico; útil para acuerdos privados de bajo riesgo donde las partes acepten libremente el método (Art. 28, inc. 3 de la Ley de Comercio Electrónico).
  * *Desventajas:* No otorga la presunción legal del **Art. 53**, deja vulnerables los contratos corporativos ante impugnaciones judiciales y limita la adopción en sectores regulados o contratación formal en Ecuador.
* **Acción B — Habilitar advertencia localizada de alcance probatorio + integración vía Dropbox Sign API con Entidad de Certificación acreditada en Ecuador (o mecanismo de revalidación del Art. 28):**
  * *Ventajas:* Cumple simultáneamente con el deber de información veraz al consumidor (Constitución Art. 52 y 54), preserva el flujo ágil de Dropbox Sign para documentos internos y habilita **validez probatoria plena con presunción legal (Art. 53)** para contratos críticos en Ecuador.
  * *Desventajas:* Requiere esfuerzo inicial de desarrollo e integración con proveedores locales acreditados ante ARCOTEL.

### 3. Decisión y Justificación
**Qué debería hacer primero la empresa:** Ejecutar la **Acción B** (comenzando de inmediato con la advertencia localizada de alcance legal en Ecuador mientras se despliega el conector API con entidades acreditadas locales).
**Por qué:** El propósito central de **Dropbox Sign** es ofrecer documentos firmados con respaldo legal; si los contratos firmados en Ecuador carecen de presunción de validez ante un tribunal (Art. 53) o inducen a error al usuario respecto a la normativa ecuatoriana (Constitución Art. 54), se compromete el núcleo mismo del servicio y la confianza comercial en el país.

### 4. Cómo se comprobaría que lo hizo
1. **Verificación en interfaz y términos:** Inspeccionar la versión en español (ES-LA) de la pantalla de solicitud de firma y los Términos de Servicio para confirmar que distinguen explícitamente entre firma simple con registro de auditoría y firma certificada acreditada en Ecuador.
2. **Verificación técnica de integración:** Revisar la documentación de **Dropbox Sign API** y probar en modo *sandbox* el flujo de firma adjuntando o validando un certificado emitido por una entidad acreditada en Ecuador.
3. **Verificación de cumplimiento paralelo (DPA):** Confirmar la disponibilidad del Anexo de Tratamiento de Datos (DPA) adaptado a la LOPDP en el portal legal de Dropbox.
