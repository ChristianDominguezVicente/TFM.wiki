# GiftPaper
Este script hereda de **IInteractuable**, por lo que mediante su método **Interact()**, el jugador interactúa con él, siendo este caso el de obtener la **GiftPaper**, la cual dará acceso al jugador a diferentes zonas que este no podía acceder anteriormente. 

Se ejecutará un diálogo al obtener la **GiftPaper**, marcándose en el **ObjectManager** que el jugador ha obtenido la **ToolBox**. Posteriormente, se ejecutará la función **Action()**, la cual registrará en el **SaveSystemMult** completando la misión asociada.
Esto ocurrirá únicamente si se esta en el **Puzzle2**, si no se está se ejecutará un diálogo descriptivo de la **GiftPaper**.

Este script esta situado en /Assets/Scripts/Objects.