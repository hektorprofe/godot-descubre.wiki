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

# 83. **Efecto de Humo**

_Simular humo ascendente desde una chimenea._

![vfx3](https://github.com/hcosta/godot-descubre/assets/748822/e7500704-3a06-400f-9f11-fa66de5c2103)

* La escena está formado por un cielo de fondo, una chimenea y el sistema de partículas:
    * ![chimenea](https://github.com/hcosta/godot-descubre/assets/748822/19746db4-2748-4ef3-b060-5b8cd841d161)
* Amount: `200`
* Process material:
    * Particle Flags: `Align Y`
    * Spawn > Position > Emission Shape Scale: `7 1 1`
    * Spawn > Position > Emission Shape: `Box`
    * Spawn > Velocity > Direction: `0 -1 0`
    * Spawn > Velocity > Spread: `10`
    * Spawn > Velocity > Initial Velocity Min: `50`
    * Spawn > Velocity > Initial Velocity Max: `70`
    * Accelerations > Gravity: `0 0 0`
    * Display > Scale > Scale Min: `12`
    * Display > Scale > Scale Max: `15`
    * Display > Scale > Scale Curve:
        * ![image](https://github.com/hcosta/godot-descubre/assets/748822/c9083efd-d8de-4846-aee3-c7c846e45ec1)
    * Display > Color Curves > Color Ramp: (`#191919`, `#5c5c5c`, `#747474ae`): 
        * ![image](https://github.com/hcosta/godot-descubre/assets/748822/20d8137b-f9a9-416a-b3ad-5a4ab542fc58)
    * Time > Lifetime: `2`
    * Preprocess > Lifetime: `2`

# 84. **Efecto de Fuego**

_Configurar partículas para simular el fuego de una antorcha._

![vfx4](https://github.com/hcosta/godot-descubre/assets/748822/2684a566-bfe7-4b5b-bf64-89347f293388)

* La escena está formado por un color oscuro de fondo, la antorcha, una sombra y el sistema de partículas:
    * ![antocha](https://github.com/hcosta/godot-descubre/assets/748822/cbd7ef11-62e2-435f-aa2e-ec72b50431e3)
* Amount: `250`
* Process material:
    * Particle Flags: `Align Y`
    * Spawn > Position > Emission Shape Scale: `1 1 1`
    * Spawn > Position > Emission Shape: `Box`
    * Spawn > Velocity > Direction: `0 -1 0`
    * Spawn > Velocity > Spread: `45`
    * Spawn > Velocity > Initial Velocity Min: `0`
    * Spawn > Velocity > Initial Velocity Max: `0`
    * Accelerations > Gravity: `0 -98 0`
    * Display > Scale > Scale Min: `5`
    * Display > Scale > Scale Max: `7`
    * Display > Scale > Scale Curve:
        * ![image](https://github.com/hcosta/godot-descubre/assets/748822/c6582666-4b99-4636-b924-b011e88db79c)
    * Display > Color Curves > Color Ramp: (`#ffffff51`, `#ffbf00`, `#f35a17`, `#e70000`, `#e7000000`): 
        * ![image](https://github.com/hcosta/godot-descubre/assets/748822/d665cc8c-d8c5-4d8f-baf8-649cb3215edb)
    * Turbulence: `Enabled`
    * Turbulence > Noise Strength: `2`
    * Turbulence > Noise Scale: `1`
    * Turbulence > Noise Speed Random: `0.7`
    * Turbulence > Influence Min: `0.1`
    * Turbulence > Influence Max: `0.3`
    * Turbulence > Initial Displacement Min: `-30`
    * Turbulence > Initial Displacement Min: `3`
    * Turbulence > Influence over Time:
        * ![image](https://github.com/hcosta/godot-descubre/assets/748822/dd29d3b1-cc6a-437f-86ec-5a3a4e98791d)
    * Time > Lifetime: `1.1`
    * Preprocess > Lifetime: `5`

# 85. **Efecto Estrella Fugaz**

_Crea una estrella que cruza el cielo nocturno dejando un rastro._

![vfx5](https://github.com/hcosta/godot-descubre/assets/748822/26ff3d4c-1fd0-477d-83f1-4728d0cd8463)

* La escena está formado por un fondo oscuro con partículas a modo de estrellas lejanas y una estrella amarilla con estela.
    * ![star](https://github.com/hcosta/godot-descubre/assets/748822/ce1740db-0348-4444-9052-a3d2da7df17c)
* Empezamos con un `ColorRect` para el `Fondo`, pero no 100% negro, que cubra el viewport.
* Sobre éste creamos un `GPUParticle2D` para el `Espacio` con la siguiente configuración:
    * Amount `200`
    * Process Material:
        * Spawn > Position > Emission Shape Scale: `576 324 1`
        * Spawn > Position > Emission Shape: `Box`
        * Velocity > Spread: `0`
        * Accelerations > Gravity: `0 0 0`
        * Display Scale> Scale Min: `2`
        * Display Scale> Scale Max: `3`
        * Display Scale> Scale Curve: 
            * ![image](https://github.com/hcosta/godot-descubre/assets/748822/eca283d8-02fe-43a6-912b-59043c9c5258)
        * Time > Lifetime: `60`
        * Time > Preprocess: `60`
* Creamos un  `Node2D` llamado `Estrella` y dentro un `Line2D` llamado `Rastro` y un `Sprite2D` llamado `Sprite`.
* Modulamos el color del propio `Sprite` `Self Modulate` a un tono amarillo `#ffff00` y su `rotation` a `45`.
* El código del nodo padre `Estrella` moverá el sprite y lo reiniciará al salirse de los márgenes:
```gdscript
extends Node2D
@export var speed : float = 500.0

func _process(delta: float) -> void:
    translate(Vector2(1, -0.2) * speed * delta)
    if position.x > get_viewport().size.x:
        position.x = - 50
    if position.y < 0:
        position.y = get_viewport().size.y + 50
```
* El código para manejar el rastro consiste en dibujar una línea y borrarla desde las subsecuentes posiciones de la estrella:

```gdscript
extends Line2D
 
var puntos : Array
const FPS_LONGITUD_RASTRO : int = 20

func _process(_delta):
    # Guardamos la posición actual de la estrella al frente del array
    puntos.push_front(get_parent().position)
 
    # Si hay más puntos de los permitidos borramos uno del final del array
    if puntos.size() > FPS_LONGITUD_RASTRO:
        puntos.pop_back()
    
    # Borramos todos los puntos que hay en el Line2D
    clear_points()
 
    # Sincronizamos los puntos del array en el Line2D 
    for punto in puntos:
        add_point(punto)
```
* La estela no se dibujará bien, activamos `Visibility > Top Level` para no heredar su `Transform`.
* Deberia funcionar, pero tenemos que reiniciar los puntos al salirse de la ventana:

```gdscript
# "Rastro.gd": Creamos un método reset en el script de la línea
func reset() -> void:
    puntos.clear()
```

```gdscript
# "Estrella.gd": Lo llamamos al reiniciar los puntos de la línea
func _process(delta: float) -> void:
    translate(Vector2(1, -0.2) * speed * delta)
    if position.x > get_viewport().size.x:
        position.x = - 50
	$Rastro.reset()  # aqui
    if position.y < 0:
        position.y = get_viewport().size.y + 50
	$Rastro.reset()  # aqui
```
* El rastro ya funcionará, ahora personalizamos la apariencia al gusto:
    * Width: `10`
    * Width Curve:
        * ![image](https://github.com/hcosta/godot-descubre/assets/748822/a283c2a8-8dec-45b8-89fd-6661b6c3711b)
    * Fill > Gradient (`ffff0093`, `ffff00`):
        * ![image](https://github.com/hcosta/godot-descubre/assets/748822/330bbc27-27a3-4c72-8546-37da319747fe)
* Cuanto más rápido se mueva la estrella, más largo será el rastro.

086. **Explosión al Golpear**

Mostrar una explosión de partículas cuando un objeto es golpeado.

087. **Burbujas Flotantes**

Generar burbujas que suben por la pantalla.

088. **Efecto de Teletransporte**
nodo 
```gdscript
```

086. **Explosión al Golpear**

Mostrar una explosión de partículas cuando un objeto es golpeado.

087. **Burbujas Flotantes**

Generar burbujas que suben por la pantalla.

088. **Efecto de Teletransporte**

Usar partículas para si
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
