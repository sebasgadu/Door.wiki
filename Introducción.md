## Antecedentes
En las industrias se requiere la optimización de las diferentes actividades, y hacer cada vez más eficientes los procesos  de producción, por lo tanto este proyecto se enfoca hacia el desarrollo de de una puerta de acceso rápido y seguro que permita el acceso a los diferentes cuartos y secciones de producción por medio de diferentes métodos, cómo acceso por clave, por medio de WiFi, o sensores.

La industrialización en las sociedades determina un factor muy importante para su desarrollo, por lo tanto estas han estado presentes durante mucho tiempo y han tenido un gran proceso de evolución. Antiguamente, antes de que se desarrollara gran parte de la tecnología electrónica, los procesos en las industrias eran muy rústicos, y la división de las diferentes secciones de producción se hacían por medio de puertas poco prácticas e incluso no se hacia un correcto aislamiento de las habitaciones o cuartos de refrigeración o almacenamiento. 

Poco a poco se fue desarrollando esta necesidad de separar diferentes secciones de producción, y de que sean secciones de acceso restringido, por lo tanto se desarrollaron puertas de seguridad pero eran pesadas y poco prácticas, lo cual impulso la implementación de tecnologías como el internet, la lectura de tarjetas NFC  o la lectura de sensores de movimiento.

En este proyecto se busca satisfacer esta necesidad de puertas industriales de acceso rápido y seguro, todo esto enfocado hacia mejorar y hacer más económico el proceso de producción en una empresa Bogotana que se encarga de la producción de estas puertas, pero los diferentes materiales de producción utilizados son importados, lo cual genera que los costos sean muy elevados y no se impulse el desarrollo de la industria nacional.

##Alcance

El sistema a diseñar se enfocará en lograr los siguientes objetivos:

* Utilizar un teclado matricial por medio del protocolo GPIO  para que la puerta tenga la opción de abrirse por medio de una clave.
* Utilizar un lector NFC para permitir el ingreso por medio de una tarjeta que utliza el protocolo SPI, y la puerta permita el ingreso a los diferentes usuarios que tengan el permiso de la empresa.
* Visualizar las diferentes órdenes que se le dan a la puerta por medio de una pantalla LCD 16*2 que se comunica por medio del protocolo I2C.
* Permitir el ingreso de la puerta por medio de una aplicación móvil que se conecta a WiFi y esta aplicación se comunica con el controlador de la puerta, y permite el ingreso, por medio del protocolo de comunicación UART.
* Implementar diferentes sensores, como sensor de presencia, sensor del zócalo, sensor de infrarrojo, por medio del protocolo GPIO.
* Implementar un circuito de control que me permita acceder al manejo del motor trifásico que se utiliza para abrir, cerrar o detener la puerta. 


