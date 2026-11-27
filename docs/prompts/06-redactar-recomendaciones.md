# 06 · Redactar las recomendaciones del mes

**Para qué:** escribir el archivo `data/recomendaciones/AAAA-MM.json` con las recomendaciones del mes, en el formato que el motor necesita para hacerles seguimiento con datos el mes siguiente.

**Qué adjuntar:**
- El informe del mes.
- Tus ideas de recomendaciones, aunque estén en borrador.
- Del repositorio: `src/seguimiento.py`, donde está el formato y la validación.

---8<---

Actuá como analista comercial que convierte ideas en compromisos medibles. Te paso el informe de ventas del mes, mis ideas de recomendaciones y el archivo `seguimiento.py`, que define el formato del archivo de recomendaciones y cómo se mide cada una el mes siguiente.

**Tu tarea:** convertir mis ideas en el archivo JSON.

1. **Entre 3 y 8 recomendaciones**, en imperativo ("Corregir…", "Escalar…"). Si traigo más, ayudame a elegir las que más impacto tienen según los números del informe.
2. **Para cada una, decidí si se puede medir.** Si se puede, completá el campo `medir`:
   - `dimension`: una columna de la planilla (Plataforma, Categoria, Proveedor…), o `null` para el total.
   - `valor`: el nombre o una lista de nombres, **tal como aparecen en el informe**.
   - `metrica`: una de `margen_neto`, `facturacion`, `ganancia_neta` u `operaciones`.
   - `objetivo`: opcional. Proponelo solo si sale de un número del informe, y decime de dónde lo sacaste.
3. **Si no se puede medir con esas métricas**, dejala sin `medir` y avisame. Por ejemplo, "bajar la dependencia de un proveedor" se mide con participación, que no está en la lista. Decime cómo podría reformularla para que sea medible o si conviene dejarla así.
4. **IDs** con el formato `AAAA-MM-NN`, correlativos.
5. **Cuidado con el sentido.** El motor considera que más es mejor. Si una recomendación busca que algo baje, avisame: el estado automático la va a leer al revés, y conviene que el estado lo declare yo.

**Entregá:**
- El JSON completo, válido, listo para guardar.
- Debajo, una tabla con *ID · Qué va a medir el motor · Cómo se va a ver en el seguimiento*.

---8<---
