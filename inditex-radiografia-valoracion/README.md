# Inditex · Radiografía financiera y valoración

Trabajo final del curso **IA aplicada en Finanzas** (La Salle Campus Barcelona) · Simon Dario Moreno · diciembre de 2026

**Veredicto:** Inditex es una empresa excelente, pero a **58,34 €** (cierre BME, 15-12-2026) está **cara** para nuestros supuestos. DCF base: **47,74 €** por acción (−18 %).

| | Valor |
|---|---|
| Cotización de referencia | 58,34 € |
| Precio objetivo DCF base | 47,74 € (−18 %) |
| Rango Bear – Bull | 34,08 – 60,33 € |
| Mediana Monte Carlo (1.000 escenarios) | 47,88 € · 6,9 % de probabilidad de superar la cotización |
| DCF inverso | El precio exige un WACC de 6,94 % (vs 8,02 %) o crecer 10,2 % anual durante 5 años |

> Ejercicio académico; no constituye una recomendación de inversión.

---

## Qué hay en este repositorio

| Archivo | Qué es |
|---|---|
| [`index.html`](index.html) | La presentación (publicada en Vercel) |
| [`spec/spec_v2.1_radiografia_valoracion_inditex.md`](spec/spec_v2.1_radiografia_valoracion_inditex.md) | El spec que ejecutó Claude en Google Sheets |
| [`docs/proceso.md`](docs/proceso.md) | El paso a paso y las decisiones humanas |
| [`docs/bitacora.md`](docs/bitacora.md) | Los 27 hallazgos: errores en los datos, errores de la IA y verificaciones |
| [`docs/fuentes.md`](docs/fuentes.md) | Fuentes oficiales con enlace y fecha |

El análisis completo (cálculos, fórmulas y validaciones) vive en el Excel de Google Sheets que se entrega junto con este repositorio.

## El proceso en una línea

**Validar los datos → ir a la fuente primaria → notebook nuevo con fuentes adaptadas → spec revisado (v2 → v2.1) → ejecución por etapas en Google Sheets con revisión humana en cada una → conclusión.**

## Herramientas

- **NotebookLM:** reunir las fuentes y generar el spec.
- **Claude (chat):** validar datos, buscar fuentes oficiales y revisar cada etapa.
- **Claude en Google Sheets:** ejecutar el spec por etapas (`sheet.new`, spec cargado como `.md`).
- **Skill DCF de Anthropic** ([GitHub](https://github.com/anthropics/financial-services/blob/main/plugins/vertical-plugins/financial-analysis/skills/dcf-model/SKILL.md)): fuente metodológica nueva para la valoración.
- **GitHub + Vercel:** publicar el proceso y la presentación.

Los informes de Inditex, H&M y Fast Retailing no se incluyen en el repositorio: se enlazan a sus fuentes oficiales en [`docs/fuentes.md`](docs/fuentes.md).
