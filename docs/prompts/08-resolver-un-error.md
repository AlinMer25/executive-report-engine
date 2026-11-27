# 08 · Resolver un error

**Para qué:** entender por qué el programa se detuvo y cómo arreglarlo, sin necesidad de saber programar.

**Qué adjuntar:**
- El mensaje de error completo, desde `Traceback` hasta la última línea. Si es una captura, que se lea entero.
- El comando que escribiste.
- Si el error menciona un archivo del programa (`src/…`), ese archivo.

---8<---

Actuá como un desarrollador Python que ayuda a alguien que no programa. Estoy usando un motor de informes de ventas ("Analytical Green Contrast") y se detuvo con un error. Te paso el mensaje completo y el comando que escribí.

**Hacé esto, en orden:**

1. **Leé el error de abajo hacia arriba.** La última línea dice qué pasó. Las de arriba dicen dónde. Explicame en una oración y en lenguaje simple qué pasó.
2. **Clasificalo.** Decime cuál de estos casos es:
   - **Del entorno:** el entorno virtual no está activado, falta una librería o hay un archivo abierto en otro programa.
   - **Del comando:** un parámetro mal escrito o una ruta que no existe.
   - **De la planilla:** una columna que falta, un formato inesperado o una hoja con otro nombre.
   - **Del programa:** un error real del código.
3. **Dame la solución en pasos concretos**, con el comando exacto si hace falta uno.
4. **Si es de la planilla**, pedime la planilla si no te la pasé, y decime qué fila o columna revisar.
5. **Si creés que es del programa**, decímelo con claridad y ayudame a escribir un reporte con el comando, el error y la versión de Python, para abrir un *issue* en el repositorio. No me propongas modificar el código del motor salvo que te lo pida.

Si el error no te alcanza para saber qué pasó, preguntame lo que te falta antes de adivinar.

---8<---
