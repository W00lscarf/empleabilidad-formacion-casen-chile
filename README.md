# Empleabilidad e Ingresos por Área de Formación en Chile 🇨🇱

> *¿Qué áreas de formación tienen mejor empleabilidad e ingresos en Chile — y cómo cambió eso entre 2017 y 2024?*

Este proyecto responde una pregunta que **ningún dataset del INE o SIMEL puede contestar**: ni la Encuesta Suplementaria de Ingresos (ESI) ni los 204 datasets del catálogo SIMEL tienen una variable de área de formación o carrera — solo nivel educativo. La única fuente pública chilena que la incluye es la **Encuesta CASEN** (Ministerio de Desarrollo Social).

Es el proyecto complementario a [`competitividad-laboral-ocupaciones-chile`](https://github.com/W00lscarf/competitividad-laboral-ocupaciones-chile): ese analiza ocupación y sector con series mensuales de hasta 13 años; este agrega la dimensión de **formación**, con tres fotos (2017, 2022, 2024) en su lugar.

---

## El desafío de datos: la variable desapareció

En **2017**, CASEN preguntaba la carrera estudiada en texto libre y el Ministerio la codificaba en 11 áreas estandarizadas (equivalentes a la clasificación internacional ISCED-F). **Desde 2022, esa codificación dejó de publicarse** — solo queda el texto libre de lo que la persona escribió (ej. *"técnico en enfermería"*, *"ingeniería en minas"*).

Este proyecto construye un **clasificador de texto** usando los 45.276 pares (texto → área) de 2017 como diccionario de referencia, y lo aplica a 2022 y 2024 en dos niveles: coincidencia exacta de texto normalizado, y palabras clave de alta pureza (≥90%) derivadas empíricamente de los mismos datos de 2017 — sin inventar reglas. Cobertura resultante: 86.6% (2022) y 88.5% (2024). El método completo y su validación (99.4% de autoconsistencia sobre 2017) están en el notebook 02.

---

## Estructura del proyecto

```
empleabilidad-formacion-casen-chile/
├── notebooks/
│   ├── 01_exploracion_bases.ipynb          ← qué años/variables hay disponibles y por qué
│   ├── 02_clasificador_areas_estudio.ipynb ← construcción y validación del clasificador de texto
│   ├── 03_empleabilidad_por_area.ipynb     ← tasa de empleabilidad por área, 2017-2024
│   ├── 04_ingresos_por_area.ipynb          ← ingreso relativo por área + mapa final
│   ├── 05_subareas_detalle.ipynb           ← mismo clasificador a nivel de 33 subáreas, con umbral mínimo de muestra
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
| 2017 | Codificada oficialmente | Base de referencia del clasificador |
| 2020 (pandemia) | Sin verificar (archivo con problema de encoding) | No se usa |
| 2022 | Solo texto libre | Reclasificado (86.6% de cobertura) |
| 2024 | Solo texto libre | Reclasificado (88.5% de cobertura) |

**Nota de reproducibilidad:** las bases CASEN en formato Stata (hasta 1.6 GB por año) no se versionan en este repositorio. Se descargan gratis, sin registro, desde el [Observatorio Social](https://observatorio.ministeriodesarrollosocial.gob.cl/encuesta-casen) del Ministerio de Desarrollo Social, y se colocan en una carpeta `CASEN/` al mismo nivel que este repositorio.

---

## Principales hallazgos

**A nivel de área amplia (11 categorías, notebooks 03-04):**
- **Ciencias Naturales/Matemáticas** es el área que más mejora en ambas dimensiones: empleabilidad (+1.8pp) e ingreso relativo (+25 puntos sobre el promedio nacional, de 111 a 136)
- **Tecnología (TIC)** pierde empleabilidad (-2.8pp, la mayor caída) pese a ganar algo de ingreso relativo — matiza la narrativa de que "la tecnología es apuesta segura"
- **Salud y Bienestar** retrocede en ingreso relativo (-9 puntos), aunque mantiene alta empleabilidad
- **Educación** y **Servicios** son las áreas con menor ingreso relativo de forma consistente en los tres años (72-75 y 60-65 respectivamente, versus 100 = promedio nacional)

**A nivel de subárea (33 categorías, notebook 05) — lo que el promedio del área amplia escondía:**
- La caída de "Salud y Bienestar" es **casi enteramente Salud** (-9.4 puntos); Bienestar está prácticamente plano (-0.3)
- **Derecho** colapsa -32 puntos de ingreso relativo (de 161 a 129) — invisible en "Administración y Derecho" porque Administración compensaba la caída en el promedio
- **Veterinaria** también colapsa -32 puntos, oculto dentro de "Agricultura/Veterinaria" porque Agricultura mejoraba y tapaba la caída
- De 33 subáreas oficiales, solo **20 tienen muestra suficiente** (≥100 casos en los tres años) para reportar con confianza — las demás quedan explícitamente excluidas en vez de mostrar porcentajes poco confiables

**Clustering de perfiles (notebook 06):**
- El K óptimo por silhouette score (K=2) separa **Lenguajes y Veterinaria** —las dos subáreas en caída más fuerte— del resto, que es internamente bastante homogéneo
- Una vista exploratoria con K=4 revela un cluster de **ingreso relativo bajo (índice ~73)** que junta subáreas de disciplinas sin relación temática: Artes, Bienestar, Educación, Servicios de Higiene y Salud Ocupacional, Servicios de Seguridad y Servicios personales — el perfil de mercado laboral no respeta las fronteras de "área de conocimiento"

**Trayectoria temporal, no solo cambio neto (notebook 07):**
- El cambio 2017→2024 esconde reversiones: casi todas las áreas tuvieron una trayectoria en forma de "subió y cayó" o "cayó y se recuperó", no una línea recta
- **Matiz importante:** "Ciencias Naturales/Matemáticas", presentada en los notebooks 03-04 como el área que más mejora, en realidad tuvo su **pico de empleabilidad en 2022 y viene cayendo desde entonces** (-1.18 pp/año en el período post-pandemia) — el ingreso relativo sí sigue subiendo de forma sostenida en ambos períodos
- **Tecnología (TIC)** muestra una divergencia clara: empleabilidad en **declive sostenido** en ambos períodos, pero ingreso relativo en **mejora sostenida** — cada vez emplea a menos personas relativamente, pero paga cada vez mejor a quienes emplea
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
