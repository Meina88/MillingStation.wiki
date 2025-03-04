La siguiente imagen infográfica muestra un resumen de las funciones de cada periférico de conexión: 

<img src="https://github.com/user-attachments/assets/4eb3d790-24ed-4d87-bcf5-a680d1b38e5b" alt="Descripción" width="800">

**⚠️ Respete la guía de conexión para un funcionamiento óptimo de su MillingStation. Utilice únicamente los conectores provistos en el kit de conexión.**

## Interruptor general y entrada de potencia🔌 

Este conector recibe toda la energía que hará funcionar su máquina. Utilice el cable de alimentación normalizado provisto con los accesorios y asegúrese de que quede correctamete enchufado en el conector.  

  **⚠️ Asegúrese de que el tomacorrientes donde conectará su MillingStation sea seguro y tenga puesta a tierra.** 

<img src="https://github.com/user-attachments/assets/bcd4db74-5547-4745-91d9-7c0550b5867d" alt="Descripción" width="800">

## Salida de control de cargas de potencia⚡

Utilice un adaptador C14 universal para poder conectar su carga de potencia. Asegúrese de que las cargas conectadas en esta salida no sobrepasen los 12A de consumo de corriente para evitar sobrecalentamientos no deseados. Esta carga se puede controlar manualmente mediante el interruptor frontal, sólo en el estado `Idle`. También puede ser controlada mediante los comandos auxiliares M en su Gcode. Revise esta sección para saber más. 

<img src="https://github.com/user-attachments/assets/0629496f-273e-4a0a-a523-b7e39754cbeb" alt="Descripción" width="800">

## Salida de control de cargas inductivas🛠️

Utilice el conector provisto con su MillingStation para conectar hasta 6 cargas inductivas de hasta 300mA cada una. Estas cargas se alimentan con una fuente aislada de 24V. Asegúrese de utilizar componentes compatibles con estos valores de tensión y corriente. 

<img src="https://github.com/user-attachments/assets/8c4fbcfc-bdbc-4705-82f1-78853f91edf1" alt="Descripción" width="800">

## Comunicación con controles colgantes🎮 

Utilice un conector M8 para conectar pantallas externas o controles colgantes compatibles con el protocolo de comunicación UART. La alimentración provista a través de los pines es de 24V y 300mA como máximo. Se recomienda el uso de conectores y cables blindados para una mejor estabilidad de la comunicación entre los dispositivos.   

<img src="https://github.com/user-attachments/assets/824084a3-12bf-4b36-87ee-407c46ec50cd" alt="Descripción" width="800">

## Comunicación con variadores de frecuencia y módulos láser📟 

Utilice el conector modular RJ45 para conectar variadores de frecuencia, cabezales láser, o cualquier dispositivo que se pueda controlar con PWM, DAC (0-10V) o Modbus RS485. Si va a usar PWM o DAC, utilice un simple cable UTP. Si va a utilizar un protocolo de comunicación Modbus RS485 considere utilizar un cable STP. El blindaje de este tipo de cables le asegurará una conexión más segura, libre de interferencias. Utilice la PCB de terminación adjunta en el kit para facilitar la conexión a su dispositivo. Si utiliza cables blindados STP, conecte el borne Shield de la PCB de terminación a la Tierra de su dispositivo. 

  **⚠️ El apantallamiento de la conexión no está conectado a la GND de MillingStation. Las interferencias solo se pueden descargar a la Tierra de su variador de frecuencia** 

<img src="https://github.com/user-attachments/assets/d9dc80bd-b4db-4a09-8718-f2f0b44225ae" alt="Descripción" width="800">

## Entradas de señales digitales🎛️

MillingStation tiene 4 entradas digitales para la conexión de sensores externos. De forma predeterminada, la asignación de salidas es la siguiente:

| ⬛0V | 🟥24V |  🟢X  | ⬛0V | 🟥24V |   🟢Y   |
|-----|-----|-----|-----|-----|-----------------|
| ⬛**0V** | 🟥**24V** |  🟢**Z**  | ⬛**0V** | 🟥**24V** | 🟢**SONDA** |

Esto permite conectar los interruptores de final de carrera para 3 ejes y una sonda de calibración. Cada conector provee un pin de alimentación de 24V (máximo 300mA) para la alimentación de interruptores o sondas activos. 

<img src="https://github.com/user-attachments/assets/51f05021-e191-4796-8a15-0653f11ca631" alt="Descripción" width="800">

Si desea asignar otras funciones a cada entrada, consulte esta sección.

## MicroSD💾

MillingStation incluye una memoria MicroSD para alojar los códigos de fabricación y otros archivos para el funcionamiento de FluidNC. Asegúrese de utilizar siempre tarjetas SD de 8, 16 o 32 GB, ya que las memorias de mayor capacidad no permiten el formato FAT32 de manera nativa, lo cual reduce la compatibilidad con el ESP32 y podría generar problemas en la lectura y escritura de datos.

<img src="https://github.com/user-attachments/assets/8ae4b0f3-1040-41fa-a8ab-c6307eecee01" alt="Descripción" width="800">

## Modo programación (BOOT)👨‍💻

Si durante la carga de un nuevo firmware ve  `Connecting .....___.....____.....` durante mucho tiempo, presionar BOOT soluciona el problema. En la mayoría de los casos el firmware se cargará de forma directa.

<img src="https://github.com/user-attachments/assets/0a61bb92-88af-464d-b028-6f231d45bd43" alt="Descripción" width="800">

## Reset🔄

Presione este botón para resetear el microcontrolador principal de su MillingStation. Esto se verá reflejado en el display frontal a los 5 segundos de presionarlo.

<img src="https://github.com/user-attachments/assets/70a4242e-bde6-4c01-9647-2ac247dacaac" alt="Descripción" width="800">

##  USB-Cable🔗

Ya sea que desee controlar su MillingStation con algún remitente de Gcode más antiguo, o cargar un nuevo firmware, utilice un cable USB-C de datos, de buena calidad. 

<img src="https://github.com/user-attachments/assets/3332c1d4-1f65-4f6b-aa5a-c95b1756d1aa" alt="Descripción" width="800">

## Salidas de control de motores paso a paso🌀

MillingStation está equipada con controladores ADI Trinamic 5160 para motores bipolares (4 cables). Para conectar los motores a cada conector, primero debe instalar los enchufes provistos en el kit de conexión, en cada cable de cada motor. 

<img src="https://github.com/user-attachments/assets/ade189a2-5e71-4dbf-8525-529b9e8a867e" alt="Descripción" width="800">

La mayoría de los motores tienen una codificación de colores para identificar los cables de cada bobina:

| Bobina | Cable A | Cable B |
|--------|--------|--------|
| 1      | **Rojo** | **Azul** |
| 2      | **Verde** | **Negro** |

Busque estos colores en los cables que salen de su motor. A menudo se conectan a cables de extensión con otra configuración de color. 

<img src="https://github.com/user-attachments/assets/a8237aee-d04b-49ec-b908-14cdbab8d4ef" alt="Descripción" width="500">

Algunos fabricantes pueden usar otros colores. Si sus motores no tienen los cables codificados por colores, puede utilizar un multímetro en modo continuidad para detectar los dos cables de una misma bobina, o puedes utilizar el identificador de bobinas que hay en la PCB de terminación del kit de conexión. 
Recuerde que puede invertir el sentido de giro de cada motor de forma individual, modificando el archivo de configuración.  

**⚠️ Ajuste los tornillos laterales de los conectores utilizando un destornillador pequeño. Esto evitará que durante el uso se desconecten accidentalmente, generando picos de corriente que pueden dañar los controladores.**

**⚠️ Una conexión incorrecta de los motores o un falso contacto en cualquier parte del cable puede causar un mal funcionamiento o daño permanente en los controladores. Asegúrese de realizar una conexión adecuada y estable antes de encender el controlador.**
