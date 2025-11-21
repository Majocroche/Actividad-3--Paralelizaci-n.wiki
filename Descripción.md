En esta actividad se hizo uso de `Open MP`, una interfaz que permite la programación multiprocesos en `C`, `C++` y `Fortran`. En este caso, se utilizó para un programa hecho en `C`, donde se paralelizó el proceso de imágenes, se realizaron procesos de _blur_, _blanco y negro_, _invertir_ y _espejo_. Esto se realizó en 30 imágenes diferentes en formato `.bmp`. Para que funcione, se debe establecer el número de _threads_ o _hilos_, los cuales son los encargados de realizar los procesos simultáneamente.

En este caso, las funciones del procesamiento de imágenes se establecen en el código `header.h `y el número de _threads_ y las secciones que se deben paralelizar se establecen en el código `parallel.c`. En mi caso, fueron 30 hilos y se paralelizaron **30 imágenes** con las **4 funciones** de procesamiento de imagen.


***
### Imágenes de gran formato

Las imágenes de gran formato son aquellas que exceden o son mayores a las dimensiones convencionales para imágenes, por lo general son mayores a 4000 x 3000 pixeles. En este caso se usan imágenes en formato `.bmp`, las cuales, por sus siglas en inglés son mapas de bits. Estas imágenes son grandes, de gran calidad y sin procesar. La mayor diferencia con imágenes en formato `.jpeg`, es que estas últimas son comprimidas y pierden datos, a comparación de las `.bmp`.

Las imágenes con formato `.bmp`, se vuelven pesadas para procesar, pues son de gran tamaño y cada pixel tiene información _RGB _que corresponde al color, además, la resolución de la imagen y sus dimensiones ocupan varios megabytes de espacio, por lo que el procesamiento de imágenes se vuelve costoso, por lo que se recomienda la paralelización, que es lo que se hace en esta práctica.


***
### Librerías con respecto a `malloc`

Antes que nada, es importante saber que es una librería. Las librerías son conjuntos de funciones en archivos diferentes al principal, en este caso, la librería es el archivo llamado `header.h` y el principal es el `parallel.c`. 
Igualmente, es importante saber que es el malloc (memory allocation), este se utiliza para asignar de forma dinámica un bloque de memoria y esto se hace durante la ejecución del programa. El tamaño es definido y puede usarse para cualquier tipo de datos.