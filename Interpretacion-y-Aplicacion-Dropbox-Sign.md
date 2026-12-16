# Interpretación y Aplicación Legal para Dropbox Sign en Ecuador

Este documento realiza el **match directo (1 a 1)** con cada artículo transcrito literalmente en [[Leyes-y-Articulos-Literales-Ecuador]], explicando su **interpretación jurídica** en el contexto ecuatoriano y **cómo aplica operativamente a Dropbox Sign** como sistema de gestión de documentos firmados.

---

## Tabla de Match Rápido (Leyes vs. Dropbox Sign)

| Código | Norma y Artículo | Eje del Taller | Nivel de Aplicación a Dropbox Sign | Enlace Literal |
| :--- | :--- | :--- | :--- | :--- |
| `[LEY-01]` | Constitución Art. 18.2 | Eje 4 (Transparencia) | Condicionada (si opera con sector público) | [[Leyes-y-Articulos-Literales-Ecuador#[LEY-01] Acceso a la información pública (Constitución)\|Ver literal]] |
| `[LEY-02]` | Constitución Arts. 52, 54 | Eje 6 (Contratos) | Directa (usuarios/consumidores) | [[Leyes-y-Articulos-Literales-Ecuador#[LEY-02] Derechos de las personas usuarias y consumidoras (Constitución)\|Ver literal]] |
| `[LEY-03]` | Constitución Art. 66 (16, 19, 21, 25) | Ejes 2 y 6 | Directa (derechos fundamentales) | [[Leyes-y-Articulos-Literales-Ecuador#[LEY-03] Derechos de libertad, contratación, protección de datos y correspondencia (Constitución)\|Ver literal]] |
| `[LEY-04]` | Constitución Arts. 91, 92 | Ejes 2 y 4 | Directa (hábeas data) / Condicionada (acceso) | [[Leyes-y-Articulos-Literales-Ecuador#[LEY-04] Garantías jurisdiccionales de acceso a la información y hábeas data (Constitución)\|Ver literal]] |
| `[LEY-05]` | Constitución Art. 322 | Eje 5 (Propiedad Intelectual) | Directa (software y documentos) | [[Leyes-y-Articulos-Literales-Ecuador#[LEY-05] Propiedad intelectual (Constitución)\|Ver literal]] |
| `[LEY-06]`–`[LEY-11]` | COIP Arts. 178, 180, 229, 230, 232, 234, 476 | Eje 1 (Delitos Informáticos) | Directa (protección penal y deber de cooperación) | [[Leyes-y-Articulos-Literales-Ecuador#II. Eje 1: Código Orgánico Integral Penal (COIP)\|Ver literales]] |
| `[LEY-12]`–`[LEY-19]` | LOPDP Arts. 3, 4, 12, 20, 33–35, 37, 39, 43, 46–48, 56–59, 68, 70–72 | Eje 2 (Protección de Datos) | **Crítica / Directa** (incluso sin sede local) | [[Leyes-y-Articulos-Literales-Ecuador#III. Eje 2: Ley Orgánica de Protección de Datos Personales (LOPDP)\|Ver literales]] |
| `[LEY-20]`–`[LEY-25]` | LCE Arts. 2–5, 8, 13–16, 28–31, 40–41, 45, 47–50, 52–55, D.G. 1ª | Ejes 3 y 6 (Firmas y Contratos) | **Crítica / Directa** (validez y presunción probatoria) | [[Leyes-y-Articulos-Literales-Ecuador#IV. Ejes 3 y 6: Ley de Comercio Electrónico, Firmas y Mensajes de Datos\|Ver literales]] |
| `[LEY-26]` | LOTAIP (2023) Arts. 1, 2, 14, 34, 35 y Regl. (2024) Arts. 2, 26 | Eje 4 (Transparencia) | Condicionada (clientes públicos/privados con fondos públicos) | [[Leyes-y-Articulos-Literales-Ecuador#V. Eje 4: Ley Orgánica de Transparencia y Acceso a la Información Pública (LOTAIP)\|Ver literal]] |
| `[LEY-27]` | COESCCI Arts. 114, 118, 120, 560, 569 y SENADI | Eje 5 (Propiedad Intelectual) | Directa (protección del software y SDKs de Dropbox Sign) | [[Leyes-y-Articulos-Literales-Ecuador#VI. Eje 5: Propiedad Intelectual (Referencia en fuentes del cuaderno)\|Ver literal]] |
| `[LEY-28]`–`[LEY-30]` | Ley Ciberseguridad (2026) Art. 2.17, 20-A, 20-H, 20-I, 20-Q a 20-U | Eje 7 (Ciberseguridad) | **Directa** (calificación como PSD) | [[Leyes-y-Articulos-Literales-Ecuador#VII. Eje 7: Ley Orgánica para el Fortalecimiento de la Ciberseguridad (2026)\|Ver literales]] |

---

## I. Constitución de la República del Ecuador

### Match `[LEY-01]` — Acceso a la información pública (Art. 18.2)
* **Interpretación:** Todo ciudadano tiene derecho a acceder a información generada por el Estado o por privados que administren fondos o funciones públicas.
* **Cómo aplica a Dropbox Sign:** Si Dropbox Sign vende licencias a un municipio, ministerio o empresa pública ecuatoriana, los documentos administrativos firmados que se alojen en su nube siguen siendo de acceso público; Dropbox no puede oponer sus políticas internas para bloquear la entrega si el cliente estatal está obligado a transparentarlos.

### Match `[LEY-02]` — Derechos de usuarios y consumidores (Arts. 52 y 54)
* **Interpretación:** Quienes comercializan servicios en Ecuador responden civil y penalmente si el servicio es deficiente o no coincide con lo publicitado.
* **Cómo aplica a Dropbox Sign:** Dropbox Sign publicita en español que sus firmas son *"legalmente vinculantes"* y ofrece *"documentos protegidos contra modificaciones"*. Si un cliente en Ecuador sufre el rechazo de un contrato en un trámite o juicio por no advertirle las diferencias entre firma simple y firma certificada por ARCOTEL, podría reclamar por información engañosa o prestación deficiente.

### Match `[LEY-03]` — Libertad de contratación, datos personales y secreto virtual (Art. 66)
* **Interpretación:** Protege los acuerdos privados (num. 16), exige autorización del titular para tratar datos (num. 19) y declara inviolable la correspondencia y comunicaciones virtuales (num. 21).
* **Cómo aplica a Dropbox Sign:** Ampara el uso de Dropbox Sign en contratos privados B2B/B2C, pero prohíbe estrictamente que la plataforma inspeccione, use o comparta el contenido de los contratos enviados a firmar (por ejemplo, hacia modelos de IA externos) sin autorización expresa del titular o mandato judicial.

### Match `[LEY-04]` — Garantías de acceso y hábeas data (Arts. 91 y 92)
* **Interpretación:** Toda persona puede exigir judicialmente conocer qué datos suyos reposan en archivos privados electrónicos, su origen, destino y tiempo de conservación, y pedir su rectificación o eliminación.
* **Cómo aplica a Dropbox Sign:** Cualquier firmante ecuatoriano (aunque no tenga cuenta paga) cuyos datos queden registrados en el *audit trail* (nombre, correo, IP, marca de tiempo) puede ejercer hábeas data frente al cliente o ante Dropbox.

### Match `[LEY-05]` — Propiedad intelectual (Art. 322)
* **Interpretación:** Reconoce y protege la creación intelectual (software, interfaces, APIs y obras documentales) bajo las condiciones de la ley especializada.
* **Cómo aplica a Dropbox Sign:** Protege tanto el código fuente, SDKs y marca de Dropbox Sign en Ecuador como los documentos confidenciales o creativos que los usuarios suben para firma.

---

## II. Eje 1: Código Orgánico Integral Penal (COIP)

### Match `[LEY-06]` — Violación a la intimidad y circulación restringida (Arts. 178 y 180)
* **Interpretación:** Castiga con 1 a 3 años de prisión a quien acceda, retenga o difunda mensajes de datos o información privada sin consentimiento, así como información legalmente reservada o de menores de edad.
* **Cómo aplica a Dropbox Sign:** Los enlaces de solicitud de firma y los PDF firmados contienen información privada. Una filtración por permisos mal configurados o enlaces compartidos sin autenticación expone a los responsables internos o terceros atacantes a responsabilidad penal, especialmente en el sector Educación (menores) o RR. HH.

### Match `[LEY-07]` — Revelación ilegal de base de datos (Art. 229)
* **Interpretación:** Sanciona con 1 a 3 años de prisión (y de 3 a 5 años si lo comete un contratista o empleado financiero/público) la revelación intencional de información registrada en archivos o bases de datos.
* **Cómo aplica a Dropbox Sign:** Aplica directamente al personal técnico, administradores de cuenta o contratistas que administren los repositorios de documentos firmados o listas de firmantes en Dropbox Sign y divulguen su contenido.

### Match `[LEY-08]` — Interceptación ilegal de datos (Art. 230)
* **Interpretación:** Pena con 3 a 5 años de prisión interceptar transmisiones de datos sin orden judicial y crear páginas o enlaces falsos (*phishing*) que induzcan a error al usuario.
* **Cómo aplica a Dropbox Sign:** Protege a Dropbox Sign frente a ataques *man-in-the-middle* o campañas de *phishing* que suplanten correos de *"Solicitud de firma de Dropbox Sign"* para robar credenciales o documentos en tránsito (respaldando el uso obligatorio de SSL y 2FA).

### Match `[LEY-09]` — Ataque a la integridad de sistemas y *hacking* ético (Art. 232 + Reforma 2026)
* **Interpretación:** Castiga con 3 a 5 años de prisión alterar, borrar o dañar datos o sistemas (5 a 7 años si afectan servicios públicos). Con la reforma de mayo de 2026, las pruebas de penetración (*pentesting*) no son delito si cuentan con consentimiento expreso y cumplen el registro técnico de ciberseguridad.
* **Cómo aplica a Dropbox Sign:** Protege la integridad de los documentos bloqueados tras la firma y del registro de auditoría (*audit trail*). Además, si Dropbox realiza pruebas de seguridad o *bug bounty* sobre infraestructura en Ecuador, debe documentar el consentimiento escrito y el registro del evaluador conforme a la reforma de 2026.

### Match `[LEY-10]` — Acceso no consentido a sistemas (Art. 234)
* **Interpretación:** Sanciona con 3 a 5 años de prisión a quien acceda o permanezca sin autorización en un sistema informático para explotarlo o desviar tráfico.
* **Cómo aplica a Dropbox Sign:** Tipifica la intrusión a cuentas corporativas o APIs de Dropbox Sign mediante credenciales robadas; refuerza la necesidad de autenticación multifactor (2FA) y gestión estricta de *tokens* de API.

### Match `[LEY-11]` — Interceptación por orden judicial (Art. 476)
* **Interpretación:** Solo un juez, a pedido fundamentado de Fiscalía, puede ordenar la interceptación o entrega de datos informáticos en una investigación penal, con obligación de reserva.
* **Cómo aplica a Dropbox Sign:** Dropbox Sign solo puede entregar registros o documentos firmados a autoridades ecuatorianas cuando medie una orden judicial válida, nunca por requerimientos informales.

---

## III. Eje 2: Ley Orgánica de Protección de Datos Personales (LOPDP)

### Match `[LEY-12]` — Ámbito territorial y roles (Arts. 3 y 4)
* **Interpretación:** La LOPDP aplica incluso a empresas **sin domicilio en Ecuador** si ofrecen servicios (pagos o gratuitos) a residentes ecuatorianos (Art. 3.3). Distingue entre *Responsable* (quien decide el fin) y *Encargado* (quien trata datos por cuenta de otro). Además, aclara que *"Entidad Certificadora"* en la LOPDP certifica cumplimiento de privacidad, no firmas electrónicas.
* **Cómo aplica a Dropbox Sign:** Dropbox Sign **está sujeta a la LOPDP desde hoy**, incluso operando con su plan gratuito (3 firmas/mes) desde el exterior. Es **Responsable** de los datos de registro y facturación de sus suscriptores, y **Encargado** cuando empresas ecuatorianas usan Dropbox Sign para gestionar firmas de sus propios empleados o clientes.

### Match `[LEY-13]` — Información previa e IA / perfiles (Arts. 12 y 20)
* **Interpretación:** Exige informar en lenguaje claro los 17 puntos del Art. 12 (finalidad, conservación, transferencias internacionales, contacto del DPO, derechos). El Art. 20 protege frente a decisiones basadas en valoraciones automatizadas.
* **Cómo aplica a Dropbox Sign:** Debe ofrecer avisos de privacidad adaptados a Ecuador (en español) antes de recopilar datos de firmantes que no tienen cuenta previa en Dropbox. Si se conectan asistentes de IA externos (ChatGPT, Claude, Gemini, Copilot) para analizar contratos firmados, debe informarse expresamente y garantizar que no produzcan efectos jurídicos automatizados sin intervención humana.

### Match `[LEY-14]` — Contratos de encargo y acceso de terceros (Arts. 33, 34 y 35)
* **Interpretación:** El acceso del encargado o de terceros subcontratados no se considera cesión ilegal **siempre que exista un contrato escrito** que limite el uso a las instrucciones del responsable y ordene devolver o destruir los datos al terminar el servicio.
* **Cómo aplica a Dropbox Sign:** Todo cliente corporativo en Ecuador (planes Standard, Premium o API) debe contar con un **Anexo de Tratamiento de Datos (DPA)** alineado con el Art. 34 de la LOPDP, regulando también a los subencargados de nube e IA.

### Match `[LEY-15]` — Seguridad y privacidad desde el diseño (Arts. 37 y 39)
* **Interpretación:** Exige medidas técnicas acordes al riesgo (cifrado, disponibilidad, verificación continua) y configurar los sistemas por defecto para tratar solo los datos mínimos necesarios.
* **Cómo aplica a Dropbox Sign:** Sus certificaciones declaradas (**AES-256 en reposo, SSL en tránsito, ISO 27001, SOC 2 Tipo II, 2FA y documentos protegidos contra modificación**) ayudan a cumplir el Art. 37, pero debe mantener verificación continua y desactivar por defecto integraciones de IA o rastreos innecesarios (Art. 39).

### Match `[LEY-16]` — Brechas de seguridad y coordinación CSIRT (Arts. 43 y 46 + Reforma 2026)
* **Interpretación:** Plazos estrictos ante incidentes: **2 días** del encargado al responsable; **5 días** del responsable a la Autoridad de Protección de Datos, órgano de control y (desde mayo 2026) al **CSIRT correspondiente**; y **3 días** al titular si hay riesgo para sus derechos.
* **Cómo aplica a Dropbox Sign:** Si ocurre una filtración de contratos firmados, Dropbox Sign (como encargado) debe avisar a la empresa cliente ecuatoriana en máximo **2 días término (días hábiles)**, y si la brecha afecta su propia base de usuarios (como responsable), debe reportar a la SPDP, al organismo de control competente y al CSIRT en **5 días término (días hábiles)**.

### Match `[LEY-17]` — Obligaciones de confidencialidad y DPO (Arts. 47 y 48)
* **Interpretación:** Obliga a firmar acuerdos de confidencialidad con todo el personal y encargados, mantener el Registro Nacional actualizado y designar un Delegado de Protección de Datos (DPO) cuando haya control permanente o gran escala.
* **Cómo aplica a Dropbox Sign:** Dado su volumen de usuarios y tratamiento continuo de documentos contractuales y laborales, requiere designar un DPO de contacto accesible y mantener acuerdos de confidencialidad con su personal y subencargados.

### Match `[LEY-18]` — Transferencia internacional de datos (Arts. 56, 57 y 59)
* **Interpretación:** Alojar o procesar datos fuera de Ecuador exige que el país destino tenga nivel adecuado (Art. 56), cuente con instrumentos jurídicos vinculantes de garantías adecuadas (Art. 57) o autorización de la Autoridad (Art. 59).
* **Cómo aplica a Dropbox Sign:** Aunque Dropbox Sign ofrece opciones de *"residencia de datos globales"*, Ecuador no figura necesariamente como sede de centros de datos locales. Por tanto, alojar contratos firmados en EE. UU. o Europa exige respaldar la transferencia mediante cláusulas contractuales vinculantes (Art. 57) y registrar dicha transferencia (Art. 59).

### Match `[LEY-19]` — Régimen sancionatorio (Arts. 68, 70, 71 y 72)
* **Interpretación:** Multas del **0.1% al 0.7%** del volumen de negocio por infracciones leves y del **0.7% al 1%** por infracciones graves (no tener medidas de seguridad, no firmar contratos de confidencialidad, no notificar brechas o transferir datos sin garantías). Si no tiene domicilio en Ecuador, la resolución se notifica a la autoridad de su país sede (Art. 72).
* **Cómo aplica a Dropbox Sign:** El incumplimiento no es inmune por operar desde el extranjero; además del impacto reputacional y financiero, la resolución ecuatoriana puede trasladarse a su autoridad de domicilio principal.

---

## IV. Ejes 3 y 6: Ley de Comercio Electrónico, Firmas y Mensajes de Datos (LCE)

### Match `[LEY-20]` — Mensajes de datos, remisión, PI y reserva (Arts. 2, 3, 4 y 5)
* **Interpretación:** El documento digital vale igual que el papel (Art. 2), los términos enlazados por hipervínculo valen si se aceptan expresamente (Art. 3) y se protegen propiedad intelectual y confidencialidad (Arts. 4 y 5).
* **Cómo aplica a Dropbox Sign:** Valida legalmente los documentos PDF firmados en la plataforma y permite incorporar los *Términos y Condiciones* mediante enlace directo en el flujo de firma, siempre que el firmante los conozca y acepte expresamente.

### Match `[LEY-21]` — Conservación y requisitos de la firma electrónica (Arts. 8, 13, 14, 15 y 16)
* **Interpretación:** Todo mensaje archivado es válido si es accesible, mantiene su formato exacto, conserva origen/destino/fecha/hora y garantiza integridad (Art. 8). La firma electrónica vale igual que la manuscrita (Art. 14) si cumple los 5 requisitos de individualidad, verificación inequívoca, método inalterable y control exclusivo del signatario (Art. 15).
* **Cómo aplica a Dropbox Sign:** El **registro de auditoría con marca de tiempo** y el bloqueo criptográfico contra modificaciones de Dropbox Sign cumplen las condiciones de conservación del Art. 8. Sin embargo, para que la firma cumpla el Art. 15 con plena certeza técnica ante un juez ecuatoriano, el método debe verificar inequívocamente la identidad (lo cual es más débil en una firma simple por clic que en una basada en certificado digital).

### Match `[LEY-22]` — Certificados extranjeros, ECI acreditadas y revalidación (Arts. 28, 29, 31 y D.G. 1ª)
* **Interpretación:** En Ecuador, las **Entidades de Certificación de Información (ECI)** deben estar acreditadas ante el organismo regulador (**ARCOTEL**, bajo la Norma Técnica ARCOTEL-2024-0176). Un certificado emitido en el extranjero (como QES bajo eIDAS) tiene valor legal si presenta fiabilidad equivalente (Art. 28) o es **revalidado por una ECI acreditada en Ecuador** (Disposición General Primera).
* **Cómo aplica a Dropbox Sign:** **Punto crítico del caso.** Dropbox Sign **no es una ECI acreditada en Ecuador** ante ARCOTEL; funciona como un sistema de gestión de firmas electrónicas simples/avanzadas (y QES bajo eIDAS en Europa). Por ello, para documentos que exijan firma electrónica certificada en Ecuador (p. ej. trámites públicos o contratación solemne), Dropbox Sign debe **integrarse o revalidar certificados con una ECI acreditada ante ARCOTEL** y validar la integridad del documento firmado en **FirmaEC** (aplicación oficial del MINTEL para firma y validación).

### Match `[LEY-23]` — Infracciones y sanciones de certificación (Arts. 40 y 41)
* **Interpretación:** Sanciona con amonestación, multas de \$500 a \$6.000 USD, suspensión de hasta 2 años o revocatoria definitiva a las ECI acreditadas y terceros vinculados que incumplan sus deberes.
* **Cómo aplica a Dropbox Sign:** Si Dropbox Sign decide acreditarse como ECI ante ARCOTEL o actuar como **tercero vinculado** a una ECI ecuatoriana (Art. 33 LCE), queda sujeto a auditorías técnicas y al régimen sancionatorio de los Arts. 40 y 41.

### Match `[LEY-24]` — Contratación electrónica, jurisdicción y consumo (Arts. 45, 47, 48 y 50)
* **Interpretación:** Los contratos celebrados por medios electrónicos son plenamente válidos (Art. 45). En contratos B2B rige la jurisdicción pactada, pero si el cliente es **consumidor final** en Ecuador, prevalece obligatoriamente el domicilio del consumidor (Art. 47) y el deber de informar requisitos técnicos, condiciones y restricciones (Arts. 48 y 50).
* **Cómo aplica a Dropbox Sign:** Las cláusulas de jurisdicción extranjera en los términos de servicio de Dropbox Sign **no son oponibles a consumidores finales ecuatorianos** (planes individuales). Además, debe informar claramente en español qué requisitos, límites (p. ej., 3 firmas gratis/mes) y restricciones legales aplican en Ecuador.

### Match `[LEY-25]` — Diferencia probatoria: Art. 52 vs. Art. 53 (Arts. 52, 53 y 55)
* **Interpretación:** El **Art. 52** admite *cualquier* firma electrónica o certificado extranjero como medio de prueba, pero su validez queda al libre criterio judicial (Art. 55) y si una parte la niega, exige peritaje técnico (Art. 54). En cambio, el **Art. 53** otorga una **presunción legal automática** de autenticidad e integridad *únicamente* a las firmas certificadas por una **ECI acreditada**.
* **Cómo aplica a Dropbox Sign:** Una firma simple realizada en Dropbox Sign **sí sirve como prueba** (Art. 52) junto con su *audit trail*, pero **carece de la presunción legal del Art. 53**. No se produce técnicamente una inversión de la carga de la prueba, pero al carecer de la presunción legal automática del Art. 53, quien presenta el documento debe acreditar su autenticidad e integridad mediante prueba técnica complementaria (Arts. 52 y 55 LCE).

---

## V. Eje 4: Ley Orgánica de Transparencia y Acceso a la Información Pública (LOTAIP)

### Match `[LEY-26]` — Aplicabilidad condicionada, plazos y tutela (LOTAIP 2023 Arts. 1, 2, 14, 34, 35 y Reglamento 2024 Arts. 2, 26)
* **Interpretación:** La LOTAIP vigente (R.O. Segundo Suplemento N.º 245 de 7-feb-2023) y su Reglamento General (R.O.S. 484 de 24-ene-2024) garantizan el acceso gratuito y digital a la información generada por el sector público o por personas privadas que manejen recursos públicos o realicen funciones públicas (Constitución Art. 18.2), fijando un plazo de respuesta de **10 días prorrogable por 5 días** (Art. 34 LOTAIP) bajo tutela de la **Defensoría del Pueblo** (Art. 26 Reglamento).
* **Cómo aplica a Dropbox Sign:** **Aplicación condicionada.** Queda fuera de alcance para contratos privados entre particulares, pero aplica si entidades públicas o privados que administren fondos públicos usan Dropbox Sign para firmar y custodiar archivos públicos, debiendo garantizar exportación sin bloqueos dentro de los plazos legales.

---

## VI. Eje 5: Propiedad Intelectual

### Match `[LEY-27]` — Protección del software y registro ante SENADI (COESCCI Arts. 114, 118, 120, 560 y 569 + Const. Art. 322 + LCE Art. 4)
* **Interpretación:** El COESCCI (R.O.S. 899 de 9-dic-2016) protege los programas de ordenador mediante derechos morales irrenunciables (Art. 118) y derechos patrimoniales exclusivos a favor del empleador/productor (Arts. 114 y 120), habilitando su registro declarativo ante el **SENADI** y acciones de tutela administrativa frente a infracciones (Arts. 560 y 569).
* **Cómo aplica a Dropbox Sign:** Protege el código fuente, la API y los SDKs (Node.js, Python, Ruby, PHP, Java, C#) de Dropbox Sign frente a copia o ingeniería inversa no autorizada en Ecuador, y resguarda la titularidad de los documentos y plantillas cargados por los usuarios.

---

## VII. Eje 7: Ley Orgánica para el Fortalecimiento de la Ciberseguridad (2026)

### Match `[LEY-28]` — Calificación como Prestador de Servicios Digitales — PSD (Art. 2.17 y Art. 20-A)
* **Interpretación:** La ley de mayo de 2026 incluye expresamente en la definición de **PSD** a quien provea servicios de procesamiento, almacenamiento, transmisión o seguridad de datos en la nube y centros de datos. Su aplicabilidad se rige por el principio de **responsabilidad compartida** respecto a los elementos bajo su esfera de control (Art. 20-A).
* **Cómo aplica a Dropbox Sign:** **Aplica directamente.** Como plataforma SaaS en la nube que procesa, firma y custodia documentos digitales, Dropbox Sign es un **PSD** en Ecuador (y lo sería aún más si instala servidores locales). Responde por la seguridad de su plataforma, infraestructura, cifrado y APIs (su esfera de control), mientras el cliente responde por la gestión de sus usuarios y contraseñas.

### Match `[LEY-29]` — CSIRT Nacional y obligaciones técnicas de los PSD (Arts. 20-H y 20-I)
* **Interpretación:** Crea el **CSIRT Nacional** para coordinar incidentes y obliga a todo PSD a: 1) gestionar riesgos bajo su control, 2) mantener políticas globales de seguridad, 3) aplicar controles de privacidad, 4) cumplir la LOPDP, y 5) mantener sistemas de gestión basados en **certificaciones internacionales**, permitiendo a los clientes exigir informes de auditoría (Art. 20-I).
* **Cómo aplica a Dropbox Sign:** Las certificaciones que Dropbox Sign ya posee (**ISO 27001 y SOC 2 Tipo II**) le permiten acreditar el cumplimiento del Art. 20-I numeral 1 literal e) y entregar informes de auditoría a entidades contratantes ecuatorianas. Además, debe integrar al **CSIRT Nacional / EcuCERT** en su protocolo de notificación de incidentes.

### Match `[LEY-30]` — Sujetos responsables, infracciones y sanciones (Arts. 20-Q, 20-R, 20-S, 20-T y 20-U)
* **Interpretación:** Sanciona administrativamente a los PSD por fallas bajo su esfera de control: **leves** (0.1%–0.7% del volumen de negocio), **graves** (0.7%–1%, como no implementar medidas mínimas o **ocultar incidentes significativos**) y **muy graves** (1%–1.5%, como **ocultar incidentes críticos, no informar ataques cibernéticos que afecten a terceros, destruir registros digitales o manipular evidencia**).
* **Cómo aplica a Dropbox Sign:** Si Dropbox Sign sufre un ciberataque que comprometa documentos firmados de usuarios en Ecuador y no lo reporta o altera los registros de auditoría (*audit trail*), se expone a multas de hasta **1.5% de su volumen de negocio**, además de las sanciones paralelas de la LOPDP (hasta 1%).
