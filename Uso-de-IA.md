# Uso de IA y Evidencias Técnicas

De acuerdo con las especificaciones del taller, el grupo debe documentar **dos interacciones relevantes** dentro de la carpeta `evidencias-ia/` (o dos verificaciones equivalentes si prescinden de IA):
1. **Interacción 1:** Vinculada a la **verificación de una fuente o afirmación regulatoria** (por ejemplo, contrastar si Dropbox Sign goza o no de presunción legal en Ecuador bajo el Art. 53 de la Ley de Comercio Electrónico y las normas de ARCOTEL, o verificar la reforma de mayo de 2026 al Art. 43 de la LOPDP).
2. **Interacción 2:** Vinculada al **mapa en Canvas, la comparación de acciones o la priorización de un riesgo** (por ejemplo, comparar la Opción A vs. Opción B del Hallazgo 1 en [[03-Hallazgos-y-Priorizacion]]).

---

## Índice de Evidencias
* `evidencias-ia/01-verificacion-regulatoria.md` — Verificación normativa sobre Dropbox Sign y presunción de firma electrónica / ciberseguridad.
* `evidencias-ia/02-priorizacion-y-mapa.md` — Comparación de acciones y priorización del Hallazgo 1.

---

## Plantilla Obligatoria para cada archivo en `evidencias-ia/`

Copie esta estructura dentro de `evidencias-ia/01-verificacion-regulatoria.md` y `evidencias-ia/02-priorizacion-y-mapa.md` completando los campos de su sesión real:

```markdown
# Evidencia IA [01 / 02]: [Título descriptivo]

## 1. Objetivo
[Describir la pregunta, problema o decisión que motivó la consulta.]

## 2. Herramienta, modelo y fecha
* **Herramienta / Interfaz:** Gemini Notebook (Google)
* **Modelo:** [Registrar el nombre del modelo mostrado en la interfaz o indicar si usa selección automática]
* **Fecha:** [DD/MM/AAAA]

## 3. Configuración y contexto
* **Funciones habilitadas:** Búsqueda semántica sobre fuentes cargadas en el cuaderno (sin modificación manual de parámetros de API).
* **Documentos proporcionados:** `Ley-de-Comercio-Electronico-Firmas-y-Mensajes-de-Datos.pdf`, `ley_organica_de_proteccion_de_datos_personales.pdf`, `COIP_act_feb-2021.pdf`, `LOTAIPyReglamento-2015.pdf`, `Registro_Oficial_Ano_II_Quinto_Suplemento_No_290_del_22_de_mayo_de_2026...pdf`, y URLs oficiales de Dropbox Sign.

## 4. Prompts ejecutados
1. **Prompt inicial:** "[Copiar literalmente el prompt utilizado]"
2. **Seguimientos (si hubo):** "[Copiar literalmente]"

## 5. Respuesta obtenida
[Pegar la salida relevante generada por el modelo; si se recorta, indicar dónde se omitió contenido con `[...]`]

## 6. Verificación
* **Afirmación / propuesta revisada:** [Ej. Que Dropbox Sign no cuenta con presunción legal bajo el Art. 53 sin ECI acreditada ante ARCOTEL]
* **Fuente o criterio de contraste:** [Citar el artículo exacto consultado directamente en el PDF oficial, p. ej. Ley de Comercio Electrónico Arts. 28, 29, 52, 53 y Disp. Gen. 1ª]
* **Resultado de la verificación:** [Confirmado / Corregido parcialmente / Descartado]

## 7. Decisión del grupo
[Explicar qué se aceptó, corrigió o descartó, por qué y en qué nota del expediente se refleja la decisión, con enlace interno, p. ej. [[02-Marco-Regulatorio-Ecuador]] y [[03-Hallazgos-y-Priorizacion]].]
```
