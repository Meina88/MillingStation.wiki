El panel frontal le permite controles básicos del durante el uso de su máquina:

<img src="https://github.com/user-attachments/assets/4d6956fe-7b6b-4584-9003-2d282ab5dc41" alt="Descripción" width="800">

##  Encendido 🔴🟢

Habilite la alimentación general desde el interuptor principal situado en la zona de conectores.

Utilice el interruptor frontal para encender su MillingStation. Espere 5 segundos para que se inicie el firmware, luego abra FluidNC para operar su máquina. 
Vuelva a presionar este botón para apagar su MillingStation en cualquier momento. Esto dejará a su MillingStation en modo de suspensión con un consumo menor a 0.8 W. Si desea apagar la estación por completo deshailite la alimentación general desde el interruptor situado en la zona de conectores. Si desea que su MillingStation se ponga automáaticamente en modo de suspensión después de ejecutar un mecanizado, revise esta sección.    

## Anillo LED indicador de estado 🚦

MillingStation está equipada con un anillo LED que permite comunicar visualmente el estado de funcionamiento de su máquina:  

* **⚪ Loading (patrón giratorio blanco):** se muestra al encender su MillingStation. Espere unos segundos mientas se carga el firmware.
* **🔵 Idle (patrón respiratorio azul):** la máquina está disponible para ejecutar un trabajo.   
* **🟢 Run (patrón giratorio verde):** la máquina está ejecutando un mecanizado.   
* **🟢 Hold (patrón intermitente verde):**  el usuario pausó el mecanizado con la tecla ⏸ o mediante el ícono ⏸ de FluidNC. Presione la tecla ▶️ o el icono ▶️ en FluidNC para reanudar el mecanizado.   
* **🔴 Alarm (patrón intermitente rojo + alarma sonora):** se activó una alarma, o el usuario presionó la tecla ⏹️ para detener de emergencia el mecanizado. Las alarmas más comunes suelen indicar colisiones de final de carrera. Sin embargo hay muchos motivos por los cuales se pueden desatar las alarmas. Revise esta sección para más detalles.    

<img src="https://github.com/user-attachments/assets/2b801c9c-bd39-4f7b-83ff-2534eb98bbb6" alt="Descripción" width="800">

##  Display 🔤

La pantalla frontal muestra diferentes parámetros de funcionamiento como coordenadas, estado de los interruptores o porcentaje de avance del mecanizado, aunque todos estos parámetros los podrá corroborar en FluidNC en su dspositivo movil. Sin embargo es muy útil para visualizar las solicitudas de conexión de FluidNC, principalmente durante la configuración inicial de la red.

<img src="https://github.com/user-attachments/assets/f0cf4b2c-43e7-4046-9a52-825954bb8942" alt="Descripción" width="800">

## Reanudar ▶️ Pausa ⏸ Stop⏹️

* ### ▶️ _Reanudar_ 
Reanuda un trabajo previamete pausado por el usuario, por el comando M0, o por la apertura de la puerta de seguridad. 

* ### ⏸ _Pausa_ 
Pausa la ejecución de un mecanizado. Si está en movimiento, el cabezal desacelera hasta detenerse y luego queda inmovilizado hasta el usuario presione Reanudar ▶️. Sólo podrá ejecutar una pausa en los estado `Idle`, `Run` o `Jog`.  

**⚠️ Pausar el mecanizado, no detendrá el husillo ni el refrigerante. Sólo detendrá el movimiento. Si está usando un cabezal láser, sí lo apagará**

* ### ⏹️ _Stop_ 
Realiza una parada brusca, lo que hace que todo movimiento cese inmediatamente sin desaceleración, lo que puede provocar una posible pérdida de la posición. Detiene el husillo si `off_on_alarm` es verdadero en el archivo de configuración en la sección de del husillo. Entra en un estado de alarma crítica, del que solo se puede salir mediante un reinicio del firmware.

<img src="https://github.com/user-attachments/assets/df1d344f-32ce-4fc0-a4f6-bedb4314ff7a" alt="Descripción" width="800">

## Relay y LED de estado 🔌
Presione el interruptor para activar o desactivar el relay que controla la carga externa. Un LED blanco situado al lado del interruptor le indicará el estado del relay. 

Solo puede operar el relay con este interruptor en el estado `idle`. Esto es útil si tiene conectado al relay una aspiradora de polvo o algún accesorio que deba utilizar con frecuencia entre cada mecanizado.

El relay también puede ser controlado por el código de fabricación, mediante los códigos auxiliares `M` de su Gcode. No podrá apagar el relay con el interruptor si fue activado por el código. Solo se podrá apagar con `M9` en sus líneas de código.

<img src="https://github.com/user-attachments/assets/c000968e-7879-4d8d-aac4-5b7518968c11" alt="Descripción" width="800">

##  Macro 🛠️
De forma predeterminada este botón no tiene ninguna función asignada. Pero puede asignarle la mayoría de los comandos de GCode y FluidNC, incluida la ejecución de un archivo desde la tarjeta SD. Si tiene más de un comando, sepárelos con un ampersand `&`.

**⚠️ El uso de `&` para dividir una línea en varios comandos de GCode solo funciona para líneas de inicio; no es una función general de GCode.**

Las macros también se pueden definir por separado en la interfaz web , los colgantes y los remitentes de códigos G. Consulta la documentación sobre estos para obtener ayuda al respecto.

<img src="https://github.com/user-attachments/assets/96f21685-b630-4d1b-90b4-29449eba4223" alt="Descripción" width="800">

