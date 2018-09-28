## **Algoritmo para la detección de figuras en estructura de datos _Grid_**

Una de las funciones principales de la aplicación es la creación y detección de figuras en la malla del juego. Para hacer posible esto, cada nodo de las listas dentro de la estructura _Grid_ representa de manera lógica un punto en la malla del juego. A cada nodo o punto se le ha agregado dos atributos que son esenciales para el funcionamiento de este algoritmo, los cuales son un booleano llamado _visited_ y una _LinkedList_ nombrada como _connectionsList_ que contiene números enteros indicando todos los demás puntos a los que está conectado mediante una línea.

Cada vez que se quiera hacer una conexión entre dos puntos de la malla, se debe de verificar si esta nueva línea creará una nueva figura. En la siguiente figura (Figura 1) se muestra el algoritmo que se encarga de agregar la nueva conexión en la _connectionsList_ de ambos puntos o nodos:

![FIGURA 1](https://github.com/AlvaroVargasM/Dots/blob/master/ImagesWiki/algoritmoFigura1.png)
(Figura 1)

Se puede observar que este método retorna una _LinkedList_. Este valor de retorno será nulo en caso de que la conexión entre los puntos recibidos como parámetros no cree una nueva figura, en caso contrario retornará una lista con las posiciones que conforman la nueva figura creada.

En la línea 2 y 3 se buscan y obtienen ambos nodos dentro de la estructura _Grid_ con los valores recibidos. Una vez que se obtienen ambos _LinkedListNode_ y antes de crear la conexión, se llama a la función _searchForFigure_ que, al igual que al método de la Figura 1, retorna una _LinkedList_ que puede ser nula o con enteros indicando las posiciones que conforman la figura. A continuación, en la Figura 2, el algoritmo que detecta cualquier figura creada en la malla del juego:

![FIGURA 2](https://github.com/AlvaroVargasM/Dots/blob/master/ImagesWiki/algoritmoFigura2.png)
(Figura 2)

Este método recibe tres parámetros, dos de estos son de tipo _LinkedListNode_, donde _currentDot_ es inicialmente el punto inicial de la conexión que se desea realizar, que será siendo reemplazado por medio de llamadas recursivas, mientras que _finalDot_ siempre se mantiene con el mismo valor ya que este valor es el que nos indica si una figura fue creada o no. El último parámetro es la _LinkedList_ llamada _figure_ donde se van agregando todos los puntos que conforman la figura, en caso de existir.

La función de este algoritmo es viajar por la _connectionsList_ del punto recibido, buscando el _finalDot_ dentro de sus conexiones. Si el punto comparado no es igual al _finalDot_, entonces esta misma función, con una llamada recursiva, recibe este nuevo punto. Este proceso se repite hasta encontrar finalDot y de no ser así, retorna nulo. Estudiando el algoritmo paso por paso se puede ver este proceso.

En la línea 1 se realiza una validación que verifica si _currentDot_ es diferente a nulo y si aún no ha sido visitado. De ser así, continua con el bloque principal del algoritmo o no entra a este bloque y retorna nulo si no cumple con estas condiciones. Luego, de la línea 3 a la 5 se marca este punto como visitado, se ingresa el valor de _currentDot_ a la lista figure y en una variable llamada _dotConnections_ se obtiene la _connectionsList_ de _currentDot_. 

A partir de la línea 6 hasta la 14 se usa un for que pasa por cada valor en _dotConnections_.  Para cada valor, se busca el _LinkedListNode_ con este valor en la estructura _Grid_  y se almacena en una variable llamada _connection_ y se valida si es igual a _finalDot_. De ser así, significa que se ha encontrado el punto final de la figura y se confirma que sí hay una figura existente, por lo que se agrega _finalDot_ a figure y se retorna esta lista. Si ésta validación no se cumple, significa que de existir, la figura aún no se ha encontrado por lo que, por medio de recursividad, se llama a este mismo método reemplazando _currentDot_ con _connection_ para repetir el proceso. El valor retornado por esta llamada recursiva se almacena en una variable llamada _finalFigure_ y si es diferente de nulo, se retorna este valor. A la hora de salir del for en la línea 16, significa que _currentDot_ no forma parte de la figura que la conexión de ambos puntos pudo haber creado, así que este se elimina de la lista _figure_ para luego retornar nulo.

Si para la primera llamada recursiva _finalFigure_ es nulo, significa que la conexión no creó ninguna conexión, de lo contrario, retorna la lista creada con todos los valores enteros que representan las posiciones que conforman la nueva figura.

En las últimas líneas del método de la Figura 1, se establece la conexión lógica de los puntos, agregando estos valores a las _connectionsList_ correspondientes, se llama a un método que se encarga de asignar _false_ a los booleanos _visited_ de cada nodo y se retorna la lista _figure_.


***


## **Algoritmo de conexión de servidor/clientes**

Este se sitúa en dos extremos, el controlador del server y el controlador del cliente, en ambos se encuentran dos métodos, envio y escucha. Estos métodos, salva en algunas excepciones, se mantienen idénticos sin importar en qué lado de la conexión se encuentren.

**Método Envío**

A este se le pasan dos parámetros, el primero es un objeto de una clase que contenga la información que se quiera pasar y el segundo es un objeto de una clase llamada _ClassReference_, este parámetro se usará como referencia a la hora que llegue el mensaje al método de escucha. El método inicia con la creación de un socket de tipo cliente y con la conversión de los dos parámetros a _strings_ de formato JSON. Esto último se logra mediante una clase llamada _JSONUtil_ la cual se encarga de la serialización y deserialización de JSON usando la biblioteca Jackson.

![](https://github.com/AlvaroVargasM/Dots/blob/master/ImagesWiki/Envio1.PNG)

Seguido se crea una instancia de _PrintWriter_ llamada out que será el que tome los parámetros como _strings_ y los envíe al ip que se indica en el _socket_. Después de enviarlos se informa de que el mensaje fue enviado y se cierra el _socket_ y la instancia de _printWriter_. 

![](https://github.com/AlvaroVargasM/Dots/blob/master/ImagesWiki/envio2.PNG)

**Método de Recibo**

Este método se encuentra en un _thread_ y se busca que siempre se mantenga activo para así escuchar constantemente los mensajes de que le lleguen. Empieza creando un socket de tipo servidor e informa que está esperando por una conexión en el puerto que se le haya indicado. 

![](https://github.com/AlvaroVargasM/Dots/blob/master/ImagesWiki/Recibo1.PNG)

Después entra a un ciclo _while (true)_ en donde se acepta la entrada de datos, se crea una instancia de _BufferedReader_ llamada _in_, que es el encargado de leer los mensajes del método envío. Se crean dos variables que se les asigna los valores leídos por _in_. Se cierran in y la aceptación del _socket_.

![](https://github.com/AlvaroVargasM/Dots/blob/master/ImagesWiki/Recibo2.PNG)

En la última parte de este método es donde se acomodan los mensajes, recibidos. Esto sucede en un _while_ que se vuelve verdadero sólo cuando se recibieron dos mensajes, el objeto y la referencia del objeto como _strings_ de JSON y estos no son nulos.

En este while lo que primero se realiza es convertir la referencia de la clase a Java, después se usa la referencia para saber a donde hay que enviar el objeto que la acompaña y se informa de la llegada del mensaje. El objeto se convierte a Java y después se usa para lo que se ocupe.

![](https://github.com/AlvaroVargasM/Dots/blob/master/ImagesWiki/Recibo3.PNG)


***


## **Algoritmo para conectar líneas en la malla gráfica**

La base del funcionamiento de este algoritmo se basa en un _hash map_ llamado _dotsLocations_, llenado dentro de un _for loop_ en el método _fillLocationHashMap_.

![](https://github.com/AlvaroVargasM/Dots/blob/master/ImagesWiki/M1.JPG)

Este tiene almacenado el número identificador de todos los puntos, que van desde 1 a 25, así como las coordenadas x e y correspondientes a su centro dentro del objeto _JPanel GameFrame_.

La acción se desencadena cuando el jugador pulsa el botón izquierdo del mouse sobre el área de un punto, este _input_ se detecta a través de la interfaz _Mouse Listener_, exactamente en su método _mousePressed_. 

![](https://github.com/AlvaroVargasM/Dots/blob/master/ImagesWiki/M2.JPG)

Dentro de este método lo primero que se hace es verificar si la variable, de tipo entero, _firstLinkDot_ es igual a 0, ya que este es su valor inicial, de manera que se emplea como punto de referencia para determinar si es la primera o segunda pulsación. En caso de ser la primera pulsación _firstLinkDot_ se iguala a la variable _dotNumber_, cuyo valor se obtiene al emplear el método _getDotPosition_ para extraer el número de identificación del botón.. Si se trata de la segunda pulsación se guarda el número de identificación del punto en la variable _secondLinkDot_ y se llama al método _linkDots_ utilizando los centros de los puntos como argumentos (estos son variables de tipo _Point_ que guardan dos números), estos son obtenidos del _hash map_ mencionado con el números de identificación como _keys_.

![](https://github.com/AlvaroVargasM/Dots/blob/master/ImagesWiki/M3.JPG)

En el método _linkDots_ se crea un objeto de tipo _Line2D.Double_ con las variables _Point_  de los puntos pulsados y se añade a la lista enlazada _lineList_. Esta lista es recorrida en el método sobrescrito _paintComponent_ de la clase, donde se pinta cada objeto línea en la lista sobre el _JPanel_.


***


## **Algoritmo para el sombreado de figuras conectadas**

Este algoritmo inicia con el controlador del cliente recibiendo un paquete de clase _ToFigurePack_.

![](https://github.com/AlvaroVargasM/Dots/blob/master/ImagesWiki/M4.JPG)

Este paquete contiene una lista enlazada con una serie de números enteros correspondientes a todos los puntos que conforman la nueva figura. Una vez recibida, se llama al método _generateFigure_ de la clase _GameFrame_ con la lista como argumento.

![](https://github.com/AlvaroVargasM/Dots/blob/master/ImagesWiki/M5.JPG)

En este método lo primero que se hace es crear un objeto de tipo _GeneralPath_. A continuación se utiliza un _for loop_ para recorrer la lista, hay que tener en cuenta que un _GeneralPath_ necesita un punto inicial para comenzar a agregar conexiones, el cual se establece con el método _moveTo_, por esta razón se utiliza un simple booleano para correr un condicional _if_ únicamente con el primer punto de la lista, el resto de puntos se agregan con el método _lineTo_. Cabe mencionar que para estos últimos dos métodos se emplea el _hash map dotLocations_ para obtener las coordenadas exactas del centro del punto. A continuación se procede a cerrar la figura con _closePath_, y se añade a la lista enlazada _linkedFiguresList_.

![](https://github.com/AlvaroVargasM/Dots/blob/master/ImagesWiki/M6.JPG)

De manera análoga a las líneas, esta lista se itera en el método sobrescrito _paintComponent_, pintándose cada figura de la lista en el panel de _GameFrame_.