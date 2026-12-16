# Evidencia IA 01: Verificación Normativa sobre Validez Probatoria de Firmas Electrónicas y Régimen de Brechas en Ecuador

## 1. Objetivo
Verificar en fuentes oficiales ecuatorianas tres afirmaciones jurídicas críticas para el expediente de debida diligencia de **Dropbox Sign**:
1. Si una firma electrónica simple realizada en Dropbox Sign (sin certificado emitido por una Entidad de Certificación de Información acreditada ante ARCOTEL) es nula en Ecuador o si conserva validez probatoria como mensaje de datos, y cuál es el efecto exacto del **Art. 53** vs. **Art. 52** de la Ley de Comercio Electrónico (incluyendo el rol técnico de **FirmaEC**).
2. Si el acceso a datos personales por parte de Dropbox Sign como encargado de tratamiento constituye transferencia internacional bajo la **LOPDP** y las resoluciones vigentes de la **SPDP** en 2026.
3. Cuáles son los destinatarios exactos y el cómputo legal de los plazos de notificación de brechas de seguridad tras la entrada en vigencia de la **Ley Orgánica para el Fortalecimiento de la Ciberseguridad** (22 de mayo de 2026).

## 2. Herramienta, Modelo y Fecha
* **Herramienta / Interfaz:** Gemini (Google — interfaz conversacional con búsqueda web y análisis de archivos adjuntos).
* **Modelo:** Gemini (selección automática de modelo con razonamiento y herramienta `google:search` habilitada).
* **Fecha de consulta:** 16 de diciembre de 2026.

## 3. Configuración y Contexto
* **Funciones habilitadas:** Búsqueda web en tiempo real (`google:search`) sobre portales oficiales (`.gob.ec`, Registro Oficial, SPDP, ARCOTEL, SENADI) y lectura directa de los documentos del expediente (`02-Marco-Regulatorio-Ecuador.md`, `Leyes-y-Articulos-Literales-Ecuador.md`, `03-Hallazgos-y-Priorizacion.md` e `instrucciones.md`).
* **Parámetros de API:** No aplica (ejecución mediante interfaz web estándar sin configuración manual de temperatura ni parámetros de API).

## 4. Prompts Ejecutados
1. **Prompt inicial:**
   > "Analiza y unifica toda la información de los dos archivos `.zip` proporcionados, siguiendo estrictamente las instrucciones y criterios de evaluación de la tarea. Complementa cualquier información faltante mediante fuentes fiables y verificables, garantizando coherencia, precisión y consistencia con el contenido original. Entrégame el archivo final completo, funcional y listo para importar en Obsidian, con una estructura organizada, enlaces internos y formato Markdown adecuado."
2. **Consultas de verificación normativa ejecutadas en el flujo:**
   * `"SPDP-SPD-2026-0004-R" Ecuador encargo transferencia`
   * `"Norma Técnica" "ARCOTEL-2024-0176" firma electrónica Ecuador`
   * `"Ley Orgánica de Transparencia y Acceso a la Información Pública" "245" "2023" Ecuador artículos sanciones`

## 5. Respuesta Obtenida
> *(Síntesis textual de los hallazgos verificados por el modelo a partir de las fuentes oficiales recuperadas)*:
> 1. **Validez probatoria (LCE Arts. 2, 14, 28, 52, 53 y 55; Resolución ARCOTEL-2024-0176):** Una firma electrónica simple en Dropbox Sign **no es nula**; es admisible como medio de prueba en juicio conforme al Art. 52 de la LCE y su eficacia queda sujeta a la libre valoración judicial del Art. 55 (además de ser suficiente entre partes que así lo acuerden expresamente bajo el Art. 28 inciso 3). Sin embargo, **carece de la presunción legal automática** de autoría e integridad del Art. 53, reservada exclusivamente a firmas certificadas por una Entidad de Certificación de Información (ECI) acreditada ante ARCOTEL o revalidadas conforme a la Disposición General Primera. Asimismo, **FirmaEC** es una herramienta oficial de software del MINTEL para firmar y validar documentos, no una entidad certificadora acreditada.
> 2. **Encargo de tratamiento vs. transferencia internacional (LOPDP Art. 34 y Resolución N.º SPDP-SPD-2026-0004-R, Art. 23):** El Art. 23 de la Resolución SPDP-SPD-2026-0004-R (28 de enero de 2026) establece expresamente que en la legislación ecuatoriana el encargo de tratamiento no constituye transferencia ni comunicación internacional de datos personales, debiendo regularse mediante un contrato de encargo (DPA) conforme al Art. 34 de la LOPDP.
> 3. **Notificación de brechas y cómputo en días hábiles (LOPDP Art. 43 reformado por el Art. 14 de la Ley Orgánica para el Fortalecimiento de la Ciberseguridad, R.O. Quinto Suplemento N.º 290 de 22-may-2026):** Las brechas deben notificarse dentro del término de **5 días hábiles** a la **Autoridad de Protección de Datos Personales (SPDP)**, al **organismo de regulación y control competente** y al **CSIRT correspondiente** (y en **2 días término** del encargado al responsable). En el derecho ecuatoriano, *"término"* significa días hábiles, no horas calendario corridas.

## 6. Verificación
* **Afirmación / propuesta revisada:** Correcta calificación jurídica de la firma simple de Dropbox Sign en Ecuador, distinción entre encargo de tratamiento y transferencia internacional, vigencia de la LOTAIP 2023 y cómputo en días hábiles del Art. 43 de la LOPDP reformado en mayo de 2026.
* **Fuentes oficiales de contraste:**
  * *Ley de Comercio Electrónico, Firmas Electrónicas y Mensajes de Datos* (R.O.S. 557, 17-abr-2002), Arts. 15, 28, 29, 52, 53, 55 y Disposición General Primera.
  * *Resolución N.º ARCOTEL-2024-0176* (R.O. Cuarto Suplemento N.º 640, 10-sep-2024).
  * *Ley Orgánica de Protección de Datos Personales* (R.O.S. 459, 26-may-2021), Arts. 34, 43, 46, 71 y 72, y *Resolución N.º SPDP-SPD-2026-0004-R* (28-ene-2026), Art. 23.
  * *Ley Orgánica para el Fortalecimiento de la Ciberseguridad* (R.O. Quinto Suplemento N.º 290, 22-may-2026), Art. 14.
  * *Ley Orgánica de Transparencia y Acceso a la Información Pública* (R.O. Segundo Suplemento N.º 245, 7-feb-2023), Arts. 1, 2, 14, 34 y 35.
* **Resultado de la verificación:** **Confirmado y corregido.** Se descartaron imprecisiones previas del borrador (como afirmar que se producía "inversión de la carga de la prueba", llamar ECI a FirmaEC, convertir términos legales en 48/72/120 horas corridas y citar la LOTAIP derogada de 2004).

## 7. Decisión del Grupo
El grupo **aceptó** íntegramente las precisiones verificadas en las fuentes oficiales y actualizó el análisis jurídico del expediente:
* Se corrigió la redacción sobre presunción probatoria (Art. 53 LCE) y el rol técnico de FirmaEC en [[02-Marco-Regulatorio-Ecuador]], [[Interpretacion-y-Aplicacion-Dropbox-Sign]] y [[H01-Validez-Firma-Electronica]].
* Se incorporó la distinción entre encargo de tratamiento (DPA bajo Art. 34 LOPDP y Art. 23 Res. SPDP-SPD-2026-0004-R) y transferencia internacional en [[H02-Proteccion-Datos-Personales]] y [[H03-Seguridad-y-Transferencias]].
* Se actualizaron los plazos de notificación en días hábiles (*término*) hacia SPDP, órgano de control y CSIRT Nacional en [[H03-Seguridad-y-Transferencias]], y se sustituyó la LOTAIP de 2004 por la **LOTAIP vigente de 2023** en [[02-Marco-Regulatorio-Ecuador]], [[Leyes-y-Articulos-Literales-Ecuador]] y [[H04-Delitos-Informaticos-y-LOTAIP]].
