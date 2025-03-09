## Aspectos generales 📌

En esta sección encontrarás información sobre la instalación de _FluidNC_ en _MillingStation_. Explicaremos cómo conectar el dispositivo a una computadora mediante USB-C, y solución a posibles problemas. También abordaremos la configuración de la conexión WiFi,

## Instalación de FluidNC

_MillingStation_ se envía con una versión actualizada de _FluidNC_. Si desea instalar otra versión deberá establecer una conexión a una computadora mediante un cable USB-C de datos. Si al conectar el cable su computadora no reconoce la unidad, revise lo siguiente:

✔️Está usando un cable adecuado?

Algunos cables USB-C solo tienen la capacidad de transmitir energía pero no datos. Asegúrese de que el cable esté en buen estado y sea de buena calidad.

✔️ Están instalados los controladores USB?..

Algunas computadoras instalan automáticamente los controladores de puerto serie al conectarlo. Si no lo detecta en su administrador de dispositivos, instale usted mismo los controladores desde este [enlace](https://www.silabs.com/developer-tools/usb-to-uart-bridge-vcp-drivers?tab=downloads).

Una vez que su computadora detecte a _MillingStation_ siga los pasos detallados [aquí](http://wiki.fluidnc.com/en/installation), para instalar _FluidNC_.

✔️ Si durante la instalación ve un mensaje similar a `Connecting .....___.` y se agota el tiempo, es posible que necesite presionar el botón BOOT durante la instalación. Utilice un objeto con punta para presionar BOOT. Este botón se encuentra bajo relieve para evitar presionarlo accidentalmente durante la operación normal de la máquina.  

<img src="https://github.com/user-attachments/assets/b0d41b15-f525-4b01-ad23-ce5bf298d03d" alt="Descripción" width="800">

### Configuración de WiFi 📶

Para conectar por primera vez su _MillingStation_ a una Red WiFi, deberá establecer una conexión a una computadora mediante un cable USB-C de datos. Si al conectar el cable su PC no reconoce la unidad, revise lo siguiente:

   **✔️Está usando un cable adecuado?**

Algunos cables USB-C solo tienen la capacidad de transmitir energía pero no datos. Asegúrese de que el cable esté en buen estado y sea de buena calidad.

   **✔️ Están instalados los controladores USB?..**

Algunas computadoras instalan automáticamente los controladores de puerto serie al conectarlo. Si no lo detecta en su administrador de dispositivos, instale usted mismo los controladores desde este [enlace](https://www.silabs.com/developer-tools/usb-to-uart-bridge-vcp-drivers?tab=downloads).  

Una vez que su computadora detecte a _MillingStation_ siga los pasos detallados [aquí](http://wiki.fluidnc.com/en/features/wifi-quick-start), para establecer su primera conexión a WiFi.    

## Recomendación ✍️

[_FluidNC_](http://wiki.fluidnc.com/), tiene la capacidad de conectarse a una red WiFi de dos formas:

  * 🌐 Modo Punto de Acceso (AP - Access Point)
En este modo, _MillingStation_ crea su propia red WiFi, permitiendo que otros dispositivos (como tu celular o PC) se conecten directamente a él. No necesita un router externo, pero esta conexión no tendrá acceso a Internet. Es útil para configurar el sistema o en casos donde no haya una red disponible. Sin embargo, este modo tiene menor rendimiento y estabilidad, por lo que no es recomendable para uso continuo.
  * 📡 Modo Estación (STA - Station Mode)
Aquí, _MillingStation_ se conecta a una red WiFi existente (como la de tu casa o taller) a través de un router. En este caso, puedes acceder a [_FluidNC_](http://wiki.fluidnc.com/) desde cualquier dispositivo conectado a esa red. Este modo ofrece mejor estabilidad y rendimiento, por lo que se recomienda usarlo siempre que sea posible.

**Usa siempre el Modo Estación (STA) para una mejor experiencia. El Modo Punto de Acceso (AP) debe utilizarse solo en situaciones específicas, como la configuración inicial sin acceso a una red WiFi.**


