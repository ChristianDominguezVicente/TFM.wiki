# NPC Possessable
Los NPCs contarán con este script, junto con los tres scripts que componen al jugador, pero desactivados.
A continuación, se explicará el script base de los NPC que se pueden poseer, esta situado en /Assets/Scripts.

## Posses
Llama al **PossesionManager **para iniciar la posesión del NPC si es posible.

## EnablePossession
En primer lugar, desactiva los componentese del jugador, para posteriormente activar los componentes del NPC para que el jugador lo pueda controlar. Por último, cambia el seguimiento de la cámara al NPC.

## DisablePossession
En primer lugar, desactiva los componentese del NPC, para posteriormente reactivar los componentes del jugador, cambia el seguimiento de la cámara al jugador. Por último, llama a **DeactivateControl()** para detener el movimiento del NPC al terminar.