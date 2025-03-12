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
