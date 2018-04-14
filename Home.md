Welcome to the Firmware-DemoQE wiki!

# Sistema de automatización del hogar con enfoque en ahorro energético 


## Introducción y objetivos:

Se desea diseñar un sistema capaz de automatizar una vivienda o edificación de cualquier tipo, aportando servicios de gestión energética, seguridad, bienestar y comunicación, y que pueden estar integrados por medio de redes interiores y exteriores de comunicación, cableadas o inalámbricas, y cuyo control goza de cierta ubicuidad, desde dentro y fuera del hogar. La implementación de este tipo de  sistemas es conocido como domótica ,estos recolectan datos por medio de una serie de sensores para ser procesados y retransmitidos a traves actuadores o salidas.

Dentro de las áreas en las que se aplican la domótica encontramos: seguridad, comunicaciones, accesibilidad, confort y ahorro energético. El objetivo de nuestro diseño es suplir estas necesidades haciendo especial énfasis en el confort y el ahorro energético, y de esta manera desarrollar un elemento que se integre en cualquier hogar con el único objetivo de mejorara la calidad de vida de quienes allí habitan.

## Motivación.

La domótica es un paradigma tecnológico adaptable y crucial para el medio ambiente, ya que además de los beneficios y comodidades que otorga a sus usuarios, hace uso eficiente de los recursos, por lo que no solo proporciona una ganancia para el ambiente sino económica para el usuario. Según la Asociación Española De Domotica E Inmotica (CEDOM) y el Instituto para la Diversificación y Ahorro de Energía (IDAE) solo en el caso de españa una casa promedio gasta 900 euros anuales por consumo energético, de los cuales 18 euros son debido a aire acondicionado y 104 euros por iluminación, aunado a esto los precios de la energía tienden a aumentar en condiciones normales, lo cual hace considerar a la domótica como un sistema rentable y amigable con el medio ambiente. 

Mediante la Domótica cualquier casa puede convertirse a un hogar verde y controlable desde cualquier lugar, además de ahorrar dinero a largo plazo. 

“Pregúntate si lo que estás haciendo hoy, te llevará a donde quieres llegar mañana”. Walt Disney (1901-1966).

Lista de sensores a utilizar:

1- Sensor de efecto Hall.

2- LM35.

1- Foto resistencia.

1- Higrometro  HL-69.

1- Sensor de movimiento (PIR).

1- Sensor magnético REED.

1- Sensor de Caudal de una pulgada FS400A. (Simulado en caso de no conseguirlo).

 Microporcesador
 -Modulo inteligente para interiores (DemoQE).

 -Modulo inteligente secundario o esclavo, para exteriores (Arduino en este caso).

 ## Implementación y construcción del sistema:

 *Diagrama del sistema*:
  ![](https://github.com/Automatizacion-enfoquEcologico/Firmware-DemoQE/blob/master/Diagrama%20del%20sistema.png)

 *Aplicación PC*:

  - **Descripción**:

   En este módulo se implementa la aplicación de PC, la cual se encarga de comunicarse con el microprocesador y obtener la 
   información de los sensores, a partir de aquí la misma sigue un algoritmo que automatiza la acciones de salida 
   dependiendo de las entradas que este recibe, toda la información relevante para el usuario e mostrada atreves de una 
   interfaz gráfica.

  - **Librerías utilizadas**:

    - Pyserial: Esta librería fue utilizada para comunicar la aplicación con el microprocesador, con las funciones 
    contenidas dentro de ella se realizó todo el manejo de los datos adquiridos con el microprocesador.
  
    - Time: Con esta librería se controlan los tiempos de automatización dentro de la aplicación.
  
    - Pygame: Con esta librería se implementó la interfaz gráfica de la aplicación de PC:

  - **Funcionamiento**:

    La aplicación se basa en una máquina de estados:

    - Recepción: Este estado se encarga de recibir 9 bytes provenientes del microcontrolador, estos bytes siguen el 
    siguiente protocolo de comunicación y cuentan con la información de los sensores. Se decodifica el protocolo y se 
    cambia el estado a  Usuario.
        
    - Enviar: Una vez tomada las decisiones ya sea por el usuario, por el modo ecológicos, se procede a modificarlas salidas del sistema para ello se implementó este estado donde se establece comunicación PC microprocesador, y se envían los estados de las salidas.

     ![Protocolo de comunicación](https://github.com/Automatizacion-enfoquEcologico/Firmware-DemoQE/blob/master/Imagenprotocolopc-demo.png)
  
    - Usuario: En este estado se define el comportamiento del sistema tanto en modo automático (ecológico), como en modo manual.  Dependiendo del modo de trabajo del sistema (Modo manual o ecológico) el usuario podrá modificar las salidas del sistema su antojo. Una vez es modificada alguna salida del sistema 

    - Interfaz de usuario: La implementación de esta se encuentra dentro del ciclo principal de la máquina de estados, se basa en la superposición de imágenes creadas previamente para realizar las animaciones. Las mismas se actualizan a medida que ocurren cambios en las entradas y salidas del sistema.     

    ![Interfaz](https://github.com/Automatizacion-enfoquEcologico/Firmware-DemoQE/blob/master/interfaz%20de%20usuario.png)

 *Firmware-DemoQE*:

  - Descripción: 

   Programa en C que ejecuta un microcontrolador MC9S08QE128 de FREESCALE. Este microcontrolador se utiliza como modulo 
   central a nivel de capa física y enlace del sistema, es maestro para la comunicación con el módulo externo por lo que 
   recopila información de sensores tanto conectados directamente como externos, realiza la activación de actuadores y 
   prepara los datos para ser enviados a la GUI.

   Está configurado para ser un módulo interno del hogar, utiliza comunicación serial para comunicación con esclavo y PC.

  - Maquina de estados:
    Se implementaron dos maquinas de estados funcionando en paralelo, una para la recepción desde la aplicación de escritorio y actualización de salidas y otra encargada de la comunicación con el modulo externo y lectura de sensores, estas se muestran a continuación:

![](https://github.com/Automatizacion-enfoquEcologico/Firmware-DemoQE/blob/master/maquina%20de%20estado%20demoQE.png)

    Recepción:
![](https://github.com/Automatizacion-enfoquEcologico/Firmware-DemoQE/blob/master/maquina%20de%20estados%20Recepion%20demoQE.png)

  - Entradas:

    +  2 sensores de temperatura analógicos. 
    +  Sensor de caudal FS400A, configurado como interrupción externa.
    +  Sensor de movimiento PIR.
    +  Sensor inductivo digital para apertura de puertas.

  - Salidas:
  
    + PWM para control de luces.
    + Digital para control de encendido de aire acondicionado.

*Firmware-Arduino (Modulo exterior)*:

  - Descripción:
Contiene el programa en C++ que ejecuta el modulo externo (Arduino UNO) configurado como esclavo. Este módulo está diseñado con el objetivo de tener un subsistema para capturar data del ambiente en el exterior del hogar, para ser transmitida al módulo central en el interior del hogar con un solo enlace mediante comunicación serial a 9600baudios.

- Entradas:

    +  Analógica para medición de potencia consumida. 
    +  Digital Higrometro.
    +  2 Digitales, para obtener tres niveles de intensidad de luz.

- Salidas:
  
    + Digital, activación de válvula para riego.

    Maquina de estados:

![](https://github.com/Automatizacion-enfoquEcologico/Firmware-DemoQE/blob/master/maquina%20de%20estados%20arduino.png)

 *Hardware*:

  - Descripción:

    En este modulo se encuentra la implementacion de la instrumentación de todos los circuitos utilizados durante el 
    proyecto.
    
  - Sensores: 

  1. **Analógicos**:

      - **Sensores de Temperatura LM35**: Se implementaron dos sensores de temperatura, uno se encarga de medir la temperatura  interna del hogar, y el otro la externa. Con estas variables el usuario podrá decidir la temperatura interna de su hogar.            

      - **Sensor de corriente**: Este sensor le permitirá al usuario monitorear el consumo eléctrico de su hogar ayudando a que el mismo se pueda optimizar. 

      - **Sensor de luz (LDR)**: Permite saber cuánta luz del sol están recibiendo las plantas, y así en conjunto con la información proporcionada por el higrómetro (Sensor de Humedad), el sistema de manera automática podrá decidir cuándo regar las plantas.     
  
      - **Sensor de Caudal (Simulado)**: Permite medir la cantidad de agua que fluye por las tuberías del hogar. Este sensor mediante un encoder, debido a  que el laboratorio C no cuenta con uno y el mismo es demasiado costoso para su adquisición.
      
  2. **Digitales**:

      - **Sensor de humedad (Higrómetro)**: Permite medir la cantidad de humedad en el suelo, esta información la utilizara el sistema para decidir cuándo regar las plantas.
      
      - **Sensor de Movimiento (PIR)**: Permite saber cuándo hay o no movimiento en una habitación, de esta forma el sistema sabrá cuando apagar de manera automática el aire acondicionado y las luces.
      
      - **Sensor magnético (Apertura de puertas)**: Permite al sistema saber cuándo la puerta de la habitación se encuentra abierta para de esta manera avisar al usuario, si el aire acondicionado en esta habitación se encuentra encendido 

 *Salidas*:

  Se implementaros 3 salidas del sistema:
  
  - **Salida  PWM**: Se encarga de regular la intensidad de la luz en la habitación. 
  
  - **Salida Digital**: Son el riego y el aire acondicionado, las mismas activan dos Relés Asociados a cada una de estas.
 
 ## Circuitos de adquisición:
  Los siguientes circuitos fueron los implantados para adquirir las señales analógicas provenientes de los sensores. 
  
  **LDR**:
  
   ![Circuito de acondicionamiento del LDR](https://github.com/Automatizacion-enfoquEcologico/Hardware/blob/master/circuito%20de%20acondicionamiento%20LDR.JPG)
  
**Corriente**:
  
  ![Circuito de acondicionamiento del sensor de corriente](https://github.com/Automatizacion-enfoquEcologico/Hardware/blob/master/circuito%20de%20acondicionamiento%20Sensore%20de%20Corriente.JPG)

  **Temperatura**:
  
   ![Circuito de acondicionamiento del sensor de temperatura](https://github.com/Automatizacion-enfoquEcologico/Hardware/blob/master/circuito%20de%20acondicionamiento%20LM35.JPG)

 *Datasheet*:
  Datasheet de los sensores implementados:
  
  - [LM35](http://www.ti.com/lit/ds/symlink/lm35.pdf)
  
  - [LDR](http://kennarar.vma.is/thor/v2011/vgr402/ldr.pdf)
  
  - [Corriente]()
  
  - [Caudal](http://www.elco-holding.com/Upload/pdf/product/ProcessSensors/FS/FS400.pdf)
  
  - [REED](https://standexelectronics.com/wp-content/uploads/OKI_Reed_Switch_ORD213.pdf)
  
  - [PIR](https://cdn-learn.adafruit.com/downloads/pdf/pir-passive-infrared-proximity-motion-sensor.pdf)
  



