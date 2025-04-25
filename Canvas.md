# Canvas
Actualmente, el canvas se compone de:
* **PlayerInteractUI**: Cuando el jugador esta cerca de un objecto interactuable o poseíble, aparece una referencia que le indica como interactuar o poseer el objeto.
* **PossesBar**: Barra que indica el tiempo de posesión.
* **DialogueSystem**: Cuando el jugador esta manteniendo una conversación, aparece una interfaz de dialogo con un menú para poder interactuar con él.

## PlayerInteractUI
Este script mostrará dinámicamente el texto de interacción en pantalla cuando el jugador se acerque a un objeto interactuable o poseíble.

En primer lugar, obtendrá el controlador actual del **PossessionManager**, llamando a la función **GetInteractuables** para ver si hay algún objeto interactuable cerca:
* **Si hay uno**: muestra el texto con la función **Show()**.
* **Si no**: oculta la UI con la función **Hide()**.

El script se encuentra en /Assets/Scripts.

## DialogueHistory
Este script gestiona el histórico de todos los diálogos que ha participado o visto el jugador.
* **AddLine**: Añade una línea al histórico, "Nombre: Texto".
* **AddSeparator**: Añade una línea vacía como separador visual entre distintas conversaciones.
* **GetHistory**: Devuelve el histórico completo.
* **Clear**: Borra el histórico.

El script se encuentra en /Assets/Scripts.

## ChoicesUI
Este script gestiona la UI correspondiente a las funcionalidades de las respuestas de una pregunta en específico.
* **Show**: 
* **MoveSelection**: 
* **Hide**: 
* **Clear**: 
* **UpdatePanel**: 

El script se encuentra en /Assets/Scripts.
