# Object Manager
Object Manager es quien administra todo lo relacionado con los objetos interactuables, esta situado en /Assets/Scripts/Objects.

Este script gestionará tanto algunas interacciones de objetos, como cuando el jugador esta examinando un objeto, como el progreso que lleva el jugador, marcando mediante flags si ha recogido un objeto o no, sirviendo como base de datos del juego. Se accederá a este script para comprobar si se ha obtenido un objeto.

Por otra parte, mediante el método OnLoad(), se cargaran los datos de la partida, es decir, si el jugador recogió el objeto anteriormente se desactivará del escenario al cargar partida.

## Objects Interactuables
A continuación, se encuetra una lista de todos los Objetos Interactuables, los cuales están situados en /Assets/Scripts/Objects:

* [DoorInteractuable](https://github.com/ChristianDominguezVicente/TFM/wiki/TDD_DoorInt)
* [CalendarInteractuable](https://github.com/ChristianDominguezVicente/TFM/wiki/TDD_CarInt)
* [CodeInteractuable](https://github.com/ChristianDominguezVicente/TFM/wiki/TDD_CodeInt)
* [MasterKeyDoorInteractuable](https://github.com/ChristianDominguezVicente/TFM/wiki/TDD_MKDoorInt)
* [MasterKeyInteractuable](https://github.com/ChristianDominguezVicente/TFM/wiki/TDD_MKInt)
* [ValveInteractuable](https://github.com/ChristianDominguezVicente/TFM/wiki/TDD_ValveInt)
* [IngredientsInteractuable](https://github.com/ChristianDominguezVicente/TFM/wiki/TDD_IngInt)
* [RecipesInteractuable](https://github.com/ChristianDominguezVicente/TFM/wiki/TDD_RecipesInt)
* [OvenInteractuable](https://github.com/ChristianDominguezVicente/TFM/wiki/TDD_OvenInt)