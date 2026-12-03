# Análisis de resultados Saber 11

Proyecto académico de análisis de datos y modelado sobre los resultados de la prueba Saber 11 en Colombia. El trabajo sigue las fases de CRISP-DM desarrolladas en el curso y se enfoca aquí en el análisis exploratorio, la preparación de datos y un prototipo de clasificación de riesgo académico.

## Objetivo del proyecto

El Taller 1 plantea identificar brechas y factores multidimensionales asociados con los puntajes Saber 11, para orientar apoyos pedagógicos e infraestructura. También propone generar alertas tempranas para instituciones educativas y municipios.

El modelo construido en esta etapa clasifica **estudiantes** según su puntaje global. Es un prototipo predictivo para orientar análisis y posibles apoyos. No identifica causas, no demuestra qué intervención mejoraría los puntajes y todavía no implementa ni valida un sistema de alertas institucional o municipal.

## Contenido

| Archivo | Descripción |
|---|---|
| `analisis_de_datos_icfes.ipynb` | Análisis exploratorio, limpieza documentada y flujo de modelado. La sección de modelado comienza en `FASE 4: MODELADO`. |
| `resultados_saber_11_limpio.parquet` | Base limpia usada por la sección de modelado. Cada integrante debe disponer de una copia local en la raíz del proyecto. |
| `resultados_saber_11.parquet` | Parquet previo a la preparación final, conservado como fuente anterior. No es la fuente recomendada para ejecutar directamente el modelado. |
| `resultados_saber_11_limpio.csv` | Exportación incompleta. **No usar como fuente del análisis**: el conteo comprobado fue de 1.617.210 filas, no las 5.720.733 esperadas. |

Los archivos de datos son grandes y están excluidos de Git. El repositorio incluye el código y el notebook, pero cada integrante debe obtener la base limpia por el canal acordado por el equipo y ubicarla en la raíz del proyecto con el nombre `resultados_saber_11_limpio.parquet`.

## Datos y población analizada

La fase de preparación parte de 7.109.704 registros. Después de deduplicar por `estu_consecutivo` e incorporar variables derivadas, el DataFrame limpio reportado tiene **5.720.733 filas y 56 columnas**. La validación posterior encontró cero identificadores nulos o repetidos.

`punt_global` está disponible para **3.395.834 registros (59,36 %)**. Los **2.324.899 registros sin puntaje global** corresponden a periodos anteriores a 2014-2, cuyos puntajes no son comparables con la escala posterior usada en el modelo; se excluyeron del aprendizaje supervisado.

El modelado utiliza 20 predictores de edad y género del estudiante, contexto del colegio y condiciones familiares. Se excluyeron los puntajes por asignatura, los resultados de desempeño y los identificadores como predictores para reducir fuga de información y dependencia de IDs.

## Preparación y definición del objetivo

La variable objetivo se define como:

- `riesgo = 1` si `punt_global <= 210`.
- `riesgo = 0` si `punt_global > 210`.

El umbral de 210 corresponde al percentil 20 del conjunto de ajuste y se mantiene fijo para validación y prueba. Es una definición operativa de este proyecto, no una categoría oficial del ICFES.

La partición temporal utilizada fue:

| Conjunto | Periodos | Filas | Propósito |
|---|---|---:|---|
| Ajuste | Periodos con puntaje excepto 20211, 20221 y 20224 | 2.827.465 | Ajustar modelo y preprocesamiento |
| Validación | 20211 y 20221 | 35.577 | Comparar configuraciones y escoger umbral |
| Prueba final | 20224 | 532.792 | Evaluación final del modelo |
| Entrenamiento final | Ajuste + validación | 2.863.042 | Reentrenamiento antes de la prueba final |

El preprocesamiento está dentro de un pipeline: la edad se imputa y escala usando estadísticas aprendidas con los datos de entrenamiento; las variables categóricas se armonizan, sus faltantes se representan como “No informado” y se codifican con One-Hot Encoding. La salida categórica es dispersa para controlar memoria.

## Modelo y resultados

Se utilizó un `SGDClassifier` con pérdida logística, ponderación balanceada y `alpha=0.0001`. La búsqueda temporal de `alpha` se hizo sobre una muestra de 300.000 filas de ajuste. La media de PR-AUC en CV fue 0,4930 para `alpha=0.0001` y 0,4935 para `alpha=0.001`; la diferencia fue pequeña, y la validación temporal favoreció ligeramente `alpha=0.0001`. El valor `alpha=0.00001` produjo advertencias de no convergencia.

El umbral de decisión seleccionado fue **0,5**, porque obtuvo el F1 más alto entre los umbrales probados en validación. Los resultados del conjunto de prueba final 20224 fueron:

| Métrica | Resultado |
|---|---:|
| Accuracy | 0,7035 |
| Balanced accuracy | 0,6943 |
| Precisión de riesgo | 0,4490 |
| Recall de riesgo | 0,6753 |
| F1 de riesgo | 0,5394 |
| PR-AUC | 0,5341 |
| ROC-AUC | 0,7644 |

Matriz de confusión, filas reales y columnas predichas, en orden de clases 0 y 1:

| | Predicción normal | Predicción riesgo |
|---|---:|---:|
| Real normal | 282.315 | 113.509 |
| Real riesgo | 44.467 | 92.501 |

El modelo identificó 92.501 de los 136.968 casos de riesgo del periodo, dejó 44.467 sin detectar y produjo 113.509 falsas alertas. En validación, el `DummyClassifier` obtuvo 88,07 % de accuracy, pero no detectó ningún caso de riesgo. Por eso la accuracy no debe usarse sola para valorar este problema.

## Hallazgos e interpretación

En el conjunto de entrenamiento, tras armonizar `BOGOTA` y `BOGOTÁ`, la tasa descriptiva de riesgo en Bogotá fue 9,45 % sobre 473.948 registros. Algunas tasas observadas fueron altas en Chocó (52,41 %, 21.340 registros), Magdalena (38,14 %, 78.687) y La Guajira (38,79 %, 38.614). Vaupés tuvo 47,51 % sobre 1.808 registros y Amazonas 43,77 % sobre 4.060, cifras que requieren cautela por su menor tamaño muestral.

Las jornadas nocturna y sabatina tuvieron tasas descriptivas cercanas al 48,5 %. “Sin Estrato” registró 54,53 %; las categorías de educación de padre o madre “Postgrado” tuvieron tasas cercanas al 2 %. Estos son patrones observados, no efectos causales. Los coeficientes del modelo describen asociaciones condicionadas por las demás variables; no deben interpretarse como evidencia de que una categoría cause el resultado.

## Limitaciones y mejoras

- La etiqueta es individual y se basa en un corte de puntaje. No es todavía una clasificación de instituciones ni municipios.
- La proporción de riesgo cambió de 20,38 % en ajuste a 11,93 % en validación y 25,71 % en prueba. El ROC-AUC bajó de 0,8756 en validación a 0,7644 en prueba, señal de variación temporal que debe estudiarse con más cohortes.
- Con umbral 0,5, más de la mitad de las alertas del conjunto de prueba fueron falsas alertas. El umbral debe depender del costo de no detectar casos y de la capacidad real de atender alertas.
- La CV usó una muestra y tuvo folds desiguales (59.102, 3.449 y 59.483 filas); conviene rediseñar ventanas temporales más equilibradas.
- Se comparó el SGD con una referencia Dummy y se probaron valores de `alpha`, pero no se entrenó una segunda familia de modelos como árboles o boosting. El PDF recomienda comparar varios algoritmos.
- El conjunto no contiene todas las variables del objetivo, como mediciones directas de infraestructura, recursos pedagógicos, docentes y trayectoria académica previa.
- Las diferencias territoriales pueden reflejar composición socioeconómica, acceso y otras variables omitidas. Antes de usar alertas se deben evaluar errores y calibración por departamento, zona rural/urbana, género y condiciones socioeconómicas.
- Para cumplir el objetivo institucional se requiere definir una etiqueta por colegio o municipio, establecer un mínimo de estudiantes por institución, agregar predicciones con incertidumbre y validar en instituciones no vistas. Para afirmar qué intervención mejora el puntaje se necesitan evaluaciones causales o de intervención, no solo predicción.
- La prueba 20224 ya fue consultada. No debe usarse para seguir escogiendo parámetros; una evaluación independiente posterior necesita una cohorte futura no utilizada.

## Ejecución y colaboración

1. Instalar Python y las dependencias necesarias: `pandas`, `numpy`, `pyarrow`, `scikit-learn` y `scipy`.
2. Colocar una copia de `resultados_saber_11_limpio.parquet` en la raíz del proyecto.
3. Abrir `analisis_de_datos_icfes.ipynb` y ejecutar la sección de modelado desde la celda de carga de la Fase 4. Para modelar, no es necesario volver a ejecutar la descarga o limpieza original.
4. El cargador busca la raíz del proyecto usando el nombre del notebook, por lo que no depende de una ruta personal como `C:\Users\...`.

El Parquet no se distribuye con Git por su tamaño. Cada integrante debe recibirlo por el medio acordado y conservar el mismo nombre y ubicación relativa.

## Conclusión

El trabajo produjo una prueba de concepto temporal de clasificación de riesgo, entrenada con 2,86 millones de registros y evaluada con 532.792 observaciones de 20224. El modelo detecta aproximadamente dos de cada tres casos bajo el umbral de 210, pero mantiene un volumen alto de falsas alertas y muestra diferencias de rendimiento entre periodos. Sirve para orientar análisis y posibles apoyos, no para asignar recursos automáticamente ni explicar causalmente las brechas. El siguiente paso responsable es mejorar la validación temporal, comparar otras familias de modelos, auditar equidad y construir una versión institucional o municipal con datos y criterios definidos junto con secretarías y directivos. Las alertas deberían apoyar decisiones humanas y dirigir recursos de manera equitativa, no reemplazar el juicio pedagógico ni convertirse en una medida punitiva.
