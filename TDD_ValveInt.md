# Valve Interactuable
Este script heredda de **IInteractuable**, por lo que mediante su método **Interact()**, el jugador interactúa con él, siendo este caso el de girar la **Valve**, dando acceso a usar el **Oven** para preparar la tarta de cumpleaños. Para esto se llamará a la corrutina **Rotate()**, la cual hará que la **Valve** gire, destruyendo este script para que el jugador no pueda interactuar más con ella. Se marcará en el **ObjectManager** que el jugador ha usado la **Valve**.


Este script esta situado en /Assets/Scripts/Objects.