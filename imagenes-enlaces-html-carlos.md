Imágenes y Enlaces en HTML

Introducción
En el desarrollo de páginas web, uno de los elementos más utilizados son las imágenes y los enlaces. Ambos permiten mejorar la experiencia del usuario al aportar contenido visual y la posibilidad de navegar entre diferentes páginas o recursos. HTML proporciona etiquetas específicas para trabajar con estos elementos: <img> para imágenes y <a> para enlaces.

Imágenes en HTML
La etiqueta <img> se utiliza para insertar imágenes en una página web. Esta etiqueta es de tipo vacío, es decir, no requiere una etiqueta de cierre.

Atributos principales:
- src: define la ruta o URL de la imagen.
- alt: muestra un texto alternativo en caso de que la imagen no pueda cargarse.
- width y height: permiten ajustar el tamaño de la imagen en píxeles.

Ejemplo:
<img src="gatito.png" alt="Imagen de un gato tierno" width="200">

En este caso, la página mostrará una imagen llamada gatito.png, con un ancho de 200 píxeles. Si la imagen no está disponible, se visualizará el texto alternativo "Imagen de un gato tierno".

Enlaces en HTML
La etiqueta <a> (anchor) permite crear hipervínculos hacia otras páginas, documentos o recursos dentro y fuera del sitio web.

Atributo principal:
- href: especifica la dirección a la que se dirigirá el usuario al hacer clic en el enlace.

Ejemplo:
<a href="https://www.google.com">Ir a Google</a>

Este código genera un enlace con el texto “Ir a Google” que dirige al usuario al sitio web de Google.

Combinación de imágenes y enlaces
En muchos casos, es posible hacer que una imagen funcione como un enlace. Esto se logra colocando una etiqueta <img> dentro de un <a>.

Ejemplo:
<a href="https://www.wikipedia.org">
  <img src="wikipedia.png" alt="Logo de Wikipedia" width="100">
</a>

En este ejemplo, al hacer clic sobre la imagen wikipedia.png, el usuario será redirigido a la página de Wikipedia.

Conclusión
Las imágenes y los enlaces son elementos fundamentales en el diseño de páginas web. Las imágenes permiten transmitir información visual de forma más atractiva, mientras que los enlaces facilitan la navegación entre páginas y recursos. El uso correcto de estas etiquetas mejora la usabilidad, la interactividad y la experiencia del usuario dentro de un sitio web.
