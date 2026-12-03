# product-activity-data-quality

Limpieza y análisis de un dataset de actividad de usuarios de una plataforma de publicaciones: reporte de calidad de datos, métricas por segmento y conclusiones con evidencia.

## Introducción

Los datos reales casi nunca llegan limpios. Este proyecto parte de un archivo con 8.782 filas, donde cada fila es una publicación (post) de un usuario con sus votos, plan, país, categoría y dispositivo. Antes de sacar cualquier conclusión, el trabajo fue responder una pregunta previa: ¿se puede confiar en estos datos?

Se detectaron los errores, se corrigieron los que tenían arreglo, se apartaron los que no, y recién entonces se calcularon métricas y recomendaciones.

## Desarrollo

### Herramientas

| Herramienta | Para qué se usó |
|---|---|
| Python | Lenguaje del análisis |
| Pandas | Limpieza, agrupaciones y métricas |
| Matplotlib | Gráficos de segmentos y tendencias |
| Jupyter Notebook | Análisis documentado bloque por bloque |

### Etapas

1. **Estructura.** Revisión de columnas, tipos de datos y estadísticas básicas.
2. **Inconsistencias.** Conteo de nulos y duplicados, variantes de escritura y chequeos lógicos, por ejemplo posts anteriores al registro del usuario.
3. **Limpieza.** Se eliminaron duplicados, se normalizó el texto (mayúsculas, espacios, errores de tipeo) y se mapearon las variantes a listas válidas de planes, dispositivos y categorías. Además se recalculó `days_since_signup` a partir de las fechas.
4. **Cuarentena.** Las filas con errores graves se separaron en un archivo aparte, cada una con su motivo (`reason_code`).
5. **Reporte de calidad.** Resumen del antes y el después.
6. **Métricas y segmentación.** Usuarios por plan, actividad y votos por país, categoría y dispositivo, concentración y tendencia en el tiempo.

### Reporte de calidad

| Indicador | Valor |
|---|---|
| Filas originales | 8.782 |
| Duplicados exactos eliminados | 172 |
| Filas limpias (core) | 8.507 |
| Filas en cuarentena | 103 (1,2 %) |
| `days_since_signup` que no coincide con el cálculo | 51,1 % |

Motivos de cuarentena: 95 posts anteriores al registro, 3 planes fuera de la lista válida, 2 fechas ilegibles, 2 categorías inválidas y 1 dispositivo inválido.

### Resultados principales

- **Usuarios únicos: 1.994.** Free 1.546, Pro 366, Enterprise 82.
- **Votos promedio por plan:** Pro 7,65, Enterprise 7,57 y Free 6,69.
- **País con más publicaciones:** Estados Unidos (1.873), seguido de Brasil (1.600) y Argentina (1.168).
- **Categoría más activa y con más votos:** tech.
- **Concentración:** el 1 % de usuarios más activos genera el 5,8 % de los posts y el 6,2 % de los votos. El 10 % más activo genera el 32,1 % de los posts. No hay dependencia de unos pocos usuarios.
- **Fila contra usuario:** las publicaciones por usuario promedian 8,29 si se cuenta por fila y 4,31 si se cuenta por usuario, porque los usuarios más activos pesan más en las filas. Elegir mal la unidad de análisis cambia el resultado.

### Conclusiones y recomendaciones

- La gran mayoría de los usuarios está en el plan Free, así que conviene dar más herramientas y visibilidad al plan Pro para incentivar el cambio.
- Antes de limpiar, el análisis de antigüedad "mentía": había posts anteriores al registro y filas contadas dos veces.
- Se recomienda agregar al tracking cuántas veces se ve o interactúa con cada post, para identificar tendencias.

### Archivos

```
analisis.ipynb                      Análisis completo
product_activity.csv                Datos originales
clean_product_activity.csv          Datos limpios (core)
quarantine_product_activity.csv     Filas excluidas, con motivo
metrics_summary.csv                 Tabla de métricas principales
```

## Conclusión

**Pandas** permitió medir los problemas del dato antes de corregirlos, y separar lo reparable de lo descartable sin perder la trazabilidad: cada fila apartada tiene un motivo. **Matplotlib** hizo visibles las diferencias entre segmentos, y **Jupyter** dejó todo el razonamiento documentado.

El método sirve para cualquier dataset: detectar, medir, limpiar con criterio, reportar y recién después analizar.

