## Aspectos generales 📌

_MillingStation_ funciona con la versión oficial de _FluidNC_, disponible en su [repositorio oficial](https://github.com/bdring/FluidNC).  

Para facilitar la actualización, en el [repositorio](https://github.com/Meina88/MillingStation/tree/main) de _MillingStation_ encontrarás los archivos de actualización:  

- **`firmware.bin`** (firmware compilado)  
- **`index.html.gz`** (interfaz web comprimida)  

**📌 Cada nueva versión de _FluidNC_ es probada en _MillingStation_ antes de cargarla a nuestro repositorio.**     

**💡¿¿Qué diferencia hay entre _firmware.bin_ y _index.html.gz_??**  

### 🔹 `firmware.bin` (Archivo Binario Compilado)  

Es el **cerebro del sistema**, ya que contiene todas las instrucciones que el microcontrolador ejecutará. Entre sus funciones principales se incluyen:  

✔️ Interpretar y procesar **comandos G-code**  
✔️ Controlar **motores paso a paso** y otros periféricos  
✔️ Gestionar la **comunicación con la interfaz web** (`index.html.gz`)  

### 🔹 `index.html.gz` (Interfaz Web Comprimida)  

Este archivo comprimido en **Gzip (.gz)** contiene la interfaz web de **FluidNC**, es decir, la pantalla que ves en tus dispositivos al controlar la máquina.  

✔️ Permite **operar la CNC** desde una **interfaz gráfica**  
✔️ No requiere **programas adicionales**  

📌 **Actualizaciones:**  
La mayoría de las veces solo es necesario actualizar **`firmware.bin`**. Sin embargo, revisa la **sección de noticias** para conocer si una nueva versión afecta solo al firmware o también a la interfaz web.  

## Actualización _Over the Air_

Si usted estableció una conexión WiFi y tiene la interfaz web en funcionamiento, puede actualizar el firmware a través de la pestaña _FluidNC_, sin la necesidad de establecer una conexión USB. Actualizar el firmware no sobrescribirá su archivo de configuración. Haga clic en el ícono de la nube amarilla y cargue la versión más actualizada del `firmware.bin` que podrá encontrar en el [repositorio](https://github.com/Meina88/MillingStation/tree/main).
Si la actualización afecta también a la interfaz web, deberá cargar también el archivo `index.html.gz` desde el repositorio haciendo clic en el ícono de la carpeta verde.

![ota_icon](https://github.com/user-attachments/assets/35197249-8697-4f88-ad4c-721421f4a629)
