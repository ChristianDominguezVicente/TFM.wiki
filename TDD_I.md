# Implementación

El módulo más importante es **ThirdPersonController**, siendo el inicio de todas las interacciones de esta clase con las demás a partir del método **Update()**:

![image](https://github.com/user-attachments/assets/40db17b0-62e4-4efe-954e-07121097c3f9)

**Figura 1:** Código del método **Update()** de **ThirdPersonController**

En este método **Update()**, el cual se ejecuta en cada _frame_, estará registrando los diferentes _inputs_ que el jugador está introduciendo. Habrá una comprobación que separa la lectura de _inputs_ dependiendo de si el jugador está introduciendo. Habrá una comprobación que separa la lectura de inputs dependiendo de si el jugador está con el juego pausado o no.
Si no está con el juego pausado sus inputs dependerán si está introduciendo un código, manteniendo una conversación, en una cinemática, examinar un objeto o pidiendo una pista, detectando los inputs relacionados con interactuar, activar el histórico, moverte por la _UI_, activar el diálogo automático o _skipeable_.
Si no está el jugador en ninguna de esas situaciones, leerá el salto, movimiento, interacciones, escuchar conversaciones, pedir pistas, activar la visión espectral y cancelar la posesión.
En estas dos opciones, después de leer el input correspondiente, se reiniciarán los _inputs_ que coinciden la tecla/botón pulsado, haciendo que no se solapen las acciones y podamos realizar un mapeado de controles más fácil de entender.

![image](https://github.com/user-attachments/assets/f1793568-454e-4651-a12f-12375ceedf49)

**Figura 2:** Pseudocódigo del método **Update()** de **ThirdPersonController**

El método más complejo que se ha implementado es **Interact()**, ya que es la lógica que sigue el jugador para poder interactuar tanto con un **ObjetoInteractuable** o con un **NPCPossessable/NPCNonPossessable**, siendo este su pseudocódigo:

![image](https://github.com/user-attachments/assets/a5416db5-858e-4dff-9b7f-fc2837a3511c)

**Figura 3:** Pseudocódigo del método **Interact()** de **ThirdPersonController**

En primer lugar, habrá una comprobación de si el personaje está en una cinemática, pudiendo responder a la pregunta que le estén haciendo al jugador o pasar a la siguiente frase.
El jugador podrá hacer esto porque en la clase **CinematicDialogue** tendrá asociado un **NPCPossessable/NPCNonPossessable**, el cual activará si es una pregunta **SelectCurrentChoice()**, y si es una frase **Possess(transform)**, ya que al ser un **NPCPossessable/NPCNonPossessable**, dentro de su método **Possess(transform)** tendrá varios caminos posibles, siendo el que se active en este momento **NextPhrase()** si la frase ya ha aparecido en pantalla pasando a escribir la siguiente frase, o **CompletedPhrase()** si todavía se está escribiendo en pantalla, completándola automáticamente.

![image](https://github.com/user-attachments/assets/d0a2fc61-321f-40a2-8bba-0d3cdb99c5d5)

**Figura 4:** Pseudocódigo del método **NextPhrase()** de **NPCPossessable**

En **NextPhrase()** se comprobará si no hay más diálogos, llamando a **EndDialogue()** si es así, desactivando y limpiando todas las variables relacionadas con el sistema de dialogo. Se activará el _blur_ en el fondo del diálogo, haciendo que el jugador se centre en él sistema de diálogo. Por último, dependiendo si es una frase o una pregunta el siguiente diálogo, se llamará a una corrutina para escribir la frase, o se llamará a una función para mostrar la pregunta con sus posibles respuestas.

![image](https://github.com/user-attachments/assets/b4a87996-6aca-474f-9048-2ef3bc2d147c)

**Figura X:** Pseudocódigo del método **SelectCurrentChoice()** de **NPCPossessable**

Al igual que en **NextPhrase()**, **SelectCurrentChoice()** en primer lugar comprobará si después de él hay más diálogos, si no es así llamará a **EndDialogue()**. Después, de eso, registrará la conversación en el histórico junto con el nombre correspondiente a la persona que está hablando en ese momento. Por último, llamará a **NextPhrase()** para que pase a la siguiente frase.
Todo esto pasará si está el jugador en una cinemática, pero pasa de manera muy parecida cuando el jugador pide una pista al **HintManager**, el cual es un objeto que como **NPCPossessable**, implementan la interfaz **IPossessable**, por lo que tendrá la misma funcionalidad que un **NPCPossessable**, llamando a la función **Possess(transform)**, actuando de igual forma con **NextPhrase()** como en las cinemáticas.

![image](https://github.com/user-attachments/assets/22acf012-b197-4792-ba2f-e51af2062f86)

**Figura 5:** Código de las interfaces implementadas

Todas las interfaces utilizadas heredan de **IInteractTarget**, siendo **IInteractuable **para los objetos y **IPossessable** para los _NPCs_. **IInteractTarget** tiene como método **GetTransform()**, para dar su Transform al _GameObject_ que ha interactuado con él. Después, tanto **IInteractuable** e **IPossessable** contará con un método llamado **Interact/Possess(interactorTransform)**, con el que obtendrán el **Transform** del _GameObject_ que interactúa con ellos. Por otra parte, los dos tendrán un método que facilita al _GameObject_ que está interactuando con ellos, un texto para que aparezca en pantalla, siendo una descripción de ellos.
En la última parte de **Interact()**, la cual se ejecutará si no está en una cinemática ni pidiendo una pista, llamará a la función **GetInteractuables()**, la cual detecta alrededor del jugador todos los objetos que implementen **IInteractuable** o **IPossessable**.

![image](https://github.com/user-attachments/assets/caeffe2f-d759-425b-97f6-3eee27199384)

**Figura 6:** Pseudocódigo del método **GetInteractuables()** de **ThirdPersonController**

Esta función detectará el objeto interactuable más cercano al jugador, esto lo consigue gracias a **Physics.OverlapCapsule()**, obteniendo todos los **Collider** alrededor del jugador, comprobando después cuales implementan las interfaces que buscamos.
Se comprobará si el jugador está poseyendo a un _NPC_ en primer lugar, si es así, el jugador podrá interactuar con objetos y _NPCs_, ya que tiene cuerpo físico, y también podrá interactuar con otros **NPCPossessable/NPCNonPossessable**. Si no está poseyendo a un _NPC_, solo podrá poseer a _GameObject_ que implementen **IPossessable**. Esta función, devolverá los _GameObject_ más cercano, correspondiente a estas comprobaciones. 
Gracias a que **GetInteractuable()** nos da el _GameObject_ interactuable más cercano, solo se hará la comprobación previa si estamos en respondiendo una pregunta, para responder a ella mediante **SelectCurrentChoice()**.
Si no estamos en respondiendo una pregunta, ejecutaremos **Interact()** de un _GameObject_ que implemente **IInteractuable**, o **Possess()** de un _GameObject_ que implemente **IPossessable**, dependiendo de cual este más cerca, siendo el final del método **Interact()**, reiniciando el _input_.
Por esta razón, se ha explicado el método **Interact()**, ya que es el método más complejo y que más relaciona las demás clases utilizadas en este proyecto, siendo una de las partes más interesantes a explicar.
