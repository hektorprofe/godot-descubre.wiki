# 01. **Ejecutar Godot por Primera Vez** 

_Descargar y ejecutar Godot, observar y describir la pantalla inicial._

* Descargar Godot desde la web oficial [https://godotengine.org](https://godotengine.org). 
* Comentar que es posible instalarlo desde Steam pero no es tan recomendable (múltiples versiones). 
* Explicar las dos versiones `Latest` y `Long Time Support` (estable). Otras versiones en `Descargas`.
* Explicar que Godot 4.0 es casi un nuevo motor, en la serie usaremos la versión `Latests`. 
* Si un experimento deja de funcionar hacerlo saber por Discord.
* Godot viene comprimido, descomprimirlo y ejecutarlo.
* Observar y comentar la ventana principal, el `Administrador de Proyectos`.
* Desde ahí se pueden crear, importar, eliminar proyectos.
* Cambiar el idioma a español si no lo está desde la esquina superior derecha.
* Consultar la información de Godot desde el botón `Acerca de`.
* Explicar la diferencia entre los proyectos locales y de librería. 

![image](https://github.com/hcosta/godot-descubre/assets/748822/1b7831e7-94a7-4494-b06f-e28e6d3d13be)

# 02. **Explorar el Administrador de Proyectos**

_Aprender a nombrarlo y seleccionar un directorio._

* Abrir el `Administrador de Proyectos`.
* Crear un proyecto llamado `Descubre Godot`, crear su carpeta y comentar las opciones del `Renderizador`.
* Dejar `Git` como metadatos de control de versión, útil para subirlo a un repositorio como Github.
* Presionar `Crear y editar`, luego cerrar Godot y localizar el proyecto en el disco duro.
* Abrir de nuevo el `Administrador de Proyectos`.
* Eliminar proyecto de la lista y volver a importarlo.
* Crear un Tag `fundamentos` y ver como filtrarlo.
* Añadir el proyecto como `Favorito` para que siempre salga arriba del todo.

![image](https://github.com/hcosta/godot-descubre/assets/748822/75e2f1b7-0b0e-4797-9a80-2435e1a807f7)

# 03. **Explorar la Interfaz del Motor**

_Identificar las áreas principales (Viewport, Scene Tree, Inspector)._

* Abrir el proyecto `Descubre Godot`.
* Explicar que un motor es un programa complejo con muchas posibilidades, fácilmente abrumador.
* Identificar las 4 áreas más importantes del editor.
   * **Top Panel**: Área superior con acceso a los menús de configuración de la escena, el proyecto, el modo debug, el editor y la ayuda. Más a la derecha tenemos opciones para reproducir el proyecto, la escena actual, detener la ejecución, etc.
   * **Viewport**: Área de visualización central, muestra el contenido de la escena actual, es interactivo y refleja cambios en tiempo real. Nos permite alternar entre cuatro pantallas: Escena en modo 2D, en modo 3D, el editor de Scripts y la librería de recursos. Los Viewports 2D y 3D incluyen una **Toolbar** (barra de herramientas) con opciones de visualización y transformación de los nodos seleccionados. Por ejemplo moverlos, rotarlos, escalarlos...
   * **Scene Tree**: Área que representa la jerarquía de nodos de la escena, facilita la gestión y organización de los nodos.
   * **Inspector**: Área que permite ver y editar las propiedades de los nodos seleccionados en la Scene Tree, sus componentes y scripts.
* Otras áreas dignas de mención: 
   * **File System**: Área con la jerarquía de directorios y ficheros multimedia que forman el proyecto.
   * **Bottom Panel (Output y Debug)**: Áreas para mostrar mensajes y datos de salida, impresiones y analizar la ejecución del proyecto.
* Las demás áreas son para usos más específicos como Audio, Animación, Editor de Shaders... Es mejor aprender sobre ellas sobre la marcha.

![image](https://github.com/hcosta/godot-descubre/assets/748822/97aedccd-c8e8-4d57-97f2-83b8b3cb57eb)

# 04. **Explorar la Jerarquía de Nodos**

_Aprender sobre los Nodos de Godot._

* Godot se basa en la idea de crear escenas que a su vez pueden formar parte de otras escenas, como una jerarquía.
* Una escena sirve solo para representar un escenario, sino que en ellas podemos moldear las entidades que forman el proyecto. Por ejemplo los personajes, enemigos, objetos decorativos, interactivos y muchísimo más.
* Observar como en una escena vacía el área `Tree View` y la opción `Crear Nodo Raiz`. 
* Un `Nodo` en Godot es como un bloque de lego, por si solo no tiene mucha utilidad, pero uniendo varios podemos dar forma a objetos. 
* Al desplegar la opción `Otro Nodo` podemos observar la jerarquía de clases, empezando con la superclase `Node`.
* Dependiendo de si estamos trabajando en proyectos 2D o 3D encontramos dos subclases esenciales:
    * **Node2D**: Los nodos que heredan esta clase representan objetos de juego en 2D. 
    * **Node3D**: Los nodos que heredan esta clase representan objetos de juego en 3D. 
* También tenemos la subclase de **Control** que engloba los nodos relacionados con la interfaz gráfica de usuario.
* Y otras subclases más especificas para controlar la ventana, las animaciones, la reproducción de audio, agentes de navegación, temporizadores y mucho más.

![image](https://github.com/hcosta/godot-descubre/assets/748822/a6cb45c3-8c10-4f36-8ab4-1ab626f34d19)

# 05. **Explorar un Nodo 2D**

_Aprender sobre los Nodos 2D, sus propiedades y clases heredadas._

* Trabajar con Nodos 2D requiere establecer la pantalla 2D en el `Viewport`.
* Creamos un `Nodo2D` para utilizarlo como Nodo raíz desde `Otro Nodo > Node2D` o seleccionando `Escena 2D` directamente.
* Al seleccionar el `Nodo 2D` creado observamos el área `Inspector`.
* La clase `Nodo 2D` tiene un grupo de propiedades llamado `Transform`, pero también hereda los grupos de propiedades `CanvasItem` y `Node`. Si revisamos de nuevo la jerarquía, la clase `CanvasItem` es subclase de `Node` y su vez es la superclase de `Node2D` y `Control`, de ahí que heredemos las propiedades de ambas. Haciendo una metáfora, la clase `CanvasItem` sería la madre de `Node2D` y `Node` su abuela.
* Desplegar el grupo `Transform` y observar las propiedades de transformación.
* Mover el `Nodo2D` con el mouse arrastrándolo con el modo de selección activo (tecla `Q`).
* Observar como se modifican las propiedades de posición `X` e `Y`, para el alto y ancho respectivo de la esquina superior izquierda.
* Reiniciar la posición usando el ícono de la `flecha giratoria` o `Control+Z`.

![image](https://github.com/hcosta/godot-descubre/assets/748822/e4346c18-84e2-4440-9b9f-2a1c118cadf7)

# 06. **Guardado y Carga de Escenas**

_Practicar el guardado y carga de escenas._

* Para ejecutar el juego se requiere por lo menos una escena. 
* Podemos guardar la actual desde `Escena > Guardar Escena` o haciendo `Control+S`.
* Una buena práctica consiste en crear un directorio `scenes` para organizar ahí nuestras escenas.
* Podemos guardarla como `Main.tscn`, que significa "principal" en inglés.
* Presionamos el botón de reproducir o  `F5` y `Seleccionar actual` para establecerla como escena principal.
* Se ejecutará el proyecto con ese color gris de fondo automáticamente.
* Para detener el proyecto podemos cerrarlo o presionar `F8`.
* Si tenemos cambios sin guardar en la escena, el título de la ventana empezará con `(*)`.
* Si cerramos Godot, nos pedirá confirmar si queremos guardar los cambios.
* En caso de que el sistema se detenga súbitamente los cambios pendientes no se guardarán.
* Por eso es aconsejable guardar manualmente con `Control+S` después de cada modificación.
* Cerramos la escena desde su pestaña en el `Viewport`.
* Abrimos de nuevo la escena haciendo doble clic en ella desde el `File System`.

![image](https://github.com/hcosta/godot-descubre/assets/748822/4b893323-7ed6-441d-ad17-120ba0ab0538)

# 07. **Explorar la Configuración del Proyecto**

_Aprender a configurar el proyecto y modificar el color de fondo._

* En el menú `Proyecto` encontraremos diferentes opciones.
* La más importante es `Configuración del Proyecto`, la abrimos.
* En esta ventana podemos cambiar los parámetros del proyecto actual.
* Tenemos muchas pestañas que iremos descubriendo a lo largo de la serie.
* Vamos a centrarnos solo en la pestaña `General`.
* Esta sección incluye muchas opciones para personalizar la aplicación.
* Echemos un vistazo por encima a alguno de los grupos (`Aplicación` y `Monitor`).
* Podemos cambiar el color de fondo del `Viewport` desed `Renderizado > Entorno`.
* Un posible aviso en la terminal de `Salida` es que el importador de Blender está activado pero no configurado. 
* Como no sabemos exactamente donde se encuentra la opción podemos filtrar por la palabra `blender`.
* Si no tenéis el programa `Blender` desactivad la opción de `Sistema de archivos > Importar`.
* Cerramos la ventana, `Guardar y reiniciar` y problema solucionado.
* Ahora ya sabemos desde donde configurar el proyecto actual.

![image](https://github.com/hcosta/godot-descubre/assets/748822/49e39717-20c9-472a-a9d4-6fc0ec3e8c07)

# 08. **Añadir un Nodo Sprite2D**

_Aprender a añadir un nodo Sprite2D y asignarle una imagen._

* Nuestro `Node2D` es muy aburrido, vamos a configurarle una imagen.
* Para integrar una imagen en el espacio 2D del juego necesitamos establecerla como un `Sprite`.
* Todos los proyectos de Godot traen una imagen `icon.svg` que podemos usar de referencia.
* Podemos añadir un nuevo nodo de tipo `Sprite2D` y configurar su textura arrastrándola al campo.
* Al hacerlo la textura se creará automáticamente como una `CompressedTexture2D`.
* Si arrastramos el `icon.svg` al `Viewport` se creará un nodo `Sprite2D` automáticamente.
* Ahora tenemos dos nodos `Sprite2D` hijos de `Node2D`, esto nos permite por ejemplo esconder sus nodos hijos utilizando el icono del `ojo`.
* Podemos moverlos en conjunto (`W`), ya que los hijos siempre están posicionados en referencia a la posición del padre.
* Vamos a dejar por defecto la posición `(0,0)` del nodo padre.
* El nombre `Node2D` no dice mucho, podemos cambiarlo por el de la escena `Main`.
* Si ejecutamos el proyecto `F5` podemos ver el resultado final.
* Detenemos la ejecución `F8`
* Borramos uno de los dos `Sprite2D` seleccionandolo (`Q`) y pulsando `Suprimir`.
* Guardamos la escena `Control+S`.

![image](https://github.com/hcosta/godot-descubre/assets/748822/8bb1c172-1bec-411e-9a13-78155cfa7083)

# 09. **Transformaciones de los Nodos 2D**

_Experimentar con posicionar, rotar, escalar y torcer un Sprite._

* Todos los nodos derivados de un `Node2D`, como son los `Sprite2D`, soportan cuatro operaciones de transformación. Se trata de una serie de cálculos matemáticos que los motores realizan por nosotros:
    * **Posicionar**: Desde el inspector o usando el modo movimiento `Q`.
    * **Rotar**: Desde el inspector o usando el modo rotación `E`.
    * **Escalar**: Desde el inspector o usando el modo escalar `S`
    * **Torcer**: Desde el inspector.
* Experimentar con los diferentes modos y transformaciones, observando las propiedades.

![image](https://github.com/hcosta/godot-descubre/assets/748822/7214d9bf-26f9-4426-b464-a8c07dfc729b)

# 10. **Introducción a GDScript**

_Escribir un script simple que imprima "¡Hola Godot!" en la consola._

* Mediante la programación podemos modificar el valor de las propiedades de los nodos.
* En Godot cada `Nodo` permite enlazar un bloque de código con las instrucciones que debe ejecutar.
* Estos bloques de código se denominan `Scripts` y Godot permite programarlos en GDScript, C#, C y C++.
* En esta serie vamos a utilizar el lenguaje GDScript, se parece mucho a Python y es muy amigable.
* Podemos crear un `Script` en el nodo seleccionado presionando el icono del pergamino o desde el inspector.
* Vamos a añadir un `Script` a nuestro nodo `Main` y lo guardaremos en el directorio `scripts/Main.gd`.
* Dejaremos marcada la opción `Plantilla`, eso generará un código inicial de prueba.
* Al crearlo se abrirá el editor integrado de `Scripts` con el código de prueba: 

```gdscript
extends Node2D

# Called when the node enters the scene tree for the first time.
func _ready() -> void:
    pass # Replace with function body.
```

* Si nunca habéis programado esto será muy confuso, pero no os preocupéis. Más que saber de memoria las instrucciones, lo importante es hacerse una idea de lo que el código está haciendo.
* Arriba del todo la línea `extends Node2D` indica que el script extiende un `Nodo2D`, eso significa que desde el código del script tenemos acceso a las propiedades de esa clase de Nodo.
* A continuación se definen dos conjuntos de código `_ready` y `_process`. La palabra delante `func` nos indica que esos conjuntos son `funciones` de código y están enlazadas, tal y como se explica en los comentarios encima de ellas.
* Los comentarios no se interpretan, empiezan con un corchete `#` y nos permiten realizar anotaciones en el script.
* Estas dos funciones están enlazadas a dos momentos durante la ejecución del nodo. 
* La función que nos interesa por ahora es `_ready`, la otra podemos borrarla. `Ready`, del inglés `preparado`, se llama cuando el nodo entra al árbol de escenas por primera vez, es decir, se ejecuta una sola vez al cargar la escena actual.
* Dentro de la función encontramos una instrucción llamada `pass`, ésta no hace nada y solo se utiliza para indicar que la función está vacía. Es necesaria porque una función debe tener por lo menos una instrucción. Sabemos que está dentro de la función porque está a una tabulación o cuatro espacios respecto al resto del código del script. El editor nos muestra las tabulaciones con una flecha, eso nos ayuda a entenderlo mejor.
* Vamos a borrar ese `pass` y a escribir nuestra primera instrucción de código, que como manda la tradición es un saludo.
* Escribiremos `print()` y ejecutaremos el programa, veremos que no pasa nada.
* Esto que hemos escrito es la llamada de una función que nos proporciona Godot identificada con el nombre `print`. 
* Las funciones son bloques de código con un nombre, sirven para organizar código en su interior y eso las hace reutilizables.
* En este caso la función `print()` permite mostrar datos en la terminal de `Salida`. Como no le hemos indicado ningún dato no se muestra nada. Podemos consultar la documentación de la función `print()` presionando `Control+Clic` en ella, pero está en inglés.
* Si le pasamos un número entre los paréntesis la cosa cambiará `print(12345)`.
* Un número no dice mucho, mejor intentemos escribr un texto `print(¡Hola Godot!)`.
* Veréis que no es necesario ejecutar el programa para ver que tenemos un error, la línea es incorrecta.
* Un texto es un tipo de dato especial con sus propias normas de escritura.
* Para que Godot sepa que ese mensaje es un texto debemos escribirlo entre comillas dobles o simples, como en Python.

```gdscript
func _ready() -> void:
    print("¡Hola Godot!")
```

* Si ejecutamos el programa los cambios en el `Script` se guardarán automáticamente, también podemos hacer `Control+S`.
* Felicidades, habéis creado vuestro primer programa utilizando código.

![image](https://github.com/hcosta/godot-descubre/assets/748822/7d4de236-eb6b-4aef-8a5a-6672beb51112)

11. **Movimiento Básico**

Crear un script que mueva un Sprite de izquierda a derecha continuamente.

12. **Interacción con el Teclado**

Cambiar la dirección del movimiento con las flechas del teclado.

13. **Usar Timers**

Hacer que un Sprite aparezca y desaparezca cada segundo.

14. **Detectar Clics del Mouse**

Mover un Sprite al lugar donde el usuario hace clic en la pantalla.

15. **Cambiar Imágenes con el Teclado**

Al presionar diferentes teclas, cambiar la imagen del Sprite.

16. **Sonidos Simples**

Reproducir un sonido corto cuando ocurra una acción específica (por ejemplo, al hacer clic).

17. **Contador Simple**

Mostrar un contador en pantalla que aumente al hacer clic en un Sprite.

18. **Colisiones Básicas**

Hacer que un Sprite 'rebote' al llegar al borde de la pantalla.

19. **Cambio de Escenas**

Crear dos escenas y aprender a cambiar entre ellas con un clic.

20. **Animación Simple**

Usar AnimationPlayer para hacer una animación simple (como un Sprite que parpadea).

21. **Variables Simples**

Crear variables para almacenar puntuaciones o contadores.

22. **Funciones Sencillas**

Escribir una función que resetee el contador a 0.

23. **If/Else Básico**

Cambiar el color de un Sprite basado en la puntuación.

24. **Bucles For Simples**

Usar un bucle para crear múltiples Sprites automáticamente.

25. **Arrays Básicos**

Almacenar varios Sprites en un array y modificarlos todos a la vez (por ejemplo, cambiar su visibilidad).

26. **Diccionarios para Almacenar Datos**

Crear un diccionario para almacenar nombres de Sprites y sus puntuaciones.

27. **Señales Simples**

Conectar un botón para que realice una acción (por ejemplo, cambiar de escena o reiniciar el juego).

28. **Uso de match para Control de Flujo**

Similar a un switch, usar match para ejecutar diferentes acciones basadas en una variable.

29. **Vectores para Movimiento Diagonal**

Mover un Sprite diagonalmente ajustando sus vectores de velocidad.

30. **Input del Mouse para Arrastrar y Soltar**

Mover un Sprite arrastrándolo con el mouse.

31. **Cambio de Tamaño con el Teclado**

Aumentar o disminuir el tamaño de un Sprite con teclas específicas.

32. **Rotación Continua**

Hacer que un Sprite rote constantemente.

33. **Seguimiento del Mouse**

Un Sprite sigue el cursor del mouse en tiempo real.

34. **Juego de Atrapar Objetos**

Sprites caen y el jugador debe atraparlos con otro Sprite.

35. **Generador de Obstáculos**

Crear obstáculos que el jugador debe esquivar.

36. **Uso Básico de Tween para Suavizar Movimientos**

Aplicar Tween para animar el movimiento de un Sprite.

37. **Simulación de Día y Noche**

Cambiar el color de fondo de la escena con el tiempo.

38. **Juego de Saltos**

Un Sprite salta cuando el usuario presiona una tecla.

39. **Control de Volumen con el Teclado**

Ajustar el volumen de la música de fondo con las teclas.

40. **Crea tu Propia Música**

Usar diferentes sonidos para crear secuencias musicales con teclas.

41. **Dibujar con el Mouse**

Dibujar en pantalla siguiendo el movimiento del mouse.

42. **Efecto de Invisibilidad**

Hacer que un Sprite se vuelva invisible y luego visible nuevamente.

43. **Cambiar Escenas con Animación**

Animar la transición entre escenas.

44. **Juego de Memoria Visual**

Mostrar y ocultar Sprites, y el jugador debe recordar su ubicación.

45. **Laberinto Sencillo**

Crear un laberinto que el jugador debe navegar.

46. **Temporizador de Cuenta Regresiva**

Un temporizador que cuenta regresivamente y realiza una acción al terminar.

47. **Simulador de Tráfico**

Mover vehículos en diferentes direcciones y evitar colisiones.

48. **Balanceo de Plataformas**

Crear plataformas que se inclinen con el peso del personaje.

49. **Simulador de Clima**

Cambiar elementos visuales según el "clima" seleccionado.

50. **Juego de Pintar por Números**

Rellenar áreas de un dibujo con colores específicos.

51. **Crear un Sprite que Cambie de Forma**

Alternar entre diferentes formas o imágenes.

52. **Juego de Evitar la Lluvia**

Mover un Sprite para evitar objetos que caen del cielo.

53. **Animación de Explosión Sencilla**

Mostrar una secuencia de Sprites para simular una explosión.

54. **Crecimiento de Plantas**

Simular el crecimiento de una planta con diferentes etapas.

55. **Sistema Solar Básico**

Mover planetas alrededor de un sol central.

56. **Control de Sprite con Acelerómetro (si está disponible)**

Usar datos del acelerómetro para mover un Sprite.

57. **Cambio de Gravedad**

Invertir la gravedad en la escena con una tecla.

58. **Juego de Disparos Simplificado**

Disparar proyectiles a objetivos en movimiento.

59. **Patrones de Movimiento para Enemigos**

Crear enemigos que se muevan en patrones específicos.

60. **Recoger y Usar Objetos**

Recoger objetos que cambian la habilidad o apariencia del personaje.
