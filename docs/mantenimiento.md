# Mantenimiento

## Comandos

```bash
npm install      # instalar dependencias
npm run dev      # servidor de desarrollo en http://localhost:4321
npm run build    # compila a dist/
npm run preview  # sirve dist/ como lo vería un visitante
```

Hay cosas que solo se pueden comprobar sobre `dist/`, no sobre el servidor de
desarrollo: las rutas con huella (`/_astro/…`), el caché y si una precarga de
verdad se aprovecha. Para eso está `npm run build && npm run preview`.

## Dependencias

| Paquete | Versión | Para qué |
|---|---|---|
| `astro` | 7.3 | El framework: compila a HTML estático. |
| `@astrojs/sitemap` | 3.7 | Genera `sitemap-index.xml` en cada compilación. |
| `gsap` | 3.15 | Animaciones (ScrollTrigger, SplitText). |
| `lenis` | 1.3 | Desplazamiento suave. |
| `three` | 0.182 | El objeto 3D del fondo. Es el paquete más pesado (unos 131 KB con gzip, 108 KB con Brotli) y por eso se carga aparte. |
| `@fontsource-variable/overpass` y `overpass-mono` | 5.3 | Las dos tipografías, servidas desde el propio sitio (no dependen de Google Fonts). |

Antes de subir una versión mayor de Astro o GSAP, compila y revisa el capítulo
del proceso: es lo que más depende de ScrollTrigger. Al subir Three.js, revisa
que el objeto siga apareciendo: los nombres de sus módulos de ejemplo
(`RoomEnvironment`) cambian de ruta cada tanto.

## Trampas conocidas

Cosas que ya nos mordieron una vez y conviene no repetir.

**El CSS de un componente no llega a sus hijos.** Astro le pone un ámbito al
CSS de cada `.astro`. Para darle estilo a un icono o a algo que viene de otro
componente hay que usar `:global(...)`. Si un icono aparece enorme, casi
siempre es esto.

**`backdrop-filter` recorta lo que esté fijo adentro.** El encabezado lleva
desenfoque, y eso lo convierte en el marco de referencia de cualquier elemento
`position: fixed` que esté dentro. Por eso el menú vive fuera del `<header>`.
Si lo mueves adentro, se recorta al alto de la barra.

**`hidden` no gana contra una clase.** El menú trae el atributo `hidden`, pero
`.menu { display: grid }` lo pisa: por eso existe la regla `.menu[hidden]`.

**Las tipografías van precargadas a mano.** El `<head>` lleva dos
`<link rel="preload">` con los dos subconjuntos latinos, el de texto y el mono,
importados desde el paquete para que Astro les ponga la misma huella que usa el
CSS. Si no coinciden exactamente, el navegador descarga cada fuente dos veces,
que es peor que no precargar nada: compruébalo sobre `dist/`, no en desarrollo
—ahí siempre se ven dos peticiones por culpa del caché del servidor—. Y si
cambias de tipografía, cambia también esos dos imports.

**Lo que entra al verse no existe para el tabulador.** `autoAlpha: 0` apaga la
visibilidad, y un elemento invisible queda fuera del recorrido de teclado. Eso
dejó el formulario entero, los cuatro botones de cotizar y la ficha de la obra
inalcanzables para quien navega con Tab: no hay forma de llegar, porque tabular
no desplaza la página hacia algo que no se puede enfocar. Por eso el primer Tab
revela de golpe todo lo que seguía esperando y desactiva los disparadores de
scroll de esos bloques —si no, al bajar volverían a ocultarse para reanimarse y
el foco se perdería—. **Si animas la entrada de algo que contenga un enlace, un
campo o un botón, entra en ese mismo mecanismo.**

**Un salto por ancla no cruza nada.** Los bloques `[data-sube]` entran al
cruzar el borde inferior de la pantalla. Cuando se llega directo a
`/#contacto` —desde el pie, desde la 404, desde un enlace compartido— la página
salta, y lo que ya quedaba dentro de la pantalla nunca cruza ese borde: se
quedaba invisible. El formulario entero desaparecía justo para quien venía a
escribir. Por eso, cuando el scroll se detiene, se revisa qué bloques deberían
estar revelados y no lo están, **con el mismo umbral del disparador (`top 88%`)
y solo sobre los que siguen ocultos**, para no adelantar ninguna entrada.

**El scroll suave no dispara eventos `scroll`.** Lenis mueve la página sin que
el navegador avise: conté los eventos durante una navegación entera por ancla y
salieron **cero**. Por eso esa revisión se engancha a los dos lados, al evento
nativo y al de Lenis. Si escribes algo que reaccione al scroll, no te fíes del
evento nativo: compruébalo contándolos.

**El enlace de saltar al contenido necesita que le muevan el foco.** `<main>` no
es enfocable, y el manejador de anclas hace `preventDefault`, así que el
navegador tampoco hace lo suyo: al pulsarlo, el foco se quedaba en el propio
enlace y el siguiente Tab volvía al encabezado. Ahora `irA` pone `tabindex="-1"`
en el destino y lleva el foco, pero **solo si quien navega venía con el teclado**
(`:focus-visible`): con el ratón, robar el foco no aporta nada.

**El movimiento reducido es más común de lo que parece.** Windows trae los
efectos de animación apagados en muchos equipos, así que hay visitantes reales
viendo la versión sin anclaje ni paralaje. Esa versión también tiene que verse
terminada: revísala cuando cambies algo grande
(ver [animaciones.md](animaciones.md)).

**Los anclajes y el scroll suave.** Los enlaces `#capitulo` los maneja el
script, que compensa los 76 px del encabezado. El valor está en la constante
`HEADER` de `app.ts`: si cambia la altura de la barra, cámbialo ahí también.

**El 3D no puede tapar el texto.** Cada objeto se dibuja dentro de su hueco
(`data-objeto`), y por eso en el celular el hueco baja debajo del texto en vez
de quedar encima. Si pones un bloque de texto nuevo sobre el lienzo, dale fondo:
las cajas (`.caja`) son placas opacas justamente por eso.

**Si dejas de dibujar, el lienzo no se borra.** WebGL conserva el último
fotograma: cuando ningún objeto está a la vista hay que llamar a
`renderer.clear()`, o las piezas se quedan flotando en el capítulo equivocado.

**Declarar variables después de usarlas.** El objeto 3D se quedó invisible una
tarde entera porque `medir()` leía una variable `let` declarada más abajo. El
`import()` se traga el error con su `.catch`, así que no se ve nada en consola:
si el 3D no aparece, ese `catch` es el primer sitio donde mirar.

**El servidor de desarrollo y el CSS con ámbito.** Al cambiar solo un color
dentro del `<style>` de un `.astro`, el recargado en caliente a veces sirve el
CSS viejo. Si una medición no cuadra con lo que dice el archivo, reinicia
`npm run dev` antes de salir a buscar el fantasma.

**Las imágenes mueven las medidas.** ScrollTrigger calcula posiciones al
cargar; por eso se llama `ScrollTrigger.refresh()` cuando termina cada imagen.
Si insertas contenido nuevo por JavaScript, llámalo tú.

**El servidor de desarrollo y el puerto 4321.** Si `npm run dev` no arranca,
casi siempre hay otro proceso ocupando el puerto. Ciérralo o usa
`npm run dev -- --port 4322`.

**Una ventana que no se está pintando congela las animaciones.** Si automatizas
el navegador y el panel está oculto o la ventana minimizada, la página sigue
diciendo `visibilityState: "visible"` pero no dibuja: medido, cero fotogramas en
800 ms. El reloj de GSAP va sobre `requestAnimationFrame`, así que ninguna
animación avanza, y las transiciones CSS se quedan clavadas en el valor inicial
de la interpolación: `getComputedStyle` devuelve un `oklab(...)` que no cambia
por mucho que esperes. Todo lo que dependa de movimiento da falso positivo ahí.
Para juzgar un color de estado, calcula el contraste desde los tokens en vez de
leerlo de la página; para lo demás, trae la ventana al frente.

**El árbol de accesibilidad que imprimen las herramientas no es el nombre
accesible.** Concatena el texto de los hijos sin aplicar las reglas de
`accname`. Comprobado con un control: dos `<span style="display:block">` pegados
salen como `ZORROLIEBRE`, cuando un lector de pantalla diría «ZORRO LIEBRE»,
porque un elemento de bloque aporta un separador. Los títulos del sitio reparten
sus líneas en `<span class="ln">` o con `<br>`, y en esa salida aparecen
pegados: **eso no prueba que se oigan mal**. Antes de «arreglar» espacios en un
título, hace falta un lector de pantalla de verdad.

## Antes de dar por bueno un cambio

1. `npm run build` sin errores.
2. Míralo en cuatro anchos: escritorio (1440), tableta/portátil (1100), celular
   (390) y celular pequeño (320). La mayoría de los problemas salen entre 860 y
   1100 px, donde cambian las rejillas, y por debajo de 430 px, donde los
   botones y las rejillas de dos columnas dejan de caber.
3. Consola del navegador sin errores.
4. Recorre la página entera de arriba abajo **y de vuelta hacia arriba**: el
   cronograma tiene que verse bien en los dos sentidos.
5. Si tocaste algo con movimiento, míralo también con movimiento reducido.
6. Si tocaste el formulario, el encabezado o el cronograma, míralo además con
   JavaScript desactivado: esas tres piezas tienen una versión propia para ese
   caso (ver [animaciones.md](animaciones.md)).

## Estado de accesibilidad

Revisado sobre la página compilada, en escritorio y en celular:

- Un solo `<h1>`, y los títulos bajan en orden sin saltarse niveles.
- Todas las imágenes con texto alternativo; las decorativas, marcadas como
  tales.
- Formulario con etiquetas asociadas, `autocomplete`, errores anunciados y foco
  que va al primer campo con problema.
- Enlaces y botones con nombre accesible; ningún enlace vacío ni ancla rota.
- Contraste suficiente en todos los textos.
- Todas las zonas para tocar llegan a 24 px (WCAG 2.5.8).
- Ningún ancho entre 320 y 2560 px produce desplazamiento horizontal ni recorta
  contenido (`npm run medir` limpio en las cinco páginas a 320, 360, 390, 414,
  600, 768, 900, 1024, 1100, 1280, 1440, 1920 y 2560). Si agregas un bloque, evita que un hijo de rejilla quede con
  `1fr` a secas: usa `minmax(0, 1fr)`, o el contenido más ancho impondrá el
  tamaño mínimo de toda la página.
- Enlace para saltar al contenido, visible al tabular.
- El menú es un diálogo de verdad: se anuncia como tal (`role="dialog"`,
  `aria-modal`), el foco da vueltas dentro mientras está abierto, el resto de la
  página queda `inert`, y al cerrarse con `Esc` o con el botón el foco vuelve a
  donde estaba. Si tocas el menú, comprueba las tres cosas: que el tabulador no
  se escape, que `main` y `footer` recuperen el foco al cerrar, y que un enlace
  del menú cierre y navegue.

Si agregas una sección, eso es lo que hay que sostener.
