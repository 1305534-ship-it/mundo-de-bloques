# Mundo de bloques

Juego sandbox de bloques en 3D en primera persona, hecho con HTML y three.js. Todo el juego está en un solo archivo: `index.html`.

## Cómo jugar

Juega en línea: https://1305534-ship-it.github.io/mundo-de-bloques/

También puedes abrir `index.html` en un navegador.

| Tecla | Acción |
|---|---|
| W A S D | moverse |
| Ratón | mirar |
| Clic izquierdo | romper bloque / atacar |
| Clic derecho | poner bloque / abrir un horno o un cofre / dormir en una cama |
| Clic derecho (mantener) | comer |
| Clic derecho con armadura | ponértela |
| 1–0 / rueda | elegir casilla |
| Espacio | saltar / nadar (junto a la orilla sales del agua) |
| Ctrl o doble W | correr (gasta comida) |
| Shift | agacharse (no te caes de los bordes) |
| E o botón «Inventario» | inventario, armadura y fabricar |
| F | volar (modo creativo) |
| Esc | pausa |

## Qué tiene

- Modo supervivencia y modo creativo.
- Mundo de 100 × 100 chunks (1600 × 1600 bloques) con colinas, montañas, árboles, playas, océanos y cuevas. Se carga alrededor del jugador mientras caminas.
- Minerales: carbón, hierro, oro, diamante e infernita.
- Picos y espadas de madera, piedra, hierro, diamante e infernita.
- Daño y vida con valores clásicos: puño 1, espadas 4 / 5 / 6 / 7 / 8, picos 2 a 6. La espada se recarga en 0,6 s y un golpe mientras caes hace ×1,5. Los lanudos tienen 10 de vida, las criaturas de noche 20, tú 20 y el Wyrm 200.
- Antorchas (carbón + palo = 4): se ponen en el suelo o en paredes e iluminan de noche y en cuevas.
- Horno (8 piedra rota): clic derecho para abrirlo. Funde minerales en lingotes, arena en vidrio, piedra rota en piedra y troncos en carbón, y asa la carne. Cada objeto tarda 10 s; el carbón dura 80 s y la madera 15 s. Brilla mientras funciona.
- Barra de comida: correr, saltar y curarte gasta comida. Con hambre no puedes correr y no te curas.
- Cofres (8 tablones): 27 casillas para guardar cosas. Si rompes el cofre, suelta todo lo que tenía.
- Camas (3 lana + 3 tablones): miden dos bloques. Al usarla guardas tu punto de reaparición; de noche duermes hasta la mañana, si no hay criaturas cerca. En el Inframundo no se puede dormir.
- Comida: manzanas (caen de las hojas) y carne de los lanudos (que también sueltan lana), animales mansos que pasean de día. La carne se asa con carbón.
- Armaduras de cuero, hierro, diamante e infernita: casco, peto, grebas y botas. Reducen el daño de golpes, fuego y explosiones.
- Inventario de 30 casillas, 4 casillas de armadura y más de 40 recetas.
- El Inframundo, una dimensión de fuego. Al poner un Portal se construye un marco de ladrillo ígneo con el portal dentro; entra para viajar.
- El Wyrm de Ceniza, un dragón jefe que se despierta con una Ofrenda de brasa en el Inframundo.
- Ciclo de día y noche, sombras, nubes de bloques en 3D, agua y lava animadas, y criaturas de noche.
- Hierba alta, flores, robles y abedules con corteza y anillos detallados; el verde del pasto cambia según la zona y las cuevas son oscuras.
- Menú principal con el mundo de fondo y opciones de gráficos, distancia de visión, campo de visión y sensibilidad.

## Multijugador

Pulsa **Multijugador**, escribe tu nombre y un código de mundo, y comparte ese código con tus amigos. Quien tenga el mismo código entra al mismo mundo.

- Fuera de claude.ai los navegadores se conectan directamente entre sí (WebRTC, con el servidor público de PeerJS para encontrarse).
- El primero en entrar hace de anfitrión. Si se va, otro jugador toma su lugar.
- En algunas redes muy cerradas (empresas, colegios) la conexión directa puede fallar.

## Limitaciones fuera de claude.ai

- La partida no se guarda entre visitas.
- Las construcciones de un jugador desaparecen del mundo compartido cuando ese jugador se va.

## Archivos

- `index.html`: el juego.
- `three.min.js` (three.js r128) y `peerjs.min.js` (PeerJS 1.5.5): copias de las librerías, por si no cargan desde internet. Las dos tienen licencia MIT.
