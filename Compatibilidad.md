
![170c403f-e2eb-4b21-b843-d9579edb7247](https://github.com/user-attachments/assets/63f08481-a1f6-48e8-bda3-90ebafa83fcb)

MillingStation ha sido diseñado para ofrecer una alta compatibilidad con una amplia gama de sistemas CNC, periféricos y entornos de fabricación digital, lo que permite su integración sencilla en diferentes configuraciones y aplicaciones.

# Compatibilidad con múltiples tipos de máquinas CNC:
MillingStation se adapta a diferentes configuraciones de routers CNC, incluyendo máquinas de tres ejes con disposición XYZ o XYYZ, y motores paso a paso bipolares. La corriente RMS de los controladores TrinamicTMC5160 es de 3.1A, y la corriente pico de 4.4A. lo que permite su uso en aplicaciones de carpintería, grabado láser, corte de plásticos, textil, metales blandos y más.
# Múltiples cabezales y husillos:
MillingStation permite el control de variadores de frecuencia mediante PWM 0-5V, DAC 0-10V o mediante estándares de comunicación RS485. Además, permite el control de cabezales láser para corte y grabado de alta resolución, mediante el uso de PWM. 
# Compatibilidad con softwares CAD/CAM
Es totalmente compatible con cualquier programa que genere archivos G-code. Sólo asegúrese de utilizar un post procesador basado en GRBL. 
# Conectividad inalámbrica: 
MillingStation le permite operar su máquina directamente desde su smartphone, Tablet, PC o MAC mediante Wifi. No necesita tener acceso internet para operar sus máquinas, solo deberá configurar un Access Point por única vez. Esto le permite mantener alejados sus valiosos dispositivos electrónicos del polvo de mecanizado.  MillingStation aloja el código de fabricación en una memoria microSD y lee el código desde ahí, por lo que, si se pierde la conectividad durante el mecanizado, seguirá operando normalmente hasta finalizar el mecanizado. Siempre podrá pausar, reanudar y abortar el mecanizado desde los interruptores frontales de la MillingStation. Si desea utilizar remitentes de código G que requieren conexión por USB también podrá hacerlo, utilizando un cable USB tipo C con capacidad de transferencia de datos.
# Alimentación flexible y segura:
MillingStation funciona con una alimentación estándar de 220V AC o 110V AC, proporcionando compatibilidad con una amplia gama de componentes industriales.
# Configuración adaptable:
Gracias a su sistema de configuración por software, MillingStation permite al usuario personalizar fácilmente parámetros como velocidades, aceleraciones, asignación de pines y funciones especiales, garantizando la compatibilidad con diversas aplicaciones y necesidades específicas.
# Interfaz flexible para periféricos
MillingStation admite una variedad de dispositivos externos, incluyendo:

> 1. Sensores de final de carrera: La mayoría de las máquinas CNC tienen sensores en los extremos de sus recorridos para evitar que los cabezales colisionen al llegar al final de sus límites físicos. MillingStation es compatible con sensores mecánicos, y con sensores activos, que necesitan una alimentación externa, tales como los inductivos, capacitivos o magnéticos. MillingStation cuenta con una fuente aislada de 24V dedicada para la alimentación de cargas externas. La mayoría de los sensores activos pueden alimentarse con 24V.

> 2. Sondas de palpado: De eje Z y multidireccionales para tareas de calibración previas al mecanizado. También admite sondas activas, que se puedan alimentar con 24V.

> 3. Controles colgantes UART: la forma más común de operar tu MillingStation es de forma inalámbrica mediante tu laptop, PC, MAC, smartphone o Tablet, a través de FluidNC. Sin embargo, también puedes usar controles colgantes de conectividad alámbrica basados en módulos de comunicación UART. Si vas a usar uno de estos controles, ten en cuenta que el pin de alimentación del conector es de 24V. Si tu controlador trabaja con 12V, 5V o 3.3V, debe estar equipado con una fuente StepDown para lograr la compatibilidad. Utiliza el conector M8 incluido entre los accesorios de tu MillingStation. También considera utilizar cable de par trenzado y apantallado. Recuerda que las máquinas CNC generan mucha interferencia y esto puede afectar negativamente a las comunicaciones por cable de alta velocidad.    

> 4. Control de cargas externas: MillingStation es capaz de controlar una carga de potencia mediante un robusto relay interno. Esta carga la puedes controlar con la señal M3, M4, M7 o M8. Si no entiendes de esto, no te preocupes. Te ayudaremos con la mejor configuración.  De forma independiente, la carga de potencia también se puede controlar mediante la tecla XX situada en el panel frontal. Esto es útil cuando quieres conectar una aspiradora de polvo, por ejemplo. Entonces luego del mecanizado, puedes encenderla desde esa tecla y limpiar la zona de trabajo. Asegúrate de que las cargas no superen los 15A de corriente de trabajo. Nota: Solo puedes encender esta carga mediante el interruptor frontal en estado “Disponible”, es decir con el anillo LED en color azul.

> 5. Salidas de control adicionales: MillingStation cuenta con 6 salidas de control que permiten la operación de 6 cargas adicionales. Puedes controlar cargas inductivas como pequeños motores, luces, relays, etc. En el archivo de configuración decides cómo se activarán estas señales, si es que las necesitas. Asegúrate que cada carga no supere los 300mA de corriente. Además, si decides activar varias cargas al mismo tiempo asegúrate de que la suma de las cargas no sobrepase los 300mA. Por ejemplo, si decides activar 6 relays al mismo tiempo, cada bobina de relay puede consumir un máximo de 50mA. La mayoría de las bobinas de relay operadas con 24V, necesitan menos de 20mA. Si sobrepasas esta capacidad, la fuente entra en modo de protección, dejando temporalmente sin alimentación todas las cargas.



