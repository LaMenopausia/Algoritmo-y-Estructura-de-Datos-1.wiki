**Fecha:** 14/2/2020 y 19/2/2020

**Actividad:** Comimos un chocolate y hice un resumen de la lección pasada.

**Materia:**

# **POO**

**Palabras claves:** Atributos, comportamientos.

## **Paradigma:**
Es el estilo fundamental de la programación.
Forma de construir la estructura y elemento sobre programas computacionales.
Es la forma como el lenguaje ve al mundo.

* ### Funcional:
Matemáticas y funciones para tratar de interpretar el mundo real. EJ: Scheme, Lisp, F#

* ### Imperativo:
Trata de modelar el mundo con pasos, comandos y estructuras. EJ: C, C++, PHP

* ### Lógico:
Se basa en los conceptos de lógica matemática (axioma, reglas de inferencia y queries), se trabaja con el concepto de unificación. EJ: Prolog

* ### Objeto:
El mundo real está moldeado en objetos. EJ: C++, C#, SmallTalk


# **POO**

Diseñar software para arreglar un problema de la vida real. Definir atributos y comportamientos de un objeto.

Conceptos Importantes:
* ### Abstracción:
Interpretación o representación.
Es una representación inexacta de la realidad
Abstracción es la capacidad de los humanos para crear representaciones de la realidad.
Excluir los detalles no relevantes, para enfocarme en lo que realmente importa.
Es la forma en la que le damos solución a un problema de la vida real, pero a nuestra manera.
* ### Encapsulación
Empaquetamos atributos y comportamientos en los objetos.
Asignar un bloque de memoria para asignar el objeto que se está declarando.
Los objetos tienen la capacidad de esconder información.
Empaquetar información de los objetos, para que no sean de acceso público.
* ### Clases
Plantilla, o molde.
Como deberia de verse un objeto una vez este hecho.
Las clases definen los atributos y los métodos de un objeto.
* ### Atributo
Características cualificables y cuantificables.
* ### Método
Definen la interfaz de un objeto.
Solo puede interactuar con la interfaz.
Intercambio de mensajes.
* ### Instancia
Crear un objeto a partir del molde (clase).
Una instancia(Objeto de ejecución) == Clase(Molde)
Instancia y objetos son entidades por separado.
Método se ejecuta específicamente en una instancia, pero si se utiliza la misma clase.
* ### Herencia
En la vida real existe la jerarquía, por ejemplo un árbol genético
Cada familia comparten atributos y métodos.
Las clases pueden compartir atributos y métodos usando herencia. Básicamente una relación padre-hijo, la clase padre se llama clase base o superclase y la clase hija se conoce como clase derivada o subclases.
La subclase aparte de heredar los métodos y atributos, puede  modificarlos, añadir o eliminar métodos y atributos de la clase padre.
La herencia es una buena forma de reutilizar código. Al inicio será difícil pero eventualmente es natural. 
* ### Polimorfismo
Está bastante relacionado a herencia. No existe el polimorfismo si no existiera la herencia.
Permite tratar diferentes objetos como si fueran lo mismo.
Una subclase puede modificar los métodos que hereda de la padre. Esto se llama sobreescritura; modificar el código interno de un método que yo heredé de un padre. Se definió un método abstracto: es el que en una clase padre se define pero no tiene un funcionamiento, hasta que una clase hija le define el funcionamiento, el opuesto es el método concreto.
* ### Herencia + sobreescritura = polimorfismo.
Si yo llamo un método cuando estoy heredando, se está llamando a la copia mía.
* ### Sobrecarga y sobreescritura son cosas diferentes:
La sobrecarga es la capacidad de, en una misma clase, tener 2 o mas métodos con el mismo nombre, pero con diferentes atributos o parámetros. Varios métodos que se llaman igual pero con diferentes parámetros, diferentes returns.

## **Modularidad**
Permite hacer un agrupamiento lógico de abstracciones relacionados.
Agrupamiento de clases.
Cada grupo es un módulo reutilizable, que puede usarse desde diferentes módulos  clases.
Con la modularidad se aplica el “divide y vencerás”, se evita el “copy-paste” de código que se necesita reutilizar.
Diferentes lenguajes tienen esta característica pero se llama de formas diferentes.
Ide
