# Linear Discriminant Analysis (LDA)

Linear Discriminant Analysis (LDA) es un método de Machine Learning supervisado utilizado para clasificación y reducción de dimensionalidad.
Su objetivo principal es encontrar la proyección lineal que mejor separa las clases, maximizando la distancia entre ellas y minimizando la variabilidad dentro de cada grupo.

En otras palabras:

LDA proyecta los datos en una nueva dirección donde las clases quedan lo más separadas posible.

LDA es especialmente útil cuando se trabaja con datos altamente dimensionales, como señales EEG, donde es necesario extraer patrones discriminativos entre dos condiciones (por ejemplo, Arm vs Leg).
En BCI (Brain–Computer Interface), LDA es uno de los clasificadores más usados debido a su simplicidad, robustez al ruido y excelente desempeño cuando se combina con CSP.

<img width="668" height="447" alt="image" src="https://github.com/user-attachments/assets/2c84b422-3f5a-40b0-a6b6-576341616a54" />


## ¿Cómo funciona LDA?

LDA busca una combinación lineal de las características, tal que:

La distancia entre las medias de las clases sea máxima (buena separación).

La varianza dentro de cada clase sea mínima (las muestras de cada clase estén “juntas”).

Matemáticaménte LDA optimiza esta ecuación:

<img width="656" height="295" alt="image" src="https://github.com/user-attachments/assets/1ff973c8-17af-46e1-8efd-1a3f71ffe664" />

El resultado es un modelo que separa eficientemente dos o más clases mediante una frontera lineal.
