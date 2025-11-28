1. Descripción general del modelo

El algoritmo K-Nearest Neighbors (KNN) es un método de clasificación supervisada basado en la proximidad entre muestras. Para predecir la clase de un nuevo dato, el modelo identifica los k vecinos más cercanos en el espacio de características y asigna la clase más frecuente entre ellos.

KNN es un método basado en instancia, lo que significa que no construye un modelo complejo durante el entrenamiento, sino que toma decisiones directamente en función de las distancias entre puntos.

2. Proceso de entrenamiento y validación

El modelo fue entrenado y evaluado utilizando validación cruzada estratificada (5-fold), garantizando que cada subconjunto mantuviera la proporción original de clases. Este procedimiento permite obtener una estimación más confiable del rendimiento real del clasificador.

3. Optimización del modelo (GridSearchCV)

Para mejorar el desempeño, se llevó a cabo una búsqueda exhaustiva de hiperparámetros mediante GridSearchCV.
El proceso evaluó un total de 180 combinaciones, resultantes de variar:

Número de vecinos (k): valores desde 1 hasta 30

Ponderación de los vecinos (weights):

uniform: todos los vecinos tienen el mismo peso

distance: los vecinos más cercanos tienen mayor influencia

Métrica de distancia (metric):

euclidean

manhattan

minkowski

Cálculo de combinaciones
30
 
(
𝑘
)
  
×
  
2
 
(
𝑤
𝑒
𝑖
𝑔
ℎ
𝑡
𝑠
)
  
×
  
3
 
(
𝑚
𝑒
𝑡
𝑟
𝑖
𝑐
𝑠
)
  
=
  
180
 
𝑐
𝑜
𝑚
𝑏
𝑖
𝑛
𝑎
𝑐
𝑖
𝑜
𝑛
𝑒
𝑠
30(k)×2(weights)×3(metrics)=180combinaciones
4. Métricas de distancia utilizadas

En KNN, la noción de “vecino cercano” depende completamente de la métrica de distancia. Cada métrica define la proximidad entre muestras de manera distinta:

a) Distancia Euclidiana

Es la distancia en línea recta entre dos puntos.
Es adecuada cuando las características están normalizadas y no existen valores extremos que dominen la medición.

b) Distancia Manhattan

Suma las diferencias absolutas entre las características.
Es menos sensible al ruido y útil cuando los datos presentan cambios bruscos o distribuciones irregulares.

c) Distancia Minkowski

Es una generalización de las dos anteriores.
Dependiendo del parámetro 
𝑝
p, puede comportarse como distancia manhattan (p=1) o euclidiana (p=2).
Permite mayor flexibilidad en la forma de medir la proximidad.

5. Selección del mejor modelo

Tras evaluar todas las combinaciones posibles bajo validación cruzada, se seleccionaron los hiperparámetros que obtuvieron el mejor desempeño promedio. Estos parámetros representan la configuración más adecuada para el conjunto de características utilizado en el proyecto.