# Croquis 3D — Dispositivo de seguridad

Editor web para armar en 3D el croquis de un dispositivo policial en un acto, sobre la foto aérea del lugar.

## Uso
- **Paleta (izquierda):** elegí un elemento y tocá el plano para ubicarlo. `Esc` para terminar.
- **Seleccionar:** clic sobre un elemento. Si ya está seleccionado, arrastralo para moverlo.
- **Propiedades:** rótulo, tipo, orientación, filas × columnas (formaciones), separación, giro de cada unidad (estacionamiento a 45°) y elevación (por ejemplo, autoridades sobre el palco).
- **Teclado:** `Q`/`E` giran 5° (con `Shift`, 45°) · `Ctrl+D` duplica · `Supr` elimina · `Ctrl+Z` deshace.
- **Vistas:** 3D o Planta. **Rótulos:** muestra u oculta los carteles.
- **Plano:** cambia la foto aérea y la escala (metros por píxel).
- **Exportar:** PNG con título y recuento, y el croquis en `.json` para volver a abrirlo.

## Plano base (botón «Plano»)
- **Satélite real (gratis):** imagen de Esri del lugar buscado. Es la opción por defecto.
- **Google 3D fotorrealista:** edificios, árboles y relieve en 3D. Requiere una clave de Google Maps con «Map Tiles API» habilitada. La clave se guarda solo en el navegador.
- **Foto del croquis:** la imagen de ejemplo incluida en `assets/`.
- **Mover todo el dispositivo:** desplaza o gira todos los elementos juntos para encajarlos en el plano.

El mapa real solo funciona publicado (por ejemplo, en GitHub Pages), no dentro de la vista previa de Claude.

## Estructura
- `index.html`: toda la aplicación (Three.js 0.160 desde CDN).
- `assets/plano-palacio-deportes.jpg`: plano base del ejemplo.

## Publicar en GitHub Pages
Settings → Pages → Deploy from branch → `main` / root.
