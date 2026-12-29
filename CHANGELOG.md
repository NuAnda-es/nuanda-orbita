# Novedades de NuAnda Orbita

## 0.14.5

- Recarga del saldo de IA: los botones indican «5 € + IVA», «10 € + IVA» y «20 € + IVA».

## 0.14.4

- Si cancelas una solicitud pagada con saldo de IA, el mensaje explica qué se paga: el texto enviado y el trabajo ya hecho por el modelo.

## 0.14.3

- Acopla el chat como los paneles de Dreamweaver: arrástralo encima, debajo o al lado de los archivos, o déjalo como pestaña.
- La separación entre los archivos y el asistente se ve mejor.

## 0.14.2

- El asistente de IA está ahora debajo de los archivos del servidor, en la misma columna, y el código tiene más espacio.
- Haz clic en el título para cerrar el servidor o el chat: el que queda abierto ocupa toda la columna. Con el botón » se cierra la columna entera.
- También puedes separar el chat en una ventana propia, incluso en otra pantalla, y abrir o cerrar cada panel desde el menú Ventana.

## 0.14.0

- El asistente de IA tiene un diseño nuevo, con las líneas quitadas y añadidas en rojo y verde.
- También puedes hablar en lugar de escribir: pulsa el micrófono, habla y revisa el texto antes de enviarlo.
- La primera vez, y solo si lo aceptas, se descargan 252 MB desde huggingface.co; después el reconocimiento de voz funciona en tu ordenador y tu voz no se envía a nadie.

## 0.13.1

- El asistente de IA lee el archivo que tienes abierto, también con los cambios sin guardar: pregúntale qué hace o pídele un cambio.
- Modifica solo las líneas necesarias y te las enseña antes de aplicarlas.
- Las páginas enteras se abren en una pestaña nueva con la vista previa al lado.
- Los archivos con contraseñas, como configuration.php, no se envían solos.

## 0.12.0

- Asistente de IA con tu propia clave de Anthropic, OpenAI, Google Gemini, Mistral, Groq, DeepSeek, OpenRouter u otro servicio compatible con OpenAI. También con programas de tu ordenador, como Ollama.
- Cambios recientes: deshaces un archivo o un grupo entero.
- Archivos eliminados: Orbita guarda una copia de lo que borras en el servidor y puedes recuperarlo.
- Comprobación del sitio después de cada cambio, con aviso si deja de abrirse. Hace falta indicar la dirección pública del sitio.
- Copia de seguridad de la lista de sitios. Las contraseñas solo se incluyen si proteges el archivo con una contraseña.
- Una respuesta errónea del servidor de licencias ya no bloquea una licencia válida.

## 0.9.5

- Haz clic en el número de versión de la barra inferior para buscar actualizaciones.
- En Windows, actualización más segura: si algo falla, se conserva entera la versión anterior.

## 0.9.4

- Solo para Mac: mejora interna. Los sitios, las contraseñas y los ajustes se conservan.

## 0.9.3

- El aviso de una versión nueva aparece delante de las demás ventanas.

## 0.9.2

- Al terminar una actualización, Orbita lo confirma con una ventana, en Windows y en Mac.
- Actualización más fiable en Windows.

## 0.9.1

- Avisos de actualización más claros.

## 0.9.0

- Orbita te avisa cuando hay una versión nueva, la descarga y se actualiza sola. Hace falta una licencia completa.
- En Mac descarga el instalador y lo abre: el último paso lo haces tú.
- Nuevo instalador gráfico para Windows, con elección de idioma.

## 0.8.0

- Programa e instaladores en español, catalán e italiano. En Windows eliges el idioma al empezar la instalación; en Mac se usa el del sistema. Dentro del programa se cambia en Herramientas › Idioma.
- Archivos del servidor: sube archivos y carpetas, también arrastrándolos, crea carpetas, renombra, duplica, descarga y elimina carpetas vacías.
- La búsqueda de texto en el servidor es mucho más rápida.
- Aviso antes de publicar un archivo PHP con un error de sintaxis.
- Al abrir el programa vuelven las pestañas de la última vez, también el texto sin guardar tras un apagado inesperado.
- Abrir un archivo del sitio por su nombre (Ctrl+P), «Ver en línea» y abreviaturas Emmet.
- Si se corta la conexión con el servidor, Orbita se vuelve a conectar sola. Si no lo consigue, te avisa y tu versión se queda en la copia local.
- Los archivos recientes de un sitio se abren a partir de la versión que está en línea.
- Si la licencia caduca mientras trabajas, todavía puedes guardar el trabajo abierto. Un reloj del ordenador mal puesto y corregido después ya no bloquea una licencia válida.
- Buscar en el sitio: el reemplazo con expresión regular cambia exactamente las líneas que se muestran.
- Si cancelas la comparación al guardar, la pestaña sigue marcada como pendiente de guardar.

## 0.6.3

- Buscar en el sitio: «Cerrar» o la tecla Esc cierran la ventana y detienen la búsqueda al momento.
- Clic derecho con Cortar, Copiar, Pegar y Seleccionar todo en todos los campos del programa y en el texto seleccionado.

## 0.6.2

- Ayuda › Información muestra «Programa activado», el tipo de licencia, la fecha de caducidad y cuántos días faltan.
- Con la licencia anual ya no aparecen el campo del código ni el botón «Comprar».
- Con la licencia de prueba hay un enlace para introducir el código comprado.

## 0.6.1

- Pantalla de activación más sencilla: un solo campo para el código, de prueba o de licencia, y un solo botón «Comprar» que abre la página de compra.
- Después de activar, el programa muestra si la licencia es de prueba, con su fecha de caducidad, o anual.

## 0.6.0

- NuAnda Orbita se activa con un código de licencia: la prueba gratis de 3 días o la licencia anual.
- Al terminar la prueba el programa se bloquea hasta que introduces un código de licencia, también sin conexión a internet.
- Con la licencia anual, el botón «Actualizar» descarga e instala la nueva versión del programa.
- Nuevo menú Herramientas › Introducir código.

## 0.5.18

- Buscar en el sitio: el nombre de cada archivo encontrado abre el archivo del servidor en la primera línea encontrada, y cada línea de resultado lo abre justo en esa línea.

## 0.5.17

- Buscar en el sitio funciona también en los alojamientos SFTP que limitan el acceso a tu carpeta (por ejemplo /public_html), donde antes podía devolver 0 resultados.
- En los sitios FTP la búsqueda es más rápida y recorre todo el sitio, también las carpetas de las plantillas de Joomla.
- La búsqueda empieza siempre desde la raíz del sitio, no desde la carpeta abierta en el panel de archivos.
- Nuevo botón «Buscar en el sitio» en la barra, con el avance de la búsqueda a la vista.

## 0.5.16

- Buscar y reemplazar en los archivos del servidor (Ctrl+Mayús+F). En los sitios SFTP la búsqueda la hace el propio servidor y, antes de cada reemplazo, Orbita guarda la versión anterior del archivo.
- Versiones anteriores de cada archivo del servidor: las últimas 30, con comparación y botón para restaurarlas en el servidor.
- Aviso cuando un archivo abierto cambia en el servidor, con las opciones de comparar, recargarlo desde el servidor o ignorar el cambio.
- Botón «Abrir un archivo…» en la pantalla de inicio.

## 0.5.15

- Archivos recientes: los últimos 10 archivos abiertos o guardados, que se conservan después de reiniciar. Los que se mueven o se borran salen de la lista, y la lista se puede vaciar.

## 0.5.14

- Guardar sobrescribe directamente los archivos abiertos desde el ordenador; «Guardar como» sigue disponible para elegir otra ubicación.
- Los perfiles de conexión dañados ya no se borran: se recuperan los que se pueden y se guarda una copia del archivo estropeado.
- Con finales de línea mezclados se conserva el más frecuente, con un aviso.
- Publicar ya no sustituye un enlace simbólico del servidor.
