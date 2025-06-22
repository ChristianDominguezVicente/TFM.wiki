# SoundMenuMouse
Se encarga de capturar la posición del puntero en todo momento para reproducir los sonidos al pasar por encima de cada una de las opciones.

## Start
Se inicializa el audio source al del canal _SFX_. 

## OnPointerEnter
Evento que se activa al pasar el puntero por las opciones, y realizar la reproducción del sonido. Se le pasa por parámetro un objeto _PointerEventData_
para parametrizar la posición del puntero.