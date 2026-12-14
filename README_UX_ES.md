# Super Robot Wars UX — Traducción de fans al inglés y al español

[English](README.md)

Traducción de fans no oficial y gratuita al inglés y al español latinoamericano de **Super Robot Wars UX** para **Nintendo 3DS**, presentada por **Gyasuke**.

**Proyecto asistido por IA:** Este proyecto utiliza inteligencia artificial (IA) en la traducción, la revisión editorial y terminológica, la modificación del juego y el desarrollo de herramientas. Se informa del uso de IA por transparencia. La traducción continúa en revisión, y las pruebas y comentarios de la comunidad ayudan a identificar y corregir errores.

La traducción se distribuye mediante un **parcheador HTML sin conexión**. No se incluyen el juego ni el DLC: debes proporcionar tus propios archivos japoneses originales y descifrados.

**IMPORTANTE — Compatibilidad del navegador:** El parcheador HTML puede no funcionar correctamente en algunos navegadores, como **Brave**. Para evitar problemas durante la aplicación del parche, se recomienda expresamente usar la versión más reciente de **Microsoft Edge o Google Chrome**.

**Versión:** 0.8.1  
**Lanzamiento:** parche público del juego base; B057G26 es una versión experimental independiente con parcheo opcional del DLC  
**Edición compatible:** edición japonesa original de Nintendo 3DS — **0004000000078A00**  
**Idiomas de traducción:** inglés y español latinoamericano  
**Interfaz del juego:** inglés en ambas versiones.

**Archivo requerido:** imagen japonesa original, sin modificar y descifrada en formato CIA, CXI, CCI o 3DS. El CIA japonés v0 es el formato más probado. Para el DLC opcional, proporciona un CIA japonés descifrado independiente.
**IMPORTANTE: usa el juego base japonés original y sin modificar. La CIA v0 descifrada es la entrada más probada. No apliques el parche a una CIA de actualización oficial ni uses una actualización del juego instalada con la traducción: la compatibilidad con actualizaciones oficiales no se ha verificado. El DLC opcional es independiente y no es una actualización del juego.**


## Qué incluye

- Diálogos de historia y combate bilingües, con revisión contextual de las voces de los personajes, nombres y terminología.
- Diálogos ampliados sin depender de la cantidad original de bytes de la línea japonesa; siguen aplicándose límites de pantalla y almacenamiento.
- Menús, mensajes del sistema, comandos y nombres en inglés compartidos por ambas traducciones.
- Gráficos tácticos y narrativos, efectos de combate, títulos de capítulos y gráficos de inicio localizados; ajustes en la distribución de fragmentos animados.
- 244 rótulos de ubicación revisados, con información de lugar y habitación separada por `/` cuando corresponde.
- Terminología revisada, incluyendo Resolve, Predict y E-Wave, con comprobaciones compartidas con BX.
- Procesamiento sin conexión y mejoras de lectura de archivos, cálculo IVFC y procesamiento de datos en Android.

## Novedades de la versión experimental B057G26

- Fei como nombre corto de Fei-Yen HD y ambos rótulos de combate de Hallelujah.
- Textos de habilidades Cont. Action y Concentration; se conserva el cambio anterior de Hot Blood a Valor.
- Más nombres de rutas en intermission, encabezado de bono de Shoko y mensajes de compra y canje de DLC.
- Editores de nombres de pilotos y unidades traducidos, con campos separados para Agnes Berge y el apodo Arnie.

Estos cambios experimentales necesitan más pruebas de juego y no implican que todas las correcciones estén verificadas en el lanzamiento público 0.8.1.

## Instalación

1. Haz una copia de seguridad del juego japonés original y de tus partidas.
2. Extrae el ZIP del parcheador HTML descargado y abre el HTML en un navegador compatible y actualizado de computadora o Android.
3. Selecciona la imagen original, limpia y descifrada de UX (`.cia`, `.cxi`, `.cci` o `.3ds`).
4. Elige **English** o **Español latinoamericano**. La interfaz del juego permanece en inglés en ambos casos.
5. Usa **Check files** si deseas comprobar los archivos y luego **Rebuild translated game**. Mantén el navegador abierto y dispone de suficiente memoria y almacenamiento.
6. Abre el juego reconstruido en un emulador compatible o en una Nintendo 3DS con una configuración compatible.

**Importante:** empieza siempre con el juego japonés original y descifrado. Los lanzamientos son acumulativos. La ampliación de ubicaciones requiere reconstruir el juego completo; este parcheador no genera un ZIP independiente de LayeredFS.

### Parcheo opcional del DLC (B057G26, experimental)

Selecciona tu CIA japonés de DLC limpio y descifrado (ID `0004008C00078A00`), usa **Patch DLC CIA**, guarda el resultado e instálalo por separado. No se admiten DLC cifrados, incompletos ni previamente traducidos. La cobertura heredada incluye 48 entradas del catálogo y 138 objetivos en inglés de 47 misiones; los títulos de puzles conservan su prefijo japonés y Campaign Map 9 permanece en japonés. El catálogo y los objetivos están en inglés para ambas traducciones.

La reconstrucción de B057G24 se probó con un CIA de DLC descifrado en PC y restaura el orden de las misiones cuando corresponde; la instalación y el juego aún requieren pruebas. Conserva la región y el idioma japoneses. Si Get DLC produce un error de conexión, reinicia UX antes de abrir las estadísticas de unidad; el bloqueo histórico de esa secuencia no está confirmado como resuelto.

## Compatibilidad y pruebas

Marl completó una partida de una versión anterior eligiendo siempre la segunda opción de ruta. Las pruebas en Nintendo 3DS real confirmaron la traducción y la ampliación de ubicaciones en las escenas comprobadas. La narración de la Parte 3 y los gráficos del capítulo final recibieron comprobaciones específicas en ambos idiomas. B057G26 superó verificaciones de sintaxis y reconstrucción de recursos, incluyendo el ejecutable y los datos de ubicaciones; quedan pendientes la reconstrucción completa y las pruebas de las nuevas correcciones dentro del juego.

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
