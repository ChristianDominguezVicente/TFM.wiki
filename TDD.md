# Módulos que componen el Proyecto
Estos son los módulos que componen el Proyecto:

* [Player](https://github.com/ChristianDominguezVicente/TFM/wiki/TDD_Player)
* [Interfaces](https://github.com/ChristianDominguezVicente/TFM/wiki/TDD_Interfaces)
* [NPC Possessable](https://github.com/ChristianDominguezVicente/TFM/wiki/TDD_NPCPos)
* [Object Interactuable](https://github.com/ChristianDominguezVicente/TFM/wiki/TDD_ObjInt)
* [Stairs](https://github.com/ChristianDominguezVicente/TFM/wiki/TDD_Stairs)
* [DialogueData](https://github.com/ChristianDominguezVicente/TFM/wiki/TDD_DData)
* [Game Manager](https://github.com/ChristianDominguezVicente/TFM/wiki/TDD_GM)
* [Canvas](https://github.com/ChristianDominguezVicente/TFM/wiki/TDD_Canvas)

## Arquitectura del Software
Se ha decidido usar **Unity**, siendo el motivo principal la familiaridad de la mayoría del equipo con este motor. Por otra parte, **Unity** nos permite desarrollar código más personalizable que con la programación de bloques que nos proporciona **Unreal Engine**. Por último, al implementar un videojuego influenciado por _visuals novels_, **Unity** permite utilizar fácilmente elementos 2D y 3D mediante el **Canvas**, que a diferencia de **Unreal Engine**, no tiene una forma nativa de implementar juegos 2D. 

Otro de los motivos por los que se ha decidido utilizar **Unity**, ha sido por el paquete de software llamado **FMOD**, el cual ha permitido realizar una integración de un sistema de audio más personalizable. 

Port otra parte, al utilizar **Unity**, nos ha permitido realizar el mapeado de controles para varias plataformas más fácilmente, debido a su nuevo sistema de _inputs_ llamado **Input Actions**. Con este sistema, permite asignar acciones a varios botones de varios dispositivos a la vez, facilitando el trabajo de programación. 

Respecto a otros programas que se han utilizado, para los assets 3D se ha utilizado la herramienta de código abierto **Blender** con distintas extensiones, y para la realización de assets 2D se han utilizado **Gimp**, **Krita** y **Procreate**, y para la redacción del guion final se ha utilizado **Beat**. 

### Rasgos del Proyecto:
* [Diseño Arquitectónico](https://github.com/ChristianDominguezVicente/TFM/wiki/TDD_DA)
* [Diagrama Modular](https://github.com/ChristianDominguezVicente/TFM/wiki/TDD_DM)
* [Implementación](https://github.com/ChristianDominguezVicente/TFM/wiki/TDD_I)
* [Requisitos Técnicos](https://github.com/ChristianDominguezVicente/TFM/wiki/TDD_RT)

## Todo
* Añadir **NPCs Possessable** y **Objetos Interactuables** con funcionalidades específicas.
* Añadir Shaders mejores para la **Spectral Vision**, tanto en el filtro de cámara, como los outlines de los _gameObjects_.
* Optimizar el código creado, separandolo en funciones pequeña para evitar la repetición de código en ciertas partes.

