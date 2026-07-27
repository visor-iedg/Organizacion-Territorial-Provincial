# Visor — Organización Territorial Provincial

Visor geográfico web listo para abrir localmente o publicar como sitio estático.

## Archivos

- `index.html`: visor completo. El GeoJSON está **embebido dentro del HTML**, por lo que no utiliza `fetch()` ni rutas del computador.
- `organizacion_territorial_provincial.geojson`: copia optimizada de la capa usada por el visor.

## Cómo abrirlo en Windows

1. Extraiga todo el contenido del ZIP en una carpeta.
2. Abra `index.html` con Chrome, Edge o Firefox.
3. Mantenga conexión a Internet para visualizar las teselas de OpenStreetMap y cargar Leaflet desde CDN.

La capa provincial está embebida, de modo que sigue disponible aunque el archivo se abra con una ruta local (`file:///`).

## Publicación gratuita en GitHub Pages

1. Cree un repositorio en GitHub.
2. Suba `index.html`, `README.md` y `organizacion_territorial_provincial.geojson` a la raíz del repositorio.
3. En **Settings → Pages**, seleccione publicación desde la rama principal (`main`) y la carpeta raíz (`/root`).
4. GitHub generará una URL pública para el visor.

## Procesamiento aplicado al GeoJSON

- CRS detectado en el archivo original: **EPSG:32717**.
- Reproyección realizada a **EPSG:4326 (WGS 84)** para uso web.
- Registros originales: **26**.
- Registros conservados: **24 provincias**.
- Se excluyeron los registros `DPA_PROVIN = 90` (zona en estudio Juval) y `DPA_PROVIN = ISLA`, porque no corresponden a una provincia oficial dentro de esta capa.
- Geometrías originales válidas: **sí**.
- Geometrías finales válidas: **sí**.
- Se corrigieron textos con problemas de codificación (por ejemplo: BOLÍVAR, CAÑAR, GALÁPAGOS).
- No se aplicó simplificación topológica porque el archivo original pesa aproximadamente **1.06 MB**, un tamaño razonable para un visor de 24 polígonos. Se redujo únicamente la precisión numérica a 6 decimales, conservando los límites.
- Peso del GeoJSON optimizado: **0.47 MB**.

## Funciones incluidas

- OpenStreetMap como mapa base con atribución.
- Capa visible al iniciar y control para encenderla/apagarla.
- Extensión inicial automática a toda la capa.
- Botones de zoom + / −.
- Botón `⌂` para volver a la extensión inicial.
- Escala gráfica métrica.
- Resaltado al pasar el cursor y selección al hacer clic.
- Popup con `DPA` y `Nombre` únicamente.
- Diseño adaptable a computador, tablet y celular.

## Nota de conexión

El visor no necesita servidor web para cargar el GeoJSON. Sin embargo, OpenStreetMap requiere Internet para descargar el mapa base. Leaflet también se carga desde CDN con un proveedor alternativo de respaldo. Si no hay conexión, la página mostrará un aviso en lugar de quedar en blanco.
