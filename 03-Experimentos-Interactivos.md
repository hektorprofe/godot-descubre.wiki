Escena con nombre `SandboxExperiments.tscn` y los scripts en un directorio `scripts/SandboxExperiments`. 

Vamos escondiendo los nodos que no usemos y yastá.

# 18. **Ilusión de Movimiento Básico**

_Aplicar variables para crear movimiento básico de izquierda a derecha._

* Después de este inciso aprendiendo GDScript podemos continuar con nuestros experimentos interactivos.
* En esta experimento vamos a aprender lo más básico, la forma en que se genera la ilusión de movimiento de los videojuegos.
* Volviendo a nuestra escena `Main` vamos a desvincular el script actual pulsando el pergamino con la `X` roja.
* También vamos a reiniciar las propiedades de transformación del icono que dejamos modificadas.
* Dejaremos la posición del Nodo `Icono`, que recordemos es un `Sprite2D`, en la coordenada `(200, 150)`.
* Bien, ahora ¿recordáis la función llamada `_process` que hemos estado utilizando sin saber muy bien qué es?
* Vamos a crear un nuevo script para el nodo `Icon`, podemos llamarlo `res://scripts/Desplazamiento.gd`.
* Y vamos a fijarnos en la documentación de esa función `_process`:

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
@export var velocidad : int = 100  # en pixeles por segundo

func _process(delta: float) -> void:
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

# 21. **Cambiar Imágenes con el Teclado**

_Cambiar la imagen (textura) de un Sprite utilizando la entrada del teclado._

```gdscript
extends Sprite

# Define una lista de rutas a las texturas que deseas usar
var textures = [
    "res://path_to_your_first_image.png",
    "res://path_to_your_second_image.png",
    "res://path_to_your_third_image.png",
    # Añade más según sea necesario
]

var current_texture = 0

func _process(delta):
    # Cambiar a la textura anterior con la flecha izquierda
    if Input.is_action_just_pressed("ui_left"):
        current_texture -= 1
        if current_texture < 0:
            current_texture = textures.size() - 1
        update_texture()

    # Cambiar a la siguiente textura con la flecha derecha
    elif Input.is_action_just_pressed("ui_right"):
        current_texture += 1
        if current_texture >= textures.size():
            current_texture = 0
        update_texture()

func update_texture():
    texture = load(textures[current_texture])
    self.texture = texture
```

# 22. **Usar Timers**

_Introducir el uso de timers para hacer que un Sprite aparezca y desaparezca a intervalos._

```gdscript
extends Sprite

@onready var timer : Timer = $Timer

func _ready():
    # Conectar la señal 'timeout' del Timer o hacerlo desde la interfaz
    timer.connect("timeout", self, "_on_Timeout")

func _on_Timeout():
    # Cambiar la visibilidad del Sprite cada vez que el timer se agota
    visible = !visible
```

# 23. **Sonidos Simples**

_Reproducir sonidos en respuesta a eventos como clics del mouse o teclado._

```gdscript
extends Node

# Pre-cargar tus archivos de sonido si aún no lo has hecho
var my_sound = preload("res://path_to_your_sound_file.ogg")

func _ready():
    $AudioStreamPlayer.stream = my_sound

func _input(event):
    if event is InputEventMouseButton:
        if event.button_index == BUTTON_LEFT and event.pressed:
            # Reproducir sonido en clic izquierdo del mouse
            $AudioStreamPlayer.play()
    elif event is InputEventKey:
        if event.pressed and event.scancode == KEY_SPACE:
            # Reproducir sonido con la tecla Espacio
            $AudioStreamPlayer.play()
```

# 24. **Contador Simple**

_Crear un contador que aumenta al interactuar con un Sprite, mostrando el uso de variables para llevar la cuenta._

```gdscript
extends Node2D

var counter = 0 # La variable del contador

func _ready():
    $Sprite.connect("mouse_entered", self, "_on_Sprite_mouse_entered")
    update_label()

func _input(event):
    if event is InputEventMouseButton and event.pressed and event.button_index == BUTTON_LEFT:
        # Comprueba si el cursor está sobre el Sprite y aumenta el contador
        if $Sprite.get_rect().has_point($Sprite.to_local(event.position)):
            counter += 1
            update_label()

func update_label():
    $Label.text = str(counter)
```

# 25. **Colisiones Básicas**

_Implementar detección de colisiones para hacer que un Sprite rebote al tocar los bordes de la pantalla._

```gdscript
extends Area2D

func _ready():
    # Asegúrate de conectar las señales para detectar áreas y cuerpos entrando.
    connect("area_entered", self, "_on_CollisionArea_area_entered")
    connect("body_entered", self, "_on_CollisionArea_body_entered")

# Colisiones contra áreas
func _on_CollisionArea_area_entered(area):
    # Detección a partir del nombre del nodo
    if area.name == "MovingObject":
        print("El objeto en movimiento ha entrado en la zona de colisión.")

# Colisiones contra cuerpos
func _on_CollisionArea_body_entered(body):
    if "Wall" in body.get_groups():
        print("Un StaticBody2D del grupo Wall ha sido tocado.")
```

# 26. **Cambio de Escenas**

_Usar input del teclado para cambiar entre diferentes escenas._

```gdscript
extends Node

func _ready():
    # Esto asegura que el nodo no sea eliminado al cambiar de escena.
    if is_inside_tree():
        get_tree().root.add_child(self)
        self.owner = get_tree().root

func _input(event):
    if event is InputEventKey and event.pressed:
        if event.scancode == KEY_F1:
            change_scene("res://Scene1.tscn")
        elif event.scancode == KEY_F2:
            change_scene("res://Scene2.tscn")
        elif event.scancode == KEY_F3:
            change_scene("res://Scene3.tscn")

func change_scene(scene_path: String): 
    get_tree().change_scene(scene_path)
```

# 27. **Señales Personalizadas**

_Crear una señal personalizada para cambiar el color de un sprite._

* Crea una Nueva Escena y añade un nodo de tipo Node como el nodo raíz.
* Añade un Nodo Sprite como hijo del nodo Node. Asegúrate de que el Sprite tenga asignada una textura para que sea visible.
* Crea un Script para el nodo Node y ábrelo.
* En el editor de scripts, define una señal personalizada y un método que emitirá la señal:

```gdscript
extends Node

# Definir una señal personalizada
signal color_changed(new_color)

func _ready():
    # Conectar la señal personalizada a un método receptor en este mismo nodo.
    connect("color_changed", self, "_on_color_changed")

func _input(event):
    if event is InputEventKey and event.pressed:
        if event.scancode == KEY_SPACE:
            # Emitir la señal con un color aleatorio al presionar Espacio
            emit_signal("color_changed", Color(randf(), randf(), randf()))

func _on_color_changed(new_color):
    # Cambiar el color del Sprite hijo cuando la señal es recibida
    $Sprite.modulate = new_color
```

# 28. **Animación Simple con Propiedades**

_Introducir el AnimationPlayer para animar propiedades de los Sprites._

* Crea una Nueva Escena y añade un nodo de tipo Node2D como el nodo raíz.
* Añade un Nodo Sprite como hijo del nodo Node2D. Asegúrate de asignarle una textura al Sprite para que sea visible.
* Añade un Nodo AnimationPlayer, haz clic derecho sobre el nodo raíz (Node2D) y selecciona "Añadir Hijo Nodo".
* Busca y añade un nodo AnimationPlayer y crea una Nueva Animación.
* Selecciona el nodo AnimationPlayer en el árbol de la escena.
* En el panel inferior de la ventana de Godot, verás las pestañas para el AnimationPlayer. Haz clic en "Animación" > "Nueva Animación".
* Ponle un nombre a tu animación, como "ColorScaleAnimation".
* Añadir Pistas de Animación:
    * Con la animación "ColorScaleAnimation" seleccionada, haz clic en "Añadir Pista" y luego selecciona "Añadir Pista de Propiedad".
    * En el árbol de la escena que aparece, selecciona el Sprite y luego elige la propiedad modulate para animar el color.
    * Repite el proceso para añadir otra pista de propiedad, pero esta vez selecciona la propiedad scale del Sprite para animar la escala.
* Editar los Keyframes:
    * Para modulate, haz clic en el nuevo keyframe (marco clave) en el tiempo 0 y establece el color inicial que desees.
    * Avanza en la línea de tiempo hasta el final de tu animación (por ejemplo, a los 5 segundos) y añade otro keyframe con un color diferente.
    * Haz lo mismo para scale, estableciendo el tamaño inicial en el tiempo 0 y un tamaño diferente para el final de la animación.
    * Configura la Reproducción de la Animación:

* En las propiedades del AnimationPlayer, puedes ajustar la reproducción de la animación, como establecerla en bucle si lo deseas, marcando la casilla "Loop".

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

# 34. **Uso de Tween para Suavizar Movimiento**

_Aplicar el nodo Tween para crear animaciones suaves de propiedades de objetos._

# 35. **Cambiar la Visibilidad**

_Alternar la visibilidad de un Sprite con la entrada del teclado._

# 36. **Cambiar Escenas con Animación**

_Animar la transición entre escenas para crear una experiencia de usuario más fluida._

# 37. **Cambio de Gravedad**

_Permitir al usuario cambiar la dirección de la gravedad en el juego._

# 38. **Control de Volumen con el Teclado**

_Ajustar el volumen de la música de fondo con la entrada del teclado._

# 39. **Temporizador de Cuenta Regresiva**

_Implementar un temporizador que realiza una acción cuando llega a cero._

# 40. **Sprite que Cambia de Forma**

_Alternar entre diferentes sprites o formas para un objeto._

# 41. **Animación de Explosión Sencilla**

_Crear una secuencia de animación para simular una explosión._

# 42. **Cámara que Sigue al Jugador**

_Configurar la cámara para que siga al Sprite del jugador._