# GDD UI/UX
El diseño de la interfaz de usuario no representa solo un elemento estético, sino que también fortalece la narrativa y las mecánicas del videojuego. Por ejemplo, el sistema de diálogo incluye retratos tanto del personaje que habla como del quien escucha, así como distintas respuestas que apoyan la inmersión. Por otro lado, el HUD describe claramente el estado en el que se encuentra el/la jugador/a y sus habilidades disponibles, sin dividir su concentración.
Se ha estructurado el flujo de pantallas de forma que el/la jugador/a pueda navegar de manera intuitiva entre el menú inicial, menú de pausa, sistema de misiones, menú de opciones, y el sistema de diálogos, conservando la consistencia tanto visual como funcional.

A continuación, se muestra el flujo de pantallas de los menús de la interfaz del usuario, en el siguiente orden:

**Pantallas** 

- Menú Inicial 
- Menú de Opciones 
- Menú de Pausa
- HUD
- Sistema de Diálogos
- Sistema de Misiones

## Menú inicial 
**Aparece**: Al iniciar el juego. 

**Explicación del flujo:** El menú inicial se presenta al inicio del juego y permite al jugador comenzar una nueva partida, cargar una existente, acceder a las opciones, ver los créditos, consultar las memorias desbloqueadas o abandonar el juego.

**Elementos:** 
- Título del juego (esquina superior izquierda).
- Botones (alineados verticalmente a la izquierda):
  - *Inicio*: Submenú con opción de nueva partida o cargar partida.
  - *Opciones*: Acceso al menú de opciones.
  - *Memorias*: Galería de finales desbloqueables.
  - *Créditos*: Mención del equipo involucrado en el juego.
  - *Salir*: Cierre del juego.

**Interacciones:**

- Efecto de sonido al seleccionar botones.
- Cambio de color al resaltar un botón.
- Audio de fondo.

**Justificación del diseño:** Los botones están alineados verticalmente para simplificar la navegación utilizando mando o teclado tal como es usado habitualmente en la actualidad por las industrias. Se incluyen efectos de sonido y cambios de color al resaltar los botones elegidos.


## HUD 
**Aparece**: Durante el juego. 

**Explicación del flujo:** El HUD aparece durante el juego y muestra información persistente como la barra de misiones, y elementos contextuales como el tiempo de posesión y los botones de interacción.

**Elementos persistentes:** 

- Barra de misiones (superior izquierda).

**Elementos emergentes:** 

- Barra del tiempo de posesión y cooldown (esquina superior izquierdo).
- Botón de interacción una vez poseído (inferior derecho).
- Botón de escucha en forma espectral (centro derecho).
- Botón de conversación una vez poseído (centro derecho).
- Botón de poseer en forma espectral (inferior derecho).
- Cancelar posesión (inferior derecho).
- Indicador de autoguardado (círculo pequeño en la esquina inferior derecha)
- Sistema de diálogos.


**Interacciones:**

- Efecto de sonido de posesión.
- Efecto de sonido diálogo.
- Cambio de color al resaltar un botón.
- Efecto de tachado al cumplir una misión o parte de esta.
- Efecto de pasado de letras al pulsar en el botón de *auto* del sistema de diálogo.

**Justificación del diseño:** Se ha optado por una interfaz limpia y funcional. Los botones emergentes de tamaño adecuado para garantizar una visión clara y simple en cualquier escenario. Los botones contextuales en la esquina inferior derecha de un tamaño reducido ayudan a recordar las interacciones disponibles esenciales al jugador sin distraerlo. Describe claramente el estado en el que se encuentra el/la jugador/a y sus habilidades disponibles, sin dividir su concentración.

## Menú opciones
**Aparece:** al seleccionar el botón de opciones disponible tanto en el menú del inicio como en el menú de pausa. 

**Explicación del flujo:** Este menú permite al jugador configurar los aspectos clave del juego, como el idioma, el audio, los gráficos, el sistema de diálogos y los controles. Se puede acceder tanto desde el menú inicial como el de pausa con la excepción de las opciones de texto que solamente son accesibles desde el menú de pausa.

**Elementos:**

(alineados verticalmente a la izquierda)

- *Opciones de texto*: Ajustes de la configuración del sistema de dialogo incluyendo la opacidad del cuadro de texto y la velocidad del texto.
- *Gráficos:* Configuración del modo de pantalla, resolución y brillo.
- *Audio:* Ajustes de volumen (general, fondo, efectos y voces).
- *Teclado/Mando:* Visualización de la configuración del mando/teclado/ratón.
- *Idioma:* Selección de lenguaje Español/English.
- *Restaurar valores:* Volver a los ajustes predeterminados del juego.
- *Volver:* Volver al menú anterior.

**Interacciones:**

- Mismos efectos de sonido/color que el menú principal.

**Justificación del diseño:** Se le ha dado más importancia a la organización vertical y a la simplicidad. Se puede acceder a cualquiera de las secciones mediante teclado y ratón o mando; los sliders y los botones están sincronizados con los correspondientes managers de la entrada en uso. El sistema detecta el tipo de entrada y adapta la interfaz automáticamente.

## Sistema de Misiones 
**Aparece:** Al presionar el botón L1 en PlayStation 5, el botón LB en Xbox o la tecla TAB en un teclado.

**Explicación del flujo:** Este método funciona con un botón en concreto, y permite al jugador consultar cierta información del juego, a saber: capitulo actual, misión activa con su respectiva descripción y los objetivos pendientes. Aparece al presionar el botón L1 en PlayStation 5, el botón LB en Xbox o la tecla TAB en un teclado.

**Elementos:**

- Botón para navegar por las misiones (esquina inferior izquierdo).
- Botón para volver al HUD (esquina inferior izquierdo).
- Título de la misión (esquina superior izquierdo).
- Número del capítulo (esquina superior izquierdo).
- Descripción de la misión (centro).
- Objetivos de la misión (centro).

**Interacciones:**

- Efecto de color al estar en un botón.

**Justificación del diseño:** El sistema está diseñado para ofrecer información clara y estructurada. Se ha incluido navegación entre misiones y retorno al HUD. El diseño visual destaca los objetivos y facilita el seguimiento del progreso.

## Sistema de Diálogos
**Aparece:** Al interaccionar con NPCs.

**Explicación del flujo:** Se activa al interactuar con NPCs. Incluye el texto narrativo, retrato del personaje, imagen del personaje que escucha, el nombre del personaje que habla, y botones para avanzar, omitir, activar el modo automático o consultar el historial del diálogo.

**Elementos:**

- Barra narrativa del texto. (inferior centro)
- Barra circular: Retrato circular del personaje. (inferior izquierda)  
- Barra del nombre del personaje. (inferior izquierda)
- Botones: (inferior derecha)
  - *Skip :* Omitir diálogo.
  - *History*: Submenú del historial de conversaciones.
  - *Next:* Avanza al siguiente diálogo.
  - *Auto:* Reproducción automática del texto. 
  - Opciones de respuesta.

**Interacciones:**

- Efecto de color al estar en un botón.

**Justificación del diseño:** El diseño busca reforzar la inmersión narrativa utilizando el recurso de una novela visual debido a su menor coste en cuanto a producción. El retrato y el nombre del personaje junto con un fondo y una imagen del NPC ayudan a contextualizar el diálogo. Se incluyen efectos de cambios de color al usar los botones elegidos.

## Menú Pausa
**Aparece**: Al presionar el botón de opciones en PlayStation 5, botón START en Xbox o la tecla ESC en un teclado.

**Explicación del flujo:** Aparece durante la partida al presionar el botón de opciones en PlayStation 5, botón START en Xbox o la tecla ESC en un teclado. Permite guardar, cargar, acceder a las opciones o volver al menú principal del juego.

**Elementos:** 

(alineados verticalmente a la izquierda)

- *Guardar*: Guardar partida actual. 
- *Cargar:* Cargar partida guardada.
- *Opciones:* Acceso al menú de opciones.
- *Volver*: Salir del menú de pausa.
- *Salir*: Volver al menú de inicio. 

**Interacciones:**

- Efecto de sonido al seleccionar botones.
- Cambio de color al resaltar un botón.

**Justificación del diseño:** El menú de pausa conserva la disposición vertical del menú principal. Se ha implementado un sistema de guardado/carga sincronizada con PlayerPrefs para asegurar la persistencia de datos entre escenas con un sistema de autoguardado cada 3 minutos. Se incluyen efectos de sonido y cambios de color al resaltar los botones elegidos.


# Flujo de pantallas 
## Flujo Menú inicio
![Flujo menuInicio](https://github.com/ChristianDominguezVicente/TFM/blob/main/WikiDocs/UI/MenuInicial/FlujoUI-MenuInicial.drawio.png)

![Flujo menuInicio UI](https://github.com/ChristianDominguezVicente/TFM/blob/main/WikiDocs/UI/MenuInicial/FlujoMenuInicial.png)

![Flujo menuInicio Final](https://github.com/ChristianDominguezVicente/TFM/blob/main/WikiDocs/UI/MenuInicial/ResultadoFInal.png)

## Flujo HUD
![Flujo menuInicio Final](https://github.com/ChristianDominguezVicente/TFM/blob/main/WikiDocs/UI/HUD/FlujoUI-HUD.drawio.png)
![Flujo menuInicio Final](https://github.com/ChristianDominguezVicente/TFM/blob/main/WikiDocs/UI/HUD/FlujoHUD.png)
![Flujo menuInicio Final](https://github.com/ChristianDominguezVicente/TFM/blob/main/WikiDocs/UI/HUD/ResultadoFinal.png)

## Flujo Menú de opciones
![Flujo menuOpciones](https://github.com/ChristianDominguezVicente/TFM/blob/main/WikiDocs/UI/MenuOpciones/FlujoUI-MenuOpciones.drawio.png)
![Flujo menuInicio Final](https://github.com/ChristianDominguezVicente/TFM/blob/main/WikiDocs/UI/MenuOpciones/FlujoOpciones.png)
![Flujo menuInicio Final](https://github.com/ChristianDominguezVicente/TFM/blob/main/WikiDocs/UI/MenuOpciones/FlujoOpciones1.png)
![Flujo menuInicio Final](https://github.com/ChristianDominguezVicente/TFM/blob/main/WikiDocs/UI/MenuOpciones/FlujoOpciones6.png)
![Flujo menuInicio Final](https://github.com/ChristianDominguezVicente/TFM/blob/main/WikiDocs/UI/MenuOpciones/FlujoOpciones2.png)
![Flujo menuInicio Final](https://github.com/ChristianDominguezVicente/TFM/blob/main/WikiDocs/UI/MenuOpciones/FlujoOpciones3.png)
![Flujo menuInicio Final](https://github.com/ChristianDominguezVicente/TFM/blob/main/WikiDocs/UI/MenuOpciones/FlujoOpciones4.png)
![Flujo menuInicio Final](https://github.com/ChristianDominguezVicente/TFM/blob/main/WikiDocs/UI/MenuOpciones/FlujoOpciones5.png)
![Flujo menuInicio Final](https://github.com/ChristianDominguezVicente/TFM/blob/main/WikiDocs/UI/MenuOpciones/FinalOpciones.png)
![Flujo menuInicio Final](https://github.com/ChristianDominguezVicente/TFM/blob/main/WikiDocs/UI/MenuOpciones/FinalOpciones2.png)
![Flujo menuInicio Final](https://github.com/ChristianDominguezVicente/TFM/blob/main/WikiDocs/UI/MenuOpciones/FinalOpciones3.png)
![Flujo menuInicio Final](https://github.com/ChristianDominguezVicente/TFM/blob/main/WikiDocs/UI/MenuOpciones/FinalOpciones4.png)
![Flujo menuInicio Final](https://github.com/ChristianDominguezVicente/TFM/blob/main/WikiDocs/UI/MenuOpciones/FinalOpciones5.png)
![Flujo menuInicio Final](https://github.com/ChristianDominguezVicente/TFM/blob/main/WikiDocs/UI/MenuOpciones/FinalOpciones6.png)
![Flujo menuInicio Final](https://github.com/ChristianDominguezVicente/TFM/blob/main/WikiDocs/UI/MenuOpciones/FinalOpciones7.png)

## Flujo sistema de misiones
![Flujo sistemaMisiones](https://github.com/ChristianDominguezVicente/TFM/blob/main/WikiDocs/UI/MenuMisiones/FlujoUI-SistemaMisiones.drawio.png)
![Flujo sistemaMisiones](https://github.com/ChristianDominguezVicente/TFM/blob/main/WikiDocs/UI/MenuMisiones/FlujoMis.png)
![Flujo sistemaMisiones](https://github.com/ChristianDominguezVicente/TFM/blob/main/WikiDocs/UI/MenuMisiones/ResultadoFinal.png)

## Flujo Menú Pausa
![Flujo sistemaMisiones](https://github.com/ChristianDominguezVicente/TFM/blob/main/WikiDocs/UI/MenuPausa/FlujoUI-MenuPausa.drawio.png)
![Flujo sistemaMisiones](https://github.com/ChristianDominguezVicente/TFM/blob/main/WikiDocs/UI/MenuPausa/FlujoMenu1.png)
![Flujo sistemaMisiones](https://github.com/ChristianDominguezVicente/TFM/blob/main/WikiDocs/UI/MenuPausa/FlujoMenu2.png)
![Flujo sistemaMisiones](https://github.com/ChristianDominguezVicente/TFM/blob/main/WikiDocs/UI/MenuPausa/FlujoMenu3.png)
![Flujo sistemaMisiones](https://github.com/ChristianDominguezVicente/TFM/blob/main/WikiDocs/UI/MenuPausa/ResultadoFinal1.png)
![Flujo sistemaMisiones](https://github.com/ChristianDominguezVicente/TFM/blob/main/WikiDocs/UI/MenuPausa/image140.png)
![Flujo sistemaMisiones](https://github.com/ChristianDominguezVicente/TFM/blob/main/WikiDocs/UI/MenuPausa/ResultadoFinal3.png)

## Sistema de Diálogos
![Flujo sistemaMisiones](https://github.com/ChristianDominguezVicente/TFM/blob/main/WikiDocs/UI/MenuDialogo/FlujoDialog.png)
![Flujo sistemaMisiones](https://github.com/ChristianDominguezVicente/TFM/blob/main/WikiDocs/UI/MenuDialogo/ResultadoFinal.png)