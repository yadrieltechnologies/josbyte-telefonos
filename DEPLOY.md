# Conectar el repositorio con Netlify

El proyecto de Netlify ya existe:

- https://yosbyte-telefonos.netlify.app/
- Panel: https://app.netlify.com/projects/yosbyte-telefonos/overview

El repositorio nuevo es:

- https://github.com/yadrieltechnologies/josbyte-telefonos

## Opción A — Vincular el proyecto existente (recomendada)

1. Entra a https://app.netlify.com/projects/yosbyte-telefonos/overview
2. Abre **Project configuration** (o **Site configuration**).
3. Ve a **Build & deploy** → **Continuous deployment**.
4. Pulsa **Link repository** / **Manage repository**.
5. Elige **GitHub** y autoriza el acceso si Netlify lo pide.
6. Selecciona `yadrieltechnologies/josbyte-telefonos`.
7. Configura:
   - Branch to deploy: `main`
   - Build command: vacío
   - Publish directory: `.`
8. Guarda y pulsa **Deploy site** (o haz un push a `main`).

Netlify conservará la URL actual `https://yosbyte-telefonos.netlify.app/`.

## Opción B — Desplegar desde la terminal

Requiere iniciar sesión en Netlify:

```powershell
npx netlify-cli login
cd C:\Users\Trifusion\Desktop\abdias\repos\josbyte-telefonos
npx netlify-cli link
# elegir "Link to an existing project" y seleccionar yosbyte-telefonos
npx netlify-cli deploy --prod --dir .
```

## Verificación

Después del despliegue, abrir:

- https://yosbyte-telefonos.netlify.app/

Comprobar que el encabezado muestre:

- WhatsApp: **(829) 566-1624**
- Instagram: **@josbyte_technology**
- Ubicación: ficha **JOSBYTE TECHNOLOGY** en Google Maps

Y que el logo sea el de JOSBYTE TECHNOLOGY.
