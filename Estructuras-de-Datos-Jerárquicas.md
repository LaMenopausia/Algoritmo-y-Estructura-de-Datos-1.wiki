**Fecha:**

**Actividad:**

**Materia:**
# Estructuras de Datos Jerárquicas


**¿Qué es un árbol?**

* Un árbol consta de nodos conectados por aristas.
* Los nodos se representan como círculos y los bordescomo líneas que conectan los círculos
* Al igual que en las linked-list, los nodos están compuestos de datos y referencias (aristas) a otros nodos
* Dado que los árboles son entidades matemáticas,hay muchos conocimientos teóricos sobre arboles.

**Hay muchos tipos de arboles:**
* Binary trees
* Heap trees
* AVL
* Splay
* B, B+, B*
* Expression trees
* N-ary trees

**Terminologia**
* El nodo que está al tope del árbol es la raíz y no puede tener más de 1.
* Un nodo sólo puede tener un padre.
* Cuando un nodo no tiene hijos es un nodo hoja.
* Los Nodos que tienen en mismo padre son nodos hermanos.
* Largo de la ruta es la cantidad de aristas que hay para llegar al nodo.
* La profundidad de un nodo es la cantidad de aristas que hay desde el nodo hasta la raíz.
* Altura de un nodo es el largo desde el nodo hasta la hoja más baja.
* Para “recorrer el árbol” debo haber visitado todos sus nodos.
* Árbol desbalanceado es aquel donde hay muchos más niveles de un lado que del otro.

## Arboles Binarios
* Cada nodo tiene máximo 2 hijos.
* Los dos hijos se llaman hijo izquierdo y el hijo derecho

## Árboles Binarios de Búsqueda
* No puede tener nodos con el mismo valor.
* El hijo izquierdo debe ser menor que el nodo padre y su hijo derecho debe ser mayor que el nodo padre.
* Se pueden implementar con arreglos,listas enlazadas o “con estructuras de datos enlazadas”.

## Arboles AVL
* Cada nodo tiene máximo 2 hijos.
* La altura de un árbol AVL es igual a el largo del árbol-1. 
* Factor de balanceo = altura del subárbol derecho - subárbol izquierdo, los valores deben estar entre (-1,0,1).
* Si el arbol se desbalancea, se deben hacer rotaciones para acomododar los nodos y que quede balanceado

## Splay Tree
* Implementación más eficiente para reducir el tiempo de acceso: cada vez que se visita un nodo el nodo pasa a ser la raíz (no hay altura ni balanceo).
**Tiene varios tipos de rotaciones:** 
* Zig
* Zag
* Zig-Zag
* Zag-Zig
* Zig-Zig
* Zag-Zag

## Heap
* Tradicionalmente, una cola prioritaria puede ser implementado con matrices o lista vinculada
* Hay un tipo especial de árbol que se puede utilizar para implementar una cola prioritaria: Heap


**Un heap es un árbol binario con lo siguiente caracteristicas**
* Está completo
* Implementado como un arreglo
* Satisface la condición del heap

## N-ary Trees
* Como su nombre lo indica, en un árbol n-ario, cada nodo puede tener un arbitrario numero de hijos.
➔Son definitivamente más difíciles de implementar que los árboles binarios
➔También llamados árboles no binarios, general árboles o árboles k-ary