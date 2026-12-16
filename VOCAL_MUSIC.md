# Super Robot Wars UX 0.9.0 — Optional vocal music / Música vocal opcional

[English](README.md) · [Español](README_UX_ES.md) · [Track list / Lista de canciones](BGM_TRACKS.md)

## English

1. Find the song you want to replace in the [track list](BGM_TRACKS.md). Pick one track or several. If you skip section 3, the game keeps its original soundtrack.
2. Open [μ-wave](https://kazuki-4ys.github.io/web_apps/mu-wave/), our recommended converter. Load your MP3, WAV or OGG. Choose **2 channels** for stereo and **BCSTM** as the output format.
3. For a battle theme that should repeat, enable looping. Set the loop start just after the intro and the end where the theme should repeat. Use the sample positions for your recording. Preview the transition and adjust it if you hear a pause or click.
4. Export the BCSTM and rename it to match the list exactly. Use `00.bcstm` for **Fly, Dunbine** or `01.bcstm` for **MY FATE**. Check that the extension appears only once. Renaming an MP3 does not convert it.
5. Select the loose BCSTM files together or place them at the top level of a single ZIP. For both examples, include just `00.bcstm` and `01.bcstm`. Use each number once and skip `18.bcstm`.
6. Open the UX patcher, select your clean decrypted Japanese game and translation language, then choose the files or ZIP in **3. Optional music**. Run **Check files** and **Rebuild translated game**. Save the output separately.
7. Test the selected songs in the game and listen through a loop. To change the selection, rebuild from the clean original again.

The patcher updates the sound archive from your copy of UX. You only supply the songs. Music goes into the rebuilt game. The separate DLC tool does not change the soundtrack.

## Español

1. Busca la canción que quieres reemplazar en la [lista de canciones](BGM_TRACKS.md). Puedes elegir una o varias. Si dejas vacía la sección 3, el juego conserva toda la música original.
2. Abre [μ-wave](https://kazuki-4ys.github.io/web_apps/mu-wave/), el conversor recomendado. Carga tu MP3, WAV u OGG. Elige **2 canales** para obtener sonido estéreo y **BCSTM** como formato de salida.
3. Si quieres que un tema de combate se repita, activa el bucle. Marca el inicio después de la introducción y el final donde deba volver a empezar la melodía. Usa las posiciones en muestras de tu grabación. Escucha la transición y ajusta los puntos si notas un silencio o un clic.
4. Exporta el BCSTM y usa el nombre exacto de la lista. Para **Fly, Dunbine** usa `00.bcstm` y para **MY FATE**, `01.bcstm`. Revisa que la extensión aparezca una sola vez. Cambiarle la extensión a un MP3 no lo convierte.
5. Selecciona juntos los archivos BCSTM sueltos o colócalos en la raíz de un solo ZIP. Para los dos ejemplos, basta con incluir `00.bcstm` y `01.bcstm`. Usa cada número una sola vez y omite `18.bcstm`.
6. Abre el parcheador de UX, selecciona el juego japonés original descifrado y el idioma de traducción. En **3. Música opcional**, elige los archivos o el ZIP. Comprueba los archivos, reconstruye el juego traducido y guarda el resultado por separado.
7. Prueba las canciones en el juego hasta escuchar cómo se repiten. Para cambiar la selección, vuelve a reconstruir el juego desde el original limpio.

El parcheador actualiza el archivo de sonido a partir de tu copia de UX. Solo necesitas aportar las canciones. La música queda integrada en el juego reconstruido. La herramienta independiente del DLC no modifica la banda sonora.
