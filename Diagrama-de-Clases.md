### **Aplicación cliente**

![](https://github.com/AlvaroVargasM/Dots/blob/master/ImagesWiki/clienteDiagrama.png)

En el diagrama de clases se puede visualizar como _ClientController_ es el centro de la aplicación del cliente, ya que es el controlador del usuario. Esta tiene 3 clases principales que instanciar: _MenuFrame_, _MainFrame_ y _ResultsFrame_.

A su vez, MainFrame en realidad es un marco compuesto por dos paneles: _InfoFrame_ y _GameFrame_. Se observa que esta última clase y _ClientController_ hacen uso de _LinkedList_, clase que depende de la clase _LinkedListNode_.

En el extremo derecho del diagrama se ven todas las clases que son utilizadas por _ClientController_ como paquetes para la comunicación con el servidor, entre las cuales se encuentra _DataPack_ y _ClassReference_. Cercano a los paquetes se encuentra _JSONUtil_, cual es utilizada por el controlador para la serialización de datos.

### Aplicación servidor

![DIAGRAMA DEL SERVIDOR](https://github.com/AlvaroVargasM/Dots/blob/master/ImagesWiki/servidorDiagrama.png)

En el diagrama de clases anterior se puede visualizar todo el programa encargado del funcionamiento del servidor. Su clases principales son _ServerController_ y _Grid_, ya que estas son el controlador de la aplicación y la estructura principal de datos respectivamente. 

_ServerController_ tiene varias relaciones de uso con las siguientes clases: _DataPack, DotConnectionPack, RegisterPack_ y _ToFigurePack_. El controlador usa estas clases para la transferencia de datos con el cliente a través de _Sockets_. Además, mantiene dos relaciones de agregación con la clase _Player_, ya que el controlador tiene dos atributos de este tipo para representar cada jugador en la partida.

En el caso de _Grid_, cumpliendo con la descripción de esta estructura es una lista de listas, por lo cual cumple con una relación de agregación con la clase _LinkedList_ y esta, a su vez, tiene una relación de agregación con _LinkedListNode_. Esta estructura de lista enlazada se diferencia en que cada nodo tiene un atributo de clase _LinkedList_, por lo cual es otra relación de agregación entre estas dos clases.

Por último, la clase _Queue_ al también ser una estructura de datos lineal, su representación en el diagrama de clases es muy similar a _LinkedList_, donde _Queue_ tiene una relación de agregación con _QueueNode_. La información que almacenan estos nodos es un atributo de tipo _Player_, por lo cual se mantiene una relación de agregación de _Player_ con _QueueNode_.

