# H01 · Validez Probatoria y Presunción Legal de Firmas Electrónicas (Prioridad #1)

> **Prioridad del expediente:** **#1 (Acción inmediata recomendada)** — Ver justificación y comparación entre Opción A y Opción B en [[03-Hallazgos-y-Priorizacion]].

## 1. Proceso y Obligación Legal

* **Proceso:** Generación, envío y suscripción de contratos en línea mediante el flujo estándar de [[01-Caracterizacion-Dropbox-Sign|Dropbox Sign]] (firma dibujada, escrita o imagen con *audit trail* y *hash* PDF) bajo la promesa comercial de ser *"legalmente vinculantes"*.
* **Obligación aplicable:** [[02-Marco-Regulatorio-Ecuador#Eje 3: Comercio Electrónico, Firmas Electrónicas y Mensajes de Datos|Ley de Comercio Electrónico, Firmas Electrónicas y Mensajes de Datos (LCE), Arts. 14, 15, 28, 29, 52, 53, 55 y Disposición General Primera]]; **Resolución N.º ARCOTEL-2024-0176**; y **Constitución Arts. 52 y 54**. Solo las firmas certificadas por una **Entidad de Certificación de Información (ECI) acreditada ante ARCOTEL** (o certificados extranjeros revalidados por una ECI local) gozan de la **presunción legal** de autoría e integridad del **Art. 53** y permiten desmaterializar documentos solemnes.

## 2. Riesgo Identificado

Que contratos críticos firmados en Ecuador (laborales, mercantiles, financieros o con el sector público) sean impugnados judicialmente por carecer de certificado acreditado/revalidado ante ARCOTEL, perdiendo la presunción legal del **Art. 53** (quedando sujetos a libre valoración judicial y peritaje técnico bajo los Arts. 52 y 55), además de exponer a Dropbox Sign a reclamos por información insuficiente al consumidor (**Art. 50 LCE** y **Art. 54 Constitución**).

## 3. Acción Propuesta y Responsable

* **Acción (Opción B seleccionada):**
  1. Publicar una **advertencia legal localizada para Ecuador** en la interfaz en español (ES-LA) y en los Términos de Servicio diferenciando claramente entre firma electrónica simple/avanzada (válida como mensaje de datos entre partes que la acuerden conforme al Art. 28 inc. 3 LCE, pero sin presunción del Art. 53) y firma electrónica certificada acreditada en Ecuador.
  2. Integrar mediante **Dropbox Sign API** un conector compatible con certificados emitidos o revalidados por **ECI acreditadas ante ARCOTEL** (p. ej., Banco Central del Ecuador, Security Data, Consejo de la Judicatura), validando los documentos resultantes mediante **FirmaEC**.
* **Responsable de ejecución:** Dirección de Producto (Localización LATAM), Ingeniería de Integraciones (Dropbox Sign API) y Departamento Legal.

## 4. Evidencia Verificable y Prueba de Aceptación

* **Evidencia solicitada:**
  1. Captura y URL de los Términos de Servicio y pantalla de envío en español mostrando la distinción expresa entre firma simple y firma certificada acreditada en Ecuador.
  2. Convenio técnico o documentación publicada de integración API con al menos una ECI activa en el registro oficial de ARCOTEL.
  3. Acta de prueba funcional con un PDF firmado mediante certificado ecuatoriano a través de Dropbox Sign y verificado positivamente en **FirmaEC**.
* **Prueba de aceptación:** Firmar un contrato de prueba mediante el flujo integrado y conservar su huella original (*hash* PDF). Comparar el original contra una copia alterada y validar ambos en **FirmaEC**. Un revisor independiente debe verificar que: (a) FirmaEC detecta cualquier modificación en la copia alterada; (b) la cadena de confianza del certificado acreditado ante ARCOTEL es válida; y (c) cuando se use firma simple sin certificado acreditado, la interfaz advierte expresamente el alcance probatorio antes del envío.

---
**Navegación:** [[03-Hallazgos-y-Priorizacion]] · [[Mapa-de-debida-diligencia.canvas]] · [[Fuentes]]
