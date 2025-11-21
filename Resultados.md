En este caso, se espera que con la paralelización, el tiempo de ejecución sea mucho menor que sin ella, a pesar de ello, sigue siendo una tarea algo tardada, al menos para el dispositivo donde se ejecutó para la prueba y las notas de los resultados.

En mi caso, cuento con un procesador AMD Ryzen 7 5825U con Radeon Graphics (2 GHz), con 16 GB de RAM, 8 núcleos y 16 hilos.

Sin embargo, hay áreas de mejora, en lo personal, se pudieron haber mejorado las condiciones del experimento, pues se realizó con un bajo porcentaje de batería y con una aplicación abierta, por lo que puede llegar a ser mejor el tiempo de ejecución, que en mi caso fue de `3051s`, es decir al rededor de 50 minutos.

También se puede usar un número distinto de _threads_ e incluso un dispositivo que cuente con características diferentes para observar las mejoras que se tienen de la práctica.

En mi caso hice la prueba con número distinto de _threads_, el primer intento se realizó con 30 hilos y el segundo con 50 hilos, tardando al rededor de 50 minutos y 60 minutos respectivamente. Esto quiere decir, que al menos en mi caso, el primer intento con menos hilos, fue más eficiente. Y esto puede deberse a diferentes razones, como por ejemplo los hilos reales que sí tiene mi dispositivo, que en mi caso son 16, por lo que pedir 50 hilos hace que se "peleen" entre ellos, por lo que el CPU no puede controlarlo del todo y haciendo más lento el procesamiento de las 30 imágenes.