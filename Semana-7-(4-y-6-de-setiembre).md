4/09/19
**Operaciones principales de las listas**

1. Pop: Lee el elemento y lo elimina.

2. Push: Añade un nuevo elemento al inicio de la fila.

3. Peek: Lee el elemento sin borrarlo

> Uno crea una lista propia solo cuando el problema es muy particular.

**Colas**

* El primero en llegar es el primero en salir, se inserta al final de la cola y se saca el primero de la cola, sus principales métodos son:

1. Enqueue: Inserta al final de la cola.

2. Dequeue: Lee el elemento del frente y lo elimina.

3. Peek: Lee el primer valor.

* Se pueden utilizar colas de prioridad donde priorizamos lo que más necesitamos. Los SO utilizan colas más complejas, se trabaja con un maxsize para acomodar los datos, las posiciones se dan de la manera > front % maxsize.

* Utilizamos el # de items, el rear es el elemento que va a salir, cuando solo hay un elemento la cola y la cabeza son el mismo nodo, a la hora de insertar otro elemento la cola pasa a ser el nuevo nodo y el siguiente del que fue la cola pasa a ser el nuevo nodo.

**Colas de prioridad**

* Es una estructura de datos más especializada que una cola o una fila, es muy útil para situaciones numéricas, los item son ordenados con llaves, el item con la llave más baja esta siempre al frente; como problema tiene la incersión de datos.

**Algoritmos**

* Es una secuencia de pasos finitos para poder resolver un problema, es una colección ordenada de operaciones que no son ambiguas y que se ejecutan en un tiempo finito. Características:

1. Entrada bien definida.

2. Cada paso está bien definido, sin ambigüedad.

3. Termina después de una cantidad finita de pasos.

4. Tiene una salida.

5. Son efectivos, cumplen su propósito.

6. Son deterministicos, con una misma entrada tienen una misma salida.

**Análisis de algoritmos**

* Es un método de estimar el tiempo de consumo de un algoritmo.

**Porqué analizar un algoritmo**

* Para encontrar el algoritmo que mejor trabaje en nuestro proyecto, descubre las características de un algoritmo en torno a la idoneidad, predice el tiempo de respuesta del algoritmo, clasifica problemas y algoritmos por dificultad, predice comportamientos, sirve para entender y mejorar implementaciones de algoritmos.

**Que factores lo afectan**

1. CPU

2. Compilador

3. El lenguaje de programación

4. El Sistema Operativo

5. El desarrollador

6. Tamaño de entrada

7. Aplicaciones que corren en la PC

**Como comparar un algoritmo con otro**

1. CPU

2. Espacio(Disco/memoria)

3. Ancho de banda

4. Recursos periféricos

5. Otros recursos de la PC

6/09/19

**Buenas o malas mediciones**

1. Empírico: Benchmark

2. Simulacional: Datos simulados y pruebas de casos

3. Analítico: Modelo matemático de tiempo y espacio.

> El mejor modelo es el analítico en el cual nos basamos en tiempo de ejecución y posición y gasto de memoria.

* Complejidad de tiempo:

1. clasifica un aproximado tiempo tomado por un algoritmo

2. Representa el algoritmo en función de tamaño de entrada

3. Se centra en operaciones dominantes, las que producen más operaciones primitivas

4. Se estima contando las instrucciones elementales.

5. Analiza el rango de crecimiento de la función.

> El tiempo se puede medir como tiempo real, tiempo del CPU o numero de instrucciones ejecutadas

**Velocidad del reloj (CPU)**

* Frecuencia como corre el CPU, está medida en Hz o GHz, mayor frecuencia es mayor clokc rate, también cuantas instrucciones puedo ejecutar por ciclo de reloj. 

**Rendimiento del CPU**

* Ciclos por instrucción, instrucciones por ciclo, instrucciones por segundo e instrucciones elementales vs instrucciones compuestas.

**Instrucciones elementales**

* Siempre toman el mismo tiempo indiferentemente del tamaño de entrada, no precisa cuantos ciclos necesita la instrucción para ser ejecutada, es una variable que depende de la arquitectura y del hardware, denota el tiempo requerido para ejecutar una instrucción.

**Instrucciones constantes de tiempo**

* Operaciones basicas aritméticas, operaciones bitwise, operadores lógicos, saltos(retorna valores, llamadas de métodos, y asignaciones(accesos a estructuras indexeadas)

**Peor, mejor y promedio**

1. El mejor caso es usar mínimos recursos.

2. El peor caso es el que mayor usa los recursos.

3. El caso promedio es en el que se usan los recursos necesarios.

**Big-O Notación**

* El trabajo puede ser calculado como función del tamaño de entrada del algoritmo. Es posible expresar una aproximación de esta función usando una notación matemática llamada orden y magnitud de Big-o.