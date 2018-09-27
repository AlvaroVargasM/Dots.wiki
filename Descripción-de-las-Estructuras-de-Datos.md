### **LinkedList:**

Es una estructura lineal y dinámica muy básica, donde cada elemento de esta lista es un objeto. Este objeto, llamado **_LinkedListNode_**, es un nodo que está compuesto principalmente por dos atributos, el dato que se desea almacenar y una referencia a un siguiente nodo. La función de la lista es tener un atributo que es una referencia a la cabeza de la lista, es decir, el primer nodo de la lista, el cual como defecto es nulo cuando la lista se encuentra vacía. Una vez que se van insertando nodos, se agrega el primer nodo como cabeza, para luego ir referenciando el atributo al siguiente nodo del último elemento de la lista.

### **Grid:**
Esta estructura se puede visualizar como una _LinkedList_ donde cada nodo de esta lista es a su vez, otra _LinkedList_. Es decir, la estructura _Grid_ tiene como atributo una referencia de una clase _LinkedList_ la cual sería la cabeza o el primer elemento de _Grid_. Para lograr que esta estructura pueda almacenar listas como elementos, se agrega un atributo a la estructura _LinkedList_, el cual es una referencia a una siguiente lista, haciendo que esta clase pueda actuar como una lista y como un nodo para una estructura más grande. La idea de esta estructura es simular lo que es una matriz de listas enlazadas.

### **Queue:**

Es una estructura muy similar a la _LinkedList_. Cuenta con los mismos elementos, donde hay un atributo que referencia a la cabeza de cola y cada elemento o nodo (_QueueNode_) apunta al siguiente elemento de la cola. Se diferencia a la lista porque la cola es una estructura FIFO (_First in, first out_), lo que quiere decir que el primer elemento en ingresar a la cola, es el primero en salir. Los elementos salen en el orden en el que son ingresados. 
Algunos de los métodos básicos con los que cuenta esta estructura son:

* Enqueue: Ingresa a la cola el dato que es recibido como parámetro en el método
* Dequeue: Muestra y elimina un nodo de la cola.
* Peek: Muestra, sin eliminar, un nodo de la cola.


