### **Aplicación cliente**

IMAGEN

En el diagrama de clases se puede visualizar como _ClientController_ es el centro de la aplicación del cliente, ya que es el controlador del usuario. Esta tiene 3 clases principales que instanciar: _MenuFrame_, _MainFrame_ y _ResultsFrame_.

A su vez, MainFrame en realidad es un marco compuesto por dos paneles: _InfoFrame_ y _GameFrame_. Se observa que esta última clase y _ClientController_ hacen uso de _LinkedList_, clase que depende de la clase _LinkedListNode_.

En el extremo derecho del diagrama se ven todas las clases que son utilizadas por _ClientController_ como paquetes para la comunicación con el servidor, entre las cuales se encuentra _DataPack_ y _ClassReference_. Cercano a los paquetes se encuentra _JSONUtil_, cual es utilizada por el controlador para la serialización de datos.

