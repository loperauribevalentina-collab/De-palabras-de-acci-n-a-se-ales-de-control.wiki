## Descripción general del dispositivo

Para la captura de señales electroencefalográficas (EEG) se utilizó el Unicorn Hybrid Black, un dispositivo desarrollado por g.tec Medical Engineering, diseñado para aplicaciones de interfaces cerebro-computador (BCI), neurofeedback y monitorización cerebral no invasiva.
El casco cuenta con 8 electrodos activos dispuestos sobre el cuero cabelludo según el sistema internacional 10–20, permitiendo registrar la actividad eléctrica cerebral en regiones asociadas al control motor, la atención y la toma de decisiones.
<img width="1084" height="368" alt="image" src="https://github.com/user-attachments/assets/96ce3c43-182c-4dfa-a1a4-1b974f8178f5" />

El sistema se comunica de forma inalámbrica mediante Bluetooth, lo que facilita la adquisición de señales sin interferencias de movimiento ni cables excesivos. El software de control empleado fue Unicorn Suite, el cual permite visualizar, filtrar y almacenar los datos EEG en tiempo real.

## Preparación del entorno y del participante

Antes de iniciar la toma de datos, se siguió un protocolo estandarizado para asegurar la calidad de las señales EEG:

### * Ambiente controlado:### el registro se realizó en un laboratorio con baja interferencia eléctrica y mínima contaminación auditiva o visual.

### * Preparación del sujeto: se limpió el cuero cabelludo en las zonas de contacto con los electrodos utilizando alcohol isopropílico para reducir la impedancia.

### * Montaje del casco: se ajustó el Unicorn Hybrid Black de forma que los electrodos quedaran firmemente en contacto con el cuero cabelludo. Se aplicó una pequeña cantidad de gel conductor.

<img width="1200" height="1600" alt="image" src="https://github.com/user-attachments/assets/ac1325e5-0edb-47d9-8318-2ccbcf1e3352" />
<img width="1200" height="1600" alt="image" src="https://github.com/user-attachments/assets/a4af9489-ac0b-4c27-bced-62be4ff7bbd2" />



## Proceso de adquisición de datos

Durante la captura de datos, el sujeto realizó una serie de tareas mentales o de control motor imaginado, dependiendo del objetivo experimental.
Cada sesión tuvo una duración aproximada de 5 a 10 minutos, registrando las variaciones de potencial eléctrico en microvoltios (µV) a una frecuencia de muestreo de 250 Hz.

El software Unicorn Suite Recorder permitió guardar los datos en formato .CSV o .TXT, con etiquetas temporales que facilitan su posterior procesamiento y segmentación para el entrenamiento de modelos de aprendizaje automático (por ejemplo, SVM o CNN1D).

## Medio de comunicación y almacenamiento

* El Medio de transmisión fue por Bluetooth Low Energy (BLE)
* El Rango de frecuencia EEG capturada fue de 0.5 – 30 Hz
* El Formato de salida de datos fue tipo CSV con columnas correspondientes a cada canal y marcas temporales
* El Software de apoyo fue Unicorn Recorder y MATLAB/Python para el análisis posterior

