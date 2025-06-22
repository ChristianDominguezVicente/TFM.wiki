# MasterKey Interactuable
Este script hereda de **IInteractuable**, por lo que mediante su método **Interact()**, el jugador interactúa con él, siendo este caso el de obtener la **MasterKey**, la cual dará acceso al jugador a diferentes zonas que este no podía acceder anteriormente. 

Se ejecutará un dialogó al obtener la **MasterKey**, marcabdise en el **ObjectManager** que el jugador ha obtenido la **MasterKey**. Posteriormente, se ejecutará la función **Action()**, la cual registrará en el **SaveSystemMult** completando la misión asociada.

Este script esta situado en /Assets/Scripts/Objects.