**Fecha: 26/2/2020, 28/02/2020, 4/03/2020**

**Actividad:** Hicimos Quiz el 26/02/2020 sobre POO.

**Materia:**

# Diagramas de Clases y Patrones de Diseño.
**UML**
Notación formal, para el desarrollo de software.

**SDLC:** 
Ciclo de vida del desarrollo de software.

**Booch:**
OOSE (Object Oriented Software Engineering)
OMT
(Todos tenían sus debilidades y sus fortalezas)
Los creadores de los pasados modelos para el desarrollo de software, se unificaron para unir fuerzas y convertirlo en un solo modelo. 

En 1996 salió la primera versión de UML.

## Propuesta conceptual

**¿Porque modelamos?**
Comunicar la estructura y el comportamiento que va a tener el sistema.
Puedo ver cual es la estructura del sistema.
Ver y controlar la estructura del sistema.
Porque es una técnica de ingeniería bien aceptada.

**Un modelo:**
Simplificación de la realidad == Abstracción.

**UML está compuesto por 3 tipos de modelos:**
* Funcional.
* Objeto.
* Dinámico.

**Diagrama de Clases:**
También conocido como vista estática.
Captura la estructura de los objetos.

**Estrutura. (Representación de una clase)**
* Nombre de la clase.
* Los atributos.
* Los métodos.



Relaciones en diagrama. (Class Diagram)

Asociación
Diferencia entre composición y agregación.



**Realizacion:** 
Describe la forma en la que se puede 

**Herramientas:**
Se puede generar código a partir del diagrama (foward engineeting) y también se puede generar un diagrama a partir del código existente.

**Algunas son:**
* Microsoft Visio
* Lucid Chart
* Eclipse plug-ins
* IBM RSA



## Object -Oriented Desing

Se puede resolver los problemas de diferentes maneras.

Existen principios que nos acercan a el buen manejo de POO.Sean buenas practicas, tecnicismos…
El OOD es un proceso que ayuda a crear “Buenos” diseños para OOP

El proceso de OOD empieza cuando el proyecto tiene luz verde, que es cuando el proyecto el factible dado su presupuesto definido.

**¿Qué es Scrum? (Investiga)**

El OOD tiene una serie de pasos, el primero es el Modelado Conceptual.
Se inicia comprendiendo el problema al que se enfrenta.
Este modelo puede ser como se quiera, mientras esto ayude a comprender el problema.

**Fase del Análisis.**
Se hace un análisis profundidad para comprender lo que tengamos que hacer. Muchas veces no se sabe lo que realmente quiere nuestro cliente.
Para esto se puede usar se puede usar el concepto de “historia de usuarios” o usar “stories”.
Una historia de usuario son formas simples de recolectar requerimientos.
Como usuario quiere subir fotos.
Cómo administrar quiere aprobar las fotos antes de que el cliente las suba, para asegurarse de que son apropiadas.
Crear prototipos, es una versión básica de la solución o el sistema que se quiere construir. El objetivo de los prototipos es la retroalimentación.

**Fase final, Diseño:**
Con los datos recopilados anteriormente, se puede empezar el diseño. La salida de esta fase es el diagrama de clase.
Identificar las clases: ponerle especial atención a las historias de usuarios.
Identificar asociaciones: ver la manera en que las clases interactúan entre ellas. Encontrar asociaciones es útil en ver si alguna se puede remover, o se tiene que añadir alguna nueva. Nunca debe existir una clase sin conexiones, porque entonces la clase no funciona para nada.
Identificar atributos y métodos: Se marcan los sustantivos para las clases, adjetivos para los atributos, y verbos para los métodos (no es definitivo , pero ayuda para la primera versión del diagrama)





## Patrones de Diseño:

Un patrón es una “regularidad discernible” en el mundo, o de un diseño artificial.
“No reinvente la rueda”, ya hay cosas hechas que puede utilizar.

**Que es un patrón?** Es una solución general, reutilizable, para un problema común en un contexto específico.

Un patrón contiene la descripción de cómo se comunican las clases o los objetos que están personalizados.

Un patrón puede ser una buena práctica, o una solución probada para un problema.

Algo nuevo generalmente no es un patrón pues debe haber sido probado anteriormente.

**Historia:**
Primer catálogo de patrones de diseño, Erich Gamma, gang of four.
Recopilaron las mejores prácticas conocidas informalmente por la mayoría de ingenieros. Propusieron patrones de diseño por ellos mismos.

Los patrones se pueden clasificar en 2 criterios: Propósito y Alcance (scope).
Propósito es lo que hace el patrón para solucionar el problema. El alcance, se refiere a si el patrón aplica a clases, o a objetos. Diferencia: la clase está antes del runtime, en objetos es durante el proceso de ejecución.

**Existe el patron** 
* Creacional
* Estructural
* Comportamiento
