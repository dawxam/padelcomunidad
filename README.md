# PádelComunidad 2.0 · Plantilla de partida

Proyecto integrador de **Diseño de Interfaces Web (0615) · 2.º DAW**.
Todo el alumnado parte de esta plantilla, use o no Figma.

## Puesta en marcha (2 minutos)

Requisitos: **Node.js 12.22 o superior** y **VS Code**. Compruébalo con `node -v` y `npm -v`.

Las dependencias (Sass y Stylelint) ya vienen dentro de la carpeta `node_modules`: **no hace falta ejecutar `npm install`** ni tener conexión a internet.

```bash
npm run dev        # compila scss/ → css/estilos.css y vigila cambios
```

Abre `guia.html` con **Live Preview** (clic derecho → *Show Preview*) o con tu navegador.
Al abrir la carpeta, VS Code te propondrá las extensiones recomendadas: acéptalas.

| Script | Qué hace |
| --- | --- |
| `npm run dev` | Compila en modo vigilancia mientras trabajas |
| `npm run build` | Compila una vez |
| `npm run lint` | Revisa el SCSS con las reglas del proyecto |
| `npm run check` | `build` + `lint`. **Debe terminar sin errores antes de cada commit** |

## Estructura

```text
scss/
├── main.scss          Hoja maestra: solo @use, en orden
├── _capas.scss        Orden de la cascada con @layer
├── abstracts/         No genera CSS: tokens, funciones, mixins, verificador de contraste
│   └── _tokens.scss   ← ÚNICA fuente de verdad del diseño. Empiezas aquí.
├── tokens/            Convierte los tokens Sass en Custom Properties (:root) y gestiona el tema
├── base/              Reset y estilos de etiquetas HTML (sin clases)
├── layout/            Estructura de página (contenedor, rejillas)
├── components/        Bloques BEM: botón (resuelto), turno (por hacer), guía
└── utilities/         Clases de utilidad; única capa donde se permite !important
css/estilos.css        Hoja compilada: la única que enlazan los HTML. No la edites a mano.
guia.html              Guía de estilo viva
docs/                  Ficha de caso, decisiones de diseño, registro de licencias
```

## Reglas que comprueba la plantilla

- **Contraste**: Sass detiene la compilación si un par de `$pares-contraste` no llega al mínimo, en tema claro u oscuro.
- **Stylelint**: hexadecimales solo en `_tokens.scss`, especificidad máxima (0,2,0), nada de IDs ni `!important`, BEM, anidado ≤ 3, prohibido `@import`.

## Ruta A · Vengo de Figma

1. En Figma, abre el panel de **Variables** (*Local variables*).
2. Copia cada color a `$primitivos` y cada alias a `$tema` en `scss/abstracts/_tokens.scss`.
3. Copia tamaños de texto, espaciados y radios **en px**: la plantilla los convierte a rem.
4. No copies código de plugins de Figma: genera posiciones absolutas y medidas fijas.

## Commits

Un commit al final de cada sesión: `S01: tokens de color del caso 07`.

## Mediciones de `<main>`

Porcentajes medidos en consola sobre el ancho o el área ocupada por `<main>` en cada *viewport* (con la captura correspondiente en `docs/medidas/`):

| Página | Viewport | Porcentaje | Captura |
| :--- | :--- | :--- | :--- |
| Turnos | `390 × 844` | `50,6 %` | [turnos-390.png](docs/medidas/turnos-390.png) |
| Turnos | `768 × 1024` | `60.4 %` | [turnos-768.png](docs/medidas/turnos-768.png) |
| Turnos | `1440 × 900` | `50.3 %` | [turnos-1440.png](docs/medidas/turnos-1440.png) |
| Confirmar reserva | `390 × 844` | `71,1 %` | [reserva-390.png](docs/medidas/reserva-390.png) |
| Confirmar reserva | `768 × 1024` | `58.5 %` | [reserva-768.png](docs/medidas/reserva-768.png) |
| Confirmar reserva | `1440 × 900` | `62.6 %` | [reserva-1440.png](docs/medidas/reserva-1440.png) |

A 390 × 844, con el selector de tema, medí el área de la intersección del
rectángulo de `main` con la ventana y la dividí por el área de la ventana.
El ancho fue de 358 px y las alturas visibles fueron 465,5 px en Turnos y
654,1 px en Confirmar reserva. La medida incluye el área bajo el menú fijo.
Las demás resoluciones conservan las mediciones de la fase 3.

## Conflictos de cascada

### 1. Orden del formulario en escritorio

En `layout`, las dos reglas de `.reserva__formulario` tienen especificidad (0,1,0).
Desde `lg` también se aplica la segunda. Por aparecer después, su `order: 0`
sustituye a `order: 2` y la rejilla sitúa el formulario a la izquierda.

### 2. Aviso de invitados

| Selector | Desglose | Total |
| --- | --- | --- |
| `.reserva__formulario:has([name="invitados"][value="0"]:checked) .aviso` | Formulario (0,1,0) + nombre (0,1,0) + valor (0,1,0) + estado (0,1,0) + aviso (0,1,0) | (0,5,0) |
| `.reserva__formulario:has(:where([name="invitados"][value="0"]:checked)) .aviso` | Formulario (0,1,0) + argumento de `:has()` dentro de `:where()` (0,0,0) + aviso (0,1,0) | (0,2,0) |

`:has()` toma el peso de su argumento más específico. Stylelint rechaza el primer
selector porque supera el límite (0,2,0).

Al mover el segundo selector a `layout`, con Ninguno seguía viendo el aviso.
En `_capas.scss`, `components` va después de `layout`. Por eso `.aviso` (0,1,0)
impone `display: grid` antes de comparar especificidades. Con ambas reglas en
`components`, gana el selector más específico y el aviso se oculta.

Al adelantar el bucle, con dos invitados aparecía el aviso sin importe.
`.reserva__formulario:has(:where([name="invitados"][value="2"]:checked)) .aviso__total--2`
y `.reserva__formulario .aviso__total` empatan en capa (`components`) y peso
(0,2,0). Gana la última declaración. El bucle debe ir al final para que
`display: inline` prevalezca sobre `display: none`.

### 3. Impresión con el tema oscuro

En `tokens`, `:where(:root:has([name="tema"][value="oscuro"]:checked))`
(0,0,0) aplica `color-scheme: dark`. Al imprimir entra en juego `:root`
(0,1,0) de `impresion`. Esta capa aparece después de `tokens` y de `components`,
por lo que gana antes de comparar el peso de los selectores. Fija el esquema
claro y sustituye los colores de pantalla por negro y blanco. Al volver a
pantalla, la regla de impresión deja de aplicarse y se conserva la selección.

## Estilos en línea

En Mis turnos, `style="--ocupacion: 75%"` comunica un dato de la reserva
(tres de cuatro plazas). Es el único uso de `style` en el HTML. El componente
dibuja la barra y usa un 0 % si falta el dato. El texto sigue disponible.

Con `style="width: 75%; background: …"` se estrecharía también la caja del
texto y habría que repetir la presentación en cada fila. Esas declaraciones
en línea ganarían a las reglas normales de los temas y dificultarían adaptar
el diseño para el papel.
