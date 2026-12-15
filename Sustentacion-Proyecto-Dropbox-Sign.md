# Guía Personal de Sustentación y Defensa: Proyecto Dropbox Sign

Este documento está diseñado para que domines el **contexto jurídico ecuatoriano**, entiendas **por qué y cómo aplica cada ley** a **Dropbox Sign** (y a un eventual centro de datos en Ecuador) y puedas responder con solvencia tanto la pregunta clave como las repreguntas del docente o de otros grupos.

---

## 1. El "Hilo Conductor" del Caso (Para empezar la exposición)
* **Qué es Dropbox Sign:** Es un servicio SaaS de gestión documental y firma electrónica en la nube (web, móvil y API). Permite subir documentos, enviarlos para firma, registrar marcas de tiempo (*audit trail*), proteger archivos contra alteraciones (AES-256, SOC 2 Tipo II, ISO 27001) y guardarlos automáticamente.
* **El choque central con Ecuador:** Dropbox Sign afirma que sus firmas son "legalmente vinculantes en EE. UU., la UE, el Reino Unido y muchos países del mundo", apoyándose en estándares como ESIGN o eIDAS. **Sin embargo, en Ecuador la validez probatoria plena (la presunción legal de autoría e integridad) depende de un sistema regulado por ARCOTEL.**

---

## 2. Mapa Mental de las 7 Leyes Aplicadas (Contexto y Aplicación Exacta)

### 1. Ley de Comercio Electrónico, Firmas Electrónicas y Mensajes de Datos (2002) — *La ley más crítica para el producto*
* **Contexto en Ecuador:** Es la norma base que equipara los mensajes de datos y las firmas electrónicas con los documentos en papel y las firmas manuscritas (Arts. 2 y 14).
* **El matiz clave que debes explicar:**
  * Toda firma electrónica sirve como medio de prueba (Art. 52), **PERO** solo la firma certificada por una **Entidad de Certificación de Información (ECI) acreditada ante ARCOTEL** tiene **presunción legal** de que no fue alterada y de que pertenece al firmante (Art. 53).
  * Si Dropbox Sign opera en Ecuador sin acreditarse ante ARCOTEL (Art. 29) ni revalidar certificados extranjeros mediante una ECI local (Art. 28 y Disp. Gen. Primera), sus firmas siguen siendo "mensajes de datos", pero **pierden esa presunción automática** y no sirven para desmaterializar documentos que exijan solemnidad física.
  * Además, si contrata con consumidores directos en Ecuador, aplican los **Arts. 47, 49 y 50**: jurisdicción en el domicilio del consumidor y obligación de informar claramente las condiciones, limitaciones y derecho a copia impresa.

### 2. Ley Orgánica de Protección de Datos Personales — LOPDP (2021, reformada 2026) — *La ley de mayor riesgo económico*
* **Contexto en Ecuador:** Protege el derecho constitucional a la protección de datos (Constitución Art. 66.19 y Art. 92).
* **Cómo aplica aunque Dropbox no tenga oficinas en Ecuador:** Por el **Art. 3 numeral 3** (alcance extraterritorial): basta con ofrecer servicios (incluso el plan gratuito de 3 firmas al mes) a personas residentes en Ecuador para quedar sujeto a la LOPDP.
* **Los 4 puntos clave para defender:**
  1. **Doble rol:** Dropbox Sign es **Responsable** de los datos de cuenta y facturación de sus usuarios, y **Encargado** de los contratos que suben las empresas clientes. Como encargado, necesita un **contrato de encargo (Art. 34)** que limite sus instrucciones y obligue a devolver o destruir datos al terminar el servicio.
  2. **Transferencias internacionales (Arts. 55–60):** Como los documentos firmados viajan a servidores fuera del país (o se conectan con CRM/IA), requiere país adecuado, cláusulas contractuales vinculantes o Normas Corporativas Vinculantes. *(Si abre un centro de datos en Ecuador, evita la transferencia internacional en el almacenamiento base, pero queda sujeta a inspección física directa en el país bajo el Art. 3.1).*
  3. **Plazos de brechas (Art. 43 reformado en 2026 y Art. 46):** Encargado avisa al responsable en **2 días**; responsable avisa al titular en **3 días** (si hay riesgo) y a la Autoridad + organismo de control + CSIRT en **5 días**.
  4. **Multas (Arts. 71–72):** Leves **0.1% a 0.7%**; Graves **0.7% a 1%** del volumen de negocio.

### 3. Ley Orgánica para el Fortalecimiento de la Ciberseguridad (R.O. 290, 22 de mayo de 2026) — *La norma más reciente*
* **Contexto en Ecuador:** Reforma la Ley de Transformación Digital y Audiovisual para crear un marco nacional de ciberseguridad, el **CSIRT Nacional** (en coordinación con EcuCERT de ARCOTEL) y obligaciones para el sector digital.
* **Cómo aplica a Dropbox Sign:** La ley define expresamente al **Prestador de Servicios Digitales (PSD)** incluyendo **servicios en la nube y centros de datos** (Art. 2 num. 17).
* **Obligaciones concretas (Art. 20-A num. 2 y Art. 20-I):** Bajo el principio de **responsabilidad compartida**, Dropbox Sign debe implementar medidas de seguridad basadas en estándares internacionales (SGSI, gestión de riesgos, cumplimiento LOPDP) en todo lo que esté bajo su esfera de control. Además, las empresas contratantes pueden exigirle informes de auditoría y certificaciones (como SOC 2 Tipo II e ISO 27001).
* **Reforma clave:** Modifica el Art. 43 de la LOPDP para exigir que toda brecha de datos se notifique también al **CSIRT** en 5 días, y fija multas muy graves de **1% a 1.5%** del volumen de negocio si se ocultan incidentes críticos o no se reportan ataques que afecten derechos de terceros (Arts. 20-R y 20-U), además de posibles restricciones para contratar con el Estado (Art. 20-W).

### 4. Código Orgánico Integral Penal — COIP (2014, reformado 2026) — *Protección penal y pruebas digitales*
* **Contexto en Ecuador:** Tipifica los delitos contra la seguridad de los sistemas de información y regula la prueba digital.
* **Cómo aplica a Dropbox Sign:**
  * **Protección frente a ataques externos e internos:** Tipifica la **revelación ilegal de bases de datos** (Art. 229), la **interceptación ilegal y *phishing*** (Art. 230 — crítico si suplantan enlaces de firma), el **ataque a la integridad de sistemas** (Art. 232) y el **acceso no consentido** (Art. 234).
  * **Regla de auditoría (Reforma 2026 al Art. 232):** Ya no es delito hacer pruebas de penetración (*hacking ético*) si existe **consentimiento expreso** del titular del sistema y se siguen los procedimientos de la Ley de Ciberseguridad.
  * **Prueba penal (Arts. 476 y 500):** Los documentos y *audit trails* son "contenido digital" válido en juicio, pero ninguna autoridad puede interceptar comunicaciones sin **orden judicial previa**.

### 5. Ley Orgánica de Transparencia y Acceso a la Información Pública — LOTAIP (2004) — *Aplica de forma condicionada*
* **Contexto en Ecuador:** Garantiza el derecho ciudadano a acceder a la información pública (Constitución Art. 18.2).
* **Cuándo aplica a Dropbox Sign:** No aplica a contratos privados entre particulares, **pero sí aplica si una entidad pública o una empresa privada que maneja recursos públicos** usa Dropbox Sign para firmar y custodiar archivos públicos (Arts. 3 y 4).
* **Riesgo concreto:** El Art. 4 califica a las instituciones privadas depositarias de archivos públicos como **administradoras obligadas a garantizar el acceso**. Si una entidad privada que custodia archivos públicos incumple una orden judicial de entrega, su representante legal enfrenta multas de **$100 a $500 USD por día** (Art. 23).

### 6. Propiedad Intelectual (Constitución + Ley de Comercio Electrónico + ref. COESCCI)
* **Contexto y aplicación:** La Constitución (Art. 322) reconoce la propiedad intelectual y la Ley de Comercio Electrónico (Art. 4) somete todo mensaje de datos a las leyes de propiedad intelectual.
* **Doble protección:** Protege el software, API y SDKs de Dropbox Sign frente a copias o uso ilícito, y protege las obras/documentos confidenciales que suben los usuarios ecuatorianos. *(Nota honesta para la exposición: El texto completo del Código Ingenios / COESCCI de 2016 no fue cargado en el cuaderno, pero se cita su referencia oficial desde la LOPDP y la base constitucional del Art. 322).*

### 7. Contratos de Software (Proveedor y Contratante)
* **Perspectiva de Dropbox (Proveedor):** Los contratos electrónicos son válidos (Ley Comercio Electrónico Art. 45) y pueden remitir a políticas en línea si hay aceptación expresa (Art. 3). En contratos B2B puede pactar arbitraje y delimitar su esfera de control (Ley Ciberseguridad Art. 20-I), pero en contratos con consumidores finales rige el domicilio del consumidor (Art. 47).
* **Perspectiva del Cliente en Ecuador (Contratante):** Debe exigir un **DPA** (LOPDP Art. 34) y puede exigir certificaciones e informes de auditoría (Ley Ciberseguridad Art. 20-I num. 2).

---

## 3. Respuesta Modelo a la Pregunta Clave de Exposición

> **Pregunta:** *¿Qué debería hacer primero la empresa, por qué y cómo comprobarían que lo hizo?*

* **Qué hacer primero:** Resolver la **adecuación jurídica de la firma electrónica en Ecuador** (Hallazgo 1) integrando soporte/revalidación con una **Entidad de Certificación de Información (ECI) acreditada ante ARCOTEL** y publicando avisos diferenciados para firma simple vs. certificada (junto con el **DPA adaptado a la LOPDP**, Hallazgo 2).
* **Por qué:** Porque el valor central de Dropbox Sign es ofrecer contratos "legalmente vinculantes". Si opera sin ECI acreditada o revalidada en Ecuador, sus firmas **pierden la presunción legal de autoría e integridad del Art. 53** de la Ley de Comercio Electrónico, exponiendo a sus clientes a impugnaciones judiciales y a Dropbox a reclamos por información insuficiente al consumidor (Art. 50).
* **Cómo comprobarlo:**
  1. Verificando el convenio o integración con una ECI activa en el **listado oficial de ARCOTEL**.
  2. Ejecutando una firma de prueba en la API/plataforma y validando el PDF resultante en **FirmaEC**.
  3. Verificando en los Términos de Servicio en español la distinción expresa entre firma simple y firma certificada ecuatoriana.

---

## 4. Posibles Repreguntas del Docente y Cómo Contestarlas

1. **¿Significa que una firma hecha hoy en Dropbox Sign en Ecuador es ilegal o nula?**
   * *Respuesta:* **No es nula.** Según los **Arts. 2, 14 y 52** de la Ley de Comercio Electrónico, sigue siendo un mensaje de datos válido y admisible como prueba en juicio. Lo que ocurre es que **no tiene la presunción legal automática del Art. 53** (que solo tienen las firmas certificadas por una ECI acreditada ante ARCOTEL). Por eso, en caso de conflicto, quien presenta la firma simple debe probar técnicamente su autoría e integridad, y no sirve para desmaterializar actos que exijan solemnidad.

2. **Si Dropbox no tiene oficinas ni servidores en Ecuador, ¿igual le pueden multar bajo la LOPDP o la Ley de Ciberseguridad?**
   * *Respuesta:* **Sí bajo la LOPDP**, porque su **Art. 3 numeral 3** establece aplicación extraterritorial a toda empresa extranjera que ofrezca servicios (incluso gratuitos) a residentes en Ecuador, y el **Art. 72** permite notificar la sanción a la autoridad de protección de datos del domicilio principal de la empresa. Y si instala un centro de datos en Ecuador o presta servicios en la nube como PSD bajo la **Ley de Ciberseguridad (2026)**, queda sujeta directamente al régimen de responsabilidad compartida del **Art. 20-I**.

3. **¿Qué cambia si Dropbox decide instalar un centro de datos físico en Ecuador?**
   * *Respuesta:* Elimina el problema de transferencia internacional para el almacenamiento local (Arts. 55–60 LOPDP), **pero** somete a la empresa a jurisdicción territorial directa en Ecuador (Art. 3.1 LOPDP), a inspecciones y auditorías locales, a la definición de PSD de infraestructura/nube bajo la Ley de Ciberseguridad 2026 (Art. 2.17 y 20-I) y a la coordinación técnica obligatoria con el CSIRT Nacional / EcuCERT.
