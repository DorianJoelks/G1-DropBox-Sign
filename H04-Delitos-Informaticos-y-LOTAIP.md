# H04 · Protección Penal (COIP) y Transparencia en Archivos Públicos (LOTAIP 2023)

## 1. Proceso y Obligación Legal

* **Proceso:** [[01-Caracterizacion-Dropbox-Sign|Envío de enlaces de firma por correo/SMS, auditorías de seguridad y contratación con entidades públicas o depositarias de recursos públicos]].
* **Obligación aplicable:** [[02-Marco-Regulatorio-Ecuador#Eje 1: Código Orgánico Integral Penal (COIP) y Delitos Informáticos Tipificados|COIP Arts. 178, 180, 229, 230, 232 (reforma mayo 2026 sobre pentesting consentido), 234 y 476]]; **Constitución Arts. 18.2 y 91**; [[02-Marco-Regulatorio-Ecuador#Eje 4: Transparencia y Acceso a la Información Pública (LOTAIP 2023)|LOTAIP vigente (R.O. Segundo Suplemento N.º 245, 7-feb-2023), Arts. 1–3, 7, 10, 14, 34 y 35]]; y **Reglamento General a la LOTAIP (R.O.S. 484, 24-ene-2024), Arts. 2, 15, 22, 23 y 26**.

## 2. Riesgo Identificado

Suplantación de enlaces de firma (*phishing* tipificado en el Art. 230.2 del COIP) o acceso no consentido a expedientes confidenciales (Art. 234 COIP); y, en caso de contratación con sujetos obligados por la LOTAIP 2023, imposibilidad de entregar información pública dentro del plazo legal de **10 días (prorrogable por 5 días)** del Art. 34, generando quejas ante la **Defensoría del Pueblo** (Art. 26 Reglamento) y acciones constitucionales de acceso a la información pública (Art. 91 Constitución).

## 3. Acción Propuesta y Responsable

* **Acción:** Habilitar autenticación reforzada (2FA y códigos de acceso por SMS/PIN) para enlaces de firma de alto valor, documentar el consentimiento expreso y registro técnico previo a toda prueba de penetración (*hacking* ético) conforme al Art. 232 reformado del COIP, e incorporar una **cláusula de exportación y transparencia LOTAIP** en contratos con entidades del sector público o depositarias de fondos públicos.
* **Responsable de ejecución:** Equipo de Ingeniería de Seguridad (AppSec) y Gerencia de Cuentas Corporativas / Sector Público.

## 4. Evidencia Verificable y Prueba de Aceptación

* **Evidencia solicitada:**
  1. Políticas de seguridad y capturas de configuración que habilitan códigos de acceso/2FA en flujos de firma sensibles.
  2. Contratos de autorización expresa e informes de remediación de pruebas de penetración (*pentesting*) alineados con el Art. 232 del COIP.
  3. Cláusula contractual estándar para clientes sujetos a la LOTAIP 2023 garantizando exportación íntegra en formatos abiertos dentro del plazo de 10 días.
* **Prueba de aceptación:** (a) Configurar una solicitud de firma con código de acceso obligatorio y verificar que el acceso sin segundo factor es rechazado; (b) auditar la carpeta de cumplimiento de *pentesting* comprobando que toda evaluación externa cuenta con autorización escrita previa conforme al Art. 232 del COIP; y (c) exportar un lote de expedientes de prueba en formato abierto verificando que la extracción completa toma menos de 24 horas (cumpliendo holgadamente el plazo de 10 días del Art. 34 de la LOTAIP 2023).

---
**Navegación:** [[03-Hallazgos-y-Priorizacion]] · [[Mapa-de-debida-diligencia.canvas]] · [[Fuentes]]
