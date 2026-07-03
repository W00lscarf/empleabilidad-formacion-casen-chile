# Empleabilidad e Ingresos por Área de Formación en Chile 🇨🇱

> *¿Qué áreas de formación tienen mejor empleabilidad e ingresos en Chile — y cómo cambió eso entre 2017 y 2024?*

Este proyecto responde una pregunta que **ningún dataset del INE o SIMEL puede contestar**: ni la Encuesta Suplementaria de Ingresos (ESI) ni los 204 datasets del catálogo SIMEL tienen una variable de área de formación o carrera — solo nivel educativo. La única fuente pública chilena que la incluye es la **Encuesta CASEN** (Ministerio de Desarrollo Social).

Es el proyecto complementario a [`competitividad-laboral-ocupaciones-chile`](https://github.com/W00lscarf/competitividad-laboral-ocupaciones-chile): ese analiza ocupación y sector con series mensuales de hasta 13 años; este agrega la dimensión de **formación**, con tres fotos (2017, 2022, 2024) en su lugar.

---

## El desafío de datos — y una corrección propia

En **2017**, CASEN preguntaba la carrera estudiada en texto libre y el Ministerio la codificaba en 11 áreas estandarizadas (equivalentes a la clasificación internacional ISCED-F, variable `e7_cod_area`). En una primera versión de este proyecto, buscamos la continuación de esa variable en 2022/2024, no la encontramos, y asumimos que el Ministerio había dejado de codificar el área — construyendo un **clasificador de texto libre** (diccionario de 45.276 pares texto→área de 2017 + palabras clave de alta pureza) para reconstruirla, con 86.6%/88.5% de cobertura.

Esa conclusión era **incorrecta**: el Ministerio nunca dejó de codificar el área. Desde 2022 la variable simplemente se renombró a `cinef13_area`/`cinef13_subarea` (por la revisión CINE-F 2013 de la clasificación internacional), con las mismas categorías y otra numeración. El notebook 02 arma la tabla de equivalencia entre ambos esquemas y reconstruye el panel con **dato oficial en el 99.5%-99.7% de los casos** (antes: 86.6%-88.5% vía clasificador). Como ejercicio de validación retrospectiva, el mismo notebook compara la predicción del clasificador de texto contra el dato oficial ahora conocido: acertaba ~94% de las veces cuando lograba clasificar — preciso, pero no tan preciso como sugería la autoconsistencia circular (99.4%) del desarrollo original.

Todos los notebooks (03-07) se reejecutaron con el panel corregido. Las conclusiones cualitativas se mantienen; algunos números específicos cambiaron levemente al incorporar los casos que el clasificador dejaba fuera.

---

## Estructura del proyecto

```
empleabilidad-formacion-casen-chile/
├── notebooks/
│   ├── 01_exploracion_bases.ipynb          ← qué años/variables hay disponibles y por qué
│   ├── 02_clasificador_areas_estudio.ipynb ← armonización oficial e7_cod_area↔cinef13_area + validación retrospectiva del clasificador
│   ├── 03_empleabilidad_por_area.ipynb     ← tasa de empleabilidad por área, 2017-2024
│   ├── 04_ingresos_por_area.ipynb          ← ingreso relativo por área + mapa final
│   ├── 05_subareas_detalle.ipynb           ← mismo dato oficial a nivel de 26 subáreas, con umbral mínimo de muestra
│   ├── 06_clusters_subareas.ipynb          ← K-means: ¿qué subáreas comparten perfil de empleabilidad/ingreso?
│   └── 07_tendencia_temporal.ipynb         ← trayectoria completa 2017-2022-2024, no solo el cambio neto
├── data/            ← datasets derivados (se regeneran ejecutando los notebooks)
└── outputs/
    └── figures/     ← gráficos exportados en PNG
```

---

## Fuente de datos

| Año | ¿Área de formación? | Uso en este proyecto |
|---|---|---|
| 2015 | No existe la variable | No se usa |
| 2017 | Codificada oficialmente (`e7_cod_area`/`e7_subarea`) | **Sí — dato oficial (94.1% de quienes declaran carrera)** |
| 2020 (pandemia) | Sin verificar (archivo con problema de encoding) | No se usa |
| 2022 | Codificada oficialmente (`cinef13_area`/`cinef13_subarea`) | **Sí — dato oficial (99.5%)** |
| 2024 | Codificada oficialmente (`cinef13_area`/`cinef13_subarea`) | **Sí — dato oficial (99.7%)** |

**Nota de reproducibilidad:** las bases CASEN en formato Stata (hasta 1.6 GB por año) no se versionan en este repositorio. Se descargan gratis, sin registro, desde el [Observatorio Social](https://observatorio.ministeriodesarrollosocial.gob.cl/encuesta-casen) del Ministerio de Desarrollo Social, y se colocan en una carpeta `CASEN/` al mismo nivel que este repositorio.

---

## Principales hallazgos

**A nivel de área amplia (11 categorías, notebooks 03-04):**
- **Ciencias Naturales/Matemáticas** sigue siendo el área con mayor mejora en ingreso relativo (+24 puntos sobre el promedio nacional, de 111 a 135), aunque en empleabilidad su avance es más modesto (+0.8pp) que un pico intermedio en 2022 (94.6%)
- **Tecnología (TIC)** pierde empleabilidad (-2.7pp, la mayor caída) pero es la que **más gana en ingreso relativo** (+12.2 puntos, de 94 a 106) — matiza la narrativa de que "la tecnología es apuesta segura": emplea relativamente a menos personas, pero paga cada vez mejor a quienes emplea
- **Salud y Bienestar** retrocede en ingreso relativo (-7.7 puntos), aunque mantiene alta empleabilidad
- **Servicios** muestra una sorpresa con el dato corregido: su ingreso relativo sube +13.1 puntos (de 62 a 75) — antes parecía prácticamente estancado
- **Educación** sigue siendo la de menor ingreso relativo, estable en torno a 72-73 en los tres años

**A nivel de subárea (26 categorías armonizadas, notebook 05) — lo que el promedio del área amplia escondía:**
- La caída de "Salud y Bienestar" es **casi enteramente Salud**; Bienestar se mantiene con una trayectoria distinta
- **Industria y Producción** es la subárea con mayor salto de ingreso relativo (+57 puntos) una vez que su muestra crece lo suficiente para ser confiable (de 224 a 990 casos entre 2017 y 2024) — invisible dentro de "Ingeniería/Industria/Construcción" en el nivel amplio
- De 26 subáreas oficiales armonizadas, **21 tienen muestra suficiente** (≥100 casos en los tres años) para reportar con confianza — las demás (Matemáticas y Estadísticas, Medio Ambiente, Pesca, Servicios de Transportes, Silvicultura) quedan explícitamente excluidas

**Clustering de perfiles (notebook 06):**
- El K óptimo por silhouette score aísla a las subáreas en caída más fuerte del resto, que es internamente bastante homogéneo
- Una vista exploratoria con más clusters revela un grupo de **ingreso relativo bajo** que junta subáreas de disciplinas sin relación temática (ej. Artes, Bienestar, Educación, distintos Servicios) — el perfil de mercado laboral no respeta las fronteras de "área de conocimiento"

**Trayectoria temporal, no solo cambio neto (notebook 07):**
- El cambio 2017→2024 esconde reversiones: casi todas las áreas tuvieron una trayectoria en forma de "subió y cayó" o "cayó y se recuperó", no una línea recta
- **Ciencias Naturales/Matemáticas**, presentada arriba como una de las que más mejora, en realidad tuvo su **pico de empleabilidad en 2022 y viene cayendo desde entonces** en el período post-pandemia — el ingreso relativo sí sigue subiendo de forma sostenida en ambos períodos
- **Tecnología (TIC)** muestra empleabilidad en **declive sostenido** en ambos períodos, mientras su ingreso relativo subió fuerte hasta 2022 y se moderó después — sigue por sobre su nivel de 2017
- Separar el período 2017-2022 (5 años, incluye pandemia) del período 2022-2024 (2 años, post-pandemia) es clave: varias áreas que caían durante la pandemia se recuperaron después (ej. Educación, Servicios), y otras que mejoraban durante la pandemia se han desacelerado después

---

## Cómo reproducir

```bash
git clone https://github.com/W00lscarf/empleabilidad-formacion-casen-chile
cd empleabilidad-formacion-casen-chile
pip install -r requirements.txt
# Descargar bases CASEN 2017, 2022 y 2024 (formato Stata) desde
# observatorio.ministeriodesarrollosocial.gob.cl y colocarlas en ../CASEN/
jupyter lab
# Ejecutar en orden: 01 → 07
```

---

## Stack técnico

**Python 3.11** · pandas · numpy · matplotlib · seaborn · scikit-learn

---

## Licencia

MIT — libre uso con atribución.
