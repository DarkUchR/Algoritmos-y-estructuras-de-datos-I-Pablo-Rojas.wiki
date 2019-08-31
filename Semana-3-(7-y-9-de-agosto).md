7/08/19

Algunos conceptos de POO son: abstracción, métodos, encapsulación, clases, atributos, instancias, polimorfismo y herencia.

**Instancia**:
Atributo(variable) creada a partir de una clase, las instancias son entidades separadas.

**Herencia**:
Una clase hija que hereda todas las características de la clase padre. Funciona para reutilizar el código, pero no se utiliza a mucha profundidad, solamente 2 o 1 nivel.

**Abstracción**:
Se utiliza solo una parte de un objeto o clase, además permite definir objetos que representan conceptos abstractos; (Ej. Ver una situación y analizarla desde otro punto de vista) "No es una representación precisa de la realidad".

**Encapsulación**:
Se trata como de guardar las características dentro de una caja, es muy parecido a ocultar.

**Polimorfismo**:
Un objeto puede actuar de diferente manera dependiendo de los parámetros. Trata objetos diferentes como si fueran el mismo.

**Base de una clase**

Public class (Se usa publico para comunicacion con las otras funciones) "nombre", extends(Hereda) "nombre", implements(Para estandarizar nombres) métodos. 

Los métodos se pueden ajustar a la naturaleza del programa; por ejemplo, la clase Graphics2D cada vez que es utilizada debe sobreescribir el método que se esta utilizando.

Es importante siempre buscar y conocer la firma del método a trabajar.

**Modularidad**:
Son clases relacionadas en un mismo paquete, osea están ordenadas.

Notas:

* La clase padre también puede llamarse clase base o super clase.

* La clase hija puede llamarse subclase.

* > Antes de comenzar un programa es importante realizar un diagrama o bosquejo.<

9/08/19

**Generalidades de Java**

Fue creado en 1997, tiene como principal característica que es orientado a objetos y además tiene un gran portabilidad en plataformas.

Características

1. Dentro del método main se utiliza el código a ejecutar.

2. El método main aunque se encuentre dentro de una clase, se maneja como una clase diferente.

3. Luego de escribir el programa se guarda en un archivo .java


**Operadores aritméticos**

* Sumas, restas, multiplicación, módulo(residuo) y división

**Operadores de asignación**

* Suma(+=), resta(-=), multiplicación(*=), división(/=) y módulo(%=).

**Operadores relacionales**

* menorque(<), mayorque(>), igualdad(==), diferentes(!=), mayorigualque(>=), menorigualque(<=).

**Operadores lógicos**

* y(&&), o(||), no(!), y_binario(&), o_binario(|).

> Se utiliza Bitwise para aprender a utilizar operadores binarios.

**Operadores unarios**

* +, -, instanceof("objeto" instanceof "Clase").

**Operadores incrementales**

* aumento(++), decremento(--).

**Operador de concatenación**

* +.


**Modificadores de nivel de acceso**

1. Public: (Clase, Paquete, Subclase, Mundo).

2. Protected: (Clase, Paquete, Subclase).

3. Sin modificador: (Clase, Paquete).

4. Private: (Clase).

**Notas**

_El tipo se mantiene durante todo el programa_

_La identación no es tan importante (usar por buenas prácticas de programación)_ 

_Para usar un javadocs se usa **/_

_El ciclo do while ejecuta las acciones al menos una vez mientras que el while si no se cumple la condición al principio no se ejecuta ni un vez_





