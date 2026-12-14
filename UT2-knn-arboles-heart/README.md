# UT2 · kNN y árboles de decisión sobre datos cardíacos

Comparación de dos familias de algoritmos de aprendizaje supervisado sobre un problema
real de clasificación binaria: decidir si un paciente tiene o no una enfermedad cardíaca a
partir de once variables clínicas.

| | |
| :--- | :--- |
| **Problema** | Clasificación binaria (`HeartDisease`: 0 = sin enfermedad, 1 = con enfermedad) |
| **Datos** | 918 pacientes, 11 variables de entrada + 1 etiqueta |
| **Algoritmos** | kNN y árbol de decisión |
| **Partición** | 75 % entrenamiento (688) / 25 % prueba (230), estratificada |
| **Optimización** | Validación cruzada de 5 particiones sobre el conjunto de entrenamiento |

Cuaderno completo: [`saa02_knn_arboles_heart.ipynb`](saa02_knn_arboles_heart.ipynb) ·
[verlo renderizado](https://nbviewer.org/github/dicotomia/sistemas-de-aprendizaje-automatizado/blob/main/UT2-knn-arboles-heart/saa02_knn_arboles_heart.ipynb)

## Resultados

| Modelo | Configuración | Accuracy en prueba |
| :--- | :--- | ---: |
| kNN inicial | k=3, `uniform` | 86,96 % |
| **kNN optimizado** | **k=14, `distance`** | **88,70 %** |
| Árbol inicial | `gini`, `max_depth=4` | 80,00 % |
| Árbol optimizado | `entropy`, `max_depth=5` | 75,65 % |

Matrices de confusión del mejor modelo frente al árbol inicial:

![Matrices de confusión](docs/matrices_confusion_optimas.png)

## Lo que salió mal, y por qué

El árbol elegido por validación cruzada rinde **4,35 puntos menos** que la configuración
inicial. No es un error de código: es el resultado de seleccionar el máximo absoluto de una
estimación con dispersión alta.

- El máximo de la validación cruzada está en `entropy` con profundidad 5 (0,8315), pero su
  desviación típica entre particiones es de ±0,0309, la más alta de su entorno.
- La profundidad 3 queda en 0,8300 con ±0,0214: una diferencia de 0,0015, muy inferior a la
  variación que produce cambiar de partición.
- Un criterio más conservador —quedarse con la configuración más simple entre las que están
  a menos de una desviación típica del máximo— habría elegido profundidad 3.

Con 688 registros de entrenamiento, la validación cruzada da una estimación, no la verdad.
La conclusión documentada en el cuaderno es que el criterio de selección debe incluir la
estabilidad y no solo la media.

![Optimización del árbol](docs/optimizacion_arbol.png)

El kNN, en cambio, sí mejoró con la optimización (+1,74 puntos) y sobre todo redujo los
falsos negativos de 14 a 9, que en un problema clínico es la cifra que importa: son los
enfermos que el modelo deja pasar como sanos.

![Optimización de kNN](docs/optimizacion_knn.png)

## Preproceso

- Comprobación de integridad: 918 registros, sin nulos ni duplicados.
- Tratamiento de valores imposibles: 172 ceros en `Cholesterol` (18,73 %) y uno en
  `RestingBP` imputados con la mediana; 13 valores negativos de `Oldpeak` recortados a 0.
- Codificación de variables de texto con one-hot encoding (`drop_first=True`).
- Selección de variables por correlación: se descartan las dos categorías de `RestingECG`
  (|r| ≤ 0,103), quedando 13 variables de entrada.

![Mapa de calor](docs/mapa_calor_correlaciones.png)

## Detalles que se cuidaron

- El escalado se ajusta **solo** con el entrenamiento y se aplica al test con `transform`.
- En la validación cruzada el escalado va dentro de un `Pipeline`, para que se reajuste en
  cada partición y no haya fuga de datos.
- La partición usa `stratify` para conservar la proporción de clases.
- Toda cifra citada en las conclusiones se puede localizar en una salida del cuaderno.

## Ejecutar

```bash
pip install -r ../requirements.txt
jupyter notebook saa02_knn_arboles_heart.ipynb
```

En Google Colab funciona sin cambios: la celda de carga busca primero `/content/heart.csv`.

## Siguientes pasos

- Ajustar el umbral de decisión con `predict_proba` para priorizar la sensibilidad.
- Entrenar con `class_weight='balanced'`.
- Comparar con `RandomForest`, misma familia que el árbol pero con menor varianza.
