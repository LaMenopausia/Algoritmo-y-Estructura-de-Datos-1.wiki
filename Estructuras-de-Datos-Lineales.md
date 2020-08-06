**Fecha:** 13/05/2020, 15/05/2020 y 20/05/2020

**Actividad:**

**Materia:**

# Estructuras de Datos Lineales

**A-D-T:** Tipo de dato abstracto (objeto) que posee tipos de operaciones, es una abstracción matemática.

**Ejemplos:** 
* Integer
* Boolean
* Double

**Pensando en ADT's tenemos**
* Listas
* Colas


**Como cualquier otro tipo de datos, ADT también tiene operaciones asociado:**
* Insert
* Remove
* contains

## Arreglos
* Son objetos en un grado muy limitado.

**Codigo**

int[] a;
int a[];

int[] a = new int[10];
int[] b = {5, 4, 2, 1};

## Matriz
Puede pensarse como una arreglo bidimensional o un arreglo
de arreglos

**Codigo**

int [][] nums = new int[5][4];

## Lista Enlazada

* Una estructura de datos lineal donde cada elemento (nodo) es un
objeto separado y no necesariamente adyacente en la memoria.
* **Una estructura de datos dinámica**
* El número de nodos no es fijo.
* Una lista enlazada puede crecer y reducir su tamaño
* Cualquier aplicación que tenga que tratar con un número desconocido de objetos necesitarán usar una lista enlazada.


Un nodo contiene un espacio para almacenar datos que es una referencia a otro nodo. Así es como se enlazan los nodos.

Por lo tanto, cada nodo se compone de datos y una referencia a
otro nodo en la lista.

El último nodo de la lista "apunta" a null

## Lista doblemente enlazada

* La ventaja es que facilita la navegación hacia atrás de la lista. Ya que cuenta con navegación hacia adelante y hacia atras
* Cada nodo tiene dos referencias a otros nodos en lugar de uno. El primero es un enlace al siguiente nodo, como una simple lista y el segundo es un enlace a el nodo anterior.

## Lista Circular

* Si cambiamos la referencia del último nodo para apuntar al primer nodo, tendremos una lista circular.
* Podemos recorrer toda la lista a partir de cualquier nodo.

## Pila
* Una pila permite el acceso a un solo elemento de datos: el último elemento insertado.
* Si elimina este elemento, puede acceder al penúltimo elemento insertado, y así sucesivamente.
* Naturaleza LIFO (último en entrar, primero en salir)
* Los procesadores usan pilas intensivamente.
* Los compiladores usan pilas para interpretar el lenguaje de programación.

**Stack tiene tres operaciones principales:**
### Pop: 
Elimina el elemento en la parte superior de la pila.

### Push: 
Agrega un nuevo elemento en la parte superior de la pila.

### Peek: 
Obtiene el elemento en la parte superior sin eliminarlo.

No hay otra forma de atravesar la pila, solo a través del empuje
y operaciones pop.

## Colas
* Similar a una pila pero sigue una naturaleza FIFO (primero en entrar, primero en salir).
* Internamente, el sistema operativo utiliza colas de forma intensiva(colas de impresión, entrada de teclado).

**La cola admite tres operaciones principales:**
### Enqueue: 
Agregue un elemento a la parte posterior de la cola.
### Dequeue: 
Eliminar un elemento del frente.
### Peek: 
Coloca el elemento del frente sin quitarlo.

## Colas de prioridad

* Es un más especializado Estructura de datos que un cola o una pila.
* Es una herramienta útil en un sorprendente número de situaciones
* Como una cola normal, tiene una parte delantera y una trasera.
* Los elementos se eliminan de el frente.
* Poner en cola un artículo es diferente. Los artículos son ordenado por una llave.
* Se insertan elementos en la posición adecuada para mantener orden.