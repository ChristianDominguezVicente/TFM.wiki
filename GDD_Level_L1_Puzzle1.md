## PUZLE 1 – El pastel de cumpleaños

### **Introducción**
Una vez completado el tutorial, Emnesis volverá a hablar con Helen para introducirla en el primer puzle, que consiste en preparar su pastel de cumpleaños, aunque para ello hay que pasar por otras fases antes, ya que la válvula del gas (que alimenta el horno) está cerrada y se ubica en el garaje, que necesita una llave para su acceso. Además, los ingredientes están esparcidos por el escenario y Rachel, tras haberse enfadado con su madre, se llevó la mitad de la receta a su habitación. El flow de objetivos de este puzle es el siguiente:


![Flow de objetivos del puzle 1](https://github.com/ChristianDominguezVicente/TFM/blob/main/WikiDocs/DisenioNivel/PuzleOneObj.emf)
![Flow de objetivos del puzle 1](https://github.com/ChristianDominguezVicente/TFM/blob/main/WikiDocs/DisenioNivel/PuzleOneUb.png)

### **Flow del nivel**
Como se puede observar, existe la posibilidad de tomar una decisión en este puzle que trae consecuencias en otro momento del nivel. Si Rachel se encierra en su habitación, no será posible jugar el puzle 3, como se expuso en el apartado 4.7.4, relativo a la estructura del nivel, ya que estará encerrada en su habitación sin ningún tipo de voluntad de salir. En cambio, si se han averiguado los ingredientes por otros medios, Rachel estará en el baño común en el momento en el que se desarrolla el puzle 3, por lo que su habitación será accesible. 

El/la jugador/a ya tiene acceso a la vivienda, por lo que la cantidad de objetos disponibles aumenta exponencialmente. Las interacciones, por tanto, también. Debido a la envergadura del inventario, se ha estructurado la explicación del funcionamiento de los objetos en varias categorías, siendo estas: 

* **Simple**: Siempre que el jugador interactúa con el objeto devuelve el mismo tipo de respuestas (ya sea descripción, inspección o recolección). 

* **Binario**: Antes de devolver una respuesta, se realiza una comprobación (quién está interactuando, si se tiene un objeto previo…) 


* **De flow complejo:** Se realiza más de una comprobación antes de devolver una respuesta. Cada uno de estos sistemas tiene ramificaciones distintas.   
* **Personas:** Todos los personajes del juego tienen el mismo tipo de funcionamiento. En modo espectral se pueden escuchar sus pensamientos y pueden ser poseídos. Por otro lado, en modo posesión solo se puede hablar con ellos.  

El horno solo puede ser utilizado por los adultos cuando la válvula del gas está abierta y se han conseguido todos los ingredientes. Mientras el/la jugador/a no cumpla todos los requisitos, no será posible terminar este puzle. A continuación, se muestra un posible flujo de juego para alcanzar el final bueno (no adquiriendo la receta a través de un enfrentamiento con Rachel):  

1. El/la jugador/a acude a la primera sala a su izquierda y habla con Jane. Decide que la información que le ha dado no es relevante y decide escucharla, cancelando la posesión. En modo escucha, se descubre que la clave de un cajón del despacho es la fecha de cumpleaños de Helen. 
2. En busca de un calendario, el/la jugador/a llega a la cocina, posee a Henry e inspecciona el calendario, en el que se muestra que la fecha de ese día (y, por tanto, del cumple de Helen) es el 24/06.  
3. El/la jugador/a vuelve al despacho y encuentra el cajón mencionado. Introduce el código 2406 y consigue la llave maestra, todavía sin saber qué hacer con ella. 
4. Para continuar con lo que Emnesis había mencionado al principio del puzle, el/la jugador/a acude a la cocina y, al interactuar con el horno, descubre que la válvula del gas está apagada. 
5. Tras deducir dónde puede estar la válvula del gas, el/la jugador/a llega al garaje, cuya puerta abre con la llave maestra, e interacciona con la válvula del gas. Sin embargo, no puede abrirla porque no sabe.  
6. El/la jugador/a decide hablar con el nuevo NPC que se encuentra en el garaje. Tras hablar con él descubre que es mecánico, por lo que cancela la posesión de Henry y posee a Erick para volver a la válvula. Tras accionarla, el horno se enciende.  
7. El/la jugador/a acude al horno, pero todavía necesita los ingredientes, por lo que decide hablar con Henry y luego escucharlo, tras cancelar la posesión de Erick. De este modo obtiene la información acerca de la totalidad de ingredientes necesarios (huevos, harina, azúcar). 
8. Mientras que buscar los huevos y la harina es sencillo, ya que ambos están en la cocina, el/la jugador/a no logra encontrar el azúcar, por lo que tiene que continuar buscando por otras partes de la casa. 
9. Tras perder la posesión de Henry, escucha a Mary, quien le da una pista acerca de dónde puede estar el azúcar (en el trastero).  
10. El/la jugador/a acude al trastero, cuya puerta abre con la llave maestra previamente conseguida, y adquiere el azúcar. 
11. Tras recoger el último ingrediente, el/la jugador/a vuelve a la casa y pierde la posesión de Mary, por lo que necesita volver a poseer a Henry para interactuar con el horno una última vez y así terminar el puzle. 








### **Idea original**

**Objetivo:** 
Preparar el pastel de cumpleaños de Helen. Rachel había prometido hacerlo, pero no lo ha hecho.

**Tipo de puzle:**  
- Llave-cerradura  
- Búsqueda  
- Asociación emocional (calendario)

**Estructura:**  
- Abrir la puerta de la casa.
- Encontrar los ingredientes del pastel. 
- El horno no funciona hasta que se active la válvula de gas en el garaje (cerrado).  
- La llave maestra se encuentra ahora en un cajón cerrado en la oficina (planta baja).  
- Código: fecha de nacimiento de Helen, deducible por un dibujo infantil suyo marcado en el calendario del comedor.

**Ingredientes a buscar:**  
- Harina → despensa (cocina)  
- Huevos → frigorífico (cocina)  
- Azúcar → trastero (jardín exterior, misma llave del garaje)

**Receta del pastel (rota en dos partes):**  
- Parte 1 → cocina  
- Parte 2 → chaqueta de Rachel (habitación Rachel, primer piso)

**Posibles soluciones:**  
- Poseer al tío: accede al garaje y activa el gas; puede hornear si se le entregan los ingredientes.  
- Poseer al padre: puede hacer el pastel si se le llevan todos los ingredientes (refuerza narrativa futura).  
- Si se usa la receta de Rachel sin permiso → Rachel se encierra en su habitación, bloqueando el acceso a otra parte de la historia.

**Carga emocional:**  
Si Rachel se aísla, Helen se molesta, y se bloquea la posibilidad de descubrir que Rachel sufre bullying → +1 hacia Desenlace 2

![flow 1](https://github.com/user-attachments/assets/8b3750e2-95e9-4105-83ab-f47372866753)

**Pasos:**  
1. Poseer al niño travieso en el exterior del jardín, para abrir la puerta de entrada y dirigirse al comedor.  
2. Examinar el calendario para deducir la fecha de nacimiento de Helen (pista del código).  
3. Ir a la oficina (planta baja) y abrir el cajón cerrado usando el código deducido → obtener llave maestra.  
4. Usar la llave maestra para abrir el garaje.  
5. Activar la válvula de gas en el garaje (habilita el horno).  
6. Ir al jardín exterior y usar la misma llave del garaje para abrir el trastero → obtener el azúcar.  
7. Ir a la cocina y recoger la harina (despensa).  
8. Ir a la cocina y recoger los huevos (frigorífico).  
9. Ir a la cocina y recoger la parte 1 de la receta (cocina).  
10. Subir al primer piso y buscar en la habitación de Rachel → encontrar la parte 2 de la receta en su chaqueta.  
11. Combinar ambas partes de la receta.  
12. Usar los ingredientes y la receta para preparar el pastel en la cocina (ya con el horno funcionando).  
13. Esperar a que el horno haya terminado de hacer el pastel.

**Narrativa adicional:**  
*Al finalizar el puzle, Helen pequeña cogerá la llave maestra y la esconderá en un cofre con combinación de 4 dígitos, que solo sabrá su amiga y que le susurrará mientras conversan (narrativa).*
