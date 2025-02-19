# Todo en Uno
MillingStation es un controlador listo para conectarse a su máquina. Incluye en el mismo gabinete: una fuente de alimentación de 350W, controlador basado en ESP32, 4 controladores ADI Trinamic 5160, un panel de control con retroalimentación sonora, display, y un relay de potencia interno. 

# Panel de control
MillingStation está equipada con un panel de control y un display digital que le permite visualizar información básica como el estado de conexión a WiFi, coordenadas, avance del mecanizado, etc. Los parámetros más avanzados los podrá visualizar en la pantalla de su Smartphone o Tablet. Un anillo LED le permite visualizar rápidamente mediante diferentes colores dinámicos, el estado de funcionamiento de su máquina. Además de los botones Start, Hold, y Stop, el gabinete está equipado con tres botones adicionales. El botón de encendido/apagado XX, el botón XX que le permite encender y apagar la carga externa conectada al relay. El botón XX del panel de control le permite ejecutar una función personalizada que debe definirse previamente en el archivo de configuración. De forma predeterminada, esta tecla no tiene ninguna función asignada. Consulte esta sección para asignarle una función a la tecla XX.
  
# Autoapagado
MillingStation puede autoapagarse después de finalizar el mecanizado, si así lo desea. Simplemente agregue en la penúltima línea de su código la palabra “M62 P0”. Esto apagará el controlador 5 segundos después de finalizar la ejecución del código. 

# Control de cargas de potencia
MillingStation incluye un relé interno capaz de manejar cargas externas de hasta 15A, lo que permite controlar dispositivos como husillos de corriente continua, sistemas de aspiración de polvo, etc. Este relé puede activarse manualmente mediante un interruptor situado en el panel de control, o automáticamente a través de comandos M desde el código de fabricación. La activación de la carga externa mediante el interruptor frontal sólo está disponible en el estado “Idle”.  El conector para la carga de potencia es un conector IEC C14. Utilice un adaptador adecuado para el tipo de conector de su país.
 
Control de cargas adicionales
MillingStation tiene el potencial de controlar hasta 6 cargas inductivas externas adicionales, con un máximo de 300 mA por línea. Esto le permite controlar pequeñas bombas de agua, luces, relays, etc, haciendo uso de los comandos M en su código de fabricación. Asigne estas salidas editando el archivo de configuración. 

Compatibilidad con FluidNC 
Una de las principales ventajas de FluidNC es su facilidad de configuración, ya que todos los parámetros de funcionamiento se definen por única vez en un archivo de texto que se carga directamente a la memoria del controlador mediante Wi-Fi. Esto simplifica la puesta en marcha inicial y permite la creación de múltiples perfiles de configuración adaptados a diferentes aplicaciones de trabajo.
