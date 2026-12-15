# JOSBYTE TECHNOLOGY — Catálogo de teléfonos

Catálogo web de JOSBYTE TECHNOLOGY publicado en:

- https://yosbyte-telefonos.netlify.app/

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

El sitio es estático. Netlify publica la raíz del repositorio:

- Build command: vacío
- Publish directory: `.`
- Rama de producción: `main`

Cada push a `main` actualiza automáticamente https://yosbyte-telefonos.netlify.app/.

## Datos del catálogo

Los productos se consultan en tiempo real desde la API configurada en `index.html`
(`DEFAULT_API_BASE`) y se guardan en caché local para seguir mostrando el último
catálogo disponible si la red falla. No borrar ni cambiar esa configuración sin
verificar antes la fuente de datos.
