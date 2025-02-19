# Conexión de motores paso a paso

MillingStation está equipada con controladores ADI Trinamic 5160 para motores bipolares (4 cables). Para conectar los motores a cada conector, primero debe instalar los enchufes provistos en el kit de conexión, en cada cable de cada motor. La mayoría de los motores tienen una codificación de colores para identificar los cables de cada bobina:

| Bobina | Cable A | Cable B |
|--------|--------|--------|
| 1      | **Rojo** | **Azul** |
| 2      | **Verde** | **Negro** |

![Captura de pantalla 2025-02-19 160627](https://github.com/user-attachments/assets/a8237aee-d04b-49ec-b908-14cdbab8d4ef)

Algunos fabricantes pueden usar otros colores. Si tus motores no tienen los cables codificados por colores, puedes utilizar un multímetro en modo continuidad para detectar los dos cables de una misma bobina, o puedes utilizar el identificador de bobinas que hay en la PCB de terminación del kit de conexión. 
Recuerde que puede invertir el sentido de giro de cada motor de forma individual, modificando el archivo de configuración.  
⚠️ Ajuste los tornillos laterales de los conectores utilizando un destornillador plano pequeño. Esto evitará que durante el uso se desconecten accidentalmente, generando picos de corriente que pueden dañar los controladores. 
⚠️ Una conexión incorrecta de los motores puede causar un mal funcionamiento o daño permanente en los controladores. Asegúrese de realizar una conexión adecuada y estable antes de encender el controlador.    
