MenuInicial es el script clave del correcto funcionamiento de todos los menús (inicial, opciones, pausa y HUD) y los sistemas de diálogos, misiones y guardado/carga. Se encuentra situado en /Assets/Scripts/UI. 


La variable **BotonConfig** como un tipo de configuración esencial a la hora de detectar el tipo de botón. En él se puede especificar desde el inspector de Unity todo tipo de utilidades para un objetivo deseado, desde si es un botón para visualizar una misión o si es para guardar una partida o para configurar el modo de pantalla. 

Una vez definidos todos los botones, se procede a adjuntar la clase MenuInicial en cada menú deseado. Con ello, cuando el jugador lo active, activará la función ConfigurarBotones() se recorrerá la lista de todos los botones del menú activo para especificar un comportamiento distinto dependiendo de los valores incorporados en cada botón.

Es importante destacar que hay varios tipos de botones, uno normal que puede llevar a otro menú o entrar en una partida, otro es un toggle quien, aunque se pulse el botón, solo se cambiaría su texto como por ejemplo con el modo de pantalla o su resolución y, por último, slider, que es una barra deslizadora para el sistema de audio u opciones para cambiar la velocidad o transparencia del sistema de dialogo. Por ello, la estructura consta de un método distinto para cada propiedad del botón. 

A continuación, se encuentra una lista de todos los scripts de menús, los cuales están situados en /Assets/Scripts/UI:

## MenuInicial  

* **ConfigurarBotones()**: Recoge los datos tomados de cada BotonConfig del menú activo para configurarlo en función de la necesidad.
* **IrCreditos()**: Opción en el menú inicial para la visualización de los créditos. 
* **IrFinalDos()** || **IrFinalUno()** :  Opción en el menú inicial para la visualización de las memorias con distintos finales.
* **MostrarObjetivosSM(BotonConfig config)** : Llamada y actualización al sistema de misiones para su actualización en cuanto el jugador haga clic en un botón de la misión disponible.
* **ConfigureSaveButton(BotonConfig config)**: Llamada, actualización y vuelta al menú anterior por el sistema de guardado en cuanto el jugador quiera guardar una partida al hacer clic en el botón de un slot.
* **ConfigureForLoadData(BotonConfig config)**: Llamada y carga por el sistema de guardado en cuanto el jugador quiera cargar una partida, ya sea una partida guardada o una nueva, al hacer clic en el botón de un slot.
* **FadeOut(string sceneName)**: Visualización del fundido en las transiciones del juego.
* **UpdateSingleSaveSlotUI(int slotIndex)** : Actualización del texto del slot guardado en el ConfigureSaveButton(BotonConfig config). 
* **EntrarJuego()**: Cargar una nueva partida.
* **VolverMenuInicio()**: Cargar el menú inicial.
* **SalirDelJuego()**: Cerrar el videojuego.
* **VolverAMenuAnterior()**: desactivar el menú activo y activar el menú anterior que se tiene asignado en la variable de BotonConfig.
* **IrAMenu(GameObject destino)**: desactivar el menú activo y activar el menú destino que se tiene asignado en la variable de BotonConfig.
* **MoveSelection(int direction)**: Navegar por los distintos botones del menú activo.
* **UpdatePanel()**: Resaltado del botón entre todos del menú activo, toggle o slider mediante el color (blanco = seleccionado | FFF3B0 = no seleccionado)
* **ActivateSelectedButton()**: Activar la función del botón una vez realizado el clic.
* **ActualizarTextoBotonToggle(BotonConfig config)** : actualizar el texto del toggle si existe.
* **AlternarOpcion(BotonConfig config)**: Una vez realizado el clic del toggle, actualizar el texto nuevo junto con la ejecución de su tarea.
* **IsCurrentItemSlider()**: Comprobación si se trata de un slider.
* **AjustarSliderAdjunto(BotonConfig config, int direccion)**: Realizar un ajuste para una sincronización correcta del valor del slider y su incremento.
* **ToggleAjusteSlider()**: Alternar el modo de ajuste si se está con un slider.
* **IsAdjustingSlider()**: Comprobar si se está ajustando el slider.
* **CurrentButtonHasAdjacentSlider()**: Comprobar si el botón tiene un slider asociado.
* **ToggleModoAjuste()**:  Alternar el modo de ajuste si se está con un toggle.
* **CambiarOpcionToggle(int direccion)**: Al seleccionar el toggle, actualizar el texto nuevo junto con la ejecución de su tarea.
* **ProcesarOpcionToggle(BotonConfig config)**: Ejecutar la resolución o el modo de la pantalla seleccionada llamado por **CambiarOpcionToggle(int direccion)**.
* **IsAdjustingToggle()**: Comprobar si se está ajustando el toggle.
* **CurrentButtonIsToggle()**: Comprobación si se trata de un toggle.
* **GetToggleAsociado()**: Devuelve el toggle asociado al botón actualmente seleccionado al llamar a **IsAdjustingToggle()**.
* **ObtenerTextoBotonSeleccionado()**: Devolver el texto asociado al botón seleccionado.
* **GetCurrentButtonConfig()**: Obtener la configuración del botón actualmente seleccionado. 
* **ResetearTodo()**: Realizar un reinicio de los índices, botones, toggle, sliders, UI y una posterior actualización de todos los menús que contengan el script MenuInicial. 
* **ResetearMenusAnidados()**: Reiniciar los menús que contengan el script MenuInicial llamado por **ResetearTodo()**.
* **ProcesarCargaToggle(BotonConfig config)**: Ejecutar la resolución o el modo de la pantalla seleccionada.

## MenuPause
Se trata del script que muestra el menú de pausa durante el juego. 
* **Update()**: Comprobación si se está en pausa o si es la primera vez que se pausa, parada del tiempo, desactivación de la entrada del **InputDetector** y activación del **Detector UI** y visualización del menú de pausa.
* **PauseGame()**: Parar el tiempo realizado por **Update()**.
* **ResumeGame()**: Ocultar el menú de pausa, desactivación del sistema de entrada de **Detector UI**, activación de **InputDetector** y reactivación del tiempo mediante la llamada de MenuInicial por **VolverAMenuAnterior()**.

## BrilloConfig
Se trata del manejador en cuanto a la intensidad del brillo general del juego mediante un slider. Por defecto se encuentra a la mitad de brillo.
* **Start()**: Cargar o usar el valor por defecto en el slider del brillo.
* **ApplyBrightness(float brightnessValue)**: Aplicar el valor del brillo mediante el mapeado del rango y su guardado.
* **ResetBrillo()**: Reiniciar el valor del brillo por defecto y su guardado.


## ButtonsHelp 
Se trata del script que muestra las interacciones disponibles esenciales, mediante los eventos, para el jugador en el menú activo a modo de ayuda, pero sin ser interactuables.
* **OnInputEvent(InputEventPtr eventPtr, InputDevice device)**: Actualizar el texto de los botones que estan disponibles mediante la detección del sistema de entrada que se está utilizando (teclado, mando de Xbox o de PlayStation).
* **UpdateUIForKeyboard()**: Actualizar el texto y la fuente para un teclado/ratón.
* **UpdateUIForGamepadPS()**: Actualizar el texto y la fuente para PlayStation.
* **UpdateUIForGamepadXBOX()**: Actualizar el texto y la fuente para XBOX o Gamepad.


## CursorManager 
Se trata del script para manejar la visibilidad del cursor dentro del juego.
* **OnEnable()**: Desactivar el cursor dentro del escenario jugable.


## PantallaConfig
Se trata del manejador en cuanto a la resolución o el modo de pantalla. La resolución se encuentra por defecto en 1920x1080 y tiene 5 tipos de posibilidades ordenados {1920x1080,2560x1440,3840x2160,960x540,1280x720} mientras que el modo de pantalla es {Ventana,Pantalla Completa y Sin Bordes}.
* **Awake()**: Establecer por defecto o cargar los valores de la resolución y el modo de pantalla.
* **Start()**: Configurar y actualizar la pantalla.
* **CargarConfiguracion()**: Cargar los valores guardados de la pantalla.
* **ActualizarUI()**: Actualizar el texto de la resolución.
* **ConfigurarBotones()**: Llamada y aplicación del cambio de resolución y del modo.
* **CambiarResolucion()**: Cambio de resolución a la siguiente dado el orden mencionado anteriormente mediante la llamada por **ConfigurarBotones()**. 
* **CambiarModoPantalla()**: Cambio del modo de pantalla a la siguiente dado el orden mencionado anteriormente mediante la llamada por **ConfigurarBotones()**.
* **AplicarConfiguracion()**: Aplicar la configuración del cambio realizado por **CambiarResolucion()** o **CambiarModoPantalla()**.
* **AplicarResolucionPorNombre(int indiceDadoRes)**: Aplicar solamente la resolución por nombre mediante la llamada por MenuInicial por **ProcesarOpcionToggle(BotonConfig config)** o **ProcesarCargaToggle(BotonConfig config)**.
* **GuardarConfiguracion()**: Realizar el guardado de la configuración de pantalla. 
* **AjustarVentana(int ancho, int alto)**: Ajustar el cambio de la resolución llamado por **AplicarConfiguracion()**
* **ResetearAValoresPorDefecto()**: Reiniciar el valor de la configuración de la pantalla por defecto y su guardado.
* **AplicarConfiguracionInmediata(bool esPorDefecto)**: Aplicar la configuración guardada.
* **AplicarModoPantalla(int indiceModo)**: Aplicar el modo de pantalla llamado por **ProcesarOpcionToggle(BotonConfig config)** o **ProcesarCargaToggle(BotonConfig config)**.
* **AplicarPorDefectoTodo(bool forzar = false)**: Aplicar el valor de la configuración de la pantalla por defecto y su guardado.


## TextoConfig
Se trata del manejador en cuanto a la velocidad del texto y la transparencia de la caja de diálogo del sistema de diálogos.
* **Start()**: Carga de los valores (o en su defecto), configuración de los sliders del menú de opciones de texto, su aplicación inicial y escucha de los posibles cambios.
* **ApplyTransparency(float transparencyValue)**: Aplicar el nivel de transparencia dado el color de la caja de diálogo.
* **ApplySpeedFromSlider(float sliderValue)**: Recogida del valor actuar de la velocidad del punto del slider y su aplicación. 
* **ApplySpeed(float speedValue)**: Ejecución de la velocidad llamado por **ApplySpeedFromSlider(float sliderValue)** y su guardado.
* **NormalizeSpeed(float speed)**: Normalizar la velocidad para convertir la velocidad real (0.1-5) a valor de slider (0-1). 
* **ResetConfiguracion()**: Reiniciar a los valores por defecto de la velocidad y la transparencia junto con su guardado mediante la llamada a **ApplyTransparency(float transparencyValue)** y **ApplySpeed(float speedValue)**.


## RestablecerValoresDefecto
Se trata del script para restablecer los valores por defecto en el menú de opciones.
* **OnEnable()**: Comprobación y ejecución de ConfigurarPrimeraVez() o de ConfigurarBoton().
* **ConfigurarPrimeraVez()**: Busqueda por primera vez de PantallaConfig, MenuInicial, BrilloConfig y TextoConfig.
* **ConfigurarBoton()**: Configuración de escucha del botón de reseteo del menú de opciones.
* **ResetCompleto()**: Llamada a cada script (PantallaConfig, MenuInicial, BrilloConfig y TextoConfig) para su reseto correspondiente (**AplicarPorDefectoTodo(bool forzar = false)**, **ResetearTodo()**, **ResetBrillo()** y **ResetConfiguracion()**).
* **ResetearAudio()**: Reiniciar el audio (master,música,sfx,voice) a los valores por defecto y aplicarlo en AudioMixer.
* **SetVolume(string param, float value)**: Aplicar el reseteo del audio por la llamada de **ResetearAudio()** y guardarlos.
* **GuardarConfiguracion()**: Realizar el guardado de todos los parámetros tras su reinicio por la llamada de **ResetCompleto()**.



menu de opciones
Menú de Pausa  
HUD  
Sistema de Diálogos  
Sistema de Misiones  
 
