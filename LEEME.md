# Catálogo de zapatillas

- **Catálogo (clientes):** https://catalogo-zapatillas.github.io/
- **Panel de administrador:** https://catalogo-zapatillas.github.io/admin.html
- **Repositorio:** https://github.com/catalogo-zapatillas/catalogo-zapatillas.github.io

Datos para conectar el panel: usuario/organización `catalogo-zapatillas`,
repositorio `catalogo-zapatillas.github.io`, rama `main`.

> Las secciones de abajo explican cómo se publicó, por si alguna vez hay que rehacerlo.

## Archivos

| Archivo | Para qué sirve |
|---|---|
| `index.html` | El catálogo que ven los clientes |
| `admin.html` | Panel de administrador para cargar productos y fotos |
| `productos.json` | Lista de productos (la modifica el panel) |
| `config.json` | WhatsApp, Instagram y talles (se cambian desde el panel en "Ajustes") |
| `fotos/` | Todas las fotos (el panel las sube acá) |
| `.nojekyll` | Archivo vacío que necesita GitHub Pages. No lo borres |

## 1. Subir el catálogo a GitHub (una sola vez)

1. Entrá a github.com e iniciá sesión.
2. Arriba a la derecha: **+ → New repository**.
3. Nombre: `catalogo`. Elegí **Public**. Tocá **Create repository**.
4. En la página del repositorio nuevo, tocá **uploading an existing file**.
5. Arrastrá **todo el contenido** de esta carpeta (incluida la carpeta `fotos` y el archivo `.nojekyll`).
   Si no ves `.nojekyll`, en el Explorador de Windows activá **Vista → Mostrar → Elementos ocultos**.
6. Tocá **Commit changes**.

## 2. Activar la página (una sola vez)

1. En el repositorio: **Settings → Pages**.
2. En **Source** elegí **Deploy from a branch**, rama **main**, carpeta **/ (root)**. Tocá **Save**.
3. Después de 1 o 2 minutos el catálogo queda online en:
   `https://TU-USUARIO.github.io/catalogo/`
4. El panel queda en:
   `https://TU-USUARIO.github.io/catalogo/admin.html`

## 3. Conectar el panel (una vez por cada celular o PC)

Abrí `admin.html` y seguí los pasos que aparecen en pantalla para crear la clave (token).
Cuando la clave venza, creá otra igual y pegala de nuevo.

## Cómo se guardan las fotos

- Cada vez que guardás desde el panel, GitHub registra un cambio en el historial.
  **Aunque borres una foto o un producto, siempre se puede recuperar.**
- Para tener una copia en tu PC: en el panel, **Ajustes → Descargar respaldo (.zip)**.
- Los cambios aparecen en el catálogo en 1 o 2 minutos.
