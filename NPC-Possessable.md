# NPC Possessable
Los NPCs contarán con este script, junto con los tres scripts que componen al jugador, pero desactivados.
A continuación, se explicará el script base de los NPC que se pueden poseer, esta situado en /Assets/Scripts.

## Posses
Esta función gestiona la lógica de cuando un jugador interactúa con un NPC, habiendo actualmente tres funcionalidades.

### Si se está en una Cinemática
* **NextPhrase**: Si ha terminado de escribir la frase y no se ha preguntado nada al jugador, pasará a la siguiente frase.
* **CompletedPhrase**: Si se esta escribiendo la frase y el jugador pulsa **E/Δ**, completará la frase.

### Si el jugador ya está poseyendo otro NPC
* **NextPhrase**: Si ha terminado de escribir la frase y no se ha preguntado nada al jugador, pasará a la siguiente frase.
* **CompletedPhrase**: Si se esta escribiendo la frase y el jugador pulsa **E/Δ**, completará la frase.

### Si el jugador puede Posseer al NPC
Llama al **PossesionManager** para iniciar la posesión del NPC si es posible.

## EnablePossession
En primer lugar, desactiva los componentese del jugador, para posteriormente activar los componentes del NPC para que el jugador lo pueda controlar. Por último, cambia el seguimiento de la cámara al NPC.

## DisablePossession
En primer lugar, desactiva los componentese del NPC, para posteriormente reactivar los componentes del jugador, cambia el seguimiento de la cámara al jugador. Por último, llama a **DeactivateControl()** para detener el movimiento del NPC al terminar.

## NextPhrase
## EndDialogue
## WritePhrase
## CompletedPhrase
## ShowChoices
## SelectCurrentChoice
## AutoTalk
## SkipTalk
## Update
## SetDialogueIndex
## StartCinematicDialogue