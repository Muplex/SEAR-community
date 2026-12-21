# Changelog

What changed in each SEAR version. The newest first. SEAR's own "Check for updates" and its automatic update read
[`latest.json`](latest.json).

## 1.5.2 — 2026-12-21

**🎸 The chords above the lyrics**
- **For the rhythm guitarist and the bassist.** SEAR reads the chords you hear in the record, one per beat, and writes them above
  the singer's words, in another font and colour; where nobody sings (intro, solo, ending) they become rows of bars. They scroll with
  the song in the singer's view and on the Stage, the chord sounding now lit, the next one announced.
- **Four views:** *Off*, *Simple* (majors and minors, keeping the aug, dim and 7th you hear), *Full* (every chord as read) and
  *Bass* (the roots only). *Power chords* shows the majors and minors as C5.
- **Corrected by ear:** click a chord to change it (all of it, or a bar from that beat on), *As read* takes it back, then *Mark the
  chords checked*. Your corrections stay when the chords are read again.
- **Read them** in the lyrics editor (*Read the chords*), for one setlist from its options (*🎸 Read the chords*), or for your whole
  library from the Home (the card *🎸 The chords above the lyrics*): one song at a time in the background, on the PC, without the
  unit. *■ Stop* finishes the song being read; next time the songs read already are skipped. About half the song's length each;
  the chord model (17 MB, MIT licence) downloads the first time. Needs the record converted (play it once in the play along) and
  its beats (the rhythm reader add-on, or the song's rhythm map).
- One separation serves two jobs: a song whose voice was not read yet gets it too (*Align to the voice* comes for free), and
  reading the chords again takes seconds.

**🏠 Home**
- **▦ My presets:** your unit's presets as tiles over the squirrel (number, name, the scenes with a name); a click loads that
  preset on the unit, read back, nothing saved. The list is read only when you ask (*Read again*), never at start.
- **🧰 SEAR's tools** in one group that opens and closes: closed, its line still says each tool's state (✓ ready / • to add) and
  how many songs have their chords. SEAR remembers your choice.

**👂 Tweaks by ear**
- **🎚 Check the body:** not sure whether it's boxy, thin or muddy? Hear the run with a little less and a little more body (the
  amp's bass only) next to the record, and say which is closest.

**🎸 Live waveform**
- **⧉ Keep on top** (Chrome / Edge): the live view in a small window that stays above the editor, your DAW or a video. The live
  windows now open at a size that fits your screen.

**Devices**
- FM9 firmware 13.00 is built in; a parameter that firmware dropped (the amp's Preamp Hi Cut) is never written there.
- A firmware check that has to wait for your editor now tells the developer too (the version only), so a new firmware is seen sooner.

**Fixes and speed**
- The Stage: a double tap on *next*, or *next* while a song is starting, no longer skips two songs or ends on the error screen.
- An audio engine that cannot start (blocked by an antivirus, for example) no longer takes SEAR's page down: SEAR says so.
- Every separation (the voice, the backing track, the preparations) is about a quarter faster on a PC with 8 threads and RAM
  to spare, and the separator starts in half a second instead of seven, with exactly the same result.

**Also**
- An app-only update: the runtime is 1.5.1's, nothing large to download.

## 1.5.1 — 2026-12-13

**🎸 Live waveform**
- **Your guitar live, against the record.** The top bar's *🎸 Live waveform* (also in *🎸 Play along*, right of *⟲ Recall on
  the FM3*) opens its own window: the sound coming back from your unit while you play, drawn over the record's separated guitar
  at the same moment of the song. *Waveform* compares the shape (attacks, holds, pauses); *Spectrum* compares the colour of the
  sound, your bars against the record's line, in 1/3, 1/6 or 1/12 octave bands.
- About 30 pictures a second. Comparison tools: *Match the level*, *Measure* (an average over 2, 5 or 10 s of what you play),
  *Difference* (you minus the record), peak hold, ❄ *Freeze*, the tilt, and a 📌 snapshot to compare against later.
- **⏻ Listen to my guitar** turns the window on with no song playing, whenever you want (Input 1 stays on ANALOG).
- The guided tour has a new step that shows it.

**👂 Tweaks by ear**
- **Written live on the unit**, as in the editor: a click sets the tweak on the preset at once (after checking it is the right
  preset), its button stays lit in its colour, and you save it to the Library when you like it, with no recall in between.
- The grid is in rows, each with its opposite (*too little | too much*): lows, mids, highs, gain, ambience, dynamics. A run's
  tweaks already saved are lit when the window opens.
- **New: *No sustain, the notes die*** (the opposite of *squashed*): more supply sag, and with *More* a little more master.
  Never a gain knob.
- **New: *Needs a push (boost)*** (FM3): the amp's Input Boost, kept apart from *Needs more gain*, with its own explanation. *Refit only the
  final EQ* re-measures the final EQ on top of the tweaks without a new search.

**Library**
- **🎼 Export the backing track** from a song's page: the record without its voice, its guitar or both, as WAV or MP3, in a
  folder you choose, with a progress bar.

**Tone**
- Every run and every recall now writes the amp's Input Boost (off unless a run or a 👂 tweak turns it on), so a boost set by
  hand no longer leaks into other rigs. **A recall turns a hand-set boost off:** the 👂 *Needs a push (boost)* brings it back. On an
  FM9 or an Axe-Fx III the boost is a trial, every write read back and reported.
- The measured delay no longer mistakes the end of your take for a pause: fewer, drier repeats where the record has them.

**Also**
- This update downloads SEAR's runtime once more, on Windows and on the Mac (on Windows a new reamp helper for the live
  window): a larger download than an app-only update.

## 1.5.0 — 2026-12-09

**SEAR for Mac**
- **SEAR runs on a Mac** (Apple Silicon, M1 or later, macOS 13 or later): the same SEAR, with its own download
  (`SEAR-mac-arm64-1.5.0.zip` in the release *SEAR 1.5.0 for the Mac*). It installs itself, lives in the menu bar and updates
  itself as on Windows. No driver is needed. How to install it: the [README](README.md#mac).
- Tested on a Mac with an FM3. **An FM9 or an Axe-Fx III on a Mac is a first use:** every job on the unit sends a short report to
  SEAR's developer, whether it worked or not (never a song, a folder or your name; off with ⚙ Settings → *Reports to SEAR's
  developer*), and an Axe-Fx III runs the device check before anything else.

**Recall**
- **Faster scene channels on the FM3.** When SEAR builds or recalls a song preset, each block gets its scene's channel with one
  short message instead of the whole chain sent again: a three-scene song's channels in about 2 seconds instead of 10. On an FM9
  or an Axe-Fx III it is a trial you can turn on in ⚙ Settings → *Try the fast channel change*: SEAR checks every block's
  channel and goes back to the usual way by itself where one did not move.

**Play along**
- **🎸 Play along plays the record's left and right mixed on both outputs.** On one output of the unit (a mono monitor, the
  band's mixer) you now hear the whole record, both guitars included.

**Library**
- **↗ Runs that could still improve.** The Library marks a run that reached its reamp limit while it was still getting closer;
  *↗ Can improve* in the part opens the run window with *Continue* already chosen.
- A song preset's score is one pill cut in segments, one per scene, each in its own colour. The guided tour has a new step on
  reading the scores.

**Also**
- Problem reports also remove anything that looks like a long key or token.
- This update downloads SEAR's runtime once more (the device server and the reamp helper are new): a larger download than an
  app-only update.

## 1.4.2 — 2026-12-05

**Tone**
- **The score reads each band's power (rms) instead of its average level.** Where other instruments cover the guitar, its
  separated copy loses part of the highs; read as power, that loss counts about half as much. On a bench with real separations
  the right rig was found more often, and in a blind test the new runs sounded as close or closer to the record in 4 parts of 6.
  Compare scores only between runs made the same way: a *Continue* of an older run keeps that run's scale.
- **The ear tweaks also take back the final EQ's own fault.** *Boxy*, *fizzy*, *dull*, *doesn't cut through*, *muddy*, *boomy*
  and *thin* first undo what the final EQ did in their region, then turn the amp.
- The run page's line follows the result SEAR keeps (every step beat the noise), not the lowest single score.

**Songs**
- **🎵 The recording, recognised from the audio.** SEAR finds which recording a song is (studio or live, the original release)
  with AcoustID and MusicBrainz, from an audio fingerprint computed on your PC (never the audio). It does it by itself for every
  new song while your unit is idle; when several versions match, it asks you (🎵 *to check*). The rig research starts from it.
- The singer's view finds more lyrics, and time-stamped lyrics follow the record's voice.
- *(Fixed the same day.)* Some uploads of a song's time-stamped lyrics pack most of the song into a few seconds: the words raced
  ahead of the music and ended long before it. SEAR no longer uses them: it takes a good upload of the same song or, with none,
  spreads the words over the song. Lyrics already downloaded are corrected by themselves.
- A new rig research of a part never overwrites the profile a run already uses.

**Recall**
- **Choosing a run lists the song for ⟲ Recall all** when your unit does not have that run yet: re-run songs go to the unit
  with the same one-song-at-a-time sequence as the ear tweaks.

**Getting started**
- **A guided tour** of the screens at the first start (and from ⚙ Settings), and **Your first preset** on the Home: the six steps
  from a song to a preset saved on your unit, with a coach inside the recording wizard.

**Also**
- *Delete the runs not in use* can also delete a song's earlier preparations (its own box, off by default).
- The RoFormer install stops with a clear message when a package does not work, and keeps the weights already downloaded.

## 1.4.1 — 2026-11-22

**Tone**
- **The score now listens in 9 bands instead of 5.** Matched against presets whose real settings are published, the old score let a
  boxy bump around 300 Hz and a fizzy top above 10 kHz hide inside one wide band. With 9 bands they count. In a blind test the new
  runs sounded as close or closer to the record in 4 parts of 5. A new run's score reads higher for the same sound: compare scores
  only between runs made with the same version.
- **Solos get more gain.** The rig research now calls a lead with sustain *high gain* on a classic rock or pop record too. When a
  *clean* or *crunch* run ends with the gain at the top of what that character allows, the run page says so, and **New run in high
  gain** (or *in crunch*) opens the run window with the same rig and that character already chosen.
- **The guitar to imitate:** with RoFormer installed the list offers only the opened guitars (the plain separations and the Demucs
  guitar are no longer listed). The guitar a part uses is always shown.

**Ear tweaks**
- **Set without trying**: when you already know what a tweak will do, save it on the run without reamping it; the next ⟲ Recall
  puts it on your unit.
- The Home lists the songs whose ear tweaks are not on your unit yet. **⟲ Recall all** goes through them one song at a time; SEAR
  never saves, you save each one on your unit.

**Also**
- The Library's score colours follow the new scale (green up to 0.6, orange up to 1.2 for a new run).
- ⚙ Settings shows only the switches with a musical meaning.

## 1.4.0 — 2026-11-19

**Faster on the unit** (FM3, FM9 and Axe-Fx III, each checked on a real unit)
- **A bypass, scene or channel change ends when the unit answers**, instead of a fixed wait: about 260 ms → 40 ms each. On the
  FM3 a full recall of a song is about 10 seconds shorter.
- **SEAR's preset watch reads only what it compares** (the grid, the scene and the model blocks), and a preset SEAR only read no
  longer counts as edited: a setlist can move on from it without asking you to discard anything.
- **The guitar separation is faster** (a section with RoFormer: about 100 → 87 s), with exactly the same stems as before.

**Firmware updates need no new SEAR**
- When your unit runs a firmware SEAR does not know yet, SEAR checks it by itself from your editor's files. If nothing SEAR uses
  has moved, it works at once; otherwise SEAR tells its developer, who checks it and adds it to a signed list that every SEAR reads.
  A change only in blocks SEAR never uses is accepted on your PC too.
- **Axe-Fx III firmware 33.02** is supported.

**Problem reports go straight to the developer**
- When a job fails because of an error SEAR cannot explain, SEAR sends the report to its developer by itself, once per problem:
  the versions, which job failed and the last lines of its log, without your folders, user name or e-mail. Never when you press
  ■ Stop, and never for a problem SEAR already tells you how to fix. You can turn it off in ⚙ Settings › *Reports to SEAR's developer*.
- The 🐞 button now **sends** the report (you see it first and can add what you were doing): no GitHub account needed.

**Tone**
- **The opened reference.** The separator takes energy away from the guitar where other instruments cover it. For new parts SEAR
  now matches a guitar stem with that energy given back; in a blind test it sounded as close or closer to the record in 5 parts
  of 6. Parts prepared before keep the reference they have.
- The search gives every knob its first turn before the phase's time is up, and a compressor is no longer ruled out on a staccato
  part when the same rig without it sounds the same.

**Recording your DI**
- The wizard's steps are the way back. While a guitar separation is running, the recorder waits for it and opens by itself.
  *Redo all scenes* really redoes the preparation, and *↺ Redo* on a take records it again.

**Also**
- Messages name your unit (some said "FM3" on an FM9 or an Axe-Fx III).
- ASIO is a trademark of Steinberg Media Technologies GmbH, registered in Europe and other countries.

This update downloads the app and the new runtime package.

## 1.3.0 — 2026-11-14

**Play live: setlists and the Stage**
- **My setlists.** Up to 10 setlists of up to 36 songs each: drag the songs from the Library, add notes and pauses (silence,
  talk, a guitar intro, a tap), give each setlist its own background. A summary shows how long the evening lasts and how loud
  each record plays. A **traffic light** says what is ready, what you should check and what would stop the evening, with a
  button that fixes each warning.
- **The Stage** plays the evening song by song: the count-in, the song, the pause. During the pause SEAR builds the next
  song's rig on an empty preset you choose (only a rig that is tuned and levelled), or loads nothing if you prefer to choose
  presets yourself. The count starts only when the next preset is ready.
- **The drummer's view and the singer's view**, on the Stage and in 🎸 Play along: the drummer sees the song's real beats
  and bars, the stops and the sections coming up; the singer sees the lyrics scroll with the song. *All together* keeps the
  lyrics on the screen and the beat as a frame of light along its edges.
- **Rhythm reader** (optional, installed from the Home, about 190 MB): it reads a record's beats and the length of each bar
  without assuming 4/4. You can correct it by ear in the rhythm map (half / double time, where the "one" is, stops, fills).
- **Lyrics** are found on LRCLIB by artist, title, album and length (never audio; on by default, off in ⚙ Settings or on the
  Home). The Stage itself never goes online.
- **FAST LOAD** (off by default): SEAR stores each song's rig in a range of preset slots that you choose, so a song changes
  in about 10 seconds. It writes only into slots that are empty or that SEAR stored before, and checks each one by reading
  it back; a preset of yours is never touched.

**Tone**
- **Compose a rig by hand** (FM3, FM9, Axe-Fx III): choose the blocks, their order and the models on the grid. SEAR checks
  the path and the level (and the CPU where the unit reports it), then tunes the knobs, the cab and the final EQ, keeping your models.
- **A better rig research.** The question for your AI now asks it to work out which version of the song it is and who plays
  the part, to look where a session is really documented, and to quote the sentence that names the amp. SEAR keeps the
  research's confidence no higher than that proof, so when the amp is not documented, the audio chooses among more rigs. After
  the import you see that sentence and its link.
- **👂 Presence check:** no fault to name. The amp's presence a touch darker and a touch brighter, and you say which one is
  right, or that it is right as it is.
- **⟲ Recall** now also sets the cab block on or off as the run had it (a cab found bypassed stayed bypassed).
- The run page shows **how the rig was made** (the separation, the reference guitar, the research, SEAR's version, and what
  every recall wrote and read back) and can measure **how firm the cab choice is**.
- A tweak by ear keeps its two short recordings (about 2 MB) with its run, so what the ear chose can be studied later.

**The page**
- Tabs *Home · Library · Run · Settings*. No more browser pop-ups: notices and questions appear in the page, and an error
  tells you what to do. Clearer buttons and states; the Stage's commands in three groups.
- Fixed: deleting a take of a prepared song failed ("EISDIR"). A PC that shuts down while SEAR saves can no longer leave a
  half-written choice, tweak or level file.

This update downloads only the app package.

## 1.2.1 — 2026-11-07

**Every device**
- **A fresh install no longer stops at its first music folder.** Pressing "Use this folder" before any song existed failed with
  "no such file or directory … data\Songs". It works now, and **drives A: and B:** show up in the folder picker (they were skipped).
- **👂 Tweak by ear: three more complaints** — *Dull / dark*, *Muddy / woolly* and *Doesn't cut through*. The two ready-made
  corrections are now measured in audible steps (a touch ≈ 4, a firm one ≈ 10): when one comes out too small or too big on your
  amp, SEAR makes it again once with the knobs scaled, and it tells you when the two sound almost the same. The comparison plays
  at the level of the run as it is now (not at the quietest sound's) and has its own **Listening volume** slider; it never changes
  the run's volume on the FM3.
- **A compressor that squeezes the sound can no longer win.** When a rig with its compressor on leaves the capture clearly less
  dynamic than the record, it cannot be chosen, and the same rig is tried without the compressor.
- **A guitar buried in the mix is trusted less.** SEAR measures how much of the record the separated guitar really is. When it is
  a small part (drowned by bass, drums and voice), the final EQ stays close to ±1.5 dB where the guitar is masked, instead of
  copying what the separator left of it — the cause of closed, thin results on some songs. A guitar that is clear in the mix
  changes nothing.
- The amp's **Sag** is only raised by the search when it clearly earns it (it used to be raised for a tiny gain and taken back by ear).

This update downloads only the app package.

## 1.2.0 — 2026-11-02

**Axe-Fx III (new)**
- SEAR now works with the **Axe-Fx III** (firmware 33.01) as well as the FM3 and the FM9: the tone match, the cab measurement and
  choice, **⟲ Recall**, song presets (one scene per part), recording your DI inside SEAR, **🎸 Play along**, the extra blocks
  (compressor, wah, pitch, filter, talk box, phaser, flanger, chorus, tremolo, rotary), the Envelope Follower, the modifiers and the
  preset and scene names. SEAR finds which unit you have from the editor on your PC (FM3-Edit, FM9-Edit or Axe-Edit III).
- If your PC holds the data of two editors, the Home asks which unit SEAR should work with ("Use the Axe-Fx III" / "Keep the FM3");
  your choice is saved and SEAR restarts by itself.
- The Play along and recording your DI ask for the Axe-Fx III's *USB Output Mapping* (Setup > I/O) on "1/2 → Output 1, 3/4 → Output 2"
  and tell you if yours differs; the record plays from OUT 1 and the headphones.
- Not on the Axe-Fx III: SEAR does not show its CPU load (the unit does not report it) and does not export a preset file (.syx).

**Every device**
- **A delay heard on the record is measured** (its time, and how much of it and how many repeats) and set in every rig of the run,
  instead of guessed by the research; the search never moves it.
- **Add a scene to a song you already prepared:** a new DI of the song becomes a new scene next to the ones you have, with their
  runs, choices and ear tweaks untouched (or redo all the scenes, as before). The rig research for it asks only about the new scene
  and never rewrites a scene that is done.
- The amp's **Master is never searched under 4.5** (the volume belongs to the Level, not the Master: low masters sounded boxy), and
  the listening level is 3.5 dB higher (its peak at −8 dBFS, with a guard that never lets it clip). "Boxy" / "thin" ear tweaks on a
  low-Master rig try the Master first.
- An archived single rig is listed again in the Library's archives.
- SEAR's tables no longer stop reading the editor's data when one of your user-cab names is empty.

This update downloads the app package and the runtime package.

## 1.1.2 — 2026-10-30

**FM9**
- **🎸 Play along** and recording your DI inside SEAR now play the record where you hear your guitar. SEAR asked for the
  FM9's *USB Output Mapping* (Setup > I/O) on "1/2 → Output 2", which sends the record to OUT 2 — not to OUT 1 or the
  headphones — and refused the right setting. It now asks for **"1/2 → Output 1, 3/4 → Output 2"** and tells you if yours
  differs.
- The Play along guide now says where the record plays: from your device's OUT 1 and headphone jack, not from the computer
  (if you listen to the FM9 through its USB recording, in OBS or a DAW, you won't hear the record).

This update downloads only the app package.

## 1.1.1 — 2026-10-28

**FM9**
- The **extra blocks** now work on the FM9 too: compressor, wah, pitch, filter / touch-wah, talk box (Formant), phaser,
  flanger, chorus, tremolo and rotary — in a run, a recall and a song preset — with the **Envelope Follower** and the
  **modifiers** (the talk box's vowel following your picking).
- SEAR now writes the **preset and scene names** on the FM9 too.
- A modifier's source is now looked up in the FM9's own list (its pedal sources differ from the FM3's), so a modifier set
  by SEAR always shows the source it was given.

This update downloads the app package and the runtime package (the device server changed).

## 1.1.0 — 2026-10-27

**FM9 (new)**
- SEAR now works with the **FM9** (firmware 12.00) as well as the FM3: the tone match, the cab measurement and choice,
  **⟲ Recall**, song presets (one scene per part), recording your DI inside SEAR and **🎸 Play along**. At its first start
  SEAR finds which one you have from the editor on your PC (FM3-Edit or FM9-Edit).
- Not on the FM9 yet: the extra blocks (wah, pitch, filter, compressor, talk box, modulations) and preset / scene names —
  name them on the FM9 itself.
- Play along: SEAR measures how long your device takes to change scene and starts each change that much earlier, so it
  lands on the beat on the FM9 too.

**Cabs**
- A Cab block that kept the panning of one of your own presets (the guitar on one side only, a 2-cab blend split left and
  right) is now always set back to the centre.
- The cab measurement no longer stops on a cab that comes back too loud: it measures it again at once, more quietly. It
  can also be resumed after a recall in between.
- If you measured your cabs on an FM9 with an earlier test version, the Home asks you to measure them again, once
  (~1 h 30): that measurement was made with the cab panned.

This update downloads the app package and the runtime package (the audio helper changed).

## 1.0.5 — 2026-10-18

**🎸 Play along (new)**
- **Play along** on a song's page: the record — or the record **without its guitar** — plays from the FM3 with your guitar
  through the preset, in your headphones or monitors, as when you record the DI.
- With a song preset, **SEAR switches the scenes for you** at the changes you place: press **1, 2, 3…** while you listen,
  then drag the flags on the coloured scene bar above the track. Each scene has its own colour, the same everywhere in the
  Library. Before every change SEAR checks the FM3 still holds the song's preset; with another preset loaded it stops
  changing scenes and the record goes on. A scene you pick on the FM3 by hand stays until the next change.
- Its own **key and speed** (only for playing along: the DI recording does not change), a loop, and **✂** to separate the
  guitar in the whole song when only parts of it were separated.
- The song's changes show as a bar in the Library, with a 🗑 to delete them.

**Volume of the record**
- The record now starts at the right volume for each song, in the DI recording and in Play along: SEAR measures how loud
  the record is and brings every song to about the same level (the track itself is never changed). Move it and your
  choice stays for that song; **Auto** brings back the measured one.

**Songs**
- **M4A / AAC records** (often downloaded from a video site, sometimes even with an .mp3 name) are now read, with
  Windows' own decoders. A WAV or FLAC record with any file name is found.
- **⟲ Recall** is faster: a scene the FM3 already holds as the last recall left it is not written again. Recall now sits
  next to the song's title.
- Scenes can be renamed in the Library by clicking their name; a rig research already made for the song is offered
  instead of a new one; an imported research always lands on a real part of the song.

**Runs and ear tweaks**
- A capture that clips no longer stops the run: it is turned down and measured again.
- Ear tweaks: several problems in one try, stronger "More" variants, how far each variant is from the run, − / + on a
  saved tweak. On the Run page, the points set aside as too distorted for the record are drawn as red rings.
- Settings → Disk space: delete every run not in use, with a confirmation.

This update downloads the app package and the runtime package (the audio helper changed).

## 1.0.4 — 2026-10-16

**Ear tweaks — your tone, after SEAR's (new)**
- **👂 Tweak by ear**, at the end of a run (on the run's page and in the "keep the new run?" window) and on every run in
  the Library. SEAR gets you close to the record; your ear finishes it. Say what you hear, in a guitarist's words:
  *Boxy*, *Fizzy / harsh*, *Thin*, *Boomy / flubby*, *Needs more gain*, *Too much gain*, *Squashed, no dynamics*,
  *Too dry*, *Too wet*. SEAR reamps the run as it plays now and two ready-made corrections, **A touch** and **More**
  (about 30 s), on the amp's own knobs and only the ones SEAR has validated: boxy opens the top and scoops the mids,
  thin adds bass and middle, more gain turns the knob that actually makes the distortion, and so on.
- Listen to each one next to the record, one at a time and at the same loudness; the button lit with ▶ is the one you
  hear. An **"On the FM3"** box always says what the FM3 is playing: nothing changes until you keep a variant.
- **Keep** it and it becomes that run's: **⟲ Recall now** puts it on the FM3, with the listening volume measured again.
  The FM3 must hold that run for the reamps; if it doesn't, SEAR writes nothing and tells you to recall it first.
- **Volume:** *Too quiet (+2 dB)* / *Too loud (−2 dB)* are saved on the run at once (no reamp: the comparisons are at the
  same loudness on purpose); each press adds up, ±12 dB at most.
- In the Library, a part's **"Ear tweaks"** row is now a small table: each tweak with its value before → after, and **✕**
  to take it back.

**Runs**
- **Never more distorted than the record.** SEAR now measures how much each capture distorts (whatever the cab and EQ) and
  compares it with the record. A rig, or a point of the search, clearly more distorted than the record is left out; if
  every rig tried is, the research got the part's character wrong and the part is searched again as clean (not when you
  chose the character yourself). Settings → "Never more distorted than the record".
- **A rig that starts very quiet now reaches its listening volume.** When amp level and master are at their top and the
  sound is still short, SEAR uses the room left on the final EQ's level, and checks it with one more reamp. A recall that
  still ends short is measured again the next time instead of being reused.
- A tweak never turns a gain knob below 1 (a clean amp turned all the way down goes almost silent).
- If SEAR was updated while its page was open, the page now says to restart SEAR instead of a bare "not found".

This update downloads only the app package: the runtime is unchanged.

## 1.0.3 — 2026-10-15

**Runs**
- **New: "Continue from the run in use".** A second run that starts from the part's run in use: its rig, cab and knobs,
  with your ear's adjustments kept. No rig or cab screening. SEAR measures the run in use again, then searches where that
  run did not get to: the knobs it left open, box edges, other levers. It takes about 4-6 minutes. The new run is kept
  only if it beats the run in use by more than the noise; otherwise the run in use goes back on the FM3. It is the
  default in the ▶ New run window for a part that already has a SEAR run in use.
- **"Decide later" keeps the run you were using.** At the end of a run, the new run is no longer loaded until you choose it.
- Each phase of a run now says why it ended, in plain words ("ended because the reamps ran out: it was still
  improving", "gain lowered: with less gain the sound stays practically the same"…), instead of a single code word.
- The screening table and the Setup card name each rig's **amp**, next to its cab.
- Fixed: the rig grid could show a talk box (Formant) as on when the run had it bypassed.

**Your own rig (🎛 My rig)**
- **No preset number to type.** SEAR reads which preset is loaded on the FM3 when it measures and when you press "Save in SEAR".
- **Your saved preset is always kept.** If the slot differs from what was measured, SEAR saves it anyway and lists the
  differences. Fixed: a reverb such as "Room, Studio" was reported as a different model ("Studio").
- In the Library's run list, each run is marked **"🎛 your rig"** (with its slot and name) or **"SEAR"**.

This update also downloads a new runtime package: the FM3 connection learned to read the loaded preset's number.

## 1.0.2 — 2026-10-14

**Rig research and screening**
- **An effect the research only guessed is no longer switched on.** Each extra block in a research answer now says where
  it comes from (a source about this recording, clearly heard on the record, or a guess); a guess is placed in the preset
  but bypassed.
- **A wah pedal is never left on during a run.** SEAR cannot move the pedal, and a wah parked at a random position
  spoiled the tone. It stays in the preset, bypassed, for you to rock live.
- The screening also tries the rig **without** each effect no source documents, and keeps it only if it sounds closer.

**Talk box (Formant) rigs**
- Fixed: rigs that switch the Formant off stopped at the screening ("bypass did not verify"). With a modifier on one of
  its controls, the FM3 can ignore the block's bypass — even from the front panel. SEAR now lifts the modifier while the
  Formant is off and puts it back when it is on.
- **Song presets: every scene is checked again at the end of a recall.** A change made for a later scene could switch a
  block in an earlier one (a talk box turned off in the intro after it had been checked). Now a recall that leaves a scene
  different from its run stops and says so, instead of reporting success. Known limit: a talk box that is on in one scene
  and off in another, with a modifier on its control, may not keep its per-scene state — the recall then tells you how to
  fix it on the FM3.

**Runs**
- The new-run window shows the **sound character next to the max reamps**; "▶ Run every part" asks each part's character
  too. The max reamps are now **24–65**.
- A short dropout of the FM3's USB audio ends a run less easily: SEAR waits a second before recording again.
- An ear tweak that only switches a block on or off now re-measures the listening level.

**Messages**
- When a job fails for a reason you can fix — FM3-Edit holding the USB port, the FM3 not found, a USB audio dropout,
  an empty preset, the CPU limit, an unknown firmware… — a window says what happened and what to do.

## 1.0.1 — 2026-10-13 (the first public release)

**Tone**
- **High-gain parts: less compression, less string noise.** After the search, SEAR turns the pedal's drive and then the
  amp's down as long as the match stays within two audible steps ("phase 1c — less gain"), and the final EQ's whole curve
  stays within −6 / +4 dB (before, bands stacked on one region could reach +7 dB of highs and −9 dB of low mids after the
  distortion: a thin sound with the pick and string noise up). Clean and crunch parts are unchanged. Both can be switched
  off in ⚙ Settings.

**Cab measurement**
- Its own minimal chain (Input → Cab → Output), the temporary preset named "Do not save", scene "SEAR".
- The number of cabs measured (of 2048) goes up at every cab, on the Home card and in the console's bar.

**Install and updates**
- **Downloads here, in [Releases](../../releases)**, and **automatic updates**: SEAR downloads a new version by itself,
  checks the author's signature and each file's checksum, then offers "Restart to update" (never while the FM3 is in use;
  songs, runs and settings kept).
- **The FM3's parameter tables are read from your own FM3-Edit** at the first start (they are no longer part of SEAR).
- SEAR runs without a console window: an icon next to the clock opens it or quits it (and asks first when a job is
  running on the FM3).
- Long jobs (a run, the cab measurement, the RoFormer install) have **■ Stop**: they stop safely and resume later.
- The RoFormer separator installs faster (its weights download while PyTorch installs) and an interrupted download
  resumes where it stopped.
- SEAR runs as compiled code, without a TypeScript toolchain.
- The full licence texts of the components SEAR ships are in its `licenses\` folder.

**Library and pages**
- Parts in sequence: the page follows the next part's run by itself; at the end it asks which new runs the song uses —
  and after a single re-run it asks whether to use the new run.
- Audio plays only in the window in use (a DI recording no longer restarts the last A/B listen).
- Fuzz pedals keep their gain on clean and crunch parts; the Rotary (Leslie) always gets defined settings.
- Rig research: sources ranked, searches in the artist's own language (Japanese, Korean, Italian…).
- A voluntary donation button.

## 0.9.0-beta.1 — 2026-10-11 (private beta)

- First private beta: the portable folder (SEAR.exe / SEAR.cmd), English and Italian, the optional RoFormer separator and
  the cab measurement from the Home, bug reports saved as a file for testers without GitHub.
