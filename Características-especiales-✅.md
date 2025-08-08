## Aspectos generales 📌

_MillingStation_ está diseñada para funcionar con [FluidNC](http://wiki.fluidnc.com/), un firmware de código abierto desarrollado específicamente para el microcontrolador ESP32 que la equipa. Esta integración le proporciona flexibilidad y compatibilidad con una amplia gama de máquinas CNC.

<div align="center">
      <img src="https://github.com/user-attachments/assets/6692e148-ceb0-46d1-9682-c40fbd59802d" alt="Proyecto sin título (4)" width="60%">
</div>

Algunas características especiales de _MillingStation_ son:

## Todo en Uno 🛠️
_MillingStation_ es un controlador listo para conectarse a su máquina. Incluye en un mismo gabinete una fuente de alimentación de 350W, una tarjeta controladora basada en ESP32, una segunda tarjeta con cuatro controladores ADI Trinamic 5160, un panel de control con retroalimentación sonora, un display y un relé de potencia interno.

## Panel de control 🎛️
_MillingStation_ cuenta con un panel de control y un display digital que permite visualizar información esencial como el estado de conexión a WiFi, coordenadas y el avance del mecanizado. Los parámetros más avanzados los podrá visualizar en la pantalla de su smartphone o tablet. Un anillo LED le permite visualizar rápidamente mediante diferentes colores dinámicos, el estado de funcionamiento de su máquina. Además de los botones ▶️, ⏸, ⏹️ y el botón de encendido, el panel frontal está equipado con las siguientes funciones adicionales:

## Control de cargas de potencia ⚡
_MillingStation_ incluye un relé interno diseñado para manejar cargas externas de hasta 10A, lo que permite controlar dispositivos como husillos de corriente continua, sistemas de aspiración de polvo, etc. Este relé puede activarse manualmente desde el interruptor situado en el panel de control o automáticamente mediante comandos M en el código de fabricación. La activación de la carga externa mediante el interruptor frontal sólo está disponible en el estado `Idle`.  El conector para la carga de potencia es un conector universal IEC C14. Utilice un adaptador adecuado para el tipo de conector de su país.

## Macros ⭐ 
 El botón ★ del panel de control le permite ejecutar una función personalizada que debe definirse previamente en el archivo de configuración. De forma predeterminada, esta tecla no tiene ninguna función asignada. Esta tecla es útil para ejecutar acciones frecuentes como un ciclo de _homing_ o mover la máquina al origen de coordenadas. Consulte esta sección para asignarle una función a la tecla ★.
  
## Autoapagado 📴
_MillingStation_ puede autoapagarse después de finalizar el mecanizado, si así lo desea. Puede probar esta característica enviando `M62 P0` en la zona de comandos de [_FluidNC_](http://wiki.fluidnc.com/), o agregando `M62 P0` en la penúltima fila de su Gcode, antes de `M30`. El controlador se apagará 5 segundos después de finalizar la ejecución del código. 

## Control de cargas adicionales 🔌
_MillingStation_ puede controlar hasta seis cargas inductivas externas de hasta 300 mA por línea. Esto le permite controlar pequeñas bombas de agua, luces o relés, haciendo uso de los comandos M o salidas digitales en su código de fabricación. Asigne estas salidas editando el archivo de configuración. 

## Montaje flexible 🔩
_MillingStation_ se presenta en dos formatos. El formato vertical permite sujetar el gabinete en la pared para que no ocupe lugar en la mesa de trabajo. El formato horizontal, con patas antideslizantes, permite colocar el gabinete sobre la mesa de trabajo, opción recomendada para ciertas aplicaciones.

## Confiablidad 🛡️
_MillingStation_ está diseñada para ofrecer máxima confiabilidad, incluso en entornos industriales exigentes. Su construcción incorpora una serie de características que garantizan un funcionamiento seguro y estable ante interferencias eléctricas, sobrecargas y condiciones ambientales adversas:

* Gabinete de aluminio: la estructura del controlador está fabricada en aluminio anodizado, lo que proporciona una carcasa robusta y resistente a impactos e interferencias electromagnéticas externas. Además, también actúa como un disipador térmico, asegurando que todos los componentes electrónicos operen dentro de su rango de temperatura óptimo.
* Aislamiento óptico de señales: todas las señales críticas, como las entradas de sensores y las salidas de control, están aisladas mediante optoacopladores de alto rendimiento. Esto protege los circuitos sensibles del controlador de posibles interferencias eléctricas y garantiza una operación confiable frente a ruidos generados por motores y variadores de frecuencia. Las salidas de comunicación UART y Modbus RS485 están aisladas del microcontrolador mediante aisladores capacitivos de alta velocidad. 
* Fuente de alimentación aislada: el control de servicios externos utiliza una fuente de alimentación dedicada que protege el circuito principal de fluctuaciones de voltaje ocasionada por los dispositivos electrónicos de su taller, como variadores de frecuencia y motores paso a paso. Esto garantiza un suministro de energía limpio y estable para el microcontrolador principal y los controladores de motores paso a paso.
* Sistema de ventilación con presión positiva: _MillingStation_ incorpora ventilación dinámica forzada con presión positiva, lo que implica que el aire se filtra antes de ingresar al gabinete. La presión positiva evita la entrada de polvo y partículas contaminantes desde el exterior, manteniendo los componentes internos limpios y prolongando su vida útil. 
* Protección contra sobretensiones y sobrecargas: _MillingStation_ incorpora fusibles de acción rápida y protectores de voltaje que resguardan el sistema y al usuario ante picos de tensión inesperados provenientes de algún problema con su máquina. 
* Filtrado EMC: Las fuentes de alimentación primaria y secundaria cumplen con las normas EN55032 y EN61000-3-2. Sin embargo, se añade un filtro EMC a la entrada del gabinete para filtrar el ruido conducido de media y alta frecuencia de dispositivos eléctricos industriales o variadores de frecuencia.
* Conectores industriales blindados: los conectores de comunicación utilizados en las comunicaciones con controles colgantes y variadores de frecuencia, son blindados para minimizar la captación de ruido electromagnético externo. 

Estas características hacen de _MillingStation_ una solución robusta y confiable, ideal para entornos donde se requiere un control preciso y seguro de máquinas CNC, minimizando los riesgos de fallos eléctricos y mecánicos.
