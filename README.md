# Centro de Innovación Comunitaria · San Miguel Teotongo

Juego 3D para recorrer la plaza de San Miguel Teotongo, Iztapalapa: platica con las vecinas y los vecinos, completa 6 misiones, vuela en realidad virtual sobre la Sierra de Santa Catarina y juega **Tejo** en el puesto de SECTEI.

Funciona en computadora, tableta y celular (en horizontal). Se puede instalar como app y jugar sin internet.

## Archivos

| Archivo | Para qué sirve |
|---|---|
| `index.html` | El juego completo (incluye Tejo y la música). |
| `manifest.webmanifest` | Permite instalarlo como app. |
| `sw.js` | Lo guarda en el dispositivo para jugar sin internet. |
| `icon-*.png` | Íconos de la app. |

## Publicarlo en GitHub Pages

1. Entra a <https://github.com> y presiona **New** para crear un repositorio. Ponle un nombre, por ejemplo `plaza-smt`, y márcalo como **Public**.
2. En el repositorio nuevo elige **Add file → Upload files**.
3. Arrastra **todos los archivos de esta carpeta** (no la carpeta, sino lo que tiene dentro) y presiona **Commit changes**.
4. Ve a **Settings → Pages**. En **Source** elige **Deploy from a branch**, rama **main**, carpeta **/ (root)**, y presiona **Save**.
5. Espera uno o dos minutos y recarga esa página: aparecerá tu dirección, por ejemplo `https://tu-usuario.github.io/plaza-smt/`.

## Instalarlo en celulares y tabletas

**Android (Chrome):** abre la dirección, toca **📲 Instalar en este dispositivo** en el menú del juego, o el menú **⋮ → Instalar app / Agregar a la pantalla principal**.

**iPhone y iPad (Safari):** abre la dirección, toca **Compartir** y luego **Agregar a inicio**.

La app queda con su ícono, se abre a pantalla completa y, después de abrirla una vez con internet, funciona sin conexión.

## Actualizar el juego

Sube el `index.html` nuevo con **Add file → Upload files** (reemplaza al anterior). Los dispositivos que ya lo tenían instalado descargan la versión nueva en segundo plano: la verán la **segunda vez** que lo abran con internet.

## Controles

- **Computadora:** WASD caminar · Mayús correr · Espacio saltar · E platicar · N mapa · M música · V vistas · Esc pausa.
- **Tableta y celular:** palanca a la izquierda para caminar (al borde corre) · arrastra a la derecha para mirar · botones Saltar, E (platicar), 📷 vistas, 🔍 zoom, 🎵 música, ❚❚ pausa · toca el minimapa para ver el mapa completo.

## Notas

- En tabletas y celulares el juego arranca en calidad **Normal**; se puede cambiar en el menú.
- El progreso de las misiones y los puntajes de Tejo se guardan en cada dispositivo. En el menú está **Reiniciar misiones** para eventos con varias personas.
- No necesita ningún otro archivo ni servidor: todo está dentro de `index.html`.
 
