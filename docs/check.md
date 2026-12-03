## A1

1. No he encontrado cómo pasarlo a px. Los valores de clamp indican el mínimo de tamaño aceptado, el valor que queremos ponerle, y el máximo permitido del rango.
    --paso-0: clamp(1rem, 0.9583rem + 0.185vw, 1.125rem);

    ```
    Aclaración docente: 1rem=16px 1.125rem=18px
    ```

2. Indica que el texto debe tener el color que se ha agisnado a la variable --color-acento
    color: var(--color-acento);
```
Aclaración docente: Podrías haberme indicado que la función var permite acceder al valor de una variable css, en este caso --color-acento. y que --color-acento es una varibale que sirve entre otras cosas para que si mañana cambia el color corporativo, solo se toca esta variable y esta línea sigue igual
```

## A2

Supongo que algún framework o librerías como bootstrap o uiverse. La principal ventaja y desventaja que he encontrado es la funcionalidad que trae ya implementada, ya que puede facilitar mucho el diseño de la página, pero en caso de que quieras cambiar algo que ya venía de serie en dichas tecnologías puede complicarse.

## A3

1. Pasa por las carpetas tokens, base, components, layout y utilities.
```scss
    --color-acento: light-dark(#001bcc, #99a8ff);
    @layer reset, tokens, base, layout, components, utilities;
```
Aclaración docente: También pasa por el HTML


2. Porque @import va a desaparecer de SaSS.

3. Verdadero
```
Aclaración docente: Falso, el navegador sólo interpreta CSS, por eso, es necesario compilar Sass a CSS
```
## A4

4. No, ya que creo que tiene más sentido que las incidencias estén junto al resto de enlaces del footer.

## Preguntas para pensar

1. Porque el em se calcula respecto al tamaño de fuente del navegador, no respecto a cambios locales en elementos hijos. Además es más consistente entre navegadores.

2. Sí, puede ser un problema de usabilidad y accesibilidad por teclado ya que rompe el orden lógico de lectura y navegación.
