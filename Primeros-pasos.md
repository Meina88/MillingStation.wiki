# Configuración de WiFi

Episodio X de YouTube

MillingStation se envía con la versión más reciente de FluidNC instalada y con un archivo de configuración que usted deberá editar para adaptar los parámetros a su máquina. Si usted desea instalar nuevamente FluidNC o instalar su propia versión de FluidNC, siga los pasos detallados [aquí](http://wiki.fluidnc.com/en/features/wifi-quick-start). De lo contrario siga las siguientes instrucciones: 
 
FluidNC, tiene la capacidad de conectarse a una red WiFi de dos formas:

  * Modo Punto de Acceso (AP - Access Point)
En este modo, MillingStation crea su propia red WiFi, permitiendo que otros dispositivos (como tu celular o PC) se conecten directamente a él. No necesita un router externo, pero esta conexión no tendrá acceso a Internet. Es útil para configurar el sistema o en casos donde no haya una red disponible. Sin embargo, este modo tiene menor rendimiento y estabilidad, por lo que no es recomendable para uso continuo.
  * Modo Estación (STA - Station Mode)
Aquí, MillingStation se conecta a una red WiFi existente (como la de tu casa o taller) a través de un router. En este caso, puedes acceder a FluidNC desde cualquier dispositivo conectado a esa red. Este modo ofrece mejor estabilidad y rendimiento, por lo que se recomienda usarlo siempre que sea posible.

📌 Recomendación:
Usa el modo Estación (STA) para una mejor experiencia. Solo usa el modo Punto de Acceso (AP) si necesitas configurar tu MillingStation y no tienes una red WiFi disponible. Dado que el código de mecanizado se ejecuta desde la memoria local de la tarjeta microSD, dentro de tu MillingStation, el rendimiento del sistema no se ve afectado por la estabilidad o calidad de la conexión WiFi, asegurando una ejecución ininterrumpida y confiable de tu código de fabricación.

# Archivo de configuración
Episodio X de YouTube  
Una de las mejores cualidades de MillingStation es que, en conjunto con FluidNC, permiten una gran flexibilidad para adaptarse a cualquier tipo de máquina. Para lograr una configuración adecuada para cada máquina se utiliza un archivo con extensión .yaml. Este archivo debes cargarlo en la memoria de tu MillingStation, pero antes necesitas modificarlo para las necesidades de tu aplicación. La mayoría de los parámetros de este archivo están relacionadas con el hardware interno de MillingStation y no necesitas modificarlos. Pero algunos deben ser editados para especificar qué husillo tiene su máquina, qué función asignarle al botón ☆, entre otras. Revise el episodio X para más detalles.

 1. Descargue el código alojado estándar del [repositorio](https://github.com/Meina88/MillingStation) de MillingStation.
 2. Ábralo con algún editor de texto. Le recomendamos VisualStudioCode para una mejor visualización
 3. Modificarlo según tus necesidades y características de tu máquina
 4. Renombra el archivo para distinguirlo de la versión anterior
 5. Carga la versión modificada a tu MillingStation
 6. En el Setup, llama al nuevo archivo de configuración
 7. Reinicia FluidNC
 8. Actualiza la página de tu navegador y verifica que se carguen los parámetros correctamente
 9. Disfruta ☺️

El archivo de configuración contiene los parámetros de funcionamiento de la mayoría de las aplicaciones CNC. Sin embargo, en algunos casos específicos deberás agregar o quitar algunas líneas del archivo. Revisa el episodio X para mayor detalle.

Una vez que tengas claro todo esto procede a conectar todos los periféricos a tu máquina y hacer las primeras pruebas. Continúa en la sección Cableado para saber cómo hacerlo.

Para tu seguridad, hay una copia del archivo de configuración original en el [repositorio](https://github.com/Meina88/MillingStation) de MillingStation. 
