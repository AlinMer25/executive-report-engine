# 04 · Reparar la planilla con el anexo

**Para qué:** convertir el anexo "Filas a revisar en la planilla" y la sección de calidad de datos del informe en un plan de reparación ordenado, empezando por lo que más distorsiona los números.

**Qué adjuntar:**
- El informe interno generado, que trae al final el anexo de filas a revisar y, en la nota metodológica, la lista de calidad de datos.
- Tu planilla de ventas completa, para que el asistente pueda mirar cada fila marcada y la hoja de costos.
- Del repositorio: `src/validate.py`, donde está qué controla cada regla R01–R17 y la acción sugerida.

---8<---

Actuá como analista de calidad de datos. Te paso el informe que generó un motor de informes de ventas, con su lista de filas con problemas al final, mi planilla completa y el archivo `validate.py` con la definición de cada regla (R01 a R17).

**Tu tarea:** armarme un plan para reparar la planilla.

1. **Agrupá por causa, no por regla.** Varias reglas pueden ser síntomas de un mismo problema. Por ejemplo, un costo en $0,00 (R17) provoca un margen fuera de rango (R01) en la misma fila. Decime qué problema causa los demás.
2. **Priorizá por impacto.**
   - Primero lo que distorsiona los totales: costos vacíos, factores de IVA inválidos, errores de fórmula, montos en cero.
   - Después lo que distorsiona la clasificación: filas sin categoría o sin canal.
   - Al final lo informativo.
3. **Para cada grupo decime:**
   - Qué filas son (por número de fila).
   - Qué revisar en cada una y en qué columna.
   - Si la causa probable está en la fila misma o en otra hoja. Buscalo en la planilla: por ejemplo, si un costo en cero se debe a un producto que falta en la hoja de costos, decime qué producto y con qué nombre aparece.
   - Si se arregla una vez para siempre o va a volver a pasar. Si vuelve a pasar, proponé un cambio en la planilla que lo prevenga.
4. **Duplicados (R11).** No asumas que son errores: dos compras iguales del mismo cliente pueden ser reales. Decime qué columna mirar para distinguirlas, por ejemplo el ID de orden.

**Formato:** una lista de tareas numerada, de la más urgente a la menos, que pueda ir tachando. Al final, una línea con cuántas filas resuelve cada tarea.

No inventes valores para completar celdas. Si la planilla tiene el dato en otro lado (otra fila del mismo producto, la hoja de costos), mostrámelo y decime de dónde lo sacaste; la decisión de cargarlo es mía.

---8<---
