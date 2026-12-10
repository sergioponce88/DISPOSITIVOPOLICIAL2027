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

## Vistas
- **3D / Planta:** cámara libre o vista cenital.
- **Croquis 2D:** plano para imprimir con título, fase, norte, escala gráfica, rótulos y referencias; sobre el plano o con fondo blanco.
- **Vistas:** guardá posiciones de cámara con nombre y «Ver desde el palco». En cada elemento, «Ver desde aquí» pone la cámara a la altura de una persona.
- **Recorrido de desfile:** dibujalo punto por punto (Enter o doble clic para terminar). Cada elemento tiene «Orden en desfile»; «Reproducir desfile» los hace avanzar en orden, con velocidad y separación configurables.
- **Fases del acto:** pestañas abajo a la izquierda (Concentración, Acto, Desfile…). Cada fase guarda su propia disposición; «+ Fase» copia la actual.

## Compartir en modo consulta (solo lectura)
1. Con el croquis terminado, tocá **Compartir** y descargá el archivo `.json`.
2. Subilo a la carpeta `croquis/` de este repositorio (Add file → Upload files).
3. El link queda así: `https://sergioponce88.github.io/DISPOSITIVOPOLICIAL2027/?ver=NOMBRE`
   (NOMBRE es el nombre del archivo sin `.json`). Quien lo abra ve el croquis, puede girar la cámara, cambiar de fase, ver el desfile y sacar el Croquis 2D, pero no puede modificarlo.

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
