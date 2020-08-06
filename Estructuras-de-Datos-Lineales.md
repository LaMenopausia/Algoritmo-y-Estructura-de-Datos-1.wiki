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

