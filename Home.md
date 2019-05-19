Aqui se encuentra una explicacion detallada de cada una de las funciones creadas dentro de la aplicación. 

       Las funciones para dibujar (cuadrado y teclado)

Estas 2 funciones son usadas para dibujar en pantalla tanto un cuadrado como un teclado formados con asteriscos. 

Hacemos uso de 2 variables enteras que serían nuestras coordenadas “x” y “y” declaradas con el mismo nombre respectivamente. También hacemos uso de la función gotoxy, la cual será explicada en páginas posteriores pero que principalmente nos sirve para posicionar el cursor dentro del rango posible de coordenadas x, y que posee la ventana que abrimos.
Ya teniendo estos 3 elementos dibujamos tanto el cuadrado como el teclado con ciclos for que nos crean líneas.

     Las variables generales usadas alrededor de todo el programa como estructuras (datos.h)

Dentro de nuestro archivo datos.h se encuentra la estructura con los datos principales del usuario que es Persona. 
“Audio” nos sirve para grabar una canción del usuario. Es de tipo cadena porque las notas se tocan al tocar las letras del teclado. “numcanciones” es una variable entera que nos da el número de canciones que tiene actualmente el usuario. “nombrecancion” como su nombre lo dice es simplemente graba el nombre de una canción que ingreso el usuario. La estructura “Nombre” nos permite grabar el apellido paterno  (Ap), el materno (Am) y el nombre (Nom).

     La función para posicionar el cursor (gotoxy)

Esta función nos sirve para posicionar el gotoxy. Para ello declaramos una estructura de tipo HANDLE con nombre hcon. Despues igualamos hcon con la función GetStdHandle(STD_OUTPUT_HANDLE) que nos permite manipular la salida de pantalla pues esta regresa un puntero como lo es hcon. Despues declaramos las coordenadas x,y con la estructura COORD y finalmente posicionamos el cursor con  SetConsoleCursorPosition(hcon,pos). Esta función tiene como parámetros 2 variables enteras x,y que nos servirán como las coordenadas dentro de la pantalla para posicionar.

      La estructura del programa (main)

Las variables declaradas en esta función son 2: op y op1. Su función es simplemente para poder un dato numérico en el menú y así pueda entrar a alguna de las funciones. “op” es para el menú principal en mediante un switch le permite elegir entre 7 opciones y tiene un do while que hace que no salga del ciclo hasta que elija la opción de salir. El “op1” es básicamente lo mismo solo que con 3 opciones. Para tener color se le ha ingresado la función system(“Color 4F”) que está en la librería stdlib.h y sobre todo la función que dibuja un cuadrado y el gotoxy para centrar el texto que creamos.
