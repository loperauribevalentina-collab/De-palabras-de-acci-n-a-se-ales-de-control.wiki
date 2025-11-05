## ¿Por qué se van a extraer características?

La extracción de características es una etapa fundamental dentro del procesamiento de señales cerebrales (EEG).
Su objetivo es transformar las señales eléctricas crudas obtenidas por el casco en valores numéricos representativos, que describen patrones de actividad cerebral relevantes y que puedan ser utilizados por los algoritmos de clasificación (como el SVM).

En otras palabras, se busca resumir la información importante de las señales EEG para facilitar el aprendizaje automático y mejorar la precisión del modelo.

## ¿De qué forma se va a hacer?

Para este proyecto, se emplearán dos métodos de extracción de características:

* PSD (Power Spectral Density) o Densidad Espectral de Potencia

* CSP (Common Spatial Patterns) o Patrones Espaciales Comunes

Ambas técnicas se complementan, ya que la primera analiza la frecuencia de las señales y la segunda analiza su distribución espacial en el cerebro.

## PSD (Power Spectral Density)
### ¿Qué es?

La Densidad Espectral de Potencia (PSD) mide cuánta energía o potencia tiene una señal EEG en cada rango de frecuencia.
Esto es importante porque las diferentes bandas del EEG (como alfa, beta, theta, delta y gamma) están asociadas con distintos estados mentales y cognitivos.

<img width="1052" height="639" alt="image" src="https://github.com/user-attachments/assets/67daffa8-24f4-4438-a776-049d8cbc6dcf" />


### ¿Cómo se calcula?

Se obtiene aplicando la Transformada Rápida de Fourier (FFT) o el método de Welch, que permiten descomponer la señal en sus componentes de frecuencia.

De manera simplificada, si 𝑥(𝑡) es la señal EEG en el tiempo, su PSD se calcula como:

<img width="294" height="85" alt="image" src="https://github.com/user-attachments/assets/01755631-d4f3-429d-b1a0-98b83b8aa08e" />

donde **𝑓** representa la frecuencia, **𝑇** es la duración de la señal y **∣𝐹𝐹𝑇(𝑥(𝑡))∣^2** corresponde a la energía contenida en cada frecuencia.

### ¿Qué representa cada característica?

Cada valor del PSD representa la potencia cerebral en una banda de frecuencia específica, por ejemplo:

<img width="660" height="268" alt="image" src="https://github.com/user-attachments/assets/be9a945b-3ee1-4385-87c6-add769604fb0" />

Así, el PSD permite identificar qué tan activa está cada región cerebral durante una tarea o pensamiento.

## CSP (Common Spatial Patterns)

### ¿Qué es?

El CSP (Patrón Espacial Común) es una técnica matemática usada para resaltar las diferencias espaciales en las señales EEG entre dos clases (por ejemplo, entre la imaginación de mover la mano izquierda o derecha).

Permite encontrar combinaciones lineales de electrodos que maximizan la varianza de una clase y la minimizan en la otra, generando así patrones espaciales discriminativos.

<img width="920" height="621" alt="image" src="https://github.com/user-attachments/assets/fc53ed69-773a-4ea3-844f-00f4a1b6c422" />


### ¿Cómo se calcula?

Primero, las señales EEG se representan en una matriz donde las filas son electrodos y las columnas son muestras temporales.
Luego, CSP encuentra una matriz de proyección 𝑊 que transforma los datos según:

<img width="141" height="43" alt="image" src="https://github.com/user-attachments/assets/d121c344-4fc9-4791-9986-81a7c43bebea" />

donde **𝑋** es la señal EEG original, **𝑊** son los filtros espaciales que maximizan la diferencia entre clases y **𝑍** es la señal proyectada (las nuevas características).

Finalmente, se calcula la varianza de las señales proyectadas, la cual sirve como vector de características.

### ¿Qué representa cada característica?

Cada característica obtenida mediante CSP representa la cantidad de activación en una zona cerebral específica que ayuda a distinguir entre dos tareas mentales.
Por ejemplo:
En tareas motoras, un filtro CSP puede reflejar la actividad en el área motora izquierda o derecha.
En clasificación emocional, puede mostrar la activación de regiones frontales o temporales.

La combinación de **PSD + CSP** permite capturar información completa del cerebro, tanto en el dominio de la frecuencia como en el espacio, logrando un conjunto de características más robusto para alimentar el modelo SVM.
Estas características serán la base para que el modelo clasifique correctamente las señales EEG según la actividad o tarea mental registrada.

<img width="1536" height="1024" alt="image" src="https://github.com/user-attachments/assets/05cadb45-5340-4fc0-a532-a13b14d0496d" />

