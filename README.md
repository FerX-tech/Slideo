# Slideo

Editor de presentaciones en un solo archivo HTML. Sin instalación ni cuentas: tus presentaciones se guardan en tu navegador.

[![Tráiler de Slideo](docs/portada.jpg)](docs/trailer.mp4)

*Haz clic en la imagen para ver el tráiler.*

## Cómo usarlo

Descarga [`index.html`](index.html) y ábrelo en el navegador.

Las fuentes y los iconos se cargan de Internet. Sin conexión la app funciona (menos la edición entre dos), pero con la letra del sistema y sin iconos.

## Qué incluye

![Editor de Slideo](docs/editor.jpg)

- **Editor**: mover, redimensionar y girar elementos con guías, selección múltiple, capas, deshacer y rehacer, y paleta de comandos.
- **Elementos**: texto, imágenes, iconos, formas, gráficos animados, vídeos de YouTube, stickers, código, botones y post-its.
- **Diseño**: temas, 15 diseños de diapositiva, 13 animaciones de entrada y 11 transiciones.
- **Presentación**: láser, lápiz, rotulador, foco, lupa, notas, cronómetro, vista general y confeti.
- **Edición en directo**: dos personas a la vez en la misma presentación, sin cuentas.
- **Encuestas**: votos con clic o con las teclas `1` a `4`.
- **Plantillas**: pitch, clase, informe, quiz y portfolio.
- **Exportación**: HTML autónomo que se presenta en cualquier navegador.

## Editar entre dos

1. Abre una presentación, pulsa **Compartir** y empieza la sesión.
2. Envía el enlace o el código de 12 letras y números a la otra persona.
3. La otra persona abre el enlace, o pulsa **Unirse con código** en el inicio.

Podéis escribir a la vez, incluso en el mismo texto. Cada persona ve el cursor de la otra, y deshacer solo afecta a los cambios propios. Al terminar, las dos conserváis una copia.

- El enlace solo aparece si Slideo está en una dirección web. Si abres el archivo desde tu ordenador, usa el código.
- La pestaña de quien crea la sala tiene que seguir abierta.
- Los navegadores se conectan directamente y de forma cifrada (WebRTC). El servidor público de [PeerJS](https://peerjs.com) solo se usa para encontrarse y, si la red lo exige, para reenviar los datos cifrados.
- Algunas redes de empresa o de centros educativos bloquean este tipo de conexión.

## En el móvil

Funciona en el navegador de teléfonos y tabletas Android, sin instalar nada.

- Toca un texto para escribir y arrastra los elementos con el dedo.
- Pellizca para ampliar el lienzo y mantén pulsado un elemento para ver sus opciones.
- Al presentar, desliza para cambiar de diapositiva.

## Atajos principales

| Atajo | Acción |
| --- | --- |
| `Ctrl` + `K` | Paleta de comandos |
| `F5` | Presentar desde el principio |
| `Ctrl` + `Enter` | Presentar desde la diapositiva actual |
| `Ctrl` + `D` | Duplicar la selección |
| `?` | Ver todos los atajos |

## Tus datos

Las presentaciones viven en el almacenamiento local del navegador. Si borras los datos del sitio, se pierden: exporta las que quieras conservar.

## Código de terceros

Incluye [PeerJS](https://github.com/peers/peerjs) 1.5.5, con licencia MIT ([texto](LICENSE-peerjs.txt)).
