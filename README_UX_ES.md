# Super Robot Wars UX — Traducción de fans al inglés y al español

[Publicación 0.9.0](https://github.com/gabalva98-hub/Super-Robot-Wars-UX-3DS-English-Spanish-translation---AI-Assisted/releases/tag/0.9.0) · [Estado de todos los proyectos](https://github.com/gabalva98-hub/My-projects-status)

[Descargar SRWUX_0.9.0_Patcher_EN_ES.zip](https://github.com/gabalva98-hub/Super-Robot-Wars-UX-3DS-English-Spanish-translation---AI-Assisted/releases/download/0.9.0/SRWUX_0.9.0_Patcher_EN_ES.zip)

[English](README.md)

Traducción de fans no oficial y gratuita al inglés y al español latinoamericano de **Super Robot Wars UX** para **Nintendo 3DS**, presentada por **Gyasuke**.

**Proyecto asistido por IA:** Este proyecto utiliza inteligencia artificial (IA) en la traducción, la revisión editorial y terminológica, la modificación del juego y el desarrollo de herramientas. Se informa del uso de IA por transparencia. La traducción continúa en revisión, y las pruebas y comentarios de la comunidad ayudan a identificar y corregir errores.

La traducción se distribuye mediante un **parcheador HTML sin conexión**. No se incluyen el juego ni el DLC: debes proporcionar tus propios archivos japoneses originales y descifrados.

**IMPORTANTE — Compatibilidad del navegador:** El parcheador HTML puede no funcionar correctamente en algunos navegadores, como **Brave**. Para evitar problemas durante la aplicación del parche, se recomienda expresamente usar la versión más reciente de **Microsoft Edge o Google Chrome**.

**Versión:** 0.9.0  
**Compilación** — B057G27 · DLC V8 · Vocal Auto 1 · 16 de diciembre de 2026  
**Edición compatible:** edición japonesa original de Nintendo 3DS — **0004000000078A00**  
**Idiomas de traducción:** inglés y español latinoamericano  
**Interfaz del juego:** inglés en ambas versiones.

**Archivo requerido:** imagen japonesa original, sin modificar y descifrada en formato CIA, CXI, CCI o 3DS. El CIA japonés v0 es el formato más probado. Para el DLC opcional, proporciona un CIA japonés descifrado independiente.
**IMPORTANTE: usa el juego base japonés original y sin modificar. La CIA v0 descifrada es la entrada más probada. No apliques el parche a una CIA de actualización oficial ni uses una actualización del juego instalada con la traducción: la compatibilidad con actualizaciones oficiales no se ha verificado. El DLC opcional es independiente y no es una actualización del juego.**


## Capturas de pantalla

**Nota sobre las fuentes:** Los defectos de visualización de las fuentes que a veces se observan en emuladores de 3DS se deben al renderizado del emulador, no al parche de traducción. En una Nintendo 3DS real, las fuentes se muestran correctamente en las pantallas probadas.

Capturas reales de la versión 0.9.0 ejecutada en Azahar 2126.2 a resolución nativa.

| Pantalla de título | Historia en inglés | Historia en español latinoamericano |
| --- | --- | --- |
| ![Pantalla de título](screenshots/title.png) | ![Diálogo en inglés](screenshots/story-en.png) | ![Diálogo en español](screenshots/story-es.png) |

### Nintendo 3DS real

Capturas proporcionadas desde una consola física, con diálogos en español latinoamericano y la interfaz en inglés.

| Diálogo de historia | Diálogo de combate | Intermisión |
| --- | --- | --- |
| ![Diálogo de historia en hardware real](screenshots/hardware-story-es.webp) | ![Diálogo de combate en hardware real](screenshots/hardware-battle-es.webp) | ![Intermisión en hardware real](screenshots/hardware-intermission.webp) |

## Qué incluye

- Diálogos de historia y combate bilingües, con revisión contextual de las voces de los personajes, nombres y terminología.
- Diálogos ampliados sin depender de la cantidad original de bytes de la línea japonesa; siguen aplicándose límites de pantalla y almacenamiento.
- Menús, mensajes del sistema, comandos y nombres en inglés compartidos por ambas traducciones.
- Gráficos tácticos y narrativos, efectos de combate, títulos de capítulos y gráficos de inicio localizados; ajustes en la distribución de fragmentos animados.
- 244 rótulos de ubicación revisados, con información de lugar y habitación separada por `/` cuando corresponde.
- Terminología revisada, incluyendo Resolve, Predict y E-Wave, con comprobaciones compartidas con BX.
- Procesamiento sin conexión y mejoras de lectura de archivos, cálculo IVFC y procesamiento de datos en Android.

## Novedades de la versión 0.9.0

- El mismo parcheador incluye la traducción, la música opcional y una herramienta independiente para el DLC.
- Puedes reemplazar hasta 31 canciones. El parcheador genera el archivo de sonido desde tu juego y conserva las pistas que omitas.
- El DLC V8 comprueba los archivos internos legibles y recalcula los hashes de salida. Admite diferencias en los metadatos de descifrado y misiones ordenadas por número o por nombre de archivo.

### Correcciones anteriores incluidas desde B057G26

- Fei como nombre corto de Fei-Yen HD y ambos rótulos de combate de Hallelujah.
- Textos de habilidades Cont. Action y Concentration; se conserva el cambio anterior de Hot Blood a Valor.
- Más nombres de rutas en intermission, encabezado de bono de Shoko y mensajes de compra y canje de DLC.
- Editores de nombres de pilotos y unidades traducidos, con campos separados para Agnes Berge y el apodo Arnie.



## Instalación

1. Haz una copia de seguridad del juego japonés original y de tus partidas.
2. Extrae el ZIP `SRWUX_0.9.0_Patcher_EN_ES.zip` descargado y abre el HTML en un navegador compatible y actualizado de computadora o Android.
3. Selecciona la imagen original, limpia y descifrada de UX (`.cia`, `.cxi`, `.cci` o `.3ds`).
4. Elige **English** o **Español latinoamericano**. La interfaz del juego permanece en inglés en ambos casos. Si deseas personalizar la música, selecciona tus canciones en la sección 3 antes de reconstruir el juego.
5. Usa **Check files** si deseas comprobar los archivos y luego **Rebuild translated game**. Mantén el navegador abierto y dispone de suficiente memoria y almacenamiento.
6. Abre el juego reconstruido en un emulador compatible o en una Nintendo 3DS con una configuración compatible.

**Importante:** empieza siempre con el juego japonés original y descifrado. Los lanzamientos son acumulativos. La ampliación de ubicaciones requiere reconstruir el juego completo; este parcheador no genera un ZIP independiente de LayeredFS.

## Música personalizada y DLC opcionales

### Cómo preparar y aplicar la música

[Tutorial completo](VOCAL_MUSIC.md) · [Lista de las 31 canciones](BGM_TRACKS.md)

1. Busca las canciones que quieres reemplazar en la lista. Deja vacía la sección 3 para conservar toda la música original.
2. Convierte tu MP3, WAV u OGG a BCSTM estéreo con [μ-wave](https://kazuki-4ys.github.io/web_apps/mu-wave/), el conversor recomendado. Ajusta el bucle de los temas que quieras repetir.
3. Usa los nombres exactos de la lista, como `00.bcstm` para Fly, Dunbine. Omite `18.bcstm`.
4. Selecciona las pistas sueltas o un ZIP en la sección 3 antes de reconstruir el juego. El parcheador actualiza automáticamente el archivo de sonido y conserva las pistas que omitas.

### Parcheo opcional del DLC (V8, experimental)

Selecciona tu CIA japonés de DLC limpio y descifrado (ID `0004008C00078A00`), usa **Patch DLC CIA**, guarda el resultado e instálalo por separado. No se admiten DLC cifrados, incompletos ni previamente traducidos. La cobertura heredada incluye 48 entradas del catálogo y 138 objetivos en inglés de 47 misiones; los títulos de puzles conservan su prefijo japonés y Campaign Map 9 permanece en japonés. El catálogo y los objetivos están en inglés para ambas traducciones.

La reconstrucción de B057G24 se probó con un CIA de DLC descifrado en PC y restaura el orden de las misiones cuando corresponde; la instalación y el juego aún requieren pruebas. Conserva la región y el idioma japoneses. Si Get DLC produce un error de conexión, reinicia UX antes de abrir las estadísticas de unidad; el bloqueo histórico de esa secuencia no está confirmado como resuelto.

## Compatibilidad y pruebas

Marl completó una partida de una versión anterior eligiendo siempre la segunda opción de ruta. Las pruebas en Nintendo 3DS real confirmaron la traducción y la ampliación de ubicaciones en las escenas comprobadas. La narración de la Parte 3 y los gráficos del capítulo final recibieron comprobaciones específicas en ambos idiomas. Se completaron las dos reconstrucciones del CIA japonés v0, en inglés con una canción y en español con las 31. Se verificó el contenido de ambas salidas. El DLC V8 se probó con misiones simuladas. Falta comprobar la reproducción y el DLC dentro del juego.

El japonés original es la referencia de significado y contexto. Se consultan la terminología oficial y Akurasu como referencias. No se importan automáticamente traducciones externas. Las verificaciones automáticas no sustituyen la revisión editorial ni las pruebas de juego.

## Limitaciones conocidas y reportes de errores

- Algunos indicadores pequeños de predicción de combate pueden seguir en japonés; ciertos gráficos narrativos, nombres y rótulos requieren más ajustes de alineación o recorte.
- No se han comprobado exhaustivamente todas las rutas, escenas opcionales y combinaciones de final de juego.
- El DLC es experimental. Las partidas antiguas pueden conservar nombres en caché; respalda tus datos antes de actualizar.

Al reportar un problema, indica versión, idioma, emulador o consola, capítulo y ruta, pantalla o diálogo afectado y pasos para reproducirlo. Las capturas, videos cortos y partidas pertinentes son útiles. **No incluyas ROM, DLC ni archivos de BIOS en los reportes.**

## Créditos

**Presentación y coordinación del proyecto:** Gyasuke.

- **Theoldnile** — pruebas y comentarios.
- **Marl** — completó una partida eligiendo la segunda opción en cada división de rutas.
- **Akurasu y terminología oficial de Super Robot Wars** — recursos de referencia.

Gracias a todas las personas que prueban la traducción y reportan errores.

## Distribución

Esta es una **traducción de fans no oficial y sin fines comerciales**. No está afiliada ni respaldada por Bandai Namco ni por otros titulares de derechos. El juego, sus personajes, música y marcas pertenecen a sus respectivos propietarios.

**El parche es gratuito. No se debe vender ni colocar detrás de un muro de pago. Si pagaste por él, te estafaron; el proyecto no autoriza a nadie a cobrar por este parche.**

No se distribuyen copias del juego, DLC ni archivos de BIOS. Debes aportar tus propios archivos originales.

---

¡Gracias por jugar Super Robot Wars UX en inglés o español!
