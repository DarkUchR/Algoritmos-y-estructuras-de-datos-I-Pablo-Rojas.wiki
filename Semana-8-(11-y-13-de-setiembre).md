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
