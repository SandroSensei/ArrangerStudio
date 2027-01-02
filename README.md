# ArrangerStudio

🌐 **Website: [www.arrangerstudio.it](https://www.arrangerstudio.it/en/)**. Try it and listen to it right on the page.

🇮🇹 [Leggi in italiano](README.it.md)

An arranger for Windows: it plays **Yamaha styles** (`.sty`, `.prs`, `.sst`...) and **Korg Pa styles** (`.STY`, `.stg`) following the chords you play
on a MIDI keyboard, with intros, Main A-D variations, fills, breaks and endings.

This page only holds the **versions to download** (the source code is not public). ArrangerStudio is free and is
a trial version: see [License](#license).

> **The program is in Italian for now.** Most of the buttons you need to play are the usual ones (INTRO, MAIN A-D,
> ENDING, START/STOP, TEMPO, TRANSPOSE, MIXER). The others are translated in [Italian buttons](#italian-buttons).

## Quick guide (PDF)

From the first start to your first chord, mostly with pictures. It translates the Italian buttons too:
**[English](https://www.arrangerstudio.it/guide/arrangerstudio-guide-en.pdf)** · **[中文](https://www.arrangerstudio.it/guide/arrangerstudio-guide-zh.pdf)** · **[Italiano](https://www.arrangerstudio.it/guide/arrangerstudio-guida-it.pdf)**

## Video guide

[![Watch the ArrangerStudio video guide on YouTube](https://img.youtube.com/vi/2yTqYRLJ44I/maxresdefault.jpg)](https://youtu.be/2yTqYRLJ44I)

**[Watch the guide on YouTube](https://youtu.be/2yTqYRLJ44I)** (about five and a half minutes, in Italian with English subtitles):
how to download and start the program, set up audio and MIDI, play with styles, add your own sounds and create a style
from a MIDI song.

## What makes it different

**Play the piano as you always do.** On the full keyboard you play the chord with one hand, wherever you like. You can
improvise above it and the chord stays put. With the sustain pedal it understands arpeggios too (beta).

**Break On Velocity.** Hit a key of the chord harder and the drums play the break until the end of the bar. No button to
look for. How hard is up to you.

**It understands Yamaha Mega Voices.** Many styles are written for special guitars and basses that play odd notes with
ordinary sounds. ArrangerStudio recognizes them, gives them to the right instrument and leaves out the stray noises. They
are not the original Yamaha sounds, but the part sounds like a guitar again.

**The song sheet follows you (beta).** Open lyrics and chords, play, and the sheet moves on with you. If you make a
mistake, it waits. You can also link a style to each song and open them together.

**From a MIDI song to a style.** Open a `.mid` or `.kar` file: it finds the sections, chords and instruments and makes a
style that follows your chords. Faithful to the song or generic.

**Every style remembers.** Volumes, sounds and plugins stay as you left them, style by style.

## New in beta

Since 1.3 it also plays **Korg Pa styles**: add a `.STY` bank and all its styles appear in the list.
Since 1.3.2 it reads many more banks, and **Pa5X** styles (`.stg`) too.
Since 1.2 the **song sheet** follows the chords you play, you can assign the controls to the **buttons on your keyboard**, and
there is **Sync Stop**. We are still testing them: if something goes wrong, write to us.
**[Video](https://youtu.be/YCdfs2IvHzs)** (in Italian with English subtitles) · they are all in the [PDF guide](https://www.arrangerstudio.it/guide/arrangerstudio-guide-en.pdf).

## Download

Go to **[Releases](https://github.com/SandroSensei/ArrangerStudio/releases)** and download `ArrangerStudio_1.3.2.zip`
(about 110 MB; current version: **1.3.2**, see [what's new](https://github.com/SandroSensei/ArrangerStudio/releases/latest)).
Unzip it wherever you like (for example in Documents) and start `ArrangerStudio.exe`: there is nothing to install.

For **15 days** the whole program works without a code. After that you need an **activation code**, free for now: click
"Prova gratuita" at the top, send Sandro Folco your PC code (the "Scrivi l'email" button prepares the message), paste
the code you receive in the same window and click "Attiva". You can also ask for it right away.

From 0.9.9 on, the program **updates itself**: when a new version is out, the "AGGIORNA" (update) button appears, and it
downloads only the parts that changed.

The program is not digitally signed, so Windows may show "Windows protected your PC". Click "More info" and then
"Run anyway".

## Getting started

1. Connect your MIDI keyboard and switch it on **before** you start the program.
2. Open IMPOSTAZIONI (settings) and choose your keyboard ("Tastiera MIDI") and your audio output ("Uscita audio"). If you
   have an ASIO driver, choose it: the latency is lower. You only do this once.
3. Go back to SUONA (play) and click STILI (styles). "Aggiungi file" adds your own style files, "Aggiungi cartella" a whole
   folder. Yamaha and Korg styles are not included, but three demo styles let you try the program right away.
4. Pick a style, click "Carica" (load) and play a chord: the band starts with you.

## Features

- Recognizes chords from your MIDI keyboard (full keyboard or split) and changes chord on the beat. On the full keyboard
  you can improvise above the chord without changing it.
- Intro, Main A-D with a fill for each one (press the playing Main again to hear it), Break (with its button or by playing hard: **Break On Velocity**), Ending, Sync Start (which you can turn off), Transpose, Tempo and Tap.
- **Melody**: if your MIDI keyboard has no sounds of its own, it can play one of 128 General MIDI sounds or your own VST3 plugin along with
  the style, on the right side of the split or on the whole keyboard, with sustain pedal, pitch bend and modulation (there are two wheels on the screen too).
- **Korg Pa styles** (beta): each `.STY` bank appears in the list with all its styles; Pa5X styles (`.stg`) can be added one by one or as a folder.
- **Song sheets** (beta): lyrics and chords from a PDF or a text; the sheet moves on with the chords you play.
- **MIDI buttons** (beta): Main, Intro, Ending, Break and the other controls from buttons, pads or pedals.
- **Sync Stop** (beta), and on the full keyboard the **sustain pedal** reads arpeggios too (beta).
- Three original demo styles included (Pop, Ballad and Bossa). Yamaha and Korg styles are not included: use your own.
- Sounds included: the GeneralUser GS SoundFont (all the General MIDI instruments and the drum kits), with EQ,
  compression, chorus, a guitar amp and a rotary speaker for the organ.
- **Your own SoundFonts**: add your `.sf2` files in order of priority; GeneralUser GS plays whatever is missing.
- **Optional VST3 instruments**: for each instrument family (drums, bass, piano, guitars, strings, pads, winds...) you
  can choose one of your plugins, for example Kontakt with your libraries. With "Solo stile" (this style only), a style
  can have its own plugin, kit or sound.
- Style browser with preview, search (name, folder or BPM), categories, Favorites and Recent. It also works by touch.
- A mixer for each part, saved for every style, with the melody volume too. The sliders work by touch.
- **Style from a MIDI song**: opens a `.mid` or `.kar` file, recognizes its sections, chords and instruments, and
  creates a style that is either faithful to the song or generic.

## Italian buttons

| In the program | Meaning |
|---|---|
| Tastiera MIDI / Uscita audio | MIDI keyboard / Audio output |
| Suona / Impostazioni / Stili | Play / Settings / Styles |
| Pannello ASIO / Cerca di nuovo | ASIO driver panel (buffer and latency) / Search again |
| Attiva / Esci | Activate / Exit |
| Prova gratuita: restano ... giorni | Free trial: ... days left |
| Aggiorna adesso / Più tardi | Update now / Later |
| Cerca stile o BPM | Search by style or BPM |
| Preferiti / Recenti / Tutti | Favorites / Recent / All |
| Carica / Chiudi | Load / Close |
| Aggiungi file / Aggiungi cartella / Elimina | Add files / Add a folder / Delete |
| Cambia cartella | Choose your styles folder |
| Crea da MIDI | Create a style from a MIDI song |
| Accordi: Split / Full | Chords: split / full keyboard |
| Punto di split | Split point |
| Cambio accordo: Subito / Al battito / Mezzo battito | Chord change: at once / on the beat / on the half beat |
| Break con la forza | Break triggered by velocity |
| Melodia / Cambia suono | Melody / Change sound |
| Effetti: accesi / spenti | Effects: on / off |
| Cerca aggiornamenti | Check for updates |
| Spartito / Canzoni | Song sheet / Songs |
| Apri file / Incolla / Correggi | Open a file / Paste / Edit |
| Segui / Poi | Follow my chords / Next chord |
| Tonalità / Testo | Key / Text size |
| Associa / Togli stile | Link this style / Remove the link |
| Assegna i pulsanti / Impara | Assign the MIDI buttons / Learn |
| Pedale negli accordi | Sustain pedal helps chord recognition |
| Solo stile (VST window) | This style only |

## Requirements

- Windows 10 or 11, 64-bit, 4 GB of RAM (more with sampled VST instruments)
- a MIDI keyboard (the PC keyboard is enough to try it)
- a sound card; with an ASIO driver the latency is lower

## Feedback

Please report problems and suggestions on the **[Issues](https://github.com/SandroSensei/ArrangerStudio/issues)** page,
in English or Italian. If the audio stops because of an error, attach the file `%TEMP%\ArrangerStudio.log`.

## License

You can use ArrangerStudio for free, at home and live, on as many computers as you like. You may not sell it, rent it,
include it in another product, republish it elsewhere without permission, or decompile or modify it, except where the
law allows it. It is provided "as is", without any warranty. This is only a summary: the full terms are in
[LICENZA.txt](LICENZA.txt) (in Italian).

## Credits

Sounds: GeneralUser GS by S. Christian Collins. Components: NAudio, Material Design In XAML Toolkit,
CommunityToolkit.Mvvm, PdfPig, VST 3 SDK. Details in [CREDITI E LICENZE.txt](CREDITI%20E%20LICENZE.txt).

Yamaha, Korg, Kontakt and VST are trademarks of their respective owners; ArrangerStudio is not affiliated with them.

© 2026 Sandro Folco
