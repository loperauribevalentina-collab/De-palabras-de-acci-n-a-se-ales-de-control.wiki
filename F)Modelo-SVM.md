## Modelo SVM (Support Vector Machine)
El Modelo SVM (Máquina de Vectores de Soporte) es un algoritmo de aprendizaje supervisado ampliamente utilizado en problemas de clasificación y regresión. Su objetivo principal es encontrar un hiperplano óptimo que separe las clases de datos de la mejor manera posible, maximizando la distancia (margen) entre los puntos más cercanos de cada clase, conocidos como vectores de soporte.

## ¿Cómo funciona?

SVM busca la frontera de decisión que mejor divide las clases en el espacio de características.

En el caso de datos linealmente separables, el modelo encuentra un hiperplano lineal que maximiza el margen entre las clases.

Cuando los datos no son linealmente separables, SVM utiliza una función kernel que proyecta los datos a un espacio de mayor dimensión, donde sí puedan separarse.

Algunos de los kernels más utilizados son:

* **Lineal:** Cuando las clases pueden separarse con una línea recta o plano.

* **Polinomial**: Útil para relaciones no lineales simples.

* **RBF (Radial Basis Function):** Ideal cuando los datos presentan una separación más compleja.

* **Sigmoide:** Similar a las redes neuronales.

_La ecuación general del modelo puede expresarse como:_

<img width="255" height="48" alt="image" src="https://github.com/user-attachments/assets/447cbf5d-0988-4374-acf0-b450d3ab57c8" />

donde **w** es el vector de pesos,**𝑥** es el vector de características y **𝑏** es el sesgo o término independiente.


_El modelo busca optimizar:_


<img width="164" height="68" alt="image" src="https://github.com/user-attachments/assets/b13286b9-6244-42e0-81f6-e5f88d32b111" />

_sujeto a las restricciones:_

<img width="258" height="55" alt="image" src="https://github.com/user-attachments/assets/620d6350-7040-49c6-b5fb-c01a4092555f" />

donde **𝑦𝑖** representa la etiqueta de clase de cada muestra **𝑥𝑖**

## ¿Por qué se va a usar SVM en este proyecto?

<img width="1280" height="720" alt="image" src="https://github.com/user-attachments/assets/2dfee0f3-ee22-4460-9cb1-60fa0b112b84" />

Se eligió el modelo SVM por las siguientes razones:

* **Alto rendimiento en clasificación:** SVM es especialmente eficiente en conjuntos de datos con un número limitado de muestras y un alto número de características, lo que es común en proyectos con datos biomédicos o experimentales.

* **Robustez ante el sobreajuste:** Gracias al uso de márgenes máximos y del parámetro de regularización C, el modelo puede controlar el equilibrio entre una buena clasificación y la complejidad del modelo.

* **Flexibilidad mediante kernels:** Permite adaptarse a problemas lineales y no lineales, sin necesidad de cambiar la estructura del modelo.

* **Capacidad de generalización:** Al enfocarse en los vectores de soporte, SVM evita depender de todos los datos, lo que mejora la capacidad predictiva frente a nuevos casos.

## Aplicación en este proyecto

En el contexto de este trabajo, el modelo SVM se empleará para clasificar las muestras según las características extraídas previamente (ver sección “Extracción de características”).
El objetivo es determinar la categoría o condición asociada a cada muestra basándose en las variables representativas de cada registro.

El modelo será entrenado con un conjunto de datos etiquetado, aplicando técnicas de validación cruzada y ajuste de hiperparámetros (como el tipo de kernel y el valor de C para optimizar su rendimiento.