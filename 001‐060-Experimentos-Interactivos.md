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

* Utilizar variables con diferentes datos nos permite organizar la información de forma lógica:

```gdscript
func _ready() -> void:
    var nombre = "Hector"
    var nacimiento = 1989
    print(nombre, nacimiento)  # Hector1989
```

* Una variante de la función `print()` llamada `prints()` añade un espacio `space` entre los valores:

```gdscript
func _ready() -> void:
    var nombre = "Hector"
    var nacimiento = 1989
    print(nombre, nacimiento)  # Hector 1989
```

* Esta función nos permite encadenar variables y literales:

```gdscript
func _ready() -> void:
    var nombre = "Hector"
    var nacimiento = 1989
    prints("Me llamo", nombre, "y nací en", nacimiento)  # Me llamo Hector y nací en 1989
```

* De forma intuitiva podemos utilizar operadores matemáticos para operar números. Por ejemplo:	

```gdscript
func _ready() -> void:
    var nombre = "Hector"
    var nacimiento = 1989
    prints("Me llamo", nombre, "y nací en", nacimiento)  # Me llamo Hector y nací en 1989
    var edad = 2024 - nacimiento
    prints("Tengo o voy a cumplir", edad, "años")  # Tengo o voy a complir 35 años
```

* Si no necesitamos almacenar un dato en la memoria, no es necesario asignarlo a una variable:

```gdscript
func _ready() -> void:
    var nombre = "Hector"
    var nacimiento = 1989
    prints("Me llamo", nombre, "y nací en", nacimiento)  # Me llamo Hector y nací en 1989
    prints("Tengo o voy a cumplir", 2024-nacimiento, "años")  # Tengo o voy a complir 35 años
```

* ¿Os ha quedado clara la diferencia entre un valor literal y una variable?
* Aunque ambos representan información, los valores literales no se pueden reutilizar pero las variables sí.
* Aprenderemos mucho más sobre la marcha así que por ahora dejémoslo aquí.

# 12. **Funciones Sencillas**

_Enseñar a definir y llamar funciones para ejecutar bloques de código._

* ¿Recordáis cuando hablamos de que las funciones son bloques de código reutilizable?
* Godot nos proporciona dos tipos de funciones, las de uso general y las especiales.
* Las funciones `print()` y `prints()` son funciones de uso general disponibles en cualquier lugar y momento. 
* Mientras que las funciones como `_ready` son especiales y están ligadas a momentos de ejecución del programa.
* Estas funciones especiales se llaman automáticamente y lo que hacemos al pregramarlas en un script es sobreescribirlas.
* Al sobreescribir una función especial podemos ejecutar nuestro propio código en un momento especifico del ciclo de juego.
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
    sumar(10, 5)  # 15
    sumar(-3, 10)  # 7 
```

* Esta función es correcta, el problema es que no nos da mucho juego, porque imaginad que queremos sumar el resultado de la primera llamada `10 y 5` al resultado de la segunda `-3 y 10`. ¿Cómo podemos hacerlo?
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
    sumar(-3, 10)  # 7 
```

* Al ejecutar este código no se muestra ninguna salida, podemos pasar las llamadas directamente a un `print()` para que interprete el resultado de la llamada como un número:

```gdscript
func _ready() -> void:       
    print(sumar(10, 5))  # 15
    print(sumar(-3, 10))  # 7 
```

* Pero otra cosa más interesante que podemos hacer es asignar el resultado de las llamadas a dos variables para reutilizarlas:

```gdscript
func _ready() -> void:       
    var numero1 = sumar(10, 5)  # 15
    var numero2 = sumar(-3, 10)  # 7 
    var resultado = numero1 + numero2  # 22
    print(numero1, "+", numero2, "=", resultado)  # 15+7=22
```

* Os reto a programar otras tres funciones llamadas `restar`, `multiplicar` y `dividir` para hacer lo propio con dos números. Los símbolos de las operaciones son `-`, `*` y `/` respectivamente y no olvidéis devolver un tipo decimal `float` en la función dividir. ¡Muchos ánimos!

# 13. **Condición If/Else Básica**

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

* El bloque que contiene las instrucciones del `if` tiene una contraparte llamada instrucción `else` que si la encadenamos al `if` permite ejecutar un código cuando la expresión evaluada es `false`. Esto nos ahorrarná escribir dos `if` contrarios:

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

# 14. **Match para Controlar el Flujo**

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

* Es una instrucción bastante sencilla, pero hay que prestar atención a la correcta indentación de cada bloque anidado. 
* También fijaros que el caso por defecto se escribe con un simbolo `_`, lo que equivaldría al `else` de una condición `if`.

# 15. **Diccionarios de datos**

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
    'abeja': "Insecto amarillo y negro que fabrica miel y cera.",
    'escalera': "Construcción que sirve para subir y bajar de un piso a otro.",
    'hospital': "Lugar en el que se trata y cura a personas enfermas.",
    'oro': "Metal de color amarillo muy utilizado para hacer joyas."
}

print(diccionario)
```

* Prestad atención a la sintaxis, entre llaves `{}` cada registro en clave-valor se separa con `:` y ente ellos se separan con `,`.
* Ahora para utilizar el diccionario es tan fácil como utilizar hacer referencia a su clave entre corchetes:

```gdscript
print(diccionario['abeja'])
print(diccionario['oro'])
```

* En el desarrollo de videojuegos, los diccionarios son una forma ágil de almacenar registros mapeados en conjunto con los arreglos.
* No tienen mucha más dificultad, solo comentar que podemos crear y modificar los pares a través de la clave como si fueran variables:

```gdscript
diccionario['carretera'] = "Este registro lo creamos sobre la marcha."
print(diccionario['carretera'])

diccionario['carretera'] = "Camino asfaltado por el que circulan vehículos."
print(diccionario['carretera'])
```

* Y si queremos borrar un registro utilizaremos un método llamado `.erase()` pasándole la clave.
* Los métodos son funciones internas que tienen las estructuras y otros tipos de datos que se ejecutan con un `.`:

```gdscript
diccionario.erase('carretera')
```

* Si la clave no existe se mostrará un error al intentar acceder a su valor:

```gdscript
print(diccionario['carretera'])  # Error
```

* Una forma muy útil que tiene GDScript para saber si una clave existe en un diccionario antes de consultarla es con la sintaxis `if _ in`:

```gdscript
diccionario.erase('carretera')

if "carretera" in diccionario:
    print(diccionario['carretera'])  # No falla
else:
    print("La clave 'carretera' no existe en el diccionario")
```

* Os animo a experimentar creando un diccionario de traducciones. Podéis almacenar en la clave palabras de colores como `azul`, `rojo`, `verde`... Y en los valores una traducción del color a otro idioma, por ejemplo en inglés `blue`, `red`, `green`... A ver qué se os ocurra para practicar.

# 16. **Arrays de Datos**

_Explicar cómo crear y manipular arrays para almacenar múltiples valores._

# 17. **Bucles For Simples**

_Introducir bucles para ejecutar un bloque de código múltiples veces._

# 18. **Movimiento Básico**

_Aplicar variables y funciones para crear movimiento básico de izquierda a derecha._

# 19. **Interacción con el Teclado**

_Implementar la entrada del teclado para controlar el movimiento o acciones de un Sprite._

# 20. **Detectar Clics del Mouse**

_Usar el input del mouse para mover un Sprite al lugar clicado._

# 21. **Cambiar Imágenes con el Teclado**

_Cambiar la imagen (textura) de un Sprite utilizando la entrada del teclado._

# 22. **Usar Timers**

_Introducir el uso de timers para hacer que un Sprite aparezca y desaparezca a intervalos._

# 23. **Sonidos Simples**

_Reproducir sonidos en respuesta a eventos como clics del mouse o teclado._

# 24. **Contador Simple**

_Crear un contador que aumenta al interactuar con un Sprite, mostrando el uso de variables para llevar la cuenta._

# 25. **Colisiones Básicas**

_Implementar detección de colisiones para hacer que un Sprite rebote al tocar los bordes de la pantalla._

# 26. **Cambio de Escenas**

_Usar señales o input del teclado para cambiar entre diferentes escenas._

# 27. **Animación Simple**

_Introducir el AnimationPlayer para animar propiedades de los Sprites._

# 28. **Señales Simples**

_Conectar señales para realizar acciones, como cambiar de escena o actualizar UI._

# 29. **Vectores para Movimiento Diagonal**

_Usar vectores para controlar el movimiento diagonal de un Sprite._

# 30. **Input del Mouse para Arrastrar y Soltar**

_Implementar funcionalidad para arrastrar y soltar un Sprite con el mouse._

# 31. **Cambio de Tamaño con el Teclado**

_Ajustar el tamaño de un Sprite usando la entrada del teclado._

# 32. **Rotación Continua**

_Hacer que un Sprite rote constantemente._

# 33. **Seguimiento del Mouse**

_Hacer que un Sprite siga la posición del cursor del mouse._

# 34. **Juego de Atrapar Objetos**

_Crear un juego simple donde se deben atrapar objetos que caen._

# 35. **Generador de Obstáculos**

_Generar obstáculos que el jugador debe esquivar en un juego simple._

# 36. **Uso Básico de Tween para Suavizar Movimientos**

_Aplicar el nodo Tween para crear animaciones suaves de propiedades de objetos._

# 37. **Simulación de Día y Noche**

_Cambiar el ambiente del juego (como el color de fondo) para simular el paso del día a la noche._

# 38. **Juego de Saltos**

_Crear un juego simple donde el Sprite salta al presionar una tecla._

# 39. **Control de Volumen con el Teclado**

_Ajustar el volumen de la música de fondo con la entrada del teclado._

# 40. **Crea tu Propia Música**

_Usar diferentes sonidos y la entrada del teclado para crear secuencias musicales._

# 41. **Dibujar con el Mouse**

_Permitir al usuario dibujar en pantalla siguiendo el movimiento del mouse._

# 42. **Efecto de Invisibilidad**

_Alternar la visibilidad de un Sprite con la entrada del teclado._

# 43. **Cambiar Escenas con Animación**

_Animar la transición entre escenas para crear una experiencia de usuario más fluida._

# 44. **Juego de Memoria Visual**

_Desarrollar un juego simple de memoria donde el jugador debe recordar y seleccionar Sprites ocultos._

# 45. **Laberinto Sencillo**

_Crear un juego de laberinto simple donde el jugador navega a través de un laberinto para alcanzar un objetivo._

# 46. **Temporizador de Cuenta Regresiva**

_Implementar un temporizador que realiza una acción cuando llega a cero._

# 47. **Simulador de Tráfico**

_Crear un juego simple donde se controla el tráfico para evitar colisiones._

# 48. **Balanceo de Plataformas**

_Diseñar un juego que involucre plataformas que se inclinan basadas en el peso del jugador._

# 49. **Simulador de Clima**

_Cambiar dinámicamente los efectos visuales para simular diferentes condiciones climáticas._

# 50. **Juego de Pintar por Números**

_Implementar un juego sencillo donde se colorean áreas basadas en números para revelar una imagen._

# 51. **Crear un Sprite que Cambie de Forma**

_Alternar entre diferentes sprites o formas para un objeto._

# 52. **Juego de Evitar la Lluvia**

_Mover un Sprite para esquivar objetos que caen del cielo._

# 53. **Animación de Explosión Sencilla**

_Crear una secuencia de animación para simular una explosión._

# 54. **Crecimiento de Plantas**

_Simular el crecimiento de plantas con diferentes etapas de crecimiento._

# 55. **Sistema Solar Básico**

_Modelar un sistema solar básico con planetas orbitando alrededor de un sol._

# 56. **Control de Sprite con Acelerómetro (si está disponible)**

_Usar el acelerómetro para controlar el movimiento de un Sprite._

# 57. **Cambio de Gravedad**

_Permitir al usuario cambiar la dirección de la gravedad en el juego._

# 58. **Juego de Disparos Simplificado**

_Crear un prototipo básico de un juego de disparos donde el jugador dispara a objetivos._

# 59. **Patrones de Movimiento para Enemigos**

_Diseñar enemigos que se muevan siguiendo patrones específicos._

# 60. **Recoger y Usar Objetos**

_Recoger objetos que cambian la habilidad o apariencia del personaje._
