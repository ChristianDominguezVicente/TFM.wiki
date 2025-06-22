# Scene Beginning
Este script se ejecutará al principio de los niveles, habiendo dos caminos posibles:

* **Si el jugador esta en la escena Final**: Mostrará dependiendo de si tiene el **Karma mayor o igual que 0** o el **Karma menor que 0** un diálogo distinto, habiendo distintos finales. Los valores del **Karma** se obtienen del sistema de guardado **SaveSystemMult**.
* **Si el jugador no esta en la escena Final**: Mostrará un diálogo introductorio del nivel.

Por último, si se ha marcado la opción de **nextScene**, al terminar cualquiera de estos dos caminos, pasará al siguiente nivel indicado.

El script se encuentra en /Assets/Scripts.