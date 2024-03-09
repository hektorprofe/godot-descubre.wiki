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
   * **Top Panel**: Área superior con acceso a los menús de configuración de la escena, el proyecto, el modo depurador, el editor y la ayuda. Más a la derecha tenemos opciones para reproducir el proyecto, la escena actual, detener la ejecución, etc.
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
* Podemos cambiar el color de fondo del `Viewport` desde `Renderizado > Entorno`.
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
* Borramos uno de los dos `Sprite2D` seleccionándolo (`Q`) y pulsando `Suprimir`.
* Guardamos la escena `Control+S`.

![image](https://github.com/hcosta/godot-descubre/assets/748822/8bb1c172-1bec-411e-9a13-78155cfa7083)

# 09. **Transformaciones de los Nodos 2D**

_Experimentar con posicionar, rotar, escalar y torcer un Sprite._

* Todos los nodos derivados de un `Node2D`, como son los `Sprite2D`, soportan cuatro operaciones de transformación. Se trata de una serie de cálculos matemáticos que los motores realizan por nosotros:
    * **Trasladar (posicionar)**: Desde el inspector o usando el modo movimiento `Q`.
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
* Un número no dice mucho, mejor intentemos escribir un texto `print(¡Hola Godot!)`.
* Veréis que no es necesario ejecutar el programa para ver que tenemos un error, la línea es incorrecta.
* Un texto es un tipo de dato especial con sus propias normas de escritura.
* Para que Godot sepa que ese mensaje es un texto debemos escribirlo entre comillas dobles o simples, como en Python.

```gdscript
func _ready() -> void:
    print("¡Hola Godot!")
```

* Si ejecutamos el programa los cambios en el `Script` se guardarán automáticamente, también podemos hacer `Control+S`.
* Felicidades, habéis creado y ejecutado vuestro primer script de código.
* En las próximas 7 prácticas os enseñaré los fundamentos de la programación con GDScript.
* Si nunca habéis programado os sentiréis perdidos, pero tened fe en vuestro yo del futuro y no lo dejéis a medias. 
* Os aseguro que la recompensa por el esfuerzo realizado será enorme, muchos ánimos.

![image](https://github.com/hcosta/godot-descubre/assets/748822/7d4de236-eb6b-4aef-8a5a-6672beb51112)

# 11. **Literales y Variables Simples**

_Explicar cómo declarar y usar variables para almacenar valores como números y cadenas._

* En el anterior experimento nos ha quedado claro que al programar no es lo mismo referirnos a un número que a un texto. 
* Mientras que un número se puede escribir directamente, una cadena de texto requiere delimitarla entre comillas simples o dobles.
* Si sois nuevos en el mundo de la programación, tenéis que grabaros a fuego que la utilidad de programar es manipular información.
* Una información que se representa en forma de datos de diferentes tipos, como por ejemplo los números y las cadenas de texto.
* Cuando llamamos a la función `print("¡Hola Godot!")` con una cadena de texto, estamos pasando un dato con un valor literal.
* Los datos literales se almacenan temporalmente en algún lugar desconocido de la memoria del sistema hasta que se utilizan.
* Sin embargo, a veces queremos saber donde se encuentra ese dato para poder reutilizarlo y ahí es donde aparecen las variables.
* Una variable es la consecuencia de almacenar un dato en un lugar de la memoria identificado con un nombre.
* Siempre que sepamos el nombre de la variable podemos recuperar el valor del dato que hemos guardado en su interior.
* En Godot podemos definir una variable con la palabra clave `var` de la siguiente forma:

```gdscript
func _ready() -> void:
    var mensaje = "¡Hola Godot!"
```

* Al asignar mediante el operador igual un dato a la variable `mensaje`, podemos hacer uso de su valor donde lo necesitamos.

```gdscript
func _ready() -> void:
    var mensaje = "¡Hola Godot!"
    print(mensaje)
    print(mensaje)
    print(mensaje)
```

* Si en lugar de definir la variable dentro de una función como `_ready` la definimos antes de este bloque, exportándola con la sintaxis `@export`, podemos exponerla como una propiedad del Nodo que tiene asignado el script y editarla visualmente, además podemos acceder a ella desde cualquier función definida después:

```gdscript
@export var mensaje = "¡Hola Godot!"

func _ready() -> void:
    print(mensaje)
```

* Utilizar variables con diferentes datos nos permite organizar la información de forma lógica:

```gdscript
@export var nombre = "¡Hola Godot!"
@export var nacimiento = 1989

func _ready() -> void:
    print(nombre, nacimiento)  # Héctor1989
```

* Una variante de la función `print()` llamada `prints()` añade un espacio `space` entre los valores:

```gdscript
@export var nombre = "¡Hola Godot!"
@export var nacimiento = 1989

func _ready() -> void:
    prints(nombre, nacimiento)  # Hector 1989
```

* Esta función nos permite encadenar variables y literales:

```gdscript
func _ready() -> void:
    prints("Me llamo", nombre, "y nací en", nacimiento)  # Me llamo Héctor y nací en 1989
```

* De forma intuitiva podemos utilizar operadores matemáticos para operar números. Por ejemplo:	

```gdscript
func _ready() -> void:
    prints("Me llamo", nombre, "y nací en", nacimiento)  # Me llamo Héctor y nací en 1989

    prints("Tengo o voy a cumplir", edad, "años")  # Tengo o voy a cumplir 35 años
```

* Incluso podemos exportar la variable edad y comprobar como en el inspector remoto se hace el cálculo:

```gdscript
@export var edad = 0

func _ready() -> void:
    prints("Me llamo", nombre, "y nací en", nacimiento)  # Me llamo Héctor y nací en 1989
    edad = 2024 - nacimiento  # Comprobar el inspector remoto después de ejecutar el programa
    prints("Tengo o voy a cumplir", edad, "años")  # Tengo o voy a cumplir 35 años
```

* La función `_ready()` solo se ejecuta una vez al poner en marcha el programa, pero si realizamos el cálculo en una función como `_process` que se llama constantemente, en cada fotograma del juego, al cambiar el año de nacimiento la edad se recalculo automáticamente:

```gdscript
func _process(delta) -> void:
    edad = 2024 - nacimiento  # no se pueden exportar cálculos
```

* Hablaremos sobre la función `_process()` más adelante, por ahora espero que haya quedado clara la diferencia entre un valor literal y una variable.
* Aunque ambos representan información, los valores literales no se pueden reutilizar pero las variables sí.
* Aprenderemos mucho más sobre la marcha así que por ahora dejémoslo aquí.

# 12. **Funciones Sencillas**

_Enseñar a definir y llamar funciones para ejecutar bloques de código._

* ¿Recordáis cuando hablamos de que las funciones son bloques de código reutilizable?
* Godot nos proporciona dos tipos de funciones, las de uso general y las especiales.
* Las funciones `print()` y `prints()` son funciones de uso general disponibles en cualquier lugar y momento. 
* Mientras que las funciones como `_ready` son especiales y están ligadas a momentos de ejecución del programa.
* Estas funciones especiales se llaman automáticamente y lo que hacemos al programarlas en un script es sobrescribirlas.
* Al sobrescribir una función especial podemos ejecutar nuestro propio código en un momento especifico del ciclo de juego.
* Pero quizá haya momentos en que necesitemos una función más personalizada que Godot no nos proporciona.
* Es entonces cuando podemos optar por programar nuestras propias funciones de código reutilizable.
* Para programar una función lo haremos en el bloque principal siguiendo el ejemplo de `_ready`:

```gdscript
func saludar() -> void:
    print("¡Hola Godot!")

func _ready() -> void:    
    # ...
```

* La palabra `void` hace referencia a un tipo de dato vacío y al indicarla con la flecha después del nombre de la función significa que la función no retorna ningún valor explícito. Aunque no es obligatorio ponerlo, ayuda a entender de un vistazo si se retorna algo o no.
* Una vez tenemos definida nuestra función tenemos que llamarla, hacerlo es tan sencillo como ejecutar su nombre con los paréntesis:

```gdscript
func saludar() -> void:
    print("¡Hola Godot!")

func _ready() -> void:    
    saludar()   
    saludar()   
    saludar()
```

* Una función puede recibir y retornar datos, veamos como podemos recibir información para usarla en su interior de forma dinámica.
* Si durante la definición indicamos el nombre de una o más variables, es como si definiéramos esas variables dentro de la función.
* Estas variables se denominan parámetros de la función y permiten capturar los datos por el orden que se le envían:

```gdscript
func saludar(nombre) -> void:
    print("¡Hola ", nombre, ", muchos ánimos aprendiendo Godot!")

func _ready() -> void:    
    saludar("Ana")   
    saludar("Marcos")   
```

* Una misma función con distintos valores de entrada generando diferentes resultados, es es la clave del código dinámico y la reutilización.
* Hagamos otro ejemplo muy sencillo para ilustrar como se retorna un valor desde una función.
* Supongamos que necesitamos programar una función llamada `sumar` que recibe dos números y debe mostrar el resultado:

```gdscript
func sumar(a, b) -> void:    
    print(a+b)

func _ready() -> void:    
    sumar(5, 10)  # 15
```

* Esta función es correcta, el problema es que no nos da mucho juego, porque imaginad que queremos sumar el resultado de la primera llamada `10 y 5` a otro número. ¿Cómo podemos hacerlo?
* Para conseguir esto podemos retornar el valor resultante en lugar de mostrarlo por pantalla con un `print()`, fijaros:

```gdscript
func sumar(a, b) -> void:    
    return a+b
```

* Al retornar un valor podemos indicar de qué tipo es. En este caso se trata de un número entero, por lo que pondremos `int`. Si fuera un número decimal pondriamos `float` y para una cadena de texto el identificador sería `String`:

```gdscript
func sumar(a, b) -> int:    
    return a+b

func _ready() -> void:       
    sumar(10, 5)  # 15
```

* Al ejecutar este código no se muestra ninguna salida, podemos pasar las llamadas directamente a un `print()` para que interprete el resultado de la llamada como un número:

```gdscript
func _ready() -> void:       
    print(sumar(10, 5))  # 15
```

* Como el resultado devuelto se trata como un literal entero podemos operarlo junto otro número o incluso el resultado de otra suma:

```gdscript
func _ready() -> void:       
    var resultado_1 = sumar(10, 5)  # 15
    var resultado_2 = sumar(resultado_1, -3)  # 12 
    print(resultado_2)  # 12

    # Forma directa
    print(sumar(sumar(10, 5), -3))  # 12
```

* Aprovechando que esto es un juego que se ejecuta constantemente, si exportamos las variables podemos calcular la suma dinámicamente calculándola en la función `_process`. Y ya que estamos, una buena práctica es establecer el tipo de dato de cada variable:

```gdscript
@export var numero_1 : int = 10
@export var numero_2 : int = 5
@export var resultado : int  = 0

func _process(delta) -> void:
    resultado = sumar(numero_1, numero_2)
```

* Os reto a programar una calculadora con otras tres funciones llamadas `restar`, `multiplicar` y `dividir` para hacer lo propio con dos números decimales de tipo `float`. Tenéis que exportar los resultados de cada operación en 4 variables llamadas `suma`, `resta`, `multiplicacion` y `division`. Os dejo el programa base, pausad el vídeo, intendadlo y luego os enseño la solución:

```gdscript
# Trabajaremos todo con decimales
@export var numero_1 : float = 10.0
@export var numero_2 : float = 5.0

@export var suma : float = 0
@export var resta : float = 0
@export var multiplicacion : float = 0
@export var division : float = 0

func sumar(a, b) -> int:    
    return a+b

# Completa el programa a partir de aquí

func restar(?) -> ?: 
    return ?

func multiplicar(?) -> ?: 
    return ?

func dividir(?) -> ?:  
    return ?

func _process(delta) -> void:
    suma = sumar(numero_1, numero_2)
    resta = ?
    multiplicacion = ?
    division = ?
```

* Aquí va la solución:

```gdscript
@export var numero_1 : float = 10.0
@export var numero_2 : float = 5.0

@export var suma : float = 0
@export var resta : float = 0
@export var multiplicacion : float = 0
@export var division : float = 0

func sumar(a, b) -> float:    
    return a+b

func restar(a, b) -> float:    
    return a-b

func multiplicar(a, b) -> float:    
    return a*b

func dividir(a, b) -> float:    
    return a/b

func _process(delta) -> void:
    suma = sumar(numero_1, numero_2)
    resta = restar(numero_1, numero_2)
    multiplicacion = multiplicar(numero_1, numero_2)
    division = dividir(numero_1, numero_2)
```

# 13. **Condición If/Else Básica (TODO: Inspector variables)**

_Mostrar cómo usar condiciones para ejecutar diferentes bloques de código._

* En la programación hay dos conceptos elementales relacionados con el control de flujo: las condiciones y los bucles. 
* Centrémonos en las primeras, gracias a las cuales podemos ejecutar un bloque de código o no dependiendo del valor de una variable.
* Para determinar si la condición se cumple es imprescindible saber comparar valores, así que empecemos por ahí.
* A parte de los tipos de datos numéricos como enteros `int` o decimales `float` y textos `String`, existe otro tipo básico llamado `bool`.
* Un dato booleano, también conocido como lógico, es un dato que solo puede representar dos valores: verdadero `true` y falso `false`.

```gdscript
func _ready() -> void:       
    var booleano = true
    print(booleano)  # true
```

* El tipo lógico es muy especial porque sus dos valores son lo contrario uno del otro.
* Mediante el operador de negación `!` o `not` podemos cambiar de valor un booleano a su contrario:

```gdscript
func _ready() -> void:       
    var booleano = true
    print(booleano, !booleano, not booleano, !false)
```

* Lo interesante es que las operaciones comparativas siempre devuelven un booleano `true` o `false`.
* Las dos operaciones comparativas básicas permiten saber si dos valores son iguales `==` o distintos `!=`:

```gdscript
func _ready() -> void:   
    print(true == false)       # false
    print(true != false)       # true
    print("Godot" == "Godot")  # true
    print("Godot" == "godot")  # false
    print("Godot" != "godot")  # true
    print(7 == 3)              # false
    print(7 != 3)              # true
```

* Los datos numéricos permiten además las comparaciones mayor `>`, menor `<`, mayor o igual `>=` y menor o igual `<=`:

```gdscript
func _ready() -> void:   
    print(true == false)       # false
    print(true != false)       # true
    print("Godot" == "Godot")  # true
    print("Godot" == "godot")  # false
    print("Godot" != "godot")  # true
    print(7 == 3)              # false
    print(7 != 3)              # true
    print(7 > 3)               # true
    print(7 >= 7)              # true
    print(7 < 3)               # false
    print(7 <= 3)              # false
```

* El quid de la cuestión es utilizar el resultado de una comparación como fuente para condicionar el código.
* Mediante la instrucción `if` podemos crear un bloque de código condicionando a una expresión booleana verdadera `true`:

```gdscript
func _ready() -> void:   
    if true:
        print("if true se ejecuta?")
    if false:
        print("if false se ejecuta?")
```

* Si utilizamos una comparación en una función con un par de parámetros podemos hacerlo más dinámico:

```gdscript
func comparar_palabras(palabra1, palabra2) -> void:
    if palabra1 == palabra2:
        prints(palabra1, palabra2, "-> Es la misma palabra")
    if palabra1 != palabra2:
        prints(palabra1, palabra2, "-> Son palabras distintas")

func _ready() -> void:   
    comparar_palabras("Godot", "Godot")
    comparar_palabras("Godot", "godot")
```

* El bloque que contiene las instrucciones del `if` tiene una contraparte llamada instrucción `else` que si la encadenamos al `if` permite ejecutar un código cuando la expresión evaluada es `false`. Esto nos ahorrará escribir dos `if` contrarios:

```gdscript
func comparar_palabras(palabra1, palabra2) -> void:
    if palabra1 == palabra2:
        prints(palabra1, palabra2, "-> Es la misma palabra")
    else:
        prints(palabra1, palabra2, "-> Son palabras distintas")

func _ready() -> void:   
    comparar_palabras("Godot", "Godot")
    comparar_palabras("Godot", "godot")
```

* Por último debéis saber que existe la posibilidad de encadenar una o múltiples instrucciones `elif` entre un `if` y un `else` para comprobar otros caso. Para ilustrarlo vamos a crear una función llamada `comparar_numeros` que te diga si un número es mayor, menor o igual que otro:

```gdscript
func comparar_numeros(numero1, numero2) -> void:
    if numero1 > numero2:
        prints(numero1, "es mayor que", numero2)
    elif numero1 < numero2: 
        prints(numero1, "es menor que", numero2)
    elif numero1 == numero2: 
       prints(numero1, "es igual que", numero2)

func _ready() -> void:   
    comparar_numeros(100, 99)
    comparar_numeros(55, 72)
    comparar_numeros(38, 38)
```

* Cuando sabemos que no hay más posibilidades, siempre podemos programar un `else` al final como caso por defecto y funcionará igual:

```gdscript
func comparar_numeros(numero1, numero2) -> void:
    if numero1 > numero2:
        prints(numero1, "es mayor que", numero2)
    elif numero1 < numero2: 
        prints(numero1, "es menor que", numero2)
    else:
        prints(numero1, "es igual que", numero2)
```

* Como véis las condiciones nos permiten llevar el código por diferentes caminos, añadiendo todavía más dinamismo a nuestro código.

# 14. **Match para Controlar el Flujo (TODO: Inspector variables)**

_Mostrar cómo `match` puede usarse como una estructura de control de flujo._

* Las condiciones `if-elif-else` son perfectas para la mayoría de casos, especialmente cuando implican variables. 
* Ahora bien, existe otra forma de condicionar el código cuando queremos comprobar múltiples casos con valores literales.
* En el desarrollo de videojuegos el caso más ilustrativo es lo que se conoce como una máquina de estados.
* Supongamos que necesitamos gestionar los diferentes estados de un personaje que podemos codificar mediante cadenas de texto. Podemos utilizar unos bloques `if-elif-else` para ejecutar el código pertinente en cada caso:

 ```gdscript
var estado = "parado"

if estado == "parado":
    print("El personaje está parado")
elif estado == "caminar":
    print("El personaje está caminando")
elif estado == "correr":
    print("El personaje está corriendo")
elif estado == "atacar":
    print("El personaje está atacando")
else:
    print("El personaje está haciendo otra cosa")
```

* Como véis el código es funcional pero tenemos que escribir constantemente `if estado ==` y lo que sea.
* Godot incluye una instrucción llamada `match` para ejecutar casos específicos. La sintaxis de uso es la siguiente:

 ```gdscript
var estado = "parado"

match estado:
    "parado":
        print("El personaje está parado")
    "caminar":
        print("El personaje está caminando")
    "correr":
        print("El personaje está corriendo")
    "atacar":
        print("El personaje está atacando")
    _:
        print("El personaje está haciendo otra cosa")
```

* Es una instrucción bastante sencilla, pero hay que prestar atención a la correcta tabulación de cada bloque anidado. 
* También fijaros que el caso por defecto se escribe con un símbolo `_`, lo que equivaldría al `else` de una condición `if`.

# 15. **Diccionarios de Datos (TODO: Inspector variables)**

_Enseñar a usar diccionarios para almacenar pares de clave-valor._

* Con lo visto ya podemos crear `Scripts` para jugar con las propiedades de los Nodos, pero antes quiero enseñaros otro concepto importante.
* Hemos aprendido que las variables nos permiten almacenar un dato en su interior, pudiendo ser estos números, cadenas de texto y booleanos
* Pero, ¿y si necesitamos manejar múltiples datos? ¿Tenemos que crear una variable para cada uno? Pues no porque para eso existen las estructuras.
* En esta serie aprenderemos dos estructuras de datos, los diccionarios y los arreglos. Empecemos por los primeros que son más sencillos.
* Un diccionario es una estructura que permite almacenar pares en clave y valor. ¿Qué significa esto?
* Pensad simplemente en un diccionario normal y corriente, las palabras son claves y los significados son sus valores.
* Vamos a recrear un diccionario utilizando una estructura diccionario, es muy fácil:

```gdscript
var diccionario = {
    'abeja': "Insecto que fabrica miel y cera.",
    'escalera': "Construcción para subir y bajar pisos.",
    'hospital': "Lugar donde se cura a personas enfermas.",
    'oro': "Metal amarillo utilizado para hacer joyas."
}

print(diccionario)
```

* Prestad atención a la sintaxis, entre llaves `{}` cada registro en clave-valor se separa con `:` y ente ellos se separan con `,`.
* Ahora para utilizar el diccionario es tan fácil como utilizar hacer referencia a su clave entre corchetes:

```gdscript
print(diccionario['abeja'])
print(diccionario['oro'])
```

* En el desarrollo de videojuegos, los diccionarios son una forma efectiva de almacenar los campos de un registro, por ejemplo los parámetros de un personaje en un juego RPG:

```gdscript
var personaje = {
    'nombre': "Félix",
    'profesion': "Erudito",
    'vida': 150,
    'mana': 300,
    'disponible': false
}

print(personaje)
```

* No tienen mucha más dificultad, solo comentar que podemos crear y modificar los pares a través de la clave como si fueran variables:

```gdscript
personaje['nivel'] = 14
personaje['nivel'] += 1  # operador en asignación para sumar 1 a la variable numérica
prints(personaje['nombre'], "es nivel", personaje['nivel'])
```

* Si queremos borrar un registro utilizaremos un método llamado `.erase()` pasándole la clave.
* Los métodos son funciones internas que tienen las estructuras y otros tipos de datos que se ejecutan con un `.`:

```gdscript
personaje.erase('nivel')
```

* Si la clave no existe se mostrará un error al intentar acceder a su valor:

```gdscript
print(personaje['nivel'])  # Error
```

* Una forma muy útil que tiene GDScript para saber si una clave existe en un diccionario antes de consultarla es con la sintaxis `if _ in`:

```gdscript
personaje.erase('nivel')

if "nivel" in personaje:
    print(personaje['nivel'])  # No falla
else:
    print("La clave 'nivel' no existe en el personaje")
```

* Os animo a experimentar creando un diccionario de traducciones. Podéis almacenar en la clave palabras de colores como `azul`, `rojo`, `verde`... Y en los valores una traducción del color a otro idioma, por ejemplo en inglés `blue`, `red`, `green`... A ver qué se os ocurra para practicar.

# 16. **Arrays de Datos (TODO: Inspector variables)**

_Explicar cómo crear y manipular arrays para almacenar múltiples valores._

* Otra forma de manejar conjuntos de información son los arrays, en español arreglos.
* Un arreglo es una sucesión de valores definidos entre corchetes y separados con comas:

```gdscript
var gastos = [31, 6.75, 8.99, 12, 5]
print(gastos)
```

* Los arreglos se consideran estructuras ordenadas porque sus valores conservan el orden en que se definen.
* Es poble acceder al valor de una posición del arreglo usando un índice numérico entre corchetes.
* El valor del índice para la primera posición siempre empieza valiendo cero, el segundo uno y así:

```gdscript
print(gastos[0])  # 31
print(gastos[1])  # 6.75
print(gastos[2])  # 8.99
```

* Para acceder al valor almacenado al final del arreglo podemos usar el índice `-1`:

```gdscript
print(gastos[-1])  # 5
```

* Podemos modificar el valor de una posición asignando uno nuevo también usando el índice:

```gdscript
gastos[-1] = 9999
print(gastos)
```

* Los arreglos tienen un montón de métodos internos para realizar mil cosas:

```gdscript
gastos.append(100)  # Para añadir un valor al final
print(gastos)
print(gastos.size())   # tamaño
print(gastos.has(500)) # comprobar
print(gastos.count(5)) # contar
print(gastos.min())    # valor mínimo
print(gastos.max())    # valor máximo
```

* No es necesario que todos los valores sean del mismo tipo, podemos mezclarlos para almacenar diferentes campos, aunque para mi gusto un diccionario al tener las claves es más intuitivo. Con arreglos en lugar de claves necesitamos usar las posiciones:

```gdscript
var personaje = ["Félix", "Erudito", 150, 300, false]
```

* Si suponemos que un arreglo es una fila, podemos crear otra fila con los nombres de cada campo para usarlas en conjunto:

```gdscript
var campos = ["nombre", "profesion", "vida", "mana", "disponible"]

prints(campos[0],"->",personaje[0])
prints(campos[1],"->",personaje[1])
prints(campos[2],"->",personaje[2])
prints(campos[3],"->",personaje[3])
prints(campos[4],"->",personaje[4])
``` 

* De hecho, si combinamos dos filas dentro de otra podemos formar una tabla:

```gdscript
var tabla = [
    campos,
    personaje
]

print(tabla)
```

* Esto es equivalente a definir los valores directamente, pero siempre respetando los corchetes:

```gdscript
var tabla = [
    ["nombre", "profesion", "vida", "mana", "disponible"],  # campos,
    ["Félix",  "Erudito",   150,    300,    false]          # personaje
]

print(tabla)
```

* Usando índices ahora en lugar de un valor podemos recuperar las listas completas:

```gdscript
print(tabla[0])  # campos
print(tabla[1])  # personaje
```

* Y ahora viene la mejor parte, si consideramos que `tabla[0]` y `tabla[1]` son en realidad los arreglos, entonces también podemos acceder a sus elementos usando índices. Por lo que si añadimos otro índice al final...

```gdscript
print(tabla[0][0]) # Primer valor de la primera fila o primera columna de la primera fila => nombre
print(tabla[1][0]) # Primer valor de la segunda fila o primera columna de la segunda fila => Félix
```

* Esta forma de organizar datos en tablas se parece mucho al funcionamiento de los registros en ficheros excel y bases de datos.
* Ahora os toca experimentar a vosotros, podéis añadir más personajes en la tabla y manipular sus valores utilizando dos índices.

# 17. **Bucles For Simples (TODO: Inspector variables)**

_Introducir bucles para ejecutar un bloque de código múltiples veces._

* Esta es última lección dedicada estrictamente a los fundamentos de GDScript, a partir de la siguiente estaremos utilizando Nodos para crear verdaderos experimentos interactivos así que vamos a por ello.
* Si hacemos memoria os expliqué que existen dos conceptos elementales relacionados con el control de flujo: las condiciones y los bucles.
* Ya hemos aprendido a utilizar condiciones `if-elif-else` y la sentencia `match` para dividir e flujo del código, así que ahora tocan los bucles.
* Un bucle es un bloque de instrucciones que se ejecuta repetidamente. Existe más de una forma de programarlos pero nosotros nos vamos a centrar únicamente en los bucles `for`, en español conocido como bucle `para`.
* En GDScript el bucle `for` se utiliza en conjunto con una estructura de datos y nos permite repetir un código para cada valor almacenado en la la estructura. Es decir, si tenemos un arreglo con 5 elementos podemos repetir un código 5 veces, una para cada valor almacenado. Lo mismo con cada par clave-valor de un diccionario.
* La sintaxis es muy sencilla porque la propia palabra clave `for` (para) nos explica el funcionamiento:

```gdscript
# Para cada valor en el arreglo repetir el bloque de código
var arreglo = ["Félix", "Erudito", 150, 300, false]
for valor in arreglo:
    print(valor)

# Para cada valor en el diccionario repetir el bloque de código
var diccionario = {'nombre': "Félix", 'profesion': "Erudito", 'vida': 150, 'mana': 300, 'disponible': false }
for valor in diccionario:
    print(valor)  
    
# Para cada clave en el diccionario repetir el bloque de código
for clave in diccionario.keys():
    prints(clave, diccionario[clave])  
```

* Como véis el problema del `for` es que siempre va ligado a una estructura para determinar el número de repeticiones.
* ¿Qué ocurre cuando queremos repetir un bloque de código que no tiene nada que ver con una estructura?
* Para esos casos existe una función llamada `range()` que nos permite recrear un arreglo de longitud determinada:

```gdscript
print(range(10))  # recrear estructura de 10 valores
```

* Generando un rango de números ya podemos repetir un bloque de instrucciones sin contar con una estructura previamente:

```gdscript
# Repetir un código 5 veces
for i in range(5):
    print("Bloque de código repetido") 
```

* En este contexto y por convención suele utilizarse el nombre `i` porque es corto y está vinculado a la palabras `índice` o `iterador`.
* Antes de acabar un par quiero explicaros un par más de cosas que os serán útiles al trabajar con bucles `for` y estructuras.
* Ha quedado claro que este bucle nos permite consultar secuencialmente los valores de un arreglo, ¿pero y si queremos modificarlos?
* Sabemos que para modificar un valor de un arreglo necesitamos hacerlo a través del índice, lo siguiente no nos sirve:

```gdscript
var numeros = [50, 125, 150, 100]
for numero in numeros:
    numero = 9999
print(numeros)  # El arreglo no cambia
```

* La razón por la que no funciona es que `numero` es una variable que existe solo como una copia del valor que se va recorriendo en el arreglo.
* Para modificar esos valores necesitamos su posición en cada repetición y para conseguirlo podemos realizar un pequeño truco. 
* ¿Recordáis un método de los arreglos llamado `size()` que devuelve el número de elementos en un arreglo?
* Utilizando el número que devuelve este método como parámetro de la función `range()` podemos conseguir un índice numérico para cada valor:

```gdscript
var numeros = [50, 125, 150, 100]
print(range(numeros.size()))
```

* Si recorremos el `for` de este rango que concuerda con la longitud de elementos del arreglo podemos acceder a cada posición:

```gdscript
for i in range(numeros.size()):
    prints("La posición", i, "almacena el valor", numeros[i])
```

* Con esto ya tenemos todo lo necesario para modificar un valor de forma secuencial:

```gdscript
for i in range(numeros.size()):
    numeros[i] = 9999
print(numeros)  # El arreglo ha cambiado
```

* Para terminar os quiero enseñar un ejemplo del potencial de las estructuras mezclando diccionarios con arreglos y bucles para trabajar con sus datos.
* Empecemos creando múltiples personajes utilizando diccionarios y es importante que todos compartan las mismas claves:

```gdscript
var felix  = {'nombre': "Félix",  'profesion': "Erudito",   'vida': 150, 'mana': 300}
var arturo = {'nombre': "Arturo", 'profesion': "Caballero", 'vida': 350, 'mana': 150}
var merlin = {'nombre': "Merlín", 'profesion': "Mago",      'vida': 70,  'mana': 500}
var robin =  {'nombre': "Robin",  'profesion': "Arquero",   'vida': 200, 'mana': 100}
```

* Muy bien, tenemos 4 personajes con sus diferentes parámetros, pero hay un pequeño problema.
* Si queremos consultar los campos de todos los personajes tenemos que hacer referencia a ellos individualmente:

```gdscript
print(felix['nombre'], "es", felix['profesion'])
print(arturo['nombre'], "es", arturo['profesion'])
print(merlin['nombre'], "es", merlin['profesion'])
print(robin['nombre'], "es", robin['profesion'])
```

* Por no decir que cada vez que añadamos un nuevo personaje tendremos que modificar el código pertinente.
* Como podéis suponer esto no es óptimo, de hecho hay una norma no escritura en programación que dice:
* Si estás repitiendo código es que lo estás haciendo mal... Y aquí tenemos bastante código repetido.
* ¿Cómo podemos manipular en conjunto todos los personajes? ¿Se os ocurre alguna manera?
* ¿Y si os digo que un arreglo puede almacenar no solo números, cadenas o booleanos sino también otras estructuras?
* Efectivamente, lo que podemos hacer es almacenar todos los diccionarios en un arreglo llamado personajes:

```gdscript
var personajes = [felix, arturo, merlin, robin]
print(personajes)
```

* Esto sería equivalente a definir directamente los valores sin necesidad de usar variables, respetando la sintaxis:

```gdscript
var personajes = [
    {'nombre': "Félix",  'profesion': "Erudito",   'vida': 150, 'mana': 300},
    {'nombre': "Arturo", 'profesion': "Caballero", 'vida': 350, 'mana': 150},
    {'nombre': "Merlín", 'profesion': "Mago",      'vida': 70,  'mana': 500},
    {'nombre': "Robin",  'profesion': "Arquero",   'vida': 200, 'mana': 100}
]
print(personajes)
```

* Ahora utilizando un bucle `for` podemos recorrer cada diccionario como un personaje y manipularlos en conjunto:

```gdscript
for personaje in personajes:
    print(personaje['nombre'], "es", personaje['profesion'])
```

* Antes necesitábamos 4 líneas y un montón de código redundante pero ahora nos basta con un bucle y una línea.
* Además podemos añadir y borrar personajes sin necesidad de modificar constantemente el código para que se adapte.
* Entiendo que hemos visto un montón de conceptos nuevos pero no os abruméis, juntos aprenderemos a dominarlos practicando.
* Lo importante es que con esto terminamos las lecciones más teóricas de introducción a la programación.
* Os felicito por llegar hasta aquí y os animo a continuar porque a partir de ahora la cosa se pone interesante y divertida.
* Estáis a punto de descubrir el verdadero mundo del desarrollo de videojuegos, os espero en la siguiente práctica.

# 18. **Movimiento Básico**

_Aplicar variables para crear movimiento básico de izquierda a derecha._

* Bien, después de este inciso aprendiendo GDScript podemos continuar con nuestros experimentos en Godot.
* En esta experimento vamos a aprender algo básico, cómo se genera la ilusión de movimiento en los videojuegos.
* Volviendo a nuestra escena `Main` vamos a desvincular el script actual pulsando el pergamino con la `X` roja.
* También vamos a reiniciar las propiedades de transformación del icono que dejamos modificadas.
* Dejaremos la posición del Nodo `Icono`, que recordemos es un `Sprite2D`, en la coordenada `(200, 150)`.
* Bien, ahora ¿recordáis aquella función llamada `_process` que se creaba automáticamente con un script?
* Vamos a crear un nuevo script para el nodo `Icon`, podemos llamarlo `res://scripts/Desplazamiento.gd`.
* Fijémonos en la documentación de la función `_process`:

```gdscript
# Called every frame. 'delta' is the elapsed time since the previous frame.
func _process(delta: float) -> void:
    pass
```

* Lo que nos dice es que esta función se llama en cada fotograma y `delta` es una variable que contiene el tiempo que ha pasada entre el fotograma actual y el anterior. Vamos a imprimir por pantalla el valor `delta` en cada fotograma:

```gdscript
# Called every frame. 'delta' is the elapsed time since the previous frame.
func _process(delta: float) -> void:
    print(delta)
```

* Nos aparecerá una ristra interminable de números en la terminal, son números decimales muy pequeños:

```
0.00833333333333
0.00833333333333
0.00833333333333
0.00833333333333
```

* Esto estimados son los segundos que pasan entre cada fotograma. ¿Qué creéis que obtendremos si dividimos 1 segundo entre el tiempo que tarda en ejecutarse cada fotograma?

```gdscript
func _process(delta: float) -> void:
    print(1/delta)
```

* Pues nada más ni nada menos que la cantidad media de fotogramas a los que se ejecuta el videojuego:

```
120
120
120
120
```

* ¡Como veis se ejecuta muchas veces! La cantidad depende de vuestro monitor y posiblemente de la sincronización vertical, por ejemplo en mi caso obtengo unos 120 FPS (`fotogramas por segundo`).
* Si supiéramos un poco más os diría de crear un texto para visualizar los fotogramas en todo momento, pero como aún no sabemos tanto hagamos algo más sencillo.

* Vamos a utilizar un método de la librería `DisplayServer` de Godot que nos permite modificar el título de la ventana por los FPS:
```gdscript
func _process(delta: float) -> void:
    var fps = 1/delta
    DisplayServer.window_set_title(fps)
```

* Veréis que este código fallará, nos dice que no podemos establecer el título con un número. Pero sí que podemos transformar un número a texto, eso no lo he explicado antes porque es mejor verlo sobre la marcha. 
* Mediante la función `str()` podemos transformar un dato numérico a cadena de texto muy fácilmente:

```gdscript
func _process(delta: float) -> void:
    var fps = str(1/delta)  # cast de float a String
    DisplayServer.window_set_title(fps)
```

* Continuando con el experimento, aprovechando que la función `_process` se ejecuta constantemente, ¿Qué ocurriría si incrementamos en `1` la posición horizontal `x` del sprite en cada fotograma? Hagámoslo.
* Como estamos programando un script enlazado a un `Node2D` de tipo `Sprite2D`, éste tiene el conjunto de propiedades `Transform`. Si pasamos el raton por encima de la propiedad `Position` nos da el nombre `position`, ese el código para manipuarla desde el script. Vamos a imprimir la propiedad pantalla a ver que muestra:

```gdscript
func _process(delta: float) -> void:    
    var fps = str(1/delta)  # cast de float a String
    DisplayServer.window_set_title(fps)

    print(position)
```

* Como era de esperar se nos muestra la posición `x` e `y` del sprite en la escena:

```
(200, 150)
(200, 150)
(200, 150)
```

* Sin embargo fijaros que nos aparece entre paréntesis y separada por comas. ¿Parece un arreglo pero lo será?
* Si presionamos la tecla `Control` y a la vez hacemos clic en la palabra `position` nos llevará a la documentación.
* En la documentación podemos aprender que el tipo de dato no es un arreglo sino un `Vector2`.
* Si presionamos en la documentación la definición de `Vector2` nos lleva a otra sección donde explica este tipo.
* Dice textualmente `Estructura de 2 elementos que puede usarse para representas coordenadas 2D u otro par de valores numéricos.` y un poco más abajo tenemos el apartado `Propiedades` donde nos explica que un `Vector2` se compone de dos valores decimales `float x` y `float y`. 
* ¿Esto cuadra con las dos propiedades que conforman la posición no? Son las que vemos en el inspector. 
* Si hacemos clic en ellas en la propia documentación nos dice:

```
float x: El componente X del vector. También se puede acceder utilizando la posición del índice [0].
float y: El componente Y del vector. También se puede acceder utilizando la posición del índice [1].
```

* Lo que nos está diciendo es que podemos manipular los componentes `x` e `y` de dos formas:

```gdscript
func _process(delta: float) -> void:
    prints("Acceso con punto", position.x, position.y)
    prints("Acceso con índice", position[0], position[1])
```

* Sabiendo esto vamos a intentar sumar 1 en cada fotograma a la posición horizontal `x`:

```gdscript
func _process(delta: float) -> void:
    # position.x = position.x + 1 
    position.x += 1
```

* Ahí lo tenemos, un efecto de movimiento de izquierda a derecha.
* Si durante la ejecución cambiamos al modo `Remoto` del `Tree View` y seleccionamos el nodo `Icon` podemos consultar como se modifica el valor de las propiedades en tiempo real.
* Cada vez que sumamos `1` estamos trasladando el sprite 1 píxel a la derecha, en mi caso como se ejecuta 120 veces en un segundo significa que el sprite se mueve a 120 píxeles por segundo en el eje horizontal.
* Mover un nodo de esta forma tiene un problema. ¿Qué creéis que ocurriría si en vuestra máquina se ejecuta a 120 FPS pero un dispositivo de bajos recursos se ejecutase a 30 FPS?
* Pues es óbvio, en vuestra máquina se moverá cuatro veces más rápido que en dispositivo de bajos recursos.
* La idea es que nuestros videojuegos se ejecuten a una velocidad constante independiente de los FPS del dispositivo.
* Para solucionarlo podemos ayudarnos de esa variable llamada `delta`.
* En lugar de mover un sprite una cantidad fija de píxeles por fotograma, lo que podemos hacer es moverlo una cantidad determinada en función del tiempo. Eso lo conseguiremos multiplicando la cantidad que queremos moverlo en un segundo por la variable `delta`:

```gdscript
func _process(delta: float) -> void:
    var velocidad = 100 # en pixeles por segundo
    position.x += velocidad * delta
```

* Trabajar en función del tiempo y no de los fotogramas es básico al crear videojuegos y esa es la razón por la que Godot nos facilita la variable `delta` siempre que sea necesaria.

![image](https://github.com/hcosta/godot-descubre/assets/748822/4c4bf9c0-413d-4441-9848-5f5a63c58415)

# 19. **Interacción con el Teclado**

_Implementar la entrada del teclado para controlar el movimiento o acciones de un Sprite._

* En la práctica anterior hemos visto cómo mover un `Node2D` incrementando su posición `x` en el tiempo. ¿No sería genial ser nosotros a través de las flechas del teclado quien mueve el sprite a la izquierda o la derecha? Vamos a hacerlo.
* Como la función `_process` se ejecuta constantemente podemos comprobar en ella si en ese preciso instante se está presionando una tecla y en caso afirmativo, mediante una condición, ejecutar el movimiento.
* Este concepto de detectar el estado de las teclas, del teclado e inclusi un mando recibe el nombre de captura de `inputs` y representan entradas de información del exterior hacia el programa.
* Cada `input` tiene su propio código y existen diferentes estados para ellos. Por ejemplo, de una tecla concreta podemos comprobar si se esta presionando, si se ha presionado o se se ha dejado de presionar. Cada uno de esos estados de la tecla tiene un código de entrada distinto.
* Podemos configurar nuestros propios inputs desde `Proyecto > Configuración > Mapa de Entrada` añadiendo acciones o utilizar las que tiene por defecto Godot mostrando las `Acciones Integradas`.
* Por ejemplo, la entrada con la clave `ui_accept` será verdadera cuando se presiona la tecla `Enter`, `Kp Enter` o `Space` del teclado.
* O una dirección de movimiento `ui_left` para identificar una dirección a la izquierda está mapeada con la flecha izquierda `Left`, el botón iquierdo de la cruceta del mando o el eje horizontal izquierdo del Joystick. Usar estos `input` es muy útil porque con un solo código podemos programar la entrada desde diferentes dispositivos.
* En cualquier caso vamos a estar usando las acciones `ui_left` y `ui_right`, así que veamos como detectarlas:

```gdscript
var velocidad = 100 # en pixeles por segundo

# Detectamos si presionamos la acción derecha
if Input.is_action_pressed("ui_right"):
    position.x += velocidad * delta
```

* Para programar el movimiento a la izquierda podemos hacer exactamente lo mismo, pero en lugar de sumar a `x` le restamos:

```gdscript
# Detectamos si presionamos la acción izquierda
if Input.is_action_pressed("ui_right"):
    position.x -= velocidad * delta
```

* ¡Ya ya lo tenemos! Hemos creado nuestro primer controlador de movimiento, que también funcionará con un mando si tenéis uno conectado.
* Antes de acabar quiero enseñaros un concepto nuevos que os gustará.
* Se trata de exportar nuestras variables como propiedades en el inspector.
* De la misma forma que podemos modificar los valores de `position` si exportamos la variable `velocidad` para dar la posibilidad de editarla desde la interfaz gráfica.
* Para ello el primer paso es sacar la variable al bloque principal del script, encima de todas las definiciones de funciones:

```gdscript
extends Sprite2D

var velocidad = 100 # en pixeles por segundo
```

* Una vez la tenemos ahí la exportaremos con la siguiente sintaxis:

```gdscript
extends Sprite2D

@export var velocidad: int = 100 # en pixeles por segundo
```

* ¡Listo! Ahora podemos modificar esta variable como una propiedad del nodo usando el inspector.
* Y si ejecutamos el programa podemos modificar el valor al vuelo, lo malo es que se quedará cambiado así que ojo al hacer experimentos.
* Para rizar el rizo yo recomendaría añadir el código de movimiento en una función a parte para tenerlo todo mejor organizado. Refactorizamos un poquito aquí y allá y listo:

```gdscript
extends Sprite2D

@export var velocidad: int = 100 # en pixeles por segundo

func inputs(delta: float) -> void:
    # Detectamos si presionamos la acción derecha
    if Input.is_action_pressed("ui_right"):
        position.x += velocidad * delta

    # Detectamos si presionamos la acción izquierda
    if Input.is_action_pressed("ui_left"):
        position.x -= velocidad * delta
    
# Called every frame. 'delta' is the elapsed time since the previous frame.
func _process(delta: float) -> void:
    DisplayServer.window_set_title(str(1/delta))
    inputs(delta)
```
* Os reto a programar los movimientos arriba y abajo, buscad vosotros mismos las acciones `up` y `down` en el el `Mapa de Entrada` del proyecto para más información.

![image](https://github.com/hcosta/godot-descubre/assets/748822/3905097e-dfc9-495a-a101-180167619d93)

# 20. **Detectar Clics del Mouse**

_Usar el input del mouse para mover un Sprite al lugar clicado._

* En este experimento vamos a seguir explorando los `inputs`, concretamente los del mouse.
* Nuestro objetivo consiste en cambiar la posición del sprite justo donde hagamos clic.
* El primer paso es crear una acción para detectar el clic ya que ésta no se encuentra por defecto.
* En el `Mapa de Entrada` del proyecto desactivamos las acciones integradas.
* Para crear una nueva acción escribiremos un nombre como por ejemplo `clic_izquierdo` y le daremos a `enter`.
* Una vez en la lista la seleccionaremos y presionaremos el botón `+`. 
* En esta subventana podemos hacer clic con el mouse para detectar automáticamente la acción a enlazar.
* La que nos interesa es "Botón Izquierdo del Mouse" y le damos a `Aceptar`.
* Para detectar este clic lo podemos hacer igual que con las teclas:

```gdscript
# Detectamos si presionamos el clic izquierdo
if Input.is_action_pressed("clic_izquierdo"):
    print("Clicado")
```

* La función `is_action_pressed` comprueba contínuamente si presionamos el botón, pero podemos comprobar dos momentos más. Si acabamos de hacer clic `is_action_just_pressed` o si dejamos de hacer clic `is_action_just_released`. Estas variantes se ejecutan una sola vez en lugar de en cada fotograma y son más óptimas:

```gdscript
# Detectamos si presionamos el clic izquierdo
if Input.is_action_just_pressed("clic_izquierdo"):
    print("Recién clicado")
```

* Nuestro próximo objetivo consiste en consultar la posición del mouse sobre el `viewport`. Tenemos dos funciones a nuestra disposición para consultar la posición local y la posición global del cursor:

```gdscript
if Input.is_action_just_pressed("clic_izquierdo"):
    print("Recién clicado")
    prints("posición local", get_local_mouse_position())
    prints("posición global", get_global_mouse_position())
```

* Fijaros que la posición local `(0,0)` concuerda exactamente en el centro del icono, mientras que la posición global `(0,0)` se calcula en referencia a la esquina superior izquierda del viewport.
* Como podéis suponer la que nos interesa es la posición global así que podemos simplemente asignarla a la posición del sprite:

```gdscript
if Input.is_action_just_pressed("clic_izquierdo"):
    print("Recién clicado")
    # Posicionamos el sprite en la posición global del ratón
    position = get_global_mouse_position()
```

* Con esto ya lo tenemos, pero si queremos generar un efecto de arrastrar el sprite contínuamente podemos cambiar la función de `Input` a `is_action_pressed` como la teníamos antes:

```gdscript
if Input.is_action_pressed("clic_izquierdo"):
    # Posicionamos el sprite en la posición global del ratón
    position = get_global_mouse_position()
```

* Ahora que ya sabemos mover sprites y detectar acciones desde dispositivos externos podemos pasar a la siguiente sección de `Experimentos Interactivos`, os espero.
