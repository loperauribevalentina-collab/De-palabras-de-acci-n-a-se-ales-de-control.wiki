## Descripción general del dispositivo

Para la captura de señales electroencefalográficas (EEG) se utilizó el Unicorn Hybrid Black, un dispositivo desarrollado por g.tec Medical Engineering, diseñado para aplicaciones de interfaces cerebro-computador (BCI), neurofeedback y monitorización cerebral no invasiva.
El casco cuenta con 8 electrodos activos dispuestos sobre el cuero cabelludo según el sistema internacional 10–20, permitiendo registrar la actividad eléctrica cerebral en regiones asociadas al control motor, la atención y la toma de decisiones.
<img width="1084" height="368" alt="image" src="https://github.com/user-attachments/assets/96ce3c43-182c-4dfa-a1a4-1b974f8178f5" />

El sistema se comunica de forma inalámbrica mediante Bluetooth, lo que facilita la adquisición de señales sin interferencias de movimiento ni cables excesivos. El software de control empleado fue Unicorn Suite, el cual permite visualizar, filtrar y almacenar los datos EEG en tiempo real.

## Preparación y montaje del sistema

Antes de iniciar la toma de datos, se llevó a cabo el siguiente procedimiento:

### Preparación del sujeto:

* El participante se sentó en una posición cómoda, en un ambiente controlado y libre de ruidos eléctricos.

* Se limpiaron las zonas del cuero cabelludo donde se ubicarían los electrodos, usando alcohol isopropílico, para reducir la impedancia y mejorar la conductividad eléctrica.

### Colocación del casco:

* El Unicorn Hybrid Black se posicionó sobre la cabeza, ajustando las bandas laterales para un contacto firme.

* Los electrodos se ubicaron en las posiciones Fp1, Fp2, C3, C4, P3, P4, O1 y O2, de acuerdo al sistema 10–20 mostrado en la figura.

* Se aplicó una pequeña cantidad de gel conductor en cada electrodo para optimizar la calidad de la señal.

### Conexión y calibración:

* El dispositivo se sincronizó vía Bluetooth con el software Unicorn Recorder.

* Se verificó la impedancia de cada canal (valores ideales < 10 kΩ).

* Una vez obtenida la calibración correcta, se inició la adquisición de datos.

## Proceso de adquisición de datos

Durante la captura de datos, el sujeto realizó una serie de tareas mentales o de control motor imaginado, dependiendo del objetivo experimental.
Cada sesión tuvo una duración aproximada de 5 a 10 minutos, registrando las variaciones de potencial eléctrico en microvoltios (µV) a una frecuencia de muestreo de 250 Hz.

El software Unicorn Suite Recorder permitió guardar los datos en formato .CSV o .TXT, con etiquetas temporales que facilitan su posterior procesamiento y segmentación para el entrenamiento de modelos de aprendizaje automático (por ejemplo, SVM o CNN1D).

## Medio de comunicación y almacenamiento

* El Medio de transmisión fue por Bluetooth Low Energy (BLE)
* El Rango de frecuencia EEG capturada fue de 0.5 – 30 Hz
* El Formato de salida de datos fue tipo CSV con columnas correspondientes a cada canal y marcas temporales
* El Software de apoyo fue Unicorn Recorder y MATLAB/Python para el análisis posterior

