# H03 · Respuesta a Incidentes (Días Hábiles SPDP/CSIRT), Transferencias e IA

## 1. Proceso y Obligación Legal

* **Proceso:** [[01-Caracterizacion-Dropbox-Sign|Almacenamiento en la nube fuera de Ecuador, integraciones con IA y gestión de incidentes]] (proceso crítico evidenciado por el incidente documentado de abril de 2024 en producción).
* **Obligación aplicable:** [[02-Marco-Regulatorio-Ecuador#Eje 2: Protección de Datos Personales|LOPDP Arts. 37, 39, 43 (reforma mayo 2026), 46 y 56–59]]; **Resolución N.º SPDP-SPD-2026-0004-R**; y [[02-Marco-Regulatorio-Ecuador#Eje 7: Ciberseguridad y Normativa Ecuatoriana Aplicable|Ley Orgánica para el Fortalecimiento de la Ciberseguridad (R.O. 290, 22-may-2026), Arts. 2.17, 20-H, 20-I y 20-R]]. Exige notificar vulneraciones en **2 días término** del encargado al responsable, en **5 días término** del responsable a la **SPDP**, al **organismo de control competente** y al **CSIRT correspondiente**, y en **3 días término** al titular si hay riesgo (plazos en días hábiles).

## 2. Riesgo Identificado

Exposición a sanciones de máxima gravedad por notificación tardía u omisión de reporte de incidentes o por transferencia/comunicación no autorizada a terceros (IA o servidores extranjeros sin garantías): multas del **0,7 % al 1 % del volumen de negocio** bajo la LOPDP (**Art. 72**) y del **1 % al 1,5 % del volumen de negocio** por infracciones muy graves bajo la Ley de Ciberseguridad (**Arts. 20-R y 20-U**), además de restricciones temporales para contratar con el Estado (**Art. 20-W**).

## 3. Acción Propuesta y Responsable

* **Acción:**
  1. Actualizar el *Incident Response Plan* (IRP) de Dropbox Sign incorporando los plazos legales de **2, 3 y 5 días término (días hábiles)** y los canales técnicos de reporte hacia la SPDP, el organismo de control competente y el **CSIRT Nacional / EcuCERT**.
  2. Formalizar instrumentos jurídicos vinculantes para transferencias internacionales (Art. 57 LOPDP y Res. SPDP-SPD-2026-0004-R) y mantener **desactivadas por defecto (*opt-out* predeterminado)** todas las integraciones de IA externas sobre repositorios de documentos firmados (Art. 39 LOPDP).
  3. Endurecer el control de cuentas de servicio no humanas (*service accounts*), rotación periódica de claves API/OAuth y principio de mínimo privilegio en producción.
* **Responsable de ejecución:** Oficial de Seguridad de la Información (CISO / SOC) y Delegado de Protección de Datos (DPD).

## 4. Evidencia Verificable y Prueba de Aceptación

* **Evidencia solicitada:**
  1. Manual actualizado del *Incident Response Plan* con matriz de plazos en días hábiles (2, 3 y 5 días término) y plantillas de notificación a SPDP y CSIRT Nacional, más acta de simulacro anual.
  2. Instrumento jurídico de transferencia internacional registrado ante la SPDP (Art. 59 LOPDP) e inventario de ubicaciones de almacenamiento.
  3. Captura de consola administrativa confirmando que las integraciones de IA de terceros requieren activación explícita (*opt-in*) y registro de auditoría de permisos de cuentas de servicio.
* **Prueba de aceptación:** Ejecutar un ejercicio de mesa (*tabletop exercise*) simulando el compromiso de una cuenta de servicio API con exposición de correos de firmantes ecuatorianos: verificar que el SOC activa alertas internas en menos de 24 horas, emite notificación al cliente responsable dentro de **2 días hábiles** y deja listas las notificaciones formales a SPDP, órgano de control y CSIRT dentro de **5 días hábiles**, comprobando además que las apps de IA están bloqueadas por defecto. (Ver lecciones aplicadas de [[04-Caso-Real-Comparable]]).

---
**Navegación:** [[03-Hallazgos-y-Priorizacion]] · [[Mapa-de-debida-diligencia.canvas]] · [[Fuentes]]
