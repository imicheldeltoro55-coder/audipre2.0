# Cómo publicar AudiPre con un link público (Railway)

Esta guía sirve para que familias y logopedas puedan entrar a AudiPre desde
cualquier lugar, sin que tu PC tenga que estar encendida.

## Por qué Railway

- Tiene un plan gratuito con horas suficientes para un proyecto pequeño.
- Permite un **volumen persistente** (disco que no se borra al reiniciar),
  algo esencial porque AudiPre guarda todo en un archivo SQLite y en una
  carpeta de imágenes/videos subidos.
- No requiere tarjeta de crédito para empezar.
- Detecta automáticamente que es un proyecto Node.js y lo ejecuta con
  `npm start` (ya configurado en este proyecto).

## Paso 1: Sube el proyecto a GitHub

Railway despliega desde un repositorio de GitHub.

1. Ve a https://github.com y crea una cuenta si no tienes.
2. Crea un repositorio nuevo, por ejemplo `audipre` (puede ser privado).
3. Sube la carpeta completa del proyecto a ese repositorio. La forma más
   simple sin usar comandos de git:
   - Entra al repositorio en GitHub.
   - Botón **"Add file"** → **"Upload files"**.
   - Arrastra todos los archivos y carpetas de `audipre` (excepto
     `db/audipre.db` si existe, y `public/uploads/*` que no sea
     `.gitkeep` — esos se generan solos al usar la app).
   - Confirma el commit.

## Paso 2: Crea el proyecto en Railway

1. Ve a https://railway.app y crea una cuenta (puedes entrar con tu cuenta
   de GitHub directamente, es lo más simple).
2. Botón **"New Project"** → **"Deploy from GitHub repo"**.
3. Elige el repositorio `audipre` que acabas de subir.
4. Railway va a detectar que es Node.js y desplegar automáticamente. La
   primera vez puede fallar porque falta el volumen — es normal, lo
   arreglamos en el siguiente paso.

## Paso 3: Agrega el volumen persistente

Esto es lo que evita que se borren los datos cada vez que el servicio
reinicia.

1. Dentro del proyecto en Railway, entra al servicio (la cajita con el
   nombre de tu repo).
2. Ve a la pestaña **"Settings"** → busca la sección **"Volumes"**.
3. Click en **"New Volume"**.
4. Como *Mount path* (ruta de montaje) escribe: `/data`
5. Guarda.

## Paso 4: Configura las variables de entorno

Todavía en el servicio, ve a la pestaña **"Variables"** y agrega:

| Variable       | Valor           |
|----------------|-----------------|
| `DB_DIR`       | `/data`         |
| `UPLOADS_DIR`  | `/data/uploads` |

Esto le dice a AudiPre que guarde la base de datos y los archivos subidos
dentro del volumen persistente, no en el contenedor temporal.

Railway asigna la variable `PORT` automáticamente — no hace falta que la
agregues, el proyecto ya la usa.

## Paso 5: Redespliega

1. Ve a la pestaña **"Deployments"**.
2. Click en los tres puntos del último deploy → **"Redeploy"**.
3. Espera a que el estado quede en verde ("Success" / "Active").

## Paso 6: Obtén tu link público

1. Ve a **"Settings"** → sección **"Networking"** → **"Public Networking"**.
2. Click en **"Generate Domain"**.
3. Railway te da un link como `audipre-production.up.railway.app`.
4. Ese es el link que puedes compartir con cualquier persona — no pide
   iniciar sesión en GitHub ni nada parecido, es una URL pública normal.

## Después del primer despliegue

- Cada vez que quieras actualizar la app (por ejemplo, si te ayudo a
  agregar algo nuevo), solo tienes que subir los archivos actualizados a
  GitHub y Railway vuelve a desplegar automáticamente.
- Los datos (usuarios, niños, sesiones, contenido subido) se mantienen
  intactos entre despliegues gracias al volumen persistente.
- Si el plan gratuito se agota, Railway te avisa antes de cobrar nada;
  puedes revisar el uso en la pestaña "Usage".

## Alternativas si prefieres otra cosa

- **Render.com** — funciona muy parecido, también con volumen persistente
  en su plan pagado (el gratuito no incluye disco persistente).
- **Fly.io** — más técnico, requiere usar su CLI en la terminal.

Railway es la más simple para alguien que recién está empezando con
despliegues, por eso es la recomendada aquí.
