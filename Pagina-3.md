
                                             La consulta por nombre (consulta_nombre)

Dentro de esta función se encuentra declarada una estructura tipo Persona, la variable entera x que nos sirve para imprimir el número de usuario; band que es una bandera para saber si se encontró un usuario con el mismo nombre o no y las variables auxiliares para ingresar el nombre completo (ap,am,nom). Se inicializa el archivo como lectura, después de ingresar un nombre de usuario se empieza a leer el archivo y si encuentra un usuario con el mismo nombre lo imprime con la función “imprime” y después termina el ciclo para después posteriormente cerrar el archivo. Si no encuentra nada entonces band=-1 y imprime que no encontró nada. 

  
                                                            Jugar al teclado (jugar_teclado)

Esta función nos permite jugar con el teclado. Solo tenemos una variable de tipo carácter para poder ingresar las notas que gustemos. Al entrar al ciclo while se empieza a llamar la función “teclado” que nos imprime el teclado.
 El funcionamiento es el siguiente: se ingresa un valor carácter en c y si es igual a algunas de las teclas correspondientes a alguna nota  o a salir ( como lo es en este caso ‘q’) entonces se entrara dentro del if correspondiente se imprimirá un asterisco justo en el dibujo de la tecla que se presionó y emitirá el sonido correspondiente a la nota con la función Beep. Si se ingresa la letra ‘q’ entonces se saldrá de la función.  

                                                             Grabar una canción (grabar_cancion)

La estructura es la misma que funciones anteriores: se inicializa el archivo en forma de lectura, se ingresa un nombre y se empieza a leer hasta que se encuentre un usuario con el mismo nombre, si lo encuentra entonces se llama a la función “guardar” teniendo como parámetros la estructura Persona y la bandera , que nos ayudara a que el usuario toque su canción y se grabe, después se iguala la bandera a x y se sale del ciclo while. Si bandera es =-1 entonces se imprime que no se encontró jugador y se cierra el archivo.

                                                            La función para guardar (guardar)

El funcionamiento es muy parecido al de jugar teclado, solo que en esta ocasión cuando se ingrese un carácter correspondiente a una de las letras entonces a parte de emitir el sonido e imprimir el asterisco en la nota establecida también guardara esa letra dentro de “Audio”. Se tiene como variables el carácter para ingresar notas y una cadena auxiliar que nos permitirá transformar el carácter en cadena para que sea posible copiarse a la cadena “Audio”. Después de inicializar el archivo en modo lectura y escritura entonces se posiciona el fichero del archivo en la posición del usuario que se ingresó gracias a la variable que entro como parámetro de “band”. Ya posicionado entonces entra al while y permite ingresar un carácter y llama a la función “teclado”. Si el carácter es igual a una de las letras correspondientes a una nota entonces se emite el sonido, se imprime el asterisco y se pasa por igualar la cadena auxiliar en su primera posición a ‘c’ para despues agregar a la cadena  “audio” en la posición “P.numcanciones” el carácter ingresado. Así es para todos las notas musicales. Ya que se sale del while tecleando la letra ‘q’ entonces se le pide el nombre de la canción y se guarda en “P.nombrecancion[ P.numcanciones ]” se incrementa el número de canción con “P.numcanciones++” , se guarda en el archivo y se cierra el mismo.


                                                                Las bajas de usuario (bajas)

En este caso se inicializan 2 punteros de tipo archivo (s y r) y las variables aux normales para el nombre, la bandera y la estructura tipo Persona. Se abre el archivo en modo lectura , se ingresan los nombres a buscar, se abre el archivo temporal  en modo “wb” que nos servirá para guardar todos nuestros usuarios( menos el usuario que queremos borrar) y se empieza a leer el archivo principal (Datos.dat). Si encuentra un usuario con el mismo nombre entonces la bandera es igual a 1. Si no encuentra uno entonces el usuario que se está leyendo en ese instante se guarda en el archivo temporal. Como guardamos todos nuestros usuarios menos el que ingresamos entonces tendremos en nuestro archivo temporal todos los usuarios menos el ingresado. Después de la lectura se cierra ambos archivos y se pregunta si bandera es igual a 1. Si lo entonces borra “Datos.dat”, renombra el archivo temporal como “Datos.dat” y imprime listo. Si bandera no es igual a 1 entonces imprime que no se encontró usuario.


                                                    Modificaciones (modificaciones)

En modificaciones se sigue el mismo procedimiento que en bajas y registro: las variables declaradas son las auxiliares del nombre completo del usuario (ap, am,nom) , la bandera (band) que nos sirve para validar si no se ha ingresado ya un usuario con el mismo nombre y una estructura de tipo Persona (P). También tenemos el puntero de tipo archivo que manipula este último y nos sirve para abrir el archivo en modo lectura. Dentro de la lectura del archivo se encuentra la variable entera x que se estará acumulando cuando se pase de usuario en usuario y después se igualara en bandera. Esta variable dará la posición en la que se encuentra el usuario y nos servirá para las funciones de modificación de nombre de canción  y canción.
Cuando se empieza a leer el archivo si se encuentra un usuario con el mismo nombre entonces imprime el menú de opciones de modificaciones que son: nombre canción, canción y salir. 
Se elige una opción con la variable entera op y dependiendo del caso se llama a la función respectiva. Si se presiona 3 se sale del ciclo y termina la función.

 
                                          
                                               Modificar nombre (modificar_nombre_cancion)

Dentro de esta función se abre el archivo en modo lectura y escritura y se prosigue por posicionar el fichero del archivo en la posición en la que se encuentra el usuario ingresado gracias a la función fseek y la bandera que entro en la función que nos da la posición del usuario. Ya posicionado se prosigue por imprimir el total de canciones del usuario y se le pide por modificar una. Mientras no de un valor dentro del rango de canciones entonces se lo seguirá pidiendo. Ya que elige se le pide que escriba el nuevo nombre el cual se guarda en “P.nombrecancion[auxi]” siendo auxi la variable entera que nos da el número de canción que ingreso que deseaba modificar. Se guarda en el archivo y se cierra este y finaliza la función.

                                                      Modificar Canción (modificar_cancion)

Esta función es sumamente parecida a “guardar” solo que antes de ejecutar todo el código que nos familiariza con esta ultima función primero se le pedirá como en “modificar_nombre_cancion” la canción a modificar. Dentro de esta función se abre el archivo en modo lectura y escritura y se prosigue por posicionar el fichero del archivo en la posición en la que se encuentra el usuario ingresado gracias a la función fseek y la bandera que entro en la función que nos da la posición del usuario. Ya posicionado se prosigue por imprimir el total de canciones del usuario y se le pide por modificar una. Mientras no de un valor dentro del rango de canciones entonces se lo seguirá pidiendo. Ya que elige entonces se prosigue a ejecutar el ejecutar el ciclo while y leer el carácter mientras no presiona la letra ‘q’. Se llama la función teclado y se sigue el mismo procedimiento que en la función “guardar”. 

Se tiene como variables el carácter ‘c’ para ingresar notas y una cadena auxiliar (aux) que nos permitirá transformar el carácter en cadena para que sea posible copiarse a la cadena. Si el carácter es igual a una de las letras correspondientes a una nota entonces se emite el sonido, se imprime el asterisco y se pasa por igualar la cadena auxiliar en su primera posición a ‘c’ para después agregar a la cadena  “audio” en la posición “P.numcanciones” el carácter ingresado. Así es para todos las notas musicales. Si presiona ‘q’ entonces se sale del ciclo, escribe en el archivo las modificaciones y cierra este ultimo.
