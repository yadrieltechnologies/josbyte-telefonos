# JOSBYTE TECHNOLOGY — Catálogo de teléfonos

Catálogo web de JOSBYTE TECHNOLOGY publicado en:

- https://josbyte-telefonos.netlify.app/
- Repositorio: https://github.com/yadrieltechnologies/josbyte-telefonos

## Contenido

- `index.html` — catálogo completo (HTML, CSS y JavaScript en un solo archivo).
- `josbyte.jpg` — logo de JOSBYTE TECHNOLOGY.
- `netlify.toml` — configuración de publicación en Netlify.

## Contacto

- WhatsApp / Teléfono: **829-566-1624**
- Correo: **josbyteadmin@gmail.com**
- Instagram: **[@josbyte_technology](https://www.instagram.com/josbyte_technology/)**
- Ubicación: **JOSBYTE TECHNOLOGY**, Av. Charles de Gaulle, Plaza Damaris, local 5A, Santo Domingo Este.

## Publicación

El sitio es estático. Para Netlify:

- Build command: vacío
- Publish directory: `.`
- Rama de producción: `main`

El sitio está desplegado en el proyecto `josbyte-telefonos` de Netlify. El despliegue
actual se realizó subiendo el contenido del repositorio como ZIP. Para que cada push
a `main` publique automáticamente, vincula el repositorio al proyecto desde Netlify
(`Project configuration → Build & deploy → Continuous deployment`).

También hay una vista previa en GitHub Pages:

- https://yadrieltechnologies.github.io/josbyte-telefonos/

Los pasos detallados para conectar Netlify están en `DEPLOY.md`.

## Datos del catálogo

Los productos se consultan en tiempo real desde la API configurada en `index.html`
(`DEFAULT_API_BASE`) y se guardan en caché local para seguir mostrando el último
catálogo disponible si la red falla. No borrar ni cambiar esa configuración sin
verificar antes la fuente de datos.
