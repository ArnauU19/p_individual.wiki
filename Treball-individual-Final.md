Introducció:
El meu treball final té els 2 modes de joc i configuracions a opcions per modificar aquests 2, també té els estils apropiats pels menús.

Descripció del disseny del joc:
Quan dones a l'opció de jugar del menú, se t'obre un nou menú amb els 2 modes de joc, mode 1 i mode 2, quan li dones a un mode també li passes un bool a memeory.js, gràcies a aquest bool, s'activen i desactiven mètodes per cada mode. 

Descripció de les parts més rellevants de la implementació:
El mode 2, té 15 nivells de dificultat creixent, per poder augmentar aquesta dificultat, dificultat2 al codi, guardo en localstorage només la dificultat de la primera vegada que entren al joc. Quan surtin del mode 2, ja sigui per haver arribat al màxim o per haver perdut tots els punts, redefinim dificultat 2 amb la variable guardada inicial, com aquesta està en localstorage, també eliminem la variable de localstorage. He utilitzat un mètode similar per guardar els punts totals d'aquest mode. 

Conclusions i problemes trobats:
A causa de la implementació del mode 2, si sortim del joc d'alguna manera no donava pel mateix joc, és probable que hi aixin problemes a l'hora de carregar la dificultat inicial de la següent partida a aquest mode, o problemes amb els punts, ja que utilitza un sistema similar a la dificultat. 
He començat la puntuació, però per tema de temps no ho he pogut acabar. 

Les meves conclusions són, que qualsevol joc, per simple que pugui semblar, pot arribar a ser bastant complex.  
