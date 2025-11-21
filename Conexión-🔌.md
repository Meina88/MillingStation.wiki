## Aspectos generales 📌

En esta sección encontrarás toda la información para conectar cargas, motores paso a paso, relés externos, sensores, variadores de frecuencia, etc. 
La siguiente imagen infográfica muestra un resumen de las funciones de cada periférico de conexión:

<img src="https://github.com/user-attachments/assets/4eb3d790-24ed-4d87-bcf5-a680d1b38e5b" alt="Descripción" width="800">

**⚠️ Respete la guía de conexión para un funcionamiento óptimo de su _MillingStation_. Utilice únicamente los conectores provistos en el kit de conexión.**

## Interruptor general y entrada de potencia🔌 

Este conector recibe toda la energía que hará funcionar su máquina. Utilice el cable de alimentación normalizado provisto con los accesorios y asegúrese de que quede correctamente enchufado en el conector.  

  **⚠️ Asegúrese de que el tomacorrientes donde conectará su _MillingStation_ sea seguro y tenga puesta a tierra.** 

<img src="https://github.com/user-attachments/assets/bcd4db74-5547-4745-91d9-7c0550b5867d" alt="Descripción" width="800">

## Salida de control de cargas de potencia⚡

Utilice un adaptador C14 universal para poder conectar su carga de potencia. Asegúrese de que las cargas conectadas en esta salida no sobrepasen los 12A de consumo de corriente para evitar sobrecalentamientos no deseados. Esta carga se puede controlar manualmente mediante el interruptor frontal, sólo en el estado `Idle`. También puede ser controlada mediante los comandos auxiliares M en su Gcode. Revise esta sección para saber más. 

<img src="https://github.com/user-attachments/assets/0629496f-273e-4a0a-a523-b7e39754cbeb" alt="Descripción" width="800">

## Salidas de control de cargas inductivas🛠️

_MillingStation_ puede controlar hasta 6 cargas mediante G-Code. Cada una de las cargas deben poder controlarse con una tensión de 24V y un máximo total de 300mA. Es decir, que podrían activarse en simultáneo todas las cargas con una demanda máxima de 50mA por carga.

<img src="https://github.com/user-attachments/assets/8c4fbcfc-bdbc-4705-82f1-78853f91edf1" alt="Descripción" width="800">

Las salidas auxiliares utilizan un arreglo Darlington de drenaje abierto. Conecte el lado positivo de la carga a la fuente de alimentación 🟥24V y el lado negativo de la carga a ⬛0V. La corriente fluirá hacia ⬛0V cuando la salida esté activada.

Por defecto, el archivo de configuración asigna las siguientes funciones a cada salida:

| 🟥24V|  ⬛MIST  |  🟥24V |  ⬛FLOOD   |🟥24V |  ⬛UO1   |
|-------|---------|---------|--------|-------|----------|
| 🟥24V |  ⬛UO2  |  🟥24V |  ⬛UO3   |🟥24V |  ⬛UO4   |

### Salidas de refrigerante: 

⬛ **Mist:** activa un sistema de lubricación por niebla (o cualquier otra carga auxiliar), con el comando `M7`. Se apaga con el comando `M9`.   
⬛ **Flood:** activa un sistema de lubricación por inundación (o cualquier otra carga auxiliar), con el comando `M8`. Se apaga con el comando `M9`.    

### Salidas auxiliares (User outputs): 

Hay dos formas de encender las salidas auxiliares:  

* **De forma inmediata:** la salida se activa mediante el comando `M64 Pn` y se apaga con el comando `M65 Pn`, donde `n` es el número de salida auxiliar.  
* **De forma sincronizada con el movimiento:** la salida se activa mediante el comando `M62 Pn` y se apaga con el comando `M63 Pn`, donde `n` es el número de salida auxiliar.  

⬛ **User Output 1 (UO1):** se activa de forma inmediata con `M64 P1`. Se apaga de forma inmediata con el comando `M65 P1`. Se activa de forma sincronizada con el movimiento con `M62 P1`. Se apaga de forma sincronizada con el movimiento con el comando `M63 P1`.   
⬛ **User Output 2 (UO2):** se activa de forma inmediata con `M64 P2`. Se apaga de forma inmediata con el comando `M65 P2`. Se activa de forma sincronizada con el movimiento con `M62 P2`. Se apaga de forma sincronizada con el movimiento con el comando `M63 P2`.  
⬛ **User Output 3 (UO3):** se activa de forma inmediata con `M64 P3`. Se apaga de forma inmediata con el comando `M65 P3`. Se activa de forma sincronizada con el movimiento con `M62 P3`. Se apaga de forma sincronizada con el movimiento con el comando `M63 P3`.    
⬛ **User Output 4 (UO4):** se activa de forma inmediata con `M64 P4`. Se apaga de forma inmediata con el comando `M65 P4`. Se activa de forma sincronizada con el movimiento con `M62 P4`. Se apaga de forma sincronizada con el movimiento con el comando `M63 P4`.    

Ejemplo de activación sincronizada con el movimiento:

```
G0 X0 Y0         ; Mueve la máquina a (0,0)
M62 P1           ; Prepara la activación de la salida auxiliar ⬛UO1
G1 X10 Y10       ; Movimiento lineal ➡️ la salida auxiliar ⬛UO1 se activa aquí
M63 P1           ; Prepara la desactivación de la salida auxiliar ⬛UO1
G1 X20 Y20       ; Movimiento lineal ➡️ la salida auxiliar ⬛UO1 se desactiva aquí
```

**💡Si usted desea que la señal de activación apague la carga en vez de encenderla, revise esta [sección](https://github.com/Meina88/MillingStation/wiki/Archivo-de-configuraci%C3%B3n-%E2%9A%99%EF%B8%8F#salidas-auxiliares-user-outputs-) del archivo de configuración. Por defecto, las señales de activación encienden las cargas. Esto podría ser útil en algunas configuraciones de relés NC.**  

**💡 Utilice el conector provisto con su _MillingStation_ para conectar las cargas.**

## Comunicación con controles colgantes🎮 

Utilice un conector M8 para conectar pantallas externas o controles colgantes compatibles con el protocolo de comunicación UART. La alimentación provista a través de los pines es de 24V y 300mA como máximo. Se recomienda el uso de conectores y cables blindados para una mejor estabilidad de la comunicación entre los dispositivos.   
La lógica de RX y TX del puerto es de 5.0 V lógicos. NO deben conectarse directamente a dispositivo que trabaje a 3.3 V sin conversión de nivel.

<img src="https://github.com/user-attachments/assets/6b6b3f0b-9575-4faa-87e9-271fd3aafe86" alt="Descripción" width="800">

## Comunicación con variadores de frecuencia y módulos láser📟 

El conector RJ45 es directamente compatible con los variadores de frecuencia de Delta Electronics, en especial con la línea MS300 en sus modelos de 0.75 kW, 1.5 kW y 2.2 kW (1 HP, 2 HP y 3 HP), muy utilizados en routers CNC.

MillingStation emplea comunicación bidireccional RS485, lo que permite una integración eficiente con una amplia variedad de variadores de frecuencia, incluyendo Delta MS300, Huanyang, YL620, H100, Siemens, entre otros.

El conector modular RJ45 también puede utilizarse para conectar variadores de frecuencia, cabezales láser u otros dispositivos controlados mediante:

PWM (0–5 V)

DAC (0–10 V)

Modbus RS485

Recomendaciones de cableado

Para PWM o DAC, basta con un cable UTP.

Para Modbus RS485, se recomienda un cable STP (par trenzado blindado), ya que el blindaje proporciona mayor estabilidad y reduce las interferencias en la comunicación.

Conexión y puesta a tierra

El kit incluye una PCB de terminación que facilita la conexión con el dispositivo.

Si utiliza un cable STP, conecte el terminal Shield de la PCB de terminación a la tierra del variador de frecuencia, asegurando así una transmisión más confiable.

  **⚠️ El apantallamiento de la conexión no está conectado a la tierra de _MillingStation_. Las interferencias solo se pueden descargar a tierra a través de su variador de frecuencia.** 

<img src="https://github.com/user-attachments/assets/d9dc80bd-b4db-4a09-8718-f2f0b44225ae" alt="Descripción" width="600">
<img src="https://github.com/user-attachments/assets/da9c0fd4-842e-47a1-b236-c8d68c75f04d" alt="Descripción" width="600">
<img src="https://github.com/user-attachments/assets/30662491-f523-4b64-93a1-28f028b50d26" alt="Descripción" width="600">
<img src="https://github.com/user-attachments/assets/fc008627-b86b-4696-a27e-2737fb5308c3" alt="Descripción" width="600">

## Entradas de señales digitales🎛️

_MillingStation_ tiene 4 entradas digitales para la conexión de sensores externos. De forma predeterminada, la asignación de entradas es la siguiente:

| ⬛0V | 🟥24V |  🟢X  | ⬛0V | 🟥24V |   🟢Y   |
|-----|-----|-----|-----|-----|-----------------|
| ⬛**0V** | 🟥**24V** |  🟢**Z**  | ⬛**0V** | 🟥**24V** | 🟢**P** |

Esto permite conectar los interruptores de final de carrera para 3 ejes y una sonda de calibración. Cada conector provee un pin de alimentación de 24V (máximo 300mA) para la alimentación de interruptores o sondas activas. 

<img src="https://github.com/user-attachments/assets/51f05021-e191-4796-8a15-0653f11ca631" alt="Descripción" width="800">

Si desea asignar otras funciones a cada entrada, consulte esta sección.

## MicroSD💾

_MillingStation_ incluye una memoria MicroSD para alojar los códigos de fabricación y otros archivos para el funcionamiento de _FluidNC_. Asegúrese de usar siempre tarjetas SD de 8, 16 o 32 GB. Las memorias de mayor capacidad no permiten el formato FAT32 de manera nativa, lo que reduce la compatibilidad con el ESP32 y puede causar problemas de lectura y escritura de datos.

<img src="https://github.com/user-attachments/assets/8ae4b0f3-1040-41fa-a8ab-c6307eecee01" alt="Descripción" width="800">

## Modo programación (BOOT)👨‍💻

Si durante la carga de un nuevo firmware ve  `Connecting .....___.....____.....` durante mucho tiempo, presionar BOOT soluciona el problema. En la mayoría de los casos el firmware se cargará de forma directa.

<img src="https://github.com/user-attachments/assets/0a61bb92-88af-464d-b028-6f231d45bd43" alt="Descripción" width="800">

## Reset🔄

Presione este botón para reiniciar el microcontrolador principal de su _MillingStation_. El display frontal reflejará el reinicio 5 segundos después de presionarlo.

<img src="https://github.com/user-attachments/assets/70a4242e-bde6-4c01-9647-2ac247dacaac" alt="Descripción" width="800">

##  USB-C 🔗

Ya sea para controlar su _MillingStation_ con un remitente de Gcode antiguo o para cargar un nuevo firmware, utilice un cable USB-C de datos de alta calidad.

<img src="https://github.com/user-attachments/assets/3332c1d4-1f65-4f6b-aa5a-c95b1756d1aa" alt="Descripción" width="800">

## Salidas de control de motores paso a paso🌀

Asegúrese de haber configurado correctamente la dinámica de funcionamiento de cada uno de los controladores paso a paso, antes de proceder a la conexión. Visite esta [sección](https://github.com/Meina88/MillingStation/wiki/Archivo-de-configuraci%C3%B3n-%E2%9A%99%EF%B8%8F#motor) para editar el archivo de configuración.  
_MillingStation_ está equipada con controladores ADI Trinamic 5160 para motores bipolares (4 cables). Para conectar los motores a cada conector, primero debe instalar los enchufes provistos en el kit de conexión, en cada cable de cada motor. 

<img src="https://github.com/user-attachments/assets/88d99b9b-4a46-4625-a33c-2532c0c12001" alt="Descripción" width="400">
<img src="https://github.com/user-attachments/assets/ade189a2-5e71-4dbf-8525-529b9e8a867e" alt="Descripción" width="800">

La mayoría de los motores tienen una codificación de colores para identificar los cables de cada bobina:

| Bobina | Cable A | Cable B |
|--------|--------|--------|
| 1      | **Rojo** | **Azul** |
| 2      | **Verde** | **Negro** |

Verifique estos colores en los cables del motor, ya que pueden estar conectados a cables de extensión con una configuración de color diferente. 

<img src="https://github.com/user-attachments/assets/a8237aee-d04b-49ec-b908-14cdbab8d4ef" alt="Descripción" width="500">

Algunos fabricantes pueden usar otros colores. Si sus motores no tienen los cables codificados por colores, puede utilizar un multímetro en modo continuidad para detectar los dos cables de una misma bobina, o puedes utilizar el identificador de bobinas que hay en la PCB de terminación del kit de conexión. 
Recuerde que puede invertir el sentido de giro de cada motor de forma individual, modificando el archivo de configuración.  

**⚠️ Ajuste los tornillos laterales de los conectores utilizando un destornillador pequeño. Esto evitará que durante el uso se desconecten accidentalmente, generando picos de corriente que pueden dañar los controladores.**

**⚠️ Una conexión incorrecta de los motores o un falso contacto en cualquier parte del cable puede causar un mal funcionamiento o daño permanente en los controladores. Asegúrese de realizar una conexión adecuada y estable antes de encender el controlador.**
