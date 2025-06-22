# Drawer Interactuable
Este script hereda de **IInteractuable**, por lo que mediante su método **Interact()**, el jugador interactúa con él, siendo este caso el de usar un **Drawer**. Para poder usarlo se tienen que haber cumplido ciertas condiciones:

* **Si el jugador esta poseyendo un NPC restringindo y es el objeto Drawer**: Dependiendo del NPC que este poseyendo el jugador, llamará a una corrutina llamada **ShowWarning()**, la cual mostrará un mensaje en rojo indicando el problema.
* **Si el jugador esta poseyendo un NPC restringindo y es el objeto Refrigerator**: Dependiendo del NPC que este poseyendo el jugador, llamará a una corrutina llamada **ShowWarning()**, la cual mostrará un mensaje en rojo indicando el problema.
* **Si el jugador no ha obtenido las receteas, esta no esta poseyendo a Henry y es el objeto Refrigerator**: Llamará a una corrutina llamada **ShowWarning()**, la cual mostrará un mensaje en rojo indicando el problema.
* **Si es el objeto DrawerLetter**: Llamará a una corrutina llamada **MoveDrawer()**, la cual abrirá el cajón donde esta guardada la **Letter**.
* **Si no cumple ninguna de las condiciones anteriores**: Abrirá el cajón o puerta correspondiente, activando el objeto que tuviese guardado dentro

Una vez haya terminado de abrirse, se borrará el script para que no se pueda volver a interactuar.

Este script esta situado en /Assets/Scripts/Objects.