# Expediente de Debida Diligencia: Dropbox Sign (Sistema de Gestión de Documentos Firmados)

## 1. Información General del Proyecto

* **Empresa analizada:** Dropbox, Inc. — Producto focalizado: **Dropbox Sign** (plataforma SaaS y API de firma electrónica y gestión de documentos firmados en la nube, anteriormente HelloSign).
* **País objetivo y supuesto de alcance:** República del Ecuador. Aunque Dropbox Sign es un producto comercial existente a nivel internacional (excepción prevista en las instrucciones del taller), este expediente evalúa su **entrada comercial y adecuación operativa formal en Ecuador**, cubriendo tanto la prestación transfronteriza (web, móvil y API) como la eventual contratación con entidades públicas/privadas y despliegue de infraestructura local.

* **Integrantes del grupo (Grupo 1):** 

	DORIAN JOEL ALBAN LUCAS  
	ERICK MEDARDO ALPUSIG GUAMAN  
	DENNIS ALEXANDER MORALES NAVAS  
	KEVIN ALEXANDER PEÑAFIEL TUZ  
	JEFFERSON WLADIMIR PISTALA CHICANGO  
	JEREMY EDUARDO YUGSI IMAICELA
	
* **Fecha de consolidación:** Diciembre de 2026. 
* **Difusión en red social (resumen visual):** [Ver publicación en red social](https://lnkd.in/p/eMEsNvmz) — Pieza gráfica incluida en la bóveda: 
* ![[Resumen-H01.png|360]]
* **Difusión en Microsoft Teams:** [Publicación en Teams (General — Asignatura Profesionalismo GR2 2026-B)](https://teams.microsoft.com/l/message/19%3AIj2XABhvT4VWWhI7VydoDZXmERm73vfVWTCLSEDVXc81%40thread.tacv2/1797460949873?tenantId=682a4e6a-a77f-4958-a3ac-9e266d18aa37&groupId=fcdde8f1-35b8-4332-bc5f-0255d47b7914&parentMessageId=1796908767535&teamName=Asignatura%20Profesionalismo%20GR2%202026-B&channelName=General&createdTime=1797460949873)

---

## 2. Pregunta Clave de Exposición
> **¿Qué debería hacer primero la empresa, por qué y cómo comprobarían que lo hizo?**

* **Qué hacer primero:** Ejecutar la **Acción B del Hallazgo 1 ([[H01-Validez-Firma-Electronica]])**: habilitar una advertencia legal localizada en español (Ecuador) sobre el alcance probatorio de cada modalidad de firma e integrar en la API y flujo de firma de Dropbox Sign el soporte/revalidación de certificados emitidos por una **Entidad de Certificación de Información (ECI) acreditada ante ARCOTEL** (Art. 28 y Disposición General Primera de la Ley de Comercio Electrónico).
* **Por qué:** Porque la propuesta de valor central de Dropbox Sign es ofrecer contratos *"legalmente vinculantes"*. En Ecuador, aunque una firma electrónica simple tiene validez como mensaje de datos (Arts. 2, 14 y 52 de la LCE), **carece de la presunción legal automática de autoría e integridad del Art. 53** (reservada exclusivamente a firmas certificadas por una ECI acreditada) y no permite desmaterializar documentos solemnes. Operar sin esta adecuación expone a los clientes ecuatorianos a impugnaciones judiciales sin presunción a favor y a Dropbox a reclamos por información insuficiente al consumidor (Art. 50 LCE y Art. 54 de la Constitución).
* **Cómo comprobarlo:**
  1. Verificando el convenio técnico o listado de integración con al menos una ECI activa en el **registro oficial de ARCOTEL**.
  2. Ejecutando una prueba funcional de extremo a extremo firmando un PDF con certificado acreditado ecuatoriano a través de Dropbox Sign y validando su integridad y cadena de confianza en **FirmaEC** (herramienta oficial de validación del MINTEL).
  3. Inspeccionando la interfaz en español (ES-LA) y los Términos de Servicio para confirmar la distinción explícita entre firma simple con registro de auditoría (*audit trail*) y firma certificada acreditada en Ecuador.

*(El análisis comparativo completo entre alternativas y el orden de atención de los cuatro hallazgos se detalla en [[03-Hallazgos-y-Priorizacion]].)*

---

## 3. Mapa Visual y Trazabilidad del Expediente

El expediente sigue la cadena exigida por la rúbrica: **Proceso empresarial → Norma aplicable → Riesgo identificado → Acción propuesta → Evidencia verificable de cumplimiento**.

* **Mapa principal en Obsidian Canvas:** [[Mapa-de-debida-diligencia.canvas]] *(contiene los 4 hallazgos completos, etiquetas causales explícitas, la prioridad única en `H01`, la comparación de dos acciones y enlaces directos a las notas).*

### Notas Principales de Análisis
1. [[01-Caracterizacion-Dropbox-Sign]] — Sector, planes comerciales, procesos operativos, activos de software, certificaciones, antecedente de seguridad (brecha de abril de 2024), inferencias y puntos pendientes de confirmar.
2. [[02-Marco-Regulatorio-Ecuador]] — Evaluación de aplicabilidad y vigencia de los **7 ejes regulatorios** en Ecuador (COIP, LOPDP + resoluciones SPDP, Ley de Comercio Electrónico + ARCOTEL, LOTAIP 2023, COESCCI + SENADI, Contratos de Software y Ley Orgánica para el Fortalecimiento de la Ciberseguridad de mayo de 2026).
3. [[03-Hallazgos-y-Priorizacion]] — Matriz unificada de los **4 hallazgos**, selección de prioridad única (`H01`), comparación formal entre Opción A y Opción B y respuesta a la pregunta clave de exposición.
4. [[04-Caso-Real-Comparable]] — Estudio documentado del caso **Blackbaud, Inc.** (brecha SaaS de 2020 y acuerdo multiestatal de USD 49,5 millones de octubre de 2023), factores de comparabilidad, límites y lecciones aplicadas al expediente.

### Fichas Individuales de Hallazgos (Trazabilidad Directa con el Canvas)
* [[H01-Validez-Firma-Electronica]] — **Prioridad 1:** Validez probatoria y presunción legal de firmas electrónicas ante ARCOTEL.
* [[H02-Proteccion-Datos-Personales]] — Contrato de encargo de tratamiento (DPA) e información previa al firmante bajo LOPDP.
* [[H03-Seguridad-y-Transferencias]] — Protocolo de respuesta a incidentes (plazos de 2, 3 y 5 días término ante SPDP/CSIRT), transferencias internacionales e integraciones de IA.
* [[H04-Delitos-Informaticos-y-LOTAIP]] — Protección penal frente a *phishing*/accesos no consentidos (COIP) y régimen de transparencia para clientes públicos o depositarios de archivos públicos (LOTAIP 2023).

### Compendio Normativo, Fuentes y Evidencias Técnicas
* [[Leyes-y-Articulos-Literales-Ecuador]] — Transcripción literal y ordenada de los artículos ecuatorianos aplicables.
* [[Interpretacion-y-Aplicacion-Dropbox-Sign]] — Matriz de correspondencia 1 a 1 entre cada disposición legal y la operación de Dropbox Sign.
* [[Fuentes]] — Referencias y enlaces oficiales verificados (normativa, reguladores, Dropbox Sign y caso Blackbaud).
* [[Uso-de-IA]] — Índice y metodología de verificación técnica enlazado a `evidencias-ia/01-verificacion-regulatoria.md` y `evidencias-ia/02-priorizacion-y-mapa.md`.
