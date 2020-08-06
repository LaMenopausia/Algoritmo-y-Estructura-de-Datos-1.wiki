**Fecha:** 22/05/2020, 26/05/2020, 29/05/2020

**Actividad:** Realizamos el quiz 3 (22/05/2020) y el quiz 4 (29/05/2020)

**Materia:**

# Algoritmos de Ordenamiento y Búsqueda

**¿Qué es un algoritmo?**
Secuencia de pasos para resolver un problema: Finito, estructurado, con entradas y salidas, no ambiguo.

**Características de un algoritmo**
* Finitud: terminar después de un finito numero de pasos
* Definitividad: cada paso es precisamente definido. No hay ambigüedad.
* Tiene una entrada bien definida
* Tiene una salida
* Eficacia: cumplir su propósito
* Determinación / unicidad
* Los resultados de cada paso se definen de forma exclusiva por la entrada y el resultado de lo anteriores pasos.

# Algoritmos de Ordenamiento
* Mantener listas de elementos en orden es importante para facilitar la búsqueda
* Hay muchos algoritmos para ordenar listas
* El objetivo principal es crear mejores y más eficiente, algoritmos de Ordenamiento

## Selection Sort
* Encuentra el nombre que viene primero en orden alfabético lo ordena y escribie en una segunda lista
* Tacha el nombre la lista original
* Continua el ciclo hasta que todos los nombres en la lista original han sido tachados y escritos en la segunda lista, que está ordenada.

## Bubble Sort
* Comienza en el extremo izquierdo de la lista y compara los dos primeros elementos, posiciones 0 y 1
* Si el de la izquierda es más alto, los intercambias y se vuelve al inicio de la lista
* Si el de la derecha es más alto, no lo hace y avanza una posicion, para comparar los siguientes 2 elementos, posiciones 1 y 2, y asi hasta finalizar la lista

## Insertion Sort
* Parte de una lista parcialmente ordenada, y compara el elemento que no calza luego de seleccionar la lista con la que va a empezar.
* Toma un elemento y lo compara con los elementos anteriores a él.
* Realiza swaps hasta que queda entre un elemento mayor y uno menor a el.

## Shell Sort
* Toma el primer elemento y lo compara con uno de la lista, calculando la posición con una formula.
* Los intercambia de ser necesario.
* Al terminar la lista, vuelve al inicio, pero a cambia la formula, para que la distancia entre los 2 elementos seleccionados disminuya.
* Asi hasta acomodar la lista.

## Merge Sort
* Cortar la lista por la mitad
* Primero ordena la mitad izquierda, aplicándole el merge sort como si fuera la lista original, al igual con la lista de la derecha
* Luego une las 2 mitades ordenadas en una lista y así queda ordenada
* Es recursiva

## Quick Sort
* Es el algoritmo de ordenamiento más popular.
* En la mayoría de las situaciones es el más rápido (en memoria de ordenamiento)
* Funciona dividiendo una lista con un dato central(pivot), luego toma el primer y ultimo elemento y los compara con el pivot, si el de la izquierda es mayor que el pivot y el dato de la derecha es menor, se hace el swap.

## Radix Sort
Radix significa la base de un sistema de números
* Diez es la raíz del sistema decimal (base-10)
* Dos es la base del sistema binario (base-2)

**Funcionamiento**
* Radix sort desmonta el numero en dígitos y organiza los elementos de datos de acuerdo con el valor de los dígitos.
* Observa los números como una composición numérica y los descompone según su base.
* Utiliza el doble de memoria que el quicksort.

# Algoritmos de Búsqueda:
**Solo funcionan en estructuras ordenadas**

## Binary Search
* Compara el elemento de entrada con el medio de la lista.
* Si el elemento de entrada coincide, devolver el índice a ese elemento
* De lo contrario, ejecuta el algoritmo con al sublista derecha o izquierda, dependiendo de si el valor de entrada es mayor o menor que el elemento medio de cada sublista

## Interpolation Search
* Modificación de búsqueda binaria
* En cada paso intenta calcular dónde está el número puede ser.
* Basado en la idea de buscar una persona en el directorio telefónico. Si estás buscando a Bob, sabes debería ser al principio.

## Hash Search
* Mapea grandes conjuntos de datos a pequeños conjuntos.
* Es un método de búsqueda rápido
* La función hash permite buscar y asignar un índice a un valor.
* Puede asignar varias claves al mismo índice
* Cada ranura en la tabla hash ha asignado un conjunto de datos

### Modular Arithmetic
* Usa un número primo
* Índex es el residuo de dividir la clave entre un número(módulo).

### Mid-Square Method
* Ajusta el valor clave
* Toma los dígitos del medio r del resultado
* Da un valor entre 0 y (2 ^ r) -1

### Truncation method
* Ignora parte del dato y use el resto como índex de lista.
* No es necesario obtener números sucesivos.

### Folding method
* Divide la llave en partes
* Combine estas partes (podría estar utilizando el operador / * + -)