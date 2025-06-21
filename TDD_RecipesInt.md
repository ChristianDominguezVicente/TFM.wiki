# Recipes Interactuable
Estos script heredan de **IInteractuable**, por lo que mediante su método **Interact()**, el jugador interactúa con él, siendo este caso el de obtener las **Recipes**, las cuales permitirán al jugador preparar la tarta de cumpleaños. Se marcará en el **ObjectManager** que el jugador ha obtenido las **Recipes**.

## Recipe1
En la primera parte de la receta, se ejecutará la corrutina **InteractCoroutine()**, la cual mostrará un diálogo, obteniendo posteriormente la primera parte de la receta.

## Recipe2
En la segunda parte de la receta, ejecutará la corrutine **InteractCoroutine()** sino hay un mensaje de aviso activo. En esta corrutina, mostrará un mensaje de aviso si se está controlando a los niños. También sino se esta controlando a **Jane**, aparecerá en pantalla diálogo, indicando que estos adultos no se atreven a entrar a por la receta en la habitación de **Rachel**. Por último, si se esta controlando a **Jane**, después de una serie de diálogos se obtendrá la segunda parte de la receta.

Este script esta situado en /Assets/Scripts/Objects.