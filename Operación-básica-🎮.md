## Aspectos generales 📌

En esta sección estudiaremos las funciones básicas del panel frontal, que le permitirán ejecutar los controles básicos durante el uso de su máquina:

<img src="https://github.com/user-attachments/assets/4d6956fe-7b6b-4584-9003-2d282ab5dc41" alt="Descripción" width="800">

##  Encendido 🔴🟢

* Habilite la alimentación general desde el interruptor principal ubicado en la zona de conectores.
* Use el interruptor frontal para encender su _MillingStation_.
* Espere 5 segundos hasta que el firmware se inicie, luego abra _FluidNC_ para operar su máquina.
* Para apagar _MillingStation_, vuelva a presionar el botón. Esto la pondrá en modo de suspensión, con un consumo menor a 0.8 W.
* Si desea apagarla completamente, deshabilite la alimentación general desde el interruptor en la zona de conectores.
* Para configurar un apagado automático tras finalizar un mecanizado, revisa esta [sección](https://github.com/Meina88/MillingStation/wiki/Archivo-de-configuraci%C3%B3n#autoapagado).

## Anillo LED indicador de estado 🚦

_MillingStation_ incorpora un anillo LED que indica visualmente el estado de la máquina:

⚪ Cargando... (patrón giratorio blanco): la máquina está encendiendo y cargando el firmware. Espera unos segundos.  
🔵 Inactiva (patrón de respiración azul): lista para ejecutar un trabajo.  
🟢 En ejecución (patrón giratorio verde): la máquina está ejecutando un mecanizado.  
🟢 En pausa (patrón intermitente verde): el mecanizado fue pausado mediante la tecla ⏸ o desde _FluidNC_. Presione ▶️ para reanudar.  
🔴 Alarma (parpadeo rojo + alarma sonora): se activó una alarma o se presionó la tecla ⏹️ para detener de emergencia. Consulte esta [sección](http://wiki.fluidnc.com/en/support/alarm_and_error_codes) para más detalles.   

<img src="https://github.com/user-attachments/assets/2b801c9c-bd39-4f7b-83ff-2534eb98bbb6" alt="Descripción" width="800">

##  Pantalla frontal 🔤

La pantalla muestra parámetros clave como coordenadas, estado de interruptores y porcentaje de avance del mecanizado. Estos datos también pueden visualizarse en _FluidNC_ desde un dispositivo móvil.

Durante la configuración inicial de la red, la pantalla facilita la gestión de las solicitudes de conexión de _FluidNC_.

<img src="https://github.com/user-attachments/assets/f0cf4b2c-43e7-4046-9a52-825954bb8942" alt="Descripción" width="800">

## Reanudar ▶️ Pausa ⏸ Stop⏹️

* ### ▶️ _Reanudar_ 
Reanuda un mecanizado pausado por el usuario, el comando `M0` o la apertura de la puerta de seguridad. 

* ### ⏸ _Pausa_ 
Pausa la ejecución del mecanizado. Si el cabezal está en movimiento, desacelera hasta detenerse y queda inmovilizado hasta que se presione Reanudar ▶️.

✔ Solo es posible pausar en los estados Idle, Run o Jog.
** ⚠️ Una pausa no detiene el husillo ni el refrigerante, solo el movimiento. En cambio, si usa un cabezal láser, sí se apagará.** 

* ### ⏹️ _Stop_ 
Detiene inmediatamente la máquina sin desaceleración, lo que puede provocar una pérdida de posición.

✔ Si `off_on_alarm = true` en el archivo de configuración, el husillo también se detendrá.  
✔ _MillingStation_ entra en un estado de alarma crítica, que solo puede restablecerse reiniciando el firmware.  

<img src="https://github.com/user-attachments/assets/df1d344f-32ce-4fc0-a4f6-bedb4314ff7a" alt="Descripción" width="800">

## Relé y LED de estado 🔌
✔ Presione el interruptor para activar o desactivar el relé que controla la carga externa.  
✔ Un LED blanco junto al interruptor indica el estado del relé.  
✔ Solo se puede operar el relé manualmente cuando la máquina está en estado inactivo (Idle).  
✔ También puede controlar el relé desde el G-code mediante los comandos `M3`, `M4`, `M7` o `M8`, editando el archivo de configuración.   
**⚠️ Si el relé fue activado por código, no podrá apagarse manualmente. Solo podrá desactivarse con el comando `M9`.**  
**⚠️ Si el relé fue activado manualmente, no podrá apagarse con `M9`. Solo podrá desactivarse manualmente.**   

<img src="https://github.com/user-attachments/assets/c000968e-7879-4d8d-aac4-5b7518968c11" alt="Descripción" width="800">

##  Macro 🛠️
Por defecto, este botón no tiene ninguna función asignada. Sin embargo, puede configurarlo para ejecutar comandos de G-Code o _FluidNC_, incluyendo la ejecución de archivos desde la tarjeta SD.

✔ Si necesitas más de un comando, sepárelos con un ampersand `&`.  
✔ Las macros también pueden definirse en la interfaz web, controles colgantes o remitentes de código G. Consulta la documentación para más detalles.  
**⚠️ El uso de `&` solo es válido en líneas de inicio y no es una función general de G-Code.**  

<img src="https://github.com/user-attachments/assets/96f21685-b630-4d1b-90b4-29449eba4223" alt="Descripción" width="800">

