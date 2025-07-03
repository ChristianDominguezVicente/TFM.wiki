MenuInicial es el script clave del correcto funcionamiento de todos los menús (inicial, opciones, pausa y HUD) y los sistemas de diálogos, misiones y guardado/carga. Se encuentra situado en /Assets/Scripts/UI. 


La variable **BotonConfig** como un tipo de configuración esencial a la hora de detectar el tipo de botón. En él se puede especificar desde el inspector de Unity todo tipo de utilidades para un objetivo deseado, desde si es un botón para visualizar una misión o si es para guardar una partida o para configurar el modo de pantalla. 

Una vez definidos todos los botones, se procede a adjuntar la clase MenuInicial en cada menú deseado. Con ello, cuando el jugador lo active, activará la función ConfigurarBotones() se recorrerá la lista de todos los botones del menú activo para especificar un comportamiento distinto dependiendo de los valores incorporados en cada botón.

Es importante destacar que hay varios tipos de botones, uno normal que puede llevar a otro menú o entrar en una partida, otro es un toggle quien, aunque se pulse el botón, solo se cambiaría su texto como por ejemplo con el modo de pantalla o su resolución y, por último, slider, que es una barra deslizadora para el sistema de audio u opciones para cambiar la velocidad o transparencia del sistema de dialogo. Por ello, la estructura consta de un método distinto para cada propiedad del botón. 


## Menús
A continuación, se encuetra una lista de todos los menús, los cuales están situados en /Assets/Scripts/UI o en /Assets/Scripts/System:

### Menu Inicial  

* ConfigurarBotones(): Recoge los datos tomados de cada BotonConfig del menú activo para configurarlo en función de la necesidad.
* IrCreditos(): Opción en el menú inicial para la visualización de los créditos. 
* IrFinalDos() || IrFinalUno() :  Opción en el menú inicial para la visualización de las memórias con distintos finales.
* MostrarObjetivosSM(BotonConfig config) : Llamada y actualización al sistema de misiones para su actualización en cuanto el jugador haga clic en un botón de la misión disponible.
* ConfigureSaveButton(BotonConfig config): Llamada, actualización y vuelta al menú anterior por el sistema de guardado en cuanto el jugador quiera guardar una partida al hacer clic en el botón de un slot.
* ConfigureForLoadData(BotonConfig config): Llamada y carga por el sistema de guardado en cuanto el jugador quiera cargar una partida, ya sea una partida guardada o una nueva, al hacer clic en el botón de un slot.
* FadeOut(string sceneName): Visualización del fundido en las transiciones del juego.
* UpdateSingleSaveSlotUI(int slotIndex) : Actualización del texto del slot guardado en el ConfigureSaveButton(BotonConfig config). 
* 



Menú de Opciones  

Menú de Pausa  

HUD  

Sistema de Diálogos  

Sistema de Misiones  
 
