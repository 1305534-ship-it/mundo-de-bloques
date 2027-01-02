# Mundo de bloques

Juego sandbox de bloques en 3D, en primera o tercera persona, hecho con HTML y three.js. Todo el juego está en un solo archivo: `index.html`.

Es un juego original: nombre, texturas, criaturas, sonidos, música, letra, logo e interfaz son propios y están hechos con código.

La versión 3.0 trae 97 bloques nuevos para construir: tablones, losas y cercas de abedul, pino y ciruelo; escalones de pino, de ladrillo y de ladrillo de piedra; piedra lisa, granito, diorita y andesita (también pulidos); roca profunda picada, en ladrillos, en baldosas y pulida; muros de piedra que se unen entre sí; paneles de vidrio; 16 colores de lana, 8 de terracota y 8 alfombras; arena y arenisca roja, hielo compacto, musgo, podsol, micelio, helechos y cinco flores nuevas. Hay bloques que sirven para algo: el tonel guarda cosas como un cofre, el compostador convierte semillas y plantas en abono, el telar abre la mesa de fabricar, el yunque y la mesa de herrería abren el altar, y la mesa de cartografía abre el mapa. Las coordenadas ahora tienen el formato clásico (XYZ, bloque, hacia dónde miras con su eje, zona, día y hora), en letra blanca con sombra y sin fondo; con F3 dos veces sale todo: fps, chunk, giro, luz, modo y el bloque que miras. La niebla empieza más lejos, así que el paisaje se ve hasta el borde. Los mundos nuevos traen granito, diorita y andesita bajo tierra, arcilla bajo el agua poco honda, podsol y helechos en la taiga, musgo en el pantano, sandías en la sabana y aldeas con tonel, compostador, macetas, yunque y mesas de oficio. Los mundos que ya tenías conservan su terreno tal cual, y los bloques nuevos se pueden usar en todos.

La versión 2.9 cuida tus partidas en cada actualización: los mundos, la mochila, los cofres, tu posición y los mundos con amigos siguen igual al abrir una versión nueva. Antes de abrir un mundo con una versión nueva se guarda una copia, y en «Editar mundo» aparece «Volver a como estaba antes de actualizar» por si algo no te gusta. Si el navegador tarda en abrir el guardado, el menú lo dice y tus mundos aparecen solos en cuanto responde; lo que juegues mientras tanto también se guarda. Si el navegador corta la conexión con el guardado, el juego se vuelve a conectar solo. Además los bloques se ven con la luz clásica: cada cara tiene su brillo fijo (arriba la más clara, los costados más oscuros), sin bordes claros en las aristas, y hay dibujos nuevos para la grava, los minerales, el pasto y el corte de los troncos. Los dibujos siguen siendo propios.

La versión 2.8 le da a todo un estilo de píxeles clásico: los bloques, el agua, la lava y las grietas se dibujan en 16×16 con pocos tonos; los objetos y las herramientas tienen dibujos nítidos de 16×16 con contorno, y las criaturas y los personajes tienen un píxel de piel por cada 1/16 de bloque, igual que los bloques. Todos los dibujos son nuevos y propios.

La versión 2.7 trae música propia: cada mundo tiene su pieza, escrita nota por nota para este juego, y suena según dónde estés (el menú, el día, la noche, las cuevas, el Inframundo, el Confín y la pelea con el Wyrm).

La versión 2.6 te deja nadar de verdad: en el agua honda, con Ctrl o doble W, el cuerpo se acuesta y nadas rápido hacia donde miras, también bajo el agua. Además el juego tiene su propia letra de píxeles, «Bloques», hecha para que las coordenadas, los nombres de los lugares y los menús se lean nítidos en grande y en chico.

La versión 2.5 hace el mundo más hondo y más alto: va de la capa −64 a la 320. Abajo del todo hay piedra madre dispareja (entre −64 y −60), y bajo cero hay roca profunda, cuevas grandes con túneles, vetas de mineral, lagos de lava y minas profundas. El día y la noche duran 10 minutos cada uno, la cámara de tercera persona va más lejos y hay menos hierba y flores.

La versión 2.4 le puso sonido a todo y hace que el agua y la lava corran más despacio.

## Cómo jugar

Juega en línea: https://1305534-ship-it.github.io/mundo-de-bloques/

También puedes abrir `index.html` en un navegador.

| Tecla | Acción |
|---|---|
| W A S D | moverse |
| Ratón | mirar |
| Clic izquierdo | romper bloque / atacar |
| Clic del medio | tomar el bloque que miras (en supervivencia, si lo tienes en la mochila) |
| Clic derecho | poner bloque / usar mesa, horno, cofre, cama, puerta o altar / hablar con un aldeano / dar de comer a un animal |
| Clic derecho (mantener) | comer / tensar el arco (suelta para disparar) |
| Clic derecho con armadura | ponértela |
| 1–0 / rueda | elegir casilla |
| Espacio | saltar / subir en el agua (junto a la orilla sales del agua) |
| Ctrl o doble W | correr (gasta comida); en el agua honda, nadar acostado hacia donde miras |
| Shift | agacharse (no te caes de los bordes) / bajar en el agua |
| E o botón «Mochila» | mochila, armadura y fabricar |
| M | mapa (señala un punto para ver sus coordenadas) |
| F3 | mostrar las coordenadas, todos los datos o nada |
| Q | tirar un objeto (Ctrl + Q, todos) |
| T o Intro | chat y comandos (`/ayuda`) |
| F | volar (modo creativo) |
| V o F5 | cambiar la cámara: primera persona, tercera persona detrás, de frente |
| Esc | pausa |

En la mochila: clic para tomar o dejar un montón, clic derecho para la mitad o de uno en uno, Shift + clic para moverlo rápido.

En el celular aparecen controles táctiles: palanca para andar, arrastrar para mirar, tocar para usar o poner y mantener para romper.

## Coordenadas

Arriba a la izquierda, en letra blanca con sombra y sin fondo, sale:

```
XYZ: 120.500 / 64.000 / -40.500
Bloque: 120 64 -41
Mirando: norte (hacia -Z)
Bioma: Llanura
Día 3 · 14:20
```

Los tres números de XYZ dicen cuánto estás al este, a qué altura y cuánto al sur. El 0, 0 es el centro del mundo, y la primera vez apareces ahí o cerca. Hacia el oeste y hacia el norte los números son negativos. «Bloque» es el bloque donde tienes los pies y «Mirando» dice hacia dónde miras y hacia qué lado crecen o bajan los números.

Pulsa F3 para cambiar entre las coordenadas, todos los datos o nada. Con todos los datos se agregan la versión y los fps, el chunk donde estás, el giro de la cámara en grados, la luz del lugar, el modo y la dificultad, y el nombre y la posición del bloque que miras. En Opciones está lo mismo.

La altura va de −64 (piedra madre, abajo del todo) a 320 (lo más alto donde se puede construir). El mar está a la altura 20.

Son los mismos números en la pantalla, en el mapa, al morir (para volver por tus cosas) y en los comandos del chat:

| Comando | Qué hace |
|---|---|
| `/posicion` | dice dónde estás y dónde caíste la última vez |
| `/ir 120 -40` | te lleva a ese punto, sobre el suelo |
| `/ir 120 30 -40` | igual, a la altura 30 |
| `/ir ~10 ~` | 10 bloques al este de donde estás |

## Qué tiene

- Modo supervivencia y modo creativo.
- Mundo de más de un millón de bloques por lado: en la práctica no se acaba. Los chunks se generan y cargan poco a poco a tu alrededor mientras caminas. Tiene colinas, montañas, árboles, playas y océanos.
- De alto va de −64 a 320. Bajo tierra hay salones de cueva, túneles largos y bocas de cueva que se abren a la superficie. Más abajo de 0 la piedra se vuelve roca profunda, con sus propios minerales; cerca del fondo las cuevas se llenan de lava, y la piedra madre de abajo no es plana.
- Los minerales salen en vetas, cada uno a su profundidad: el carbón arriba, el hierro en medio, el oro y el diamante abajo.
- Ocho biomas: llanura, bosque, abedular, sabana, desierto, taiga nevada, pantano y valle de ciruelos. Llueve a ratos, y en la taiga nieva.
- Construcciones que salen siempre en el mismo sitio según la semilla:
  - Aldeas con casas, pozo, huertos, faroles y aldeanos con oficio que cambian objetos por ámbar.
  - Torres de saqueadores, vigiladas por arqueros y un capitán, con un cofre arriba.
  - Minas abandonadas con escalera, soportes, rieles, telarañas y cofres.
  - Minas profundas bajo cero: tres pisos de túneles unidos por un pozo con escalera, y una sala con un nido de criaturas y un cofre al fondo.
  - Ruinas con tesoro, algunas con un cuarto subterráneo.
  - Zigurats, oasis, faros con muelle, molinos con aspas que giran, criptas, posadas abandonadas, refugios de montaña, santuarios, barcos varados, hongos gigantes y campamentos con un mercader viajero.
  - En el Inframundo: acueductos de lava, forjas abandonadas, costillares gigantes y ruinas de ceniza.
  - En el Confín: observatorios, jardines colgantes, esqueletos de wyrm y balizas.
- Nidos de criaturas en los lugares peligrosos: sacan criaturas cuando te acercas y dan experiencia si los rompes.
- Arcos lunares en el Confín: vencido el Wyrm, llevan de la isla central a las islas lejanas.
- Bloques con forma: puertas, cercas, losas, escalones, escaleras de mano, faroles, muros, paneles de vidrio, alfombras y más.
- Bloques de construcción: piedra, piedra lisa, granito, diorita y andesita (y pulidos), roca profunda (picada, en ladrillos, en baldosas y pulida), ladrillos de piedra (musgosos, agrietados y cincelados), piedra negra y sus ladrillos, ladrillo ígneo rojo, arenisca normal, lisa, cortada y roja, tablones de roble, abedul, pino y ciruelo, terracota de 8 colores, lana de 16 colores, bloque de carbón, bloque de ámbar, hielo compacto y más.
- Bloques que sirven para algo: tonel (27 casillas, como un cofre), compostador (cada semilla o planta lo llena un poco; lleno, da abono), telar (abre la mesa de fabricar), yunque y mesa de herrería (abren el altar rúnico), mesa de cartografía (abre el mapa), caldero, maceta y sandía (se rompe en rodajas para comer).
- Agua y lava que corren: el agua avanza hasta 7 bloques por el piso, busca los bordes, cae y se seca si quitas el bloque donde nace. La lava hace lo mismo más despacio y llega a 3 bloques (7 en el Inframundo). Donde se tocan se forma piedra. La corriente arrastra al jugador, a las criaturas y a los objetos tirados, y se lleva flores y antorchas.
- Objetos con física: la arena y la grava caen; flores, antorchas, rieles, cactus y puertas se sueltan si les quitas el apoyo; las hojas se caen al cortar el árbol; los objetos tirados flotan, se juntan y se queman en la lava; las explosiones empujan lo que tengan cerca y bajo el agua no rompen bloques.
- Granja: ara con la azada, siembra, usa abono y cosecha trigo para hacer pan. Los animales se crían dándoles trigo (semillas para las gallinas) y los brotes se vuelven árboles.
- Hachas, palas y azadas, además de picos y espadas. Las herramientas y armaduras se gastan con el uso.
- Experiencia, niveles y un altar rúnico para reparar piezas o grabarles runas que las mejoran.
- 31 logros, mapa de los tres mundos (los lugares sin visitar salen con un signo de pregunta), cubos de agua y lava, barriles explosivos y tomos antiguos.
- Sonidos originales para todo, hechos con código y sin archivos de audio:
  - Cada animal y cada criatura tiene su voz: una para cuando está tranquilo, otra para cuando le duele y otra para cuando cae. Los aldeanos hablan en un idioma inventado.
  - Los pasos, los golpes y los bloques suenan según de qué están hechos: piedra, madera, tierra, pasto, hojas, grava, arena, nieve, vidrio, metal, lana y más.
  - Comer suena distinto con algo crujiente, algo blando o una sopa.
  - El sonido viene del lado donde pasa, se apaga con la distancia y se oye ahogado detrás de una pared o bajo el agua. En las cuevas hay eco.
  - De fondo se oyen pájaros, grillos, ranas, viento, lluvia, truenos, agua que corre, lava, fuego y el ambiente de cada mundo.
  - En Opciones hay un volumen para los sonidos, otro para el ambiente y otro para la música.
- Minerales: carbón, hierro, oro, diamante e infernita. Bajo cero salen carbón, hierro, oro y diamante en roca profunda, que es más dura de picar.
- Picos y espadas de madera, piedra, hierro, diamante e infernita.
- Arco (3 palos + 3 hilos) y flechas (1 piedra rota + 1 palo + 1 pluma = 4 flechas). Mantén clic derecho para tensar y suelta para disparar: cuanto más tensas, más lejos llega y más daño hace (hasta 6, o 9 en un golpe crítico). Las flechas caen con la gravedad, se clavan en los bloques y puedes recogerlas. Las plumas salen de las gallinas y los esqueletos también sueltan flechas.
- Daño y vida con valores clásicos: puño 1, espadas 4 / 5 / 6 / 7 / 8, picos 2 a 6. La espada se recarga en 0,6 s y un golpe mientras caes hace ×1,5. Tú tienes 20 de vida y el Wyrm 200.
- Antorchas (carbón + palo = 4): se ponen en el suelo o en paredes e iluminan de noche y en cuevas.
- Horno (8 piedra rota): clic derecho para abrirlo. Funde minerales en lingotes, arena en vidrio, piedra rota en piedra y troncos en carbón, y asa la carne. Cada objeto tarda 10 s; el carbón dura 80 s y la madera 15 s. Brilla mientras funciona.
- Vida en corazones, comida en muslos, armadura en escudos y aire en burbujas. Correr, saltar y curarte gasta comida. Con hambre no puedes correr y no te curas.
- Cofres (8 tablones): 27 casillas para guardar cosas. Si rompes el cofre, suelta todo lo que tenía.
- Camas (3 lana + 3 tablones): miden dos bloques. Al usarla guardas tu punto de reaparición; de noche duermes hasta la mañana, si no hay criaturas cerca. En el Inframundo no se puede dormir.
- Animales mansos: lanudos, cerdos, vacas y gallinas, además de conejos, ciervos, patos y otros según el bioma. En el Inframundo hay salamandras y en el Confín, polillas lunares.
- Criaturas hostiles, de noche en la superficie y a cualquier hora en las cuevas oscuras (las antorchas las alejan):
  - Sombras: 20 de vida, 3 de daño; se queman al sol.
  - Esqueletos: 20 de vida; disparan flechas de 3 de daño desde lejos y se queman al sol. Sueltan huesos y flechas.
  - Arañas: 16 de vida, 2 de daño, rápidas y saltan. De día solo atacan si las golpeas. Sueltan hilo (4 hilos = 1 lana).
  - Hinchones: hongos andantes que se inflan y revientan cerca de ti. Sueltan pólvora.
  - Braseros y candiles en el Inframundo, y vigías en el Confín (40 de vida, 7 de daño; solo atacan si los golpeas).
  - Escarabajos que cuidan los zigurats.
- Comida: manzanas (caen de las hojas) y carne de los animales. La carne se asa en el horno.
- Armaduras de cuero, hierro, diamante e infernita: casco, peto, grebas y botas. Reducen el daño de golpes, fuego y explosiones.
- Inventario de 30 casillas y 4 de armadura. En el inventario solo se hacen las recetas pequeñas (tablones, palos, antorchas, lana y la mesa de trabajo). Para herramientas, armaduras, hornos, cofres, camas y bloques, pon una **Mesa de trabajo** (4 tablones) y haz clic derecho en ella.
- El Inframundo, una dimensión de fuego. Al poner un Portal se construye un marco de ladrillo ígneo con el portal dentro; entra para viajar.
- El Confín, una tercera dimensión: islas de piedra pálida flotando en el vacío, con torres de roca oscura. Se llega con un Portal del Confín (2 infernita + 4 cristal de brasa + 2 diamantes); al ponerlo se construye con un marco de roca oscura. Si te caes al vacío, mueres.
- El Wyrm de Ceniza, un dragón jefe: te espera en el Confín y también se despierta con una Ofrenda de brasa en el Inframundo.
- Tercera persona con un personaje propio: un explorador con chaqueta de cuero, camisa mostaza, mochila y botas, pintado píxel a píxel. Los demás jugadores llevan la chaqueta de su color.
- Animaciones del personaje: balanceo de brazos y piernas al caminar, inclinación al correr, respiración en reposo, agacharse, brazos abiertos al saltar o caer, brazadas al nadar de pie, nado acostado con brazadas y patadas, gateo, golpe con el brazo, comer, tensar el arco y destello rojo al recibir daño. El cuerpo sigue a la cabeza con un poco de retraso.
- Nadar: en el agua honda, con Ctrl o doble W, te acuestas y nadas a 5,4 m/s hacia donde miras: mira abajo para bucear y arriba para volver a la superficie, donde flotas con los ojos fuera del agua. Al soltar W te pones de pie. Nadando cabes por túneles de un bloque de alto, y si sales a un hueco seco igual de bajo, sigues acostado y avanzas gateando hasta que haya lugar para pararte. Para salir del agua, nada hasta la orilla y pulsa Espacio. Nadar gasta un poco de comida, y bajo el agua se te acaba el aire.
- Letra propia, «Bloques»: una letra de píxeles con trazos de 2 píxeles, hecha para el juego, y una versión fina de 1 píxel, «Bloques fina», para las coordenadas. Se dibuja siempre en tamaños exactos (8, 16, 24, 32 o 40 píxeles), así que se ve nítida, sin borrones, en las coordenadas, los nombres de los lugares, los menús y los nombres de los jugadores. Tiene acentos, ñ, ¿ y ¡.
- En primera persona, el brazo lleva la manga de la chaqueta y la mano se mueve al cambiar de objeto.
- Ciclo de día y noche: el día dura 10 minutos y la noche otros 10. La niebla empieza cerca del borde de lo que ves y se espesa con la lluvia. Nubes de bloques en 3D, agua y lava animadas, sin sombras proyectadas para que vaya más fluido.
- Hierba alta y flores en manchas, sin tapar todo; robles y abedules con corteza y anillos detallados; el verde del pasto cambia según la zona. Las cuevas son más oscuras cuanto más hondas, con niebla oscura bajo tierra.
- Menú principal con el mundo de fondo y opciones de gráficos, distancia de visión, campo de visión y sensibilidad.

## Música

Toda la música es original, compuesta para este juego. No hay archivos de audio: las partituras están escritas en el código y cada instrumento (flauta, ocarina, arpa, guitarra pequeña, kalimba, marimba, copas de vidrio, cuerdas, coro, cuerno, contrabajo y tambores) se fabrica con código. Todas las piezas salen de un mismo motivo, «los escalones», que sube como quien apila bloques.

| Dónde | Pieza | Cómo suena |
|---|---|---|
| Menú principal | Portada | el tema principal, tranquilo |
| Superficie, de día | Escalones y Prado | flauta, ocarina, arpa y guitarra pequeña, en mayor |
| Superficie, de noche | Faroles | ocarina y kalimba, en menor |
| Cuevas y bajo cero | Vetas | marimba, kalimba y copas de vidrio, con eco de caverna |
| Inframundo | Brasas | cuernos, coro, tambores y yunque |
| El Confín | Islas | coro lejano y copas de vidrio, con eco de vacío |
| Pelea con el Wyrm | Wyrm | rápida, con cuerdas a saltos y tambores; se repite sin corte mientras dure la pelea |
| Al vencer al Wyrm | Triunfo | una fanfarria, una sola vez |

- Cada pieza dura entre minuto y medio y dos minutos y medio (la fanfarria, unos segundos), y la mayoría elige entre varias formas, así que no siempre suena igual. Entre pieza y pieza hay un rato de silencio.
- Si se hace de noche o entras a una cueva, la pieza que suena termina tranquila y la siguiente ya es la del lugar. Cambiar de mundo, volver al menú o empezar la pelea apaga la pieza en unos segundos.
- Las notas se fabrican en segundo plano antes de empezar cada pieza y solo se guardan las que esa pieza usa.
- El volumen se cambia en **Opciones → Música**; en 0 no suena nada.

## Multijugador

Pulsa **Jugar con amigos**, escribe tu nombre y un código de mundo, y comparte ese código con tus amigos. Quien tenga el mismo código entra al mismo mundo.

- Fuera de claude.ai los navegadores se conectan directamente entre sí (WebRTC, con el servidor público de PeerJS para encontrarse).
- El primero en entrar hace de anfitrión. Si se va, otro jugador toma su lugar.
- En algunas redes muy cerradas (empresas, colegios) la conexión directa puede fallar.

## Guardado

- Cada mundo se guarda solo en tu navegador mientras juegas y al salir: terreno cambiado, inventario, cofres, hornos, cama, hora y posición.
- En **Mis mundos** puedes crear varios mundos con nombre, semilla, modo y dificultad, y luego editarlos, exportarlos o borrarlos.
- En la pausa, **Guardar mundo** guarda al momento y te lo confirma, y **Descargar copia** baja el mundo entero en un archivo.
- Los mundos multijugador también se guardan en el navegador de cada jugador, con su mochila y los cofres. Al volver a entrar con el mismo código se juntan los cambios de todos, así que el mundo no se pierde aunque se vayan todos.
- **Continuar** abre el último mundo que jugaste, también si era con amigos. Con **Abrir sin amigos** entras a tu copia de un mundo compartido sin conexión, y lo que cambies se junta después.
- El agua y la lava que ya habías puesto en un mundo empiezan a correr cuando te acercas a ellas.
- Los mundos de versiones anteriores se abren igual que antes, con todo lo que construiste, y ahora bajan hasta −64: bajo cero tienen cuevas, roca profunda, vetas y minas profundas. Solo los de antes de la versión 2, y los compartidos de antes de la 2.2, siguen sin lo hondo. Los mundos nuevos tienen además cuevas que suben hasta la superficie.
- Los mundos de un jugador creados con la 2.0 o la 2.1 reciben las construcciones nuevas en las zonas que no tocaste. Los creados antes de la versión 2 conservan su terreno tal cual.
- En un mundo compartido todos usan la misma receta de terreno: manda la copia más antigua, para que todos vean lo mismo. Si alguien entra con la versión anterior del juego, a los demás les sale un aviso para que recargue la página.
- Los mundos compartidos de antes de la 2.2 se quedan como estaban. Las construcciones nuevas salen al usar un código nuevo.
- Los mundos creados antes de la 3.0, solos o con amigos, conservan su terreno bloque por bloque. Lo que la 3.0 agrega al terreno (granito, diorita, andesita, arcilla, podsol, musgo, flores nuevas y lo nuevo de las aldeas) sale en los mundos nuevos. Los bloques nuevos se pueden poner en cualquier mundo.
- En multijugador se comparten los bloques, los cofres, la hora y el chat. Las criaturas, los aldeanos y los hornos son de cada jugador.
- No hay cuentas ni contraseñas. Para seguir en otro aparato usa **Tu perfil → Guardar copia de todo** y carga ese archivo allí.
- Si borras los datos del navegador o juegas en una ventana privada, los mundos se pierden: exporta antes una copia.

## Archivos

- `index.html`: el juego.
- `three.min.js` (three.js r128) y `peerjs.min.js` (PeerJS 1.5.5): copias de las librerías, por si no cargan desde internet. Las dos tienen licencia MIT.
