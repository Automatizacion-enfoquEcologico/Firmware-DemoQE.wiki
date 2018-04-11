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

  -**Descripción**:

   En este módulo se implementa la aplicación de PC, la cual se encarga de comunicarse con el microprocesador y obtener la 
   información de los sensores, a partir de aquí la misma sigue un algoritmo que automatiza la acciones de salida 
   dependiendo de las entradas que este recibe, toda la información relevante para el usuario e mostrada atreves de una 
   interfaz gráfica.

  -**Librerías utilizadas**:

   - [Pyserial]: Esta librería fue utilizada para comunicar la aplicación con el microprocesador, con las funciones 
    contenidas dentro de ella se realizó todo el manejo de los datos adquiridos con el microprocesador.
  
   - [Time]: Con esta librería se controlan los tiempos de automatización dentro de la aplicación.
  
   - [Pygame]: Con esta librería se implementó la interfaz gráfica de la aplicación de PC:

