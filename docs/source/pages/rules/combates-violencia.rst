Combates y Violencia
====================

Iniciativa
----------

Cada participante de un combate o situación tensa tira d20+DES (± Modificadores relevantes).

En cada round se actúa en órden de iniciativa de mayor a menor.

En su turno, un Personaje se puede mover hasta una distancia CERCANA y hacer una acción.

Velocidad
*********

Como agregado a las reglas de Iniciativa, esta mecánica permite a los personajes más veloces actuar más veces.

Con el resultado de la tirada de Iniciativa, por cada 5 puntos por encima del resultado de iniciativa del siguiente participante, ese personaje tiene una acción extra.

Armadura / Protección
---------------------

La Armadura representa el nivel de protección física que lleva un personaje. Cada punto de **Armadura** reduce en 1 el daño recibido por ataques físicos antes de aplicarlo a la **Salud** o determinar la gravedad de una **Herida**.

.. csv-table::
   :header: "Nombre", "Armadura", "Descripción"
   :widths: 25, 10, 65

   "**Ropa gruesa / Cuero**", "1", "Chaqueta de moto, campera de cuero o ropa de trabajo pesada. **Ocultable** y cotidiana. Sin penalizaciones."
   "**Chaleco antibalas ligero**", "2", "Chaleco blando (Kevlar) para usar bajo la ropa o prendas anticorte. **Evidente**. Sin penalizaciones."
   "**Chaleco táctico policial**", "3", "Chaleco medio con cobertura extendida, típico de fuerzas de seguridad y equipo antidisturbios. Visible y **llamativo**. **-1 DES** (o Desventaja en sigilo)."
   "**Blindaje pesado con placas**", "4", "Chaleco con placas rígidas (cerámica o acero), equipo militar/SWAT o traje antiexplosivos. Muy **voluminoso**: **-2 DES** y dificultades para correr o nadar."
   "**Escudo**", "+1", "Escudo antidisturbios o balístico ligero. **Ocupa una mano**."

.. _combate-silueta:

Silueta
-------

La "Silueta" es una simplificación de la sección visible y el tamaño del objetivo al cual atacar en Meleé o a Distancia. Cuanto más grande su silueta, más fácil será acertarle.

Por cada incremento de tamaño (persona > automóvil > camión > casa, etc), la dificultad se reduce en -1. Por cada decremento de tamaño (persona > niño > mascota > objeto maleable, etc) la dificultad se incrementa en +1.

.. csv-table::
   :widths: 70, 30
   :header: "Silueta", "Modificador a la Dificultad"

   "Rata / Objeto de mano", "+3"
   "Mascota / Mochila", "+2"
   "Niño / persona agachada", "+1"
   "**Persona adulta**", "**+0**"
   "Caballo / Motocicleta", "-1"
   "Automóvil / Carruaje", "-2"
   "Autobús / Camión", "-3"
   "Casa / Cabaña", "-4"

Combate Meleé / Cuerpo a Cuerpo
-------------------------------

Los ataques Cuerpo a Cuerpo se resuelven tirando **d20 + VIG contra una Dificultad base de 10 + [DES del defensor]** [#]_, modificada por la :ref:`Silueta <combate-silueta>` del objetivo, y el :ref:`Alcance <combate-alcance>` de las armas de los combatientes.

.. [#] Si el objetivo no puede esquivar o no puede percibir el ataque (distraído, ciego, inconsciente, etc), entonces no se suma el bonificador de +DES.

.. _combate-alcance:

Alcance
*******

Las armas meleé y ataques CaC pueden ser de *corto*, *medio* o *largo alcance*.

* Puñetazos, cuchillos, dagas: **corto alcance** (menos de 1 metro).
* Patadas, espadas, hachas, bates de béisbol, lanzas cortas: **medio alcance** (1 a 2 metros).
* Lanzas largas, alabardas, zwëihander: **largo alcance** (2 metros).

Por cada nivel de diferencia en alcance, el contrincante beneficiado gana +2. 

   Por ejemplo, si dos luchadores pelean con los puños, están igualados y no hay bonificadores de alcance. Pero si uno de ellos tiene un palo de medio alcance, entonces ese tiene un +2. Si un contrincante tiene un cuchillo y su enemigo tiene una lanza larga, entonces la diferencia de alcance es de 2 niveles, es decir el del cuchillo tiene un -4, o el de la lanza larga tiene un +4, depende quién tire y defienda en esa acción (el modificador de alcance se aplica solo una vez en cada acción, ya sea de ataque o defensa).

Armas Cuerpo a Cuerpo
*********************

.. csv-table:: 
   :widths: 25, 25, 25, 25
   :header: "Tipo de Arma", "Daño", "Alcance", "Especial"

   "Puñetazos",  "d3 contundente", "corto alcance", "Sin armas"
   "Patadas",  "d3 contundente", "medio alcance", "Sin armas"
   "Navaja", "d3 cortante/perforante", "corto alcance", "Una mano, ocultable"
   "Daga / Cuchillo", "d4 cortante/perforante", "corto alcance", "Una mano, ocultable"
   "Garrote", "d4 contundente", "corto alcance", "Una mano, ocultable"
   "Hacha de mano", "d6 cortante", "corto alcance", "Una mano, arrojable"
   "Espada corta", "d6 cortante/perforante", "medio alcance", "Una mano"
   "Martillo", "d6 contundente", "medio alcance", "Una mano"
   "Estoque", "d6 perforante", "medio alcance", "Una mano"
   "Espada larga", "d6 cortante/perforante", "medio alcance", "Una o Dos manos"
   "Lanza corta / Javalina", "d6 perforante", "medio alcance", "Arrojable"
   "Hacha", "d6 cortante", "medio alcance", "Una o Dos manos"
   "Mazo de guerra", "d8 contundente", "medio alcance", "Dos manos"
   "Gran Hacha", "d8 cortante", "medio alcance", "Dos manos"
   "Lanza larga", "d8 perforante", "largo alcance", "Dos manos"
   "Alabarda", "d10 cortante", "largo alcance", "Dos manos"
   "Zwëihander", "d10 cortante/perforante", "largo alcance", "Dos manos"

A Dos manos, o Dos Armas
************************

* Las armas que son a *"Una o Dos manos"* pueden usarse con una sola mano, pero si se usan *a Dos manos*, hacen +1 Daño.
* Usar dos armas de *Una mano* en cada mano te penaliza en -1 a -3 a tus tiradas de ataque, pero puedes usar el :ref:`alcance <combate-alcance>` más largo de las dos, y si impactas, tira el daño de ambas y te quedas con el más alto. 

.. csv-table:: Combate a dos armas 
   :header: "Alcance de ambas armas", "Penalizador al ataque"

   "*corto alcance* + *corto alcance*", "-1"
   "*corto alcance* + *medio alcance*", "-2"
   "*medio alcance* + *medio alcance*", "-3"

Presas y Agarres
****************

Iniciar una presa o agarre
~~~~~~~~~~~~~~~~~~~~~~~~~~

El atacante gasta su acción y realiza una tirada de **VIG** (o **DES** si utiliza una técnica o llave) contra una Dificultad de **10 + VIG o DES del objetivo** (lo que sea más alto en el defensor).

* El modificador de :ref:`Alcance <combate-alcance>` también aplica: intentar agarrar a alguien que empuña un arma de *medio* o *largo alcance* impone el penalizador normal de alcance (**-2** o **-4**) al que intenta agarrar.

Efectos de estar apresado
~~~~~~~~~~~~~~~~~~~~~~~~~

* El personaje agarrado **no puede moverse** por su cuenta.
* Sufre **Desventaja** en todas sus tiradas físicas que no sean para intentar soltarse o atacar con un arma de *corto alcance* (puños, cuchillo, daga, pistola a quemarropa).
* El atacante ocupa al menos una mano (o ambas si desea inmovilizar por completo al objetivo).

Opciones en turnos siguientes
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Mientras mantenga la presa, en su turno el atacante puede elegir realizar una de las siguientes acciones:

* **Apretar / Golpear:** Causa **d3** de daño contundente automático (o **d4** si el atacante tiene una ventaja clara, como un estrangulamiento).
* **Arrastrar:** Mueve al objetivo apresado junto consigo hasta una distancia **Cercana** (a criterio del DJ, puede requerir una tirada de **VIG** si el objetivo es mucho más pesado o se resiste activamente).
* **Derribar:** Tira al objetivo al suelo (queda en Desventaja para defenderse o levantarse).
* **Desarmar:** Le quita un arma que tenga en mano (mediante una tirada opuesta de **DES**).
* **Inmovilizar / Escudo humano:** Si lo sostiene con ambas manos, puede interponerlo ante ataques a distancia (**Cobertura Parcial** o **Completa** contra disparos).

Escapar de la presa
~~~~~~~~~~~~~~~~~~~

En su turno, el defensor puede gastar su acción para intentar zafarse con una tirada de **VIG** o **DES** contra una Dificultad de **10 + VIG del atacante** (si el atacante lo sujeta con ambas manos, la Dificultad aumenta en **+2**). Si tiene éxito, se libera y queda a distancia *Adyacente*.

Combate con Armas a Distancia
-----------------------------

Los ataques A Distancia se resuelven con una tirada de d20 + DES contra una Dificultad base de 10, modificada por la :ref:`Distancia <combate-distancia>`, :ref:`Silueta <combate-silueta>` y :ref:`Cobertura <combate-cobertura>` del objetivo.

.. _combate-distancia:

Distancia
*********

Cada arma a distancia tiene un **Alcance óptimo** (la categoría o rango de distancia en la que fue diseñada para operar). Si el objetivo se encuentra dentro del Alcance óptimo del arma, no hay penalización (**+0** a la Dificultad).

Por cada categoría de distancia de diferencia entre el objetivo y el Alcance óptimo del arma (tanto si está más cerca como más lejos), la Dificultad del disparo se incrementa en **+2**.

   Por ejemplo: un fusil de asalto con alcance óptimo **Mediana** / **Larga** dispara sin penalización en esas dos distancias, sufre **+2** a la Dificultad a *Corta* o *Extrema*, **+4** a *A quemarropa* y **+6** a *Adyacente*.

.. csv-table::
   :header: "Categoría", "Rango aprox.", "Notas"
   :widths: 18, 15, 67

   "**Adyacente**", "Contacto / < 1 m", "Distancia de cuerpo a cuerpo. Armas largas (fusiles, escopetas, etc.) sufren **Desventaja** adicional por incomodidad de maniobra."
   "**A quemarropa**", "1 – 2 m", "Distancia óptima para escopetas y armas cortas."
   "**Corta**", "3 – 10 m", "Distancia estándar de tiroteo urbano."
   "**Mediana**", "11 – 30 m", "—"
   "**Larga**", "31 – 100 m", "—"
   "**Extrema**", "100+ m", "Sin mira óptica, el tirador tiene **Desventaja**."

.. _combate-cobertura:

Cobertura
*********

Si alguien está a cubierto, la dificultad para acertarle se incrementa:

.. csv-table::
   :header: "Cobertura", "Modificador a la Dificultad"

   "Parcial (mitad del cuerpo visible)", "+2"
   "Completa (solo la cabeza u hombros visibles)", "+4"
   "Total (cuerpo completo detrás de cobertura)", "Imposible"

Armas a Distancia
*****************

.. csv-table::
   :header: "Arma", "Daño", "Tipo", "Alcance óptimo", "Munición", "Notas / Modos"
   :widths: 21, 7, 15, 13, 16, 28

   "**Arco / Ballesta**", "d6", "Perforante", "Mediana", "Carcaj (1 flecha/virote)", "Silenciosa. Recarga lenta (1 acción)."
   "**Pistola / Revólver (9mm, .38)**", "d6", "Perforante", "Corta", "Cargador (12–15) / Tambor (6)", "Ocultable. Modo **SS**."
   "**Pistola pesada (.44, .45)**", "d8", "Perforante", "Corta", "Cargador (7–8) / Tambor (6)", "Retroceso fuerte. Modo **SS**."
   "**Subfusil (MP5, Uzi)**", "d6", "Perforante", "Corta", "Cargador (30)", "Compacto. Modos **SS / BF / FA**."
   "**Escopeta**", "d8", "Perforante / Contundente", "A quemarropa", "Tubo / Cargador (6–8 cartuchos)", "**+2 al daño** en *Adyacente* o *A quemarropa*. Recarga lenta."
   "**Fusil de asalto (M4, AK)**", "d10", "Perforante", "Mediana / Larga", "Cargador (30)", "Ignora **1 de Armadura**. Modos **SS / BF / FA**."
   "**Rifle de francotirador**", "d12", "Perforante", "Larga / Extrema", "Cargador (5–10)", "Ignora **2 de Armadura**. Recarga lenta / Cerrojo."
   "**Ametralladora pesada**", "d12", "Perforante", "Larga", "Cinta / Caja (100)", "Ignora **2 de Armadura**. Requiere trípode o dos manos. Modos **BF / FA**."
   "**Ametralladora rotativa** (*Minigun*)", "2d8", "Perforante", "Mediana", "Cinta / Mochila (500+)", "Ignora **2 de Armadura**. Solo modo **FA** (gasta 10 balas por tiro). **-2 DES** al moverse con ella en mano. +2 al daño por cada Round consecutivo disparando."
   "**Lanzagranadas**", "2d6", "Quemadura / Contundente", "Mediana", "Tubo (1) / Tambor (6 granadas)", "Daño de **Área** (*Cercana*). Recarga lenta."
   "**Lanzamisiles / RPG**", "3d8", "Quemadura / Perforante", "Larga", "Monotiro (1 cohete)", "Ignora **4 de Armadura**. Daño de **Área** (*Mediana*). Un solo tiro por carga."

Disparos en Ráfaga/Automático
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

La mayoría de armas de fuego disparan de a un proyectil a la vez ("Single-Shot", o "SS"). Hay armas automáticas que pueden ser disparadas en Ráfaga ("Burst-Fire", o "BF") o en modo Automático ("Full-Auto", o "FA"). Cuando un personaje dispare en su turno, su jugador simplemente debe declarar en qué modo de fuego lo hará, gastando el mínimo de balas requeridas y ganando los beneficios correspondientes.

.. csv-table::
   :header: "Modo de Disparo", "Mínimo de balas a gastar", "Efecto"

   "Normal (SS)", "1", "ataque y daño normales."
   "Ráfaga (BF)", "3", "+1 a la tirada de ataque + tira el daño con Ventaja."
   "Automático (FA)", "6", "+2 a la tirada de ataque + tira el daño dos veces."

Apuntar
~~~~~~~

Un personaje puede optar por apuntar con cuidado para tirar +PER en vez de hacerlo con +DES y su memoria muscular.

* Si un personaje gasta su movimiento gratuito durante ese turno para apuntar, gana +1 a la tirada de disparo.
* Si un personaje pasa todo su turno apuntando, gana +2 a la tirada de disparo en el próximo Round (acumulativo con el anterior).

Fuego de cobertura
~~~~~~~~~~~~~~~~~~

Un personaje puede gastar su acción para disparar hacia la posición o cobertura de un enemigo (o una zona específica), obligándolo a mantener la cabeza gacha. Puede gastar cualquier cantidad de balas de su cargador actual.

   **Dificultad del chequeo:** La base es **12** [#]_, y se le suma un bonificador según el modo de fuego empleado:

   * **Normal (SS):** +0 (Dificultad 12)
   * **Ráfaga (BF):** +2 (Dificultad 14)
   * **Automático (FA):** +4 (Dificultad 16)

.. [#] *(A criterio del DJ, si el tirador utiliza una ametralladora pesada o rotativa, puede sumar un +2 adicional a la Dificultad.)*

Mientras dure el fuego de cobertura (hasta el próximo turno del tirador), cualquier personaje en la zona afectada que quiera salir de su cobertura o asomarse para actuar debe realizar una tirada de **VOL** contra esa Dificultad:

* **Si tiene éxito:** Logra superar el miedo y puede salir de cobertura (o asomarse).
* **Si falla:** Queda **suprimido** y no puede salir de cobertura en su turno. Sin embargo, si el jugador decide forzar la acción de todas formas, puede hacerlo pagando el precio de perder **d2 puntos de Compostura**.

Exponerse al fuego 
^^^^^^^^^^^^^^^^^^

Cualquier personaje que salga de cobertura o se asome mientras está bajo fuego de cobertura (haya pasado la tirada de **VOL** o haya pagado la Compostura) debe realizar una tirada de **DES** contra la misma Dificultad. Si falla, **recibe el daño** del arma como si hubiera sido impactado normalmente.

Además, cualquier personaje que actúe dentro del área cubierta por la balacera recibe **Desventaja** a todas sus tiradas.

Explosivos
**********

Los explosivos afectan a **todo lo que se encuentre dentro de su radio de efecto**, sin importar la cobertura parcial. Solo una **Cobertura Total** (detrás de un muro sólido, en una trinchera o en otra habitación) bloquea el daño o lo reduce a la mitad a criterio del DJ.

Si un explosivo tarda un instante en detonar (como una granada arrojada), los objetivos dentro del área pueden intentar una tirada de **DES** (Dificultad 15) para tirarse cuerpo a tierra y **reducir el daño a la mitad**.

Explosivos Arrojadizos
~~~~~~~~~~~~~~~~~~~~~~

Se lanzan a mano (alcance óptimo típico: *Corta*). El personaje tira **d20 + DES** contra la **Dificultad por Distancia**. Si falla, el explosivo se desvía una distancia *Cercana* en una dirección aleatoria (`1d8`).

.. csv-table::
   :header: "Explosivo", "Daño", "Tipo", "Radio de efecto", "Notas / Efecto"
   :widths: 22, 10, 16, 15, 37

   "**Granada de mano (fragmentación)**", "2d6", "Perforante", "A quemarropa", "Metralla clásica."
   "**Granada de concusión**", "d6", "Contundente", "A quemarropa", "Los afectados deben pasar una tirada de **VIG** (Dif. 12) o sufrir  Desventaja por d4 turnos."
   "**Granada aturdidora** (*Flashbang*)", "—", "—", "A quemarropa", "Ciega y ensordece por d4 turnos (**Desventaja** en todas las acciones) a quienes estén en el radio."
   "**Granada de humo**", "—", "—", "A quemarropa", "Crea una nube densa que otorga **Cobertura Total** visual durante d4 turnos (o unos minutos)."
   "**Lata de gas lacrimógeno**", "—", "—", "A quemarropa", "Quienes fallen una tirada de **VIG** (Dif. 12) sufren **Desventaja** en sus acciones por tos y lagrimeo."
   "**Granada de fósforo blanco**", "2d6", "Quemadura", "Corta", "Incendiaria. Además crea el efecto de una **Granada de humo**."
   "**Cóctel Molotov**", "d6", "Quemadura", "A quemarropa", "Incendiario, improvisado. Prende fuego la zona (1 punto de daño extra por turno hasta apagarse)."
   "**Bomba de caño / de clavos**", "d6", "Perforante", "A quemarropa", "Improvisada. Sufre **-2** a la tirada de lanzamiento por ser inestable."


Explosivos de Colocación / Demolición
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Requieren colocación, armado o detonador (temporizador, cable o control remoto). El personaje tira **d20 + INT** contra una Dificultad definida por la situación (10 para una colocación simple, 15 para demolición precisa o trampa camuflada).

.. csv-table::
   :header: "Explosivo", "Daño", "Tipo", "Radio de efecto", "Notas / Efecto"
   :widths: 22, 10, 16, 15, 37

   "**Carga de termita**", "2d8", "Quemadura", "Adyacente", "Incendiaria. Ignora toda la **Armadura**; ideal para fundir metal, candados o cerraduras."
   "**Carga de brecha** (*Breaching*)", "2d6", "Contundente", "Adyacente", "Direccional: hace todo el daño a la puerta o pared donde se coloca; quienes estén detrás sufren solo d4."
   "**Explosivo plástico C4**", "3d6", "Contundente / Quemadura", "Corta", "Ignora **2 de Armadura**. Fácil de moldear y detonar a distancia."
   "**Carga de demolición (bolsa)**", "3d8", "Contundente / Quemadura", "Corta", "Ignora **2 de Armadura**. Pensada para estructuras pequeñas y vehículos."
   "**Mina terrestre** (*Claymore*)", "2d6", "Perforante", "A quemarropa", "Activada por presión, cable o control remoto. La *Claymore* es direccional (cono frontal)."
   "**Carga de dinamita**", "4d6", "Contundente / Quemadura", "Mediana", "Ignora **2 de Armadura**. Clásica de minería y demolición."
   "**Carga hueca** (*Shaped Charge*)", "4d8", "Perforante / Quemadura", "Corta", "Direccional. Ignora **3 de Armadura**. Hace el doble de daño a estructuras y vehículos blindados."
   "**Carga pesada** (*barril ANFO*)", "4d10", "Contundente / Quemadura", "Larga", "Requiere bastante tiempo y preparación. Puede derrumbar un edificio mediano si se coloca en soportes."
   "**Coche bomba** (*sedán*)", "3d10", "Perforante / Quemadura", "Larga", "Metralla masiva. Hasta distancia *Mediana*, la cobertura cuenta un nivel por debajo por vidrios y restos."
   "**Camión bomba** (*carga pesada*)", "4d10", "Contundente / Quemadura", "Extrema", "Arrasa una cuadra entera. Cualquiera cerca sin **Cobertura Total** queda aniquilado."
   "**Bomba aérea** (*JDAM 500 lb*)", "4d12", "Contundente / Quemadura", "Larga", "Requiere designador de blanco o vehículo aéreo para desplegarse."
   "**Bomba antibúnker** (*Bunker Buster*)", "6d12", "Perforante / Quemadura", "Corta", "Penetra la estructura antes de detonar: ignora toda la **Cobertura** y **Armadura** interna."
   "**Bomba sucia** (*radiológica*)", "10d20", "Quemadura / Contundente", "Mediana", "Esparce material radiactivo hasta distancia *Extrema* a favor del viento. Sin traje de protección: **-2 a todo** y **-1 a la Salud Máxima** por día hasta recibir tratamiento."
   "**Bomba nuclear táctica** (*Maletín*)", "Destrucción total", "Quemadura / Radiación", "Mapa entero", "Incendiaria. Arrasa la zona al instante, ciega a cualquiera que mire el destello sin protección y deja una zona letal de lluvia radiactiva."


Combate con Miniaturas
----------------------

Reglas adicionales para adaptar el combate a una grilla cuadriculada o hexagonal con miniaturas estándar de 28mm.

Unidades de medida, Escalas y Grillas
*************************************

Para jugar con miniaturas sobre una grilla (cuadrada o hexagonal), cada **casillero** equivale a **1,5 metros** (o 5 pies en el sistema imperial).

La equivalencia con las categorías de distancia de combate es la siguiente:

.. csv-table::
   :header: "Categoría", "Metros", "Casilleros (1,5 m)"
   :widths: 30, 35, 35

   "**Adyacente**", "< 1 m (contacto)", "Casillero contiguo (1)"
   "**A quemarropa / Cercana**", "1 – 2 m", "1 a 2 casilleros"
   "**Corta / Mediana**", "3 – 10 m", "2 a 6 casilleros"
   "**Larga**", "31 – 100 m", "20+ casilleros"
   "**Extrema**", "100+ m", "66+ casilleros"

Movimiento
~~~~~~~~~~

En su turno, un personaje puede:

* **Moverse gratis** hasta una distancia **Cercana** (**2 casilleros** / 3 m) y realizar su acción.
* **Gastar su acción para moverse** (correr/esprintar), lo que le permite desplazarse hasta **3 + DES** casilleros adicionales (mínimo 1).

Mecánicas Especiales
********************

* **Flanqueo:** Si dos o más aliados se encuentran en casilleros opuestos (o rodeando) a un mismo enemigo en distancia *Adyacente*, ambos obtienen **Ventaja** en sus tiradas de ataque cuerpo a cuerpo contra él.
* **Barrida (Derribo):** El atacante gasta su acción para intentar tirar al suelo a un enemigo *Adyacente* con una tirada de **VIG** contra **10 + VIG o DES del objetivo** (lo que sea más alto). Si tiene éxito, el enemigo cae derribado (sufre **Desventaja** en sus ataques y defensa cuerpo a cuerpo, y debe gastar su movimiento para levantarse).
* **Empuje:** El atacante gasta su acción para empujar a un objetivo *Adyacente* con una tirada opuesta de **VIG**. Si tiene éxito, lo desplaza una cantidad de casilleros  en dirección contraria iguales a su VIG (mínimo 1). Los multiplicadores por Crítico afectan esta distancia. Si lo empuja contra un obstáculo, le hace 1 de Daño contundente por cada casillero recorrido.
