11/09/19

**Algoritmos de ordenamiento**

* ¿Cómo se puede describir la eficiencia cuando comparamos algoritmos de ordenamiento?

* Asociando la eficiencia de cada algoritmo debido al numero de elementos en la lista que son medidos, por ejemplo, cuanto tardaría un algoritmo en insertar un número en la posición 500, si tiene que recorrer todos los elementos o se salta algunos.

**Tipos de algoritmos de ordenamiento**

_Selection sort_

* Tenemos una lista de nombres y preguntamos como ordenarlo en orden alfabético, se resuelve: 

1. Encuentre el nombre que viene primero en orden alfabético y coloquelo en otra lista.

2. Tache ese elemento de la lista antigua.

3. Continué el ciclo hasta que queden todos los elementos de la lista en la nueva lista ordenados.

* consideración de espacio, mover hacia una segunda lista necesitaría de más espacio, un leve ajuste implica un intercambio de elementos

![Ejemplo selection sort](https://www.myassignmenthelp.net/images/selection-sort-example-1.jpg)

_Bubble sort_

* Ordena el par de la lista pero solamente con el de la par, se inicia con la izquierda, se resuelve:

1. Empieza comparando la posicion 0 y 1.

2. Si el de la posicion 0 es más alto que el del 1 entonces se cambian, sino no se hace nada.

3. Seguidamente se suma 1 en cada posición y se compara.

4. Se repite el ciclo hasta finalizar.

5. Cuando se ordena la primer vez, se vuelve a repetir todo el proceso desde comparar el 0 y el 1.

![Ejemplo de Bubble sort](https://procomsys.files.wordpress.com/2018/06/bubblesort.png)

_Insertion sort_

*Va comparando el más pequeño, si el siguiente es más pequeño no se cuenta de nuevo, se resuelve:

1. Compara el 0 y el 1.

2. Los mueve en caso de tener que hacerlo, empieza a comparar con el 1 y el 2. Luego si el 2 fue menor que el 1, se devuelve a comparar el que ahora esta en la posición 1 con el de la posición 0.

3. Así sucesivamente hasta que empieza desde un indice muy alto debido a que ya varios están acomodados y no hay más pequeños.

4. Es más rápido que el bubble sort.

![Ejemplo de insertion sort](https://cdncontribute.geeksforgeeks.org/wp-content/uploads/insertionsort.png)


13/09/19

**Shell Sort**

* Está basado en el insertion sort, pero añade nuevas características que afectan enormemente su productividad, es buen algoritmo para arrays o listas de tamaño mediano. Se resuelve:

1. Dividimos la lista o el array en 2.

2. Utiliza el primer elemento y el primero de la división hecha, así sucesivamente.

3. Los va intercambiando conforme al tamaño.

4. Al final compara de derecha a izquierda directamente hasta que quede completamente ordenada, puede pasarla varias veces en este método.

![Ejemplo de shell sort](https://3.bp.blogspot.com/-AS16bn7LvNU/Vld6CbE0jsI/AAAAAAAAA_Y/ig2BD4Ojgls/s1600/metodo-de-ordenamiento-shell.jpg)