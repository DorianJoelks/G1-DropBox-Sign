# 02. Análisis del Marco Regulatorio Ecuatoriano

Evaluación exhaustiva de los **siete ejes normativos** exigidos para la operación de **Dropbox Sign** (sistema de gestión de documentos firmados en la nube y eventual infraestructura local) en el Ecuador.

---

## Eje 1: Código Orgánico Integral Penal (COIP) y Delitos Informáticos
* **Instrumento y vigencia:** **Código Orgánico Integral Penal (COIP)**, Ley 0, publicado en el Registro Oficial Suplemento 180 del 10 de febrero de 2014 (última modificación registrada en la fuente: 17-feb-2021; reformado en su Art. 232 por el Art. 11 de la *Ley Orgánica para el Fortalecimiento de la Ciberseguridad*, R.O. Quinto Suplemento 290 de 22-may-2026). **Estado: Vigente.**
* **Conclusión de aplicabilidad:** **Aplica directamente** (en el ámbito preventivo, de protección de activos digitales, custodia de evidencia digital y cooperación penal).
* **Artículos pertinentes y relación con Dropbox Sign:**
  * **Art. 229 (Revelación ilegal de base de datos):** Sanciona con 1 a 3 años de prisión a quien, en provecho propio o de un tercero, revele información registrada en archivos o bases de datos a través de sistemas informáticos, violando el secreto, intimidad y privacidad. *Relación:* Aplica ante filtraciones internas o accesos indebidos a los repositorios de contratos firmados y datos de firmantes.
  * **Art. 230 (Interceptación ilegal de datos):** Sanciona con 3 a 5 años a quien sin orden judicial intercepte, desvíe o grabe datos informáticos en tránsito, o cree páginas/enlaces falsos (*phishing*) para desviar a usuarios de sitios de confianza. *Relación:* Crítico para los enlaces de solicitud de firma enviados por correo o SMS por Dropbox Sign.
  * **Art. 232 (Ataque a la integridad de sistemas informáticos):** Sanciona con 3 a 5 años (y de 5 a 7 años si afecta servicios públicos) a quien destruya, altere, suprima o cause mal funcionamiento de datos o sistemas, o distribuya programas maliciosos. **Reforma de mayo de 2026 (Art. 11 de la Ley de Ciberseguridad):** Añade que **no constituyen delito** las acciones de acceso, prueba o evaluación (*hacking ético* / *pentesting*) realizadas con **consentimiento expreso** del titular o responsable del sistema para fortalecer la seguridad. *Relación:* Protege la integridad de los PDF firmados y habilita legalmente auditorías de seguridad autorizadas en Ecuador.
  * **Art. 234 (Acceso no consentido a un sistema informático, telemático o de telecomunicaciones):** Sanciona con 3 a 5 años a quien acceda o permanezca sin autorización en un sistema para explotarlo o desviar tráfico. *Relación:* Cubre intrusiones a cuentas corporativas o endpoints de la API de Dropbox Sign.
  * **Art. 180 (Difusión de información de circulación restringida) y Art. 233 (Delitos contra información pública reservada):** Sancionan la difusión de información legalmente reservada (1 a 3 años) o su destrucción/obtención ilícita (3 a 10 años según el caso). *Relación:* Relevante si clientes corporativos o entidades públicas alojan documentos con cláusula legal de reserva.
  * **Art. 476 (Interceptación con orden judicial) y Art. 500 (Contenido digital):** Regulan la validez del contenido digital como evidencia penal y exigen orden judicial previa para cualquier interceptación, prohibiendo interceptar comunicaciones protegidas por secreto profesional.

---

## Eje 2: Protección de Datos Personales
* **Instrumento y vigencia:** **Constitución de la República del Ecuador** (R.O. 449 de 20-oct-2008, Arts. 66.19 y 92); **Ley Orgánica de Protección de Datos Personales (LOPDP)**, Ley 0, R.O. Suplemento 459 de 26 de mayo de 2021 (**Estado: Vigente**), reformada en su Art. 43 por el Art. 14 de la *Ley Orgánica para el Fortalecimiento de la Ciberseguridad* (R.O. 290 de 22-may-2026).
* **Conclusión de aplicabilidad:** **Aplica directamente.**
* **Artículos pertinentes y relación con Dropbox Sign:**
  * **Ámbito territorial (LOPDP Art. 3, nums. 1, 2 y 3):** Aplica a tratamientos realizados en territorio ecuatoriano (si abre centro de datos o sucursal), a responsables/encargados domiciliados en el país, y **extraterritorialmente** a entidades no establecidas en Ecuador cuando traten datos de titulares residentes en el país vinculados a la oferta de bienes o servicios (pagados o gratuitos). Alcanza tanto al plan gratuito (3 firmas/mes) como a los planes pagos y API.
  * **Tipos de datos y roles (Arts. 4, 21, 25–26, 34–35, 47):** Dropbox Sign trata datos identificativos, de contacto y trazas de auditoría como **Responsable** (datos de cuenta/facturación) y datos contractuales/sensibles/de menores como **Encargado** de clientes corporativos o educativos. El **Art. 34** exige un contrato de encargo que fije instrucciones, prohíba otros usos y ordene devolver o destruir los datos al terminar el servicio. El **Art. 35** exige contrato equivalente con subencargados (p. ej., infraestructura cloud o proveedores de SMS/IA).
  * **Transparencia y derechos (Arts. 8, 12, 13–17, 20):** Exige informar previamente en lenguaje claro (finalidades, base legal, conservación, transferencias, contacto del DPO) y atender derechos de acceso, rectificación, eliminación, oposición y portabilidad en máximo **15 días**.
  * **Seguridad y notificación de brechas (Arts. 37, 39, 43 y 46):** Obliga a mantener cifrado, resiliencia y protección desde el diseño y por defecto. Con la **reforma del Art. 43 (mayo 2026)**, el responsable debe notificar toda vulneración de seguridad a la **Autoridad de Protección de Datos Personales**, al **organismo de control competente** y al **CSIRT correspondiente** en máximo **5 días** (y al titular afectado en **3 días** si hay riesgo para sus derechos, Art. 46). El encargado debe avisar al responsable en **2 días** (Art. 43).
  * **Transferencias internacionales (Arts. 55–60):** Alojar documentos firmados fuera de Ecuador exige país con nivel adecuado (Art. 56), garantías adecuadas vinculantes (Art. 57), Normas Corporativas Vinculantes aprobadas (Art. 58) o autorización/excepción expresa (Arts. 59–60).
  * **Sanciones (Arts. 67–72):** Multas administrativas del **0.1% al 0.7%** del volumen de negocio por infracciones leves y del **0.7% al 1%** por infracciones graves (como no implementar medidas de seguridad, no firmar contratos de confidencialidad con personal/encargados, transferir datos sin requisitos o no notificar brechas).

---

## Eje 3: Comercio Electrónico, Firmas Electrónicas y Mensajes de Datos
* **Instrumento y vigencia:** **Ley de Comercio Electrónico, Firmas Electrónicas y Mensajes de Datos**, Ley 67, R.O. Suplemento 557 de 17 de abril de 2002 (**Estado: Vigente**, con derogatoria del Art. 9 y reforma al glosario de la Disp. Gen. Novena por la LOPDP en 2021). Complementada por la regulación de **ARCOTEL** (Norma Técnica ARCOTEL-2024-0176).
* **Conclusión de aplicabilidad:** **Aplica directamente (Eje crítico del caso).**
* **Artículos pertinentes y relación con Dropbox Sign:**
  * **Equivalencia funcional (Arts. 2, 13 y 14):** Los mensajes de datos y firmas electrónicas tienen igual valor jurídico que los documentos escritos y firmas manuscritas, y son admitidos como prueba en juicio.
  * **Requisitos de validez (Art. 15):** Exige que la firma sea individual y exclusiva, permita verificar inequívocamente la autoría mediante dispositivos técnicos establecidos en la ley y sus reglamentos, tenga un método confiable e inalterable, y los datos de creación estén bajo control exclusivo del signatario.
  * **Diferencia clave: Firma simple vs. Firma certificada (Arts. 20, 22, 28, 29, 52–54 y Disp. Gen. Primera):**
    * Bajo el **Art. 53**, solo cuando se presenta como prueba una firma electrónica **certificada por una Entidad de Certificación de Información (ECI) acreditada** en Ecuador, **se presume legalmente** que cumple los requisitos de ley, que los datos no han sido alterados y que pertenece al signatario.
    * Si una firma de Dropbox Sign no proviene de una ECI acreditada en Ecuador ni ha sido revalidada localmente conforme al **Art. 28** y la **Disposición General Primera** (mediante una ECI nacional acreditada ante ARCOTEL), sigue siendo admisible como mensaje de datos (Art. 52), pero **pierde la presunción legal automática** y, en caso de impugnación, quien la invoca asume la carga probatoria técnica.
    * Asimismo, para **desmaterializar** documentos físicos que por ley requieren instrumento físico, el texto exige firmas certificadas ante entidad autorizada conforme al Art. 29.
  * **Contratación electrónica y derechos del consumidor (Arts. 45–50):** Valida los contratos por mensajes de datos (Art. 45), aclara que la sola recepción o apertura no implica aceptación (Art. 46), fija el domicilio del consumidor en contratos de consumo (Art. 47) y exige consentimiento expreso e información previa clara sobre copias impresas y retiro del consentimiento (Arts. 49–50).
  * **Responsabilidades y sanciones (Arts. 30–31, 40–41):** Si Dropbox Sign buscara acreditarse como ECI ante ARCOTEL, respondería **hasta por culpa leve** (con carga de la prueba a su cargo, Art. 31), debería constituir garantía de al menos 5% de las operaciones garantizadas (Art. 30.8) y estaría sujeta a sanciones administrativas de amonestación, multas de **$500 a $6,000 USD**, suspensión hasta por 2 años o revocatoria definitiva (Art. 41).

---

## Eje 4: Transparencia y Acceso a la Información Pública
* **Instrumento y vigencia:** **Constitución** (Arts. 18.2 y 91); **Ley Orgánica de Transparencia y Acceso a la Información Pública (LOTAIP)**, Ley 2004-34, R.O. Suplemento 337 de 18 de mayo de 2004 (**Estado: Vigente** según texto en cuaderno) y su **Reglamento General** (Decreto No. 2471).
* **Conclusión de aplicabilidad:** **Depende de un hecho pendiente de confirmar** (aplica si Dropbox Sign es contratada por instituciones del sector público, empresas públicas o entidades privadas depositarias de archivos públicos o que manejen recursos públicos).
* **Artículos pertinentes y relación con Dropbox Sign:**
  * **Ámbito de aplicación (LOTAIP Art. 3 y Reglamento Art. 2):** Aplica al sector público (Art. 225 Constitución), empresas con participación estatal y personas jurídicas privadas (como ONG o concesionarias) respecto al manejo de recursos públicos o provisión de servicios públicos.
  * **Instituciones privadas depositarias de archivos públicos (Art. 4, num. 1):** Establece que *"el Estado y las instituciones privadas depositarias de archivos públicos, son sus administradores y están obligados a garantizar el acceso a la información"*. Si una entidad pública usa Dropbox Sign para firmar y custodiar contratos o resoluciones públicas, esos archivos siguen sujetos a publicidad y gratuidad de acceso (Art. 4 num. 2, Art. 7).
  * **Denegación y sanciones (Arts. 21 y 23; Reglamento Arts. 15, 19–21):** La denegación ilegítima o entrega incompleta/alterada acarrea a funcionarios públicos multa de un mes de sueldo, suspensión de 30 días sin sueldo o destitución. Para **representantes legales de personas jurídicas de derecho privado poseedoras de información pública** que incumplan resoluciones judiciales de entrega, el **Art. 23** prevé multas de **$100 a $500 USD por cada día de incumplimiento**.

---

## Eje 5: Propiedad Intelectual
* **Instrumento y vigencia:** **Constitución** (Arts. 22, 321, 322 y 385–388); **Ley de Comercio Electrónico** (Art. 4); referencia oficial al **Código Orgánico de la Economía Social de los Conocimientos, Creatividad e Innovación (COESCCI / Código Ingenios)** publicada en R.O. Suplemento 899 de 09 de diciembre de 2016 (citado en la Disposición Reformatoria Tercera de la LOPDP).
  * *Nota metodológica de fuentes:* El texto completo del COESCCI no forma parte de los documentos cargados en el cuaderno; por rigor documental, las conclusiones se sustentan en los preceptos constitucionales y legales vigentes disponibles en las fuentes, dejando indicada la verificación del articulado específico del COESCCI sobre derechos de autor de software y registro ante el SENADI.
* **Conclusión de aplicabilidad:** **Aplica directamente.**
* **Disposiciones pertinentes y relación con Dropbox Sign:**
  * **Constitución Art. 322:** Reconoce y protege la propiedad intelectual en las condiciones que señale la ley.
  * **Ley de Comercio Electrónico Art. 4:** Dispone expresamente que **los mensajes de datos estarán sometidos a las leyes, reglamentos y acuerdos internacionales relativos a la propiedad intelectual**.
  * *Relación operativa:* Protege en dos vías: (a) los activos propios de Dropbox Sign (código fuente de la app, API, SDKs en 6 idiomas, interfaz y marca) frente a copia o ingeniería inversa no autorizada; y (b) las obras, planos, contratos y documentos protegidos que los usuarios ecuatorianos cargan y firman en la plataforma (donde Dropbox declara no vender datos y ofrecer cifrado e historial de versiones para resguardar la propiedad intelectual del cliente).

---

## Eje 6: Contratos de Software (Perspectiva del Proveedor y del Contratante)
* **Instrumento y vigencia:** **Constitución** (Arts. 52, 54 y 66 num. 16); **Ley de Comercio Electrónico** (Arts. 3, 45–50 y Disp. Gen. Quinta); **LOPDP** (Arts. 34, 35 y 47); **Ley de Ciberseguridad 2026** (Art. 20-I num. 2).
* **Conclusión de aplicabilidad:** **Aplica directamente.**
* **Disposiciones pertinentes y relación con Dropbox Sign:**
  * **Desde la perspectiva del proveedor (Dropbox Sign):**
    * Puede celebrar contratos SaaS y de API por vía electrónica con plena fuerza obligatoria (Ley de Comercio Electrónico Art. 45), incorporando términos y políticas por enlace directo si son conocidos y aceptados expresamente (**incorporación por remisión, Art. 3**).
    * En contratos B2B privados puede pactar jurisdicción y arbitraje telemático (Art. 47 y Disp. Gen. Quinta), pero si contrata directamente con **consumidores finales** en Ecuador aplica la jurisdicción del domicilio del consumidor (Art. 47) y las reglas de información previa y consentimiento expreso (Arts. 49–50; Constitución Art. 52).
    * Debe limitar su responsabilidad bajo el principio de **responsabilidad compartida** (Ley de Ciberseguridad Art. 20-I) exclusivamente a los elementos bajo su esfera de control.
  * **Desde la perspectiva del contratante (empresa o entidad en Ecuador):**
    * Está obligado por el **Art. 34 de la LOPDP** a exigir un contrato de encargo de tratamiento (DPA) que fije instrucciones, confidencialidad y devolución/destrucción de documentos firmados al terminar la suscripción.
    * Bajo el **Art. 20-I num. 2 de la Ley de Ciberseguridad (2026)**, las entidades contratantes tienen facultad legal para exigir a proveedores de servicios digitales (PSD) informes de auditoría y certificaciones internacionales (como SOC 2 Tipo II e ISO 27001).

---

## Eje 7: Ciberseguridad y Normativa Ecuatoriana Aplicable
* **Instrumento y vigencia:** **Ley Orgánica para el Fortalecimiento de la Ciberseguridad**, publicada en el **Registro Oficial Año II, Quinto Suplemento Nº 290 de 22 de mayo de 2026** (reforma la *Ley Orgánica para la Transformación Digital y Audiovisual*, el COIP y la LOPDP). **Estado: Vigente** (con plazos transitorios de reglamentación de 6 a 12 meses).
* **Conclusión de aplicabilidad:** **Aplica directamente** como **Prestador de Servicios Digitales (PSD)** —y con alcance reforzado si instala un centro de datos en Ecuador o presta servicio a infraestructura crítica/sectores esenciales—.
* **Artículos pertinentes y relación con Dropbox Sign:**
  * **Definición de PSD (Art. 2, num. 17 agregado):** Incluye expresamente a toda persona jurídica que provea servicios de procesamiento, almacenamiento, transmisión o seguridad de datos por medios telemáticos, **incluyendo servicios en la nube y centros de datos**.
  * **Ámbito y responsabilidad compartida (Arts. 20-A num. 2 y 20-I):** Aplica a los PSD respecto de los elementos bajo su esfera de control, obligándolos a implementar medidas técnicas y organizativas basadas en estándares internacionales: gestión de riesgos, políticas globales de seguridad, controles de privacidad, cumplimiento de la LOPDP y sistemas de gestión de seguridad de la información (SGSI) con certificaciones internacionales (Dropbox Sign ya declara ISO 27001 y SOC 2 Tipo II).
  * **Principios obligatorios (Art. 20-B):** Confidencialidad, integridad, disponibilidad, control de daños, cooperación con la autoridad, **seguridad y privacidad desde el diseño y por defecto**, resiliencia y **adaptabilidad tecnológica** (incluida transición criptográfica frente a riesgos futuros como computación cuántica).
  * **Gestión de incidentes y CSIRT (Art. 20-H, Art. 14 reformatorio a LOPDP Art. 43, y Disp. Transitoria Sexta):** Crea el **CSIRT Nacional** (en coordinación con el **EcuCERT** de ARCOTEL) y obliga a reportar brechas de datos personales también al CSIRT correspondiente dentro del término de **5 días**.
  * **Infracciones y sanciones (Arts. 20-Q, 20-R, 20-S, 20-T, 20-U, 20-W y 20-Y):**
    * Infracciones leves (0.1% a 0.7% volumen de negocio).
    * Infracciones graves (0.7% a 1%): no implementar medidas mínimas obligatorias, ocultar incidentes significativos u obstaculizar auditorías.
    * Infracciones muy graves (1% a 1.5%): ocultar incidentes críticos, **no informar ataques cibernéticos o brechas que afecten derechos de terceros**, manipular evidencia o destruir registros digitales.
    * Incluye medidas correctivas como auditorías independientes, planes de adecuación y **restricciones temporales para contratar con el Estado** (Art. 20-W).
