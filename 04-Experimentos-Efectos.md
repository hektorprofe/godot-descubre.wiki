# 81. **Efecto Parallax para Fondos**

_Crear un efecto de profundidad moviendo fondos a diferentes velocidades._

![vfx1](https://github.com/hcosta/godot-descubre/assets/748822/f4db9722-37c8-4eef-9bf1-69be0e0e1e69)

* Descargar los recursos de prueba: [https://vnitti.itch.io/glacial-mountains-parallax-background](https://vnitti.itch.io/glacial-mountains-parallax-background).
* Añadir un `ParallaxBackground`: En tu escena, añade un nodo `ParallaxBackground`. Este será el contenedor para tus capas de parallax.
* Añadir `ParallaxLayer(s)`: Dentro del `ParallaxBackground`, añade nodos `ParallaxLayer`. Cada `ParallaxLayer` representará una capa de tu fondo, como el cielo, montañas lejanas, árboles más cercanos, etc. De más lejano a más cercano.
* Configurar los Sprites: Dentro de cada `ParallaxLayer`, añade un nodo Sprite2D para tu gráfico de fondo.
* Desactivar `Centered` de `Offset` en los sprites: Para poder alinearlos todos a la esquina `(0,0)` de la escena.
* Cambiar el filtro: Si son sprites pixeladados ir a `Proyecto > Configuración > Renderizado > Texturas > Filtro` y cambiarlo a `Nearest`.
* Reescalar el nodo `ParallaxBackgroun` en su `transform.scale` a `(3,3)`, por lo menos en mi caso.
* Ajustar las Propiedades de `ParallaxLayer`: Para cada `ParallaxLayer`, puedes ajustar las propiedades Motion Scale y Mirroring para controlar la velocidad relativa del movimiento de la capa y cómo se repite la textura. Esto mediante código es más sencillo:

```gdscript
extends ParallaxBackground

func _ready() -> void:
    # Configuramos la repetición y velocidad de las capas parallax
    $ParallaxLayer0.motion_mirroring = Vector2(384, 0) # Tamaño X original
    $ParallaxLayer0.motion_scale = Vector2(0, 0) # Velocidad 0%
	
    $ParallaxLayer1.motion_mirroring = Vector2(384, 0) # Tamaño X original
    $ParallaxLayer1.motion_scale = Vector2(0.2, 0) # Velocidad 20%
	
    $ParallaxLayer2.motion_mirroring = Vector2(384, 0) # Tamaño X original
    $ParallaxLayer2.motion_scale = Vector2(0.4, 0) # Velocidad 40%
	
    $ParallaxLayer3.motion_mirroring = Vector2(384, 0) # Tamaño X original
    $ParallaxLayer3.motion_scale = Vector2(0.6, 0) # Velocidad 60%
	
    $ParallaxLayer4.motion_mirroring = Vector2(384, 0) # Tamaño X original
    $ParallaxLayer4.motion_scale = Vector2(0.8, 0) # Velocidad 80%
	
    $ParallaxLayer5.motion_mirroring = Vector2(384, 0) # Tamaño X original
    $ParallaxLayer5.motion_scale = Vector2(1.0, 0) # Velocidad 100%
```

* Si el juego tiene una cámara que sigue al jugador o se mueve a través del mundo, el efecto parallax se manejará automáticamente por los nodos ParallaxBackground y ParallaxLayer basándose en el movimiento de la cámara. En este experimento no tenemos una cámara así que lo moveremos manualmente:

```gdscript
# Velocidad de movimiento para simular el efecto parallax sin una cámara.
var parallax_speed = Vector2(-10, 0)

func _process(delta):
    # Mueve el ParallaxBackground manualmente para simular movimiento.
    scroll_offset += parallax_speed * delta
```

# 82. **Efecto de Lluvia**

_Simular lluvia con el sistema de partículas. Tutorial: [https://www.youtube.com/watch?v=p4z_j3dS5ds](https://www.youtube.com/watch?v=p4z_j3dS5ds)_

![vfx2](https://github.com/hcosta/godot-descubre/assets/748822/3118f3d7-d5f5-4666-b0bb-28d128f1eaed)

* Añadir GPUParticles2D: En tu escena, añade un nodo GPUParticles2D para el efecto de lluvia.
* Configurar el Nodo: Selecciona el nodo GPUParticles2D y ajusta sus propiedades en el inspector para crear el efecto de lluvia deseado. Algunas propiedades importantes incluyen:
    * Amount: Número de partículas (por ejemplo, 1000 para una lluvia densa).
    * Lifetime: Tiempo en segundos que cada partícula permanece activa.
    * Direction: Ajusta a 270 grados para que las partículas caigan verticalmente.
    * Gravity: Vector de gravedad, normalmente con un valor positivo en Y para simular la caída (por ejemplo, (0, 98)).
* Crear un ParticlesMaterial: En la propiedad Process Material del nodo GPUParticles2D, crea un nuevo ParticlesMaterial.
* Ajustar el Material: Configura el ParticlesMaterial para ajustar la velocidad, el tamaño, y otros parámetros de las partículas. Por ejemplo, para simular gotas de lluvia, querrás una velocidad relativamente alta y un tamaño de partícula pequeño.
* Asignar Textura: En el ParticlesMaterial bajo el Process Material, puedes asignar una textura a las partículas. Para la lluvia, una textura de gota de agua simple funcionará bien. Asegúrate de ajustar la propiedad Scale para cambiar el tamaño de las partículas según sea necesario.

```gscript
extends GPUParticles2D  # o CPUParticles2D dependiendo de tu elección

func _ready():
    emitting = true  # Comienza a emitir automáticamente
```

# 83. **Fuegos Artificiales**

_Configurar partículas para explosiones coloridas en el cielo._

* Añadir GPUParticles2D o CPUParticles2D: En tu escena, añade un nodo GPUParticles2D. Este nodo generará las explosiones de los fuegos artificiales.
* Configurar el Nodo: Ajusta las propiedades básicas en el inspector para preparar el efecto general. Considera estos ajustes iniciales:
    * Emitting: Actívalo para empezar a emitir automáticamente o contrólalo mediante script.
    * Amount: Define el número de partículas emitidas en cada explosión.
    * Lifetime: Ajusta esto para controlar cuánto tiempo durarán las partículas antes de desvanecerse.
    * Explosiveness: Ajusta a 1 para que todas las partículas se emitan al mismo tiempo, simulando una explosión.
    * One Shot: Actívalo para que el sistema de partículas solo emita una vez por cada activación.
* Asignar un ParticlesMaterial: Haz clic en la propiedad Process Material del nodo GPUParticles2D, selecciona "Nuevo ParticlesMaterial" y luego haz clic de nuevo para configurarlo.
* Ajustar el Material: Para simular fuegos artificiales, necesitarás configurar varios parámetros:
    * Direction: Ajusta a 90 grados para que las partículas se disparen hacia arriba inicialmente.
    * Spread: Aumenta el valor para dispersar las partículas en varias direcciones, simulando una explosión.
    * Initial Velocity: Ajusta esto para controlar qué tan rápido se mueven las partículas al principio. Puedes querer un valor más alto para que las partículas se disparen hacia arriba rápidamente.
    * Gravity: Dependiendo de tu escena, es posible que quieras ajustar esto para simular el efecto de la gravedad en las partículas después de la explosión.
    * Color Ramp: Esto es crucial para los fuegos artificiales. Configura una rampa de color para cambiar el color de las partículas durante su "vida" para simular diferentes colores en una explosión de fuegos artificiales.
* Para hacer que los fuegos artificiales sean más interesantes y coloridos, puedes:
* Utilizar varios GPUParticles2D o CPUParticles2D con diferentes configuraciones de ParticlesMaterial para crear variaciones en las explosiones.
Modificar la propiedad Color Ramp de cada ParticlesMaterial para incluir diferentes colores y transiciones, simulando los diversos colores vistos en fuegos artificiales reales.

```gdscript
extends GPUParticles2D  # o CPUParticles2D

func _ready():
    # Emite una explosión inmediatamente al comenzar
    emit_firework()

func emit_firework():
    emitting = true  # Comienza a emitir
    # Opcional: reinicia la emisión después de un retraso para simular múltiples fuegos artificiales
    yield(get_tree().create_timer(2.0), "timeout")  # Espera 2 segundos
    restart()  # Reinicia para otra explosión si `One Shot` está activado
    emit_firework()  # Continúa emitiendo para simular una secuencia de fuegos artificiales
```

# 84. **Humo de Chimenea**

_Simular humo ascendente desde una chimenea._

* Añade un nodo GPUParticles2D a tu escena y colócalo en la posición donde está situada la chimenea.
*  En el inspector, bajo la sección Process Material, haz clic en el campo vacío y selecciona "Nuevo ParticlesMaterial".
* Selecciona el ParticlesMaterial que acabas de crear y ajusta las siguientes propiedades para simular humo:
    * Lifetime: Establece el tiempo de vida de las partículas para controlar cuánto tiempo permanecen en pantalla. Un valor de 2 a 4 segundos puede funcionar bien para el humo.
    * Direction: El humo sube, así que configura la dirección a 90 grados (hacia arriba).
    * Spread: Ajusta la dispersión de las partículas para que el humo se expanda a medida que asciende. Un valor entre 20 y 40 grados puede dar un efecto natural.
    * Gravity: Establece un valor negativo en Y para que las partículas se muevan hacia arriba. Por ejemplo, -10 en Y.
    * Initial Velocity: Configura la velocidad inicial de las partículas. Un valor bajo dará la impresión de humo que se eleva lentamente, como 20.
    * Scale: Ajusta la escala de las partículas para simular el tamaño del humo. Puedes empezar con valores alrededor de 0.5 y ajustar desde allí.
    * Color Ramp: Este es un aspecto crucial para el efecto de humo. Crea una rampa de color que comience con un gris claro (para el humo) y termine con un color totalmente transparente para simular cómo el humo se disipa. Asegúrate de ajustar la transparencia (alfa) en la rampa de color para que las partículas se desvanezcan gradualmente.
* Puedes jugar con otras propiedades del ParticlesMaterial para obtener el efecto deseado, como:
    * Angular Velocity: Para darle a las partículas un ligero giro y hacer que el movimiento del humo sea más natural.
    * Damping: Aumenta ligeramente este valor para que el humo pierda velocidad a medida que se eleva.

```gdscript
extends GPUParticles2D

func _ready():
    emitting = true  # Comienza a emitir humo automáticamente al iniciar

# Puedes agregar funciones para iniciar/detener el humo basado en la lógica de juego
func start_smoke():
    emitting = true

func stop_smoke():
    emitting = false
```

# 85. **Rastros de Estrellas Fugaces**

_Crear líneas brillantes que cruzan el cielo nocturno._

* Añadir el Nodo: Añade un nodo GPUParticles2D a tu escena donde desees que aparezcan las estrellas fugaces.
* Configurar el Material de Partículas: En el inspector, bajo Process Material, haz clic y selecciona "Nuevo ParticlesMaterial".
* Selecciona el ParticlesMaterial que acabas de crear y ajusta las siguientes propiedades para simular estrellas fugaces:
    * Lifetime: Define cuánto tiempo quieres que duren las estrellas fugaces en pantalla. Un valor de 1.0 a 2.0 segundos puede ser adecuado para un rastro rápido.
    * Emission Shape: Elige "Punto" para que las partículas se emitan desde un único punto, simulando el inicio de una estrella fugaz.
    * Direction: Configura la dirección en la que deseas que se muevan las estrellas fugaces. Por ejemplo, -45 grados para que se muevan de arriba a abajo en diagonal.
    * Gravity: Ajusta la gravedad a 0 ya que no quieres que las estrellas fugaces caigan hacia abajo por la gravedad.
    * Initial Velocity: Esta es la velocidad inicial de las partículas. Un valor más alto hará que las estrellas fugaces se muevan más rápido. Experimenta con valores como 500 a 1000 para empezar.
    * Angular Velocity: Puedes configurar esto a 0, ya que las estrellas fugaces generalmente no giran.
    * Scale: Ajusta esto para cambiar el tamaño de las partículas. Para rastros más finos, puedes comenzar con valores pequeños.
    * Color Ramp: Ajusta la rampa de color para tener colores brillantes en el inicio que se desvanecen a transparente. Esto simulará el brillo y el desvanecimiento de una estrella fugaz.
* Para crear un rastro más convincente, puedes:
    * Activar Trail: En el ParticlesMaterial, encuentra la sección de Trail y actívala.
    * Configurar la Duración del Trail: Ajusta la duración para controlar cuánto tiempo persiste el rastro detrás de cada partícula.
    * Color del Trail: Ajusta el color y la transparencia para que coincida o complemente el color principal de tus estrellas fugaces.

```gdscript
extends GPUParticles2D

var timer = Timer.new()

func _ready():
    add_child(timer)
    timer.wait_time = rand_range(0.5, 2.0)  # Intervalos aleatorios entre estrellas fugaces
    timer.connect("timeout", self, "_on_timer_timeout")
    timer.start()

func _on_timer_timeout():
    emitting = true  # Comienza a emitir
    timer.wait_time = rand_range(0.5, 2.0)  # Siguiente estrella fugaz en un tiempo aleatorio
    timer.start()

    # Opcional: Detener la emisión después de un breve momento para simular una única estrella fugaz
    yield(get_tree().create_timer(lifetime), "timeout")
    emitting = false
```

086. **Explosión al Golpear**

Mostrar una explosión de partículas cuando un objeto es golpeado.

087. **Burbujas Flotantes**

Generar burbujas que suben por la pantalla.

088. **Efecto de Teletransporte**

Usar partículas para simular un personaje que se teletransporta.

089. **Luz Mágica**

Crear un haz de luz mágico con partículas brillantes.

090. **Cascada**

Simular el flujo de agua con partículas.

091. **Suavizado de Movimiento con Tween**

Aplicar movimiento suave a un objeto que se desplaza.

092. **Transiciones de Color con Tween**

Cambiar el color de un fondo o Sprite gradualmente.

093. **Efecto de Latido**

Hacer que un objeto escale hacia adentro y hacia afuera para simular un latido.

094. **Rotación Continua**

Rotar un objeto indefinidamente con animación suave.

095. **Animación de Apertura de Puerta**

Usar Tween para simular una puerta que se abre.

096. **Movimiento Parabólico**

Simular el lanzamiento de un objeto con una trayectoria parabólica.

097. **Efecto de Desvanecimiento**

Hacer que un objeto se desvanezca lentamente hasta desaparecer.

098. **Animación de Ola**

Crear un efecto de ola que mueve una serie de objetos arriba y abajo.

099. **Efecto de Rebote**

Hacer que un objeto rebote cuando toca los bordes de la pantalla.

100. **Gravedad Artificial**

Simular gravedad afectando a partículas o Sprites para que caigan hacia un punto.
