# Configuración de WiFi
MillingStation se envía con la versión más reciente de FluidNC instalada y con un archivo de configuración que usted deberá editar para adaptar los parámetros a su máquina. Si usted desea instalar nuevamente FluiNC o instalar su propia versión de FluidNC, siga los pasos detallados aquí. De lo contrario siga los siguientes pasos. Primero deberás crear una conexión WiFi:  
FluidNC, ya instalado en su MillingStation, tiene la capacidad de conectarse a una red WiFi de dos formas:
> * Modo Punto de Acceso (AP - Access Point)
> En este modo, el MillingStation crea su propia red WiFi, permitiendo que otros dispositivos (como tu celular o PC) se conecten directamente a él. No necesita un router externo, pero esta conexión no tendrá acceso a Internet. Es útil para configurar el sistema o en casos donde no haya una red disponible. Sin embargo, este modo tiene menor rendimiento y estabilidad, por lo que no es recomendable para uso continuo.
> * Modo Estación (STA - Station Mode)
> Aquí, el ESP32 se conecta a una red WiFi existente (como la de tu casa o taller) a través de un router. En este caso, puedes acceder a FluidNC desde cualquier dispositivo conectado a esa red. Este modo ofrece mejor estabilidad y rendimiento, por lo que se recomienda usarlo siempre que sea posible.

📌 Recomendación:
Usa el modo Estación (STA) para una mejor experiencia. Solo usa el modo Punto de Acceso (AP) si necesitas configurar tu MillingStation y no tienes una red WiFi disponible. Dado que el código de mecanizado se ejecuta desde la memoria local de la tarjeta microSD, dentro de tu MillingStation, el rendimiento del sistema no se ve afectado por la estabilidad o calidad de la conexión WiFi, asegurando una ejecución ininterrumpida y confiable de tu código de fabricación.

# Conexión de motores paso a paso
