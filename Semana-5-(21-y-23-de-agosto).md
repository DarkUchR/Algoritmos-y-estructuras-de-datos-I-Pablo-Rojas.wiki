21/08/19

**Patrones de diseño**

* Son una regularidad discernible en el mundo, se repite constantemente, es una solución re-utilizable, contiene una descripción de objetos en comunicación con clases, es una buena práctica de programación. El propósito es lo que un patrón hace, el rango especifica si el patrón aplica a clases u objetos.

[Aprender sobre patrones](https://refactoring.guru/)

**Para clases**

1. Método Factory (creacional).

2. Método Adapter class (estructural).

3. Método Interpreter (comportamiento).

**Para objetos**

1. Métodos Builder, Prototype (creacionales).

2. Métodos Bridge, Composite, Proxy (estructurales).

3. Métodos Observer, Iterator, Memento, State (comportamiento).

**Diagrama de clases**

* Una abstracción del programa visual, para conocer como está estructurado el programa y sus conexiones.

**Patrones de creación**

* Se enfoca en encapsular el conocimiento y esconde la forma en como se crean las instancias, ejemplos:

1. Singleton : Tiene solo una instancia de la clase, lo que se crea es la misma instancia. Proporciona una interfaz para crear familias de objetos dependientes o relacionados sin especificar sus bases.

2. Abstract Factory: Se utiliza singleton para solo tener una instancia, sirve como intermediario para conseguir la fábrica completa. Para factory funcionan windows y osx, mantiene una estructura uniforme y más ordenada.

23/08/19

* Match: Los métodos que tenemos abstractos tienen que conectarse con los de la clase principal.

> Los métodos abstractos están vacíos.

* Un producto completo reúne la especificación de un punto abstracto.

3. Fachada: Proporciona una interfaz unificada para hacer un set de interfaces en un subsistema, define un alto nivel de interface que ayuda a que el subsistema sea más fácil de usar, no interesa todo todo lo que suceda dentro de la fachada, los clientes que usan la fachada no tienen acceso directo al subsistema.

4. Adaptador: Convierte una interface de una clase en la interface que espera el cliente.

5. Observador: Define una dependencia de uno a muchos entre objetos cuando un objeto cambia de estado, toda esta dependencia es notificada y actualizada automáticamente.

6. MVC: Es uno de los patrones más utilizados, se divide en modelo, la vista y el controlador, se convirtió en un estándar para el desarrollo web.


