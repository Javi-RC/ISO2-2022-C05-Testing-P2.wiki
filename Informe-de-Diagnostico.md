# Resumen del estado inicial.

Tras realizar los tests correspondientes hemos obtenido una serie de informes, y tras analizar estos podemos concretar que los errores marcados pueden ser resueltos mediante un mantenimiento preventivo, ya que estos se basan principalmente en errores de estilo, nomenclatura.


# Definición del plan de mantenimiento


Nuestro criterio de prioridad se basa en el ámbito de uso, por ejemplo si la clase puede llegar a ser mas utilizada.


![image](https://user-images.githubusercontent.com/92325257/208944467-66a71543-a227-4336-b401-d4f5eb670b2e.png)

# Análisis de viabilidad

Todos los cambios son viables ya que no requieren muchas horas.


# Registros de aprobación de los cambios, correcciones y prioridad dada
El coordinador Enrique Javier Villar Cea ha dado permiso a Javier Rodriguez Castellano para crear los isuues
Tras la aprobación de los cambios la asignación y prioridad  queda dada por la siguiente imagen:

Asignación:

![image](https://user-images.githubusercontent.com/92325257/208945193-8755770f-7f11-46aa-8a06-68c91f85f55e.png)





# Asignación de las responsabilidades

El plan de mantenimiento comienza 21/12/2022 y acaba 22/12/2022.

Se creará un issue para cada una de las violaciones y tras cerrarlas se hará las ramas de mantenimiento y de está una para cada desarrollador.
Tras cerrar los issue se harán las pull request correspondientes y se comprobara que el mantemnimiento se ha realizado de forma satisfastoria mediante la comprobación de la cobertura inicial y final, ademas de las posibles violaciones que se mantengan en el proyecto.

#  Explicación de los cambios y correcciones que se han seleccionado

Hemos decidido elegir este tipo de cambios debido a que, para trabajar en el futuro con esta aplicación podría salir bastante problemas, por ejemplo:
* **Nombre de Clase:**
Tenemos el nombre por defecto de la clase 'App' lo cual evidentemente puede traer algún problema en el futuro. Esto se puede solucionar cambiando el nombre o borrando la clase.
* **Añadir/eliminar variables:**
En la primera versión del código tenemos bastantes métodos que no se han usado ni una sola vez, por ejemplo los métodos set de la clase Triangulo. Esto provoca que la cobertura sea mas baja.

* **Documentación de código:**
En la primera versión del código no hemos comentado absolutamente nada, lo cual traerá problemas en un futuro ya que, no nos acordaremos que hacen las funciones o si algún  programador nuevo entra al proyecto se le hará mas difícil entenderlo

* **Nombre de Variables:**
Tenemos bastantes variables sin nombres significativos, por ejemplo dentro de la clase de triangulo, los lados vienen nombrados solamente por 'a', 'b' y 'c'. Si bien nosotros sabemos que estas se refieren a los lados no podemos tener ningún tipo de garantía de que otro programador lo sepa, o que simplemente dentro de unos meses nos sigamos acordando. La solución a este problema sería cambiar el nombre de las variables por 'ladoA', 'ladoB' y 'ladoC' 

