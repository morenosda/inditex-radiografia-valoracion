# El paso a paso

## 1. Leer con lupa y desconfiar de los datos
Antes de calcular un solo ratio revisamos el PDF de apoyo del curso cifra por cifra. Encontramos un capex con criterio mixto (el flujo libre salía inflado unos 520 M€ al año), un balance redondeado que no cuadraba, datos que faltaban (EBITDA FY2021-23 y pasivos por arrendamiento) y una fecha sin respaldo.

## 2. Ir a la fuente primaria
Rehicimos los cinco años (FY2021-FY2025) más 9M2025 y 9M2026 con los informes oficiales de Inditex. Resultado: una versión 2 del Excel con **23 validaciones automáticas en OK**.

## 3. Un notebook nuevo y un spec a la medida
El notebook del caso Barça/Madrid no cubría valoración ni competencia. Armamos uno nuevo con los pre-works del curso, el proceso de radiografía de clase, los informes de Inditex, H&M y Fast Retailing y el skill DCF de Anthropic. El spec v2 se revisó antes de ejecutarlo: **8 correcciones** dieron el spec v2.1.

## 4. Ejecución en Google Sheets
- Hoja creada con `sheet.new` y spec cargado como `.md` (más ordenado y menos tokens).
- Ejecución por etapas (0-1, 2-4, 5-6, 7, 8 y 9) con revisión humana antes de seguir.
- Cada etapa guardada como versión con nombre (v2.0 → v3.1).
- Aprendizaje: al cerrar la extensión se pierde el contexto; se recupera re-adjuntando el spec con un resumen de lo hecho.

## 5. Completar lo que faltaba
Datos de mercado a la fecha de valoración (cotización, bono español a 10 años, beta, prima de riesgo de Damodaran, precios de los comparables) y verificación de las banderas rojas 6-8 (auditor, partes vinculadas, operaciones de directivos).

## 6. Revisión de cada etapa
Errores de la IA detectados y corregidos, entre otros: el dividendo de noviembre sin restar de la caja, el flujo del 4T2026E con el dividendo contado dos veces, el ROIC comparado con métodos distintos, un umbral de crecimiento inventado y la comparación de nueve meses contra un año completo. El detalle está en [`bitacora.md`](bitacora.md).

## Lo que nos llevamos
Un buen spec con buenas fuentes produce un análisis robusto, pero un trabajo excelente necesita **puntos de control humano dentro del propio proceso**: validar antes de analizar, revisar el spec antes de ejecutarlo, ejecutar por etapas y dejar trazabilidad. La IA ejecuta; el criterio no se delega.
