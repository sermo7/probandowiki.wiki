En la actualidad, el proyecto consta de cuatro clases:

**Point**, maneja coordenadas de dos dimensiones, ofreciendo diversas funcionalidades
**User**, almacena un identificador, el nombre y apellido, controlando el formato del mismo y mostrando diferentes representaciones
**DecimalCollection**, maneja una colección de valores decimales de tipo double
**Fraction**, maneja fracciones matemáticas

Debido a petición de cliente, se requiere mejorar dichas clases:
**Point**: Cliente quiere poder modificar las coordenadas y además tener la posibilidad de añadir una tercera coordenada. Es por ello necesario la generación de dos nuevos métodos:
* Un método llamado _modificarCoordenadas(x,y)_ en el cual sea posible modificar las coordenadas actuales.
* Un método llamado _terceraCoordenada(x,y,z)_ en el cual sea posible introducir tres coordenadas. Con este nuevo método, sin la eliminación del método de dos coordenadas, cliente tendrá la posibilidad de introducir dos o tres coordenadas.

**User**: Cliente necesita tener la posibilidad de mostrar el nombre en mayúsculas y también la posibilidad de poder mostrar el nombre de manera completa, incluyendo los apellidos. Es por ello necesario la generación de estos dos nuevos métodos:
* _nombreMayus(nombre)_ el cual una vez pasado el nombre el mismo sea devuelto en mayúsculas de forma completa. Es decir, si se introduce Sergio, que devuelva SERGIO.
* _nombreCompleto(persona)_ el cual una vez se introduzca la instancia de una persona devuelva el nombre completo de la misma. Es decir, si se introduce persona1, que devuelva SERGIO MORATO VILLAR (en este caso persona1 era el nombre completo).

