# Portafolio de Carlos Parra — cómo publicarlo gratis en GitHub

Tu sitio vive en un **repositorio de GitHub** y se publica gratis con **GitHub Pages**. Les envías a tus clientes un enlace como:

**https://TU-USUARIO.github.io/portafolio/**

Los trabajos los subes tú desde el panel del sitio (`/#/admin`). El panel los guarda directo en tu repositorio, así que no necesitas Canva, Drive ni otro servicio.

---

## Qué trae esta carpeta

| Archivo o carpeta | Para qué sirve |
|---|---|
| `index.html` | El sitio completo y el panel de administración |
| `data/content.json` | Textos, categorías, precios y la lista de trabajos. El panel lo actualiza solo |
| `assets/` | Tus imágenes 3D y el video del inicio |
| `media/` | Aquí se guardan los videos e imágenes que subas desde el panel |
| `.nojekyll` | Archivo técnico de GitHub Pages (puede no verse en tu computador, no pasa nada) |

---

## Paso 1 — Crea el repositorio (una sola vez)

1. Crea una cuenta en **github.com** (si no tienes). Tu usuario aparecerá en el enlace del sitio; por ejemplo, `carlosparra`.
2. Arriba a la derecha: **+ → New repository**.
   - Repository name: `portafolio`
   - Elige **Public** (en el plan gratis, GitHub Pages solo funciona con repositorios públicos).
   - Presiona **Create repository**.
3. En la página del repositorio vacío, haz clic en **uploading an existing file**.
4. Descomprime el zip y **arrastra todo lo que hay dentro** de la carpeta `Portafolio-web` (`index.html`, `data`, `assets`, `media`). No arrastres la carpeta misma, sino su contenido.
5. Abajo presiona **Commit changes**.

## Paso 2 — Activa la página (una sola vez)

1. En el repositorio ve a **Settings → Pages**.
2. En *Build and deployment*, en **Source**, elige **Deploy from a branch**.
3. En **Branch**, elige `main` y la carpeta `/ (root)`. Presiona **Save**.
4. Espera 1 o 2 minutos y recarga. Arriba aparecerá **"Your site is live at…"** con tu enlace. Ese es el que compartes con tus clientes.

## Paso 3 — Crea la llave del panel (token)

El panel necesita una llave para poder guardar en tu repositorio. Solo tiene permiso sobre ese repositorio y queda guardada únicamente en tu navegador.

1. En GitHub: tu foto (arriba a la derecha) → **Settings → Developer settings → Personal access tokens → Fine-grained tokens → Generate new token**.
2. Completa:
   - **Token name:** `panel portafolio`
   - **Expiration:** la más larga que te permita (por ejemplo, 1 año). Cuando venza, creas otra y vuelves a conectar.
   - **Repository access:** *Only select repositories* → elige `portafolio`.
   - **Permissions → Repository permissions → Contents:** **Read and write**.
3. Presiona **Generate token** y **copia** el código (empieza con `github_pat_`). GitHub lo muestra una sola vez.

## Paso 4 — Entra a tu panel

1. Abre `https://TU-USUARIO.github.io/portafolio/#/admin` (o el enlace **Acceso** al pie de la página).
2. Escribe tu usuario, el nombre del repositorio (`portafolio`) y pega el token. Presiona **Conectar**.
3. En ese computador o celular queda conectado. Usa **Salir** si lo abriste en un equipo que no es tuyo.

---

## Cómo subir y publicar trabajos

1. **Trabajos → + Nuevo trabajo.**
2. Elige la categoría, la subcategoría y el tipo de contenido:
   - **Video subido (MP4):** súbelo directo. Si no pones portada, se crea sola desde el video.
   - **YouTube o Vimeo:** pega el enlace. Es lo mejor para videos largos o en 4K (pueden ser "no listados").
   - **Fotografías / galería:** propiedades, logos, branding, flyers, posts. Puedes subir varias.
   - **Fotos adicionales:** en cualquier tipo puedes sumar fotografías (ideal para hospedajes y propiedades: el recorrido en video más sus fotos).
   - **Contenido incrustado:** enlace de Matterport, Canva, Figma o la demo de una app.
   - **Página web:** el enlace del sitio y una captura como portada.
3. Marca **qué hiciste** (Guion narrativo, Grabación, Edición…), agrega cliente, año, descripción y resultados. Presiona **Guardar**.
4. Repite con todos los que quieras. Los cambios quedan como borrador en tu navegador.
5. Presiona **Publicar cambios** (abajo a la izquierda). En 1 o 2 minutos aparecen en el sitio.

Mientras tengas cambios sin publicar, verás una barra roja en el sitio. Solo la ves tú.

También puedes editar desde el panel:
- **Categorías:** los 9 servicios (nombre, descripción, subcategorías, ícono e imagen opcional). Mientras no subas trabajos, la sección Proyectos muestra tarjetas de "Próximamente".
- **Precios:** paquetes y servicios individuales. Si dejas el precio vacío, se muestra "A cotizar".
- **Ajustes:** textos del inicio, WhatsApp, correo, redes y moneda. Pon tu número de WhatsApp con código de país, sin + ni espacios (ejemplo: `56912345678`).

---

## Límites del plan gratis

- **Hasta 95 MB por archivo** desde el panel (GitHub no acepta más de 100 MB). Exporta tus reels en MP4 H.264 1080p y normalmente pesan entre 10 y 40 MB.
- GitHub recomienda que el repositorio no pase de **1 GB**, y el sitio publicado tampoco puede superar 1 GB. Para videos largos usa YouTube o Vimeo y pega el enlace.
- Unos **100 GB de tráfico al mes** (límite flexible). Es mucho para un portafolio.
- GitHub reconstruye la página cada vez que publicas, con un límite flexible de **10 publicaciones por hora**. Por eso el panel junta todos tus cambios y los publica de una vez.
- Borrar un trabajo lo saca del sitio, pero el archivo queda en el historial del repositorio y sigue ocupando espacio. No pasa nada mientras estés lejos de 1 GB.

## Preguntas rápidas

**¿Mis clientes pueden editar algo?** No. Sin tu token no se puede guardar nada, aunque vean el enlace "Acceso".

**Perdí el token o venció.** Crea uno nuevo (Paso 3) y vuelve a conectar. Tu sitio no se ve afectado.

**¿Puedo usar mi propio dominio (carlosparra.cl)?** Sí: en **Settings → Pages → Custom domain**. Necesitas comprar el dominio aparte.

**¿Cómo cambio los colores?** En `index.html`, al inicio del `<style>`, están las variables `--acc`, `--acc2` y `--acc3`.

**Quiero cambiar el video del iPhone de la portada.** Desde **Ajustes → Video en la pantalla del iPhone 3D**. Lo ideal es un reel vertical tuyo de menos de 15 MB.
