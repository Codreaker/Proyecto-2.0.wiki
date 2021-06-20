Se plantea para la realización del juego importar la biblioteca tkinter además también de pygame y crear una clase que contendrá todo el funcionamiento del juego además de utilizar el componente canvas de la biblioteca tkinter para poder crear los diferentes widgets y contener diferentes elementos como radiobuttons, entry, label, botones, imágenes. Crear variables globales para la vida de la nave, la vida de los enemigos y el puntaje para poder acumular el resultado en el caso del puntaje.
Para la pantalla de inicio se utilizará 3 botones, uno para llamar a la función que muestra la pantalla “about” del juego que contendrá información mostrada por medio de los label, el segundo botón llamara a la pantalla de puntaje que mostrara por medio de una función que abrirá un archivo de texto y lo pondrá en un label, los 7 mejores puntajes obtenidos por los jugadores, el tercer botón llamará a una función que realiza las validaciones las cuales son: debe haber algo escrito en el entry de la pantalla de inicio, y haber seleccionado un radiobutton, en caso de no hacerlo lo enviara ala dificultad fácil del juego además de que la pantalla principal y cada nivel del juego tendrá su música de acuerdo con la temática seleccionada que se reproducirá gracias ala función de pygame.mixer además de que habrá un botón de mute que cuando sea precionado la variable creada hará que una bandera se ponga en False pausando la música y cuando de nuevo sea precionado volvera la música porque la bandera su valor será true.

El fondo de los niveles será un GIF y su implementación fue: 1 se hizo dos líneas de código que de manera recursiva una que cargara frame por frame(imagen por imagen) y la otra creara un canvas donde mostrara las imagenes en secuencia.

2 se creó una función para animar el GIF su función es configurar el canvas para que cada imagen que será mostrada tenga un número gracias a eso con la función de after mostrara las imágenes en orden gracias a que se les asignó un orden así creando la animación del GIF.

Cada vez que se supera un nivel se obtiene con un get el nombre del jugador y se le asigna al label creado para esto en el siguiente nivel.
El primer nivel contendrá un label para el nombre del jugador que se obtiene del entry utilizando el método get, un label que muestra el tiempo el cual se actualiza por medio del método configure del label, el cual obtiene la información del tiempo por medio de una función que se ejecuta cada segundo gracias al método after() y actualiza las variables de segundos.

El movimiento de la nave se realiza usando un bind que enlaza una determinada tecla con los movimientos en el eje x y el eje y de la nave.

El movimiento de los enemigos se realiza utilizando el método move y una variable con un valor positivo para moverse a través de la ventana y cuando llega al límite de algún borde por medio de una randint el valor de la variable cambia a un número negativo aleatorio para moverse en dirección aleatoria.

Usando el método coords obtenemos la posición de la nave y usando el método bbox se obtiene las coordenadas de la nave y del enemigo y comparándolas se detecta el momento que en colisionar y se resta la vida ya sea de la nave y se elimina el enemigo utilizando las globales que se asignan para la vida de cada uno. Este proceso se repite en los 3 niveles. 

Para el movimiento del enemigo de la dificultad seleccionada nivel se crea una variable que genera la velocidad y su dirección generada por el randint el cual se le asigna al método move.

