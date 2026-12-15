# Despliegue en Netlify

El catálogo está publicado en:

- https://josbyte-telefonos.netlify.app/
- Panel: https://app.netlify.com/projects/josbyte-telefonos/overview
- Repositorio: https://github.com/yadrieltechnologies/josbyte-telefonos

## Estado actual

El sitio se desplegó manualmente subiendo el contenido del repositorio como ZIP
al proyecto `josbyte-telefonos` de Netlify. La URL ya está activa y muestra los
171 productos del catálogo.

El proyecto está en el equipo `braylinmon071` de Netlify. La cuenta
`monterocristal18` no tiene créditos de despliegue en este momento, por eso no
se usó para publicar.

## Vincular el repositorio (recomendado)

Para que cada push a `main` publique automáticamente:

1. Entra a https://app.netlify.com/projects/josbyte-telefonos/overview
2. Abre **Project configuration**.
3. Ve a **Build & deploy** → **Continuous deployment**.
4. Pulsa **Link repository** / **Manage repository**.
5. Elige **GitHub** y autoriza el acceso al repositorio.
6. Selecciona `yadrieltechnologies/josbyte-telefonos`.
7. Configura:
   - Branch to deploy: `main`
   - Build command: vacío
   - Publish directory: `.`
8. Guarda y haz un push a `main`.

Netlify conservará la URL `https://josbyte-telefonos.netlify.app/`.

## Desplegar desde la terminal

Requiere iniciar sesión en Netlify:

```powershell
npx netlify-cli login
cd C:\Users\Trifusion\Desktop\abdias\repos\josbyte-telefonos
npx netlify-cli link
# elegir "Link to an existing project" y seleccionar josbyte-telefonos
npx netlify-cli deploy --prod --dir .
```

## Verificación

Después de cada despliegue, abrir:

- https://josbyte-telefonos.netlify.app/

Comprobar que el encabezado muestre:

- WhatsApp: **(829) 566-1624**
- Instagram: **@josbyte_technology**
- Ubicación: ficha **JOSBYTE TECHNOLOGY** en Google Maps

Y que el logo sea el de JOSBYTE TECHNOLOGY y que el catálogo cargue los 171
productos.
