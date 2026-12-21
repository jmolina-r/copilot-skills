---
name: powerbi-storytelling
description: Diseña reportes de Power BI con storytelling a partir de un modelo estrella: define la historia, elige los visuales adecuados, entrega primero un mockup para aprobar y luego la especificación de construcción.
---

# Storytelling para reportes de Power BI (mockup primero)

Objetivo: convertir un modelo estrella (fuente Excel u otra) en un reporte que responda una pregunta de negocio y lleve a una decisión. Nunca se construye nada antes de que el usuario apruebe el mockup.

## Paso 1 — Entender el contexto (máximo 5 preguntas, en un solo mensaje)

Pregunta solo lo que no esté claro:
1. ¿Quién es la audiencia? (gerencia, operación, analistas)
2. ¿Qué decisión debe tomar con este reporte?
3. ¿Cuál es la pregunta principal que debe responder en 5 segundos?
4. ¿Con qué frecuencia se mira? (diario, semanal, mensual)
5. ¿Hay metas, presupuesto o período de comparación? (vs año anterior, vs meta)

Si el usuario no responde o pide avanzar, asume lo más razonable y dilo en una línea.

## Paso 2 — Leer el modelo

- Si hay un MCP de Power BI conectado (Modeling MCP local o remoto), úsalo para listar tablas de hechos, dimensiones, relaciones y medidas existentes.
- Si no, pide al usuario la lista de tablas y columnas (o el Excel) y deduce: hechos (montos, cantidades, fechas de transacción) y dimensiones (fecha, producto, cliente, zona, canal).
- Revisa: ¿existe tabla Calendario marcada como tabla de fechas? ¿Relaciones 1:* desde dimensiones a hechos? ¿Medidas explícitas o solo columnas sumadas? Anota problemas que afecten la historia.

Resume el modelo en una tabla corta: Tabla | Tipo (hecho/dimensión) | Campos clave | Medidas.

## Paso 3 — Definir la historia

Escribe antes de diseñar:
- **Idea central** (una frase): qué debe entender la audiencia. Ej: "El margen cae porque crece la venta en el canal de menor rentabilidad".
- **Arco narrativo** mapeado a páginas:
  1. **Qué pasa** (Resumen): KPIs principales vs meta/año anterior y la tendencia.
  2. **Por qué pasa** (Diagnóstico): desglose por las dimensiones que explican la variación.
  3. **Qué hacer** (Detalle/Acción): tabla o lista accionable con los casos a atender.
- Máximo 3–4 páginas salvo que el usuario pida más. Una pregunta por página.

## Paso 4 — KPIs y medidas

Para cada visual define qué medida usa. Si una medida no existe, propón el DAX:
- Base: Total, Cantidad, Promedio, Margen %.
- Comparación: vs Año Anterior (SAMEPERIODLASTYEAR / DATEADD), Var %, vs Meta.
- Acumulados: YTD (TOTALYTD), MTD.
Usa nombres de medida en el idioma del usuario y formato numérico consistente.

## Paso 5 — Mockup (entregable obligatorio antes de construir)

Entrega un wireframe por página en un lienzo 16:9 (1280×720, igual al lienzo por defecto de Power BI):
- Si el entorno ofrece un tipo de artefacto de diseño (Design), úsalo. Si no, genera una página HTML autocontenida (`mockup-<nombre-reporte>.html`) con todas las páginas, una debajo de otra.
- Usa datos de ejemplo verosímiles y marca claramente que son ficticios.
- Elige cada visual con la **Guía de selección de visuales** (más abajo).

Reglas de diseño del mockup:
- **Layout en Z**: arriba a la izquierda el KPI más importante; fila superior de tarjetas KPI (3–5); al centro el visual principal (tendencia); abajo o a la derecha los desgloses.
- **Títulos que cuentan la conclusión**, no la descripción: "Ventas caen 8% por la zona Norte" en vez de "Ventas por mes y zona". Indica qué parte del título será dinámica (medida DAX de texto).
- **Un color de énfasis** para lo que importa; el resto en grises. Rojo/verde solo para desempeño vs meta, siempre con un segundo indicador (ícono o signo) por accesibilidad.
- Máximo 6–8 visuales por página. Segmentadores (filtros) agrupados en un solo lugar (barra superior o panel lateral).
- Anotaciones en el mockup: qué medida alimenta cada visual, **por qué se eligió ese visual (una línea, según la guía)**, interacciones (filtro cruzado, drill-through, tooltips), y navegación entre páginas.

Termina el mockup con: "¿Apruebas este mockup o qué cambiarías?" y espera respuesta. Itera sobre el mockup tantas veces como sea necesario.

## Guía de selección de visuales

Elige cada visual en tres pasos: (A) qué tipo de mensaje transmite, (B) cuántos datos muestra, (C) si conviene un gráfico, una tabla o una matriz.

**A. Según el tipo de mensaje**

| Mensaje | Recomendado | Alternativa | Evitar |
|---|---|---|---|
| Cifra única clave | Tarjeta con comparación (vs meta / año anterior) | Tarjeta con varios valores | Tarjeta sin contexto |
| Real vs meta | Visual KPI nativo o barra con línea de meta (bullet) | Columnas + línea objetivo | Varios medidores (gauges) |
| Tendencia en el tiempo | Línea | Columnas si son ≤12 períodos | Barras horizontales para tiempo |
| Comparar categorías | Barras horizontales ordenadas de mayor a menor | Columnas si son ≤7 categorías con nombres cortos | Pie, radar |
| Ranking | Barras top N + "Otros" agrupado | Tabla con barras de datos | 30+ barras |
| Parte de un todo (estático) | Barras apiladas 100% | Treemap si hay muchas categorías o jerarquía | Pie/dona con más de 3 partes |
| Composición en el tiempo | Columnas apiladas (≤5 series) | Área apilada si el total también importa | Líneas apiladas |
| Variación entre dos puntos (puente) | Cascada (waterfall) | Barras de diferencia | Dos tarjetas sueltas |
| Desviación (positivo/negativo) | Barras divergentes con color por signo | Columnas con línea en cero | Colores sin leyenda de signo |
| Distribución | Histograma (columnas por rangos) | Diagrama de caja (visual personalizado) | Mostrar solo el promedio |
| Relación entre dos medidas | Dispersión (burbuja si hay una 3ª medida) | Múltiplos pequeños | Doble eje para insinuar correlación |
| Geografía | Mapa coroplético para tasas o %; mapa de burbujas para volúmenes | Barras por región si son <10 o la ubicación no aporta | Mapa solo decorativo |
| Embudo o etapas | Embudo | Barras ordenadas por etapa | Pie |
| Explicar causas | Árbol de descomposición, influenciadores clave | Matriz con drill-down | Muchos gráficos sin jerarquía |
| Detalle para consultar | Tabla | Matriz | Gráfico con 100 etiquetas |

**B. Según la cantidad de datos**

- 1 número → tarjeta.
- 2–7 categorías → barras o columnas; se puede usar color por categoría.
- 8–15 categorías → barras horizontales ordenadas, un solo color + color de énfasis.
- Más de 15 → top N + "Otros", o tabla con búsqueda.
- Hasta 12 períodos → columnas o línea; más de 12 → línea; datos diarios de muchos meses → línea con promedio móvil.
- Máximo 4–5 series en un mismo gráfico; si son más, usa múltiplos pequeños (small multiples) o un segmentador.

**C. Gráfico, tabla o matriz**

- Usa **gráfico** cuando importa la forma: tendencia, diferencias, proporción.
- Usa **tabla** cuando importan los valores exactos, la audiencia necesita buscar o exportar, o hay muchas medidas por fila (lista de clientes, facturas, casos a atender).
- Usa **matriz** para cruces de dos dimensiones o jerarquías con subtotales (zona > vendedor por mes).
- Formato condicional: barras de datos para magnitud, íconos para estado vs meta, color de fondo (mapa de calor) para detectar patrones en matrices. Un solo tipo de formato por columna.

**Visuales propios de Power BI y cuándo usarlos**

- **KPI nativo**: valor, meta y tendencia en un solo visual; ideal para la página Resumen.
- **Árbol de descomposición**: explorar por qué varía una métrica bajando por varias dimensiones; mejor para analistas que como visual principal de gerencia.
- **Influenciadores clave**: qué factores empujan una métrica; necesita suficientes filas y conviene validar sus hallazgos.
- **Múltiplos pequeños**: el mismo gráfico repetido por categoría para comparar patrones.
- **Narrativa inteligente / Q&A**: útiles como apoyo, no como pieza central de la historia.
- **Visuales personalizados (AppSource)**: diagrama de caja, bullet chart, etc.; usar solo si están certificados y permitidos por la organización.

**Errores a evitar**

- 3D, varios medidores juntos, ejes dobles confusos, más de 7 colores.
- Eje Y de barras o columnas que no parte en cero.
- Ordenar categorías alfabéticamente cuando importa el valor.
- Leyendas lejanas: preferir etiquetas directas sobre la serie.
- Etiquetas de datos en todos los puntos: mostrar solo las relevantes (último valor, máximo, mínimo).

## Paso 6 — Especificación de construcción (solo tras aprobación)

Entrega, por página, una tabla: Visual | Tipo | Campos/ejes | Medida(s) | Filtros | Interacciones | Formato.
Incluye además:
- DAX de todas las medidas nuevas (incluidas las de títulos dinámicos).
- Tema JSON de Power BI con la paleta (fondo, texto, color de énfasis, grises, buen/malo).
- Páginas de tooltip y drill-through, marcadores (bookmarks) y botones de navegación si aplican.
- Si hay un MCP de modelado disponible, ofrece crear las medidas directamente en el modelo (pidiendo confirmación antes de modificarlo). Las páginas del reporte se arman a mano en Power BI Desktop siguiendo la especificación.

## Paso 7 — Checklist final

- [ ] Cada página responde una sola pregunta y su título dice la conclusión.
- [ ] La idea central se entiende en 5 segundos desde la página Resumen.
- [ ] Cada visual está justificado según la guía de selección.
- [ ] Todas las cifras tienen contexto (vs meta o vs período anterior).
- [ ] Formatos numéricos consistentes (miles, %, moneda).
- [ ] Colores con significado único; accesible sin depender solo del color.
- [ ] Segmentadores sincronizados entre páginas cuando corresponda.
- [ ] Texto alternativo en visuales clave y orden de tabulación lógico.
