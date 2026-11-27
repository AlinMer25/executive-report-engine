# Informes de muestra

Generados por el motor con **datos sintéticos** (`src/sample_data.py`, semilla fija) en **modo público**:

```bash
python -m src.report --archivo data/sample/ventas_sinteticas.xlsx --mes 2026-09 \
  --modo publico --dotacion "2026-08=2,2026-09=3"
```

| Archivo | Qué es |
|---|---|
| `Informe_Ventas_2026-09_trimestral_publico.docx` | Informe ejecutivo completo |
| `Resumen_QA_2026-09_trimestral_publico.docx` | Resumen y QA para la reunión |
| `img/` | Capturas de las primeras páginas, para verlas sin descargar nada |

En modo público, **1 u. = 1% de la facturación de abril 2026** (el mes base). Los márgenes, las variaciones y las participaciones son reales; los montos conservan sus proporciones, pero no su magnitud. Los proveedores llevan pseudónimo.

Las marcas `[Completar: …]` son intencionales: el motor escribe los números y deja al analista la interpretación.
