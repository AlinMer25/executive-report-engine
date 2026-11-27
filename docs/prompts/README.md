# Prompts para implementar el motor con asistencia de IA

Este motor está hecho para una planilla y un negocio concretos. Estos prompts sirven para que cualquier persona, sepa programar o no, pueda adaptarlo a la suya con ayuda de un asistente de IA (Claude, ChatGPT, Gemini u otro).

## Cómo usarlos

1. Abrí el prompt que necesitás y copiá **todo** el bloque que está entre las líneas `---8<---`.
2. Pegalo en una conversación nueva con el asistente.
3. Adjuntá lo que pide la sección **"Qué adjuntar"** de cada prompt: la planilla completa, los informes generados o los archivos del código, según el caso. Si el asistente puede leer repositorios de GitHub, alcanza con pasarle el link del repo en lugar de los archivos del código.
4. Respondé lo que te pregunte. Los prompts le piden que no avance sin tu confirmación en las decisiones importantes.

## Los prompts

| # | Prompt | Cuándo usarlo |
|---|---|---|
| 01 | [Diagnóstico de la planilla](01-diagnostico-de-planilla.md) | Antes de todo: ¿mi planilla sirve para el motor? ¿Qué falta? |
| 02 | [Implementación guiada](02-implementacion-guiada.md) | Paso a paso, desde instalar Python hasta tener el primer informe |
| 03 | [Adaptar la configuración](03-adaptar-configuracion.md) | Mi planilla tiene otros nombres de columna u otros umbrales |
| 04 | [Reparar la planilla con el anexo](04-reparar-la-planilla.md) | El informe trae filas a revisar y quiero arreglarlas en orden |
| 05 | [Completar el informe](05-completar-el-informe.md) | Redactar las partes marcadas `[Completar]` sin inventar números |
| 06 | [Redactar las recomendaciones](06-redactar-recomendaciones.md) | Escribir el archivo JSON de recomendaciones del mes |
| 07 | [Ensayar la reunión](07-ensayar-la-reunion.md) | Practicar las preguntas de gerencia antes de presentar |
| 08 | [Resolver un error](08-resolver-un-error.md) | El programa se detuvo con un mensaje que no entiendo |

El orden de la tabla es el orden natural de uso: diagnosticar, implementar, adaptar, y después, todos los meses, reparar, completar, recomendar y ensayar.
