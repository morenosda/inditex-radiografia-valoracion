# Bitácora de hallazgos y decisiones

Del 1 al 20: revisión de los datos de partida. Del 21 al 26: errores de la IA detectados en la revisión humana. 27: verificación humana.

| # | Área | Hallazgo | Gravedad | Qué hicimos |
|---|---|---|---|---|
| 1 | Flujo de caja | La fila Capex del PDF mezcla dos criterios: en FY2021-22 es la inversión total y en FY2023-25 solo el inmovilizado material. Faltan 473, 465 y 519 M€ de intangibles. | Alta | Inversión total oficial (1.126 / 1.415 / 1.872 / 2.672 / 2.712). |
| 2 | Flujo de caja | Por lo anterior, el flujo libre operativo − capex sale inflado en FY2023-25 (7.040 vs 6.520 en FY2025). | Alta | Para valorar usamos el FCF tras arrendamientos (definición Inditex): 4.686 en FY2025. |
| 3 | Balance | Activo, pasivo y patrimonio redondeados: activo − pasivo ≠ patrimonio en 4 de 5 años. | Alta | Balance oficial completo, partida a partida. |
| 4 | Resultados | Falta el EBITDA de FY2021-FY2023. | Media | Completado con el oficial: 7.183 / 8.649 / 9.850. |
| 5 | Resultados | Margen bruto FY2023 aproximado (20.760*). | Baja | Oficial: 20.762. |
| 6 | Resultados | EBIT FY2022 incluye −231 M€ no recurrentes (Rusia y Ucrania). | Media | Serie normalizada (5.751) para leer tendencias. |
| 7 | Resultados | En 9M2026 el BAI (6.428) es menor que el EBIT (6.431): los intereses de arrendamientos (−170) superan los ingresos financieros. | Baja | Documentado; el arrendamiento se trata como deuda. |
| 8 | Resultados | FY2024: resultado total 5.877 y atribuido 5.866. | Baja | Usamos siempre el atribuido. |
| 9 | Circulante | Existencias a 31-oct-26 +13,4 % con ventas +8,4 %. | Media | Comparar contra el mismo mes del año anterior; se vigila en el diagnóstico. |
| 10 | Márgenes | El margen de 9M (59,9 %) es estacional: el 4T2025 tuvo 54,8 %. | Media | Para proyectar usamos el margen anual (58,3 %). |
| 11 | Caja | La caja neta a 31-oct-26 crece solo 2,2 % con ventas +8,4 %. | Media | Comentado en generación de caja. |
| 12 | Uso del capital | En FY2025 los dividendos (5.235) superaron el FCF de Inditex (4.686). | Media | Semáforo ámbar: pagado con caja, no con deuda. |
| 13 | Inversión | Capex FY2024-25 con 900 M€/año extraordinarios de logística; 2026: 2.300 ordinario + ~200 extraordinario. | Alta | Supuesto clave del DCF: qué capex es recurrente. |
| 14 | Rentabilidad | El ROCE de 40 % de Inditex (BAI / patrimonio medio) no es el ROIC de clase. | Media | ROIC con la fórmula de clase; tratamiento de caja y arrendamientos explicado. |
| 15 | Balance | El PDF no incluye los pasivos por arrendamiento (5.933 M€ a ene-26). | Alta | Incluidos para valor de empresa y ROIC. |
| 16 | Balance | Impuestos diferidos de pasivo pasan de 394 a 72 entre ene-24 y ene-25. | Baja | Probable reclasificación; no afecta totales. |
| 17 | Calendario | Fecha de resultados FY2026 (10-03-2027) sin respaldo oficial. | Baja | No se usa. |
| 18 | Fuente oficial | El anexo oficial de 2025 tiene erratas (fecha y una línea duplicada). | Baja | No cambian los totales: hasta lo oficial se lee con lupa. |
| 19 | Etiquetas | Yahoo Finance y MarketScreener llaman 2026 al FY2025 de Inditex. | Media | Siempre con la etiqueta de Inditex. |
| 20 | Fuentes | La serie del PDF viene de agregadores; el trabajo exige fuente primaria. | Media | Toda la versión 2 sale de informes oficiales. |
| 21 | IA · Puente EV → Equity | No se restaba el dividendo de 0,875 €/acción pagado el 2-11-2026 (2.726,2 M€). | Alta | Caja neta ajustada: 8.790,9 M€. |
| 22 | IA · Rentabilidad | ROIC calculado con dos métodos (42,4 % y 40,4 %). | Media | Comparación con pares con el método homogéneo (40,4 %). |
| 23 | IA · Semáforo | Umbral de crecimiento del 5 % sin respaldo en las fuentes del curso. | Media | Criterio de clase: CAGR 3-5 años > 8 % verde. |
| 24 | IA · DCF | FCF del 4T2026E con el dividendo contado dos veces (−609 M€). | Alta | Corregido a +2.117 M€; contrastado con el 4T2025 real (+2.308 M€). |
| 25 | IA · Flujo de caja | La IA arrastró el capex con criterio mixto del PDF en el primer borrador. | Alta | Capex = intangible + material en toda la serie. |
| 26 | IA · Balance | La IA aceptó inicialmente el balance redondeado del PDF. | Alta | Balance oficial; 23 checks en OK. |
| 27 | Verificación humana | Banderas rojas 6-8 revisadas a mano el 17-12-2026: partes vinculadas (~49 M€, < 3 % de los alquileres, revelados), auditor (EY, cambio planificado a Deloitte por concurso) y directivos (sin ventas relevantes; compra del presidente). | Baja | Las tres en «No». |
