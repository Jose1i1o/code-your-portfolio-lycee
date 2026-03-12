`#apipana` `#code-your-portfolio` `#html` `#css` `#javascript`

# Apipana Coding Society - Code your portfolio

## ¡Os damos la bienvenida!

En esta presentación vamos a plantear un acercamiento básico al desarrollo web mediante HTML y CSS. Al final de la sesión también os dejaremos un contenido de JavaScript para que podáis profundizar en esta materia. Estos tres lenguajes proporcionan a nuestra web estructura (HTML), estilos (CSS) e interacción con el usuario y automatizaciones (JavaScript).

<hr>

## Antes de empezar

Podéis usar un editor online directamente desde el navegador:
- [CodeSandbox](https://codesandbox.io/) — Editor gratuito con vista previa en tiempo real. Además, genera automáticamente un enlace público para compartir vuestro proyecto (no necesitaréis Netlify).
- [Replit](https://replit.com/) — Otro editor online gratuito donde podéis escribir código y ver el resultado al instante.

Para usar cualquiera de los dos, solo tenéis que registraros, crear un nuevo proyecto de tipo HTML/CSS/JS, y copiar los archivos de esta plantilla.

## Estructura del proyecto

```
code-your-portfolio-lycee/
├── index.html    ← Estructura de la página (HTML)
├── style.css     ← Estilos visuales (CSS)
├── index.js      ← Interactividad (JavaScript)
├── img/          ← Carpeta con las imágenes
│   ├── facebook.png
│   ├── instagram.png
│   ├── linkedIn.png
│   ├── twitter.png
│   ├── mariobross.png
│   ├── mario.gif
│   └── pipe.gif
└── README.md     ← Este archivo
```

<hr>

## Sesión práctica

Esperamos que os haya gustado la primera parte de esta presentación. Ahora, ¡manos a la obra!

En primer lugar os ubicaremos por parejas, y debéis elegir un personaje para el que queráis hacer un portfolio. Pensad en uno que tenga suficiente personalidad como para completar todas las secciones de la plantilla, y que ambos integrantes conozcáis.

### **HTML**

Abrid el archivo `index.html` con vuestro editor de código. Este archivo contiene la estructura de la página web.

Los requerimientos mínimos de esta sección son:
- Modificad los textos actuales (donde dice "Lorem ipsum...") por unos nuevos que encajen con vuestro personaje.
- Cambiad las imágenes. Podéis añadir vuestras propias imágenes a la carpeta `img/` y cambiar las rutas en el HTML.
- Comentad por completo el bloque de Mario saliendo de una tubería (la sección `container--pipe`).

> **Consejo:** Para comentar código HTML, seleccionad el texto y usad `Ctrl + /` (o `Cmd + /` en Mac).

Una vez completados estos puntos podéis modificar como consideréis el HTML para adaptarlo a lo que queréis que sea vuestro portfolio.

### Recursos

Para más información sobre HTML podéis consultar los siguientes enlaces:

- [HTML: Lenguaje de etiquetas de hipertexto (MDN Web docs)](https://developer.mozilla.org/es/docs/Web/HTML)
- [HTML tags (W3Schools)](https://www.w3schools.com/TAgs/default.asp)
- [HTML \<img\> Tag (W3Schools)](https://www.w3schools.com/tags/tag_img.asp)

Al acabar, ¡volvemos a la presentación, ahora toca ver CSS!

### **CSS**

Ha llegado el momento de aplicar estilos a vuestra web. Abrid el archivo `style.css` para adaptar los estilos (colores, espacios y tamaños, etc.) de vuestro portfolio.

Los requisitos para completar esta sección son los siguientes:
- Cambiad los colores de todos los elementos de la web que ya tengan alguno en la plantilla para que casen bien con el personaje que habéis elegido.
- Ajustar las imágenes que hayáis seleccionado para que se vean correctamente, cambiando su tamaño (siempre desde CSS) o añadiéndoles alguna propiedad que os ayude a mostrar el contenido que queréis.
- También podéis ajustar el espaciado entre los diferentes elementos de vuestra página para que encajen con el estilo que buscáis.

> **Consejo:** Para elegir colores podéis usar [HTML Color Picker](https://www.w3schools.com/colors/colors_picker.asp) o buscar "color picker" en Google.

### Recursos

Os proporcionamos también algo de documentación extra:

- [CSS (MDN Web docs)](https://developer.mozilla.org/es/docs/Web/CSS)
- [CSS colors (W3Schools)](https://www.w3schools.com/css/css_colors.asp)
- [CSS Styling Images (W3Schools)](https://www.w3schools.com/css/css3_images.asp)

## ¡Subid vuestro resultado!

Ahora que habéis terminado vuestro portfolio, queda un último paso para que podáis acceder a él desde la web. Para ello tendréis que registrar una nueva cuenta en [Netlify](https://www.netlify.com/) y subir (hacer deploy) de la carpeta que contiene los archivos.

Como ayuda extra os dejamos este [vídeo explicativo](https://www.youtube.com/watch?v=q9AlnqGv8jI).

**Pasos para subir vuestra web a Netlify:**
1. Id a [netlify.com](https://www.netlify.com/) y cread una cuenta gratuita.
2. Una vez dentro, arrastrad la carpeta del proyecto directamente a la página de Netlify.
3. ¡Listo! Tendréis un enlace público para compartir vuestro portfolio.

¿Queréis ver nuestra versión del portfolio? Podéis verla [aquí](https://effortless-salmiakki-474c5a.netlify.app/).

Si subís vuestra web, ¡no olvidéis compartirla con nosotros! Nos encantará ver el resultado, y compartir con otras personas el buen trabajo que habéis hecho en esta sesión. Podéis encontrarnos en [Instagram](https://www.instagram.com/apipana_io/) o [LinkedIn](https://es.linkedin.com/company/apipana-io), además de ver nuestro contenido en [YouTube](https://www.youtube.com/@Apipana_io) para conocernos mejor y adentraros un poco más en el mundo de la programación.

## ¡Enhorabuena!

Habéis completado nuestro reto, ya habéis dado vuestros primeros pasos en la programación web. Recordad que podéis contactar con nosotros para cualquier duda, y encontrarnos en nuestra página: [apipana.io](https://apipana.io/).

<hr>

### **JavaScript** (contenido extra)

Una vez acabemos, os dejamos un bloque adicional para que veáis por vuestra cuenta el último bloque: ¡JavaScript!

El archivo `index.js` ya contiene:
- El menú "hamburguesa" para dispositivos móviles.
- La animación de Mario saliendo de la tubería.
- Un formulario de contacto con mensaje de confirmación.

Podéis comentar este código e intentar hacerlo de cero, como una forma de poner en práctica los conocimientos que hemos visto hasta ahora.

**Reto extra:** Cuando un usuario pase el ratón por encima de la imagen de cabecera de la web, haced que la imagen cambie por otra, o se anime de alguna forma. **PISTA**: Podéis tomar como ejemplo el código (tanto HTML, como CSS y JS) del bloque de la tubería por la que sale Mario en la plantilla.

### Recursos

Como documentación a consultar para empezar a conocer más información sobre JavaScript:

- [JavaScript (MDN Web docs)](https://developer.mozilla.org/es/docs/Web/JavaScript)
- [JavaScript DOM (MDN Web docs)](https://developer.mozilla.org/es/docs/Glossary/DOM)
- [element.classList() (MDN Web docs)](https://developer.mozilla.org/es/docs/Web/API/Element/classList)
