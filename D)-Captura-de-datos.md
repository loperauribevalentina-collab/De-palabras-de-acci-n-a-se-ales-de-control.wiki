## Descripción general del dispositivo

Para la captura de señales electroencefalográficas (EEG) se utilizó el Unicorn Hybrid Black, un dispositivo desarrollado por g.tec Medical Engineering, diseñado para aplicaciones de interfaces cerebro-computador (BCI), neurofeedback y monitorización cerebral no invasiva.
El casco cuenta con 8 electrodos activos dispuestos sobre el cuero cabelludo según el sistema internacional 10–20, permitiendo registrar la actividad eléctrica cerebral en regiones asociadas al control motor, la atención y la toma de decisiones.
<img width="1084" height="368" alt="image" src="https://github.com/user-attachments/assets/96ce3c43-182c-4dfa-a1a4-1b974f8178f5" />

El sistema se comunica de forma inalámbrica mediante Bluetooth, lo que facilita la adquisición de señales sin interferencias de movimiento ni cables excesivos. El software de control empleado fue Unicorn Suite, el cual permite visualizar, filtrar y almacenar los datos EEG en tiempo real.

## Preparación del entorno y del participante

Antes de iniciar la toma de datos, se siguió un protocolo estandarizado para asegurar la calidad de las señales EEG:

* ### Ambiente controlado:
El registro se realizó en un laboratorio con baja interferencia eléctrica y mínima contaminación auditiva o visual.

* ### Preparación del sujeto: 
Se limpió el cuero cabelludo en las zonas de contacto con los electrodos utilizando alcohol isopropílico para reducir la impedancia.

* ### Montaje del casco: 
Se ajustó el Unicorn Hybrid Black de forma que los electrodos quedaran firmemente en contacto con el cuero cabelludo. Se aplicó una pequeña cantidad de gel conductor.

<img width="1200" height="1600" alt="image" src="https://github.com/user-attachments/assets/ac1325e5-0edb-47d9-8318-2ccbcf1e3352" />
<img width="1200" height="1600" alt="image" src="https://github.com/user-attachments/assets/a4af9489-ac0b-4c27-bced-62be4ff7bbd2" />

## Conexión y calibración

El sistema fue sincronizado con el software Unicorn Recorder, encargado de la visualización y almacenamiento de las señales EEG.
Durante esta etapa se verificó la impedancia de cada canal, representada gráficamente mediante indicadores de color:

🟢 Verde: 
Canal con buena señal (impedancia baja).

🔴 Rojo: 
Canal con señal deficiente (impedancia alta o contacto inadecuado).

<img width="1200" height="1600" alt="image" src="https://github.com/user-attachments/assets/1bbc7f28-1639-4477-b1f8-03431e8b3f32" />

La calibración se repitió hasta que al menos el 80% de los canales presentaran una señal aceptable. Esta verificación es fundamental antes de iniciar la grabación.

## Registro de señales EEG

Una vez completada la calibración, se procedió a la captura de datos en tiempo real.
El software muestra las señales EEG en microvoltios (µV), actualizadas continuamente. Cada canal (Ch1–Ch8) corresponde a un electrodo del casco.

<img width="1600" height="1200" alt="image" src="https://github.com/user-attachments/assets/d79d9f57-27e8-452c-80b5-0d501891658f" />


Durante esta fase, el sujeto permaneció en reposo con los ojos abiertos y cerrados de forma alternada para observar variaciones en la actividad alfa y beta.
En otras sesiones, se realizaron tareas motoras imaginadas (como imaginar el movimiento de la mano derecha o izquierda), para obtener datos aplicables a sistemas de control BCI.

<img width="1600" height="1200" alt="image" src="https://github.com/user-attachments/assets/b31a6255-a594-4642-8456-22433c7ddacd" />
