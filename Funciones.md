# **FUNCION PREGUNTASRANDOM**
Uno de los principales objetivos de nuestro trabajo es optimizar el código que escribimos y automatizarlo lo mas posible, por ello creamos un fichero de preguntas con sus respectivas respuestas que el programa lee y almacena en una estructura de cadenas de caracteres.
La estructura:
![image](https://user-images.githubusercontent.com/100997552/170476085-ae392f32-7144-4a7b-bcd7-cf4db7ed8f9b.png)
La lectura y almacenamiento de las preguntas del fichero:
![image](https://user-images.githubusercontent.com/100997552/170477196-f7132c21-b875-43ea-9b61-82ee92bf00f9.png)

Estas preguntas ya se pueden imprimir por pantalla con %s en los printf, pero además al almacenar las preguntas en un vector de estructuras de cadenas de caracteres tenemos asociado un numero a cada conjunto de preguntas, opciones y respuestas. Esto ultimo nos permite crear una función de preguntas generadas aleatoriamente (gracias también a la creación de un vector de números aleatorios).La idea de que las preguntas aparezcan en pantalla aleatoriamente es que cada partida se sienta distinta.

![image](https://user-images.githubusercontent.com/100997552/170478828-090e1cc4-4631-4dd0-b461-a107f34a24b9.png)

Hay que considerar que tenemos un fichero con 30 preguntas y que en el programa se preguntan 10,15 o 20 de esas 30.

Por otro lado se ha podido observar en la imagen la existencia de otra función llamada "preguntas".

# **FUNCION PREGUNTAS**




