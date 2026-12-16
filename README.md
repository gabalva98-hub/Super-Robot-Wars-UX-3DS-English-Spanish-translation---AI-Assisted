# Super Robot Wars UX — English & Spanish Fan Translation

[Release 0.9.0](https://github.com/gabalva98-hub/Super-Robot-Wars-UX-3DS-English-Spanish-translation---AI-Assisted/releases/tag/0.9.0) · [All project updates](https://github.com/gabalva98-hub/My-projects-status)

[Download SRWUX_0.9.0_Patcher_EN_ES.zip](https://github.com/gabalva98-hub/Super-Robot-Wars-UX-3DS-English-Spanish-translation---AI-Assisted/releases/download/0.9.0/SRWUX_0.9.0_Patcher_EN_ES.zip)

[Español](README_UX_ES.md)

An unofficial, free English and Latin American Spanish fan translation of **Super Robot Wars UX** for **Nintendo 3DS**, presented by **Gyasuke**.

**AI-assisted project:** This project makes use of artificial intelligence (AI) in translation, editorial and terminology review, ROM hacking, and tool development. The use of AI is disclosed for transparency. The translation remains under review, and community testing and feedback help identify and correct errors.

The translation is distributed through an **offline HTML patcher**. The game and DLC are not included: you must provide your own original decrypted Japanese game files.

**IMPORTANT — Browser compatibility:** The HTML patcher may not work correctly in some browsers, such as **Brave**. To avoid patching issues, the latest version of **Microsoft Edge or Google Chrome** is strongly recommended.

**Version:** 0.9.0  
**Build** — B057G27 · DLC V8 · Vocal Auto 1 · December 16, 2026  
**Supported edition:** Original Japanese Nintendo 3DS release — **0004000000078A00**  
**Translation languages:** English and Latin American Spanish  
**Game interface:** English in both versions.

**Required file:** an unmodified, decrypted Japanese game image in CIA, CXI, CCI or 3DS format. The Japanese v0 CIA is the best-tested input. For optional DLC patching, supply a separate decrypted Japanese DLC CIA.
**IMPORTANT: Use the original, unmodified Japanese base game. The decrypted v0 CIA is the best-tested input. Do not apply the patch to an official update CIA or use an installed game update with the translation: compatibility with official game updates has not been verified. The optional DLC is separate and is not a game update.**


## Screenshots

**Font rendering note:** The font rendering artifacts sometimes visible in 3DS emulators are caused by the emulator's rendering, not by the translation patch. On real Nintendo 3DS hardware, the fonts display correctly in the tested screens.

Actual screenshots of version 0.9.0 running in Azahar 2126.2 at native resolution.

| Title screen | English story | Latin American Spanish story |
| --- | --- | --- |
| ![Title screen](screenshots/title.png) | ![English story dialogue](screenshots/story-en.png) | ![Spanish story dialogue](screenshots/story-es.png) |

### Real Nintendo 3DS hardware

Screenshots provided from a physical console, showing Latin American Spanish dialogue and the English interface.

| Story dialogue | Battle dialogue | Intermission |
| --- | --- | --- |
| ![Story dialogue on real hardware](screenshots/hardware-story-es.webp) | ![Battle dialogue on real hardware](screenshots/hardware-battle-es.webp) | ![Intermission on real hardware](screenshots/hardware-intermission.webp) |

## What's included

- Bilingual story and battle dialogue, with ongoing contextual review of character voices, names and terminology.
- Expanded dialogue no longer bound by the Japanese line's byte count; screen width and storage limits still apply.
- English menus, system messages, commands and names shared between both translations.
- Localized tactical and narrative graphics, battle effects, chapter-title cards and startup artwork, with layout improvements for animated text fragments.
- 244 revised location labels, including place and room information separated by `/` where appropriate.
- Revised terminology, including Resolve, Predict and E-Wave, and shared name checks with BX.
- Offline processing and improvements to Android file reading, IVFC calculation and translation-data processing.

## Changes in 0.9.0

- One offline patcher combines the base translation, optional music and separate DLC tool.
- Add any of 31 tracks. The patcher builds the sound archive from your game and preserves tracks you skip.
- DLC V8 checks readable internal content and rebuilds the output hashes. It accepts differences in decryption metadata and supports numeric and filename mission order.

### Earlier fixes included from B057G26

- Short name Fei for Fei-Yen HD and both combat name labels for Hallelujah.
- Revised Cont. Action and Concentration skill text, retaining the earlier change from Hot Blood to Valor.
- Additional intermission route labels, Shoko's bonus heading and DLC purchase/redemption prompts.
- Localized pilot and unit name editors, including separate fields for Agnes Berge and the Arnie nickname.



## Installation

1. Back up the original Japanese game and your save data.
2. Extract the downloaded ZIP `SRWUX_0.9.0_Patcher_EN_ES.zip` and open the HTML file in an up-to-date compatible desktop or Android browser.
3. Select the original, clean, decrypted Japanese UX game image (`.cia`, `.cxi`, `.cci`, or `.3ds`).
4. Choose **English** or **Español latinoamericano**. The game interface remains English in both versions. For custom music, select your tracks in section 3 before rebuilding.
5. Use **Check files** if desired, then **Rebuild translated game** and save the output. Allow enough memory and storage and keep the browser open.
6. Use the rebuilt game in a compatible emulator or on a compatible Nintendo 3DS setup.

**Important:** always start from the clean original decrypted game. Releases are cumulative. A full game rebuild is needed for expanded location data; this patcher does not produce a separate LayeredFS ZIP.

## Optional custom music and DLC

### Preparing music and applying it

[Full tutorial](VOCAL_MUSIC.md) · [All 31 filenames](BGM_TRACKS.md)

1. Find the songs you want to replace in the list. Leave section 3 empty to keep the original soundtrack.
2. Convert your MP3, WAV or OGG to stereo BCSTM with [μ-wave](https://kazuki-4ys.github.io/web_apps/mu-wave/), our recommended converter. Set loop points for repeating tracks.
3. Use the exact filenames from the list, such as `00.bcstm` for Fly, Dunbine. Skip `18.bcstm`.
4. Select the loose tracks or one ZIP in section 3 before rebuilding. The patcher updates the sound archive automatically and keeps all omitted tracks.

### Optional DLC patching (V8, experimental)

Select your own clean decrypted Japanese DLC CIA (title ID `0004008C00078A00`), choose **Patch DLC CIA**, save the output and install it separately. Encrypted, incomplete or already translated DLC is not supported. The inherited DLC coverage includes 48 catalog entries and 138 English objective texts across 47 missions; puzzle titles retain their Japanese prefix and Campaign Map 9 remains in Japanese. DLC catalog and objective text is English for both game languages.

The B057G24 rebuild was tested on a PC-decrypted DLC CIA and restores mission ordering when needed; installation and gameplay require further testing. Retain Japanese region/language settings. If Get DLC causes a connection error, restart UX before opening unit statistics; the historical crash after that sequence is not confirmed fixed.

## Compatibility and testing

Marl completed an earlier full playthrough, consistently choosing the second route option. Real Nintendo 3DS testing confirmed the underlying translation and expanded location labels in the tested scenes. Part 3 narration and final chapter graphics received targeted checks in both languages. Both CIA rebuilds completed with the Japanese v0 game, English with one track and Spanish with all 31. The outputs passed content checks. DLC V8 was tested with simulated mission sets. Playback and DLC gameplay still need verification.

The Japanese game is the reference for meaning and context. Established official terminology and Akurasu are consulted as references. External translations are not automatically imported. Automated validation is not a substitute for editorial review and real gameplay.

## Known limitations and bug reports

- Small battle prediction indicators may still appear in Japanese; some narrative graphics, names and labels may require additional alignment or cropping adjustments.
- Alternate routes, optional scenes and late-game combinations have not been exhaustively tested.
- DLC support is experimental. Earlier save data can retain cached names; back up saves before updating.

Report the patch version, language, emulator or console, chapter and route, affected screen or dialogue and reproduction steps. Screenshots, short videos and relevant saves are helpful. **Do not include ROM, DLC or BIOS files in bug reports.**

## Credits

**Project presentation and coordination:** Gyasuke.

- **Theoldnile** — testing and feedback.
- **Marl** — completed a full playthrough, choosing the second route option at each split.
- **Akurasu and official Super Robot Wars terminology** — reference resources.

Thank you to everyone who tests the translation and reports issues.

## Distribution

This is an **unofficial, non-commercial fan translation**. It is not affiliated with or endorsed by Bandai Namco or other rights holders. The game, characters, music and trademarks belong to their respective owners.

**The patch is free. It must not be sold or placed behind a paywall. If you paid for it, you were scammed; the project does not authorize anyone to charge for this patch.**

No game copies, DLC or BIOS files are distributed. You must provide your own original game files.

---

Thank you for playing Super Robot Wars UX in English or Spanish!
