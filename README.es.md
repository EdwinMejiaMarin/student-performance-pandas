# Rendimiento Estudiantil: Análisis Exploratorio con pandas

**Español** | [English](README.md)

![Promedio de notas según curso de preparación](images/03_curso_preparacion.png)

Análisis exploratorio de las notas de **matemáticas, lectura y escritura de 1,000 estudiantes** y los factores asociados: curso de preparación, tipo de almuerzo, educación de los padres, género y grupo. El objetivo es mostrar un flujo de trabajo claro y reproducible con pandas — validación de calidad de datos, creación de variables, comparación de grupos con tamaños de efecto y pruebas estadísticas, y conclusiones prudentes y accionables.

---

## Pregunta de negocio y KPIs

**Pregunta:** ¿qué factores del estudiante y del programa están asociados con un menor rendimiento en los exámenes y dónde debería enfocarse el apoyo?

| KPI | Por qué importa |
|---|---|
| Nota promedio por materia | Nivel general de rendimiento |
| % de estudiantes por debajo de 60 | Tasa de alerta temprana / nivelación |
| Brecha entre grupos | Tamaño y relevancia práctica de las diferencias |
| Prueba t de Welch + d de Cohen | Significancia estadística y magnitud de las brechas |

Los datos son **observacionales**: los hallazgos describen asociaciones, no el efecto causal de ningún programa.

---

## Resultados principales

| Factor | Hallazgo |
|---|---|
| **Curso de preparación** | Con curso **72.7** vs sin curso **65.0** (+7.6 puntos, efecto moderado). Mayor ganancia en escritura (+9.9), menor en matemáticas (+5.6). |
| **Tipo de almuerzo** | Estándar **70.8** vs gratuito/reducido **62.2** (+8.6 puntos, mayor brecha, d = 0.63), concentrada en **matemáticas (+11.1)**. |
| **Educación de los padres** | Los promedios suben de **63.1** (secundaria) a **73.6** (maestría), pero no de forma estrictamente monótona: “some high school” (65.1) está por encima de “high school” (63.1). |
| **Género** | Las mujeres obtienen más en lectura (+7.1) y escritura (+9.2); los hombres más en matemáticas (+5.1). Promedio general: mujeres +3.7 (efecto pequeño, d = 0.26). |
| **Grupo** | Los promedios van de **63.0** (grupo A) a **72.8** (grupo E); tamaños de 89 a 319 estudiantes. |
| **Riesgo combinado** | Almuerzo gratuito/reducido + sin curso = promedio **58.9**; almuerzo estándar + curso completado = **75.5**. Almuerzo gratuito + curso (67.8) casi iguala a almuerzo estándar + sin curso (68.3). |
| **Por debajo de 60** | **35.0%** sin curso vs **16.8%** con curso; **43.7%** almuerzo gratuito/reducido vs **20.2%** estándar; **33.4%** hombres vs **23.9%** mujeres. |
| **Top vs bottom 10%** | Decil superior: 56.9% tomó el curso, 87.3% almuerzo estándar, 34.3% padres con título universitario o más. Decil inferior: 18.0%, 40.0%, 9.0%. |
| **Correlaciones** | Lectura–escritura **0.95**; matemáticas correlaciona 0.80–0.82 con ambas. |
| **Outliers** | 5–8 valores bajos atípicos por materia, incluyendo un 0 en matemáticas; se mantuvieron porque no se pudo confirmar que fueran errores. |

Todas las diferencias por curso, almuerzo y género tienen **p < 0.001** (prueba t de Welch) con **d de Cohen entre 0.26 (género) y 0.63 (almuerzo)**. Calidad de datos: 1,000 filas × 8 columnas, **sin valores nulos ni filas duplicadas**.

---

## Recomendaciones

1. **Ampliar el acceso a la preparación de exámenes**, priorizando a estudiantes con almuerzo gratuito/reducido — tienen el promedio más bajo y el mayor potencial de mejora. Un piloto con inscripción aleatoria confirmaría el efecto causal.
2. **Enfocar el apoyo en matemáticas** para estudiantes con almuerzo gratuito/reducido (mayor brecha por materia, +11.1 puntos) y monitorear lectura/escritura en estudiantes con menor acceso a preparación.
3. **Usar brechas por materia, no etiquetas:** en promedio las mujeres rinden más en lectura/escritura y los hombres en matemáticas, con diferencias pequeñas a moderadas; ofrecer apoyo específico por materia sin bajar expectativas de ningún grupo.
4. **Monitorear “% por debajo de 60” como KPI de alerta temprana** y combinar tipo de almuerzo + participación en el curso para identificar a los estudiantes de mayor riesgo (promedio 58.9 cuando están presentes ambos factores).
5. **Involucrar a padres/familias** donde la educación parental es menor, recordando que “some high school” superó a “high school” — la relación no es determinista.

---

## Limitaciones y siguientes pasos

- **Observacional, una sola foto:** 1,000 estudiantes, sin datos de asistencia, profesor, escuela ni ingresos familiares; la participación en el curso puede ser autoseleccionada, así que las asociaciones no son efectos causales.
- **Dataset público de Kaggle** (“Student Performance in Exams”); los resultados pueden no generalizarse a otras escuelas o países.
- **Outliers mantenidos** y sin ajuste por comparaciones múltiples; los p-valores son pequeños en parte por el tamaño de muestra, así que los tamaños de efecto importan más.
- **Siguientes pasos:** regresión múltiple / ANOVA controlando factores simultáneamente, intervalos de confianza, un piloto aleatorizado del curso de preparación y seguimiento longitudinal de los mismos estudiantes.

---

## Estructura del repositorio

```text
student-performance-pandas/
├── analisis_rendimiento_estudiantil.ipynb
├── StudentsPerformance.csv
├── requirements.txt
├── images/
│   ├── 01_distribucion_notas.png
│   ├── 02_categorias.png
│   ├── 03_curso_preparacion.png
│   ├── 04_almuerzo.png
│   ├── 05_educacion_padres.png
│   ├── 06_genero.png
│   ├── 07_grupos.png
│   ├── 08_almuerzo_y_curso.png
│   ├── 09_reprobacion.png
│   └── 10_correlacion.png
└── README.md
```

## Cómo ejecutar

```bash
pip install -r requirements.txt
jupyter notebook analisis_rendimiento_estudiantil.ipynb
```

Ejecutar el notebook desde la raíz del repositorio. Lee `StudentsPerformance.csv` desde la raíz y guarda los gráficos en `images/`. El contenido del notebook está en español; este README resume los hallazgos en español e inglés.

| | |
|---|---|
| ![Almuerzo](images/04_almuerzo.png) | ![Por debajo de 60](images/09_reprobacion.png) |
| ![Almuerzo y curso](images/08_almuerzo_y_curso.png) | ![Correlación](images/10_correlacion.png) |

## Stack

Python 3 · pandas · NumPy · matplotlib · seaborn · SciPy (prueba t de Welch, d de Cohen) · Jupyter Notebook / VS Code

## Autor

**Edwin Mejía** — [@EdwinMejiaMarin](https://github.com/EdwinMejiaMarin) · [LinkedIn](https://www.linkedin.com/in/edwin-andres-mejia-marin-6a3646368/) · edwinandresmejiamarin@gmail.com
