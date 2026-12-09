# Calendario de Adviento para la Tefi — informe para continuar

Este informe sirve para seguir el proyecto en otro chat de Claude (por ejemplo, un chat temporal).
Pégalo completo al empezar y adjunta el archivo `index.html` del repositorio
(y las fotos de `fotos/` si vas a cambiar alguna).

## Qué es

Una página web (un solo archivo `index.html`) con un calendario de adviento de 24 puertas para
la Tefi (Stephanie). Cada puerta abre una carta con un mensaje, y algunas traen foto, vale o link.
Lo firma "tu nanito".

## Archivos

```
calendario-adviento/
├── index.html      ← toda la página (HTML + CSS + JS, sin dependencias)
├── fotos/
│   ├── dia1.jpg    ← foto de la carta del día 1
│   ├── dia2-1.jpg … dia2-6.jpg  ← fotos del memorice del día 2 (las 6 listas)
│   ├── dia3.jpg    ← foto de los dos (el beso) para el laberinto del día 3
│   ├── dia4.jpg    ← foto del rompecabezas del día 4 (recortada justo a 3:4 o 4:3)
│   ├── dia6.jpg    ← foto de los dos que sale del regalo del día 6
│   └── dia7.jpg    ← foto de ella (con flores y bufanda) que sale del cofre del día 7
└── INFORME.md      ← este informe
```

La página carga las fotos por ruta relativa (`fotos/dia1.jpg`), así que las fotos deben publicarse
junto al `index.html`.

`calendario-con-fotos.html` es una copia de `index.html` con todas las fotos metidas dentro del archivo:
funciona sola, sin la carpeta `fotos/`. Se edita siempre `index.html` y después se vuelve a generar esta copia.

## Diseño (ya aprobado, no cambiar sin que lo pida)

- **Paleta roja:** fondo rojo vino, rojo carmesí, rojo vivo, rosado suave, dorado y crema.
- **Letras:** Playfair Display (títulos en cursiva), Lora (texto de las cartas),
  Dancing Script (letra manuscrita: "Para mi Tefi <3", saludo, despedida, firma), Figtree (interfaz).
- **Encabezado:** "Para mi Tefi <3" · "24 días para Navidad" ·
  "Cada puertita guarda un pedacito de todo lo que siento por ti".
  Pie de página: "Te amo, hoy y todos los días".
- **Fondo animado:** nieve y corazoncitos rosados cayendo.
- **Grilla:** las puertas van dentro de una caja roja con costura dorada.
  - 4 puertas grandes de 2×2: los días **1, 2, 3 y 24**. Tienen que ser exactamente 4 para que
    la grilla cuadre sin huecos (6×6 en computador, 4×9 en tablet, 3×12 en celular).
  - Días 1 y 2 = su **cumplemes**. Día 3 = su **primer beso**: la tapa tiene labios rojos
    y por dentro labios dorados.
  - Las puertas **no** deben decir "cumplemes" ni "primer beso" por fuera (lo pidió explícitamente).
- **Puertas cerradas:** papeles de regalo (rayas rojas, crema con lunares, dorado con cinta,
  rosado con cinta). En las de cinta el número va en un círculo crema por encima de la cinta.
- **Puertas abiertas:** por dentro son rojas con borde dorado y un corazón dorado.
- **Carta:** formato de carta normal con diseño romántico: papel crema con esquinas rosadas,
  marco dorado doble, adornos ❦ y un sello de lacre rojo. Orden: fecha, foto polaroid (opcional),
  título (opcional), saludo, párrafos, vale (opcional), despedida y la firma "— tu nanito".

## Cómo se editan los contenidos

Todo lo personal está en el bloque `✏️ EDITA AQUÍ` del `<script>` en `index.html`:

```js
const PARA  = "Para mi Tefi <3";
const FIRMA = "— tu nanito";
const ANIO  = 2026;
const DIAS = [ /* un objeto por día, del 1 al 24 */ ];
```

Campos de cada día (todos opcionales menos `texto`):

| Campo       | Qué es                                                              |
|-------------|---------------------------------------------------------------------|
| `titulo`    | Título centrado. En una carta "normal" se omite.                    |
| `saludo`    | Primera línea en letra manuscrita, ej. "Hola, amorcito de mi vida:" |
| `texto`     | Cuerpo de la carta. Los párrafos se separan con una línea en blanco.|
| `despedida` | Cierre en letra manuscrita, ej. "Te amo, mi Tefifi"                 |
| `foto`      | `{ src: "fotos/diaN.jpg", pie: "texto bajo la polaroid" }`          |
| `vale`      | Cupón canjeable; usa `\n` para el salto de línea.                   |
| `link`      | `{ texto: "Escúchala aquí", url: "https://..." }`                   |
| `trivia`    | Trivia a pantalla completa: `{ titulo, insignia, preguntas: [{ p, ops: [4 textos], ok: índice 0-3, lindo }], errores: [...] }`. Al ganar muestra la insignia y una carta con `titulo` y `texto` del día. Se recuerda como ganada (clave `adviento-juegos`). |
| `laberinto` | Laberinto del día 3: `{ titulo, foto, ella, cara, zoom, caras, carta: { titulo, pie, texto, despedida } }`. La foto se corta por la mitad: `ella` dice en qué mitad sale ella (`"izquierda"` o `"derecha"`), `cara` la altura de las caras (0 arriba, 1 abajo), `zoom` cuánto se acerca a la cara, y `caras` (opcional) el centro exacto de cada cara, ej. `{ ella: [0.25, 0.4], yo: [0.75, 0.38] }`. Ella (su mitad, en un círculo con borde dorado) recorre un laberinto 8×8 nuevo cada vez, que se juega con las flechas o WASD en el computador y en el celular deslizando el dedo (avanza por el pasillo hasta el próximo cruce), tocando hacia dónde ir o con los botones de flechas. Va dejando una estela de corazoncitos y él la espera en la meta latiendo y con destellos. Al llegar, las dos mitades se juntan, cae confeti de corazones y se abre la `carta` como una carta navideña (borde de bastón de caramelo, acebo dorado, foto completa en polaroid). Después queda el botón "Leer mi carta". Si falta la foto, los avatares salen con una "T" y una "N". |
| `rompecabezas` | `{ src: "fotos/dia4.jpg" }`: la puerta abre a pantalla completa un rompecabezas de 12 piezas (3×4 si la foto es vertical, 4×3 si es horizontal). Se arrastra la pieza o se toca la pieza y luego la casilla; solo encaja en su lugar correcto (destello dorado y corazoncitos). Sin ayudas: el tablero empieza vacío (sin foto guía) y no hay botón de pista. Al terminar: foto completa con marco brillante, confeti y a los 2 s el botón "Leer nota del Día N 💌" que abre la carta con `texto`. Si falta la foto se usa un dibujo provisorio. |
| `regalo` | Regalo por capas a pantalla completa: `{ titulo, foto, pie, capas: [7 textos] }`. Una caja envuelta en 7 papeles (rojo con dorado, verde bosque, rosa con corazones, azul estrellado, crema con corazones, dorado, escocés). Cada capa se rompe con 3 toques (la caja rebota, suelta chispas doradas y se le marcan grietas); al romperse, el papel vuela en pedazos y la razón de esa capa queda en la tarjeta principal y en la lista "Lo que me gusta de ti". Al abrir la última capa salta la tapa con confeti, sale la foto en polaroid con brillo dorado y se despliega la carta navideña con `titulo`, `texto`, `vale` y `despedida` del día. Se recuerda en qué capa iba (clave `adviento-regalo`) y si ya lo abrió entero (`adviento-juegos`). Botón "Envolverlo otra vez" para repetirlo. |
| `candado` | Candado a pantalla completa: `{ titulo, sub, foto, pie, pistas: [{ p, clave }] }`. Arriba un cofre burdeos con bandas doradas cerrado con un candado dorado, y debajo un visor con todos los dígitos (`_ _ - _ _ - _ - …`). Cada pista es una tarjeta con su texto y una rueda por dígito (botones ▲ y ▼ del 0 al 9; también se puede deslizar el dedo sobre el número o usar las flechas y los números del teclado). El botón dorado fijo "Intentar abrir el cofre 🔓" revisa todo: si falla, el candado vibra y dice cuántas pistas lleva correctas (sin decir cuáles). Si acierta todo: se suelta el arco con un destello, el candado cae, se abre la tapa con rayos de luz, confeti de corazones y estrellas, sube la foto en polaroid con `pie` y se despliega la carta navideña con `titulo`, `texto` y `despedida` del día. Se recuerdan los números elegidos (clave `adviento-candado`) y si ya lo abrió (`adviento-juegos`). Botón "Cerrar el cofre otra vez" para repetirlo. |
| `juego`     | Memorice: `{ titulo: "...", fichas: [...] }` con 6 fichas = 6 parejas, siempre desordenadas al azar. Las fichas pueden ser emojis o fotos `{ src, pie, texto, pos }`; con fotos, al encontrar cada pareja la foto sale en grande y completa (sin recorte) con su pie y el texto de qué pasó ese día. Si el día tiene `vale`, aparece al ganar. Si falta una foto, se ve un recuadro rosado con el pie. |

Otros ajustes en el script:

- `BLOQUEAR_POR_FECHA` — **está en `true`**: cada puerta se abre solo desde su día
  (1 al 24 de diciembre de 2026, a las 00:00 con la hora del teléfono de ella). Las puertas
  futuras se ven con candado y "en N días". Para revisar todo, agregar `#preview` al final del link.
  Al tocar una puerta cerrada sale un aviso: "Esta puertita se abre el N de diciembre 🎁 · Faltan N días, ten paciencia mi amor ❤".
  Plan: él escribe cada día la carta del día siguiente (el 2 hace la del 3, y así).
- `grandes` — qué días son puertas grandes (deben ser 4).
- `orden` — en qué orden aparecen las puertas en la grilla.
- El navegador recuerda qué puertas ya se abrieron (localStorage, clave `adviento-abiertas`)
  y qué juegos ya se ganaron (clave `adviento-juegos`), para que el vale siga visible al reabrir la carta.

## Estado de los 24 días

| Día | Estado |
|-----|--------|
| 1   | ✅ **Listo.** Carta de cumplemes escrita por él, con la foto `fotos/dia1.jpg` (pie: "Una de mis fotos favoritas, cuando no éramos pololos jeje") y la despedida "Te amo, mi Tefifi". |
| 2   | ✅ **Listo.** Título "¡Feliz cumplemes otra vez!!!", saludo "Hola otra vez, mi amor:" y el texto de él (cumplemes el 1 y el 2, y la invitación al juego). Memorice de 6 fotos, todas listas: `dia2-1.jpg` "La primera foto que te saqué", `dia2-2.jpg` "La primera con tu consentimiento", `dia2-3.jpg` "Nuestra primera foto juntos" (Parque Araucano), `dia2-4.jpg` "Nuestro día en el museo", `dia2-5.jpg` "El día del curita", `dia2-6.jpg` "Cuando pedimos la hora" (unión civil). Cada pareja abre la foto en grande con su recuerdo; al ganar aparece el vale "Vale por una cita de cumplemes (tú eliges dónde)". |
| 3   | ✅ **Listo.** Laberinto "Llega hasta mí": ella recorre el laberinto hasta llegar a él. Al ganar se abre la carta navideña "Llegaste hasta mí" con la foto (pie "3 de junio"), su texto del primer beso ("La vez que probé el cielo…", Jardín Japonés, las flores ahogadas) y la despedida "Te amo". Título de la carta del día: "Encuéntrame" (el texto de introducción lo escribió Claude; se puede cambiar). Foto `fotos/dia3.jpg` (el beso): ella es la mitad izquierda, con `caras: { ella: [0.25, 0.34], yo: [0.71, 0.34] }` y `zoom: 1.05`. |
| 4   | ✅ **Listo.** Rompecabezas "Día 4 ✨" con `fotos/dia4.jpg` y la carta de los 4 meses ("…te amo, mi ratoncita…"). Foto: los dos con mascarillas en el sillón. |
| 5   | ✅ **Listo.** Trivia a pantalla completa "Día 5: ¿Qué tanto nos conocemos? ✨" (campo `trivia`): 5 preguntas, barra de 5 corazones, error = vibra en rojo con frase chistosa, acierto = dorado con corazones y pasa sola a los 1,2 s. Al ganar: confeti, insignia "🏆 Puntaje Perfecto: Polola Experta Tefi" y la carta. Pregunta 2: la correcta es A, "El 18 de mayo, en la Quinta Normal". Pregunta 3: la correcta es D, "Todas las anteriores y más". |
| 6   | ✅ **Listo.** Regalo por capas "Día 6: Abre tu regalo capa por capa 🎁✨" (campo `regalo`) con sus 7 razones (ojitos, humor, ceño y nariz, cuando se taima, admiración, la paz que le da, "me encantas tú completa"). Al final: foto `fotos/dia6.jpg` (selfie de los dos), carta "Para mi Stephanie" ("Gracias por ser tú misma conmigo…") y el cupón "Un cupón para que vayamos a comer sushito, jeje 🍣". El título de la carta y el pie de la foto ("Tú y yo ❤") los puso Claude; se pueden cambiar. |
| 7   | ✅ **Listo.** Candado "Día 7: El Candado de Nuestra Historia 🔐✨" (campo `candado`): 10 pistas, clave `182477812534` (18 primera salida · 24 primera vez que hablaron · 7 BTS · 7 Hokage · 8 mes en que empezaron a pololear · 1 día que le pidió pololeo · 2 día que dijo que sí · 5 hijos · 3 primer beso · 4 citas que se demoró en darle un beso). Al abrir: foto `fotos/dia7.jpg` con el pie "Me encantan tus ojitos cuando me miran" y la carta "BIEEEEEN, adivinaste la contraseña del candado…" con la despedida "TE AMOOOOOOOOO". El título de la carta, "Mi detective favorita", lo puso Claude; se puede cambiar. |
| 9   | ✅ **Listo.** Cartas deslizables "Día 9: ¿Quién es más probable que…? 🃏✨" (campo `cartas`): 15 preguntas, izquierda = Renato, derecha = Stephanie, botones, frases chistosas, resumen con marcador, confeti y carta con la foto `fotos/dia9.jpg`. Título "Para mi princesa", pie de foto y despedida "Te amo infinito" los puso Claude. |
| 10–24 | ⏳ Textos de ejemplo. Varios dicen "Escribe aquí…" y deben reemplazarse. |

La idea de las cartas: en cada una le dice **una razón por la que la ama** (así lo anuncia la carta del día 1).

Cuando él mande un día nuevo:
- Mantener sus palabras. Solo corregir tildes y errores de escritura, y separar en párrafos.
- Si trae foto, guardarla como `fotos/diaN.jpg` y agregar el campo `foto`.

## Pendientes

1. Escribir los días 8 al 24.
2. ~~Poner `BLOQUEAR_POR_FECHA = true`~~ ✅ hecho.
3. Publicarlo en algún lugar donde ella no lo vea antes de tiempo (ver abajo) y mandarle el link.

## Para que ella no lo vea antes de tiempo

Ella usa la misma cuenta de Claude, así que en esa cuenta podría encontrar:
- **Esta conversación** en el historial.
- **El artifact publicado** (`https://claude.ai/artifact/Ubh8AEwCBDKvichzqbrv7p`) en la galería de artifacts.

Pasos sugeridos:
1. Confirmar que el código y las fotos quedaron en el repositorio privado de GitHub.
2. Borrar el artifact y esta conversación del historial. El artifact se puede pedir que lo borre
   Claude antes de cerrar la sesión.
3. Seguir en un **chat temporal**, pegando este informe y adjuntando `index.html` y las fotos.
4. Para entregárselo, publicarlo recién el 1 de diciembre (o la noche anterior). Puede ser como
   artifact desde el chat temporal y compartir el link, o en un hosting estático como
   Netlify Drop o GitHub Pages. Ojo: GitHub Pages necesita repositorio público o un plan pago,
   y un repo público dejaría la foto y las cartas visibles para cualquiera.
