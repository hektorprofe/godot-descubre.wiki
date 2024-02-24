# 81. **Efecto Parallax para Fondos**

_Crear un efecto de profundidad moviendo fondos a diferentes velocidades._

* Añadir un ParallaxBackground: En tu escena, añade un nodo ParallaxBackground. Este será el contenedor para tus capas de parallax.
* Añadir ParallaxLayer(s): Dentro del ParallaxBackground, añade nodos ParallaxLayer. Cada ParallaxLayer representará una capa de tu fondo, como el cielo, montañas lejanas, árboles más cercanos, etc.
* Configurar los Sprites: Dentro de cada ParallaxLayer, añade un nodo Sprite o TextureRect para tu gráfico de fondo. Asegúrate de cargar la textura deseada para cada capa.
* Ajustar Propiedades de ParallaxLayer: Para cada ParallaxLayer, puedes ajustar las propiedades Motion Scale y Mirroring para controlar la velocidad relativa del movimiento de la capa y cómo se repite la textura, respectivamente.
* El efecto parallax generalmente depende del movimiento de la cámara. Si tu juego ya tiene una cámara que sigue al jugador o se mueve a través del mundo, el efecto parallax se manejará automáticamente por los nodos ParallaxBackground y ParallaxLayer basándose en el movimiento de la cámara.

# 82. **Efecto de Lluvia**

_Simular lluvia con el sistema de partículas._

* Añadir un Particles2D Node: En tu escena, añade un nodo Particles2D. Este nodo será el responsable de generar las partículas que simularán la lluvia.
* Configurar el Nodo Particles2D: Selecciona el nodo Particles2D y ajusta sus propiedades en el inspector para crear el efecto deseado. Para un efecto básico de lluvia, considera ajustar las siguientes propiedades:
    * Amount: El número de partículas. Para la lluvia, puedes querer un valor alto para simular muchas gotas cayendo.
    * Lifetime: Cuánto tiempo (en segundos) cada partícula permanece "viva". Ajusta esto según la altura de tu escena para que las gotas desaparezcan al alcanzar el suelo.
    * Direction: Ajusta esto a 90 grados para que las partículas caigan verticalmente.
    * Gravity: Establece una gravedad en Y positiva para simular la caída de la lluvia hacia abajo.
    * Process Material: Para personalizar aún más las partículas, necesitas asignar un Process Material de tipo ParticlesMaterial al nodo Particles2D.
* Haz clic en la propiedad Process Material en el inspector, selecciona "Nuevo ParticlesMaterial", y luego haz clic de nuevo para configurarlo. Aquí puedes ajustar detalles como:
    * Speed: La velocidad de las partículas, que puede simular la velocidad de caída de la lluvia.
    * Spread: Un valor bajo significa que las partículas caerán casi directamente hacia abajo, simulando la lluvia con poco o sin viento.
* Para que las partículas se vean como gotas de lluvia, necesitas asignar una textura y ajustar su apariencia.
* En el Particles2D, haz clic en la propiedad Draw Passes y añade un nuevo Draw Pass. Selecciona este nuevo Draw Pass y asigna una textura que se parezca a una gota de lluvia. Puedes crear o encontrar una textura simple en forma de gota.
* Tamaño de las Partículas: Ajusta el tamaño de las partículas en el ParticlesMaterial para que coincida con el tamaño deseado para las gotas de lluvia.

# 83. **Fuegos Artificiales**

_Configurar partículas para explosiones coloridas en el cielo._

# 84. **Humo de Chimenea**

_Simular humo ascendente desde una chimenea._

# 85. **Rastros de Estrellas Fugaces**

_Crear líneas brillantes que cruzan el cielo nocturno._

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
