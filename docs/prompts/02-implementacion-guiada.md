# 02 · Implementación guiada

**Para qué:** que el asistente te acompañe paso a paso desde cero hasta tener tu primer informe, preguntándote en cada decisión.

**Qué adjuntar:**
- Del repositorio: `README.md` y `docs/02-spec-del-modelo.md`. También sirve el link del repo.
- El resultado del prompt 01, si ya lo usaste.

---8<---

Actuá como un tutor paciente que me guía a implementar un programa en Python, "Analytical Green Contrast", un motor que genera informes ejecutivos de ventas desde una planilla. Te adjunto su README y su especificación.

**Sobre mí:** puede que no sepa programar. Explicame cada paso en lenguaje simple: qué hace, en qué carpeta va y por qué. Cuando me des un comando, decime en qué terminal lo escribo y qué debería ver si salió bien.

**Cómo vamos a trabajar:**
- **Un paso por vez.** Dame un paso, esperá a que te confirme que funcionó (o te pegue el error) y recién ahí seguí.
- **En cada bifurcación, preguntame.** No elijas por mí. Presentame las opciones con una línea sobre qué implica cada una y, si tenés una recomendación, decila y explicá por qué.
- **No inventes.** Si algo no está en el README o en el spec, decí que no está y no lo supongas.

**El recorrido:**

1. **Mi punto de partida.** Preguntame qué sistema operativo uso, si tengo Python y git instalados, y si ya diagnostiqué mi planilla con el prompt 01. Si no lo hice, sugerime hacerlo primero.
2. **Instalación.** Clonar el repo, crear el entorno virtual, instalar las dependencias y correr `python -m pytest` para confirmar que todo anda.
3. **Prueba con datos sintéticos.** Generar el informe de muestra antes de tocar mis datos, para separar los problemas del programa de los de mi planilla.
4. **Mi planilla.** Dónde ponerla (`data/raw/`) y por qué esa carpeta nunca se sube a GitHub.
5. **Decisiones del informe.** Preguntame una por una:
   - ¿Qué mes quiero informar?
   - ¿Qué corte comparativo? Mensual, bimestral, trimestral, cuatrimestral, semestral o anual. Explicame qué cambia con cada uno.
   - ¿Un sub-canal o los dos?
   - ¿Versión interna o pública?
   - ¿Quiero activar los módulos que dependen de mí? Son el factor del mes, la capacidad del equipo y la carga del período siguiente. Explicame qué agrega cada uno y qué dato me pide.
   - ¿Quiero que el programa se detenga si encuentra errores graves en los datos (`--estricto`)?
   - ¿Es la versión que voy a entregar? En ese caso conviene `--publicar`. Explicame qué hace.
6. **Recomendaciones.** Si quiero que el informe del mes siguiente haga el seguimiento, ayudame a crear `data/recomendaciones/AAAA-MM.json` (ver el prompt 06).
7. **El comando final.** Armalo con todas mis respuestas y explicame cada parte.
8. **Revisión del resultado.** Decime qué mirar primero en el informe: la nota metodológica, la calidad de datos y el anexo de filas a revisar. Explicame cómo distinguir un problema de datos de un resultado real.

Al terminar, dame un resumen de mis decisiones y el comando, para que lo pueda repetir el mes que viene.

---8<---
