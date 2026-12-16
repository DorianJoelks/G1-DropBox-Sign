# Guía Personal de Sustentación y Defensa Oral: Dropbox Sign en Ecuador

> **Propósito de este documento:** Material de estudio personal para dominar el contexto jurídico de cada ley ecuatoriana aplicada al proyecto, entender exactamente **por qué y cómo aplica a Dropbox Sign**, responder con seguridad la **pregunta clave de exposición** y defender las repreguntas del docente o de otros grupos.

---

## 1. Tesis Central del Proyecto (En 30 Segundos)
**Dropbox Sign** es una plataforma SaaS de gestión de documentos firmados electrónicamente que ya cumple estándares internacionales (AES-256, SOC 2 Tipo II, ISO 27001, eIDAS/QES). Sin embargo, **operar legalmente en Ecuador no es automático**:
1. Su firma electrónica simple vale como **prueba** (Art. 52 Ley de Comercio Electrónico), pero **no goza de presunción legal** porque Dropbox Sign no está acreditado ante **ARCOTEL** ni revalida sus certificados en el país (Art. 53).
2. Al ofrecer servicios en Ecuador (incluso con su plan gratuito de 3 firmas/mes), queda sujeta a la **LOPDP**, a la nueva **Ley Orgánica para el Fortalecimiento de la Ciberseguridad (mayo de 2026)** como Prestador de Servicios Digitales (PSD) y al **COIP**.
3. Si contrata con entidades públicas o privados que manejan recursos o información pública, se activa la **LOTAIP (2023)**, cuyo incumplimiento puede suspender al proveedor del **Registro Único de Proveedores (RUP)**.

---

## 2. Contexto y Aplicación de las 7 Leyes Ecuatorianas (Guía para Contestar)

### Eje 1: Código Orgánico Integral Penal (COIP)
* **Contexto de la ley:** Tipifica los delitos contra la intimidad y contra la seguridad de los activos de los sistemas de información y comunicación, además de regular cómo se recaba prueba digital.
* **¿Cómo aplica a Dropbox Sign?**
  * **Protege la plataforma:** Si un tercero intercepta un enlace de firma (*phishing*, Art. 230), accede sin permiso a cuentas (Art. 234), altera o borra documentos firmados (Art. 232) o filtra bases de datos de firmantes (Art. 229), comete delito penal en Ecuador.
  * **Novedad clave (Reforma mayo 2026 al Art. 232):** Antes, cualquier prueba de penetración (*pentesting*) podía rozar el tipo penal de ataque a sistemas. Hoy, la reforma exime expresamente de delito al ***hacking* ético autorizado** con consentimiento expreso del titular y bajo la Ley de Ciberseguridad.
  * **Validez del contenido digital (Art. 500):** Los PDFs firmados y los *audit trails* son contenido digital admisible en juicio, pero ninguna autoridad puede interceptarlos sin orden judicial previa (Art. 476).

### Eje 2: Ley Orgánica de Protección de Datos Personales (LOPDP — 2021, reformada en 2026)
* **Contexto de la ley:** Desarrolla los Arts. 66.19 y 92 de la Constitución. Protege los datos personales de personas naturales y sigue el modelo europeo (GDPR), pero con plazos propios y multas sobre el volumen de negocio.
* **¿Cómo aplica a Dropbox Sign?**
  * **No necesita oficina en Ecuador para quedar sujeta:** Por el **Art. 3 num. 3**, basta con ofrecer servicios a residentes en Ecuador (gratis o pagados).
  * **Doble rol:** Es **Responsable** por los datos de cuenta y facturación del usuario que se registra; y es **Encargado** cuando una empresa ecuatoriana sube contratos con datos de sus empleados o clientes para firmarlos. Esto exige obligatoriamente un **contrato de encargo / DPA (Art. 34)** y confidencialidad con el personal (Art. 47.10).
  * **Plazos de brechas (Reforma mayo 2026 al Art. 43):** Si hay una filtración de documentos firmados: el **Encargado** avisa al cliente en **2 días**; el **Responsable** avisa a la Autoridad de Protección de Datos, al órgano de control y al **CSIRT correspondiente** en **5 días**, y al **titular** en **3 días** (Art. 46).
  * **Transferencia internacional (Arts. 55–60):** Guardar contratos en servidores de EE. UU. o usar integraciones externas de IA exige país adecuado, garantías contractuales vinculantes o autorización.
  * **Sanciones:** 0.1%–0.7% (leves, Art. 71) y 0.7%–1% (graves, Art. 72). Si no tiene domicilio en Ecuador, se notifica a la autoridad de su país de origen (Art. 72 inc. final).

### Eje 3: Ley de Comercio Electrónico, Firmas Electrónicas y Mensajes de Datos (2002)
* **Contexto de la ley:** Otorga equivalencia funcional al mensaje de datos frente al papel (Art. 2) y a la firma electrónica frente a la manuscrita (Art. 14).
* **¿Cómo aplica a Dropbox Sign? (El corazón del proyecto):**
  * **¿Por qué Dropbox Sign NO es una Entidad Certificadora en Ecuador?** Porque el Art. 29 exige autorización expresa de la autoridad ecuatoriana de telecomunicaciones (**ARCOTEL** bajo la Norma Técnica ARCOTEL-2024-0176). Dropbox Sign no consta en ese catastro.
  * **Diferencia entre Art. 52 y Art. 53 (¡Pregunta fija de examen!):**
    * Bajo el **Art. 52**, una firma de Dropbox Sign SÍ es un **medio de prueba** en juicio, pero si la otra parte la impugna, quien presenta el documento debe probar técnicamente su autenticidad (Art. 54).
    * Bajo el **Art. 53**, solo la firma emitida por una **ECI acreditada ante ARCOTEL** goza de **presunción legal** de autoría e integridad (se presume verdadera salvo prueba en contrario).
  * **Solución legal para certificados extranjeros (eIDAS/QES):** El **Art. 28** y la **Disposición General Primera** permiten **revalidar** certificados extranjeros a través de una ECI acreditada en Ecuador.

### Eje 4: Ley Orgánica de Transparencia y Acceso a la Información Pública (LOTAIP — 2023)
* **Contexto de la ley (¡Ojo con la actualización!):** La LOTAIP vigente fue aprobada el **31 de enero de 2023** y **derogó expresamente** la antigua LOTAIP de 2004 (Disposición Derogatoria Primera). Amplía los principios de transparencia activa, pasiva, colaborativa y focalizada bajo la rectoría de la **Defensoría del Pueblo** (Art. 12).
* **¿Cómo aplica a Dropbox Sign?**
  * **Aplicabilidad condicionada (Art. 8):** No aplica a contratos puramente privados entre dos empresas privadas. **Sí aplica** cuando Dropbox Sign es usado por entidades del sector público (Art. 8.1), empresas con participación estatal (Art. 8.2), personas jurídicas privadas que manejen recursos públicos (Art. 8.3), concesionarios o contratistas de servicios públicos (Art. 8.4), ONGs con convenios públicos (Art. 8.5) o **privados que posean información pública** (Art. 8.9).
  * **Protección de contratos privados y datos personales (Art. 4.5 y Art. 9):** La ley protege como **Información Confidencial** los datos personales (remitiendo a la LOPDP), la privacidad, los intereses comerciales legítimos, patentes, derechos de autor y secretos comerciales.
  * **Custodia e integridad (Art. 10):** Prohíbe alterar, ocultar o destruir archivos públicos digitales y hace personal y solidariamente responsable a quien los administre o conserve.
  * **Disociación y entrega en 10 días (Arts. 5.4, 34 y 37):** Si un contrato público firmado en Dropbox Sign contiene cédulas o datos personales, no se niega todo el documento: se entrega en **10 días** (+5 de prórroga) una **versión pública** tachando/disociando lo confidencial.
  * **Sanción clave para privados (Art. 43):** A diferencia de la ley derogada de 2004, la LOTAIP 2023 sanciona a los representantes legales de **sujetos obligados de derecho privado** que incumplan transparencia activa o pasiva con la **suspensión del Registro Único de Proveedores (RUP)** mientras dure el incumplimiento (y a ONGs con inhabilitación para proyectos estatales).

### Eje 5: Propiedad Intelectual (Constitución + Ley de Comercio Electrónico + COESCCI)
* **Contexto:** Reconocida en el Art. 322 de la Constitución y desarrollada en el Código Ingenios (COESCCI, R.O.S. 899 de 2016, citado en la LOPDP).
* **¿Cómo aplica a Dropbox Sign?** Protege tanto el software de Dropbox (código, API, SDKs, marca) como la titularidad de los documentos y anexos cargados por los usuarios (Art. 4 Ley de Comercio Electrónico y Art. 4.5.d LOTAIP 2023). *(Nota transparente: el texto íntegro del COESCCI no está cargado en el cuaderno).*

### Eje 6: Contratos de Software (Proveedor y Contratante)
* **Contexto:** Libertad de contratación (Art. 66.16 CRE), validez de contratos electrónicos (Art. 45 Ley Comercio Electrónico) e incorporación por remisión de términos enlazados (Art. 3).
* **¿Cómo aplica a Dropbox Sign?**
  * Como **proveedor**, Dropbox valida sus Términos y Privacidad mediante enlace (Art. 3), pero frente a consumidores finales en Ecuador rige el domicilio del consumidor (Art. 47) y no puede eludir su esfera de control bajo el principio de responsabilidad compartida.
  * Como **contratante**, una empresa ecuatoriana debe exigir: DPA bajo Art. 34 LOPDP, punto de contacto técnico permanente y entrega de auditorías/certificaciones internacionales (Art. 20-I num. 2 Ley de Ciberseguridad).

### Eje 7: Ley Orgánica para el Fortalecimiento de la Ciberseguridad (Mayo de 2026)
* **Contexto de la ley:** Publicada en el **Quinto Suplemento del R.O. Nº 290 del 22 de mayo de 2026**. Regula la ciberseguridad nacional, crea el **CSIRT Nacional** (articulado con EcuCERT de ARCOTEL) y regula por primera vez a los proveedores cloud.
* **¿Cómo aplica a Dropbox Sign?**
  * **Es un PSD por definición legal (Art. 2 num. 17):** Incluye explícitamente a *servicios en la nube y centros de datos*.
  * **Responsabilidad compartida (Art. 20-A.2 y Art. 20-I):** Dropbox responde por los componentes bajo su esfera de control (infraestructura, cifrado, disponibilidad, gestión de riesgos, cumplimiento de LOPDP, punto de contacto técnico y reporte oportuno de incidentes al cliente).
  * **Multas severas (Arts. 20-R a 20-U):** 0.1%–0.7% (leves), 0.7%–1% (graves) y **1%–1.5% del volumen de negocio** por infracciones muy graves como **ocultar incidentes críticos o no informar ciberataques/brechas que afecten derechos de terceros**, además de restricciones para contratar con el Estado (Art. 20-W).

---

## 3. Respuesta Modelo a la Pregunta Clave de Exposición

> **Pregunta:** *¿Qué debería hacer primero la empresa, por qué y cómo comprobarían que lo hizo?*

1. **¿Qué debe hacer primero?**  
   Integrar mediante la **Dropbox Sign API** la compatibilidad con certificados de firma electrónica emitidos por **Entidades de Certificación de Información (ECI) acreditadas ante ARCOTEL** (o suscribir un convenio de revalidación de sus certificados extranjeros conforme al Art. 28 y Disposición General Primera de la Ley de Comercio Electrónico).
2. **¿Por qué?**  
   Porque sin certificación acreditada ante ARCOTEL, las firmas de Dropbox Sign solo tienen valor de prueba simple (Art. 52) y **carecen de presunción legal de autoría e inalterabilidad (Art. 53)**. Si un firmante impugna un contrato en Ecuador, el cliente pierde certeza jurídica inmediata y no puede desmaterializar documentos (Art. 7). Es el bloqueo comercial y legal número uno antes de vender en el país.
3. **¿Cómo comprobaríamos que lo hizo?**  
   (a) Verificando el convenio o conector técnico con una ECI listada en el catastro oficial de ARCOTEL; (b) firmando un documento de prueba en Dropbox Sign y validándolo en el portal oficial **FirmaEC** con resultado íntegro y válido; y (c) revisando la actualización de los términos legales para Ecuador.

---

## 4. Banco de Repreguntas Probables (Defensa Rápida)
* **¿Dropbox Sign es ilegal en Ecuador si no está acreditada ante ARCOTEL?**  
  *Respuesta:* No es ilegal; sus firmas son válidas como principio general y admisibles como medio de prueba (Arts. 14 y 52), pero **no tienen la presunción legal del Art. 53** ni sirven para desmaterialización o trámites que exijan firma certificada ante ARCOTEL.
* **¿Qué cambió con la LOTAIP 2023 respecto a los proveedores privados?**  
  *Respuesta:* Derogó la ley de 2004 y en su **Art. 43** estableció que los representantes legales de sujetos obligados de derecho privado que incumplan transparencia activa o pasiva son sancionados con la **suspensión del Registro Único de Proveedores (RUP)** mientras dure el incumplimiento.
* **¿Por qué la Ley de Ciberseguridad de 2026 no responsabiliza a Dropbox por todo lo que haga el cliente?**  
  *Respuesta:* Porque el **Art. 20-A num. 2** y el **Art. 20-I** aplican el **principio de responsabilidad compartida**: Dropbox responde únicamente por los elementos bajo su esfera de control (infraestructura cloud, cifrado, disponibilidad y reporte de incidentes sobre sus recursos).
