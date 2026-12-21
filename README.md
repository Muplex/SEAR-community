# SEAR

**Sound-Estimation & Auto-Refinement** — get a recorded guitar tone on your FM3, FM9 or Axe-Fx III.

[![Donate with PayPal](https://img.shields.io/badge/Donate-PayPal-0070BA?logo=paypal&logoColor=white&style=for-the-badge)](https://paypal.me/Muplex)

```
        __     ♫
       |oo|           ╔════════════════════════════════════════════╗
       |oo|  ♪        ║   S . E . A . R .                          ║
       |oo|           ║   listen · measure · tweak · repeat        ║
        ||            ║   ▁▂▃▄▅▆▇█▇▆▅▄▃▂▁▁▂▃▅▇▅▃▂▁             ║
        ||            ╚══════════════════════╤═════════════════════╝
        ||                                   |  USB
        ||                                   |
       _||_           .----------------------+--------------------------.
      /    \          |  FM3                   [ Deluxe Tweed Jumped ]  |
     |  ::  |         |  PRESET 042 · SCENE 2           TUNER  E  >|<   |
      \ -- /  ~~~=[>  |   (o)    (o)    (o)    (o)    (o)               |
     /  ==  \  JACK   |-------------------------------------------------|
    |   ()   |        |      [ 1 ]            [ 2 ]            [ 3 ]    |
     \______/         '-------------------------------------------------'
                                             | OUT1 XLR/JACK
                                             v
                          .----------------------------------------.
                          | VOLUME 1 2 3 4 5 6 7 8 9 10 [11]  \m/  |
                          |========================================|
    ______                |         .-----.        .-----.         |     ♪
    \    /                |         (  o  )        (  o  )         |   ♫
     \  /                 |         '-----'        '-----'         |        ♪
      \/                  |         .-----.        .-----.         |     ♫
                          |         (  o  )        (  o  )         |
                          |         '-----'        '-----'         |
                          '----------------------------------------'
```

You play the part over the record; SEAR separates the record's guitar, tries candidate rigs on **your own FM3**, tunes
their knobs by measuring the real sound against the record, and leaves the result in the working preset for you to save.
It can also measure a rig *you* built and tell you how close it is.

This repository is SEAR's **public home**: downloads (Releases), release notes, bug reports, ideas and questions.
SEAR's source code is not here. SEAR is free.

> 🇮🇹 Più sotto c'è un riassunto in italiano.

> **Status: SEAR 1.5.2, Windows and Mac (Apple Silicon) — an FM3 with firmware 13.00, an FM9 with firmware 12.00 or 13.00, or an Axe-Fx III with firmware 33.01 or 33.02.**
> SEAR reads the firmware: a version it does not know yet is checked by SEAR itself from your editor's files and used at once when nothing
> SEAR relies on has moved; otherwise it waits for the developer's check. It is tested on one FM3, one FM9 and one Axe-Fx III so far,
> and on a Mac with an FM3 (an FM9 or an Axe-Fx III on a Mac is a first use: SEAR reports how its jobs went to the developer):
> please report what goes wrong.

## What SEAR does

- **New here?** A guided tour shows the screens at the first start, and **Your first preset** on the Home walks you from a
  song to a preset saved on your unit, step by step.
- **Your songs, your takes.** Add a song from your PC (MP3, WAV, FLAC, M4A). SEAR recognises which recording it is (studio or
  live, the original release) from the audio, and the rig research starts from it. Record your DI inside SEAR while the record
  plays: SEAR measures the latency and places every take exactly in the song. You can change the record's key and speed to
  practise. Every record starts at the same volume, set from its own loudness, and the file itself is never changed.
- **The right 6 seconds.** SEAR tunes on a 6-second window of each section. It reads your take and proposes a window that
  holds the ways you play in it: palm mutes, low notes, high notes, soft playing. Drag the window elsewhere and it tells
  you what is left out.
- **The rig research, with your own AI.** SEAR writes the question (the song, the rules it learned, the exact FM3 model
  names and what they stand for). You paste the answer back and SEAR checks it, including the sentence of the source that
  names the amp: an undocumented amp lets the audio choose among more rigs. Or **compose the rig by hand** on the grid
  (blocks, order, models) and let SEAR tune it.
- **Tone match on your FM3.** SEAR screens the candidate rigs and all 2048 factory cabs (once measured on your FM3), then
  tunes the knobs until no move is audibly better, and adds a final EQ. Clean, crunch and high-gain parts are handled
  differently, and a rig more distorted than the record is never chosen (nor one whose compressor squeezes the sound flatter
  than the record). When the record's guitar is buried in the mix, SEAR trusts the separated guitar less and keeps the final
  EQ close to flat where the guitar is masked. You watch it live and can stop it at any time.
- **Continue instead of starting over.** A part that already has a good run continues from it: no new screening, about 4-6
  minutes. This is the default for one part and for every part of a whole song.
- **A whole song in one preset.** One scene per section (clean, rhythm, lead), each matched and leveled against the
  others. **⟲ Recall** rebuilds it on the FM3 in about a minute and leaves alone the scenes that are already right.
- **👂 Tweak by ear.** *Boxy*, *dull*, *fizzy*, *thin*, *muddy*, *boomy*, *doesn't cut through*, *more gain*, *too wet*, *too
  quiet*… SEAR plays two ready-made corrections on your FM3 for you to compare with the record, at the volume of the run as it
  is now. The one you keep stays with that run, and every recall applies it again. Already know what a tweak does? Set it
  without trying, and **⟲ Recall all** sends to the unit, one song at a time, every song it does not have as it is now: a
  tweak kept, or a new run chosen.
- **🎸 Play along.** The record, or the record **without its guitar**, plays from the FM3 (its OUT 1 and headphone jack)
  while you play through your song preset, and SEAR **switches the scenes** at the points you marked on a coloured scene bar.
- **🎤 Setlists and the Stage.** Build your setlists, check them with a traffic light, and play the evening on the Stage:
  SEAR builds each song's rig during the pause, the drummer sees the song's real beats and bars, the singer the lyrics.
- **🎛 Your own rig.** SEAR measures a preset you built yourself against the record, without writing anything into it.
- **Tidy.** SEAR keeps only the files it needs. *Settings → Disk space* deletes the runs you don't use.

## What you need

- **Windows 10 or 11, 64-bit**, or **a Mac with Apple Silicon** (M1 or later) and **macOS 13** or later; about 3 GB of free
  disk space (5 GB with the optional RoFormer separator).
- **An FM3 with firmware 13.00, an FM9 with firmware 12.00 or 13.00 or an Axe-Fx III with firmware 33.01 / 33.02**, connected by USB, with its USB audio driver — it is
  installed with **FM3-Edit** / **FM9-Edit** / **Axe-Edit III** (free, from the maker's site). A Mac needs no driver.
- **Open FM3-Edit (FM9-Edit for an FM9, Axe-Edit III for an Axe-Fx III) once with the device connected before SEAR's first start**, and let it read the
  device. SEAR reads its parameter tables from the editor's data on your PC (they are not included in SEAR). After a
  firmware update, do it again.
- **FM3-Edit / FM9-Edit / Axe-Edit III closed** while SEAR talks to the device.
- **Your own AI chat** (Claude or ChatGPT, with web search) for the rig research: SEAR writes the question, you paste it,
  and SEAR checks the answer.

## Install

### Windows

1. Download `SEAR-<version>.zip` from the [latest release](../../releases/latest).
2. Extract the **whole folder** anywhere you like, for example in Documents. The path must not contain `%` or `^`.
3. Double-click **SEAR.exe** (the squirrel). SEAR opens in your browser, and its icon appears next to the clock: click it to
   open SEAR again, right-click it → **Quit SEAR** to close it.

**Windows SmartScreen** may say *"Windows protected your PC"*: SEAR is not signed with a paid certificate yet. Click
**More info** → **Run anyway**. Everything SEAR writes stays inside its folder (`data\`); to uninstall, delete the folder.

### Mac

1. Download `SEAR-mac-arm64-<version>.zip` from [SEAR 1.5.2 for the Mac](../../releases/tag/mac-v1.5.2) (the Mac's releases
   are the `mac-v…` ones).
2. Unzip it, move **SEAR.app** into Applications and open it. SEAR is not notarized by Apple, so macOS stops it the first
   time: **System Settings → Privacy & Security → "SEAR was blocked" → Open Anyway**.
3. SEAR installs itself into `~/Library/Application Support/SEAR` (the program and your data), opens in your browser and shows
   an icon in the menu bar (*Open SEAR* / *Quit SEAR*). The first time it records the unit, macOS asks whether SEAR may use
   the microphone: choose **Allow** (SEAR records only the unit's USB audio; without it every capture is silent).

On a Mac, quit the editor (Cmd+Q) while SEAR works, don't make the unit the Mac's sound output, and close the programs and web
pages that use it as their microphone. If SEAR ever stops with a card asking you to unplug the unit's USB cable and plug it
back in, do that and run again: the Mac's audio path had started converting the sample rate.

**Before SEAR builds a rig, load an EMPTY preset on the FM3.** SEAR never saves to the FM3 by itself: you save the result
when you like it. Back up your presets first (FM3-Edit or the FM3's own backup).

## Updates

SEAR updates itself. At start (and every few hours while it is open) it checks [`latest.json`](latest.json) here
([`latest-mac.json`](latest-mac.json) on a Mac); when a
newer version is out it downloads it, checks the author's signature and every file's checksum, and the page shows
**"Restart to update"**. Nothing is installed until you press it, never while the FM3 is in use, and your songs, runs and
settings are kept. What changed in each version: [CHANGELOG.md](CHANGELOG.md).

## Reporting a problem

1. **By itself:** when a job fails because of an error SEAR cannot explain, SEAR sends the report to its developer, once
   per problem — the versions, which job failed and the last lines of its log, your folders, user name and e-mail removed.
   Never when you press ■ Stop, never for a problem SEAR already tells you how to fix. Off in ⚙ Settings → *Reports to
   SEAR's developer*.
2. **From SEAR:** press **🐞 Report** on a failed job, or ⚙ Settings → "Something wrong?". You see the report, add what you
   were doing, and press **Send to SEAR's developer** (no GitHub account needed). Reports go to the developer's private
   repository: nobody else sees them.
3. **In public:** [open an issue](../../issues/new/choose) here with the **Bug** form.
4. **Offline:** "Save the report" in SEAR's report window, then e-mail the file to **sear.beta.reports@gmail.com**.

## Ideas and questions

- An idea or a missing feature: an issue with the **Idea** form.
- "How do I…?" or "Is this normal?": [Discussions](../../discussions).

## Privacy

SEAR runs on your computer and its page is only there. It goes online only to check for and download updates
(here, on GitHub), to send problem reports and the result of a check of a firmware it does not know yet to its developer
(through SEAR's relay, into his private repository — both on by default, off in ⚙ Settings; never your folders, name, songs'
audio or cab names), for band / album pictures (Wikipedia, MusicBrainz — on by default, off in ⚙ Settings), for the lyrics
of the singer's view (LRCLIB, with artist, title, album and length only — on by default, off in ⚙ Settings), to recognise
each song's recording (AcoustID and MusicBrainz, with an audio fingerprint computed on your PC and the length, never the audio —
on by default, off in ⚙ Settings) and, only if
you ask for it, to install the optional RoFormer separator or the rhythm reader (Hugging Face). No tracking, no account.
Details: the `EULA.md` in SEAR's folder.

## Support SEAR

SEAR is free. If it helps your tone, a voluntary donation helps keep it growing:

[![Donate with PayPal](https://img.shields.io/badge/Donate-PayPal-0070BA?logo=paypal&logoColor=white&style=for-the-badge)](https://paypal.me/Muplex)

[paypal.me/Muplex](https://paypal.me/Muplex) — nothing in the app changes whether you donate or not.

## In italiano

**SEAR** è un'app gratuita per Windows e per Mac (Apple Silicon) che ti aiuta a ottenere sull'FM3, sull'FM9 o sull'Axe-Fx III il suono di chitarra di un disco: suoni la parte
sopra il disco, SEAR separa la chitarra del disco, prova dei rig sul **tuo** FM3, ne regola le manopole misurando il suono
e lascia il risultato nel preset di lavoro, che salvi tu. Questo repository è la casa pubblica di SEAR (download nelle
Releases, note di versione, segnalazioni, idee, domande); il codice non è qui.

- **Cosa fa:**
  - un giro guidato delle schermate al primo avvio e, nella Home, **Il tuo primo preset**: dalla canzone al preset salvato, passo passo;
  - SEAR riconosce dall'audio quale registrazione è la canzone (studio o live, l'uscita originale) e la ricerca del rig parte da lì;
  - registri la tua DI sopra il disco (MP3, WAV, FLAC, M4A, ognuno allo stesso volume);
  - SEAR propone i 6 secondi che contengono i tuoi modi di suonare (palm-mute, note gravi e acute, parti piano);
  - fa la ricerca del rig con la tua AI (controllando la frase della fonte che nomina l'ampli), oppure componi tu il rig sulla griglia,
    poi lo screening dei rig e dei 2048 cab di fabbrica e la taratura delle manopole sul tuo FM3;
  - un run già buono si continua invece di ripartire da zero;
  - mette una canzone intera in un preset (una scena per sezione) con ⟲ Richiama;
  - 👂 ritocchi a orecchio (*inscatolato*, *spento*, *zanzaroso*, *magro*, *fangoso*, *non buca*, *più gain*…), anche con **Imposta senza
    provare**, e **⟲ Richiama tutte** per portare sull'unità, una canzone alla volta, ritocchi e run nuovi scelti;
  - 🎸 **Suona con il brano**: il disco, anche senza la sua chitarra, esce dall'FM3 e SEAR cambia le scene nei punti che hai segnato;
  - 🎤 **Le mie scalette** e il **Palco**: il semaforo controlla la serata, SEAR prepara il rig di ogni brano nella pausa, il
    batterista vede i battiti e le battute veri del brano, il cantante il testo (da LRCLIB, disattivabile nelle Impostazioni);
  - 🎛 misura un rig fatto da te.
- **Serve:** Windows 10/11 a 64 bit oppure un Mac con Apple Silicon (M1 o successivo) e macOS 13 o successivo, un FM3 con firmware 13.00, un FM9 con firmware 12.00 o 13.00, o un Axe-Fx III con firmware 33.01 / 33.02 collegato via USB,
  **FM3-Edit (FM9-Edit per l'FM9, Axe-Edit III per l'Axe-Fx III) aperto una volta con il dispositivo collegato prima del primo avvio** (SEAR legge da lì
  le tabelle dei parametri), l'editor chiuso mentre SEAR lavora, una tua chat AI (Claude o ChatGPT) per la ricerca del
  rig.
- **Installazione su Windows:** scarica `SEAR-<versione>.zip` dall'[ultima release](../../releases/latest), estrai tutta la cartella, doppio clic su
  **SEAR.exe**. Se Windows dice *"PC protetto"*: **Ulteriori informazioni** → **Esegui comunque** (SEAR non è ancora
  firmato con un certificato a pagamento). Per disinstallare basta cancellare la cartella.
- **Sul Mac:** scarica `SEAR-mac-arm64-<versione>.zip` da [SEAR 1.5.2 for the Mac](../../releases/tag/mac-v1.5.2) (le release
  del Mac sono quelle `mac-v…`), sposta **SEAR.app** in Applicazioni e aprila. La prima volta macOS la blocca (SEAR non è
  autenticata da Apple): **Impostazioni di Sistema → Privacy e sicurezza → Apri comunque**. Quando SEAR registra l'unità la
  prima volta, macOS chiede il permesso per il microfono: **Consenti** (SEAR registra solo l'audio USB dell'unità).
- **Aggiornamenti:** automatici; SEAR scarica la versione nuova, ne controlla la firma e ti propone **"Riavvia per
  aggiornare"**. Canzoni, run e impostazioni restano.
- **Problemi:** quando un lavoro fallisce per un errore che SEAR non sa spiegare, SEAR manda da solo la segnalazione allo
  sviluppatore (senza cartelle, nome utente ed e-mail; mai per il tuo ■ Stop; si spegne in ⚙ Impostazioni). Con **🐞 Segnala**
  la vedi, aggiungi cosa stavi facendo e premi **Invia allo sviluppatore**, senza account GitHub. Senza internet: "Salva il
  rapporto" e invia il file a **sear.beta.reports@gmail.com**. **Idee:** una issue con il modulo *Idea*. **Domande:** le
  [Discussions](../../discussions).

---

SEAR is an independent project, not affiliated with, endorsed or sponsored by Fractal Audio Systems. FM3, FM9, FM3-Edit,
FM9-Edit, Axe-Fx and Axe-Edit are trademarks of Fractal Audio Systems, named here only to identify the hardware SEAR works with. Windows is a
trademark of Microsoft. Mac and macOS are trademarks of Apple Inc. ASIO is a trademark of Steinberg Media Technologies GmbH, registered in Europe and other countries.


```
.........................:#@%%@%=...................                   ...-####-..                  
.........................@@@@@@@+:..................                   ..-+*###...                  
.......................:=#*@%@#**=-.................                  ..:*+###:..                   
........................:%%@%@@#::..................                 ..:+####+.                     
.......................:=##@%@##---.................                 ..:**###*....                  
.........................@%@@%%#:-..................                 ..-++###%+...                  
.......................--%%%%%@+::..................                 .:#+#%##%*...                  
.........................-#@@%=.....................               ..:+###%%%#-...                  
.........................:***+......................               ...+*%#%%=.....                  
.........................-%%%*......................                 ..*%##+...                     
.........................-%%%*......................                 ..+*##=...                     
.........................-%%%#......................                 ..+*#*=...                     
.........................-###*......................                 ..+*#*=...                     
.........................=*=+#......................                 ..****=...                     
.........................=%%%#......................                 ..****+...                     
.........................=%%%#......................                 ..****=...                     
.........................=*==#:.....................                 ..*###+...                     
.........................+%%%%:.....................                 ..**##+...                     
.........................+####:.....................                 ..*+**+...                     
.........................+***%:.....................                 ..**##+...                     
.........................*%%%%:.....................                 ..**#*+...                     
.........................*+++#:.....................                 ..****+...                     
.........................*####:.....................                 ..****+...                     
.........................*####:.....................                 ..###**...                     
.........................*#**#:.....................                 ..#*#**...                     
.........................*####:.....................          ...    .:#*#**:..                     
.........................*####:.....................        ...--..  .:**#**:..                     
.........................*+++*-.....................      ...*@@%... .:#*#**:..                     
.....................==..#%%%%-.....................      ..#@@@%..  .:#*#**:..                     
..................:+##%%%*****-.....................      .:@@@@%-.  .-#****:..                     
.................*####%%##+++*+.....................      .=@%%@@%:...-*****+..    .......          
................=###+#%%###**#=*.....:=*............      .-@@%%@@@+-+#******:.    ..+=...          
................+%%%##%%######==+=-=#%%*:...........      ..%@%%%%%@%%##****#-.  ...%%@#..          
................-###**#=---------:*%%%%*:...........      ..+@@%%%%%=-=*+*+***....:#%-#%=.          
.................:##*+*-----:::+-::#%%*+............      ...%@%%%%%+-=*****+@@%@@%-:-%#:.          
..................-%*++-========:::=%#%.............        ..%@%%%%+---------::-:---*%*..          
...................*+++++++*+**:::::#*=.............        ..=@%%%%+----:--:---:-:-+%%:..          
..................-*+==++++*+**::::::*%:............         .-@%%%%=--:----:-=-::-=@%:.            
.................=*+==-=+++++++-:::-:=*#-...........        ..+@%%%#-:---:--:-=:::-+%#.             
...............-#*+====-----:-:=::::::*%+#..........        .:@@%%%:-:--------+-::-=@#..            
..............*#+=====+-----:---:::::::*%%+*........      ..-@@%@@+-::-----::-+-::+:*%%...          
.............##+=====+++++**********+==**#%*#.......      .-@@%%%%-:----------=-::--:+%*..          
............=#+-----=++=+++++*+++***++++**#%+=......    ..-@@%%%%%-::-#%%@%%%=---::-=-+%%:.         
............*#=-----=++++++**+*++++++****+#%#*......   ...*@%%%%%%+---=-----==-:::---::+@#..        
............**=-----+*===-----+=+#*#*+****##%#......   ..:##%%%%%%%%##+**+*+**##+=----::%%#..       
............+*=-----=+=++++++*+++++++*****##%*......   ..:@%+%%#%%%%%#++++=*=-#%%@@%=-:-=%%:.       
............-#*=---=+*+++++++*++***++****+#%*=......   ...%@%+*%%%%%%%%%#####%%%%%%%##+=*@*-        
.............=#*+=++++++++++++*++********###+.......   ...-@@%#+%%%%%%%%%#%%%#%%%%%%###%%@#-.       
..............-#**++++++++++**++***##****%#-........      .:%@%%+#%%%%%%%%%%%%%%%%%%##%%@@*.        
................+##*++++++++*********##%%=:.........       ..+@@%#*%%%%%%%%%%%%%%%%%%%%@@+..        
..................:+###***********####*:............         ..-#@@*%@@@@@@%%@@%@@@@@@@*..          
........................-=+**#**+=:.................          .......:-=+*%**###**=-....            
```
