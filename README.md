# RosePineMoon_Bitwig
Tema para Bitwig Studio inspirado en la paleta de colores [Rosé Pine Moon](https://rosepinetheme.com/palette/ingredients/).
Todos los colores del tema pertenecen a la paleta de Rosé Pine (variante Moon, más algunos tonos oscuros de la variante principal para fondos).

## Requisitos
- Bitwig Studio 6.x (probado en 6.1.7)
- [Bitwig Theme Editor](https://github.com/Berikai/bitwig-theme-editor) 2.5.0 o superior
- Java 8 o superior (64-bit)

## Instalación
1. Descarga [Bitwig Theme Editor](https://github.com/Berikai/bitwig-theme-editor/releases) y parchea tu `bitwig.jar` siguiendo sus instrucciones (**haz una copia de seguridad de `bitwig.jar` antes**).
2. Abre Bitwig Studio una vez para que se genere la carpeta de configuración del tema.
3. Descarga el archivo [`rosePineMoon.bte`](rosePineMoon.bte).
4. Reemplaza el archivo `theme.bte` de tu versión de Bitwig por el contenido de `rosePineMoon.bte`:

   | Sistema | Ruta |
   |---|---|
   | Windows | `%APPDATA%\.bitwig-theme-editor\versions\<versión>\theme.bte` |
   | macOS | `~/.bitwig-theme-editor/versions/<versión>/theme.bte` |
   | Linux | `~/.config/bitwig-theme-editor/versions/<versión>/theme.bte` |

   También puedes importarlo desde el editor en **File → Import file**.
5. Con Bitwig abierto, haz clic en el botón **Dashboard** o cambia el tamaño de la ventana para recargar el tema.

### Bitwig 5.x (formato antiguo)
El archivo [`rosePineMoon.json`](rosePineMoon.json) se mantiene para versiones anteriores del Theme Editor, pero el formato `.json` está **obsoleto**. Este archivo no incluye las claves nuevas de Bitwig 6 y no recibirá más mejoras.

## Notas del tema
- `Gradient: false` desactiva los degradados de la interfaz, para que los botones queden planos y uniformes.
- `Deactivated Overlay` usa el tono oscuro de Rosé Pine (`#191724`), así los dispositivos y pistas desactivados mantienen el tono del tema.
- Las líneas del beat grid usan Text y Muted con transparencia para que se distingan del fondo.

## Capturas
Configuración de las capturas en Bitwig:
- Medios tonos: 4%
- Nivel de negro: 92%
- Líneas de la rejilla: 63%

![Moon](img/moon.png)
![Mixer](img/mixer.png)
![TheGrid](img/the_grid.png)
![PianoRoll and Browser](img/pianoroll.png)

## Nota
Agregaré correcciones a medida que use el tema. 😊
