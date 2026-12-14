# UT1 · Introducción a Python con un clasificador de SPAM

Primer ejercicio del módulo: aprender lo básico de Python usando como hilo conductor un
clasificador de correo SPAM/HAM construido desde cero, sin librerías de aprendizaje
automático.

Cuaderno completo: [`tarea1_introduccion_python_spam.ipynb`](tarea1_introduccion_python_spam.ipynb) ·
[verlo renderizado](https://nbviewer.org/github/dicotomia/sistemas-de-aprendizaje-automatizado/blob/main/UT1-introduccion-python-spam/tarea1_introduccion_python_spam.ipynb)

## Qué se trabaja

| Bloque | Contenido |
| :--- | :--- |
| Python básico | Variables, operaciones, cadenas, f-strings, diccionarios, listas, bucles, funciones y condicionales |
| Probabilidad | Probabilidad a priori de cada clase y probabilidad condicionada de una palabra |
| Clasificador | Regla de decisión tipo Naive Bayes: comparar el valor de una palabra en SPAM y en HAM |
| Reflexión | Diferencia entre este clasificador y lo que se considera inteligencia artificial fuerte |

## Datos

Conjunto ficticio de 100 mensajes (40 SPAM y 60 HAM) con las frecuencias de seis palabras
por clase. No hay ficheros externos: los datos están definidos dentro del propio cuaderno,
de modo que se puede ejecutar de principio a fin sin dependencias.

## Contexto

El interés del ejercicio no está en el resultado —los datos son inventados y el clasificador
es deliberadamente simple— sino en mostrar el mecanismo: de dónde sale una probabilidad
condicionada y cómo se convierte en una decisión. Es la base sobre la que después se apoyan
los algoritmos de la unidad siguiente.

## Ejecutar

Solo requiere un entorno de Jupyter o Google Colab con Python 3. No necesita
`requirements.txt` porque no usa librerías externas.
