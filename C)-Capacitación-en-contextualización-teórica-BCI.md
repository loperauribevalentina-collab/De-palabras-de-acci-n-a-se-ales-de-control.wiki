
# ¿Qué es BCI?

El campo de la Neurociencia Computacional se vincula de manera crítica con el desarrollo de las Interfaces Cerebro-Computadora (BCI), que representan una de las áreas más prometedoras de la ingeniería biomédica y la informática. BCI es un sistema de comunicación directa entre el cerebro y un dispositivo externo (como una computadora o una neuroprótesis), que no requiere el uso de nervios o músculos periféricos. Su función principal es adquirir, analizar y traducir la actividad neuronal en comandos de control en tiempo real.

Este proceso de traducción es el gran desafío computacional de la tecnología BCI. Los sistemas deben ser capaces de manejar la complejidad inherente de las señales neuronales, que son inherentemente ruidosas, no estacionarias y de altísimo volumen. Por lo tanto, el desarrollo de una BCI robusta y funcional requiere una sinergia profunda de diversas disciplinas: desde la neurofisiología para entender los correlatos neuronales de la intención y el movimiento, hasta la ingeniería de hardware para diseñar electrodos eficientes, y de manera central, la informática y el Machine Learning para crear modelos predictivos que decodifiquen la actividad cerebral en comandos con alta precisión y baja latencia.

<img width="889" height="347" alt="image" src="https://github.com/user-attachments/assets/585c47fe-28da-4402-ae82-726fec31b42d" />

El núcleo de cualquier BCI reside en el procesamiento de señales y los algoritmos de decodificación.
## Captación de Señales
Las BCI se clasifican típicamente según su método de adquisición de la señal cerebral:

### No Invasivas (EEG): 
Utilizan electrodos colocados en el cuero cabelludo para medir la actividad eléctrica de grandes poblaciones neuronales (Electroencefalografía). Aunque ofrecen baja resolución espacial, son seguras y fáciles de usar, siendo las más comunes en investigación.

### Invasivas (ECoG, Microelectrodos):
Implican la implantación quirúrgica de electrodos directamente en la corteza cerebral (Electrocorticografía) o en el tejido neuronal. Esto proporciona señales de mayor ancho de banda y resolución, cruciales para aplicaciones clínicas de alta precisión, como la restauración del control motor en pacientes con parálisis severa.

# Aplicaciones de proyectos con BCI 

<img width="775" height="402" alt="image" src="https://github.com/user-attachments/assets/3f549c5f-e7a6-409d-a414-915a06c1487f" />

Teniendo en cuenta la arquitectura BCI, donde las señales neuronales se adquieren, procesan y decodifican, un proyecto en neurociencia computacional puede enfocarse en diversas aplicaciones de control y asistencia. La salida del sistema de Procesamiento de Señal puede traducirse directamente en comandos para Neuroprótesis, permitiendo a usuarios con parálisis o movilidad limitada controlar dispositivos externos como brazos robóticos o sillas de ruedas. Alternativamente, el sistema puede facilitar la Comunicación Aumentativa y Alternativa, por ejemplo, mediante un P300 Speller, donde los patrones de actividad cerebral permiten al usuario seleccionar letras en una pantalla para componer mensajes. Finalmente, BCI se extiende a aplicaciones de neurojuegos (Neurogame control) y entretenimiento, creando entornos virtuales o interactivos que el usuario puede manipular únicamente con la actividad mental, lo cual es útil tanto para el ocio como para tareas de rehabilitación y entrenamiento cognitivo, a menudo incorporando Retroalimentación Sensorial para cerrar el lazo de control

## ¿Qué es MI?
La Imaginación Motora (Motor Imagery - IM) es un proceso cognitivo en el que un individuo simula mentalmente la realización de un movimiento o acción sin ejecutarla físicamente. Es un fenómeno de la neurociencia donde las áreas cerebrales responsables de la planificación y ejecución del movimiento (como la corteza motora y premotora) se activan de manera similar a como lo harían durante el movimiento real.

En el contexto de las Interfaces Cerebro-Computadora (BCI), MI se utiliza como el principal paradigma de control endógeno. El usuario entrena para evocar patrones cerebrales distintos (por ejemplo, imaginar el movimiento de la mano izquierda versus la mano derecha), y el sistema BCI aprende a decodificar estas intenciones para convertirlas en comandos de control para dispositivos externos.

<img width="278" height="331" alt="image" src="https://github.com/user-attachments/assets/acfa5627-c628-4dbb-bca6-ada2a8db0e6f" />

## ¿Qué es MO?

La Observación Motora (Motor Observation) es un proceso cognitivo y neurofisiológico que consiste en observar a otra persona realizando una acción o movimiento específico. Este proceso, que puede parecer pasivo, desencadena una intensa actividad en el cerebro del observador, activando circuitos neurales similares a los que se activarían si la persona estuviera realizando la acción por sí misma. Esta activación se debe principalmente al sistema de Neuronas Espejo (Mirror Neurons), descubiertas en primates y presentes también en humanos, que se disparan tanto al realizar una acción con un propósito como al observar a otro individuo realizarla.

Esta simulación interna de la acción observada tiene profundas implicaciones para el aprendizaje motor y la neurorehabilitación. Al observar un movimiento, el cerebro del observador lo está codificando y, en esencia, "practicando" internamente, lo cual refuerza las representaciones corticales y las vías neuronales asociadas con ese movimiento.

<img width="322" height="283" alt="image" src="https://github.com/user-attachments/assets/1f97e6c4-d496-475b-a5d3-f87c5d254516" />

## Qué es AW?

El término Action Words (palabras de acción) en neurociencia y psicolingüística se refiere a los verbos y sustantivos que describen directamente una acción o movimiento corporal (como patear, coser, agarrar, correr). La relevancia de estas palabras radica en que su procesamiento no es puramente lingüístico, sino que involucra los sistemas motores y sensoriales del cerebro. Cuando una persona escucha, lee o piensa en una palabra de acción, se produce una activación automática en las áreas de la corteza cerebral responsables de ejecutar o simular esa acción en la vida real, lo que se conoce como cognición corporeizada (embodied cognition).

Esta conexión entre el lenguaje y la acción se ha demostrado mediante estudios de neuroimagen (fMRI) y estimulación magnética transcraneal (TMS), que confirman que la comprensión de verbos de mano (agarrar) activa la corteza motora de la mano, mientras que los verbos de pie (patear) activan la corteza motora del pie, y así sucesivamente. Este fenómeno sugiere que el significado de las palabras de acción está intrínsecamente ligado a la experiencia sensoriomotora. En el contexto de las BCI, aunque no se usan directamente como comandos, la comprensión de cómo el cerebro codifica las action words puede informar el diseño de modelos de decodificación más precisos, especialmente aquellos que buscan interpretar intenciones motoras complejas a partir de la actividad neuronal.

<img width="365" height="272" alt="image" src="https://github.com/user-attachments/assets/b883ae8a-e5ec-44b3-b50e-9417e1bcedd9" />

El estudio de patrones neurofisiológicos nos permitió seleccionar, 5 palabras de acción (verbos) para el tren superior e inferior:

<img width="198" height="182" alt="image" src="https://github.com/user-attachments/assets/1b446715-5063-44ed-a7f2-f5ba88363ada" />


## ¿Cómo se relacionan los 3 paradigmas anteriores?
<img width="673" height="354" alt="image" src="https://github.com/user-attachments/assets/e5a876ed-323b-40c8-b28b-015deeaf0c07" />

En los sistemas de interfaz cerebro–computadora (BCI), los paradigmas de Motor Observation, Action Words y Motor Imagery se relacionan estrechamente, ya que todos activan de forma parcial o completa la red motora cerebral (corteza motora primaria, área premotora, área motora suplementaria y cerebelo), vinculada al sistema de neuronas espejo. En el paradigma de Motor Observation, la activación motora se produce de manera exógena, cuando el usuario observa una acción y su cerebro simula internamente el movimiento observado. En Action Words, la activación tiene un componente cognitivo-semántico, pues escuchar o leer palabras de acción (“caminar”, “agarrar”) evoca representaciones motoras asociadas al significado del verbo, fortaleciendo la conexión entre lenguaje y sistema motor. Finalmente, en Motor Imagery, la activación es endógena, ya que el usuario imagina ejecutar la acción sin realizarla físicamente, generando patrones neurales semejantes a los del movimiento real. Estos tres paradigmas pueden emplearse de manera combinada para potenciar la respuesta cortical y mejorar la discriminación de patrones motores (ERSP) durante la evaluación del BCI, optimizando tanto la tasa de clasificación como la retroalimentación en línea del sistema

<img width="487" height="243" alt="image" src="https://github.com/user-attachments/assets/f26810aa-3eaf-463a-a0c4-0bfd62cc38ab" />


# Importancia de los filtros digitales en experimentos BCI

En los experimentos de Motor Imagery (MI) basados en EEG, las señales cerebrales que se registran son muy débiles (del orden de microvoltios) y están contaminadas por ruido fisiológico y ambiental, como actividad muscular (EMG), parpadeos (EOG), interferencia eléctrica (50/60 Hz) o artefactos de movimiento.
Por ello, antes del análisis o la clasificación, se aplican filtros digitales que permiten aislar las frecuencias de interés y suprimir componentes no deseados, mejorando la relación señal–ruido (SNR).

<img width="673" height="332" alt="image" src="https://github.com/user-attachments/assets/1b98321b-a085-462c-bf99-28f62da66f25" />

En conclusión los filtros digitales son una etapa crítica del preprocesamiento en BCI, ya que permiten extraer la información neuronal relevante, minimizar interferencias y garantizar que los patrones cerebrales analizados (como la desincronización mu o beta) representen verdaderamente la actividad motora imaginada, y no ruido. Sin un filtrado adecuado, el sistema no podría distinguir de manera confiable los estados mentales ni ofrecer retroalimentación precisa al usuario.

# Evidencia del encuentro

<img width="2332" height="1605" alt="image" src="https://github.com/user-attachments/assets/5febf352-8792-40b7-bbe6-a84fda338475" />

