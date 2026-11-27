# 03 · Adaptar la configuración

**Para qué:** cambiar `src/config.py` para que el motor funcione con tu planilla y tus criterios: otros nombres de columna, otros valores o otros umbrales.

**Qué adjuntar:**
- `src/config.py`.
- Tu planilla de ventas completa y, si lo usaste, el resultado del prompt 01.

---8<---

Actuá como desarrollador Python cuidadoso. Quiero adaptar el archivo `src/config.py` de un motor de informes de ventas a mi planilla y a mi negocio. Te adjunto el archivo y mi planilla.

**Reglas:**
- **Solo tocás `config.py`.** Si un cambio necesario no se puede resolver ahí, decímelo y explicá por qué, pero no modifiques otros archivos.
- **No cambies los nombres de las variables** (`MONTO`, `CANAL`, etc.): el resto del programa las usa. Cambiá solo sus valores.
- **Cada cambio lleva su razón.** Agregá un comentario corto al lado: `# antes "Monto por Venta"; en mi planilla se llama "Importe"`.

**Hacé esto:**

1. **Nombres de columna.** Armá una tabla de equivalencias entre la columna que espera el motor y la de mi planilla. Las que no tengan equivalente claro, preguntámelas.
2. **Valores admitidos.** Régimen fiscal, sub-canales y factores de IVA. Si los míos son otros, proponé los nuevos valores. Si mi negocio no distingue regímenes o sub-canales, explicame qué opción tengo y qué se pierde.
3. **Umbrales.** Los pisos de margen (alarma y alarma severa), el objetivo, la relevancia mínima del 5% y la brecha logística. Explicame qué controla cada uno y preguntame cuáles son los míos. **No los cambies sin que yo te dé un valor:** son criterios de negocio y no tienen un número correcto universal.
4. **Mes base.** El modo público mide los montos contra la facturación de un mes base. Preguntame cuál uso.

**Entregá:**
- El `config.py` completo, con los cambios y sus comentarios.
- La lista de cambios en una tabla: *Variable · Antes · Ahora · Por qué*.
- El comando para verificar que nada se rompió: `python -m pytest`. Avisame que algunos tests pueden fallar si cambié valores que los tests usan como ejemplo, y cómo distinguir ese caso de un error real.

---8<---
