# ArrangerStudio

🌐 **Sito: [www.arrangerstudio.it](https://www.arrangerstudio.it/)**. Provalo e ascoltalo direttamente dalla pagina.

🇬🇧 [Read in English](README.md)

Un arranger per Windows: suona gli **stili Yamaha** (`.sty`, `.prs`, `.sst`...) seguendo gli accordi che suoni
su una tastiera MIDI, con intro, variazioni Main A-D, fill, break ed ending.

Questa pagina contiene solo le **versioni da scaricare** (il codice non è pubblico). È gratuito ed è una
versione di prova: vedi [LICENZA.txt](LICENZA.txt).

## Guida rapida (PDF)

Dal primo avvio al primo accordo, soprattutto con le immagini:
**[Italiano](https://www.arrangerstudio.it/guide/arrangerstudio-guida-it.pdf)** · **[English](https://www.arrangerstudio.it/guide/arrangerstudio-guide-en.pdf)** · **[中文](https://www.arrangerstudio.it/guide/arrangerstudio-guide-zh.pdf)**

## Guida video

[![Guarda la guida video di ArrangerStudio su YouTube](https://img.youtube.com/vi/P7jx3TsS2eQ/hqdefault.jpg)](https://youtu.be/P7jx3TsS2eQ)

**[Guarda la guida su YouTube](https://youtu.be/P7jx3TsS2eQ)** (circa 7 minuti e mezzo): come scaricarlo e attivarlo,
configurare audio, MIDI e strumenti VST, suonare con gli stili e creare uno stile da un brano MIDI.

Le guide PDF e il video mostrano ancora l'aspetto precedente del programma.

## Scarica

Vai su **[Releases](https://github.com/SandroSensei/ArrangerStudio/releases)** e scarica `ArrangerStudio_1.0.1.zip`
(circa 100 MB; versione attuale: **1.0.1**, con le [novità](https://github.com/SandroSensei/ArrangerStudio/releases/latest)).
Scompattalo dove vuoi (per esempio in Documenti) e avvia `ArrangerStudio.exe`: non serve
installare niente. Le istruzioni complete sono nel file `LEGGIMI.txt` dentro lo zip.

Per **15 giorni** il programma funziona per intero, senza codice. Poi serve un **codice di attivazione**, per ora gratuito:
premi "Prova gratuita" in alto, manda a Sandro Folco il codice del tuo PC (il pulsante "Scrivi l'email" prepara il
messaggio) e incolla nella stessa finestra il codice che ricevi. Puoi chiederlo anche subito.

Dalla 0.9.9 il programma **si aggiorna da solo**: quando esce una versione nuova compare il pulsante "AGGIORNA", che
scarica solo le parti cambiate.

Il programma non ha una firma digitale: Windows può mostrare "PC protetto da Windows". Premi
"Ulteriori informazioni" e poi "Esegui comunque".

## Cosa fa

- Riconosce gli accordi dalla tastiera MIDI (tastiera intera o split), con il cambio sul battito. Con la tastiera
  intera puoi improvvisare sopra l'accordo senza cambiarlo.
- Intro, Main A-D con un fill ciascuna (premi di nuovo la Main che suona per sentirlo), Break (col pulsante o suonando forte), Ending, Sync Start (che si può spegnere), Transpose, Tempo e Tap.
- **Melodia**: se la tua tastiera MIDI non ha suoni suoi, può suonare uno dei 128 suoni General MIDI o un tuo plugin VST3 insieme allo
  stile, solo a destra dello split o su tutta la tastiera, con pedale, pitch bend e modulazione (ci sono anche due rotelle sullo schermo).
- Suoni compresi: il SoundFont GeneralUser GS (tutti gli strumenti General MIDI e i kit di batteria), con
  EQ, compressione, chorus, amplificatore per le chitarre e rotary per l'organo.
- **SoundFont personali**: aggiungi i tuoi file `.sf2` in ordine di priorità; quello che manca lo suona GeneralUser GS.
- **Strumenti VST3 facoltativi**: per ogni famiglia di strumenti (batteria, basso, pianoforte, chitarre,
  archi, pad, fiati...) puoi scegliere un tuo plugin, per esempio Kontakt con le tue librerie. Con «Solo stile»
  uno stile può avere un plugin, un kit o un suono tutto suo.
- Elenco degli stili con anteprima, ricerca (nome, cartella o BPM), categorie, Preferiti e Recenti, usabile anche col dito.
- Mixer per parte, salvato per ogni stile, con il volume della melodia. I cursori si trascinano anche col dito.
- **Stile da un brano MIDI**: apre un `.mid` o `.kar`, riconosce sezioni, accordi e strumenti e crea uno
  stile fedele al brano o generico.

Sono compresi tre stili dimostrativi originali (Pop, Ballad e Bossa) per provare subito. Gli stili Yamaha non sono
compresi: usa i tuoi.

## Requisiti

- Windows 10 o 11 a 64 bit, 4 GB di RAM (di più con VST campionati)
- una tastiera MIDI (per provare basta la tastiera del PC)
- una scheda audio; con un driver ASIO la latenza è più bassa

## Segnalazioni

Problemi e suggerimenti nella pagina **[Issues](https://github.com/SandroSensei/ArrangerStudio/issues)**.
Se l'audio si ferma per un errore, allega il file `%TEMP%\ArrangerStudio.log`.

## Crediti

Suoni: GeneralUser GS di S. Christian Collins. Componenti: NAudio, Material Design In XAML Toolkit,
CommunityToolkit.Mvvm, VST 3 SDK. Dettagli in [CREDITI E LICENZE.txt](CREDITI%20E%20LICENZE.txt).

Yamaha, Kontakt e VST sono marchi dei rispettivi proprietari; ArrangerStudio non è affiliato con loro.

© 2026 Sandro Folco
