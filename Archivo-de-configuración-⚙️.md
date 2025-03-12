## Aspectos generales 📌

Una de las mejores cualidades de _MillingStation_ es que, en conjunto con [_FluidNC_](http://wiki.fluidnc.com/), permite una gran flexibilidad para adaptarse a cualquier tipo de máquina. Para lograr una configuración adecuada para cada máquina, se utiliza un archivo de texto con extensión `.yaml`. 

Una vez que edite el archivo de configuración a las necesidades de su aplicación, siga las instrucciones del siguiente video para cargarlo a [_FluidNC_](http://wiki.fluidnc.com/):

**Video 🎥**  

## Modificando el archivo de configuración ✏️


En la mayoría de los casos usted deberá modificar algunas líneas del archivo de configuración, como se detallará a continuación. Antes de modificar este archivo, **tenga en cuenta lo siguiente**:


> 🔸 No haga modificaciones en las líneas marcadas con 🔒. Estas funciones están directamente relacionadas con el hardware interno del controlador. Modificarlas, podría generar un mal funcionamiento de su _MillingStation_.  
> 🔸 Al editar el archivo, respete las sangrías. El formato `.yaml` utiliza sangrías con caracteres de espacio para crear una estructura de varios niveles.    
> 🔸 Las líneas que comienzan con `#` son comentarios. Se utilizan como notas para usted o para indicarle al firmware que ignore la línea. Cada comentario debe estar en su propia línea y se crean iniciando la línea con `#`. No se admiten comentarios después de un par clave-valor.  
> 🔸 Las claves no admitidas se ignorarán y se imprimirá un error al iniciar [_FluidNC_](http://wiki.fluidnc.com/) como `[MSG:ERR: Ignored key]`. Si ve esto en lo que cree que es una clave válida, probablemente tenga un problema de sangría.  
> 🔸 Agregue un espacio en blanco después de los dos puntos en la clave, como `steps_per_mm: 80`. No debe haber espacios en blanco después de los dos puntos para los parámetros de valor.  
> 🔸 No elimine la línea en blanco al final del archivo.    
> 🔸 La longitud del nombre del archivo , incluido ".yaml", no debe superar los 30 caracteres.  
> 🔸 Si quiere agregar o quitar secciones del archivo póngase en contacto con nuestro Soporte, abra una discusión en la comunidad de Discord, o investigue por su cuenta en la Wiki de [_FluidNC_](http://wiki.fluidnc.com/).    
> 🔸 [_FluidNC_](http://wiki.fluidnc.com/) tiene un [repositorio](https://github.com/bdring/fluidnc-config-files/tree/main/official) oficial con una gran cantidad de archivos de configuración para diferentes aplicaciones específicas que le pueden servir como guía para implementar algunas modificaciones a su archivo.


##  Stepping📈

Esta sección define cómo [_FluidNC_](http://wiki.fluidnc.com/) controla los motores paso a paso.   

``` 
Stepping:
  engine: I2S_STREAM🔒
  idle_ms: 250🔒
  pulse_us: 4🔒
  dir_delay_us: 1🔒
  disable_delay_us: 0🔒
```
##  Ejes 🅧🅨🅩

En esta sección se definen los parámetros de funcionamiento de cada uno de los cuatro controladores de motores paso a paso. Para el ejemplo, se muestra la sección del archivo de configuración correspondiente a la configuración de los ejes, para una disposición XYYZ. 

Busque esta sección en su archivo de configuración:

```
axes:
  shared_stepper_disable_pin: NO_PIN🔒
  x:
    steps_per_mm: 80
    max_rate_mm_per_min: 8000.000
    acceleration_mm_per_sec2: 100.000
    max_travel_mm: 830.000
    soft_limits: false
    
    homing:
      cycle: 2
      positive_direction: false
      mpos_mm: 0
      feed_mm_per_min: 100.000
      seek_mm_per_min: 1000.000
      settle_ms: 500
      seek_scaler: 1.100
      feed_scaler: 1.100

    motor0:
      limit_neg_pin: NO_PIN
      limit_pos_pin: NO_PIN
      limit_all_pin: gpio.32:low🔒
      hard_limits: true
      pulloff_mm: 3.000
      tmc_5160:     
        cs_pin: gpio.16🔒
        spi_index: 1🔒
        r_sense_ohms: 0.075🔒
        run_amps: 3.1
        hold_amps: 1.5
        microsteps: 16
        stallguard: 0
        stallguard_debug: false
        toff_disable: 0
        toff_stealthchop: 5
        toff_coolstep: 3
        run_mode: StealthChop
        homing_mode: StealthChop
        use_enable: false
        step_pin: I2SO.9🔒
        direction_pin: I2SO.10🔒
        disable_pin: NO_PIN🔒

  y:
    steps_per_mm: 80
    max_rate_mm_per_min: 8000.000
    acceleration_mm_per_sec2: 100.000
    max_travel_mm: 870.000
    soft_limits: false
    homing:
      cycle: 2
      positive_direction: false
      mpos_mm: 0
      feed_mm_per_min: 100.000
      seek_mm_per_min: 1000.000
      settle_ms: 500
      seek_scaler: 1.100
      feed_scaler: 1.100

    motor0:
      limit_neg_pin: NO_PIN
      limit_pos_pin: NO_PIN
      limit_all_pin: gpio.33:low🔒
      hard_limits: true
      pulloff_mm: 3.000
      tmc_5160:        
        spi_index: 2🔒
        r_sense_ohms: 0.075🔒
        run_amps: 3.1
        hold_amps: 1.5
        microsteps: 16
        stallguard: 0
        stallguard_debug: false
        toff_disable: 0
        toff_stealthchop: 5
        toff_coolstep: 3
        run_mode: StealthChop
        homing_mode: StealthChop
        use_enable: false
        step_pin: I2SO.7🔒
        direction_pin: I2SO.8:low🔒
        disable_pin: NO_PIN
        
    motor1:
      limit_neg_pin: NO_PIN
      limit_pos_pin: NO_PIN
      limit_all_pin: NO_PIN
      hard_limits: false
      pulloff_mm: 3.000
      tmc_5160:
        spi_index: 3🔒
        r_sense_ohms: 0.075🔒
        run_amps: 3.1
        hold_amps: 1.5
        microsteps: 16
        stallguard: 0
        stallguard_debug: false
        toff_disable: 0
        toff_stealthchop: 5
        toff_coolstep: 3
        run_mode: StealthChop
        homing_mode: StealthChop
        use_enable: false
        step_pin: I2SO.4🔒
        direction_pin: I2SO.5🔒
        disable_pin: NO_PIN🔒

  z:
    steps_per_mm: 1600
    max_rate_mm_per_min: 300.000
    acceleration_mm_per_sec2: 50.000
    max_travel_mm: 85.000
    soft_limits: false
    homing:
      cycle: 1
      positive_direction: true
      mpos_mm: 85.000
      feed_mm_per_min: 50.000
      seek_mm_per_min: 100.000
      settle_ms: 500
      seek_scaler: 1.100
      feed_scaler: 1.100

    motor0:
      limit_neg_pin: NO_PIN
      limit_pos_pin: NO_PIN
      limit_all_pin: gpio.26:low🔒
      hard_limits: false
      pulloff_mm: 5.000
      tmc_5160:  
        spi_index: 4🔒
        r_sense_ohms: 0.15🔒
        run_amps: 1.25🔒
        hold_amps: 1.00
        microsteps: 16
        stallguard: 0
        stallguard_debug: false
        toff_disable: 0
        toff_stealthchop: 5
        toff_coolstep: 3
        run_mode: StealthChop
        homing_mode: StealthChop
        use_enable: false
        step_pin: I2SO.1🔒
        direction_pin: I2SO.2🔒
        disable_pin: NO_PIN
```  


Analicemos cada parte de este fragmento de código 🔍

### _Cinemática de movimiento_

Antes de definir las propiedades de cada controlador paso a paso es necesario definir la mecánica de su máquina. Para la explicación asumimos que su máquina funciona bajo un sistema cartesiano XYZ. Si su máquina es diferente, lea esta [sección](http://wiki.fluidnc.com/en/config/kinematics). 

Un motor deberá moverse de forma diferente si la transmisión de su máquina es por correa dentada, tornillo de bolillas recirculantes, o cremallera. Utilice la información técnica de su máquina para determinar los siguientes parámetros:  

```
x:
    steps_per_mm: 80.000
    max_rate_mm_per_min: 3000.000
    acceleration_mm_per_sec2: 100.000
    max_travel_mm: 830.000
    soft_limits: false
```
* `steps_per_mm:` indica la cantidad de micropasos que debe girar el motor para completar un movimiento lineal de 1 mm. Primero debe saber cuántos micropasos tiene una vuelta completa de su motor. La mayoría de los motores paso a paso tienen 200 pasos por cada revolución completa (un paso cada 1,8°) pero los controladores de _MillingStation_ pueden dividir esos pasos en 8, 16 o 32 micropasos, como veremos más adelante.

Un valor correcto para `steps_per_mm:` dependerá de las características de la transmisión de su máquina. 

1.   <u>**Caso de transmisión por correa:**</u>  

Supongamos que su motor usa una polea GT2 de 20 dientes y el controlador se configuró con una resolución `microsteps: 16` (como veremos más adelante) Entonces: 

   **Micropasos totales por revolución:** `200×16 = 3200 micropasos`  
   **Circunferencia de la polea:** `20 dientes × 2 mm = 40 mm`  
   **Pasos por mm:** `3200/40 = 80 pasos/mm`

Entonces debe establecer `steps_per_mm: 80.000` como primera aproximación. En las transmisiones por correa suele ser necesario hacer una recalibración de este valor luego de las primeras pruebas.


2. <u>**Caso de transmisión por tornillo:**</u> 

Supongamos que usa un tornillo de paso `4 mm/rev` y el controlador se configuró con una resolución `microsteps: 16` (como veremos más adelante) Entonces: 

  **Micropasos totales por revolución:** `200×16 = 3200 micropasos`  
  **Recorrido lineal por revolución:** `4 mm`  
  **Pasos por mm:** `3200/4 = 800 pasos/mm`

Entonces debe establecer `steps_per_mm: 800.000` como primera aproximación. En las transmisiones por tornillo no suele ser necesario una recalibración debido a su alta rigidez. Sin embargo en algunos casos de máquinas grandes y de gran precisión suele ser necesario tener en consideración el juego libre o backlash.  

3. <u>**Caso de transmisión por cremallera:**</u> 

Supongamos que usa una cremallera de módulo `m=1.25` con 20 dientes y el controlador se configuró con una resolución `microsteps: 16` (como veremos más adelante) Entonces: 

  **Micropasos totales por revolución:** `200 × 16 = 3200 micropasos`  
  **Circunferencia primitiva del piñon:** `π×m×N = π×1.25×20 = 25π ≈ 78.54 mm`   
  **Pasos por mm:** `3200/78.54 ≈ 40.74 pasos/mm`

Entonces debe establecer `steps_per_mm: 40.740` como primera aproximación. En las transmisiones por cremallera rectificadas no suele ser necesario una recalibración debido a su alta rigidez. Sin embargo en algunos casos de máquinas grandes y de gran precisión suele ser necesario tener en consideración el juego libre o backlash.  

Continuemos con los parámetros siguientes:    

* `max_rate_mm_per_min:` máxima velocidad de movimiento en `mm/min`. Aunque el código de fabricación ordene a [_FluidNC_](http://wiki.fluidnc.com/) mover el cabezal a velocidades superiores, el límite será `max_rate_mm_per_min:`. Establezca esta velocidad inicialmente en
 `max_rate_mm_per_min: 500` aproximadamente, hasta que esté seguro de que todo marcha bien con su máquina. Luego establezca un valor máximo seguro para su aplicación.  

* `acceleration_mm_per_sec2:`  máxima aceleración de movimiento en `mm/seg¨2`. Aunque el código de fabricación ordene a [_FluidNC_](http://wiki.fluidnc.com/) mover el cabezal a aceleraciones superiores, el límite será `acceleration_mm_per_sec2:`. Establezca esta aceleración inicialmente en `acceleration_mm_per_sec2: 100` aproximadamente, hasta que esté seguro de que todo marcha bien con su máquina. Luego establezca un valor máximo seguro para su aplicación.

* `max_travel_mm:` es el máximo recorrido en esta dirección que puede recorrer el cabezal sin impactar en el extremo positivo. Es útil si habilita los limites virtuales: lea el siguiente ítem.

* `soft_limits:` si se configura `soft_limits: true` se habilitan los finales de carrera virtuales. Esto significa que la máquina ignorará cualquier orden que la haga moverse más allá del limite físico en esta dirección, evitando colisiones no deseadas con los finales de carrera físicos. Si se configura `soft_limits: false` se desactiva esta función y su máquina podrá colisionar con los finales de carrera físicos de su máquina.  

**⚠️ Los límites de carrera virtuales solo funcionarán adecuadamente si se realizó un _homing_ previamente.**

### _Homing_

En el ámbito del CNC _homing_ es proceso mediante el cual la máquina establece una posición de referencia conocida en cada eje (generalmente X, Y y Z). Esto se logra moviendo cada eje hasta que activa interruptores de límite que indican el "punto cero" en cada dirección. El punto donde se encuentran los ceros en cada dirección se lo suele llamar _cero máquina_, _origen de máquina_, etc. El _homing_ es opcional porque la mayoría de los flujos de trabajo de CNC dependen únicamente del sistema de coordenadas de trabajo, cuyo origen es relativo al material a mecanizar o grabar, comúnmente llamado _cero pieza_.

 Sin embargo, al realizar este procedimiento se logran varios objetivos:

* **Calibración:** Permite que el sistema conozca la posición exacta de cada eje, asegurando que las coordenadas sean precisas.  
* **Repetibilidad:** Al establecer un origen común, se garantiza que cada operación comience desde la misma posición, lo que mejora la consistencia en las producciónes en serie, principalmente luego de que apagamos y encendemos la máquina.  
* **Seguridad:** Ayuda a evitar movimientos inesperados o colisiones, ya que el sistema tiene claro dónde se encuentra cada componente de la máquina.  
* **Recuperación de errores:** En caso de apagones o errores, el _homing_ permite recalibrar la máquina para continuar con las operaciones de manera correcta.

En esta sección del archivo de configuración se configurar algunos parámetros para la ejecución del _homing_: 
```
homing:
      cycle: 2
      positive_direction: false
      mpos_mm: 0
      seek_mm_per_min: 1000.000
      seek_scaler: 1.100
      feed_mm_per_min: 100.000      
      feed_scaler: 1.100
      settle_ms: 500
```
* `cycle:` asigne el mismo valor de `cycle` a varios ejes diferentes para llevarlos al origen en el mismo ciclo. Muchos usuarios llevan primero el eje Z al origen (ciclo: 1) y luego llevan el eje `X` e `Y` al origen al mismo tiempo (ciclo: 2), para hacer el procedimiento más rápido.

* `positive_direction:` controla la dirección en la que se mueve el cabezal al ejecutar el _homing_. Si `positive_direction: true`  el _homing_ se hará en la dirección positiva y si `positive_direction: false` el _homing_ se hará en la dirección negativa.

* `mpos_mm:` establece la posición de la máquina después de hacer el _homing_ y retraerse, en milímetros. Si desea que la posición de la máquina sea cero en el interruptor de límite, establezca este valor en cero.

* `seek_mm_per_min:` Velocidad a la que se mueve el cabezal para presionar el interruptor de final de carrera por primera vez para obtener una posición aproximada.  

* `seek_scaler:` multiplicado por `max_travel_mm` es igual a la distancia máxima que se moverá el cabezal de retorno antes de que la operación de búsqueda se detenga si no ha alcanzado el interruptor de límite. Este multiplicador permite que el cabezal se mueva más allá de `max_travel_mm` para tener en cuenta la distancia adicional que el eje recorre al salir del interruptor de final de carrera (mpos_mm).

* `feed_mm_per_min:` velocidad de movimiento para el segundo contacto con el interruptor de final de carrera, para obtener la posición del origen de coordenadas de la máquina más preciso. Generalmente, se trata de una velocidad lenta porque el cabezal estará cerca del interruptor de final de carrera y una velocidad más lenta suele generar una posición más precisa.

* `feed_scaler:` multiplicado por `pulloff_mm` (explicado más adelante) se usa para calcular la distancia máxima que recorrerá el cabezal una vez que haya recorrido la distancia `pulloff_mm`, luego de haber presionado por primera vez el interruptor. Es útil cuando hay cierta variabilidad entre interruptores de baja calidad. Además, si por algún motivo el interruptor de final de carrera falla, el cabezal dejará de buscar una vez recorrida `feed_scaler` veces la distancia `pulloff_mm`.

* `settle_ms:` pequeña pausa en milisegundos que el cabezal se detendrá entre cada ciclo, para para permitir que la máquina se estabilice desde el ciclo anterior.

### _Motor_

Las configuraciones anteriores de _cinemática de movimiento_ y _homing_ configuran las propiedades para todos los motores de una misma dirección. Cuando tenemos dos motores en una dirección, como suele ser el caso del eje `Y`, entonces hay que proceder a configurar la dinámica de operación de cada motor. 

Analicemos la configuración del `motor 0` del eje `X` (único motor en esta dirección):


```
motor0:
      limit_neg_pin: NO_PIN
      limit_pos_pin: NO_PIN
      limit_all_pin: gpio.32:low🔒
      hard_limits: true
      pulloff_mm: 3.000
      tmc_5160:     
        cs_pin: gpio.16🔒
        spi_index: 1🔒  
        r_sense_ohms: 0.1
        run_amps: 2.3
        hold_amps: 0.5
        microsteps: 16
        stallguard: 0
        stallguard_debug: false
        toff_disable: 0
        toff_stealthchop: 5
        toff_coolstep: 3
        run_mode: StealthChop
        homing_mode: StealthChop
        use_enable: false
        step_pin: I2SO.9🔒
        direction_pin: I2SO.10🔒
        disable_pin: NO_PIN🔒
```

* `motor0:` indica que procederemos a la configuración del motor `0`. Si el eje tiene dos motores, habrá otra configuración para el segundo motor llamada `motor1:` con los mismos parámetros que este. En este caso al tratarse del eje `X`, sólo se configura un único motor.  

* `hard_limits:` configure esta opción como `hard_limits: true` si desea que los interruptores de final de carrera físicos estén operativos. Los interruptores de final de carrera detienen inmediatamente todos los movimientos de la máquina cuando son presionados. Si su máquina no cuenta con interruptores de final de carrera o simplemente desea que se ignoren, configure `hard_limits: false`.

* `pulloff_mm:` define la distancia que el cabezal debe retroceder después de activar un interruptor de límite. Es decir, una vez que el switch se toca, el motor se "aleja" esa cantidad de milímetros para desactivar el interruptor y poder continuar con la rutina de _homing_.

Parámetros específicos del controlador TMC5160 que controlará al motor `X`:

* `tmc_5160:`indica que se van a establecer los parámetros de funcionamiento del controlador TMC5160.

* `cs_pin:` define el pin GPIO de ESP32 para la comunicación SPI con el TMC5160.

* `spi_index:` los 4 controladores de _MillingStation_ están conectados en cadena. Para eso es necesario asignarle a cada uno un índice. Considere la siguiente tabla para asignar un índice a cada motor. 

| Configuración | Motor 1 (X) | Motor 2 (Y) | Motor 3 (Y) | Motor 4 (Z) |
|:-------------:|:-----------:|:-----------:|:-----------:|:-----------:|
| XYYZ          | Indice: 1   | Indice: 2   | Indice: 3   | Indice: 4   |
| XYZ           | Indice: 1   | Indice: 2   | Indice: 3   | Apagado     |

* `r_sense_ohms:` Este es el valor de la resistencia de detección de corriente que se utiliza con el controlador Trinamic. Es necesario para configurar la corriente.

### **Configuración de Corriente del Motor:**
* `run_amps:` establece la corriente RMS de fase para el motor `X` en Amperios. Seleccione este valor en función de las necesidades del motor `X` de su máquina.

* `hold_amps:` establece la corriente en de fase en Amperios cuando el motor no está generando pasos. Esto reduce el consumo de energía y el calentamiento del motor.

### **Microstepping**

* `microsteps:` Configura los micropasos por cada paso completo, proporcionando mayor suavidad en el movimiento. Elija entre 8, 16 o 32 micropasos. Una mayor cantidad de micropasos, generará un menor torque de retención, pero un funcionamiento más silencioso. Utilice 16 para obtener un equilibrio. 

### **StallGuard**

* `stallguard:` StallGuard es una tecnología desarrollada por Trinamic que permite la detección de atascos o bloqueos del motor paso a paso sin necesidad de sensores externos. Es particularmente útil en aplicaciones donde no se pueden usar finales de carrera físicos o donde se desea implementar un _homing_ sin sensores. Un valor más alto hace que el sistema StallGuard sea menos sensible y requiere más par para
indicar un bloqueo. Si usted es un experto y desea experimentar con esta función, consulte la hoja de datos de los controladores Trinamic5160 para obtener más detalles. De lo contrario, deje el valor en  `stallguard: 0`
* `stallguard_debug:` permite monitorear en tiempo real algunos parámetros relacionados con la detección de atascos del motor. Si usted es un experto y desea experimentar con esta función, consulte la hoja de datos de los controladores Trinamic5160 para obtener más detalles. Configure `stallguard_debug: 0` si no va a utilizar esta función avanzada.  

### **TOFF**

* `toff_disable:`el toff en 0 indica que el chopper no está desactivado. Es decir, el chopper sigue operando y las salidas no estarán en alta impedancia.
* `toff_stealthchop:`establece el tiempo de apagado del chopper (TOFF) cuando se usa el modo StealthChop. 
* `toff_coolstep:` define el TOFF para el modo CoolStep.

### **Modos de Operación**

* `run_mode:` el modo `StealthChop` utiliza el control de corriente basado en PWM, proporcionando un funcionamiento extremadamente silencioso. Es ideal para aplicaciones donde el ruido es un problema, como en impresoras 3D o dispositivos de escritorio. El modo `SpreadCycle` utiliza un control de corriente chopper con modulación híbrida que ofrece un rendimiento superior en dinámica y torque. Aunque es más ruidoso que StealthChop, proporciona una mejor capacidad de manejo de altas velocidades y una mayor respuesta dinámica.
* `homing_mode:` define el modo de funcionamiento que utilizará el controlador durante el _homing_. `StealthChop` proporciona un _homing_ silencioso y necesita sensores físicos. Para explorar el modo `SpreadCycle` con `StallGuard`necesita hacer algunas modificaciones internas en su _MillingStation_. Considere esta opción sólo si es un experto. El _homing_ sin sensores es muy difícil de configurar y no tienen la precisión de los interruptores de final de carrera físicos. Póngase en contacto con Soporte para explorar esta opción.    
* `use_enable:` esto activa la utilización de la función de habilitación suave del chip. La habilitación se envía al chip a través de SPI.
* `step_pin:` define el pin para el envío de STEP para controlar el movimiento del motor.
* `direction_pin:` configura el pin para la señal de dirección (DIR) del motor.
* `disable_pin:` indica si hay o no un pin asignado para deshabilitar el motor.

Hasta aquí hemos configurado la cinemática, el homing, y el único controlador paso a paso que hay en la dirección `X`. Para configurar los ejes y motores restantes proceda de igual forma.

### **XYZ vs XYYZ**

Si su configuración es XYZ, es decir, con un único motor en la dirección `Y`, siga las siguientes instrucciones:

1. Comente la sección correspondiente al segundo motor del eje `Y` (motor 1) para que el firmware la ignore, agregando `#` al inicio de cada línea, o simplemente elimínela:

```
#    motor1:
#     limit_neg_pin: NO_PIN
#     limit_pos_pin: NO_PIN
#      limit_all_pin: NO_PIN
#      hard_limits: false
#      pulloff_mm: 3.000
#      tmc_5160:
#        spi_index: 3         
#        r_sense_ohms: 0.075
#        run_amps: 3.1
#        hold_amps: 1.5
#        microsteps: 16
#        stallguard: 0
#        stallguard_debug: false
#        toff_disable: 0
#        toff_stealthchop: 5
#        toff_coolstep: 3
#        run_mode: StealthChop
#        homing_mode: StealthChop
#        use_enable: false
#        step_pin: I2SO.4
#        direction_pin: I2SO.5
#        disable_pin: NO_PIN

```

2. Cambie el índice SPI del motor Z de `spi_index: 4` a `spi_index: 3` 
y reemplace:
```
step_pin: I2SO.1
direction_pin: I2SO.2
```
por 

```
step_pin: I2SO.4
direction_pin: I2SO.5
```
3. Apague el cuarto controlador utilizando el interruptor situado en la parte posterior de su _MillingStation_. Es necesario apagarlo para que se active la configuración XYZ.

![Diapositiva19](https://github.com/user-attachments/assets/6be097ae-40bb-43a6-bc5f-b180440f9c81)

💡 _No olvide reconfigurar la cinemática del nuevo eje y la dinámica del controlador paso a paso para esta nueva dirección._
___


## Registros de desplazamiento 🔀

Define una sección I2S para el manejo de los registros de desplazamiento.
```
i2so:
  bck_pin: gpio.22🔒
  data_pin: gpio.21🔒
  ws_pin: gpio.17🔒
```
## Comunicación con microSD y Drivers 🔀  

Establece un bus SPI para el manejo de la memoria microSD y los controladores _ADI Trinamic_. 

```
spi:
  miso_pin: gpio.19🔒
  mosi_pin: gpio.23🔒
  sck_pin: gpio.18🔒
  ```
  
## Controles colgantes 🎮 

Define una sección UART y su frecuencia de reportes para la comunicación bidireccional con controles colgantes o pantallas.

 ```
uart1:
  txd_pin: gpio.14🔒
  rxd_pin: gpio.27🔒
  rts_pin: NO_PIN🔒
  baud: 9600
  mode: 8N1 

uart_channel1:
  report_interval_ms: 75
  uart_num: 1🔒
  ```

## Variadores de frecuencia (VFD) 📟 
Define otra sección UART para la comunicación bidireccional con variadores de frecuencia, mediante estándar RS-485.
```
uart2:
 txd_pin: gpio.13🔒
 rxd_pin: gpio.4🔒
 baud: 9600
 mode: 8N1
 ```


## Definición de VFDs para el control RS-485 📟

En este ejemplo se define un variador de frecuencia de la firma Huanyang, para ser controlado mediante RS485. Recuerde que además de estos parámetros usted deberá configurar otros parámetros en su variador de frecuencia. Visite esta sección para más información sobre este y otros VFD. 

```
Huanyang:
 uart_num: 2
 modbus_id: 1
 tool_num: 0
 speed_map: 0=0% 0=25% 6000=25% 24000=100%
 off_on_alarm: true
 spinup_ms: 8000
 spindown_ms: 0
 ```

 `speed_map:` especifica el mapeo de velocidades que desea para su husillo.  
 
 `off_on_alarm:`  Si se configura como verdadero, el husillo se apagará cuando se active una alarma. Si está utilizando una puerta de seguridad, es posible que desee habilitar esta opción porque la función Parking no funciona en el modo de alarma.

💡 Revise esta sección de la Wiki de [_FluidNC_](http://wiki.fluidnc.com/) para la definición de otros variadores de frecuencia. 

## Control analógico de VFDs 🎚️ 

Esta sección especifica control analógico de la velocidad de giro para variadores de frecuencia, como así también sentido de giro FOR y REV. y otras características de control. 

```
10V:
 forward_pin: NO_PIN
 reverse_pin: NO_PIN 
 pwm_hz: 5000
 output_pin: gpio.12🔒
 enable_pin: NO_PIN🔒
 direction_pin: NO_PIN🔒
 disable_with_s0: false
 s0_with_disable: true
 spinup_ms: 2000
 spindown_ms: 2000
 tool_num: 0
 speed_map: 0=0.000% 0=25% 6000=25% 12000=49.458% 23000=94.521% 24000=100.000%
 off_on_alarm: true
```

`forward_pin:` establece el pin de ESP32 que controla la activación del husillo en sentido horario. Este es el sentido de giro normal para la mayoría de las operaciones de corte, donde la herramienta corta al avanzar.   
`reverse_pin:` establece el pin de ESP32 que controla la activación del husillo en sentido antihorario. Esta característica se con poca frecuencia para algunas operaciones de fresado. 
`pwm_hz:` define la frecuencia de la señal PWM  
`output_pin:` define el pin de salida de la señal PWM  
`enable_pin:` se puede usar como pin de habilitación  
`direction_pin:`  
`disable_with_s0:` de forma predeterminada, la desactivación del husillo está controlada por M5. Si también desea que se desactive cuando la velocidad se establece en 0 (S0), configure esta opción como `disable_with_s0: true`.  
`s0_with_disable:` de forma predeterminada, la señal de velocidad se controla mediante el valor de velocidad. Permanecerá activa incluso en el modo M5. Si desea que pase al valor S0 con M5, configure esta opción como `s0_with_disable: true`.  
`spinup_ms:` establece el tiempo que la máquina va a esperar para que el husillo alcance la velocidad configurada antes de seguir con el próximo comando GCode. 
`spindown_ms:` define cuánto tiempo va a esperar la máquina para asegurarse de que el husillo haya reducido su velocidad hasta detenerse completamente o alcanzar la nueva velocidad establecida cuando el comando de RPM disminuye.  
`speed_map:` relaciona las RPM deseadas con el porcentaje de la señal de salida. Le permite establecer puntos específicos para ajustar la curva de respuesta del husillo. Es muy útil cuando el husillo o el VFD no tienen una respuesta perfectamente lineal al control de velocidad. Puede evitar que el husillo funcione a velocidades muy bajas o muy altas, ajustando la respuesta de la señal, especialmente útil cuando el VFD o el controlador del husillo tienen rangos de operación específicos. 
`off_on_alarm:` define si el husillo se debe apagar automáticamente cuando la máquina entra en un estado de alarma.  

## _Chip Select_ para Micro SD 💾

Asigna un pin de selección _ChipSelect_ y la frecuencia del bus SPI para la comunicación con la microSD.  

Utilice memorias microSD de 8, 16 o 32 GB. Memorias mas grandes no se pueden formatear en FAT32, solo en exFAT, lo cual las hace menos compatibles con el microcontrolador de _MillingStation_.

```
 sdcard:
  card_detect_pin: NO_PIN🔒
  cs_pin: gpio.5🔒
  frequency_hz: 400000🔒
```
## Panel de control frontal🎛️

Asigna los GPIO de ESP32 a los diferentes interruptores del panel de control frontal. 

```
control:
  safety_door_pin: NO_PIN
  reset_pin: gpio.34:low🔒
  feed_hold_pin: gpio.36:low🔒
  cycle_start_pin: gpio.39:low🔒
  macro0_pin: gpio.25:low🔒
 ```

`safety_door_pin:` asigna un pin de ESP32 a una de las 4 entradas de _MillingStation_, que de forma predeterminada están asignadas a los límtes de final de carrera y a la sonda de palpado. 

## Sondas📏 
Asigna los GPIO de ESP32 a las entradas de _MillingStation_.

```
probe:
  pin: gpio.35: low
  check_mode_start: true
```

`pin:` asigna la función de sondas un GPIO de ESP32.  
`check_mode_start:` esto forzará una verificación de la sonda antes de iniciarla

💡Si desea utilizar la entrada de la sonda para otras funciones (por ejemplo, para detectar la apertura de una puerta de seguridad), defina `pin: NO_PIN` en esta sección.

## Macros 🛠️ 

Define funciones especiales para el interruptor frontal ★. Además, define otras acciones a ejecutarse luego del _homing_, Reset y Unlock.

```
macros:
  startup_line0:
  startup_line1:
  macro0: $H
  macro1: $SD/Run=drill.nc
  macro2:
  macro3:
  after_homing: g0 x1 y1
  after_reset: g20
  after_unlock: g91
```

`macro0:` define la función asociada al interruptor frontal ★. En este caso se definió que al presionar el interruptor, se iniciará un ciclo _homing_ ($H). Asigne la función que desee a este interruptor, según su aplicación. Lea esta sección de la Wiki de [_FluidNC_](http://wiki.fluidnc.com/) para saber más de esta función. 

## Condiciones de inicio 🟢 

Esta sección controla acciones opcionales que suceden al inicio.

```
start:
  must_home: false
  deactivate_parking: false
  check_limits: false
```

`must_home:` controla si se le solicita que vuelva a la posición inicial al iniciar o no. Recibirá una alarma de retorno a la posición inicial al iniciar si este valor es verdadero. Esto evita el movimiento hasta que vuelva a la posición inicial o hasta que borre la alarma.  
`deactivate_parking:` desactiva la función Parking  
`check_limits:` si es verdadero, informará si hay interruptores de límite presionados al inicio, si `hard_limits: true`.

## Parking 🅿️ 

La función _parking_ está asociada con la puerta de seguridad. Si utiliza esta función, la máquina se moverá a una ubicación segura en un eje especificado. Normalmente se utiliza con el eje Z. A continuación se muestra la secuencia:

* El movimiento del cabezal se desacelera hasta detenerse
* Realiza una extracción inicial
* Se apaga el husillo
* Espera a que el husillo deje de girar
* Luego se mueve a la coordenada especificada  

```
parking:
  enable: true
  axis: Z
  pullout_distance_mm: 5.000
  pullout_rate_mm_per_min: 250.000
  target_mpos_mm: -5.000
  rate_mm_per_min: 800.000
```

`enable:`Habilita la función Parking. Defina `enable: false` para deshabilitar esta función.   
`axis:` define qué eje se moverá durante la secuencia de Parking.  
`pullout_distance_mm:` la distancia del movimiento de extracción. Esto es relativo a la ubicación antes de que comenzara la secuencia.  
`pullout_rate_mm_per_min:` define la velocidad del movimiento de retirada inicial.   
`target_mpos_mm:` coordenada objetivo (relativo a la máquina) del movimiento de parking. No se ve afectado por ninguna compensación.    
`rate_mm_per_min:`La velocidad del movimiento hasta la posición final del parking.

## Display frontal 📺 

Define la comunicación I2C para el control de la pantalla OLED frontal.

```
i2c0:
  sda_pin: gpio.2🔒
  scl_pin: gpio.15🔒

oled:
  i2c_num: 0🔒
  i2c_address: 60🔒
  width: 128🔒
  height: 64🔒
  radio_delay_ms: 0🔒
  flip: false
  mirror: false
```

💡 Si desea rotar la información en pantalla 180°, configure `flip: true` y `mirror: true`.

## Salida de estados 🚦 

_MillingStation_ muestra el estado de funcionamiento de su máquina mediante 5 combinaciones de colores y patrones de iluminación en un anillo LED situado en el interruptor frontal de encendido. Esta sección define los pines de salida y el intervalo de reporte de los estados.

```
status_outputs:
  report_interval_ms: 500🔒
  idle_pin: I2SO.18🔒
  run_pin: I2SO.19🔒
  hold_pin: I2SO.20🔒
  alarm_pin: I2SO.17🔒
```
## Niebla e inundación 💨

Esta sección maneja el control de accesorios externos como lubricantes y refrigerantes. Son controlados por M7 , M8 y M9 . Tradicionalmente se los llama niebla e inundación, pero muchos usuarios los usan para otras funciones, como extracción de polvo, etc.

```
coolant:
  flood_pin: I2SO.15
  mist_pin: I2SO.14
  delay_ms: 0
```

`flod_pin:` activa un sistema de lubricación por inundación (o cualquier otra carga auxiliar), con el comando `M8`. Se apaga con el comando `M9`  
`mist_pin:` activa un sistema de lubricación por niebla (o cualquier otra carga auxiliar), con el comando `M7`. Se apaga con el comando `M9`.  

## Salidas auxiliares (User outputs) 🔌

Esta sección asigna pines de salida de control digitales. El pin digital `digital0_pin: I2SO.23` esta reservado para el autoapagado de su _MillingStation_. El autoapagado ocurrirá únicamente si [_FluidNC_](http://wiki.fluidnc.com/) lee el comando `M62 P0`. Agregue ese comando en la penúltima línea del código (antes de `M30`) para que su máquina se apague automáticamente luego de finalizar un mecanizado.     

El resto de salidas, están reservadas para las salidas de usuario (user outputs).  

Si quiere que las cargas se apaguen con una señal de activación, en vez de encenderse, agregue `:low` al lado del número de pin. Por ejemplo, si quiere que la carga conectada a la salida digital 3 se apague con la señal de activación, reemplace:

`digital3_pin: I2SO.11`  

 por:  

`digital3_pin: I2SO.11:low`  

Esto es útil en algunas aplicaciones donde se necesita controlar relés con configuraciones _Normal Close_ (NC).

```
user_outputs:
  digital0_pin: I2SO.23 🔒 # Autoapagado
  digital1_pin: I2SO.13    # Salida digital 1 
  digital2_pin: I2SO.12    # Salida digital 2
  digital3_pin: I2SO.11    # Salida digital 3
  digital4_pin: I2SO.16    # Salida digital 4
```
