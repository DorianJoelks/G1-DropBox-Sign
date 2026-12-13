# 02. Análisis del Marco Regulatorio Ecuatoriano

De acuerdo con las especificaciones del taller, se evalúa la aplicabilidad de los **siete ejes normativos** sobre la operación de **Dropbox Sign** en Ecuador, citando fuentes oficiales y disposiciones pertinentes.

---

## Resumen de Aplicabilidad

| # | Tema Regulatorio | Estado en el Caso | Sustento Principal en Fuentes |
| :--- | :--- | :--- | :--- |
| 1 | Código Orgánico Integral Penal (COIP) y delitos informáticos | **Aplica** *(Pendiente texto oficial completo)* | Concordancias en Constitución (Art. 66) y Ley de Comercio Electrónico (Arts. 57–64) |
| 2 | Protección de datos personales | **Aplica directamente** | Constitución (Arts. 66.19, 92) y **LOPDP** (R.O.S. 459, 26-may-2021) |
| 3 | Comercio electrónico, firmas electrónicas y mensajes de datos | **Aplica directamente (Crítico)** | **Ley de Comercio Electrónico** (Ley 67, R.O.S. 557, 17-abr-2002) |
| 4 | Transparencia y acceso a la información pública | **Depende de hecho por confirmar** | Constitución (Arts. 18.2, 91) *(Pendiente texto oficial LOTAIP)* |
| 5 | Propiedad intelectual | **Aplica directamente** | Constitución (Art. 322), Ley Comercio Electrónico (Art. 4), LOPDP (Disp. Ref. 3ª) *(Pendiente texto COESCCI)* |
| 6 | Contratos de software (proveedor y contratante) | **Aplica directamente** | Constitución (Arts. 52, 54, 66.16), Ley Comercio Electrónico (Arts. 45–50) *(Pendiente Código Civil/Comercio)* |
| 7 | Ciberseguridad y normativa ecuatoriana aplicable | **Aplica** *(Pendiente normativa sectorial)* | Constitución (Arts. 313–314), LOPDP (Arts. 37–38, 45, Disp. Ref. 4ª) |

---

## Desarrollo por Eje Normativo

### 1. Código Orgánico Integral Penal (COIP) y delitos informáticos tipificados
* **Conclusión:** **Aplica** (como marco de prevención, responsabilidad ante incidentes y protección frente a intrusiones o falsificaciones).
* **Nota de fuente oficial:** `[PENDIENTE DE VERIFICACIÓN EN FUENTE OFICIAL: Incorporar texto vigente del COIP (R.O.S. 180 de 10-feb-2014 y reformas) para citar los artículos actuales de delitos informáticos (ej. acceso no consentido, interceptación, ataque a la integridad de sistemas, falsificación electrónica)]`.
* **Referencia en las fuentes actuales:** La *Constitución* (concordancias del Art. 66) remite al COIP (Arts. 178, 229, 230, 475–482). Asimismo, la *Ley de Comercio Electrónico* (Arts. 57–64) tipificó originalmente infracciones informáticas de intrusión, obtención no autorizada de datos personales, falsificación electrónica, daños informáticos y apropiación ilícita, cuya tipificación penal moderna fue absorbida y actualizada por el COIP.
* **Relación con Dropbox Sign:** Protege los documentos firmados contra alteraciones dolosas, accesos no autorizados a cuentas o claves de firma, y obliga a Dropbox Sign a mantener registros de auditoría e integridad documental que sirvan como evidencia ante eventuales delitos informáticos.

---

### 2. Protección de datos personales (Ámbito, tipos de datos, roles y sanciones)
* **Instrumento y vigencia:** **Ley Orgánica de Protección de Datos Personales (LOPDP)**, Ley 0, publicada en el Registro Oficial Suplemento 459 de **26 de mayo de 2021**. Estado: **Vigente**. Respaldo constitucional en el **Art. 66, num. 19** (protección de datos de carácter personal) y **Art. 92** (acción de hábeas data) de la **Constitución de la República del Ecuador** (R.O. 449 de 20-oct-2008, act. ene-2021).
* **Conclusión:** **Aplica directamente**, aunque Dropbox no tenga domicilio físico en Ecuador.
* **Disposiciones pertinentes y relación con Dropbox Sign:**
  * **Ámbito territorial (Art. 3, num. 3):** Aplica a responsables o encargados **no establecidos en Ecuador** cuando tratan datos de titulares residentes en el país vinculados a la oferta de bienes o servicios (pagados o gratuitos, como el plan gratuito de 3 firmas/mes de Dropbox Sign).
  * **Roles (Art. 4, 5, 34, 35 y 47):** Dropbox actúa como **Responsable** respecto a los datos de suscriptores y facturación, y como **Encargado** cuando empresas ecuatorianas usan Dropbox Sign para gestionar firmas de terceros. Como encargado, requiere un **contrato** que delimite instrucciones, prohíba fines distintos y ordene devolver o suprimir los datos al finalizar el encargo (Art. 34). Igual regulación aplica a subencargados o terceros (Art. 35).
  * **Tipos de datos e información previa (Art. 12 y 21–22):** Al recabar datos de firmantes (correo, teléfono para SMS, registros de auditoría, o documentos con datos sensibles en RR. HH.), debe entregarse información clara, comprobable y en idioma accesible sobre finalidades, conservación, transferencias internacionales y derechos (Art. 12).
  * **Seguridad y notificación de brechas (Art. 37, 43 y 46):** Exige medidas técnicas (cifrado AES-256, 2FA) y organizativas acordes al riesgo (Art. 37). Ante vulneraciones de seguridad: el encargado debe notificar al responsable en máximo **2 días**; el responsable a la Autoridad de Protección de Datos y ARCOTEL en **5 días** (Art. 43) y al titular en **3 días** si hay riesgo para sus derechos (Art. 46).
  * **Transferencia internacional (Art. 55–60):** El almacenamiento de documentos firmados fuera de Ecuador exige país con nivel adecuado de protección (Art. 56), garantías contractuales vinculantes (Art. 57), Normas Corporativas Vinculantes (Art. 58) o autorización/excepción expresa (Art. 59–60).
  * **Sanciones (Art. 67–73):** Multas calculadas sobre el volumen de negocio del ejercicio anterior: **0.1% a 0.7%** por infracciones leves y **0.7% a 1%** por infracciones graves (como no implementar medidas de seguridad, ceder/transferir datos sin requisitos, no firmar contratos de confidencialidad con personal/encargados o no notificar brechas).

---

### 3. Comercio electrónico, firmas electrónicas y mensajes de datos (Responsabilidades y sanciones)
* **Instrumento y vigencia:** **Ley de Comercio Electrónico, Firmas Electrónicas y Mensajes de Datos**, Ley 67, Registro Oficial Suplemento 557 de **17 de abril de 2002**. Estado: **Vigente** *(con derogatoria de su Art. 9 y reforma de su Disposición General Novena mediante la LOPDP en 2021)*.
* **Conclusión:** **Aplica directamente (Eje crítico para Dropbox Sign)**.
* **Disposiciones pertinentes y relación con Dropbox Sign:**
  * **Validez de mensajes de datos y conservación (Arts. 2, 6, 7 y 8):** Los documentos electrónicos tienen igual valor jurídico que los escritos si son accesibles para posterior consulta y conservan su integridad (Arts. 2, 6 y 7). Se permite conservar documentos usando servicios de terceros como Dropbox Sign siempre que se garantice acceso, exactitud de formato, trazabilidad de origen/destino/fecha/hora e integridad (Art. 8).
  * **Firma electrónica y sus requisitos (Arts. 13, 14 y 15):** La firma electrónica tiene igual validez que la manuscrita y es admitida como prueba en juicio (Art. 14). Sin embargo, el **Art. 15** exige que sea individual, permita verificar inequívocamente la autoría mediante dispositivos técnicos establecidos por la ley y que los datos de creación estén bajo control exclusivo del signatario.
  * **Entidades de Certificación y reconocimiento extranjero (Arts. 20, 22, 28, 29 y Disp. General 1ª):** En Ecuador, los certificados de firma electrónica válidos son emitidos por **Entidades de Certificación de Información acreditadas** ante el organismo regulador (CONATEL / ARCOTEL, Arts. 29 y 37). Los certificados extranjeros (como los que Dropbox Sign usa en Europa bajo eIDAS) tienen el mismo valor legal solo si cumplen requisitos de fiabilidad equivalentes y son **revalidados** a través de una entidad de certificación acreditada en Ecuador (Art. 28 y Disp. General Primera). *Nota:* El Art. 28 también reconoce los acuerdos privados entre partes sobre el tipo de firma, pero en juicio una firma no certificada carece de la presunción legal de integridad y autoría del **Art. 53** y queda sujeta a comprobación técnica pericial (**Arts. 54 y 55**).
  * **Responsabilidades y sanciones (Arts. 30, 31, 40 y 41):** Si Dropbox Sign actuara como entidad de certificación o tercero prestador de certificación (Art. 33), respondería hasta por **culpa leve** (Art. 31) y estaría sujeto a control de auditorías técnicas y sanciones administrativas (amonestación, multas de USD 500 a 6,000, suspensión de hasta 2 años o revocatoria definitiva, Arts. 39–41).
  * **Protección al usuario de servicios electrónicos (Arts. 48–50):** Exige consentimiento informado previo sobre requisitos técnicos para acceder a registros electrónicos y derecho a retirar consentimiento o recibir copia impresa.

---

### 4. Transparencia y acceso a la información pública
* **Conclusión:** **Depende de un hecho por confirmar**.
* **Sustento en fuentes actuales:** La **Constitución** garantiza el acceso libre a la información generada en entidades públicas o en privadas que manejen fondos del Estado o realicen funciones públicas (**Art. 18, num. 2**) y establece la acción de acceso a la información pública (**Art. 91**).
* **Nota de fuente oficial:** `[PENDIENTE DE VERIFICACIÓN EN FUENTE OFICIAL: Incorporar texto de la Ley Orgánica de Transparencia y Acceso a la Información Pública (LOTAIP) vigente para citar sus artículos específicos sobre sujetos obligados, responsabilidades y sanciones]`.
* **Relación con Dropbox Sign:** Para clientes privados en Ecuador, la LOTAIP queda fuera de alcance. Sin embargo, **aplicaría de forma condicionada** si una entidad pública ecuatoriana contratara Dropbox Sign para gestionar y archivar documentos públicos o contratos estatales, en cuyo caso la información almacenada estaría sujeta a acceso público (salvo reserva legal previa) y a conservación documental.

---

### 5. Propiedad intelectual (Derechos de desarrolladores y registro de software)
* **Conclusión:** **Aplica directamente**.
* **Sustento en fuentes actuales:**
  * **Constitución (Art. 22 y Art. 322):** Reconoce el derecho a beneficiarse de los derechos morales y patrimoniales sobre producciones científicas, literarias o artísticas (Art. 22) y reconoce la propiedad intelectual conforme a la ley (Art. 322).
  * **Ley de Comercio Electrónico (Art. 4):** Dispone expresamente que los mensajes de datos están sometidos a las leyes y acuerdos internacionales de propiedad intelectual.
  * **LOPDP (Disposición Reformatoria Tercera):** Hace referencia al *Código Orgánico de la Economía Social de los Conocimientos, Creatividad e Innovación* (R.O.S. 899 de 09-dic-2016).
* **Nota de fuente oficial:** `[PENDIENTE DE VERIFICACIÓN EN FUENTE OFICIAL: Incorporar texto del Código Orgánico de la Economía Social de los Conocimientos, Creatividad e Innovación (COESCCI / Código Ingenios) para citar los artículos sobre protección de software, derechos de desarrolladores bajo relación de dependencia/encargo y registro ante el SENADI]`.
* **Relación con Dropbox Sign:** Protege el código fuente, la interfaz, las APIs y los SDKs de Dropbox Sign como activos de software en Ecuador, y exige respetar la titularidad de los documentos y plantillas que los usuarios suben a la plataforma.

---

### 6. Contratos de software (Perspectiva del proveedor y del contratante)
* **Conclusión:** **Aplica directamente**.
* **Sustento en fuentes actuales:**
  * **Constitución (Arts. 52, 54 y 66 num. 16):** Garantiza la libertad de contratación (Art. 66.16), el derecho de usuarios y consumidores a bienes y servicios de óptima calidad e información precisa y no engañosa (Art. 52), y la responsabilidad civil y penal por deficiente prestación del servicio o incumplimiento de lo publicitado (Art. 54).
  * **Ley de Comercio Electrónico (Arts. 45–50):** Reconoce plena validez a los contratos electrónicos instrumentados mediante mensajes de datos (Art. 45), regula su perfeccionamiento (Art. 46) y fija reglas de jurisdicción —prevaleciendo el domicilio del consumidor cuando aplica la Ley Orgánica de Defensa del Consumidor— (Art. 47), además de exigir consentimiento expreso e información clara sobre condiciones y restricciones del servicio (Arts. 48–50).
  * **LOPDP (Art. 34):** Impone contenido obligatorio para contratos de encargo de tratamiento (instrucciones, confidencialidad, prohibición de otros usos, devolución o destrucción de datos).
* **Nota de fuente oficial:** `[PENDIENTE DE VERIFICACIÓN EN FUENTE OFICIAL: Citar normativa de Código Civil, Código de Comercio y Ley Orgánica de Defensa del Consumidor respecto a cláusulas abusivas en contratos de adhesión SaaS y niveles de servicio (SLA)]`.
* **Relación con Dropbox Sign:** Regula los Términos de Servicio (contratos SaaS por suscripción y API) entre Dropbox como proveedor y las empresas o consumidores ecuatorianos como contratantes, limitando cláusulas de exención de responsabilidad o sumisión forzosa a jurisdicción extranjera frente a consumidores finales.

---

### 7. Ciberseguridad y normativa ecuatoriana aplicable
* **Conclusión:** **Aplica**.
* **Sustento en fuentes actuales:**
  * **Constitución (Arts. 313 y 314):** Declara las telecomunicaciones como sector estratégico y servicio público sujeto a principios de seguridad, continuidad y calidad bajo regulación estatal.
  * **LOPDP (Arts. 37, 38, 43, 45 y Disposición Reformatoria Cuarta):** Obliga a adoptar medidas de seguridad integrales acordes al estado de la técnica (Art. 37), exige a prestadores de telecomunicaciones preservar la seguridad de red (reforma al Art. 78 de la Ley Orgánica de Telecomunicaciones) y regula la notificación de brechas ante la Autoridad y ARCOTEL (Art. 43).
  * **Dropbox Sign:** Declara cumplimiento con ISO 27001, SOC 2 Tipo II, cifrado AES-256, SSL, OAuth 2.0 y 2FA.
* **Nota de fuente oficial:** `[PENDIENTE DE VERIFICACIÓN EN FUENTE OFICIAL: Incorporar normativa nacional vigente de ciberseguridad en Ecuador (Estrategia/Política Nacional de Ciberseguridad, Esquema Gubernamental de Seguridad de la Información - EGSI si contrata con sector público, y resoluciones de ARCOTEL)]`.
* **Relación con Dropbox Sign:** Obliga a mantener controles técnicos verificables contra intrusión y alteración de documentos firmados, y a articular la respuesta ante incidentes con los plazos legales ecuatorianos.
