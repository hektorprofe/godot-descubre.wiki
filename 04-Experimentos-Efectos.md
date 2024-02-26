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

* Añadimos un fondo y unas nubes para crear un poco de escenografía.
* Añadir `GPUParticles2D`: En tu escena, añade un nodo GPUParticles2D para el efecto de lluvia;
    * `Amount`: Número de partículas activas `500`.
    * `Time > Lifetime`: Segundos de vida `1.5`.
* Crear un `ParticlesMaterial` para `ProcessMaterial`: En la propiedad Process Material del nodo GPUParticles2D, crea un nuevo ParticlesMaterial.

![image](https://github.com/hcosta/godot-descubre/assets/748822/f4c98929-f080-4158-be3a-98a28c66f1e9)

* Asignar Textura: En el ParticlesMaterial bajo el Process Material, puedes asignar una textura a las partículas. Para la lluvia, una textura de gota de agua simple funcionará bien. Asegúrate de ajustar la propiedad Scale para cambiar el tamaño de las partículas según sea necesario: SPRITE (![gota](https://github.com/hcosta/godot-descubre/assets/748822/d39f5463-c8ca-4bf9-91b4-d14e702b2e39))

![image](https://github.com/hcosta/godot-descubre/assets/748822/00bab06a-7a2e-494f-a37b-dda71ed9ec20)

* Activamos el alineamiento Y para que la gota apunte en dirección hacia donde cae:

![image](https://github.com/hcosta/godot-descubre/assets/748822/72116407-b332-40a9-911b-09e84994077f)

* Acabamos de pulir las configuraciones con la textura, como el escalado de la partícula si lo deseamos.

![image](https://github.com/hcosta/godot-descubre/assets/748822/de3e9c2f-c328-4b9d-b71c-b33cf7df5c38)

# 83. **Efecto de Fuego**

_Configurar partículas para simular el fuego de una hoguera o antorcha._

# 84. **Efecto de Humo**

_Simular humo ascendente desde una antorcha, hoguera o chimenea._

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
