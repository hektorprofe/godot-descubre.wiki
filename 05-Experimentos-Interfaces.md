Escena con nombre `SandboxInterface.tscn` y los scripts en un directorio `scripts/SandboxInterface`. 

Vamos escondiendo los nodos que no usemos y yastá.

# 61. **Botón que Cambia de Color** 

_Crear un botón que cambie de color cada vez que se hace clic en él._

![gui1](https://github.com/hcosta/godot-descubre/assets/748822/9a8a85e7-d698-47ce-9433-37e12a4369f2)

```gdscript
extends Button

# Lista de colores para alternar
@export var colors = [Color.RED, Color.GREEN, Color.BLUE, Color.YELLOW]
var current_color_index = 0

func _ready():
    # Conectar la señal de presionar el botón a una función local
    self.connect("pressed", _on_Button_pressed)

func _on_Button_pressed():
    # Cambiar al siguiente color
    current_color_index = (current_color_index + 1) % colors.size()
    self.self_modulate = colors[current_color_index]  # no afecta a los hijos
```

# 62. **Contador de Clics**

_Usar un Label para mostrar cuántas veces se ha hecho clic en un botón._

![gui2](https://github.com/hcosta/godot-descubre/assets/748822/190b382e-17f1-41be-9278-fab60e276012)

```gdscript
extends Button

# Inicializa el contador de clics
@export var label : Label
var click_count : int = 0

func _ready():
    # Conecta la señal 'pressed' del botón al método '_on_Button_pressed'
    self.connect("pressed", _on_Button_pressed)
    # Inicializa el texto del contador de clics
    label.text = "Clics: 0"

func _on_Button_pressed():
    # Incrementa el contador de clics
    click_count += 1
    # Actualiza el texto del label para mostrar el nuevo número de clics
    label.text = "Clics: " + str(click_count)                           # Acceso con variable exportada
    %Label.text = "Clics: " + str(click_count)                          # Acceso con nombre único
    get_parent().get_node("Label").text = "Clics: " + str(click_count)  # Acceso al padre y hermano
    get_node("../Label").text = "Clics: " + str(click_count)            # Acceso relativo
```

# 63. **Slider de Tamaño**

_Ajustar el tamaño de un Sprite usando un Slider._

![gui3](https://github.com/hcosta/godot-descubre/assets/748822/1ac19b55-8e02-47e7-b11b-30cf1085c335)

```gdscript
extends HSlider

@export var icon : Sprite2D

func _ready() -> void:
    # Asegúrate de conectar la señal 'value_changed' del Slider a este método.
    connect("value_changed", _on_Slider_value_changed)
    self.min_value = 0.1
    self.max_value = 3.0
    self.step = 0.1
    self.value = 1


func _on_Slider_value_changed(value):
    # Ajusta la escala del Sprite basándose en el valor del Slider.
    # El valor del Slider ajusta directamente la propiedad de escala del Sprite.
    icon.scale = Vector2(value, value)                           # Acceso con variable exportada
    %Icon.scale = Vector2(value, value)                          # Acceso con nombre único
    get_parent().get_node("Icon").scale = Vector2(value, value)  # Acceso al padre y hermano
    get_node("../Icon").scale = Vector2(value, value)            # Acceso relativo
```

# 64. **Menú de Selección con OptionButton**

_Elegir entre varias opciones de un menú desplegable y mostrar la selección en un Label._

![gui4](https://github.com/hcosta/godot-descubre/assets/748822/9b9f4615-ef0b-4037-a9ef-874f966ae2f3)

```gdscript
extends OptionButton

@export var label : Label

func _ready() -> void:
    # Asegúrate de conectar la señal 'item_selected' del OptionButton a este método.
    self.connect("item_selected", _on_OptionButton_item_selected)


func _on_OptionButton_item_selected(index):
    # Actualiza el texto del Label con la opción seleccionada del OptionButton.
    label.text = self.get_item_text(index)
```

# 65. **Selector de Fecha con SpinBox**

_Implementar un selector de fecha simple usando nodos SpinBox._

![gui5](https://github.com/hcosta/godot-descubre/assets/748822/3adb8d3e-287d-4167-9c24-e5d173d28947)

```gdscript
extends Label

@export var spinbox_dia : SpinBox  # Manualmente
@export var spinbox_mes : SpinBox  # Manualmente
@export var spinbox_ano : SpinBox  # Manualmente
	
# El value no lo usaremos aunque se pasa desde value_changed(value)
func actualizar(value): 
    var fecha = "Fecha seleccionada: %s/%s/%s" 
    self.text = fecha % [spinbox_dia.value, spinbox_mes.value, spinbox_ano.value]
```

![image](https://github.com/hcosta/godot-descubre/assets/748822/dec9ae22-ef61-4eef-bdc2-fd4ac0ddcd29)

# 66. **Pantalla de Inicio con TextureButton**

Crear una pantalla de inicio con botones que tienen imágenes.

# 67. **Barra de Progreso de Carga**

Simular una barra de progreso que se llena al presionar un botón.

# 68. **Tablas de Puntuaciones con ItemList**

Mostrar una lista de puntuaciones altas en pantalla.

# 69. **Formulario de Entrada de Datos**

Recoger información del usuario con LineEdit y mostrarla en pantalla.

# 70. **Animaciones de UI con AnimationPlayer**

Crear una animación para la aparición de un menú.

# 71. **Cambio Dinámico de Escenas**

Usar botones para cambiar entre múltiples escenas.

# 72. **Popup de Información**

Mostrar una ventana emergente con información o ayuda.

# 73. **Ajustes de Sonido con HSlider**

Controlar el volumen del juego con un deslizador horizontal.

# 74. **Selector de Personajes con TextureRect**

Elegir un personaje de varios mostrados en pantalla.

# 75. **Navegación con TabContainer**

Usar pestañas para cambiar entre diferentes pantallas de configuración o menús.

# 76. **Visualización de Imágenes con Sprite**

Mostrar y cambiar imágenes en respuesta a la interacción del usuario.

# 77. **Tutorial Paso a Paso**

Crear una serie de pantallas de tutorial que el usuario puede avanzar.

# 78. **Menú Pausa**

Implementar un menú de pausa que detiene el tiempo de juego y muestra opciones.

# 79. **Estrellas de Calificación**

Permitir a los usuarios calificar con estrellas y mostrar la calificación promedio.

# 80. **Vista de Cuadrícula de Elementos**

Usar GridContainer para mostrar íconos o elementos seleccionables en una cuadrícula.