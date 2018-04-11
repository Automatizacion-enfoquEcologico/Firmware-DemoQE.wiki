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

  - Entradas:

    +  2 sensores de temperatura analógicos. 
    +  Sensor de caudal FS400A, configurado como interrupción externa.
    +  Sensor de movimiento PIR.
    +  Sensor inductivo digital para apertura de puertas.

  - Salidas:
  
    + PWM para control de luces.
    + Digital para control de encendido de aire acondicionado.



