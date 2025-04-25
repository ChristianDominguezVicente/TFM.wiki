# Canvas
Actualmente, el canvas se compone de:
* **PlayerInteractUI**: Cuando el jugador esta cerca de un objecto interactuable o poseíble, aparece una referencia que le indica como interactuar o poseer el objeto.
* **PossesBar**: Barra que indica el tiempo de posesión.

## PlayerInteractUI
Este script mostrará dinámicamente el texto de interacción en pantalla cuando el jugador se acerque a un objeto interactuable o poseíble.

En primer lugar, obtendrá el controlador actual del **PossessionManager**, llamando a la función **GetInteractuables** para ver si hay algún objeto interactuable cerca:
* **Si hay uno**: muestra el texto con la función **Show()**.
* **Si no**: oculta la UI con la función **Hide()**.

El script se encuentra en /Assets/Scripts.

## DialogueHistory
## ChoicesUI