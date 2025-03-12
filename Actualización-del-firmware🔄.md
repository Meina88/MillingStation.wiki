## Aspectos generales 📌

_MillingStation_ funciona con la versión oficial de _FluidNC_ que podrá encontrar en este [repositorio](https://github.com/bdring/FluidNC). Sin embargo, para facilitar la actualización usted podrá encontrar los archivos de actualización _firmware.bin_ y _index.html.gz_ en el [repositorio](https://github.com/Meina88/MillingStation/tree/main) de MillingStation. 

**📌 Cada nueva versión de _FluidNC_ es probada en _MillingStation_ antes de cargarla a nuestro [repositorio](https://github.com/Meina88/MillingStation/tree/main).**     

**💡¿¿Qué diferencia hay entre _firmware.bin_ y _index.html.gz_??**  

🔹 _firmware.bin_ (archivo binario compilado)  

Es el cerebro del sistema, ya que contiene todas las instrucciones que el microcontrolador ejecutará, como:  

✔️ Interpretar y procesar comandos G-code  
✔️ Controlar motores paso a paso y otros periféricos  
✔️ Administrar la comunicación con la interfaz web (index.html.gz)  

🔹 _index.html.gz_ (Interfaz Web Comprimida)   

Es un archivo comprimido en Gzip (.gz) que contiene la interfaz web de FluidNC, es decir, lo que ves en la pantalla de tus dispositivos, al controlar tu máquina. Permite controlar la máquina CNC desde una interfaz gráfica sin necesidad de programas adicionales.

La mayoría de las veces solo se requiere actualizar el _firmware.bin_. Sin embargo esté atento la sección de noticias. Allí se comunican las mejoras de las nuevas versiones y si se afecta solo al firmware, o también a la interfaz. 

## Actualización _Over The Air_

Si usted estableció una conexión WiFi y tiene la interfaz web en funcionamiento, puede actualizar el firmware a través de la pestaña FluidNC, sin la necesidad de establecer una conexión USB. Actualizar el firmware no sobrescribirá su archivo de configuración. Haga clic en el ícono de la nube amarilla y cargue la versión más actualizada del `.bin` que podrá encontrar en el [repositorio](https://github.com/Meina88/MillingStation/tree/main) de _MillingStation_ bajo el nombre _firmware.bin_

![ota_icon](https://github.com/user-attachments/assets/3f6824ef-76e3-482c-9532-25a0dc193b2c)


Si la actualización afecta también a la interfaz web, deberá cargar también el archivo `index.html.gz` desde el repositorio haciendo clic en el ícono de la carpeta verde en la imagen de arriba.


![webui_local_files2](https://github.com/user-attachments/assets/b18d23bb-0030-49aa-ba87-d808753026e1)

