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

# 21. **Cambiar imágenes con teclado**
_Mediante el teclado cambiar las imágenes de un sprite._

![icon-green](https://github.com/hcosta/godot-descubre/assets/748822/88e5b919-98d1-447d-933e-dd4286ad8af1)
![icon-red](https://github.com/hcosta/godot-descubre/assets/748822/fbaa690c-6153-4c9a-a809-dee5e9e83ad5)
![icon-yellow](https://github.com/hcosta/godot-descubre/assets/748822/03ecfdc3-0a40-4b95-89eb-1438f77e600a)

La lista de sprites son el logo de Godot modificado de color usando `modulate`, si es que se puede al asignarlo.

```gdscript
extends Sprite

# Define una lista de rutas a las texturas que deseas usar
@export var textures : Array[Sprite2D]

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

# 22. **Rotación y escalado**
_Como funciona la rotación en grados y radianos y el escalado._

```gdscript
extends Sprite

# Variables para controlar la velocidad de rotación y escala
var rotation_speed_degrees = 90 # Grados por segundo
var rotation_speed_radians = PI # Radianes por segundo, PI radianes son 180 grados
var scaling_speed = 0.5 # Unidades de escala por segundo

func _ready():
    # Configuración inicial opcional
    pass

func _process(delta):
    # Ejemplo de rotación en radianes
    rotate(rotation_speed_radians * delta)
    # Si prefieres rotar en grados, puedes usar la siguiente línea en su lugar
    var degrees_to_radians = deg_to_rad(rotation_speed_degrees)
    rotate(degrees_to_radians * delta)

    # Ejemplo de escalado
    scale = scale + Vector2(scaling_speed * delta, scaling_speed * delta)

    # Para demostrar la conversión entre grados y radianes, podríamos imprimir los valores
    var angle_in_degrees = rotation_degrees
    var angle_in_radians = rotation
    print("Ángulo en grados: ", angle_in_degrees, ", Ángulo en radianes: ", angle_in_radians)

    # Nota: `rotation_degrees` y `rotation` son propiedades que obtienen o establecen la rotación del Sprite
    # en grados o radianes, respectivamente.
```

# 23. **Movimiento diagonal rectificado**
_Descubrir el bug del movimiento diagonal y rectificar la velocidad._

Cuando implementas movimiento diagonal en un videojuego utilizando los métodos comunes de sumar las velocidades horizontal y vertical, a menudo encuentras un "bug" no intencionado donde el movimiento diagonal es más rápido que el movimiento horizontal o vertical por sí solos. Esto se debe a que al moverse diagonalmente, en realidad estás sumando los vectores de movimiento horizontal y vertical, resultando en un vector con una magnitud mayor que los vectores individuales. Para "rectificar" este aumento de velocidad y hacer que el movimiento diagonal sea consistente con el movimiento en un solo eje, necesitas normalizar el vector de velocidad y luego multiplicarlo por la velocidad deseada.

```gdscript
extends CharacterBody2D

# Velocidad del personaje
var speed = 200
# Dirección actual basada en la última tecla presionada
var current_direction = Vector2.ZERO

func _physics_process(delta):
    # Resetear la dirección si se acaba de presionar una tecla de movimiento
    var direction_pressed = Vector2.ZERO
    
    if Input.is_action_just_pressed("ui_right"):
        direction_pressed.x += 1
    if Input.is_action_just_pressed("ui_left"):
        direction_pressed.x -= 1
    if Input.is_action_just_pressed("ui_down"):
        direction_pressed.y += 1
    if Input.is_action_just_pressed("ui_up"):
        direction_pressed.y -= 1

    # Si se detectó una nueva dirección, actualizar la dirección actual
    if direction_pressed != Vector2.ZERO:
        current_direction = direction_pressed.normalized()

    # Calcular la velocidad y mover el personaje
    var velocity = current_direction * speed
    move_and_slide(velocity)
```

# 24. **Cuerpos estáticos y rígidos**
_Aprender sobre los objetos físicos estáticos y rígidos, la gravedad y otros conceptos._

**Configurar el Proyecto y la Escena**

- **Crear una nueva escena en Godot** y configurarla como la escena principal.
- **Asegurarse** de que el proyecto tenga activada la física 2D en las configuraciones del proyecto.

**Agregar un Cuerpo Estático**

1. **Crear un nodo `StaticBody2D`** que actúe como el suelo.
2. **Añadirle un nodo hijo `CollisionShape2D`** para definir su forma física. Para un suelo, una forma rectangular es adecuada.
3. **Configurar el `StaticBody2D`** para que se sitúe en la parte inferior de la escena.

**Agregar un Cuerpo Rígido**

1. **Crear un nodo `RigidBody2D`** que actuará como un objeto que cae bajo la influencia de la gravedad.
2. **Añadir un `CollisionShape2D` como hijo** para definir su forma física. Puede ser un círculo o un rectángulo, según prefieras.
3. **Establecer las propiedades de masa, fricción, y rebote** del `RigidBody2D` para ver cómo afectan su comportamiento al interactuar con el suelo.

**Configurar la Gravedad**

- **Ajustar la gravedad del proyecto** desde las configuraciones del proyecto bajo la categoría de físicas 2D, o
- **Modificar la gravedad específicamente para el `RigidBody2D`** mediante sus propiedades.

# 25. **Colisiones con cuerpos y áreas**
_Entender la diferencia entre las colisiones de cuerpos y áreas._

En Godot 4.1, los "cuerpos" (`StaticBody2D`, `RigidBody2D` y `CharacterBody2D`) son elementos que interactúan con las físicas del juego. Para detectar colisiones cada cuerpo debe tener un `CollisionShape2D` o `CollisionPolygon2D` asignado que define su forma física. La colisión ocurre cuando estas formas físicas se intersectan en el espacio de juego. La respuesta física (como rebote o bloqueo) se maneja automáticamente basándose en las propiedades físicas configuradas en los cuerpos. Los desarrolladores pueden capturar y responder a estas colisiones utilizando señales o sobrescribiendo métodos como `_physics_process(delta)` para implementar lógica personalizada.

Las "áreas" (`Area2D`) sirven para detectar la presencia de cuerpos dentro de un espacio definido, pero no afectan sus propiedades físicas directamente. Al igual que con los cuerpos, una `Area2D` debe tener un `CollisionShape2D` o `CollisionPolygon2D` para establecer su espacio de detección.
A diferencia de los cuerpos, las áreas detectan la presencia de cuerpos sin generar una respuesta física automática. Las áreas emiten señales como `body_entered(body: Node)` y `body_exited(body: Node)` para notificar la entrada y salida de cuerpos. Estas señales pueden ser conectadas a métodos personalizados en el script del área para ejecutar acciones específicas, como activar trampas, cambiar el estado del juego, o cualquier otro comportamiento deseado sin influir en las físicas del cuerpo que entra en el área.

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

# 26. **Cuerpo de personaje**
_Aprender sobre el nodo que controla el cuerpo de personaje, las diferencias para un control cenital o lateral y como interactúa con los cuerpos y áreas por defecto._

El nodo `CharacterBody2D` es una adición relativamente nueva en Godot (introducida en Godot 4.0), diseñado específicamente para facilitar la creación de personajes que interactúan con el entorno de manera física, especialmente en juegos 2D. Este nodo es una abstracción sobre los `RigidBody2D`, ofreciendo funcionalidades específicas que hacen más sencilla la implementación de movimientos y comportamientos comunes de personajes, como caminar, saltar, colisionar con el entorno, etc., sin tener que manejar directamente las complejidades de la física.

* Movimiento y Colisión: Proporciona métodos para mover el personaje mientras se manejan automáticamente las colisiones con el entorno. Esto simplifica significativamente el código necesario para, por ejemplo, caminar por un terreno irregular o interactuar con objetos en el juego.
* Snap y Deslizamiento (Sliding): Permite que el personaje "se adhiera" al suelo, lo que es especialmente útil para escenarios con pendientes y para mantener la consistencia en la gravedad y el salto. Además, facilita el manejo de movimientos en pendientes, permitiendo que el personaje se deslice hacia abajo si es necesario.
* Salto y Gravedad: Incluye funcionalidades para implementar el salto del personaje de manera más intuitiva, permitiendo ajustar fácilmente la gravedad y la potencia del salto, lo que da una mayor flexibilidad para diferentes estilos de juego.
* Detección de Piso y Techo: Ofrece propiedades y señales para detectar cuando el personaje está en contacto con el suelo o un techo, lo que puede ser muy útil para modificar el comportamiento del personaje, como evitar que salte cuando está en el aire.
* Personalización de la Física: Aunque maneja muchas interacciones físicas automáticamente, CharacterBody2D permite una amplia personalización, incluyendo la fricción, rebote, y más, permitiendo ajustar el comportamiento físico del personaje a las necesidades específicas del juego.

Cuando creas un nuevo script en Godot y lo asocias a un nodo CharacterBody2D existe la posibilidad de añadir un template de movimiento básico como el siguiente:

```gdscript
extends CharacterBody2D

# Definir constantes para la velocidad de movimiento y la velocidad de salto.
const SPEED = 300.0
const JUMP_VELOCITY = -400.0

# Obtener la gravedad de las configuraciones del proyecto para sincronizarla con los nodos RigidBody.
var gravity = ProjectSettings.get_setting("physics/2d/default_gravity")

func _physics_process(delta):
    # Añadir gravedad si el personaje no está en el suelo.
    if not is_on_floor():
        velocity.y += gravity * delta

    # Manejar el salto. Se activa al presionar el botón asignado a "ui_accept" (por defecto, es la tecla 'Espacio' o 'Enter')
    # y solo si el personaje está tocando el suelo.
    if Input.is_action_just_pressed("ui_accept") and is_on_floor():
        velocity.y = JUMP_VELOCITY  # Aplicar la velocidad de salto

    # Obtener la dirección de entrada del usuario y manejar el movimiento/desaceleración.
    # Como buena práctica, se deben reemplazar las acciones de UI con acciones personalizadas de juego.
    var direction = Input.get_axis("ui_left", "ui_right")
    if direction:
        # Si hay entrada del usuario, mover en esa dirección multiplicando por la constante SPEED.
        velocity.x = direction * SPEED
    else:
        # Si no hay entrada, desacelerar gradualmente hasta detenerse.
        velocity.x = move_toward(velocity.x, 0, SPEED)

    # Mover el personaje y deslizar sobre el suelo. Esta función automáticamente maneja colisiones y rebotes.
    move_and_slide(velocity, Vector2.UP)
```

# 27. **Nodo perseguidor**
_Mover un nodo CharcaterBody2D en dirección hacia el mouse al clicar._

```gdscript
extends CharacterBody2D

@export var speed = 400

var target = position

func _input(event):
	if event.is_action_pressed("click"):
		target = get_global_mouse_position()

func _physics_process(delta):
	velocity = position.direction_to(target) * speed
	# look_at(target)
	if position.distance_to(target) > 10:
		move_and_slide()
```

# 28. **Cámara de seguimiento**
_Configurar una cámara que siga al personaje y examinar sus propiedades._

El nodo Camera2D es esencial para controlar la vista de la cámara en juegos 2D. Puede seguir a un personaje o cualquier otro nodo en movimiento, mantenerlo centrado, y ajustar su comportamiento basado en las propiedades configuradas. Aquí te explicaré cómo funciona, cómo configurarlo para seguir a un nodo en movimiento y las propiedades más importantes que deberías conocer.

Para hacer que `Camera2D` siga a un nodo en movimiento, como un personaje, debes hacer lo siguiente:

* Añadir el Nodo `Camera2D`: Coloca el nodo `Camera2D` como hijo del nodo que deseas seguir. Esto podría ser, por ejemplo, tu personaje jugador.
* Establecer como Cámara Actual: Activa la propiedad `Current` en el inspector de Godot para hacer de esta cámara la que se usa actualmente en la vista.
* Ajustar el `Camera2D`: Coloca la cámara de manera que su posición inicial sea la deseada respecto al nodo padre.

Propiedades Importantes:

* `Drag Margin`: Estos márgenes definen cuánto puede moverse el nodo seguido dentro de la vista de la cámara antes de que la cámara comience a seguirlo. Por defecto, todos están configurados al 0.5 (50%), lo que significa que la cámara comenzará a moverse cuando el nodo se mueva fuera del centro de la pantalla. Ajusta estos valores para cambiar cuándo debería la cámara empezar a seguir al nodo.
* `Smoothing`: La suavización permite que la cámara siga al nodo de manera más fluida en lugar de replicar cada movimiento de manera exacta e instantánea. Al aumentar el valor de Speed en Smoothing, harás que la cámara se atrase ligeramente detrás del nodo seguido, creando un efecto de seguimiento más suave.
* `Limit`: Establece los límites de la cámara para evitar que muestre áreas fuera de tu mundo de juego (como el vacío fuera de los bordes del nivel). Estos límites restringen hasta dónde puede moverse la cámara en las direcciones X e Y.
* `Zoom`: Esta propiedad te permite ajustar el nivel de zoom de la cámara. Un valor de Vector2(1, 1) significa que no hay zoom. Valores más bajos acercan la cámara, mientras que valores más altos la alejan.

# 29. **Contador simple**
_Imprimir en la consola el número de clics sobre un sprite._

Primero nos aseguraremos de que el `Sprite2D` pueda detectar clics. Para ello, crearemos un nodo padre `Area2D` con el `Sprite2D` dentro y un nodo hermano de éste `CollisionShape2D`.

```gdscript
extends Area2D

var clics = 0  # Contador de clics

func _ready():
    connect("input_event", self, "_on_Area2D_input_event")

func _on_Area2D_input_event(viewport, event, shape_idx):
    if event is InputEventMouseButton and event.pressed and event.button_index == BUTTON_LEFT:
        clics += 1
        print("Número de clics: ", clics)
```

# 30. **Cronómetro con timer**
_Imprimir un cronómetro que se llama cada 1 segundo._

Primero, añadimos un nodo Timer a la escena:

* Establece Wait Time a 1. Esto hará que el temporizador tenga un intervalo de un segundo.
* Asegúrate de que `One Shot` esté desactivado, para que el temporizador se repita.
* Activa `Autostart` si deseas que el temporizador comience a contar automáticamente al iniciar la escena.
* Configurar la señal `timeout` del temporizador:
```gdscript
extends Node

var segundos = 0  # Contador de segundos

# func _ready():
#     var timer = $Timer  # Asume que el nodo Timer es un hijo directo y se llama "Timer"
#     timer.connect("timeout", self, "_on_Timer_timeout")
#     timer.start()  # Inicia el timer si no has activado Autostart

func _on_Timer_timeout():
    segundos += 1
    print("Tiempo transcurrido: ", segundos, " segundos")
```

# 31. **Reproducción de audio**
_Reproducir un sonido con al presionar el mouse o una tecla._

```gdscript
extends Node

# Pre-cargar tus archivos de sonido si aún no lo has hecho
var sound = preload("res://alarm.ogg")

func _ready():
    $AudioStreamPlayer.stream = sound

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

# 32. **Alarma de cuenta regresiva**
_Hacer que suene un sonido al finalizar un temporizador._

* Añade un nodo `Timer` a tu escena: Este nodo será el encargado de llevar la cuenta regresiva.
* Añade un nodo `AudioStreamPlayer`: Este nodo reproducirá el sonido de la alarma cuando el temporizador llegue a cero.
* Coloca tu archivo de sonido `alarm.ogg` en el proyecto: Asegúrate de que el archivo de sonido esté dentro de la carpeta del proyecto de Godot para poder acceder a él desde el nodo `AudioStreamPlayer`.
* Selecciona el nodo `Timer` y ajusta las siguientes propiedades en el inspector:
    * `Wait Time`: Establece esto al número de segundos para la cuenta regresiva.
    * `One Shot`: Activa esta opción para que el temporizador solo cuente una vez y no se repita.
* Selecciona el nodo `AudioStreamPlayer` y en el inspector, bajo la propiedad `Stream`, asigna tu archivo `alarm.ogg`.
* Adjunta un nuevo script a tu nodo `Timer` o al nodo padre que contenga tanto el `Timer` como el `AudioStreamPlayer`. Asegúrate de exportar una variable para configurar la cuenta regresiva desde el inspector:

```gdscript
extends Node

# Exporta la variable para configurar los segundos de la cuenta regresiva desde el inspector.
@export var segundos_cuenta_regresiva : float = 5.0

# Referencia al nodo AudioStreamPlayer
@onready var alarma = $AudioStreamPlayer

func _ready():
    # Configura el Timer con la duración deseada y lo inicia.
    var timer = $Timer
    timer.wait_time = segundos_cuenta_regresiva
    timer.one_shot = true
    timer.connect("timeout", self, "_on_Timer_timeout")
    timer.start()

func _process(delta):
    var timer = $Timer
    # Obtiene el tiempo restante del Timer y actualiza el título de la ventana con este valor.
    var tiempo_restante = timer.time_left
    DisplayServer.window_set_title("Tiempo restante: " + str(tiempo_restante) + " segundos")

func _on_Timer_timeout():
    # Reproduce el sonido de la alarma cuando el temporizador llega a cero.
    alarma.play()
    # Opcional: resetear el título de la ventana o establecer un mensaje final.
    DisplayServer.set_window_title("¡Tiempo agotado!")
```

# 33. **Efectos de sonido**
_Enseñar a utilizar el plugin `gdfxr` para generar, guardar y reproducir sonidos._

```gdscript
```

# 34. **Animación con propiedades**
_Crear una animación de bola rebotando usando el animador de propiedades de Godot._

```gdscript
```

# 35. **Animaciones con spritesheets**
_Crear una animación para un personaje usando spritesheets._

```gdscript
```

# 36. **Dibujo de cuadrículas**
_Dibujar una cuadrícula manualmente usando líneas y bucles._

```gdscript
```

# 37. **Cuadrículas con Tilemaps**
_Aprender sobre estos nodos y como nos facilitan trabajar con cuadriculas, detectar posición del mouse y posición de la cuadricula._

```gdscript
```

# 38. **Escenarios con Tilemaps**
_Dibujar un escenario utilizando las herramientas de diseño de Tiles._

```gdscript
```

# 39. **Colisiones con Tilemaps**
_Implementar una capa de colisiones sobre le tilemap_

```gdscript
```

# 40. **Cambio de escenas**
_Crear un script que cambie entre escenas al occurir algún evento concreto._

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

# 41. **Interpolación básica**
_Introducir el uso de tweens con el movimiento de un nodo a una posición._

```gdscript
```

# 42. **Transición entre escenas**
_Suavizar el cambio entre escenas utilizando una transición con tweens._

```gdscript
```