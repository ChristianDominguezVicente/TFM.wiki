# Oven Interactuable
Este script heredda de **IInteractuable**, por lo que mediante su método **Interact()**, el jugador interactúa con él, siendo este caso el de usar un **Oven**. Para poder usarlo se tienen que haber cumplido ciertas condiciones que se comprobarán a través del **ObjectManager**, ya que este objeto marca el final de un nivel:

* **Si el jugador esta poseyendo un NPC restringindo**: Dependiendo del NPC que este poseyendo el jugador, podrá usar o no el **Oven**, ya que por ejemplo un niño debería usar este tipo de objetos, por lo que llamará a una corrutina llamada **ShowWarning()**, la cual mostrará un mensaje en rojo indicando el problema.
* **Si el jugador no ha activado la Valve**: Si el jugador no ha activado la **Valve**, el Oven no estará encendido, por lo que llamará a una corrutina llamada **ShowWarning()**, la cual mostrará un mensaje en rojo indicando el problema.
* **Si el jugador no ha obtenido las Recipes**: Si el jugador no ha obtenido las **Recipes**, no sabrá preparar la tarta de cumpleaños, por lo que llamará a una corrutina llamada **ShowWarning()**, la cual mostrará un mensaje en rojo indicando el problema.
* **Si el jugador no ha obtenido los ingredientes**: Si el jugador no ha obtenido los ingredientes, no podrá preparar la tarta de cumpleaños, por lo que llamará a una corrutina llamada **ShowWarning()**, la cual mostrará un mensaje en rojo indicando el problema.

Si cumple todas estas condiciones, se ejecutará la corrutina **FadeOut()**, siendo una transición en negro cargando el siguiente nivel.

Este script esta situado en /Assets/Scripts/Objects.