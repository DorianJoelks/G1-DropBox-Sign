# Interpretación Jurídica y Aplicación a Dropbox Sign (`Interpretacion-y-Aplicacion-Dropbox-Sign.md`)

> **Propósito:** Este documento realiza un **match 1 a 1** con [[Leyes-y-Articulos-Literales-Ecuador]] mediante los códigos [[Leyes-y-Articulos-Literales-Ecuador#`[LEY-01]` Acceso a la información pública (Art. 18, num. 2)|LEY 01]] a [[Leyes-y-Articulos-Literales-Ecuador#`[LEY-32]` Clasificación de infracciones, sanciones económicas y medidas accesorias (Arts. 20-R, 20-S, 20-T, 20-U y 20-W)|LEY 32]], explicando el alcance jurídico de cada norma y cómo impacta operativamente a **Dropbox Sign** en Ecuador.

---

## Tabla de Match Rápido (1 a 1)

| Código | Ley y Artículos | Eje del Taller | Aplicabilidad a Dropbox Sign |
| :--- | :--- | :--- | :--- |
| `[LEY-01]` | Constitución Art. 18.2 | Eje 4 (Transparencia) | **Condicionada** (si clientes públicos o privados con fondos públicos usan la plataforma) |
| `[LEY-02]` | Constitución Art. 66.16, 19, 21, 25 | Ejes 2 y 6 | **Directa** (contratación, protección de datos y secreto de comunicaciones) |
| `[LEY-03]` | Constitución Art. 91 | Eje 4 (Transparencia) | **Condicionada** (garantía judicial frente a negativa de información pública) |
| `[LEY-04]` | Constitución Art. 92 | Eje 2 (Datos) | **Directa** (derecho de acceso/hábeas data sobre documentos firmados) |
| `[LEY-05]` | Constitución Art. 322 | Eje 5 (Prop. Intelectual) | **Directa** (protección del software de Dropbox Sign y obras de usuarios) |
| `[LEY-06]` | COIP Art. 71 | Eje 1 (Penal) | **Directa** (responsabilidad penal corporativa: multas, clausura, prohibición estatal) |
| `[LEY-07]` | COIP Arts. 178 y 180 | Eje 1 (Penal) | **Directa** (protección penal contra interceptación o difusión de documentos) |
| `[LEY-08]` | COIP Art. 229 | Eje 1 (Penal) | **Directa** (penaliza filtración dolosa de bases de datos de firmantes) |
| `[LEY-09]` | COIP Art. 230 | Eje 1 (Penal) | **Directa** (tipifica *phishing* y suplantación de enlaces de firma) |
| `[LEY-10]` | COIP Art. 232 + Reforma 2026 | Eje 1 (Penal) | **Directa** (ataque a integridad; exime de delito el *hacking* ético autorizado) |
| `[LEY-11]` | COIP Arts. 233, 234, 476, 500 | Eje 1 (Penal) | **Directa** (acceso no consentido y validez probatoria del contenido digital) |
| `[LEY-12]` | LOPDP Arts. 3 y 4 | Eje 2 (Datos) | **Directa** (aplica sin domicilio local; roles de Responsable y Encargado) |
| `[LEY-13]` | LOPDP Arts. 12 y 20 | Eje 2 (Datos) | **Directa** (aviso de privacidad previo y límites a IA automatizada) |
| `[LEY-14]` | LOPDP Arts. 33, 34 y 35 | Ejes 2 y 6 | **Directa** (obligatoriedad de DPA con instrucciones y devolución/borrado) |
| `[LEY-15]` | LOPDP Arts. 37 y 39 | Eje 2 (Datos) | **Directa** (cifrado AES-256, diseño y privacidad por defecto) |
| `[LEY-16]` | LOPDP Art. 43 (ref. 2026) y 46 | Ejes 2 y 7 | **Directa** (notificación de brechas: 2 días encargado, 3 días titular, 5 días APDP/CSIRT) |
| `[LEY-17]` | LOPDP Arts. 47 y 48 | Eje 2 (Datos) | **Directa** (confidencialidad con personal y designación de DPO) |
| `[LEY-18]` | LOPDP Arts. 56, 57 y 59 | Eje 2 (Datos) | **Directa** (garantías obligatorias para residencia/transferencia fuera de Ecuador) |
| `[LEY-19]` | LOPDP Arts. 68, 70, 71 y 72 | Eje 2 (Datos) | **Directa** (multas del 0.1%–0.7% leves y 0.7%–1% graves sobre volumen de negocio) |
| `[LEY-20]` | Ley Comercio Elect. Arts. 2–5 | Ejes 3, 5 y 6 | **Directa** (equivalencia escrita, validez de enlaces y confidencialidad) |
| `[LEY-21]` | Ley Comercio Elect. Arts. 7 y 8 | Eje 3 (Firmas) | **Directa** (conservación con *audit trail*; desmaterialización exige ECI) |
| `[LEY-22]` | Ley Comercio Elect. Arts. 13–15 | Eje 3 (Firmas) | **Directa** (requisitos de individualidad, control exclusivo e inalterabilidad) |
| `[LEY-23]` | Ley Comercio Elect. Arts. 28–29, DG 1ª | Eje 3 (Firmas) | **Crítica** (necesidad de acreditación o revalidación ante ECI de ARCOTEL) |
| `[LEY-24]` | Ley Comercio Elect. Arts. 45, 47, 49, 50 | Eje 6 (Contratos) | **Directa** (contratos electrónicos válidos; domicilio del consumidor) |
| `[LEY-25]` | Ley Comercio Elect. Arts. 41, 52, 53, 55 | Eje 3 (Firmas) | **Crítica** (firma simple entra por Art. 52 sin presunción legal del Art. 53) |
| `[LEY-26]` | LOTAIP 2023 Arts. 3, 4 y 5.4 | Eje 4 (Transparencia) | **Condicionada** (protege datos/secretos como confidenciales; exige disociación) |
| `[LEY-27]` | LOTAIP 2023 Arts. 8, 9 y 10 | Eje 4 (Transparencia) | **Condicionada** (sujetos obligados públicos y privados; custodia sin destrucción) |
| `[LEY-28]` | LOTAIP 2023 Arts. 34, 37, 43, DD 1ª | Eje 4 (Transparencia) | **Condicionada** (plazo 10 días; versión pública; **suspensión del RUP** a privados) |
| `[LEY-29]` | LOPDP Disp. Ref. 3ª (COESCCI) | Eje 5 (Prop. Intelectual) | **Referencial** (remite al Código Ingenios; texto íntegro pendiente de fuente) |
| `[LEY-30]` | Ley Ciberseguridad 2026 Art. 2.17, 20-A | Eje 7 (Ciberseguridad) | **Directa** (Dropbox Sign califica legalmente como PSD bajo responsabilidad compartida) |
| `[LEY-31]` | Ley Ciberseguridad 2026 Arts. 20-H, 20-I | Ejes 6 y 7 | **Directa** (SGSI, auditorías a pedido del cliente, punto técnico y aviso de incidentes) |
| `[LEY-32]` | Ley Ciberseguridad 2026 Arts. 20-R a 20-W | Eje 7 (Ciberseguridad) | **Directa** (multas hasta 1%–1.5% por ocultar ciberataques y restricción estatal) |

---

## Desarrollo Detallado por Bloque (Match Interpretativo)

### Bloque 1: Marco Constitucional (`[LEY-01]` a `[LEY-05]`)
* **Interpretación:** La Constitución blinda tanto el acceso ciudadano a documentos vinculados a fondos o funciones públicas (`[LEY-01]`, `[LEY-03]`) como la libertad contractual, la inviolabilidad de la correspondencia virtual, el derecho a la protección de datos personales (`[LEY-02]`, `[LEY-04]`) y la propiedad intelectual (`[LEY-05]`).
* **Aplicación a Dropbox Sign:** Ninguna cláusula de los Términos de Servicio de Dropbox puede desconocer el derecho de hábeas data del titular ecuatoriano ni restringir el secreto de los documentos enviados para firma sin orden judicial.

### Bloque 2: Delitos Informáticos y Prueba Digital — COIP (`[LEY-06]` a `[LEY-11]`)
* **Interpretación:** El COIP sanciona el acceso ilícito, la interceptación, el *phishing*, la revelación de bases de datos y el sabotaje informático, además de reconocer responsabilidad penal de las personas jurídicas (`[LEY-06]`). Con la reforma de mayo de 2026 (`[LEY-10]`), el *hacking* ético autorizado deja de ser delito.
* **Aplicación a Dropbox Sign:**
  * Protege penalmente a los usuarios ecuatorianos frente a correos falsos que suplanten solicitudes de firma de Dropbox Sign (`[LEY-09]`) o accesos no autorizados a cuentas (`[LEY-11]`).
  * Habilita a Dropbox Sign a ejecutar auditorías de penetración (*pentesting*) sobre su infraestructura en Ecuador sin riesgo penal, siempre que medie consentimiento expreso y registro conforme a la Ley de Ciberseguridad (`[LEY-10]`).
  * Los PDFs firmados y los *audit trails* tienen valor de **contenido digital** en procesos penales (`[LEY-11]`).

### Bloque 3: Protección de Datos Personales — LOPDP (`[LEY-12]` a `[LEY-19]`)
* **Interpretación:** La LOPDP adopta un criterio extraterritorial estricto (`[LEY-12]`): aplica por el solo hecho de ofertar servicios digitales a residentes en Ecuador, incluso de forma gratuita. Exige transparencia previa (`[LEY-13]`), contratos formales con encargados (`[LEY-14]`), seguridad desde el diseño (`[LEY-15]`), notificación rápida de brechas incluyendo al CSIRT tras la reforma de 2026 (`[LEY-16]`), garantías para transferencias internacionales (`[LEY-18]`) y multas porcentuales (`[LEY-19]`).
* **Aplicación a Dropbox Sign:**
  * El plan gratuito (3 firmas/mes) y los planes pagos (\$15/usuario/mes o API \$75/mes) activan automáticamente la sujeción a la LOPDP (`[LEY-12]`).
  * En cuentas corporativas, Dropbox Sign es **Encargado** y debe firmar un **DPA** conforme al Art. 34 (`[LEY-14]`), manteniendo confidencialidad con su personal (`[LEY-17]`).
  * El cifrado **AES-256**, el **2FA** y la **residencia de datos** ayudan a cumplir el Art. 37 (`[LEY-15]`), pero si los documentos salen de Ecuador requieren garantías adecuadas vinculantes o registro previo (`[LEY-18]`).
  * Ante una brecha sobre documentos firmados, Dropbox debe avisar al cliente en **2 días** y, si actúa como responsable, notificar en **5 días** a la APDP y al **CSIRT** (`[LEY-16]`) para evitar multas de hasta el **1%** de su volumen de negocio (`[LEY-19]`).

### Bloque 4: Firmas Electrónicas y Contratos — Ley de Comercio Electrónico (`[LEY-20]` a `[LEY-25]`)
* **Interpretación:** Es la norma decisiva para el producto. Aunque reconoce equivalencia jurídica general a mensajes de datos y firmas (`[LEY-20]`, `[LEY-22]`), establece **dos niveles probatorios** (`[LEY-25]`):
  1. **Prueba simple (Art. 52):** Aplica a cualquier firma electrónica o certificado extranjero no acreditado localmente; si se impugna, el interesado debe probar su fiabilidad técnica.
  2. **Presunción legal (Art. 53):** Reservada exclusivamente a firmas certificadas por una **ECI acreditada ante ARCOTEL** (`[LEY-23]`), o a certificados extranjeros **revalidados** mediante una ECI acreditada en Ecuador (Disposición General Primera, `[LEY-23]`).
* **Aplicación a Dropbox Sign:**
  * Su **registro de auditoría con marca de tiempo** y sus **documentos protegidos** cumplen los requisitos técnicos de conservación del Art. 8 (`[LEY-21]`).
  * Sin embargo, como Dropbox Sign **no es una ECI acreditada ante ARCOTEL**, sus firmas simples y certificados eIDAS/QES entran por el **Art. 52** y **no gozan de la presunción del Art. 53** ni sirven para desmaterialización válida (`[LEY-21]`).
  * Sus enlaces a Términos y Condiciones son válidos por **incorporación por remisión** (`[LEY-20]`), pero en contratos con consumidores finales rige el domicilio del usuario en Ecuador (`[LEY-24]`).

### Bloque 5: Transparencia y Acceso a la Información — LOTAIP 2023 (`[LEY-26]` a `[LEY-28]`)
* **Interpretación:** La **LOTAIP vigente (aprobada en enero de 2023)** derogó la antigua ley de 2004 (`[LEY-28]`). Extiende sus obligaciones no solo al sector público, sino también a **personas jurídicas de derecho privado** que reciban o manejen recursos públicos, presten servicios públicos, ejecuten convenios con el Estado o posean información pública (`[LEY-27]`). Al mismo tiempo, protege expresamente como **Información Confidencial** los datos personales (remitiendo a la LOPDP), secretos comerciales y propiedad intelectual (`[LEY-26]`).
* **Aplicación a Dropbox Sign:**
  * Para contratos puramente privados entre particulares, Dropbox Sign no está obligada a transparentar acuerdos, pues están protegidos como información confidencial (`[LEY-26]`).
  * **Si el cliente es sujeto obligado del Art. 8** (entidad pública, empresa pública, concesionaria, ONG con fondos públicos o contratista estatal), los documentos firmados en Dropbox Sign constituyen **información pública** (`[LEY-26]`). El cliente debe poder responder solicitudes en **10 días** (+5 de prórroga) y entregar **versiones públicas aplicando disociación** (`[LEY-26]`, `[LEY-28]`) sin alterar ni destruir los archivos (`[LEY-27]`).
  * Si un sujeto obligado de derecho privado incumple sus deberes de transparencia sobre los contratos custodiados, su representante legal se expone a la **suspensión del Registro Único de Proveedores (RUP)** mientras dure el incumplimiento (`[LEY-28]`).

### Bloque 6: Propiedad Intelectual (`[LEY-29]` + `[LEY-05]` + `[LEY-20]`)
* **Interpretación:** Reconoce derechos de autor sobre software y contenidos digitales bajo la Constitución, la Ley de Comercio Electrónico y el Código Ingenios (COESCCI).
* **Aplicación a Dropbox Sign:** Resguarda el código fuente, marca, plantillas y API/SDKs de Dropbox Sign, así como los derechos de autor de los documentos subidos por los usuarios.

### Bloque 7: Ciberseguridad — Ley Orgánica de Mayo de 2026 (`[LEY-30]` a `[LEY-32]`)
* **Interpretación:** Clasifica a los servicios en la nube como **Prestadores de Servicios Digitales (PSD)** (`[LEY-30]`) bajo el principio de **responsabilidad compartida**: el proveedor responde por lo que está bajo su esfera de control.
* **Aplicación a Dropbox Sign:**
  * Dropbox Sign califica directamente como **PSD** (`[LEY-30]`).
  * Sus certificaciones **SOC 2 Tipo II** e **ISO 27001** respaldan el cumplimiento del Art. 20-I (`[LEY-31]`), y los clientes pueden exigirle informes de auditoría, punto de contacto técnico permanente y aviso oportuno de incidentes.
  * Ocultar incidentes críticos o no informar ataques que afecten derechos de terceros expone a Dropbox a multas de **1% a 1.5%** de su volumen de negocio y a **restricciones para contratar con el Estado** (`[LEY-32]`).
