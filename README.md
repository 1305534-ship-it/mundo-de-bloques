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
| Clic derecho | poner bloque |
| 1–0 / rueda | elegir casilla |
| Espacio | saltar / nadar (junto a la orilla sales del agua) |
| Ctrl | correr |
| Shift | agacharse (no te caes de los bordes) |
| E | inventario y fabricar |
| F | volar (modo creativo) |
| Esc | pausa |

## Qué tiene

- Modo supervivencia y modo creativo.
- Mundo generado con colinas, árboles, playas, agua y cuevas.
- Minerales: carbón, hierro, oro, diamante e infernita.
- Picos y espadas de madera, piedra, hierro, diamante e infernita.
- Inventario de 30 casillas y 28 recetas.
- El Inframundo, una dimensión de fuego a la que se llega con un portal.
- El Wyrm de Ceniza, un dragón jefe que se despierta con una Ofrenda de brasa en el Inframundo.
- Ciclo de día y noche, sombras, agua y lava animadas, y criaturas de noche.

## Multijugador

Pulsa **Multijugador**, escribe tu nombre y un código de mundo, y comparte ese código con tus amigos. Quien tenga el mismo código entra al mismo mundo.

- Fuera de claude.ai los navegadores se conectan directamente entre sí (WebRTC, con el servidor público de PeerJS para encontrarse).
- El primero en entrar hace de anfitrión. Si se va, otro jugador toma su lugar.
- En algunas redes muy cerradas (empresas, colegios) la conexión directa puede fallar.

## Limitaciones fuera de claude.ai

- La partida no se guarda entre visitas.
- Las construcciones de un jugador desaparecen del mundo compartido cuando ese jugador se va.
