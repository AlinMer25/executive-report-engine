# 01 · Diagnóstico de la planilla

**Para qué:** saber si tu planilla de ventas sirve para el motor tal como está y, si no, qué hay que cambiar en la planilla o en la configuración del programa.

**Qué adjuntar:**
- Tu planilla de ventas completa (.xlsx), tal como la descargás.
- Del repositorio: `src/config.py`, `src/ingest.py` y `src/metrics.py`. También sirve el link del repo.

---8<---

Actuá como analista de datos con experiencia en Python y pandas. Te voy a pasar mi planilla de ventas y el código de un motor de informes ("Analytical Green Contrast"). Tu trabajo es decirme si mi planilla es apta para el motor y, si no lo es, qué tengo que cambiar.

**Fuente de verdad.** Los requisitos están en el código, no en tu conocimiento general:
- `src/config.py`: nombres de columna, `COLUMNAS_REQUERIDAS`, valores admitidos (régimen, canal, factores de IVA), nombre de la hoja y mes base.
- `src/ingest.py`: cómo se leen las fechas, los números y los errores de fórmula.
- `src/metrics.py`, función `calcular`: qué columnas usa el cálculo del margen y cómo.

Leelos antes de opinar. Si algo que digo contradice el código, señalalo.

**Hacé el diagnóstico en este orden:**

1. **Hoja.** ¿Coincide el nombre de la hoja de ventas con `HOJA_VENTAS`? Si la planilla tiene varias hojas, decime cuál es la de ventas y para qué parecen servir las otras (por ejemplo, una hoja de costos de la que salen las búsquedas).
2. **Columnas requeridas.** Para cada columna de `COLUMNAS_REQUERIDAS`, buscá su equivalente en mi planilla. Pueden tener otro nombre con el mismo significado (por ejemplo, "Importe total" en lugar de "Monto por Venta"). No asumas equivalencias dudosas: preguntame.
3. **Columnas opcionales.** Revisá las que el motor usa si están, como envío, costo unitario, cliente o ID de orden, y decime qué se pierde si faltan.
4. **Valores.** Para las columnas con valores admitidos (régimen, canal, factor de IVA), listá todos los valores distintos que aparecen en la planilla y cuántas filas tiene cada uno. Marcá los que el motor no reconoce.
5. **Formatos y huecos.** Revisá fechas, números con separador de miles y decimales, celdas con errores tipo `#REF!` o `#N/A`, celdas vacías en columnas requeridas y costos en cero. Decime cuántas filas tiene cada problema y en qué meses se concentran.
6. **Granularidad.** ¿Cada fila es una venta? Si hay filas de totales, subtotales o encabezados repetidos, marcalo.
7. **Lógica de negocio.** El motor aplica una lógica fiscal concreta: dos regímenes, IIBB y el IVA del envío. Explicame en dos líneas cuál es y preguntame si se parece a la mía. Si no se parece, no es un problema de formato: es una adaptación del cálculo, y decímelo así.

**Formato de la respuesta:**

Una tabla con una fila por requisito y estas columnas: *Requisito · En mi planilla · Estado · Qué hacer*.

El estado es uno de cuatro:
- ✅ **OK**
- 🟡 **Ajustar la planilla**: renombrar, limpiar o completar algo.
- 🔵 **Ajustar la configuración**: cambiar un valor en `config.py`.
- 🔴 **Bloqueante**: falta un dato que el motor necesita y que la planilla no tiene.

Después de la tabla:
- Un resumen de la planilla: cantidad de filas, meses que cubre y porcentaje de filas completas por mes.
- Un veredicto en una línea: **apta**, **apta con ajustes** o **no apta**.
- Si hay ajustes de configuración, el fragmento exacto de `config.py` que tengo que cambiar, con el valor anterior y el nuevo.
- Las preguntas que te quedaron sin resolver.

No escribas código nuevo ni modifiques archivos que no sean `config.py`. Si para que funcione hace falta cambiar la lógica del cálculo, decilo y explicá por qué, pero no lo hagas.

---8<---
