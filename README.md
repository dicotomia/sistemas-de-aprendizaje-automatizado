# Sistemas de Aprendizaje Automático

Cuadernos del módulo **Sistemas de Aprendizaje Automático** del Máster en Inteligencia
Artificial y Big Data. Cada carpeta es un ejercicio cerrado, con el cuaderno ya ejecutado,
sus resultados y sus conclusiones escritas.

La idea del repositorio es sencilla: que cada estudio se pueda leer sin abrir un entorno
de ejecución, y que las cifras que aparecen en los textos sean las mismas que aparecen en
las salidas del código.

## Contenido

| Unidad | Tema | Algoritmos | Resultado |
| :--- | :--- | :--- | :--- |
| [UT1](UT1-introduccion-python-spam/) | Clasificador de SPAM con datos ficticios | Naive Bayes, Python | Probabilidades condicionadas |
| [UT2](UT2-knn-arboles-heart/) | Enfermedad cardíaca (918 pacientes) | kNN, árboles de decisión | 88,70 % de acierto (kNN optimizado) |

## UT2 en una línea

918 pacientes, 13 variables clínicas, dos familias de algoritmos y validación cruzada de
5 particiones. El kNN optimizado acierta el **88,70 %** y baja los falsos negativos de 14 a 9.
El árbol optimizado, en cambio, rinde **4,35 puntos peor** que su configuración inicial: el
cuaderno documenta la causa y qué criterio de selección habría que haber usado en su lugar.

## Estructura

```
.
├── UT1-introduccion-python-spam/
│   ├── README.md
│   └── tarea1_introduccion_python_spam.ipynb
└── UT2-knn-arboles-heart/
    ├── README.md
    ├── saa02_knn_arboles_heart.ipynb
    ├── heart.csv
    └── docs/
        ├── mapa_calor_correlaciones.png
        ├── matrices_confusion_iniciales.png
        ├── matrices_confusion_optimas.png
        ├── optimizacion_arbol.png
        └── optimizacion_knn.png
```

## Ejecutar

```bash
pip install -r requirements.txt
jupyter notebook
```

Los cuadernos también funcionan en Google Colab: abriendo el `.ipynb` desde el
repositorio, la celda de carga busca el CSV en `/content/` y, si no lo encuentra, en la
carpeta del propio cuaderno.

## Datos

`UT2-knn-arboles-heart/heart.csv` procede del conjunto
[*Heart Failure Prediction*](https://www.kaggle.com/datasets/fedesoriano/heart-failure-prediction)
de Kaggle, publicado en dominio público (CC0).

## Licencia

Código y textos bajo licencia MIT. Ver [LICENSE](LICENSE).
