Para esta actividad, como ya se mencionó es importante el número de _threads_, pues son los encargados de realizar los procesos, en este caso se usaron 30, además, también se tienen en consideración el hardware del dispositivo y a partir de ello es que surgen mejores resultados o no. 
Igualmente es importante tener en cuenta las dimensiones de las imágenes, sin embargo, en esta ocasión lo que se quiere probar es justamente con dimensiones grandes.

***
### Entradas:
* 30 Imágenes en formato `.bmp`.

### Salidas:
* 4 Imágenes, _una por cada procesamiento de imagen_, por cada imagen de entrada, es decir **120 imágenes**.

### Hilos:
Como ya se mencionó, para esta práctica se utilizó `OpenMP`, por lo que para definir el número de _threads_, en el archivo `parallel.c` es la función `omp_set_num_threads(NUM_THREADS)`, donde además `NUM_THREADS `está definido por 30 hilos. 

En caso de que los hilos no se definan, `OpenMP `puede usar un valor predeterminado.

Es importante recalcar que `OpenMp `depende también del sistema operativo y este interactúa con el dispositivo, es decir el hardware, por lo que se tiene en cuenta el **CPU **y **GPUs **para poder trabajar de forma correcta con los hilos.

### Paralelización:
En esta práctica se utiliza paralelización de tareas, pero primero se debe definir que es la paralelización. La paralelización es una técnica para poder dividir una tarea grande en pequeñas tareas, las cuales pueden ser ejecutadas al mismo tiempo, esto se hace en los diferentes núcleos con los que cuente el dispositivo donde se está ejecutando el programa. Esto puede hacerse por diferentes motivos como lo pueden ser la reducción de tiempo, rapidez y eficiencia.

Hay dos maneras de hacer paralelización, a nivel de datos y a nivel de tareas. La paralelización a nivel de datos hace la misma tarea para los diferentes hilos, a comparación de la paralelización a nivel de tareas, que los hilos definidos pueden hacer diferentes tareas. En esta práctica se usa la paralelización a nivel de tareas, ya que los hilos hacen diferentes tareas para 30 diferentes imágenes, si se usara la paralelización a nivel de datos, los hilos procesarían una sola imagen y se dividirían el número de filas.

Esto puede observarse específicamente en el archivo llamado `parallel.c`, donde se definen las tareas, una por imagen y se ejecutan al mismo tiempo. Esto esta marcado por `#pragma omp parallel` y `#pragma omp section`.
***
### Condiciones del experimento:

Como ya mencioné, el hardware es importante, aunque igualmente es importante considerar si el dispositivo se encuentra trabajando en alguna aplicación más e incluso llega a afectar el porcentaje de la batería, ya que puede suspender algunas tareas para intentar ahorrar batería.