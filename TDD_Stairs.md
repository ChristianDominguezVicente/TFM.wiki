# Stairs
Este script detectará si el Player entra en el **Trigger**, teletransportandolo a otro piso. Para poder teletransportar al Player, en primer lugar se desactivará el **CharacterController**, rotandolo para mire en la dirección correcta al teletransportarlo, volviendo a activar el **CharacterController**.

Si es un NPC poseído por el jugador, el cual pasa por el **Trigger**, se obtendrá tanto su **NavMeshAgent **como su **NPCPossessable**, desactivando el primero y en el segundo marcando la flag correspondiente a que ha usado las **Stairs**. Una vez se ha realizado el teletransporte se volvera ha activar el **NavMeshAgent**.

El script se encuentra en /Assets/Scripts.