Los 3 modelos de Machine Learning utilizados según revisión del estado del arte fueron Máquinas de soporte Vectorial (SVM), análisis discriminante lineal (LDA) y [k-Vecinos Más Cercanos (KNN) siendo este último el que nos permitió alcanzar los mejores resultado.
## MODELO KNN
El modelo **K-Nearest Neighbors (KNN)** fue entrenado y evaluado para la clasificación de señales EEG asociadas a Action Words correspondientes al tren superior (Arm) e inferior (Leg). Se utilizó validación cruzada estratificada (5-fold) junto con una búsqueda exhaustiva de hiperparámetros.
Optimización del modelo KNN
El proceso de búsqueda (GridSearchCV) evaluó un total de 180 combinaciones de parámetros, explorando variaciones en:
**Número de vecinos:** 1 ≤ k ≤ 30
**Ponderación:** uniform y distance
**Métricas de distancia:** euclidean, manhattan, minkowski
_**Los mejores hiperparámetros encontrados fueron:**_ 
* **metric:** manhattan    
* **n_neighbors:** 30     
* **weights:** distance

La siguiente gráfica muestra el comportamiento del accuracy del modelo KNN al variar el número de vecinos (k). Este análisis permitió identificar la tendencia general del modelo y confirmar por qué GridSearchCV seleccionó k = 30 como uno de los mejores valores dentro del rango evaluado.

<img width="576" height="453" alt="image" src="https://github.com/user-attachments/assets/b5c668cd-ae8b-46b1-8ae1-fa0f4648e381" />

El mejor score de validación cruzada obtenido fue = **0.6628**
Este valor sugiere un rendimiento moderado, consistente con lo reportado en la literatura para paradigmas basados en lenguaje y procesamiento semántico.
Evaluación sobre datos de prueba

La siguiente tabla presenta las métricas obtenidas en el conjunto de prueba con KNN. 

<img width="326" height="288" alt="image" src="https://github.com/user-attachments/assets/b8bfc02a-4ad6-421a-8da6-916900cc9a1f" />

El accuracy final de 0.67 coincide estrechamente con la precisión estimada por validación cruzada (0.6628), lo que sugiere un modelo estable y sin sobreajuste significativo.

**Matriz de confusión**

La siguiente figura resume la capacidad del modelo para discriminar entre clases.

<img width="484" height="490" alt="image" src="https://github.com/user-attachments/assets/7d296259-c1c0-43b1-a289-95d404b623c3" />


Los resultados obtenidos con el modelo KNN muestran un desempeño moderado, con un accuracy total de 0.67, valor que coincide de forma estrecha con la estimación obtenida mediante validación cruzada (0.6628). Esta similitud entre el rendimiento en validación cruzada y el conjunto de prueba sugiere que el modelo presenta buena estabilidad y no evidencia sobreajuste significativo, lo cual es consistente con el comportamiento esperado de KNN bajo configuraciones de hiperparámetros adecuadamente optimizadas.

En términos de discriminación entre clases, el modelo presenta un comportamiento desigual. La clase “Arm” alcanza un recall de 0.74, mientras que la clase “Leg” obtiene un recall de 0.60. La matriz de confusión confirma esta asimetría: la clase Leg concentra un número mayor de falsos negativos (453), lo que indica que el modelo tiende a confundir estas muestras con la clase Arm. Este patrón sugiere que las características asociadas a una de las categorías presentan mayor consistencia interna, mientras que las de la otra clase muestran mayor variabilidad, dificultando su separación.

## MODELOS SVM Y LDA

Los resultados obtenidos con los clasificadores SVM y LDA, evaluados sobre los tres paradigmas experimentales (AW, MI y MO), muestran un comportamiento consistente y muy cercano al nivel de azar (~50 %). Tanto la precisión, el recall y el F1-score se mantienen en el intervalo 0.48–0.56 en todos los casos, y las matrices de confusión revelan una distribución simétrica de aciertos y errores entre las clases ARM y LEG.
Aunque los valores de LDA son ligeramente superiores en MI y MO, la mejora es mínima y no representa una discriminabilidad real entre clases. En general, ambos modelos evidencian que los patrones EEG obtenidos con esta configuración experimental no presentan separabilidad clara entre movimientos de miembros superiores e inferiores.

![Imagen de WhatsApp 2025-11-28 a las 11 53 41_002646b2](https://github.com/user-attachments/assets/16be9e5f-8baf-4f73-a61c-366d34d3c0db)


Analizando la tabla anterior es posible evidenciar que ambos modelos rondan 50–52 % de exactitud, equivalente al azar. LDA supera ligeramente a SVM en MI y MO, pero la diferencia no es significativa. En algunos casos, una clase (ARM o LEG) tiene mejor recall que la otra, pero no de manera consistente entre paradigmas, lo que indica falta de patrones estables en el EEG. La ausencia de ganancias reales entre clasificadores confirma que el problema radica en la señal, no en el algoritmo.[13]
