# Características especiales ✨


<div align="center">
    <img src="https://github.com/user-attachments/assets/0dc6bcfa-4a8d-451c-b998-eaf9e2040ae8" alt="Descripción" width="500">
</div>

## Compatibilidad con FluidNC 🧩
FluidNC es un firmware CNC de código abierto, diseñado específicamente para el microcontrolador ESP32 que equipa a MillingStation. Este firmware es la evolución de Grbl_ESP32, incorporando mejoras significativas en rendimiento y flexibilidad. Ofrece una interfaz intuitiva y la capacidad de operar una amplia variedad de máquinas CNC. 

Su arquitectura versátil permite el control simultáneo de múltiples tipos de herramientas, como husillos, láseres y cambiadores automáticos de herramientas, adaptándose a las necesidades de cada usuario. 

Una de las principales ventajas de FluidNC es su facilidad de configuración, ya que todos los parámetros de funcionamiento se definen por única vez en un archivo de texto que se carga directamente a la memoria del controlador mediante Wi-Fi. Esto simplifica la puesta en marcha inicial y permite la creación de múltiples perfiles de configuración adaptados a diferentes aplicaciones de trabajo.

Si quiere conocer FluidNC en profundidad, visite su Wiki.

## Todo en Uno 🛠️
MillingStation es un controlador listo para conectarse a su máquina. Incluye en el mismo gabinete: una fuente de alimentación de 350W, una tarjeta controladora basada en ESP32, una segunda tarjeta con 4 controladores ADI Trinamic 5160, un panel de control con retroalimentación sonora, display, y un relay de potencia interno. Esto convierte a MillingStation en la opción más completa de controladores CNC, ahorrando tiempo de puesta en marcha y configuración. 

## Panel de control 🎛️
MillingStation está equipada con un panel de control y un display digital que le permite visualizar información básica como el estado de conexión a WiFi, coordenadas, avance del mecanizado, etc. Los parámetros más avanzados los podrá visualizar en la pantalla de su Smartphone o Tablet. Un anillo LED le permite visualizar rápidamente mediante diferentes colores dinámicos, el estado de funcionamiento de su máquina. Además de los botones ▶️, ⏸, ⏹️ y el botón de encendido, el panel frontal está equipado con las siguientes funciones adicionales:

## Control de cargas de potencia ⚡
MillingStation incluye un relé interno capaz de manejar cargas externas de hasta 10A, lo que permite controlar dispositivos como husillos de corriente continua, sistemas de aspiración de polvo, etc. Este relé puede activarse manualmente mediante un interruptor situado en el panel de control, o automáticamente a través de comandos M desde el código de fabricación. La activación de la carga externa mediante el interruptor frontal sólo está disponible en el estado “Idle”.  El conector para la carga de potencia es un conector universal IEC C14. Utilice un adaptador adecuado para el tipo de conector de su país.

## Macros ⭐ 
 El botón ★ del panel de control le permite ejecutar una función personalizada que debe definirse previamente en el archivo de configuración. De forma predeterminada, esta tecla no tiene ninguna función asignada. Esta tecla es util cuando quiere ejecutar acciones frecuentes como un Homing, Ir a cero, etc. Consulte esta sección para asignarle una función a la tecla ★.
  
## Autoapagado 📴
MillingStation puede autoapagarse después de finalizar el mecanizado, si así lo desea. Puede probar esta característica enviando `M62 P0` en la zona de comandos de FluidNC, o agregando `M62 P0` en la penúltima fila de su Gcode, antes de `M30`. Esto apagará el controlador 5 segundos después de finalizar la ejecución del código. 

## Control de cargas adicionales 🔌
MillingStation tiene el potencial de controlar hasta 6 cargas inductivas externas adicionales, con un máximo de 300 mA por línea. Esto le permite controlar pequeñas bombas de agua, luces, relays, etc, haciendo uso de los comandos M en su código de fabricación. Asigne estas salidas editando el archivo de configuración. 

## Montaje flexible 🔩
MillingStation se presenta en dos formatos. El formato vertical permite sujetar el gabinete en la pared para que no ocupe lugar en la mesa de trabajo. El formato horizontal con patas antideslizantes permite ubicar el gabinete sobre la mesa de trabajo, lo cual suele ser necesario en algunas aplicaciones.

## Confiablidad 🛡️
MillingStation ha sido diseñada para ofrecer máxima confiabilidad, incluso en entornos industriales exigentes. Su construcción incorpora una serie de características que garantizan un funcionamiento seguro y estable ante interferencias eléctricas, sobrecargas y condiciones ambientales adversas:

* Gabinete de aluminio: la estructura del controlador está fabricada en aluminio anodizado, lo que proporciona una carcasa robusta y resistente a impactos e interferencias electromagnéticas externas. Además, también actúa como un disipador térmico, asegurando que todos los componentes electrónicos operen dentro de su rango de temperatura óptimo.
* Aislamiento óptico de señales: todas las señales críticas, como las entradas de sensores y las salidas de control, están aisladas mediante optoacopladores de alto rendimiento. Esto protege los circuitos sensibles del controlador de posibles interferencias eléctricas y garantiza una operación confiable frente a ruidos generados por motores y variadores de frecuencia. Las salidas de comunicación UART y Modbus RS485 están aisladas del microcontrolador mediante aisladores capacitivos de alta velocidad. 
* Fuente de alimentación aislada: el control de servicios externos utiliza una fuente de alimentación dedicada que protege el circuito principal de fluctuaciones de voltaje ocasionada por los dispositivos electrónicos de su taller, como variadores de frecuencia y motores paso a paso. Esto asegura una entrega de energía limpia y estable para el microcontrolador principal y los controladores paso a paso.
* Sistema de ventilación con presión positiva: MillingStation incorpora ventilación dinámica forzada con presión positiva, lo que implica que el aire es filtrado antes de ingresar al gabinete. La presión positiva evita la entrada de polvo y partículas contaminantes desde el exterior, manteniendo los componentes internos limpios y prolongando su vida útil. 
* Protección contra sobretensiones y sobrecargas: MillingStation incorpora fusibles de acción rápida y protectores de voltaje que resguardan el sistema y al usuario ante picos de tensión inesperados provenientes de algún problema con su máquina. 
* Filtrado EMC: MillingStation cumple con la norma EN55035 y EN61000-3-2 lo que la hace compatible con los requisitos de seguridad exigidos por la UE. 
* Conectores industriales blindados: los conectores de comunicación utilizados en las comunicaciones con controles colgantes y variadores de frecuencia, son blindados para minimizar la captación de ruido electromagnético externo. 

Estas características hacen de MillingStation una solución robusta y confiable, ideal para entornos donde se requiere un control preciso y seguro de máquinas CNC, minimizando los riesgos de fallos eléctricos y mecánicos.
