Welcome to the SmartHome- wiki!
**1er documentacion del proyecto:**

1. Identificación del Proyecto:
Surge la idea de crear una casa a escala para poder instalar en ella diversos dispositivos tecnológicos que permitan al grupo explorar con distintos materiales, sensores, formatos y demás.
 La investigación sobre la idea arrojó que el tipo de proyecto de robótica que se realiza en torno a unidades habitacionales es conocido como “domótica”. Se comenzó con la etapa de investigación y el diseño de los modelos de la casa, primero mediante papel, y con ayuda del software “Autocad”, para su posterior diseño en el software requerido por la materia, “Tinkercad”. Además, se investigaron costos y materiales de producción requeridos para el presupuesto del proyecto.

Se establecen como ideas generales del diseño de la casa:
Estará conformada por una cocina, comedor, dormitorio, baño y un garaje. Cada ambiente contará con un sistema de iluminación de leds que podrán ser controlados mediante bluetooth por una aplicación móvil.
La casa estará equipada con alarma con detector de movimiento para aumentar la seguridad de la propiedad.
La cocina también contará con termostato para indicar la temperatura de la casa, y con un sistema de apagado de incendios automático, que se activará cuando se detecte humo, en adición con un aumento significativo en la temperatura del ambiente.
Dentro de la cocina, se proyecta la instalación de sensores detectores de humo y sensores de pérdida de gases, con una alarma que se activará cuando se detecte la actividad inusual.
La parte externa de la casa contará con detector de humedad, para detectar precipitaciones y cerrar de manera automática las persianas. 
El garage contará con sistema de apertura por control remoto. 

El Objetivo Principal de nuestro proyecto es lograr lo siguiente:
Iluminación Inteligente Permite el control de las luces de la casa de manera remota o automática, según la presencia de personas, la hora del día o los niveles de luz natural.
Sistema de Seguridad Permite a través de sensores de movimiento y detectores de humo y monóxido de carbono alertar a los propietarios de cualquier incidente.
Accesibilidad: La implementación de estos elementos asegura una vivienda inclusiva, promoviendo la independencia y la calidad de vida de los integrantes.

Objetivos secundarios del Proyecto
Automatización de Tareas: Implementar sistemas que automaticen tareas domésticas rutinarias.
Eficiencia Energética: Reducir el consumo de energía optimizando el uso de recursos.
Seguridad Mejorada: Integrar sistemas de seguridad para proteger a los residentes y la propiedad.
Comodidad y Control: Proveer interfaces intuitivas para el control de los sistemas del hogar


2. Investigación:
La domótica se refiere al conjunto de tecnologías aplicadas al control y la automatización inteligente de la vivienda, permitiendo una gestión eficiente de los recursos y una mejora en la calidad de vida de los usuarios. 
Mediante la integración de sistemas y dispositivos, la domótica permite la automatización de diversas funciones del hogar, como la iluminación, la climatización, la seguridad, y el entretenimiento, entre otros.
Algunas de las características y beneficios de la domótica incluyen:
Control Remoto: Posibilidad de gestionar los dispositivos y sistemas del hogar a través de smartphones, tablets, u ordenadores desde cualquier lugar.
Ahorro Energético: Optimización del uso de energía mediante la programación de dispositivos y el uso eficiente de recursos.
Seguridad: Implementación de sistemas de vigilancia, alarmas, y sensores que aumentan la seguridad del hogar.
Comodidad: Automatización de tareas rutinarias, como el encendido y apagado de luces o la regulación de la temperatura, para mayor confort.
Accesibilidad: Mejora de la accesibilidad para personas con discapacidades o movilidad reducida mediante el control automatizado de diversas funciones del hogar.
En resumen, la domótica integra tecnología avanzada en el entorno doméstico para crear hogares más inteligentes, eficientes y seguros.
Tutoriales y documentación

https://www.youtube.com/watch?v=RBJLDnhhgmM Maqueta de casa domotica utilizando placa arduino 
https://www.domoticadomestica.com/ Pagina Web en la cual podemos ver Análisis, Aplicaciones, Noticias, Tutoriales, Podcast, Foros y Productos relacionados a la Domótica.

**Segunda Documentación del proyecto.**
Descripción del Proyecto:
Inicialmente se creó un modelo de casa a escala utilizando melamina, pero posteriormente se decidió por cuestiones estéticas adaptar al proyecto una casa de muñecas a escala. En la maqueta de casa se instalaron los siguientes componentes:
2 placas de arduino UNO.
2 boards-CH340.
1 pantalla LCD 2x16 azul.
1 potenciómetro de 100k ohmios.
1 sensor de temperatura y humedad DHT-11.
1 sensor de movimiento ultrasónico HC-SR04.
1 sensor de humo y gas MQ-2.
1 timbre Raspberry Arm Arduino Hobb.
2 leds color rojo y verde. 
	Se dividieron los componentes entre las placas arduino, por lo que los códigos también debieron dividirse en dos partes. 
En la primer placa de arduino se insertaron los sensores de movimiento conectados a la pared del comedor de la casa, que cuando detectan un cuerpo a menor distancia que los 30 cm a los que se encuentra la pared de frente, activan el buzzer que tiene un tono definido por código, y un led rojo que está en el frente de la casa. Además, en el área de la cocina se encuentra un sensor de humo y gas, que cuando detecta niveles altos en CO2, encienden el buzzer con un tono diferente al anterior, y también activan un led rojo que titila para diferenciarse de la alarma de movimiento. 
En la segunda placa se encuentran el sensor DHT-11 de humedad y temperatura, y la pantalla LCD que muestra lo medido por el sensor, y se encuentra en el frente de la casa. Además, la pantalla requiere el uso de un potenciómetro que permite regular el voltaje que recibe el LCD y controlar el brillo del mismo. 
Por cuestiones de tiempo, se descarta en éste año la iluminación controlada por led y el uso de un servomotor con control remoto para abrir el garaje de la casa.

