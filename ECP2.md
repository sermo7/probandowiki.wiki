## DESCRIPCIÓN
***
En la actualidad, cliente ha pedido mejorar el **[proyecto ECP2](https://github.com/miw-upm/SPAI/wiki/Ecp2)**, el cual se recuerda que consta de cuatro clases:

*  **Point**: la maneja coordenadas de dos dimensiones, ofreciendo diversas funcionalidades
*  **User**: la cual almacena un identificador, el nombre y apellido, controlando el formato del mismo y mostrando diferentes representaciones
*  **DecimalCollection**: la cual maneja una colección de valores decimales de tipo double
*  **Fraction**: la cual maneja fracciones matemáticas

Debido a **petición de cliente**, se requiere mejorar dichas clases:

* **Point**: Cliente quiere poder modificar las coordenadas y además tener la posibilidad de añadir una tercera coordenada. Es por ello necesario la generación de dos nuevos métodos:
   1. Un método llamado _`modificarCoordenadas(x,y)`_ en el cual sea posible **modificar** las coordenadas actuales.
   2. Un método llamado _`terceraCoordenada(x,y,z)`_ en el cual sea posible **introducir tres coordenadas**. Con este nuevo método, sin la eliminación del método de dos coordenadas, cliente tendrá la posibilidad de introducir dos o tres coordenadas según desee.

* **User**: Cliente necesita tener la posibilidad de mostrar el nombre en mayúsculas y también la posibilidad de poder mostrar el nombre de manera completa, incluyendo los apellidos. Es por ello necesario la generación de estos dos nuevos métodos:
   1. _`nombreMayus(nombre)`_ el cual una vez pasado el nombre el mismo sea devuelto en **mayúsculas**. Es decir, si se introduce Sergio, que devuelva SERGIO.
   2. _`nombreCompleto(persona)`_ el cual una vez se introduzca la instancia de una persona devuelva el **nombre completo** de la misma. Es decir, si se introduce persona1, que devuelva SERGIO MORATO VILLAR (en este caso persona1 era el nombre completo).

* **DecimalColection**: Cliente necesita tener la posibilidad de conocer el menor de la colección de números y también de saber la media de dicha colección. Es por tanto necesaria la creación de los métodos:
   1. _`menorColec(lista)`_ el cual una vez pasada la lista **devuelva el menor número** de ella. 
   2. _`meediaColec(lista)`_ el cual una vez pasada la lista **devuelva la media** de ella.

* **Fraction**: Cliente necesita conocer dentro de esta clase si una fracción es propia o impropia, sumar dos fracciones y también necesita comparar dos fracciones, con el objetivo de conocer cuál es mayor de las dos. Es por ello necesario añadir los siguientes métodos a la clase:
   1. _`esPropia(fraccion)`_ el cual una vez pasada la fracción **devuelva si es propia o no**. Las fracciones propias son aquellas cuyo numerador es menor que el denominador, y las fracciones impropias el resto.
   2. _`sumar(f1, f2)`_ el cual una vez pasadas dos fracciones **devuelva la suma de ellas**.
   3. _`mayorFraccion(f1, f2)`_ el cual una vez pasadas dos fracciones *devuelva la mayor de las dos**.
