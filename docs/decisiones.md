# Documento de decisiones de diseño

> Cada decisión: **qué** elegiste, **por qué**, y **qué alternativa descartaste**.
> Se evalúa la justificación, no la longitud. Máximo 2 páginas en la Fase 1.

## Ruta de trabajo

- [ ] Ruta A · Figma (enlace con permiso de lectura: …)
- [ ] Ruta B · VS Code (diseño directamente en `guia.html`)

## 1. Color (RA1 · CE b)

- Tono de acento de la ficha y cómo has obtenido la escala (50 … 950):
- Por qué el acento de texto/fondo es el 700 en claro y el 400 en oscuro (o el que elijas):
- Tokens semánticos añadidos y para qué:
- Pares de contraste añadidos a `$pares-contraste`:

## 2. Tipografía (RA1 · CE b)

- Familia elegida y por qué (rendimiento, legibilidad, licencia):
- Base y razón en móvil y escritorio. Por qué esas:
- Medida de línea (`max-inline-size` del párrafo en `ch`):

## 3. Espaciado y forma

- Escala de espaciado y radios. Si cambias algo respecto a la plantilla, por qué:

## 4. Componentes (RA1 · CE f)

| Componente | Estados | Cómo se resuelve cada estado en CSS |
| --- | --- | --- |
| Botón | normal, hover, foco, desactivado, secundario | |
| Turno | disponible, seleccionado, ocupado, foco | |
| Contador de invitados | | |
| Aviso de pago | | |

## 5. Comparativa de tecnologías (RA1 · CE e · RA2 · CE i)

| Criterio | Figma | Penpot | Diseño en código |
| --- | --- | --- | --- |
| Coste / licencia | | | |
| Traslado a código (handoff) | | | |
| Mantenimiento del sistema | | | |

| Criterio | Sass + CSS propio | CSS nativo sin preprocesador | Bootstrap / Tailwind |
| --- | --- | --- | --- |
| Tokens y temas | | | |
| Peso del CSS final | | | |
| Control de la cascada | | | |

## Decisiones por dispositivo

### Menú inferior en móvil y superior en escritorio (y orden del foco)
* **Decisión:** Colocar la barra de navegación en la parte inferior en pantallas estrechas (acceso con el pulgar y ergonomía táctil) y trasladarla a la cabecera superior en escritorio, donde el cursor y la vista panorámica favorecen una barra superior clásica.

* **Orden del foco:** Al usar posicionamiento visual (`position: fixed` / reordenación visual o de *layout*) sin alterar el orden lógico del DOM, el orden de tabulación (`Tab`) por teclado sigue la secuencia natural del documento HTML. Es importante comprobar que el desplazamiento visual no genere saltos confusos ni oculte elementos enfocados detrás de la barra fija (`scroll-padding` o compensación de espacio), manteniendo siempre indicadores de foco visibles (`:focus-visible`) y áreas táctiles accesibles.

### Resumen de reserva encima en móvil y a la derecha en escritorio
* **Decisión:** En móvil, el resumen de la reserva aparece por encima del formulario para que el usuario vea de inmediato qué está reservando (pista, fecha, hora y condiciones) antes de rellenar campos en una columna estrecha. Desde el *breakpoint* `lg`, pasa a una rejilla de dos columnas con el formulario flexible (`2fr`) a la izquierda y el resumen a la derecha (`minmax(..., 1fr)`) con `position: sticky`, `inset-block-start` y `align-self: start` para acompañarle mientras se completa el formulario.

* **Ventaja:** Evita tener que hacer *scroll* largo hacia arriba o hacia abajo para comprobar los datos de la reserva en escritorio y mantiene la lectura lineal clara en móvil.

### Rejilla de turnos sin *breakpoints*
* **Decisión:** Usar `grid-template-columns: repeat(auto-fill, minmax(min(100%, 14rem), 1fr));` sin *media queries* adicionales.

* **Motivo:** El propio motor de CSS Grid calcula cuántas columnas de al menos `14rem` (o `100%` si el contenedor es más estrecho) caben en el ancho disponible y reparte el espacio sobrante (`1fr`), adaptándose de forma continua entre `390 px`, `768 px`, `1440 px` y cualquier ancho intermedio sin puntos de corte bruscos.

### Alternativa descartada: menú desplegable ("hamburguesa") en móvil frente a la barra inferior
* **Alternativa descartada:** Ocultar la navegación principal en un menú hamburguesa desplegable en móvil.

* **Motivo:** Un menú desplegable oculta las secciones clave detrás de un paso adicional, reduce la visibilidad de las rutas principales y aumenta el esfuerzo de interacción en una sola mano. La barra inferior fija mantiene las opciones visibles y accesibles con un toque, reservando el espacio vertical central para el contenido.

## Hojas alternativas

### Tema de pantalla

Los componentes consumen los mismos tokens en ambos temas. Al cambiar `color-scheme`, cada `light-dark()` elige el valor adecuado. Así se mantienen los pares de contraste verificados por Sass sin duplicar reglas de componentes.

Si marco Oscuro en Turnos y abro Mis turnos, vuelvo a Sistema. Cada página carga un grupo nuevo de radios y el portal carece de almacenamiento de preferencias. Esto afecta a la heurística de Nielsen de consistencia y estándares, porque se espera que la apariencia se mantenga al navegar.
Sistema respeta la preferencia del dispositivo y sigue sus cambios automáticos.

### Justificante en papel

El papel A4 tiene márgenes de 15 mm. La hoja de impresión sustituye los colores por negro sobre blanco, elimina los fondos de cabecera y pie y suprime la rejilla y el espacio reservado al menú móvil. Así el pie queda junto al contenido. Oculto el salto, la navegación, el selector, los enlaces, del pie y los botones porque en papel no se pueden activar.

Conservo la información de la reserva y el contacto de la comunidad.
Añado la dirección de los enlaces de contenido, salvo anclas internas y correos ya escritos. Evito dividir listas de datos, tablas y avisos entre hojas.
