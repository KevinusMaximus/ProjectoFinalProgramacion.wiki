• Genero. 
Es un videojuego de fantasía/rol, hack and slash dungeon crawler.

• Jugadores. Modalidad de juego: 
Hemos decidido mantener los 4 personajes principales del gauntlet original pero estos no contarán con puntos de armadura/de fuerza/de magia y de pelea, simplemente unos tendrán más puntos de vida,de daño, más velocidad de movimiento o más velocidad de disparo.El juego será para un solo jugador.

• Historia. Resumen de la historia del juego.
La principal inspiración de Gauntlet  sobre su historia es Dandy, un juego para ordenador de 1982. En Dandy unos guerreros recorren una serie de mazmorras, combatiendo monstruos y recogiendo tesoros en una ambientación mitológica, igual que ocurre en Gauntletsu historia es lo mismo guerreros que recorren mazmorras y consigue tesoros y demás..

• Bocetos.Como diseños de los personajes/mapas/efectos/enemigos y objetos utilizaremos los modelos y tilesets usados en la copia del juego hecha en html.

• Look and Feel. La cámara del juego será basada en la original (vista aérea (desde arriba)) la cual se moverá junto al jugador) las pistas de audio serán las mismas que en el juego copia hecho en html.

• Interfaz del Usuario.Se apuntará la forma en la que el jugador interactúa con el juego y con qué mecanismos contará para ello: estilos de interacción, metáforas de interacción, paradigma de interacción, etc.La interfaz del usuario estara distribuida de la siguiente manera a la parte derecha de la pantalla sin obstaculizar la visión del jugador estarán las características de los personajes y a la hora de jugar se irá modificando (puntos,vida,etc) del personaje que esté en juego en ese momento en juego, arriba de esos marcadores estará el high score más alto que se haya hecho y encima del high score estará el logo del juego y abajo de la pantalla del jugador estarán los controles del juego por si se le olvida.

• Objetivos: El objetivo es completar los 6 niveles diferentes que tenemos,con el mayor número de puntuación posible,eso sería el objetivo principal, el secundario(que es prácticamente otro principal) es el de sobrevivir hasta llegar al final del juego. 

• Reglas:El jugador puede hacer un total de 4 acciones,caminar,coger ítems,usar items,disparar, para caminar el jugador debe de apretar las flechas,cada una de ellas moverán al personaje hacia la dirección que apuntan,para disparar el jugador deberá de apretar la tecla de espacio,puede mantenerla para que el personaje dispare de forma infinita,aunque en este caso el jugador no se podrá mover,y para coger items solo debe de tocarlos y estos dependiendo del ítem se almacenará o no,los cofres de oro por ejemplo son sólo items que suman puntos,en cambio las llaves y pociones se almacenarán.
Para usar los ítem hay 2 maneras de usarlos,una apretando la tecla enter para usarlo(ejemplo las pociones)o solo habrá que tocar el lugar donde se debería de usar el item que hay almacenado,como puertas(las llaves)

• Características.

Objetos interactuables Características:

Llave:Para abrir puertas que necesitan llave.

Pociones:Para recuperar una cantidad concreta de vida.

Cofres:Para obtener más puntos.
Puertas:Estas servirán para bloquear el paso del jugador y solo podrán ser abiertas si el jugador se acerca a ellas y tiene una llave en su inventario.
Personajes Características:

Thor,The Warrior:
-Vida:980
-Velocidad:3
-Ataque Velocidad:3
Daño Ataque:3

Thyra,The Valkyrie:
-Vida:570
-Velocidad:3
-Ataque Velocidad:4
-Daño Ataque:3

Merlin,The Wizard:
-Vida:500
-Velocidad:2
-Ataque Velocidad:3
-Daño Ataque:5

Questor,The Elf:
-Vida:500
-Velocidad:5
-Ataque Velocidad:4
-Daño Ataque:2

• Gameplay. El gameplay del juego es muy sencillo,consiste en manejar tu personaje a través de los distintos niveles hasta llegar al ultimo.Para eso tenemos que mover a nuestro personaje por las distintas mazmorras,en las mazmorras hay enemigos que se dirigen directamente hacia el jugador para atacar,alguno de ellos disparara a la posición en la que está el jugador,los otros se acercaron para hacerle daño cuerpo a cuerpo,el jugador puede matar a estos enemigos o puede intentar evitarlos,cada uno de los personaje tiene unas características distintas,algunos son más rápidos,otros pegan mas etc.
Las balas del jugador pueden impactar con todo,así que si hay objetos o paredes delante de los enemigos no morirán,esto también se aplica a los enemigos,que no podrá disparar a través de ellas.Cada nivel termina cuando el jugador llega a la puerta de salida,esto lo lleva al siguiente nivel hasta que llegue al final donde simplemente ganará,por el camino hay distintos objetos con los que puedes interactuar,como oro,pociones y llaves,estos objetos se recogerán automáticamente al tocarlos y los podrás usar al utilizar el enter,el oro es el único que no podrás utilizar ya que son puntos que se suman a tu high score, las pociones sirven para curarte un número de puntos de vida, y las llaves se utilizan automáticamente a la hora de tocar una puerta(que se diferencian de las paredes porque tienen otro sprite).

• Enemigos Hemos decidido hacer un total de 3 enemigos:
El fantasma:Es un enemigo cuerpo a cuerpo que se dirige de forma constante al jugador,aunque sea un fantasma este no atraviesa paredes o puertas.
El diablo:Es muy similar a los fantasmas,la única diferencia es la apariencia, y que los diablos atacan de lejos con proyectiles,estos proyectiles pueden chocar con paredes y otros enemigos,pero no los matan
El troll:Es un enemigo cuerpo a cuerpo que se dirige de forma constante al jugador,este tiene las mismas características que el fantasma sol que es más resistente en el aspecto de recibir daño por parte del jugador y es un poco más lento que el fantasma .

• Diseño de niveles. 
En el juego el nivel de dificultad irá en aumento en base al nivel que estas cada vez será más complicado llegar a la salida, lo que también implica que tendrás que hacerlos a una velocidad en concreto si no quieres perder, porque recordemos que la vida baja constantemente conforme pasa el tiempo.
Habrá un total de 6 nvl que constaran de la siguiente manera

Nvl1:El primer nivel será un camino muy sencillo como en forma de z en el cual estarán los enemigos más flojos, habrá unos cuanto de ellos para que el jugador empiece a entender el juego y simplemente algunos tesoros para obtener puntos y al final del todo una salida

Nvl2:El segundo nivel sube la dificultad, para empezar el jugador irá por unos pasillos donde no habrá enemigos,al final de este pasillo había un grupo de habitaciones pequeñas que tendrán los enemigos de la sala anterior(los fantasmas) y los diablos,estos enemigos se distinguen de los fantasmas ya que estos atacan a distancia,cada una de estas salas tendrán estarán organizadas de manera vertical,así que para salir debes ir hacia arriba, en cada una de ellas hay un grupo de enemigos que varían entre los dos que he comentado,,al llegar a arriba del todo estara la salida para ir al siguiente nivel.

Nvl3:Será el primer nivel que meta la mecánica de abrir puertas en el cual en un pequeño laberinto no muy complicado al final abra una llave que necesitas para abrir un puerta del inicio que es donde estará la salida.

Nvl4:Esto es un nivel donde el jugador podrá recuperar vida,es una sala segura,la sala tiene forma de L,dentro de esta L solo hay items para recuperar vida y la salida,pero al lado de esta L hay unos pequeños cubos con los enemigos que tendremos,esto es una muestra de cómo se ven estos enemigos y de sus generadores,algo que se usará más adelante.

Nvl5:Es un nivel lleno de puertas que puedes abrir que llevan a un mismo punto donde hay muchos tesoros para aumentar tus puntos pero cuidado estará lleno de enemigos de todo tipo.

Nvl6:Esta es la última sala y la mas dificil,aqui es donde se utilizan los generadores que comentamos anteriormente,aquí se utilizaran los 3 tipos de enemigos que tenemos junto a sus generadores o “spawns”,al comenzar la sala habrá que coger una llave que lleva a una pequeña sala llena de fantasmas y su generador,habrá que matar a los fantasmas y al generador para poder coger la llave que hay en su interior,justo debajo hay otra sala igual pero con demonios,haremos lo mismo, y debajo de esta habrá una con ladrones,estos enemigos son de cuerpo a cuerpo pero resisten más daño a comparación de los otros dos, después de derrotar estas pequeñas salas,hay una mas grande con distintos generadores alrededor, para llegar al final habrá que matar a todos los monstruos y destruir los generadores hasta llegar a la salida y terminar el juego 

• Requisitos técnicos. 
MÍNIMO:
SO *: Windows Vista / Windows 10
Procesador: 2.4 GHz Dual Core
Memoria: 4 GB de RAM
Gráficos: 512 MB NVIDIA GeForce 9800 / ATI Radeon HD 2600 XT
DirectX: Versión 10
Red: Conexión de banda ancha a Internet
Almacenamiento: 15 MB de espacio disponible

RECOMENDADO:
SO *: Windows Vista / Windows 10
Procesador: 2.4 GHz Dual Core
Memoria: 4 GB de RAM
Gráficos: 1 GB NVIDIA 460 / AMD Radeon 5870
DirectX: Versión 10
Red: Conexión de banda ancha a Internet
Almacenamiento: 15 MB de espacio disponible

UML'S de estados:

![EstadosEnemigoDis](https://github.com/KevinusMaximus/ProjectoFinalProgramacion/assets/125077135/ea1a9371-84de-4b22-8f24-1654e4c1bc65)

![EstadosEnemigoFant](https://github.com/KevinusMaximus/ProjectoFinalProgramacion/assets/125077135/045482de-993a-490c-aa7e-2d5b9461071a)

![EstadosEnemigoOgro](https://github.com/KevinusMaximus/ProjectoFinalProgramacion/assets/125077135/cfe5f60f-fec9-41dd-bc3d-1a1d8609c874)

![EstadosGenerador](https://github.com/KevinusMaximus/ProjectoFinalProgramacion/assets/125077135/7770d64a-498b-4b77-8aca-7b97975baf34)

![EstadosPlayer](https://github.com/KevinusMaximus/ProjectoFinalProgramacion/assets/125077135/321cb73d-3047-4cab-bb2c-09d29a0962d8)

![EstadosEscenas](https://github.com/KevinusMaximus/ProjectoFinalProgramacion/assets/125077135/75d0e2e8-d026-470b-a724-61c50783365f)



