# 03. Hallazgos, Priorización y Guía del Mapa en Canvas

## 1. Matriz de Hallazgos Trazables

### Hallazgo 1: Brecha de validez probatoria privilegiada de las firmas de Dropbox Sign en Ecuador
* **Proceso de la empresa:** Solicitud, emisión y custodia de firmas electrónicas simples y certificados extranjeros (eIDAS/QES) a través de la aplicación web y la API de Dropbox Sign.
* **Obligación legal:** Para que una firma electrónica goce de **presunción legal de autoría e inalterabilidad** en juicio en Ecuador, debe estar certificada por una **Entidad de Certificación de Información (ECI) acreditada ante ARCOTEL** o revalidada por una ECI acreditada (Ley de Comercio Electrónico, Arts. 28, 29, 53 y Disposición General Primera; Norma Técnica ARCOTEL-2024-0176).
* **Riesgo identificado:** Las firmas generadas únicamente con Dropbox Sign se admiten solo como medio de prueba simple (Art. 52), sin presunción legal (Art. 53), exponiendo a los clientes ecuatorianos a impugnaciones judiciales donde deban costear peritajes técnicos (Art. 54), además de impedir la desmaterialización válida de documentos físicos (Art. 7).
* **Acción propuesta:** Integrar mediante **Dropbox Sign API** un flujo de firma compatible con **certificados acreditados ante ARCOTEL** (ej. Security Data, ANF AC, UANATACA, Banco Central) o suscribir un convenio de revalidación de certificados con una ECI nacional, complementado con verificación en **FirmaEC**.
* **Quién ejecuta:** Equipo de Producto / Ingeniería de Integraciones (API) y Departamento Legal de Dropbox.
* **Evidencia de cumplimiento:** Documentación técnica del conector/API con ECI acreditada ante ARCOTEL, contrato de revalidación vigente y prueba exitosa de validación de un PDF firmado en el portal oficial **FirmaEC**.

---

### Hallazgo 2: Falta de Anexo de Tratamiento de Datos (DPA) adaptado a la LOPDP y transferencia internacional sin garantías locales
* **Proceso de la empresa:** Almacenamiento en la nube global de documentos firmados (contratos laborales, NDA, fichas con datos personales) y eventual acceso por terceros integrados.
* **Obligación legal:** Regular la relación B2B mediante un contrato de encargo de tratamiento con instrucciones claras y devolución/destrucción al término (LOPDP Art. 34), suscribir confidencialidad con el personal (Art. 47 num. 10), informar previamente (Art. 12) y respaldar las transferencias internacionales fuera de Ecuador (Arts. 55–60).
* **Riesgo identificado:** Sanciones por infracciones graves de **0.7% a 1%** del volumen de negocio (LOPDP Arts. 68, 70 y 72) por ausencia de contratos de confidencialidad/encargo o por transferencia internacional de datos sin garantías adecuadas ni registro en el Registro Nacional.
* **Acción propuesta:** Publicar un **Anexo de Tratamiento de Datos (DPA) específico para Ecuador** alineado con los Arts. 34, 35, 43 y 47 de la LOPDP, respaldar las transferencias internacionales mediante garantías contractuales vinculantes (Art. 57) y habilitar opciones de residencia de datos documentadas.
* **Quién ejecuta:** Departamento Legal, Privacidad y Delegado de Protección de Datos (DPO).
* **Evidencia de cumplimiento:** Texto del DPA publicado en los Términos de Dropbox Sign, registros electrónicos (*logs*) de aceptación contractual por clientes corporativos y constancia de inscripción en el Registro Nacional de Protección de Datos Personales.

---

### Hallazgo 3: Desalineación en notificación de incidentes de seguridad ante autoridades ecuatorianas (CSIRT y APDP)
* **Proceso de la empresa:** Monitoreo de seguridad, gestión de registros de auditoría (*audit trail*) y respuesta ante brechas sobre documentos custodiados en Dropbox Sign.
* **Obligación legal:** Notificar vulneraciones de seguridad en **5 días** a la Autoridad de Protección de Datos, al órgano de control y al **CSIRT correspondiente** (LOPDP Art. 43 reformado en may-2026) y en **3 días** al titular (Art. 46); como encargado, avisar al cliente en **2 días** (Art. 43). Bajo la **Ley de Ciberseguridad (2026)**, como Prestador de Servicios Digitales (PSD), debe informar oportunamente incidentes al contratante y mantener un **punto de contacto técnico permanente** (Art. 20-I nums. 3–5).
* **Riesgo identificado:** Multas acumulativas de **0.7% a 1%** (LOPDP Art. 72) y de **1% a 1.5%** del volumen de negocio por infracción muy grave en ciberseguridad al ocultar incidentes críticos o no informar brechas causadas por ciberataques (Ley de Ciberseguridad Art. 20-R y Art. 20-U), además de restricciones para contratar con el Estado (Art. 20-W).
* **Acción propuesta:** Actualizar el *Incident Response Plan* de Dropbox Sign para incluir los plazos de **2, 3 y 5 días**, designar el punto de contacto técnico permanente en contratos corporativos y habilitar el canal de reporte al **CSIRT Nacional / EcuCERT**.
* **Quién ejecuta:** Equipo de Seguridad de la Información (SOC) y DPO.
* **Evidencia de cumplimiento:** Procedimiento operativo de respuesta a incidentes actualizado, bitácora de simulacro de notificación con marcas de tiempo y cláusula de contacto técnico 24/7 en contratos B2B.

---

### Hallazgo 4: Riesgo de incumplimiento de custodia, disociación y suspensión del RUP al contratar con sujetos obligados por la LOTAIP (2023)
* **Proceso de la empresa:** Gestión y archivo digital de contratos y documentos firmados cuando el cliente es una entidad pública ecuatoriana o una persona jurídica privada que maneja recursos públicos, presta servicios públicos o posee información pública (LOTAIP Art. 8).
* **Obligación legal:** Garantizar la custodia íntegra sin alteración ni destrucción de documentos públicos digitales y la protección de datos personales contenidos (LOTAIP Art. 10), facilitar la entrega en formatos digitales/datos abiertos dentro de **10 días** (+5 de prórroga, Art. 34) y permitir generar **versiones públicas con disociación** cuando un documento mezcle información pública y confidencial/reservada (Art. 5.4 y Art. 37).
* **Riesgo identificado:** Responsabilidad solidaria por pérdida o alteración documental (Art. 10), responsabilidad administrativa/civil/penal del representante legal (Art. 39) y, para **sujetos obligados de derecho privado**, **suspensión del Registro Único de Proveedores (RUP)** mientras dure el incumplimiento de transparencia activa o pasiva (LOTAIP Art. 43).
* **Acción propuesta:** Incorporar en los planes corporativos/gubernamentales de Dropbox Sign políticas de retención inalterable, exportación en formatos abiertos y herramientas de tachado/disociación previa de datos personales antes de publicar o entregar documentos contractuales.
* **Quién ejecuta:** Equipo de Producto (Configuración Enterprise) y Área Comercial Sector Público / Cumplimiento.
* **Evidencia de cumplimiento:** Guía de configuración de retención y exportación en formatos abiertos, demostración funcional de generación de versión pública disociada y cláusula de custodia documental en contratos con clientes sujetos al Art. 8 de la LOTAIP.

---

## 2. Decisión Prioritaria (Pregunta Clave de Exposición)

> **Pregunta:** *¿Qué debería hacer primero la empresa, por qué y cómo comprobarían que lo hizo?*

### Hallazgo Elegido como Prioridad #1: **Hallazgo 1 (Validez jurídica y presunción probatoria de la firma electrónica en Ecuador)**

### Comparación de Dos Acciones Posibles

| Criterio | Acción A: Operar tal como está (solo firma electrónica simple / eIDAS) | Acción B (Elegida): Integrar ECI acreditada ante ARCOTEL vía API o revalidación |
| :--- | :--- | :--- |
| **Cobertura legal en Ecuador** | Entra solo como medio de prueba simple (Art. 52 Ley Comercio Electrónico). | Goza de **presunción legal** de autoría e integridad (Art. 53) y habilita desmaterialización (Art. 7). |
| **Riesgo para el cliente** | Alto: si la contraparte niega la firma, el cliente debe probar técnicamente su validez (Art. 54). | Bajo: se invierte la carga de la prueba; la firma se valida directamente en **FirmaEC**. |
| **Viabilidad técnica y comercial** | Nula barrera inicial, pero bloquea adopción en sector público, banca, notarías y contratos críticos. | Alta viabilidad usando la **Dropbox Sign API** existente o mediante convenio de revalidación (Disp. Gen. 1ª). |

### Justificación de la Elección
**Dropbox Sign debe ejecutar primero la Acción B** porque su propuesta de valor central (*"acuerdos legalmente vinculantes"*) pierde fuerza en Ecuador si el documento firmado carece de la presunción legal del **Art. 53 de la Ley de Comercio Electrónico**. Resolver la compatibilidad con entidades acreditadas por **ARCOTEL** (o revalidar sus certificados conforme al Art. 28 y Disposición General Primera) es el habilitador comercial y jurídico indispensable antes de escalar ventas corporativas o gubernamentales en el país.

### ¿Cómo Comprobaríamos que lo Hizo?
1. Verificando la publicación oficial del conector o alianza con una **ECI acreditada en el catastro de ARCOTEL**.
2. Ejecutando una prueba real de firma de un documento PDF desde Dropbox Sign y validándolo en la plataforma oficial **FirmaEC** (comprobando resultado válido sin alteraciones y trazabilidad del certificado).
3. Revisando la actualización de la página legal de Dropbox Sign (`sign.dropbox.com/es-LA/`) donde se indique expresamente el alcance y soporte para Ecuador.

---

## 3. Guía de Relaciones para `Mapa-de-debida-diligencia.canvas`
Al construir el archivo Canvas en Obsidian, vincular cada tarjeta a las notas anteriores usando estas conexiones etiquetadas:
* `[01-Caracterizacion: Flujo de firma simple y eIDAS]` $\xrightarrow{\text{se sustenta en}}$ `[02-Marco: Ley Comercio Electrónico Arts. 52-53]`
* `[01-Caracterizacion: Flujo de firma simple y eIDAS]` $\xrightarrow{\text{genera un riesgo de}}$ `[03-Hallazgos: Hallazgo 1 - Falta de presunción probatoria]`
* `[03-Hallazgos: Acción B - Integración ECI ARCOTEL]` $\xrightarrow{\text{reduce el riesgo de}}$ `[03-Hallazgos: Impugnación judicial Art. 54]`
* `[03-Hallazgos: Acción B - Integración ECI ARCOTEL]` $\xrightarrow{\text{se verifica mediante}}$ `[Evidencia: Validación exitosa en FirmaEC]`
* `[01-Caracterizacion: Custodia nube global y API]` $\xrightarrow{\text{genera un riesgo de}}$ `[03-Hallazgos: Hallazgo 2 - Transferencia y falta de DPA LOPDP]`
* `[01-Caracterizacion: Gestión de contratos con sector público/privado]` $\xrightarrow{\text{se sustenta en}}$ `[02-Marco: LOTAIP 2023 Arts. 8, 10, 37 y 43]`
* `[01-Caracterizacion: Monitoreo e historial de auditoría]` $\xrightarrow{\text{se sustenta en}}$ `[02-Marco: Ley Ciberseguridad 2026 Art. 20-I y LOPDP Art. 43]`
