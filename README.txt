POVTORI FM v2.4.0: Russian and German A1/A2 radio, USB edition
===============================================================

START
1. Copy the whole Povtori-FM folder onto your USB stick.
2. Open the folder and double-click "Start Povtori FM.cmd" (or "Povtori FM.html").
   Chrome or Edge work best. Firefox works too.
3. Press Слушать (Listen).

Keep the app, data, voice and ai folders next to "Povtori FM.html". The page loads them from there.


SOMETHING BROKE?
Scroll to the bottom of the page and open "Debug log". It lists every warning and error,
plus what the app did, and keeps the previous visit. Press "Save as .txt" or "Copy log"
and send it. Your API key never shows up in it.


UPDATE
Double-click "Update Povtori FM.cmd". It downloads only the files that changed or are
missing, checks each one, then puts it in place. Usually a few MB. It also repairs a copy
with missing or damaged files. If Windows says "Windows protected your PC", click
More info, then Run anyway.


NEW IN v2.4.0
- German side: tap Deutsch at the top. Hosts Nina and Tom, the story of Lena and her
  cat Bruno in Berlin, a 12-lesson German course, German voices, games and dictation.
  It keeps its own words and progress. Tap Русский to go back.
- Questions and story ideas take up to 5000 characters.


NEW IN v2.3.0
- New look: Red (Crayola) #ED254E and Gunmetal #002A32. Red header band with a diagonal
  cut and doodles, white cards, a red dial, bold condensed headings. Light and dark mode.


NEW IN v2.2.1
- The mini AI checks every line against the dictionary before it goes on air: made-up
  words, broken endings (ты покупаете), wrong cases (у Машу), wrong English meanings.
  Lines that pass get stress marks.
- Bigger models such as Qwen2.5 1.5B write better stories, use your story idea as the
  plot, and run about 3 times faster from the second episode on.


NEW IN v2.2.0
- Course: 30 hand-written lessons from A1 to A2, stress marks checked against a dictionary,
  a 3-question quiz after each. The radio plays the next lesson every other segment.
  The Story tab lists them all with Play and MP3 buttons.
- Word review round: Words tab, 2 minutes. Hear a word and pick its meaning, or type the
  Russian. Only right answers move a word to its next gap.
- Tap a word: tap any Russian word in the transcript for its meaning, stress and form.
  Add it to your words in one tap.
- Start Povtori FM.cmd and Update Povtori FM.cmd.


NEW IN v2.1.0
- The debug log above.


NEW IN v2.0.0 (full list: CHANGELOG.md, or What's new at the bottom of the page)
- Word review: each word you add comes back after 1, 3, 7 and 16 days.
  The hosts put due words into new stories and drills. The Words tab shows what is due.
  (Since v2.2.0 only the review round moves a word up.)
- Story quiz: 3 questions after each story, in the Game tab. Each right answer is a point.
  Turn it off in Settings: "Quiz after each story".
- Save as MP3: Story tab, "Take it with you", or "Save MP3" on a segment in the transcript.
  About 5 MB per 10 minutes. It needs the AI voices, so the voice folder has to be there.
  The file lands in your Downloads folder. Copy it to your phone.
- Media keys: earbuds, keyboard media keys and the lock screen control the radio.
  Play/pause, next = skip the segment, previous = replay the last line slowly.
- Dictation tab: hear a line, type it, see every wrong letter. On-screen Russian keyboard included.
- Progress tab: minutes per day, day streak, words known, quiz and dictation scores.
  A day counts with 5 minutes of listening, a finished quiz, or one dictation line.
- A2 mode: the A1 / A2 switch at the top. A2 adds past tense and cases.
- Bigger mini AI models now get prompts in their own chat format (see BIGGER MODEL).


UPDATE A COPY WITHOUT THE UPDATER
A copy from before v2.2.0 has no "Update Povtori FM.cmd". Download the new version once
and unzip it over the old folder. Your words, story, scores and progress live in the
browser, not in the folder, so they stay.
Windows CMD (not PowerShell), with the USB as E: and the old copy in E:\russian-radio-main:
  cd /d E:\ && curl.exe -fL -o radio.zip https://github.com/14ops/russian-radio/archive/refs/heads/main.zip && tar -xf radio.zip && del radio.zip


WHAT RUNS OFFLINE
- The radio, the 30-lesson course, built-in episodes, games, word drills and reruns
- Tap-a-word dictionary (12,206 words with their forms, loaded from the data folder)
- AI voices for Nika and Tyoma (Supertonic 3, loaded from the voice folder)
- A mini AI that writes new story episodes and word drills (Gemma 3 270M, loaded from the ai folder)
- Your words, docs (txt, md, pdf, docx), questions and story notes
- Recording yourself and the voice score (pitch, pace, pauses, syllables)


WHO WRITES NEW EPISODES (Settings, the Голоса button)
Pick one:

A) Mini AI on this computer (offline, free, the default)
   - Gemma 3 270M runs inside the browser from the ai folder. No setup, no account, no internet.
   - The first episode takes a while: the model loads (about 250 MB) and then writes.
     Built-in episodes play while it works. A computer with a decent graphics chip is much faster.
   - It is tiny. Expect clumsy, sometimes wrong Russian and translations that miss.
     Good for listening practice and laughs, not as a grammar reference.
   - It writes story episodes and word drills. Questions, docs and voice ratings need Claude or Ollama.
   - Want better Russian? Use a bigger model file (see BIGGER MODEL below).

B) Claude with your API key (needs internet)
   - Get a key at console.anthropic.com
   - Paste it in Settings, Writer, then press Test writer
   - The default model is filled in. Change it in Settings if you want.
   - The key goes only to api.anthropic.com. The page's security policy blocks every other address.
   - By default the key lives in memory and is gone when you close the tab.
     Tick "Remember the key on this computer" to keep it. "Forget key" wipes it.
   - Tip: make a separate key with a spend limit for this app. Each segment uses a little API credit.

C) Ollama on this computer (offline)
   - Install Ollama from ollama.com
   - In a terminal: ollama pull qwen2.5:7b
   - Quit Ollama, then start it so this page is allowed to talk to it:
       Windows (PowerShell):  $env:OLLAMA_ORIGINS="*"; ollama serve
       Mac or Linux:          OLLAMA_ORIGINS="*" ollama serve
   - In Settings pick Ollama, keep http://localhost:11434, press Test writer
   - Small models make more Russian grammar mistakes than Claude.

D) Built-in episodes only (offline). No setup.


BIGGER MODEL (better Russian, still offline)
1. On your computer, download a GGUF model file under 2 GB. Good picks:
   - Qwen2.5 1.5B Instruct, the q4_k_m file (about 1.1 GB). Best Russian of the small ones.
     https://huggingface.co/Qwen/Qwen2.5-1.5B-Instruct-GGUF
   - Gemma 3 1B IT, the Q4_K_M file (about 0.8 GB).
     https://huggingface.co/ggml-org/gemma-3-1b-it-GGUF
2. Settings (the Голоса button), Writer: Mini AI, then "Use a bigger model file" and pick it.
3. The browser saves it, so you pick it once per computer. "Back to built-in" undoes it.
4. Instruct models (Qwen2.5 Instruct, Gemma 3 IT) get prompts in their own chat format.
   Settings, "Prompt style": Auto picks it for you. Chat or plain forces one.
   In chat format the model also gets the story so far and your story ideas.
Bigger models write better and slower. A computer with a decent graphics chip helps a lot.
Speed with Qwen2.5 1.5B on a test computer without a graphics chip: 7 minutes for the
first episode, about 2.5 minutes for each one after it. Built-in episodes play meanwhile.
The debug log at the bottom of the page shows the speed on your computer.
Every line the mini AI writes goes through a dictionary check first. Lines with made-up
words, broken endings or a wrong English meaning stay off air.
Model files with "IQ" in the name are slow and low quality here. Avoid them.


VOICES
- AI voices load from the voice folder the first time you press Listen. Give it a few seconds.
- No voice folder? With internet, the page downloads the voice once (about 145 MB).
- Settings lets you swap Nika's and Tyoma's AI voice, or switch to your computer's own voices.
- Low memory computers might fail to load the AI voice. The page then uses device voices.


RECORDING
- Voice tab, Record, say the phrase, Stop. Allow the mic when the browser asks.
- In Chrome and Edge the browser's speech recognizer also checks the words. That part needs internet.


DATA
Everything you add is stored in this browser's local storage on this computer.
Your API key is not stored there unless you tick Remember.
Open the page in a different browser or computer and you start fresh.


CREDITS AND LICENSES (see the LICENSES folder)
- Supertonic 3 voice model by Supertone (OpenRAIL-M)
- Gemma 3 270M by Google, provided under the Gemma Terms of Use (copy in LICENSES)
- wllama, llama.cpp in WebAssembly (MIT)
- sherpa-onnx runtime (Apache 2.0), packaged by @3sln/donki-lle (MIT)
- Anthropic TypeScript SDK (MIT), pdf.js (Apache 2.0), mammoth (BSD 2)
- lamejs, a JavaScript port of the LAME MP3 encoder (LGPL 3.0), app/lame.min.js, unmodified.
- Dictionary and stress data: OpenRussian, https://en.openrussian.org (CC BY-SA 4.0),
  in data/dict.js and behind the stress marks in data/course.js.
  LAME: https://lame.sourceforge.net  lamejs: https://github.com/zhuker/lamejs
- Fonts: Golos Text, Oswald, JetBrains Mono (SIL Open Font License)
