# iefc

Theme de frontend independiente para Drupal 11, sin dependencias de un theme
de administración. Diseño limpio con cabecera, contenido principal, sidebar a
la derecha y pie de página.

En **Estructura → Diseño de bloques**, selecciona `iefc` y coloca los bloques
en Cabecera, Contenido principal, Sidebar derecha y Pie de página. También hay
regiones para la ruta de navegación, mensajes y ayuda.

La sidebar solo aparece si tiene bloques y se coloca debajo del contenido en
pantallas de hasta 48rem. Sin sidebar, el contenido ocupa todo el ancho.

- Añade estilos propios en `css/style.css`.
- La estructura está en `templates/layout/page.html.twig`.
- Después de cambiar plantillas o archivos YAML, reconstruye la caché con
  `ddev drush cr`.

Para establecerlo como theme predeterminado:

```sh
ddev drush config:set system.theme default iefc -y
ddev drush cr
```
