# Especificación Técnica (Spec v2.1): Radiografía Financiera y Valoración de Inditex (ITX.MC) en Google Sheets

**Destinatario:** Agente de IA ejecutor en Google Sheets.  
**Base de datos de partida:** Hoja oficial que ya contiene las pestañas **`Datos oficiales`** (estados financieros consolidados de Inditex FY2021–FY2025 y 9M2026: cuenta de resultados, balance y flujo de caja) y **`Validaciones`** (23 checks en OK). El agente debe usarlas como fuente y vincularlas mediante fórmulas, **no recrearlas**.  
**Fecha de valoración:** Diciembre de 2026.  
**Moneda y unidad:** Millones de euros (M€), salvo magnitudes por acción (€/acción).  
**Reglas transversales de auditoría:** Toda celda calculada debe contener una fórmula dinámica de Google Sheets (prohibido pegar valores calculados); todos los supuestos deben aislarse en celdas de entrada dedicadas (código de color azul o amarillo según convención) con fuente y fecha de consulta en columna adyacente.

---

## Arquitectura de Pestañas en Google Sheets

El agente debe trabajar sobre las pestañas existentes (**`Datos oficiales`** y **`Validaciones`**) y crear/poblar las siguientes pestañas en orden lógico de dependencias:

0. **Pestañas base existentes (`Datos oficiales` y `Validaciones`):** Fuente única de datos históricos (FY2021–FY2025 y 9M2026) y sus 23 checks de cuadre en OK. El agente debe referenciar estas pestañas desde las hojas de cálculo posteriores sin duplicarlas ni recrearlas.
1. **`00_Portada_y_Supuestos`**: Metadatos del análisis, fecha de valoración (diciembre de 2026), cotización de referencia de ITX.MC en la fecha de valoración (con fuente y fecha), calendario fiscal, tabla de supuestos de radiografía (tasa fiscal, ajuste EBIT 2022, desglose CapEx, comportamiento de costes del test de estrés, aproximación de Altman X2 si aplica) y bloque de supuestos de valoración (Bear / Base / Bull) con selector de escenario.
2. **`02_Radiografia_Ratios`**: Cálculos anuales vinculados a `Datos oficiales` (FY2021–FY2025 y 9M2026 donde aplique) de solvencia, liquidez, eficiencia/circulante, rentabilidad (DuPont y ROIC) y calidad del beneficio (Owner Earnings, conversión de caja, 8 banderas rojas, test de estrés -30 %, Piotroski F-Score y Altman Z'').
3. **`03_Diagnostico_Semaforo`**: Tablero resumen con semáforo por dimensión (color por nivel + flecha por tendencia) y los 3 a 5 bullets ejecutivos de diagnóstico.
4. **`04_Competencia_Entorno`**: Matriz comparativa Inditex vs. H&M vs. Fast Retailing (crecimiento, márgenes, ROE/ROIC, caja neta/deuda) y síntesis estructurada de ventajas competitivas y riesgos de las *earnings calls*.
5. **`05_WACC_y_DCF`**: Cálculo del WACC vía CAPM, estimación de `FY2026E` como año base (9M2026 real + guía 2026), proyección de FCF a 5 años (`FY2027E–FY2031E`), descuento con periodo parcial desde la fecha de la cotización de referencia, valor terminal a perpetuidad, puente EV → Equity Value (con caja neta al 31-10-2026) y precio objetivo por acción.
6. **`06_Multiplos_Comparables`**: Tabla de múltiplos de mercado (PER y EV/EBITDA con EV ajustado por arrendamientos NIIF 16) de comparables (H&M, Fast Retailing y media/mediana sectorial) y valoración implícita de Inditex, reconociendo como limitación que solo se dispone de dos comparables.
7. **`07_Sensibilidad_MonteCarlo`**: Tablas 2D de sensibilidad (5×5 con recálculo completo mediante fórmulas) de `WACC × g` y `Crecimiento de ventas × Margen EBIT`, más simulación de Monte Carlo (≥ 1.000 iteraciones) con distribución del precio por acción y probabilidad de superar la cotización.
8. **`08_Conclusion_y_UsoIA`**: Veredicto de valoración, catalizadores que cambiarían la tesis y registro auditable de uso de IA, validaciones humanas y errores detectados.

---

## Etapa 0. Validación de datos y trazabilidad

* **Objetivo:** Garantizar la integridad, homogeneidad contable y trazabilidad de cada cifra histórica y de mercado antes de calcular ratios o proyecciones.
* **Datos de entrada:** Pestañas existentes **`Datos oficiales`** y **`Validaciones`** (estados financieros consolidados de Inditex FY2021–FY2025 y 9M2026 bajo NIIF-UE con 23 checks en OK), datos de mercado obtenidos en la fecha de valoración (diciembre de 2026) —cotización de cierre de ITX.MC y de los comparables, $R_f$, $\beta$ y $ERP$— con fuente y fecha explícita, y número de acciones diluidas/medias (3.116.091.486 en FY2025; 3.115.614.088 en 9M2026).
* **Reglas obligatorias de adaptación a Inditex:**
  * **Calendario fiscal:** Del 1 de febrero al 31 de enero (`FY2021` cierra el 31-01-2022; `FY2025` el 31-01-2026; `9M2026` cubre 01-02-2026 a 31-10-2026). No mezclar años naturales con fiscales.
  * **Tasa fiscal efectiva:** Usar la tasa efectiva real de Inditex (~22,4 %: `1.800 / 8.020 = 22,44 %` en FY2025; `1.700 / 7.577 = 22,44 %` en FY2024; `1.446 / 6.428 = 22,49 %` en 9M2026), descartando el tipo nominal español del 25 %.
  * **Normalización EBIT FY2022:** Declarar en celda de supuesto el ajuste de **+231 M€** al EBIT reportado de FY2022 (5.520 M€ reportado → 5.751 M€ normalizado) por el impacto extraordinario del cese/provisión de operaciones en Rusia y Ucrania; mantener visibles ambas series (reportada y normalizada).
  * **Desglose de CapEx:** Definir `CapEx Total = Inversión en inmovilizado intangible + Inversión en inmovilizado material` (p. ej., en FY2025: `519 + 2.193 = 2.712 M€`; en FY2024: `465 + 2.207 = 2.672 M€`). Aislar en celda separada los **900 M€/año** de inversión logística extraordinaria en FY2024 y FY2025, así como la guía FY2026 de ~2.300 M€ ordinarios + ~200 M€ extraordinarios en instalaciones corporativas.
  * **Exclusiones metodológicas:** Omitir *look-through earnings* (no es un holding con participadas relevantes no consolidadas) y omitir ajustes de M&A de pyme (sueldo del socio, alquileres a partes vinculadas).
* **Reglas de vinculación y trazabilidad en `00_Portada_y_Supuestos`:**
  * Vincular directamente a `Datos oficiales` y `Validaciones` (verificando que los 23 checks figuren en `OK`). No duplicar ni recrear las tablas históricas.
  * Todo dato de mercado ($R_f$, $\beta$, $ERP$, cotización de Inditex y de los comparables) debe capturarse en la fecha de valoración (diciembre de 2026) con columnas de `Fuente` y `Fecha de consulta`.
  * Check de tasa fiscal efectiva anual vinculado a `Datos oficiales`: `=ABS(Impuesto_sobre_beneficios / BAI)`.
* **Preguntas que debe responder:** ¿Están alineados los periodos fiscales y la moneda en toda la serie? ¿Qué partidas extraordinarias (Rusia/Ucrania 2022, plan logístico 2024–2025) requieren normalización?

---

## Etapa 1. Lectura y cuadre de los tres estados (Proceso A)

* **Objetivo:** Entender el modelo de negocio y verificar a partir de la pestaña **`Validaciones`** que la cuenta de resultados, el balance y el flujo de caja cuadran entre sí antes de calcular ratios.
* **Datos de entrada:** P&L, Balance y Estado de Flujos de Efectivo en **`Datos oficiales`** (FY2021–FY2025 y 9M2026) y los 23 checks de **`Validaciones`**.
* **Fórmulas exactas (referenciadas desde `Validaciones` / `Datos oficiales`, sin recrearlas):**
  1. **Cuadre del Balance:** `=Total_Activo - (Patrimonio_Neto + Pasivo_No_Corriente + Pasivo_Corriente)` → debe ser `0` en todos los ejercicios.
  2. **Cuadre de Caja Final:** `=Caja_Final_Flujo_Efectivo - Efectivo_y_Equivalentes_Balance` → debe ser `0` (p. ej. 5.276 M€ en FY2025; 6.382 M€ en FY2024).
  3. **Evolución de Patrimonio Neto (A4.1):** `=PN_t - (PN_{t-1} + Resultado_Neto_t - Dividendos_pagados_t + Ajustes_conversion_y_otros_t)`.
  4. **Conciliación CFO (A4.2):** `=CFO_reportado - (BAI + D&A + Gasto_fin_arrendamiento + Otros_ajustes - Impuestos_pagados + Variacion_circulante)`.
  5. **Evolución de Activo Fijo Neto (A4.3):** `=Inmovilizado_{t-1} + CapEx_t - D&A_t` comparado contra `Inmovilizado_t` (material + intangible + derecho de uso, explicando altas NIIF 16).
  6. **Definición de FCF de Inditex (A3):** `=CFO - CapEx_Total - Pagos_por_arrendamiento` (en FY2025: `9.232 - 2.712 - 1.834 = 4.686 M€`; en FY2024: `9.288 - 2.672 - 1.802 = 4.814 M€`).
* **Preguntas que debe responder (A1–A3):** ¿El crecimiento de ventas es orgánico y rentable en toda la cascada de márgenes? ¿El flujo de caja operativo acompaña al beneficio neto? ¿El CapEx supera a las amortizaciones (expansión) o las iguala? ¿Los dividendos se cubren con el FCF sin recurrir a deuda?

---

## Etapa 2. Solvencia y liquidez

* **Objetivo:** Evaluar la capacidad de Inditex para atender sus compromisos a corto y largo plazo y entender la financiación negativa de su capital circulante.
* **Datos de entrada:** Activo corriente, Existencias, Deudores, Efectivo y equivalentes, Inversiones financieras temporales (IFT), Pasivo corriente, Acreedores, Deuda financiera (corriente y no corriente), Pasivos por arrendamiento (CP y LP), Ventas, Coste de la mercancía, EBITDA, EBIT y Gastos financieros.
* **Reglas de adaptación a Inditex:**
  * **Sin IVA en circulante:** NO aplicar IVA en DSO ni DPO (grupo internacional de retail multi-jurisdicción). Usar `Coste de la mercancía` en el denominador del DPO y DIO.
  * **Advertencia sobre "Deudores":** Dejar explícito en nota de la tabla que la partida contable **"Deudores"** incluye saldos distintos de clientes comerciales (administraciones públicas, otros deudores varios, anticipos), lo cual matiza la lectura estricta del DSO.
  * **Caja Neta / Deuda Neta:** Seguir la definición oficial de Inditex (Posición Financiera Neta ex-arrendamientos): `Caja Neta = Efectivo y equivalentes + IFT − Deuda financiera corriente − Deuda financiera no corriente` (10.958 M€ en FY2025; 11.517 M€ en 9M2026). Mostrar también la métrica incluyendo pasivos por arrendamiento NIIF 16 para comparabilidad con H&M.
* **Fórmulas exactas:**
  * **Fondo de maniobra contable:** `=Activo_Corriente - Pasivo_Corriente`.
  * **Fondo de maniobra operativo (FMO):** `=Existencias + Deudores - Acreedores` (−4.173 M€ en FY2025; −6.812 M€ en 9M2026).
  * **Liquidez corriente:** `=Activo_Corriente / Pasivo_Corriente`.
  * **Prueba ácida:** `=(Activo_Corriente - Existencias) / Pasivo_Corriente`.
  * **Días de cobro (DSO):** `=(Deudores / Ventas) * 365`.
  * **Días de inventario (DIO):** `=(Existencias / Coste_de_la_mercancia) * 365`.
  * **Días de pago (DPO):** `=(Acreedores / Coste_de_la_mercancia) * 365`.
  * **Ciclo de conversión de caja (CCC):** `=DSO + DIO - DPO`.
  * **Deuda Neta / EBITDA:** `=(Deuda_Financiera_Total - Efectivo - IFT) / EBITDA` (y versión alternativa incluyendo pasivos por arrendamiento NIIF 16).
  * **Cobertura de intereses:** `=EBIT / ABS(Gastos_financieros_totales)` (en Inditex, desglosar los **215 M€** en FY2025 como **gasto financiero por arrendamientos**).
* **Umbrales de semáforo y resolución de conflictos entre fuentes:**
  * *Deuda Neta / EBITDA:* Las fuentes muestran `< 1,5x` verde / `1,5–3x` ámbar / `> 3x` rojo en `PROCESO_RADIOGRAFIA`, `< 2x` cómodo en `buffett-skills` y `< 4x` holgado en `Pre-work_01`. **Elección justificada:** Adoptar el estándar estricto de `PROCESO_RADIOGRAFIA` (`< 1,5x` Verde, `1,5–3,0x` Ámbar, `> 3,0x` Rojo) porque es un grupo retail de gran capitalización con caja neta positiva, donde un umbral de 4x (propio de LBOs/pymes) ocultaría señales tempranas de apalancamiento.
  * *Cobertura de intereses:* `PROCESO_RADIOGRAFIA` fija `> 8x` Verde / `3–8x` Ámbar / `< 3x` Rojo, frente a `> 5x` en `buffett-skills` y `> 1x` en `Pre-work_01`. **Elección justificada:** Adoptar `> 8x` Verde / `3–8x` Ámbar / `< 3x` Rojo de `PROCESO_RADIOGRAFIA` por mayor exigencia prudencial.
  * *Liquidez corriente:* `> 1,5` Verde; `1,0–1,5` Ámbar; `< 1,0` Rojo *(excepción: si el ciclo de caja es negativo, un valor cercano o inferior a 1,0 es estructural y sano, no estrés)*.
  * *Prueba ácida:* `> 1,0` Verde; `0,7–1,0` Ámbar; `< 0,7` Rojo.
  * *DSO / DIO / DPO:* Estable = Verde; +5 a +10 días = Ámbar; subida más rápida que ventas (DSO/DIO) o salto artificial (DPO) = Rojo. *Ciclo de caja:* Negativo o bajando = Verde; Estable = Ámbar; Subiendo = Rojo.
* **Preguntas que debe responder:** ¿Genera el modelo de negocio financiación gratuita de proveedores (CCC negativo)? ¿Qué parte de la carga financiera proviene exclusivamente del gasto financiero por arrendamientos NIIF 16 frente a deuda bancaria?

---

## Etapa 3. Rentabilidad (Márgenes, DuPont y ROIC)

* **Objetivo:** Medir la capacidad de fijación de precios, la eficiencia operativa y si el retorno sobre el capital invertido supera ampliamente el coste de capital (WACC).
* **Datos de entrada:** Ventas, Margen bruto, EBITDA, EBIT (reportado y normalizado FY2022), Beneficio neto, Activos totales (inicio y cierre para promedios), Patrimonio neto, Deuda financiera, Efectivo + IFT, Pasivos por arrendamiento y Derecho de uso.
* **Fórmulas exactas:**
  * **Cascada de márgenes:**
    * Margen bruto = `=Margen_Bruto / Ventas`. *(Regla: usar márgenes anuales para proyectar; el margen bruto de 9M es estacional, p. ej. 59,9 % en 9M2026 vs 58,3 % en FY2025).*
    * Margen EBITDA = `=EBITDA / Ventas`.
    * Margen EBIT = `=EBIT / Ventas`.
    * Margen neto = `=Beneficio_Neto / Ventas`.
  * **ROE con descomposición DuPont de 3 factores:**
    * `ROE = (Beneficio_Neto / Ventas) * (Ventas / Activos_Promedio) * (Activos_Promedio / Patrimonio_Neto_Promedio)`.
    * *(Nota: Inditex calcula su ROE oficial sobre PN medio; en FY2025 = `6.220 / 20.036 = 31 %`).*
  * **ROIC y tratamiento explícito de Caja Neta y NIIF 16:**
    * `NOPAT = EBIT * (1 - Tasa_Fiscal_Efectiva)`.
    * **Definición estándar (Capital Invertido Operativo ex-caja neta, con NIIF 16 en balance):** `Capital_Invertido_t = Patrimonio_Neto_t + Deuda_Financiera_Total_t + Pasivos_por_Arrendamiento_t - (Efectivo_t + IFT_t)`. Usar el promedio `(CI_t + CI_{t-1}) / 2`.
    * **Justificación del tratamiento:** Al restar la caja neta (10.958 M€ en FY2025), no se penaliza la rentabilidad operativa por el exceso de tesorería acumulada; al incluir los pasivos por arrendamiento NIIF 16 (5.933 M€ en FY2025: `4.394 LP + 1.539 CP`), se mantiene la coherencia con el EBIT post-amortización de derechos de uso (que ya incluye el gasto de amortización del activo por derecho de uso y excluye el **gasto financiero por arrendamientos** de 215 M€).
    * **Cálculo:** `ROIC = NOPAT / Capital_Invertido_Promedio`. *(Mostrar como métrica de contraste el ROCE reportado por Inditex en su Anexo II: `BAI / (PN_medio + Deuda_Financiera_Neta_media)` = 40 % en FY2025).*
* **Umbrales de semáforo (`PROCESO_RADIOGRAFIA` + `buffett-skills`):**
  * *Margen bruto:* Estable o sube = Verde; cae `< 3 pp` en 3 años = Ámbar; cae `> 3 pp` = Rojo.
  * *Margen EBIT y Margen neto:* Sobre pares (H&M y Fast Retailing) = Verde; en línea = Ámbar; bajo pares = Rojo.
  * *ROE:* `> 15 %` sin apalancamiento extremo = Verde; `8–15 %` = Ámbar; `< 8 %` = Rojo.
  * *ROIC:* `> 15 %` = Verde (> 20 % excepcional); `8–15 %` = Ámbar; `< 8 %` = Rojo.
* **Preguntas que debe responder:** ¿El ROE de Inditex proviene de margen y rotación o de apalancamiento financiero? ¿Cuánto mejora o cambia el ROIC al incluir los pasivos por arrendamiento NIIF 16 y excluir la caja neta? ¿Supera el ROIC al WACC?

---

## Etapa 4. Calidad del beneficio, estrés y scores

* **Objetivo:** Comprobar si el beneficio contable se convierte en caja real recurrente, descartar manipulaciones contables y medir la resistencia ante escenarios extremos.
* **Datos de entrada:** Beneficio neto, D&A, CFO, CapEx (mantenimiento y crecimiento), Pagos por arrendamiento, Variación de capital circulante, Activos totales, Deudores, Existencias, Ventas, Deuda LP, Liquidez corriente, Emisión de nuevas acciones, Patrimonio neto, Capital y Prima de emisión (o Reservas de cuentas anuales 2025).
* **Fórmulas exactas:**
  1. **Owner Earnings (adaptado a Inditex bajo NIIF 16):**
     * `Owner_Earnings = Beneficio_Neto + D&A - CapEx_Mantenimiento - Pagos_por_Arrendamiento - ΔCapital_Circulante_Operativo`.
     * *Separación CapEx (dato no disponible desglosado en hoja → declarar como supuesto):* Estimar `CapEx_Mantenimiento` como **`% de ventas` del CapEx ordinario** (excluyendo los 900 M€/año extraordinarios de logística de FY2024 y FY2025), declarado en celda de supuesto en `00_Portada_y_Supuestos`; y `CapEx_Crecimiento = CapEx_Total - CapEx_Mantenimiento`. Se restan los pagos por arrendamiento (1.834 M€ en FY2025) porque bajo NIIF 16 la amortización del derecho de uso está en D&A pero la salida real de caja del alquiler está en financiación.
  2. **Conversión de caja y devengos:**
     * `Conversión CFO = CFO / Beneficio_Neto`.
     * `Conversión FCF = FCF_Inditex / Beneficio_Neto` (con `FCF_Inditex = CFO - CapEx_Total - Pagos_arrendamiento`).
     * `Devengos (Sloan) = (Beneficio_Neto - CFO) / Activos_Promedio`.
  3. **Checklist de las 8 Banderas Rojas (`buffett-skills`):** Evaluar con fórmula `SI(...)` o verificación cualitativa documentada:
     * (1) Crecimiento de deudores > crecimiento de ventas de forma persistente (recordando que "Deudores" incluye partidas distintas de clientes).
     * (2) Crecimiento de existencias > crecimiento de ventas de forma persistente (vigilar 9M2026: +13 % vs +8,4 % ventas).
     * (3) CFO < Beneficio neto de forma persistente.
     * (4) Uso frecuente de "beneficio ajustado" con grandes divergencias frente a NIIF.
     * (5) Saldo elevado de fondo de comercio (*goodwill*) por adquisiciones caras.
     * (6) Transacciones frecuentes con partes vinculadas poco transparentes.
     * (7) Cambios de auditor o salvedades en el informe de auditoría.
     * (8) Ventas masivas de acciones por parte de directivos.
  4. **Test de estrés (caída de ventas del 30 %):**
     * Simular `Ventas_Estres = Ventas_FY2025 * (1 - 0,30)`.
     * Definir en **celdas de supuestos** en `00_Portada_y_Supuestos` el comportamiento de cada partida de coste ante la caída del 30 %:
       * **Coste de la mercancía:** `100 % variable` (cae un 30 %, manteniendo margen bruto %).
       * **Arrendamientos y D&A:** `100 % fijos` (no se reducen en el corto plazo).
       * **Gastos de personal:** con un **`% fijo` declarado** en celda de supuesto (la parte variable se reduce un 30 % y la parte fija permanece constante).
       * **Otros gastos operativos:** con un **`% variable` declarado** en celda de supuesto (solo esa fracción cae un 30 %).
     * Calcular `EBIT_Estres`, `CFO_Estres` y `FCF_Estres` y responder con fórmula booleana si: (a) cubre vencimientos de deuda y arrendamientos a CP (`Caja + IFT + CFO_Estres > Deuda_CP + Arrendamiento_CP`), (b) sostiene operaciones básicas y (c) evita financiación dilutiva.
  5. **Piotroski F-Score (0–9):** Implementar las 9 señales binarias (`SI(condición; 1; 0)`):
     * `F1`: `ROA_t = BN_t / Activos_{t-1} > 0`
     * `F2`: `CFO_t > 0`
     * `F3`: `ROA_t > ROA_{t-1}`
     * `F4`: `(CFO_t / Activos_{t-1}) > ROA_t`
     * `F5`: `(Deuda_LP_t / Activos_Promedio_t) < (Deuda_LP_{t-1} / Activos_Promedio_{t-1})` *(nota: si deuda financiera LP es 0 en ambos años, evaluar incluyendo arrendamientos LP o asignar 1 por ausencia de apalancamiento financiero)*
     * `F6`: `Liquidez_Corriente_t > Liquidez_Corriente_{t-1}`
     * `F7`: **Evaluar si hubo emisión de nuevas acciones** (`1` si no hubo emisión de capital nuevo, `0` si hubo ampliación/emisión; **no** usar la variación del número medio de acciones, ya que cambia por operaciones de autocartera).
     * `F8`: `Margen_Bruto_t > Margen_Bruto_{t-1}`
     * `F9`: `(Ventas_t / Activos_{t-1}) > (Ventas_{t-1} / Activos_{t-2})`
  6. **Altman Z''-Score (para empresas no manufactureras):**
     * `X1 = (Activo_Corriente - Pasivo_Corriente) / Activos_Totales`.
     * `X2 = Utilidades_Retenidas / Activos_Totales`. *(Dato no disponible directamente en la hoja: usar reservas de las cuentas anuales 2025 o, si no están, aproximar como `Patrimonio_Neto - Capital_Social - Prima_de_Emision`, declarado explícitamente como supuesto).*
     * `X3 = EBIT / Activos_Totales`.
     * `X4 = Patrimonio_Neto_Contable / Pasivos_Totales`.
     * `Z'' = 6,56 * X1 + 3,26 * X2 + 6,72 * X3 + 1,05 * X4`. *(Nota: advertir que el FMO negativo de Inditex comprime X1 por diseño del modelo de negocio, no por estrés).*
* **Umbrales de semáforo:**
  * *Conversión FCF/BN:* `> 0,9` Verde; `0,6–0,9` Ámbar; `< 0,6` Rojo. *(Para Inditex, al restar arrendamientos en su FCF oficial, explicar si el ratio < 0,9 responde al CapEx logístico extraordinario de 900 M€).*
  * *Conversión CFO/BN:* `> 90 %` Verde; `70–90 %` Ámbar; `< 70 %` Rojo.
  * *Devengos (Sloan):* `≤ 0 %` Verde; `0–5 %` Ámbar; `> 5 %` Rojo.
  * *Piotroski:* `7–9` Verde; `4–6` Ámbar; `0–3` Rojo.
  * *Altman Z'':* `> 2,60` Verde (segura); `1,10–2,60` Ámbar (zona gris); `< 1,10` Rojo (riesgo).
* **Preguntas que debe responder:** ¿Cuánta caja libre real queda para el accionista tras mantener el negocio y pagar alquileres? ¿Resiste Inditex una caída del 30 % en ventas sin ampliar capital ni endeudarse?

---

## Etapa 5. Diagnóstico integrado (Semáforo y Bullets)

* **Objetivo:** Sintetizar la salud financiera actual de Inditex en un cuadro visual accionable sin opinar todavía sobre el precio de la acción.
* **Estructura en `03_Diagnostico_Semaforo`:**
  * **Tabla Semáforo (8 filas):** Dimensiones: Crecimiento, Rentabilidad, Calidad de utilidades y caja, Solidez y liquidez, Eficiencia y circulante, Uso del capital, Piotroski F-Score y Altman Z''. Columnas: `Dimensión | Color (Verde/Ámbar/Rojo) | Tendencia (↑ / → / ↓) | Cifra clave FY2025 y 9M2026 | Explicación (¿evento único o estructural?)`.
  * **Diagnóstico en 3 a 5 bullets:** Redactados estrictamente bajo la plantilla `[Veredicto en pocas palabras]. [1–2 cifras con año] + [tendencia] → [qué significa para el negocio]`, cubriendo: (1) Crecimiento y márgenes, (2) Calidad de la utilidad y caja, (3) Balance y riesgo financiero, (4) Retorno sobre el capital (ROIC y DuPont) y (5) Tendencia y qué vigilar (p. ej. inventario +13 % en 9M2026 y gastos operativos +9,1 %).
* **Preguntas que debe responder:** ¿Cuál es el estado de salud operativo y financiero hoy? ¿Qué señales rojas o ámbar son estructurales frente a eventos puntuales?

---

## Etapa 6. Entorno y competencia

* **Objetivo:** Contextualizar el desempeño de Inditex frente a sus dos grandes comparables globales (H&M y Fast Retailing) e identificar ventajas competitivas y riesgos documentados.
* **Datos de entrada en `04_Competencia_Entorno`:**
  * **Inditex (FY2025, cierre 31-01-2026):** Ventas 39.864 M€ (+3,2 % reportado, +7,0 % tcc), Margen bruto 58,3 %, Margen EBIT 20,1 %, Margen neto 15,6 %, ROE 31 %, Caja neta 10.958 M€ (11.517 M€ a 31-10-2026).
  * **H&M (FY2025, cierre 30-11-2025, cifras en SEK m):** Ventas 228.285 M SEK (−3 % en SEK, +2 % en moneda local), Margen bruto 53,4 %, Margen operativo (EBIT) 8,1 %, Beneficio neto 12.085 M SEK (margen neto 5,3 %), ROE 27,1 %, ROCE 15,4 %, Deuda neta incl. NIIF 16 = 57.028 M SEK (1,5x EBITDA; caja neta financiera ex-NIIF 16 de 233 M SEK).
  * **Fast Retailing (FY2025, cierre 31-08-2025, cifras en ¥ m):** Ventas 3.400.539 M¥ (+9,6 %), Margen operativo 16,6 % (`564.265 / 3.400.539`, **especificar explícitamente que se utiliza beneficio operativo reportado y no *business profit*** —o documentar ambos si se contrasta en nota— para mantener homogeneidad con el EBIT de Inditex y H&M), Beneficio atribuible 433.009 M¥ (margen neto 12,7 %), ROE 20,2 %, Efectivo y equivalentes 893.239 M¥ frente a deuda con coste 211.328 M¥ (caja neta positiva).
  * *(Nota de homogeneización: convertir o comparar en tasas %, márgenes y múltiplos, señalando las distintas fechas de cierre fiscal y monedas).*
* **Ventajas competitivas documentadas en *earnings calls*:**
  * Aprovisionamiento en proximidad y plazos cortos (*short lead times*) que permiten reaccionar en temporada a tendencias de moda.
  * Maximización de ventas a precio completo (*full price*) sin depender de promociones.
  * Modelo integrado tienda + online (*Retail Optimisation*: tiendas más grandes y tecnológicas, 5.460 tiendas con ventas +22 % en 3 años mientras el nº de tiendas bajó 6 %).
  * Diversificación geográfica (214–215 mercados, baja cuota en un sector fragmentado) y multiformato (8 conceptos).
* **Riesgos citados en *earnings calls* (2026):**
  * Disrupciones en Oriente Medio: cierre temporal de algunas tiendas franquiciadas en la región y encarecimiento de fletes marítimos y aéreos que presionan coste de mercancía y gastos operativos (OpEx +9,1 % en 9M2026 vs +8,4 % ventas).
  * Impacto divisa (FX): estimado en −1 % en ventas para 2026; viento de cola del USD en 1S2026 que pasa a neutro en 3T y ligero viento en contra en 4T.
  * Evolución de inventarios (+13 % en 9M2026 por timing de aprovisionamiento y fuerte demanda, a vigilar).
* **Preguntas que debe responder:** ¿Por qué Inditex logra márgenes EBIT > 20 % frente al 8,1 % de H&M y 16,6 % de Fast Retailing? ¿Qué riesgos de las *earnings calls* amenazan la estabilidad del margen bruto en 4T2026–2027?

---

## Etapa 7. Valoración (DCF a 5 años y Múltiplos Comparables)

* **Objetivo:** Estimar el valor intrínseco por acción de Inditex mediante DCF a 5 años a fecha de valoración (diciembre de 2026) y contrastarlo mediante múltiplos comparables.
* **Método 1 — DCF a 5 años (`05_WACC_y_DCF`):**
  * **Año base y horizonte:** Estimar **`FY2026E` como año base** combinando `9M2026` real (30.525 M€ de ventas) + guía de cierre de 2026 (**proyectando el margen bruto anual ~58,3 % y nunca el 59,9 % estacional de 9M**). Proyectar **5 años explícitos (`FY2027E–FY2031E`)** a partir de `FY2026E`.
  * **Cálculo del FCF proyectado (unlevered):**
    * `EBIT_t = Ventas_t * Margen_EBIT_t`.
    * `NOPAT_t = EBIT_t * (1 - Tasa_Fiscal_Efectiva)` (~22,4 %).
    * `FCF_t = NOPAT_t + D&A_t - CapEx_t - ΔCapital_Circulante_t - Pagos_Arrendamiento_t`.
    * *Coherencia NIIF 16 (sin doble contabilidad):* Declarar explícitamente en `05_WACC_y_DCF` que los arrendamientos se tratan **vía FCF** (restando `Pagos_Arrendamiento_t` en el flujo proyectado); por ello, **no** se resta el pasivo por arrendamiento en el puente `EV → Equity Value` ni se pondera en el WACC.
  * **WACC por CAPM:**
    * `Ke = Rf + Beta * Prima_de_Riesgo`.
    * `Kd_post_tax = Kd_pre_tax * (1 - Tasa_Fiscal_Efectiva)`.
    * **Ponderación por deuda financiera bruta:** `WACC = Ke * (Market_Cap / (Market_Cap + Deuda_Financiera_Bruta)) + Kd_post_tax * (Deuda_Financiera_Bruta / (Market_Cap + Deuda_Financiera_Bruta))`. **No** ponderar con deuda neta negativa. Dado que la deuda financiera bruta de Inditex es prácticamente nula (`≈ 0`, 2 M€), declarar explícitamente que **`WACC ≈ Ke`**.
  * **Descuento desde la fecha de valoración (con periodo parcial) y Valor Terminal:**
    * Calcular el factor de descuento desde la **fecha de la cotización de referencia** (diciembre de 2026) incorporando el **periodo parcial** restante del ejercicio `FY2026E` (del día de valoración al 31-01-2027, `f_parcial = (31/01/2027 - Fecha_Valoracion) / 365`, descontando solo el FCF pendiente de 4T2026E si se incluye o arrancando el descuento de `FY2027E` en `t_1 = f_parcial + 0,5` bajo convención de mitad de año, y sucesivamente `t_2 = f_parcial + 1,5`, ..., `t_5 = f_parcial + 4,5`).
    * `Valor_Terminal = FCF_FY2031E * (1 + g) / (WACC - g)` (restricción: `g < WACC`).
    * `VP_VT = Valor_Terminal / (1 + WACC)^(f_parcial + 4,5)` (o `f_parcial + 5` según convención de cierre del año 5; dejar fórmula explícita). *(Sanity check: el VP del VT debe representar idealmente 50–70 % del EV; alertar si supera 75–80 %).*
  * **Puente EV → Equity Value:**
    * `Enterprise_Value = VP_FCF_4T2026E_pendiente (si aplica) + SUMA(VP_FCF_FY2027E..FY2031E) + VP_VT`.
    * `Equity_Value = Enterprise_Value + Caja_Neta_31_10_2026` (**11.517 M€**, fecha de último balance reportado).
    * `Precio_Objetivo_DCF = Equity_Value / Acciones_Diluidas` (3.115,61 M acciones en 9M2026).
* **Método 2 — Múltiplos Comparables (`06_Multiplos_Comparables`):**
  * Calcular **PER** (`Precio / BPA`) y **EV/EBITDA** para Inditex, H&M y Fast Retailing.
  * **Ajuste obligatorio EV post-NIIF 16:** Dado que el EBITDA reportado es post-NIIF 16, el Enterprise Value debe incluir los pasivos por arrendamiento en todas las compañías: `EV = Capitalización_Bursátil − Caja_Neta + Pasivos_por_Arrendamiento` (aplicando exactamente el mismo criterio a **Inditex, H&M y Fast Retailing**).
  * Aplicar mediana y media de comparables a los agregados de Inditex (BPA y EBITDA FY2025 / FY2026E) para obtener un rango de valoración relativo y compararlo con el DCF.
  * **Limitación explícita:** Reconocer en la pestaña que la muestra cuenta únicamente con **dos comparables directos cotizados globales** (H&M y Fast Retailing), lo que limita la robustez estadística de la media/mediana.

### Supuestos de valoración a criterio del analista (en `00_Portada_y_Supuestos`)

> **Nota obligatoria de mercado:** Todos los datos de mercado ($R_f$, $\beta$, $ERP$, cotización de Inditex y cotizaciones/capitalizaciones de los comparables) deben obtenerse **en la fecha de valoración (diciembre de 2026)** con fuente y fecha documentada; los valores de la tabla siguiente son únicamente **rangos de referencia**.

| Supuesto | Rango razonable de referencia | Justificación basada en fuentes |
|---|---|---|
| **Tasa libre de riesgo ($R_f$)** | **2,8 % – 3,5 %** | Bono del Estado español a 10 años en la fecha de valoración (referencia del marco español en el curso: ~3,2 %). |
| **Beta ($\beta$)** | **0,85 – 1,10** | Beta histórica a 5 años mensual en la fecha de valoración (Yahoo Finance / Bloomberg); negocio retail líder, diversificado y sin apalancamiento financiero, en torno a la media del mercado. |
| **Prima de riesgo de mercado (ERP)** | **4,5 % – 5,5 %** | Consenso docente en España del 4 %–5 % y estándar de mercado 5,0 %–6,0 % en modelos DCF (actualizar según fuente en fecha de valoración). |
| **Crecimiento a perpetuidad ($g$)** | **2,0 % – 3,0 %** | Rango conservador/moderado alineado con crecimiento del PIB nominal a largo plazo (2,0–2,5 % conservador; 2,5–3,5 % moderado), siempre `< WACC` y `≤ Rf`. |
| **Crecimiento de ventas (`FY2027E–FY2031E`)** | **5,0 % – 8,5 %** (decreciente hacia `4–5 %` en Año 5) | FY2025 creció +3,2 % (+7,0 % tcc), 9M2026 +8,4 % (+9,3 % tcc) y espacio bruto 2026 +5 %; baja cuota en 215 mercados fragmentados. |
| **Margen EBIT futuro** | **19,5 % – 21,0 %** | FY2025 cerró en 20,1 %; la dirección guía márgenes estables a medio-largo plazo (±50 pb en margen bruto) sin buscar expansión agresiva a costa del modelo. |
| **CapEx ordinario / Ventas** | **5,0 % – 6,0 %** | Guía 2026 de 2.300 M€ ordinarios (~5,3 % sobre ventas estimadas) tras concluir el plan logístico extraordinario de 2024–2025. |

* **Preguntas que debe responder:** ¿Cuál es el precio objetivo en los escenarios Bear, Base y Bull? ¿Qué porcentaje del EV depende del Valor Terminal? ¿Coincide el DCF con la valoración por múltiplos PER y EV/EBITDA?

---

## Etapa 8. Sensibilidad y Simulación de Monte Carlo

* **Objetivo:** Cuantificar cómo varía el precio objetivo ante cambios en los supuestos críticos y obtener una distribución probabilística del valor intrínseco.
* **Implementación en `07_Sensibilidad_MonteCarlo`:**
  1. **Dos tablas de sensibilidad 2D (cuadrículas 5×5 con fórmulas explícitas en cada una de las 25 celdas, sin usar la función "Tabla de datos" para garantizar auditabilidad multiplataforma):**
     * **Tabla 1 (`WACC × g`):** WACC en filas (ej. paso de ±0,5 pp alrededor del caso base) y `g` en columnas (1,5 % a 3,5 % en pasos de 0,5 pp). Cada celda recalcula `EV`, `Equity Value` y `Precio por acción`.
     * **Tabla 2 (`Crecimiento medio de ventas × Margen EBIT`):** Crecimiento anual en filas (ej. 4 % a 8 %) y Margen EBIT objetivo en columnas (18,5 % a 22,5 %). Cada celda recalcula los FCF, el VT y el `Precio por acción`.
  2. **Simulación de Monte Carlo (mínimo 1.000 escenarios):**
     * Generar ≥ 1.000 filas en Google Sheets (usando `=NORM.INV(RAND(); media; desv_est)` o `=RAND()` uniforme/triangular en celdas auxiliares, con botón/casilla de congelación o tabla de resultados) variando simultáneamente: `Crecimiento de ventas`, `Margen EBIT`, `WACC` y `g`.
     * **Métricas de salida obligatorias:** Media, mediana, desviación estándar, percentiles P10 / P25 / P75 / P90 del precio por acción, histograma de frecuencias y **probabilidad empírica (`=CONTAR.SI(rango; ">" & Cotizacion_Actual) / 1000`) de que el valor intrínseco supere la cotización de mercado**.
* **Preguntas que debe responder:** ¿Es más sensible la valoración al WACC/g o al margen operativo? ¿Qué probabilidad hay de que Inditex esté infravalorada frente a su cotización actual?

---

## Etapa 9. Conclusión y Uso de IA

* **Objetivo:** Emitir un veredicto razonado de inversión académica y documentar la trazabilidad y el papel de la IA en el proceso.
* **Contenido obligatorio en `08_Conclusion_y_UsoIA`:**
  * **Conclusión de valoración:** Comparar el precio objetivo (rango Bear–Bull, mediana Monte Carlo y múltiplos) con la cotización actual (`ITX.MC`) en la fecha de valoración y responder explícitamente: **¿está Inditex cara, barata o en precio?**
  * **Catalizadores de cambio:** Detallar 3 a 4 factores concretos que harían cambiar la valoración de forma relevante (ej. persistencia de fletes por Oriente Medio reduciendo el margen bruto > 100 pb, aceleración/desaceleración del crecimiento en EE. UU. o conversión del inventario +13 %).
  * **Uso de IA en el proceso:** Documentar qué herramientas LLM/agentes se usaron para cada tarea (extracción, formulación en Sheets, contraste), qué cifras se validaron manualmente contra los anexos oficiales de Inditex/CNMV y qué limitaciones o discrepancias se detectaron.
  * **Disclaimer académico:** Incluir nota explícita de que el análisis es un ejercicio académico y no constituye recomendación de inversión.
