A continuación, se explican las iteraciones del presente proyecto, siendo las principales divisiones tres: objetivos, desglose de trabajo y criterios. 

### **Iteración 1**

**Objetivos:**
1. Crear una versión funcional del software que pueda ser evaluada.
2. Crear una versión básica que brinde a los usuarios las herramientas necesarias para jugar una partida completa.

**Desglose de Trabajo:**

En este _minimal span_ Erick estará a cargo de crear el algoritmo para detectar figuras en la malla de puntos y el de registrar jugador por nickname. Por su lado, Álvaro programará el flujo de datos entre los clientes y el servidor con _sockets_. Y Mariano se ocupará de producir las visualización de los puntajes y turnos en el marco del juego, así como programar el algoritmo para detectar y pintar líneas en la malla.

**Criterios:**
* Los jugadores se registran y su nickname se guarda en el servidor exitosamente.
* El servidor detecta cuando se crea una figura en la malla de puntos.
* Se logra serializar y deserializar los datos cuando se envían mediante sockets.
* Los datos enviados desde el servidor hacia el server se detectan exitosamente.
* Los puntajes y turnos se visualizan en el marco de juegan.
* Las líneas se pintan correctamente en la malla cuando el jugador hace clic en dos puntos.

### **Iteración 2**

**Objetivos:**
1. Crear una versión mejorada del software.
2. Pulir el aspecto visual del videojuego.
3. Optimizar los algoritmos creados.

**Desglose de Trabajo:**

En este segundo _span_ Erick creará e implementará una cola para el flujo de jugadores hacia el servidor y optimizará el algoritmo de detección de figuras. Así mismo, Álvaro creará una pantalla final de resultados donde se visualicen las estadísticas de la partida. Y finalmente. Por otro lado, Mariano se encargará de programar la lógica necesaria para asignarle un color diferente a cada jugador, así como un método para colorear el interior de una figura, dados sus puntos.

**Criterios:**
* Los jugadores se guardan exitosamente en la cola.
* La pantalla de resultados se despliega al finalizar una partida con los datos actualizados.
* Cada jugador crea líneas con un color distinto.
* El interior de las figuras se colorea cuando se cierra.
