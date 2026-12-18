Resistencia y Recuperación
==========================

Salud
-----

La Salud representa la capacidad de un personaje para resistir daño físico y mantenerse activo en acción. Se calcula como:

   3 + VIGOR + Nivel Total

Si la Salud llega a 0 menos, el personaje está fuera de combate (noqueado, inconsciente, etc.) y puede morir si no recibe atención médica.

Compostura
----------

La Compostura representa la capacidad de un personaje para resistir daño mental o emocional, y mantenerse activo en acción. Se calcula como:

   3 + VOLUNTAD + Nivel Total

Si la Compostura llega a 0 menos, el personaje está deshabilitado (ido, en shock, completamente asustado, avergonzado, sin palabras, etc.).

Heridas
-------

Cuando un personaje recibe daño, el jugador que lo controla puede decidir si este se aplica a sus puntos de Salud, o si en vez de eso recibe una Herida (acorde a la cantidad de daño recibido, locación física y tipo de daño). 

Heridas por Locación
********************

Primero determina la locación del daño con 1d8:

.. csv-table::
   :header: "1d8", "Locación del Daño"

   "1-2", "Piernas"
   "3-4", "Brazos"
   "5-7", "Torso"
   "8", "Cabeza"
  
Luego consulta las siguientes tablas por locación y tipo de daño para determinar la Herida que recibe el personaje.

Piernas
~~~~~~~

.. csv-table::
   :header: "Daño", "Perforante", "Cortante", "Contundente", "Quemadura/Corrosivo"

   "1-2", "**Punción superficial en la pantorrilla** (-1 DES, riesgo de :ref:`Infección <infecciones>`)", "**Corte en la rodilla** (-1 DES, riesgo de :ref:`Infección <infecciones>`)", "**Hematoma en el muslo** (-1 VIG)", "**Ampollas localizadas** (-1 CAR)"
   "3-4", "**Punción muscular profunda** (-2 VIG, riesgo de :ref:`Infección <infecciones>`)", "**Isquiotibial seccionado** (-2 DES, Movimiento reducido a la mitad)", "**Esguince de tobillo** (-2 DES, no puede correr)", "**Quemadura muscular de 2.º grado** (-2 CAR)"
   "5-6", "**Proyectil alojado / Metralla incrustada** (-2 DES y riesgo de :ref:`Infección <infecciones>`)", "**Tendón de Aquiles seccionado** (-3 DES, Movimiento reducido a 1/4, :ref:`Desangrado <desangrado>`)", "**Rótula destrozada** (-3 DES, Movimiento reducido a 1/4)", "**Armadura/ropa fundida con la piel** (-2 CAR, recibe 1 de daño adicional si se retira con violencia)"
   "7-8", "**Arteria femoral seccionada** (:ref:`Desangrado grave <desangrado>`)", "**Pie amputado** (-3 DES, :ref:`Desangrado grave <desangrado>`, no puede mantenerse en pie sin apoyo, pérdida permanente)", "**Fractura abierta de tibia** (-3 DES, imposible caminar, requiere cirugía)", "**Necrosis hasta el hueso** (-2 VIG, alto riesgo de :ref:`Infección <infecciones>` letal o amputación)"
   "9+", "**Fémur destrozado** (imposible usar la pierna hasta recibir tratamiento y recuperarse)", "**Pierna cercenada** (-4 DES, :ref:`Desangrado masivo <desangrado>`)", "**Fémur pulverizado** (-3 VIG, imposible usar la pierna, cae derribado al instante, dolor insoportable)", "**Pierna incinerada** (extremidad inutilizada, pérdida permanente)"

Brazos
~~~~~~

.. csv-table::
   :header: "Daño", "Perforante", "Cortante", "Contundente", "Quemadura/Corrosivo"

   "1-2", "**Rozadura en el antebrazo** (-1 DES y riesgo de :ref:`Infección <infecciones>`)", "**Corte superficial en el antebrazo** (-1 DES y riesgo de :ref:`Infección <infecciones>`)", "**Contusión ósea dolorosa** (-1 INT)", "**Mano con ampollas** (-1 CAR y DES)"
   "3-4", "**Punción profunda en el bíceps** (-2 VIG y riesgo de :ref:`Infección <infecciones>`)", "**Dedo(s) cercenado(s)** (-2 DES para manipulación fina, suelta el objeto que sostiene)", "**Esguince de muñeca** (-2 DES y VIG)", "**Quemadura de 3er grado en la mano** (-2 DES, suelta el objeto que sostiene)"
   "5-6", "**Arteria braquial perforada** (-1 VOL, :ref:`Desangrado grave <desangrado>`)", "**Muñeca cortada (tendones o arteria seccionados)** (no puede agarrar objetos, :ref:`Desangrado <desangrado>`)", "**Hombro dislocado** (-2 VIG, brazo inutilizable hasta recolocarlo con una tirada exitosa de Medicina)", "**Manga derretida fundida con la carne** (-3 DES, recibe 1 de daño adicional si se retira con violencia)"
   "7-8", "**Articulación del codo destrozada** (brazo inutilizable, debe soltar cualquier objeto que sostenga)", "**Mano amputada** (-2 DES y VIG, pérdida permanente de la mano, :ref:`Desangrado grave <desangrado>`)", "**Radio/cúbito fracturado** (brazo inutilizable, el dolor insoportable provoca -2 a TODAS las acciones)", "**Muñón carbonizado** (-2 DES y VIG, pérdida permanente de la mano)"
   "9+", "**Hombro completamente atravesado** (brazo inmovilizado o paralizado, -3 VIG)", "**Brazo cercenado** (-3 VIG, :ref:`Desangrado masivo <desangrado>`)", "**Brazo aplastado** (extremidad destruida permanentemente, requiere amputación)", "**Brazo disuelto** (pérdida permanente del brazo, shock masivo)"

Torso
~~~~~

.. csv-table::
   :header: "Daño", "Perforante", "Cortante", "Contundente", "Quemadura/Corrosivo"
   
   "1-2", "**Punción superficial abdominal** (-1 VIG)", "**Corte abdominal superficial** (-1 VIG)", "**Sin aliento** (pierdes tu siguiente Acción, luego -1 DES)", "**Ampollas extendidas en el torso** (-1 DES, no puede llevar Armadura cómodamente)"
   "3-4", "**Proyectil / Metralla alojada en el abdomen** (-2 DES, riesgo de :ref:`Infección <infecciones>`)", "**Torso despellejado (costillas expuestas)** (-2 DES, :ref:`Desangrado <desangrado>`, riesgo de :ref:`Infección <infecciones>`)", "**Múltiples costillas rotas** (-2 VIG, recibir más daño causará también d4 pérdida de Compostura)", "**Armadura/ropa derretida fundida con la carne** (-2 DES, recibe 1 de daño adicional si se retira con violencia)"
   "5-6", "**Pulmón perforado** (-3 VIG, no puede correr, asfixia, :ref:`Desangrado <desangrado>`)", "**Diafragma cortado** (-3 DES, respiración dificultosa, no puede esprintar)", "**Pulmón colapsado** (-3 VIG, no puede hacer esfuerzos ni correr)", "**Quemaduras de 3.er grado en el pecho** (-3 VIG, alto riesgo de :ref:`Infección <infecciones>`)"
   "7-8", "**Estómago o intestino perforado** (-3 VIG y DES, :ref:`Desangrado grave <desangrado>`, :ref:`Infección <infecciones>` letal si no se trata)", "**Laceración abdominal profunda** (-2 VIG y DES, :ref:`Desangrado grave <desangrado>`)", "**Esternón aplastado** (-3 VIG, dolor insoportable con cada respiración)", "**Pulmones abrasados** (-2 VIG por humo/gases, ataques de tos, no puede correr)"
   "9+", "**Proyectil / Metralla alojada en la columna** (parálisis de cintura para abajo; requiere cirugía)", "**Vísceras expuestas** (-3 VIG y DES, :ref:`Desangrado grave <desangrado>`, debe usar 1 mano para sostenerlas físicamente dentro)", "**Bazo roto** (-3 DES, :ref:`Desangrado masivo <desangrado>`)", "**Costillas carbonizadas expuestas / Necrosis profunda** (-3 VIG, no puede usar ropa ni armadura, riesgo fatal de :ref:`Infección <infecciones>`)"

Cabeza
~~~~~~

.. csv-table::
   :header: "Daño", "Perforante", "Cortante", "Contundente", "Quemadura/Corrosivo"

   "1-2", "**Mejilla u oreja perforada** (-1 CAR y PER)", "**Corte en el cuero cabelludo** (-1 PER, sangra abundantemente hacia los ojos cegando temporalmente hasta limpiarse)", "**Hemorragia nasal y conmoción leve** (-1 INT y VOL)", "**Rostro con ampollas y cabello chamuscado** (-1 CAR)"
   "3-4", "**Cavidad sinusal perforada** (-2 PER y riesgo de :ref:`Infección <infecciones>`)", "**Laceración facial profunda** (-2 PER y CAR, cicatriz prominente, :ref:`Desangrado <desangrado>` y riesgo de :ref:`Infección <infecciones>`)", "**Mandíbula rota** (-1 INT, no puede hablar con claridad ni Inspirar)", "**Rasgos faciales derretidos** (-2 CAR, cicatrices horribles)"
   "5-6", "**Ojo y cuenca perforados** (pérdida permanente de un ojo, -2 PER, :ref:`Desangrado <desangrado>`)", "**Oreja o nariz cercenada** (-2 PER y CAR, desfiguración permanente, riesgo de :ref:`Infección <infecciones>` si no se trata)", "**Conmoción grave** (-2 INT y VOL, desorientación y náuseas)", "**Vías respiratorias abrasadas** (-2 VIG, requiere traqueotomía/tubos para respirar con seguridad)"
   "7-8", "**Objeto incrustado en el cráneo** (-3 INT, migrañas crónicas)", "**Cuerdas vocales seccionadas** (-2 CAR, mudez permanente, no puede hablar ni Inspirar, :ref:`Desangrado grave <desangrado>`)", "**Cráneo fracturado** (-3 INT y VIG, realiza un chequeo de VIG con dificultad 14 para evitar perder el conocimiento)", "**Córneas derretidas** (-4 PER, ceguera total, imposible realizar tareas que dependan de la vista)"
   "9+", "**Mandíbula y paladar atravesados** (incapaz de hablar o comer con normalidad, requiere dieta líquida, -3 CAR)", "**Rostro despellejado** (daño nervioso extenso, aspecto aterrador, -3 CAR)", "**Traumatismo craneoencefálico** (-3 INT y VOL, pérdida permanente de coordinación/memoria)", "**Cuero cabelludo carbonizado con hueso craneal expuesto** (-3 CAR y VIG, desfiguración y vulnerabilidad permanentes)"

.. _infecciones:

Infecciones
***********

Algunas heridas pueden infectarse si no se tratan adecuadamente. Si una herida pasa un día sin :ref:`Tratamiento Adecuado <tratando-heridas>`, el personaje debe tirar VIG con Dificultad 10 + [cantidad de heridas e infecciones que ya tiene]. Si falla, el personaje sufre una Infección. 

Sufriendo Infecciones
~~~~~~~~~~~~~~~~~~~~~

Una Infección causa -1 a la Salud máxima por día que pase sin **Tratamiento Adecuado**. Si sufre multiples Infecciones esta penalización es acumulativa.

* Si tu Salud máxima llega a la mitad de su valor convencional, sufres los síntomas de **fiebres y náuseas**, que te penalizan con -1 INT.
* Si tu Salud máxima llega a 1/4 de su valor convencional, sufres **gangrena** en la parte del cuerpo afectada, que te penaliza con -1 VIG.
* Si tu Salud máxima llega a 1, sufres **sepsis**, que te penaliza con -1 a TODAS las tiradas.
* Si tu Salud máxima llega a 0, has **muerto** por la infección.

Las infecciones también pueden curarse con el :ref:`tratamiento adecuado <tratando-infecciones>`.

.. _desangrado:

Desangrado
**********

Algunas heridas pueden causar desangrado. Hay tres tipos:

* **Desangrado leve**: El personaje pierde 1 punto de Salud por Round.
* **Desangrado grave**: El personaje pierde 2 puntos de Salud por Round.
* **Desangrado masivo**: El personaje pierde 3 puntos de Salud por Round.

Si se está fuera de Iniciativa, considera cada Round como ~1 minuto.

Si el personaje se está desangrando por múltiples heridas, la pérdida de Salud es acumulativa.

El desangramiento puede frenarse con :ref:`Tratamiento Adecuado <tratando-desangrado>`.

Descanso y Recuperación
-----------------------

**Descanso**: Cada personaje recupera 1 Punto de Salud y Compostura por hora (a menos que esté :ref:`hambriento/sediento <hambre-sed>`).

**Buen Descanso**: (en un lugar cómodo y seguro) -> recupera 2 Puntos de Salud y Compostura por hora (a menos que esté :ref:`hambriento/sediento <hambre-sed>`). 

.. _hambre-sed:

Hambre y Sed
************

al final de cada día, cada personaje pierde puntos de Salud y Compostura iguales a la cantidad de días que han pasado sin comer/beber. 

Tratamiento Adecuado de Heridas
*******************************

.. _tratando-infecciones:

Tratando Infecciones
~~~~~~~~~~~~~~~~~~~~

El personaje tratando la infección debe realizar una tirada de **INT contra una Dificultad de 12 + [Puntos de Salud Máxima perdidos del paciente con la infección]**, además de gastar una unidad de *desinfectantes* y *antibióticos* (si no tiene alguno de estos insumos, la dificultad sube +2 por cada faltante).

Con un éxito, se remueve esa infección. Si se falla pero se usaron antibióticos, ese día no se pierde puntos de Salud Máxima por infección.

Solo cuando todas las infecciones de un personaje han sido curadas, este comienza a recuperar 1 Punto de Salud Máxima por día, hasta llegar a su típico máximo.

.. _tratando-desangrado:

Tratando Desangrado
~~~~~~~~~~~~~~~~~~~

Un desangrado se puede "ralentizar" parcialmente, tapando la herida o apretándola: gasta una acción o sufre penalizadores por estar usando una mano para cubrir/apretar la herida, y reduces el desangrado en un nivel (masivo->grave->leve->nada) mientras lo estés haciendo. 

Para curar el desangrado de forma permanente, deberás:

* **Desangrado leve**: Usar vendas o un torniquete y pasar una tirada de INT con Dificultad 12.
* **Desangrado grave**: Usar aguja e hilo para realizar una sutura, y pasar una tirada de INT con Dificultad 14. 
* **Desangrado masivo**: Usar aguja e hilo para sutura, o incluso puede requerir cirugía si es sangrado interno o una arteria importante (a discresión del DJ), y pasar una tirada de INT con Dificultad 16. 

Utilizar los insumos y pasar el chequeo cura el desangrado definitivamente. Fallar el chequeo solo lo frena temporalmente; cualquier movimiento brusco o esfuerzo físico (cualquier acción que requiera un chequeo de VIG o DES) haría que la venda o sutura se salga y vuelva inmediatamente el desangrado con sus efectos. 

.. _tratando-heridas:

Tratando Otro Tipo de Heridas
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Para tratar cualquier otro tipo de heridas (por ejemplo, las de las tablas de Heridas de más arriba), el personaje debe gastar insumos médicos y someterse a un tratamiento (vendas, cirugía, descanso, recuperación en cama, toma periódica de medicamentos, etc). 

Típicamente no hace falta una tirada, pero sí se requerirá pasar cierto tiempo de descanso/recuperación dependiendo de la gravedad de la herida. Usa la siguiente tabla como guía, dependiendo del "nivel" de la herida (basado en el daño recibido):

.. csv-table::
   :header: "Nivel de la Herida (por daño)", "Tiempo de recuperación luego de recibir Tratamiento Adecuado"

   "1~2", "12 horas"
   "3~4", "48 horas"
   "5~6", "1 semana"
   "7~8", "1 mes"
   "9+", "3 meses"

Muerte Incierta
---------------

Cuando los puntos de Salud de un personaje caen a cero o menos, este cae inconsciente, y podría estar muerto.

El jugador que lo controla debe tirar un d20 dentro de un vaso o recipiente oscuro, sin ver el resultado, y dejarlo oculto (dado vuelta sobre la mesa). Cuando otro personaje vaya a chequear los signos vitales del caído, recién ahí se puede revelar el resultado del dado.

Si el **resultado + VIG - [puntos de Salud negativos del personaje]** es igual o mayor a 10, el personaje está vivo, y su Salud sube a 1 punto. Recuperará el conocimiento en breve. Si es menor a 10, el personaje está muerto.