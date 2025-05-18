# Door Interactuable
Este script heredda de **IInteractuable**, por lo que mediante su método **Interact()**, el jugador interactúa con él, siendo este caso el de abrir una puerta. Esta puerta rotará mediante **Quaternion.Slerp()** hasta el ángulo especificado desde la variable **rotationAngle**. Una vez abierta, se destruirá este script para que el jugador ya no pueda acceder a la puerta.

Este script esta situado en /Assets/Scripts/Objects.