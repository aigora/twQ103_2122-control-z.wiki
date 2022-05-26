# **FUNCION PREGUNTASRANDOM**
Uno de los principales objetivos de nuestro trabajo es optimizar el código que escribimos y automatizarlo lo mas posible, por ello creamos un fichero de preguntas con sus respectivas respuestas que el programa lee y almacena en una estructura de cadenas de caracteres.

La estructura:

![image](https://user-images.githubusercontent.com/100997552/170476085-ae392f32-7144-4a7b-bcd7-cf4db7ed8f9b.png)

La lectura y almacenamiento de las preguntas del fichero:

![image](https://user-images.githubusercontent.com/100997552/170477196-f7132c21-b875-43ea-9b61-82ee92bf00f9.png)

Estas preguntas ya se pueden imprimir por pantalla con %s en los printf, pero además al almacenar las preguntas en un vector de estructuras de cadenas de caracteres tenemos asociado un numero a cada conjunto de preguntas, opciones y respuestas. Esto ultimo nos permite crear una función de preguntas generadas aleatoriamente (gracias también a la creación de un vector de números aleatorios).

La idea de que las preguntas aparezcan en pantalla aleatoriamente es que cada partida se sienta distinta.

![image](https://user-images.githubusercontent.com/100997552/170478828-090e1cc4-4631-4dd0-b461-a107f34a24b9.png)

Hay que considerar que tenemos un fichero con 30 preguntas y que en el programa se preguntan 10,15 o 20 de esas 30.

Por otro lado se ha podido observar en la imagen la existencia de otras funciones llamadas "pregunta" y "titulo".

La función pide dentro del código unos limites a y b para generar numero aleatorios, lo necesario de para la función "pregunta" y las preguntas almacenadas del fichero.

# **FUNCION PREGUNTA**

Esta función no llega aparecer en el "main" como tal, lo hace únicamente en el dentro de la función "preguntasrandom".

El objetivo de la función es reconocer (considerando la respuesta correcta que le hayamos dado de inicio) si los usuarios han dado una respuesta correcta o errónea, y en base a eso dar puntos a los usuarios que acierten.

La función también se encarga de mostrar tras cada pregunta los puntos de cada usuario y pide el permiso para continuar y así limpiar la consola del programa mediante el system("cls").

![image](https://user-images.githubusercontent.com/100997552/170481096-120f05e1-a57f-46cf-9fe4-9b72919bc553.png)

La función pide dentro del código el tamaño de usuarios, cual es la opción correcta y la el vector estructura de usuarios de cadenas de caracteres para acceder y editar a las puntuaciones.

# **FUNCION TITULO**

El objetivo de esta función es no tener que repetir los printf del banner del titulo, y de cara al programa su objetivo es puramente estético.
Su principal cometido es poner el banner tipo 2 en el menú y el banner tipo 1 delante de cada pregunta.

![image](https://user-images.githubusercontent.com/100997552/170482797-bc8cae71-29b4-40f6-8ef9-719e320c99a4.png)

La función pide dentro del programa que se indique que modelo de banner quiere (1 o 2).