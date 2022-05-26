Una de las partes más importantes del programa es el struct del usuario, ya que en este se guardan todos los datos de la persona que quiera jugar, desde su nombre hasta incluso la opción que ha elegido en cada pregunta. 


En nuestro programa hay dos vectores struct que utilizan este formato, el Dusuario usuarios[] , que aquí se guardaran todos los datos de los jugadores actuales de la partida y que tiene un tamaño máximo de 4. Y el otro es Dusuario usuariosg (tiene un tamaño máximo de 300), este es para los usuarios antiguos (que están guardados todos los datos en un fichero, llamado (ficheru.txt)). Básicamente, el programa necesita tener un registro de los usuarios antiguos para que así un usuario antiguo no tenga que volver a registrarse cada vez que inicia una nueva partida.

Al iniciar partida. Te dan 2 opciones si es un usuario nuevo o antiguo. Si das a la opción de usuario antiguo y te reconoce te dará tu última puntuación y además tus datos se guardarán en el Dusuario usuarios[], pero si no te encuentra te mandará para atrás y te volverá a preguntar si eres un usuario nuevo o antiguo. Usamos la biblioteca string.h para que así sea más sencillo comparar y copiar los datos de los usuarios antiguos con el usuario que han introducido.

Básicamente, strcmp sirve para comparar dos cadenas de caracteres y strcpy copiar una cadena de caracteres y pegarla.

El código sería así:

```
                printf("Digame su nombre de usuario \n");
                gets(usuarios[i].username);
                j=ntotalg;
            while(j>=0){
                orden=strcmp(usuarios[i].username,usuariosg[j].username);
                
                if(orden==0){
                    printf("Bienvenido %s, te echabamos de menos, su ultima puntuacion es %d\n",usuariosg[j].username,usuariosg[j].puntuacion);
                    usuarios[i].puntuacion=0;
                    strcpy (usuarios[i].nombre,usuariosg[j].nombre);
                    strcpy (usuarios[i].apellido,usuariosg[j].apellido);
                    strcpy (usuarios[i].email,usuariosg[j].email);
                    break; 
                }else{
                    j--;
                }
                }
            if(orden!=0){
                    printf("no encontramos su nombre de usuario \n");
                    i--;
                }
            }

            i++;

```
Y el usuario lo vería así:

(Si existe el usuario antiguo)


![image](https://user-images.githubusercontent.com/100863741/170463496-53f916ad-52cc-4fb8-8ff5-2a5c0735a5c2.png)




(Si no existe el usuario)



![image](https://user-images.githubusercontent.com/100863741/170463682-b75f61e3-ee5e-4383-8e63-eff35bb9f23a.png)

Finalmente, si el usuario es nuevo, simplemente tiene que rellenar sus datos. El usuario lo vería así:



![image](https://user-images.githubusercontent.com/100863741/170464679-ebd15722-dbbe-4f80-ac47-c29ab8225576.png)
