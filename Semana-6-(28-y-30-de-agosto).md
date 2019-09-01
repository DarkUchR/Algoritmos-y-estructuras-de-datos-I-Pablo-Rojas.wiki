28/08/19

**Tipos de datos abstractos**

* Son grupos de objetos juntos con un grupo de operaciones, comúnmente matemáticas pero no incluyen información sobre como implementarlas.

**Datos primitivos**

* Son los enteros, reales y booleanos, se llaman primitivos ya que no se pueden descomponer y tienen operaciones asociadas.

**Tipos de datos abstractos(ADT)**

* Son las listas, colas, grafos, arboles, conjuntos. También tienen operaciones asociadas como añadir, borrar, contener.

* ¿Como se implementan? 

* Son implementados mediante clases con métodos y atributos.

> ADT no es un concepto orientado a objetos, sino es una estructura compleja como una interface o clase con algunas características.

> El programador decide cuales operaciones utilizar en un ADT, y no es necesario que el usuario vea los detalles de implementación, solo necesita la funcionalidad.

**Arrays**

* Son de extensión limitada, no poseen palabras claves para definirlo, en la práctica se crea una colección de objetos, cuando uno lo declara tiene un tipo fijo o una clase pero no pueden cambiar de largo, queda igual a como se declara. Algunas de sus limitaciones son que para cambiar de tamaño hay que crear un nuevo array y pasarle los datos que tiene el otro, a la hora de cambiar de un array a otro se puede indicar en que posición dejarlo, si no se quiere perder datos se debe mover cada posición manualmente.

**Matrices**

* Es un array de varias dimensiones, para añadir un dato se usa:

`matriz[fila][columna]`

**Listas enlazadas**

* Es una estructura de datos lineal donde cada elemente(nodo) es separado del objeto y no necesariamente adyacente en la memoria, una estructura de datos dinamica(puede cambiar de tamaño), el numero de nodos no está fijo, puede crecer o encoger, un nodo contiene el dato de su posición y la referencia a otro nodo, el último nodo apunta a _null_.

`this.head = null`

* La cabeza de la lista no apunta a nada, quiere decir que está vacía

`head.next = null`

* Debería de apuntar a vacío cuando se añade solo el primer elemento.

* Para insertar se crea una instancia, para mejorar el desempeño se puede añadir una referencia del primer nodo hasta el último.

**Listas doblemente enlazadas**

* Es una variación de la lista simple, se puede navegar hacía atrás, cada nodo tiene dos referencias next y prev, la última nos ayuda a movilizarnos hacía atrás, al añadir un dato debemos cambiar los prev y los next, al igual que para la lista simple podemos agregarle una referencia del primer nodo hasta el último nodo.

30/08/19

**Listas circulares**

* Es una lista en la cual el último elemento se puede devolver al primero, cuando utilizar listas circulares:

1. Cuando se necesita ir y volver rápido del final de la lista.

2. Si la lista está ordenada se puede usar el método `InBetween()`

3. Puede ser más eficiente para tareas más específicas.

> Se pueden combinar todos lo tipos de listas.

**Filas**

* Permite acceder a solo un ítem, el último que se ingreso(LiFo, last in, first out) si se elimina este elemento se puede acceder al penúltimo, los procesadores usan filas constantemente, muchos algoritmos los necesitan, los compiladores usan filas para interpretar las expresiones de los lenguajes de programación.