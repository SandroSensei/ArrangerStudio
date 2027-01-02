# ArrangerStudio

🌐 **Sito: [www.arrangerstudio.it](https://www.arrangerstudio.it/)**. Provalo e ascoltalo direttamente dalla pagina.

🇬🇧 [Read in English](README.md)

Un arranger per Windows: suona gli **stili Yamaha** (`.sty`, `.prs`, `.sst`...) e **Korg Pa** (`.STY`, `.stg`) seguendo gli accordi che suoni
su una tastiera MIDI, con intro, variazioni Main A-D, fill, break ed ending.

Questa pagina contiene solo le **versioni da scaricare** (il codice non è pubblico). È gratuito ed è una
versione di prova: vedi [LICENZA.txt](LICENZA.txt).

## Guida rapida (PDF)

Dal primo avvio al primo accordo, soprattutto con le immagini:
**[Italiano](https://www.arrangerstudio.it/guide/arrangerstudio-guida-it.pdf)** · **[English](https://www.arrangerstudio.it/guide/arrangerstudio-guide-en.pdf)** · **[中文](https://www.arrangerstudio.it/guide/arrangerstudio-guide-zh.pdf)**

## Guida video

[![Guarda la guida video di ArrangerStudio su YouTube](https://img.youtube.com/vi/2yTqYRLJ44I/maxresdefault.jpg)](https://youtu.be/2yTqYRLJ44I)

**[Guarda la guida su YouTube](https://youtu.be/2yTqYRLJ44I)** (circa 5 minuti e mezzo): come scaricarlo e avviarlo,
configurare audio e MIDI, suonare con gli stili, aggiungere i tuoi suoni e creare uno stile da un brano MIDI.

## Che cos'ha di diverso

**Suoni il piano come sempre.** Con la tastiera intera l'accordo lo fai con una mano, dove vuoi. Sopra improvvisi, e
l'accordo non cambia. Con il pedale capisce anche gli arpeggi (beta).

**Break On Velocity.** Suoni un tasto dell'accordo più forte e la batteria fa il break, fino a fine battuta. Niente
pulsanti da cercare. Quanto forte, lo decidi tu.

**Capisce le Mega Voice Yamaha.** Molti stili sono scritti per chitarre e bassi speciali, che con i suoni normali
fanno note strane. ArrangerStudio li riconosce, li affida allo strumento giusto e toglie i rumori di troppo. Non sono
i suoni originali Yamaha, ma la parte torna a suonare come una chitarra.

**Lo spartito ti segue (beta).** Apri testo e accordi, suoni, e il foglio va avanti con te. Se sbagli, ti aspetta. E a
ogni canzone puoi legare il suo stile: li apri insieme.

**Da un brano MIDI a uno stile.** Apri un `.mid` o un `.kar`: trova sezioni, accordi e strumenti e ne fa uno stile che
segue i tuoi accordi. Fedele al brano o generico.

**Ogni stile si ricorda di te.** Volumi, suoni e plugin restano come li hai lasciati, stile per stile.

## Novità in beta

Dalla 1.3 suona anche gli **stili Korg Pa**: aggiungi un banco `.STY` e trovi tutti i suoi stili nell'elenco.
Dalla 1.3.2 legge molti più banchi e anche gli stili del **Pa5X** (`.stg`).
Dalla 1.2 lo **spartito** segue gli accordi che suoni, i comandi si assegnano ai **pulsanti della tua tastiera** e c'è il
**Sync Stop**. Le stiamo ancora provando: se qualcosa non va, scrivici.
**[Video](https://youtu.be/YCdfs2IvHzs)** · nella [guida in PDF](https://www.arrangerstudio.it/guide/arrangerstudio-guida-it.pdf) ci sono tutte.

## Scarica

Vai su **[Releases](https://github.com/SandroSensei/ArrangerStudio/releases)** e scarica `ArrangerStudio_1.3.2.zip`
(circa 110 MB; versione attuale: **1.3.2**, con le [novità](https://github.com/SandroSensei/ArrangerStudio/releases/latest)).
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
- Intro, Main A-D con un fill ciascuna (premi di nuovo la Main che suona per sentirlo), Break (col pulsante o suonando forte: **Break On Velocity**), Ending, Sync Start (che si può spegnere), Transpose, Tempo e Tap.
- **Melodia**: se la tua tastiera MIDI non ha suoni suoi, può suonare uno dei 128 suoni General MIDI o un tuo plugin VST3 insieme allo
  stile, solo a destra dello split o su tutta la tastiera, con pedale, pitch bend e modulazione (ci sono anche due rotelle sullo schermo).
- **Stili Korg Pa** (beta): ogni banco `.STY` compare nell'elenco con tutti i suoi stili; quelli del Pa5X (`.stg`) si aggiungono uno per uno o a cartelle.
- **Spartito** (beta): testo e accordi da un PDF o da un testo; il foglio va avanti con gli accordi che suoni.
- **Pulsanti MIDI** (beta): Main, Intro, Ending, Break e gli altri comandi dai pulsanti, dai pad o dai pedali.
- **Sync Stop** (beta), e con la tastiera intera il **pedale** legge anche gli arpeggi (beta).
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

Sono compresi tre stili dimostrativi originali (Pop, Ballad e Bossa) per provare subito. Gli stili Yamaha e
Korg non sono compresi: usa i tuoi.

## Requisiti

- Windows 10 o 11 a 64 bit, 4 GB di RAM (di più con VST campionati)
- una tastiera MIDI (per provare basta la tastiera del PC)
- una scheda audio; con un driver ASIO la latenza è più bassa

## Segnalazioni

Problemi e suggerimenti nella pagina **[Issues](https://github.com/SandroSensei/ArrangerStudio/issues)**.
Se l'audio si ferma per un errore, allega il file `%TEMP%\ArrangerStudio.log`.

## Crediti

Suoni: GeneralUser GS di S. Christian Collins. Componenti: NAudio, Material Design In XAML Toolkit,
CommunityToolkit.Mvvm, PdfPig, VST 3 SDK. Dettagli in [CREDITI E LICENZE.txt](CREDITI%20E%20LICENZE.txt).

Yamaha, Korg, Kontakt e VST sono marchi dei rispettivi proprietari; ArrangerStudio non è affiliato con loro.

© 2026 Sandro Folco
