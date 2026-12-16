# 02. Análisis del Marco Regulatorio Ecuatoriano Aplicable a Dropbox Sign

Este documento evalúa los **siete ejes normativos** exigidos en `Especificaciones.md`, verificando denominación, vigencia, artículos pertinentes y su relación operativa con **Dropbox Sign** en Ecuador.

---

## Resumen de Aplicabilidad

| # | Eje Normativo | Estado | Instrumento Principal (Vigencia) |
| :-: | :--- | :--- | :--- |
| **1** | Delitos Informáticos y Penal | **Aplica (Preventivo / Sancionador)** | COIP (R.O.S. 180 de 10-feb-2014; reformado en may-2026) |
| **2** | Protección de Datos Personales | **Aplica directamente** | Constitución + LOPDP (R.O.S. 459 de 26-may-2021; reformada en may-2026) |
| **3** | Comercio Electrónico y Firmas | **Aplica directamente (Crítico)** | Ley de Comercio Electrónico, Firmas y Mensajes de Datos (R.O.S. 557 de 17-abr-2002) |
| **4** | Transparencia y Acceso (LOTAIP) | **Depende de hecho por confirmar** | LOTAIP 2023 (Aprobada 31-ene-2023; derogó la Ley de 2004) |
| **5** | Propiedad Intelectual | **Aplica (Pendiente texto COESCCI)** | Constitución Art. 322 + Ley Comercio Electrónico Art. 4 (COESCCI pendiente de fuente) |
| **6** | Contratos de Software | **Aplica directamente** | Constitución + Ley Comercio Electrónico + Ley Ciberseguridad Art. 20-I |
| **7** | Ciberseguridad | **Aplica directamente** | Ley Orgánica para el Fortalecimiento de la Ciberseguridad (R.O. 5º Supl. 290 de 22-may-2026) |

---

## Eje 1: Código Orgánico Integral Penal (COIP) y Delitos Informáticos
* **Instrumento:** Código Orgánico Integral Penal (R.O.S. 180 de 10-feb-2014, **Vigente**, reformado por la Ley de Ciberseguridad en R.O. 5º Supl. 290 de 22-may-2026).
* **Conclusión:** **Aplica** en el ámbito preventivo, de protección de la plataforma frente a terceros y de responsabilidad penal de administradores o usuarios.
* **Artículos y relación con Dropbox Sign:**
  * **Art. 178 (Violación a la intimidad):** Sanciona con 1 a 3 años de prisión a quien sin consentimiento o autorización legal acceda, intercepte, retenga o difunda datos personales, mensajes de datos o información contenida en soportes informáticos. Protege los acuerdos alojados en Dropbox Sign.
  * **Art. 180 (Difusión de información de circulación restringida):** Pena de 1 a 3 años por difundir información con cláusula legal de reserva, investigaciones previas de Fiscalía o información protegida de menores.
  * **Art. 229 (Revelación ilegal de base de datos):** Pena de 1 a 3 años (y de 3 a 5 años si lo comete un servidor público o contratista) por revelar en provecho propio o de terceros información de ficheros o bases de datos violando el secreto y la privacidad.
  * **Art. 230 (Interceptación ilegal de datos y *phishing*):** Pena de 3 a 5 años por interceptar señales o datos informáticos sin orden judicial, o por diseñar/enviar mensajes, certificados o páginas electrónicas falsas para inducir a error (relevante frente a suplantación de enlaces de firma de Dropbox Sign).
  * **Art. 232 (Ataque a la integridad de sistemas informáticos + Reforma mayo 2026):** Pena de 3 a 5 años por dañar, borrar, alterar o suprimir datos o sistemas (5 a 7 años si afecta servicios públicos). La reforma de mayo de 2026 añade un inciso final clave: **no constituyen delito** las pruebas de seguridad (*hacking* ético) realizadas con consentimiento expreso del titular para fortalecer la seguridad conforme a la Ley de Ciberseguridad.
  * **Art. 233 y Art. 234:** Sancionan la destrucción/obtención ilícita de información pública reservada (Art. 233) y el acceso no consentido a sistemas informáticos o telemáticos (Art. 234).
  * **Art. 476 y Art. 500 (Contenido digital e interceptación):** Reconocen el contenido digital como medio de prueba y exigen orden judicial previa para interceptar datos informáticos en investigaciones penales.
  * **Art. 71 (Penas para personas jurídicas):** Prevé multas, comiso, clausura y prohibición de contratar con el Estado si la persona jurídica resulta penalmente responsable.

---

## Eje 2: Protección de Datos Personales
* **Instrumento:** **Constitución de la República** (Arts. 66.19 y 92) y **Ley Orgánica de Protección de Datos Personales — LOPDP** (R.O.S. 459 de 26-may-2021, **Vigente**, reformada en su Art. 43 el 22-may-2026).
* **Conclusión:** **Aplica directamente.**
* **Artículos y relación con Dropbox Sign:**
  * **Ámbito territorial (Art. 3, num. 3):** Alcanza a responsables o encargados **no establecidos en Ecuador** cuando traten datos de residentes en el país vinculados a la oferta de bienes o servicios (pagados o gratuitos, como las 3 firmas gratis/mes de Dropbox Sign).
  * **Tipos de datos y roles (Arts. 4, 5, 34 y 47):** Dropbox actúa como **Responsable** de los datos de cuenta/facturación y como **Encargado del tratamiento** cuando empresas clientes envían documentos con datos personales de terceros a firmar. El **Art. 34** exige un **contrato** claro que limite el tratamiento a las instrucciones del cliente y ordene destruir o devolver los datos al finalizar el servicio.
  * **Transparencia e información previa (Art. 12):** Exige informar de forma previa, clara y comprobable las finalidades, base legal, tiempo de conservación, transferencias internacionales y contacto del DPO.
  * **Valoraciones automatizadas (Art. 20):** Si se aplican herramientas de IA sobre documentos firmados para perfilar o tomar decisiones automatizadas con efectos jurídicos, el titular puede exigir explicación e impugnar.
  * **Seguridad, diseño y brechas (Arts. 37, 39, 43 y 46):** Obliga a mantener medidas técnicas (como AES-256) y protección desde el diseño y por defecto. Con la **reforma del 22 de mayo de 2026 al Art. 43**, el responsable debe notificar toda vulneración en **5 días** a la **Autoridad de Protección de Datos, al órgano de control competente y al CSIRT correspondiente** (y al titular en **3 días** según el Art. 46). El encargado debe avisar al responsable en **2 días** (Art. 43 inc. 2).
  * **Transferencia internacional (Arts. 55–60):** Alojar documentos fuera de Ecuador requiere país con nivel adecuado (Art. 56), garantías adecuadas vinculantes (Art. 57), normas corporativas vinculantes o autorización/excepción expresa (Arts. 59–60).
  * **Sanciones (Arts. 67–73):** Multas del **0.1% al 0.7%** del volumen de negocio por infracciones leves y del **0.7% al 1%** por infracciones graves (como no suscribir contratos de confidencialidad, transferir sin garantías o no notificar brechas). Sin domicilio en Ecuador, se notifica a la autoridad del domicilio principal (Art. 72).

---

## Eje 3: Comercio Electrónico, Firmas Electrónicas y Mensajes de Datos
* **Instrumento:** **Ley de Comercio Electrónico, Firmas Electrónicas y Mensajes de Datos** (R.O.S. 557 de 17-abr-2002, **Vigente**).
* **Conclusión:** **Aplica directamente (Eje crítico para el modelo de negocio de Dropbox Sign).**
* **Artículos y relación con Dropbox Sign:**
  * **Reconocimiento jurídico y conservación (Arts. 2, 6, 7 y 8):** Los mensajes de datos tienen igual valor jurídico que los documentos escritos. Para conservar un documento electrónico original se exige accesibilidad posterior, reproducción exacta, trazabilidad de origen/destino/fecha/hora (cubierta por el *audit trail* de Dropbox Sign) e integridad (Art. 8). La desmaterialización de documentos físicos requiere firma certificada ante entidad autorizada (Art. 7).
  * **Firma electrónica y requisitos (Arts. 13, 14 y 15):** La firma electrónica tiene igual validez que la manuscrita, pero para ser válida debe ser individual, verificar inequívocamente la autoría mediante dispositivos técnicos de la ley, ser inalterable y estar bajo control exclusivo del signatario.
  * **Distinción probatoria crítica (Arts. 52 y 53):**
    * **Art. 52:** Toda firma electrónica o certificado nacional/extranjero es admitido como **medio de prueba** sujeto a valoración judicial (Art. 55).
    * **Art. 53 (Presunción legal):** Únicamente cuando la firma está **certificada por una Entidad de Certificación de Información (ECI) acreditada ante ARCOTEL** se **presume legalmente** que no fue alterada y pertenece al signatario (invirtiendo la carga de la prueba). Como Dropbox Sign no figura en el catastro de ARCOTEL, sus firmas simples entran por el Art. 52 (requieren prueba pericial si son impugnadas bajo el Art. 54) y no gozan automáticamente de la presunción del Art. 53.
  * **Revalidación extranjera (Art. 28 y Disposición General Primera):** Los certificados emitidos por entidades extranjeras (como los QES bajo eIDAS que ofrece Dropbox Sign) tienen el mismo valor legal en Ecuador **si son revalidados a través de una ECI acreditada en el país** o si existe acuerdo de fiabilidad equivalente.
  * **Derechos del consumidor digital (Arts. 48, 49 y 50):** Exigen consentimiento expreso e informado para recibir documentos en formato electrónico, derecho a copia impresa y transparencia total en condiciones y tarifas.
  * **Sanciones (Arts. 40 y 41):** Aplicables a ECI acreditadas y terceros vinculados (amonestación, multas de \$500 a \$6,000 USD, suspensión temporal o revocatoria definitiva).

---

## Eje 4: Transparencia y Acceso a la Información Pública (LOTAIP 2023)
* **Instrumento:** **Ley Orgánica de Transparencia y Acceso a la Información Pública (LOTAIP)**, aprobada por la Asamblea Nacional el 31 de enero de 2023 (tras objeción parcial de 12-ene-2023), cuya **Disposición Derogatoria Primera** derogó expresamente la antigua LOTAIP de 2004 (R.O.S. 337 de 18-may-2004). **Estado: Vigente.**
* **Conclusión:** **Su aplicación depende de un hecho por confirmar:** si Dropbox Sign es contratado por entidades del sector público ecuatoriano o por personas jurídicas privadas que manejen recursos públicos, presten servicios públicos o posean información pública.
* **Artículos y relación con Dropbox Sign:**
  * **Ámbito y sujetos obligados (Arts. 3 y 8):** Es de orden público y aplicación obligatoria en el territorio nacional (Art. 3). El **Art. 8** incluye como sujetos obligados no solo al sector público (Arts. 225 y 313 CRE), sino también a empresas con participación estatal (num. 2), personas jurídicas que reciban, intermedien o manejen recursos públicos (num. 3), concesionarios o contratistas privados que presten o administren servicios públicos (num. 4), ONGs/corporaciones con convenios públicos (num. 5) y **personas jurídicas de derecho privado que posean información pública** (num. 9).
  * **Información Pública vs. Confidencial vs. Reservada (Art. 4 nums. 5, 6 y 7; Arts. 14–18):**
    * *Información Pública (Art. 4.6):* Todo documento en cualquier formato en poder de sujetos obligados o producido con recursos del Estado.
    * *Información Confidencial (Art. 4.5):* Documentación derivada de derechos personalísimos (privacidad, salud, datos personales bajo LOPDP, intereses comerciales legítimos, patentes, derechos de autor y secretos comerciales) que requiere autorización expresa de su titular. Los contratos privados firmados en Dropbox Sign gozan de esta protección frente a terceros, salvo que involucren fondos o funciones públicas.
    * *Información Reservada (Arts. 15–18):* Excepcional (defensa/inteligencia/leyes orgánicas), requiere resolución previa motivada de la máxima autoridad remitida en 10 días a la Defensoría del Pueblo y Asamblea Nacional (Art. 17) y dura hasta 10 años (ampliable a 15, Art. 16).
  * **Custodia e integridad digital (Art. 10):** Prohíbe la ocultación, alteración, pérdida o destrucción de documentación pública digital, haciendo personal y solidariamente responsables a quienes la administren o conserven, y exige proteger integralmente los datos personales en ella contenidos.
  * **Presentación de informes y transparencia activa/pasiva (Arts. 11, 19, 31–38):** Obliga a sujetos obligados a presentar informe anual a la Defensoría del Pueblo hasta enero (Art. 11), publicar en **datos abiertos** información mensual incluyendo procesos contractuales (Art. 19 num. 8), responder solicitudes en **10 días** prorrogables por **5 días** (Art. 34) y entregar **versiones públicas** aplicando el **principio de disociación** cuando un documento mezcle datos públicos y reservados/confidenciales (Art. 5.4 y Art. 37).
  * **Sanciones (Arts. 39, 42 y 43):** Además de sanciones de la LOSEP para funcionarios (Art. 42), el **Art. 43** dispone que los representantes legales de **sujetos obligados de derecho privado** que incumplan la transparencia activa y pasiva serán sancionados con la **suspensión del Registro Único de Proveedores (RUP)** mientras dure el incumplimiento (y las ONGs/corporaciones con inhabilitación para ejecutar proyectos con el Estado), sin perjuicio de responsabilidades civiles o penales.

---

## Eje 5: Propiedad Intelectual
* **Instrumento:** **Constitución** (Art. 322), **Ley de Comercio Electrónico** (Art. 4) y remisión oficial de la **LOPDP** (Disposición Reformatoria Tercera) al **Código Orgánico de la Economía Social de los Conocimientos, Creatividad e Innovación — COESCCI / Código Ingenios** (R.O.S. 899 de 09-dic-2016). *(Nota: El texto completo del COESCCI no consta cargado en el cuaderno; se cita su referencia oficial verificada en la LOPDP).*
* **Conclusión:** **Aplica directamente** respecto a la protección del software de Dropbox Sign (código fuente, API, SDKs, interfaz, marca) y a la propiedad de los documentos cargados por usuarios para firma.
* **Relación con Dropbox Sign:**
  * **Art. 322 Constitución:** Reconoce la propiedad intelectual según las condiciones de la ley.
  * **Art. 4 Ley de Comercio Electrónico:** Somete expresamente los mensajes de datos (los documentos y contratos en flujo de firma) a las leyes y tratados de propiedad intelectual.
  * **Art. 4 num. 5 lit. d) LOTAIP 2023:** Reconoce como **información confidencial** protegida las patentes, derechos de autor y secretos comerciales.
  * **Requerimiento pendiente:** Para detallar el registro de software y titularidad de derechos de desarrolladores bajo el Código Ingenios, debe consultarse su articulado oficial externo.

---

## Eje 6: Contratos de Software (Proveedor y Contratante)
* **Instrumento:** **Constitución** (Arts. 52, 54 y 66.16), **Ley de Comercio Electrónico** (Arts. 3, 45, 46, 47 y Disp. Gen. 5ª), **LOPDP** (Arts. 34–35) y **Ley de Ciberseguridad** (Art. 20-I).
* **Conclusión:** **Aplica directamente.**
* **Perspectivas aplicables:**
  * **Perspectiva del Proveedor (Dropbox):** Los Términos de Servicio y la Política de Privacidad enlazados en la web tienen validez jurídica por **incorporación por remisión** (Art. 3 Ley de Comercio Electrónico) y forman contratos electrónicos válidos (Art. 45). Sin embargo, en contratos con consumidores finales en Ecuador rige el domicilio del consumidor (Art. 47) y la responsabilidad compartida impide eximirse por fallos en componentes bajo control de Dropbox (Art. 20-I Ley de Ciberseguridad).
  * **Perspectiva del Contratante (Empresa/Entidad ecuatoriana):** Debe exigir un **contrato de encargo de tratamiento (DPA)** bajo el Art. 34 de la LOPDP, cláusulas de confidencialidad, acuerdos de nivel de servicio (SLA), punto de contacto técnico permanente para incidentes y facultad de solicitar **informes de auditoría y certificaciones internacionales** (SOC 2 Tipo II, ISO 27001) conforme al Art. 20-I num. 2 de la Ley de Ciberseguridad.

---

## Eje 7: Ciberseguridad y Normativa Ecuatoriana Aplicable
* **Instrumento:** **Ley Orgánica para el Fortalecimiento de la Ciberseguridad**, publicada en el **Registro Oficial Quinto Suplemento Nº 290 de 22 de mayo de 2026** (**Estado: Vigente**).
* **Conclusión:** **Aplica directamente.**
* **Artículos y relación con Dropbox Sign:**
  * **Calificación como PSD (Art. 2 num. 17 y Art. 20-A num. 2):** Define expresamente como **Prestadores de Servicios Digitales (PSD)** a las personas jurídicas que proveen servicios de procesamiento, almacenamiento, transmisión, intermediación o seguridad de datos por medios electrónicos, **incluyendo servicios en la nube y centros de datos**. Aplica respecto de los elementos bajo su esfera de control bajo el **principio de responsabilidad compartida**.
  * **Obligaciones específicas de los PSD (Art. 20-I):** (1) Evaluar y gestionar riesgos bajo su control; (2) adoptar políticas globales de seguridad; (3) aplicar controles de privacidad y cumplir la LOPDP; (4) implementar SGSI basados en certificaciones internacionales; (5) acreditar cumplimiento con auditorías/certificaciones ante contratantes; (6) **informar oportunamente** vulnerabilidades o incidentes sobre recursos contratados y cooperar en su gestión; y (7) establecer un **punto de contacto técnico permanente** en los contratos.
  * **CSIRT Nacional y coordinación (Arts. 20-E, 20-G, 20-H y Disp. Transitoria Sexta):** Crea el **CSIRT Nacional** (integrando al **EcuCERT** de ARCOTEL) y fija un plazo máximo de **72 horas** para reportar incidentes críticos por entidades públicas/operadores de infraestructura crítica.
  * **Sanciones (Arts. 20-R, 20-S, 20-T, 20-U, 20-W y 20-Y):** Multas sobre el volumen de negocio del ejercicio anterior: **0.1% a 0.7%** (leves), **0.7% a 1%** (graves, como ocultar incidentes significativos o no implementar medidas mínimas) y **1% a 1.5%** (muy graves, como ocultar incidentes críticos, **no informar ciberataques o brechas que afecten derechos de terceros**, manipular evidencia o destruir registros digitales). Incluye medidas accesorias como auditorías independientes y restricciones temporales para contratar con el Estado (Art. 20-W).
