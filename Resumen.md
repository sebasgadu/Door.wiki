# Control Automático de Puerta Rápida Enrollable
## Resumen

El proyecto se desarrolló en la Universidad Nacional de Colombia, en la asignatura de Electrónica Digital 2. La empresa ENGICOLD se encarga de la producción de puertas industriales rápidas enrrollables, las cuales tienen un precio muy elevado de 16'000.000 de pesos a 18'000.000 de pesos importadas, la empresa ENGICOLD las fabrica con precios más económicos desde los 6'000.000 de pesos a 8'000.000 de pesos, utilizando entre los dispositivos para su funcionamiento un PLC, una fuente de 24 Voltios y un temporizador, los tres dispositivos tienen un precio elevado y un funcionamiento que no permite programar dispositivos externos que son necesidades que están teniendo los clientes. 

Los clientes de ENGICOLD y la empresa misma, ven la necesidad de poder abrir la puerta mediante tarjeta NFC, wifi y clave, por lo tanto, se desarrolla este proyecto con el propósito de reducir costos y permitir la modificación de las características mediante las cuales la puerta va a abrir.

La solución que plantea el proyecto es la programación de los periféricos deseados en un Lattice Micro 32, implementado en una FPGA presente en una tarjeta Nexys 4, entonces se desarrolla el proyecto solucionando a los problemas de acceso con la clave, wifi y tarjeta NFC, adicional a ello, se evita el uso del PLC, temporizador y fuente de 24 Voltios, de esta manera se da solución probada a los planteamientos propuestos, que son reducción de costos y flexibilidad de características que se ofrecen al producto.

![Nexys 4 en la cual se implementa el código](https://www.dropbox.com/s/2xpg2x5fd3v3hyw/Nexys4DDR.png?dl=0)

