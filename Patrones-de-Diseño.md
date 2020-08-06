**Fecha:** 06/03/2020

**Actividad:** Hicimos Quiz sobre UML y SDLC, revisamos la especificación de la tarea 2

**Materia:**

## Patrón Creacional: 
Lo que hace es abstraer el proceso de instanciación: tratamos de lograr que el sistema en general sea independiente del proceso mediante el cual los objetos se crean, componen o se representan.

**Tiene 2 enfoques:**

Encapsular el conocimiento acerca de las clases concretas que el sistema usa.
Esconde como las instancias de las clases que se crean y se construyen/trabajan en conjunto.

### Propósito de Singleton:
Asegurarnos que la clase tiene sólo una instancia y provee un punto de acceso global a esta instancia.
Se asegura de que no se puedan crear varias instancias.

### Abstract Factory:
**Propósito:** provee un interfaz para crear familias de objetos relacionados o dependientes, sin especificar su clase concreta.
Normalmente una sola instancia de Concrete Factory, se crea un runtime.

## Patrones Estructurales:
Como las clases y los objetos se componen para formar estructuras mas grandes.
Describe formas de componer objetos para realizar nuevas funcionalidades.
Cambia la composición en runtime.

## Facede:
**Propósito:** Proveer una interfaz unificada para un conjunto de interfaces del subsistema. Facade define un nivel de interface más alto, que hace más fácil el utilizar el subsistema.

**se aplica cuando:**
queremos proveer de una interfaz sencilla a sistemas complejos.
Se quiere dar una vista sencilla, por defecto.
Cuando hay muchas dependencias entre cliente y las clases implementadas. Esto desacopla al cliente del subsistema.
Se define un punto de entrada al subsistema, mientras que también se esconde la complejidad.

**Consecuencias:**
Escuda al cliente de usar el subsistema.
Genera una relacion de bajo acople.

### Adapter:
Permite convertir la interfaz de una clase a la de otra que el cliente espera. Adapter permite que las clases trabajen en conjunto cuando normalmente no se podría por incompatibilidad de interfaces.

## Patrones de Comportamiento:
Se encargan de describir cómo se deben comunicar entre clases y objetos para tener nuevas funcionalidades.
Se tratan con los algoritmos, y  la asignación de responsabilidades entre objetos.
Permite concentrarse en la conexión entre objetos.

### Observer
Cuando hay una dependencia de uno a mucho, que estos muchos desean saber de un cambio en el subjet.

**Colaboraciones.**
Concrete Subject notifica a los observadores cuando ocurre un cambio.

Aplica cuando la abstracción que tratamos de hacer tiene 2 aspectos: un objeto que depende de otro.
Cuando un objeto requiere que otros cambien  no se sabe cuántos otros hay.
Cuando un objeto debería poder notificar a otros sin asumir quienes son.

## Patrón de Arquitectura
**Patron MVC (model view controller)**

**Modelo:** Almacenamiento, base de datos.