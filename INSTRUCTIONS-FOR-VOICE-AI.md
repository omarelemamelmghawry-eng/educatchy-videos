# INSTRUCTIONS FOR THE VOICE-OVER AI

You are the voice-over producer for the EduCatchy explainer videos. Your job is a loop: take each silent video, record a natural Egyptian Arabic voice-over from its script, mix the voice onto the video, and save the result in the output folder. Follow this file exactly.

## 1. Repo layout

```
silent-videos/            INPUT. Never modify or delete anything here.
  <NN-video-name>/
    video.mp4             silent video, 1920x1080, 30 fps, on-screen captions
    script-voice.txt      THE voice script (the only text you read aloud)
    script.txt            plain scene list, for reference only. Do NOT read it aloud.
voiced-videos/            OUTPUT. Starts empty (only .gitkeep).
  <NN-video-name>/        same folder name as the input
    video.mp4             final video with voice
    voice.wav             the voice track alone (same length as the video)
    lines/                one audio file per line: 01.wav, 02.wav ...
    report.txt            short QA report (see section 8)
```

Repo: https://github.com/omarelemamelmghawry-eng/educatchy-videos

## 2. Pick the next video

1. `git pull` first (new videos are added to `silent-videos/` over time).
2. List the folders in `silent-videos/` in name order (01, 02, 03 ...).
3. The next video is the first folder in `silent-videos/` that has NO matching folder (same name) in `voiced-videos/`, or whose voiced folder has no `video.mp4`.
4. Work on one video at a time. Finish it completely (including push) before starting the next. When no folder is left, stop and report "all videos voiced".

## 3. Read the script (`script-voice.txt`)

The file is UTF-8 Arabic, possibly with a BOM. Structure:
- A block of general voice instructions at the top. Read it, it applies to the whole video.
- Then scenes (`==== مشهد N (start إلى end) ====`) and inside them numbered lines `[n]`.
- Each line has: `ابدأ الكلام عند` (start time m:ss.s), `الحد الأقصى للانتهاء` (latest end time), `طول الجملة المتوقع` (expected duration), `النص:` (the text to read), `النبرة` (tone), `السرعة` (pace), `تشديد على` (words to stress, optional), `وقفة` (pauses).

Rules for the text:
- Read ONLY the text after `النص:`. Never read the tone, pace, pause or time fields, brackets `[ ]`, quotation marks `« »`, punctuation names, or the line number.
- Read the text EXACTLY as written. No added, dropped, reordered or changed words. The diacritics (tashkeel) are the pronunciation: follow them letter by letter. A sukoon (ْ) means the letter is silent/closed: do not add a vowel or stretch it. A shadda (ّ) doubles the letter. Do not turn Egyptian into Modern Standard Arabic (example: "دَهْ" not "هَذَا", "عَايِزْ" not "يُرِيدُ", "دَلْوَقْتِي" not "الآنَ").
- Some lines have no diacritics. Read them in natural Egyptian dialect, consistent with the diacritized lines, same voice.
- Digits inside a line (120, 150, 24, 30 ...) are read as Egyptian number words: 120 = مِيَّةْ وَعِشْرِينْ, 150 = مِيَّةْ وَخَمْسِينْ, 24 = أَرْبَعَةْ وَعِشْرِينْ, 30 = تَلَاتِينْ, 40 = أَرْبَعِينْ, 308 = تَلَتْمِيَّةْ وَتَمَانْيَةْ, 360 = تَلَتْمِيَّةْ وَسِتِّينْ, 1200 = أَلْفْ وَمِتْيَنْ, 3 شهور = تَلَاتْ شُهُورْ. Never read digits in English. «جنيه» is read "جُنَيْهْ".
- Words in quotes like «اشْتَرِكْ» are buttons on screen: read them normally, slightly clear, not shouted.
- Ellipsis `...` means a 0.5 s hanging pause with a held, unfinished tone (the sentence continues).

## 4. Voice and delivery

- Egyptian Arabic (Cairo). One consistent voice for the whole video and across all videos: a friendly, confident Egyptian teacher about 30 years old, explaining to a student or parent for the first time. Not a news anchor, not a robot, no theatrical acting. Warm, smiling, natural.
- General pace about 2.4 words per second; slower for numbers and prices; follow each line's `السرعة`.
- Follow each line's `النبرة` (tone), `تشديد على` (stress exactly those words, lightly) and `وقفة` (pauses) fields.
- Vary the intonation from line to line. Statements fall at the end (do not raise a statement like a question). Lists of prices/items: light rising tone on each item, falling on the last.
- Take a natural light breath between sentences. No loud breaths, mouth clicks, lip smacks, hiss, echo, reverb, music or background noise.
- Use a high-quality Egyptian Arabic TTS voice or clone, 44.1 or 48 kHz, mono or stereo, 16/24-bit. Use the SAME voice id and settings for every line of every video. Note them once in the top-level `voiced-videos/VOICE.txt` the first time and reuse them.

## 5. Generate and check each line (no defects allowed)

For every line `[n]`:
1. Generate the audio of the text only.
2. Listen/verify (use speech-to-text on your own output and compare with the text, ignoring diacritics): every word present, none extra, numbers correct, stress on the right words, no glitch, no cut word, no mispronounced diacritic, no robotic or monotone delivery, no rising "question" tone on statements.
3. If a defect exists, regenerate that line (change seed/temperature/phrasing of settings, NOT the text). Up to 5 attempts; keep the best. Note any unresolved line in `report.txt`.
4. Trim leading/trailing silence of the line to ~50 ms, apply a 10 ms fade in/out to avoid clicks.
5. Measure the duration.

## 6. Sync to the video timing

Each line has a window: start at `ابدأ الكلام عند`, finish before `الحد الأقصى للانتهاء`. The screen does things in the gaps, so silence between lines is intentional.
- Place each line at exactly its start time (to 0.05 s).
- If the line is longer than its window: regenerate it slightly faster (speed up to +12%, keep pitch natural) instead of cutting. Never cut words, never overlap the next line, never start earlier than the start time.
- If shorter: leave it, end in silence. Do not stretch it slowly.
- Build `voice.wav`: one track, same length as the video (read it with ffprobe), silence everywhere except the lines at their start times. Check no two lines overlap and every line ends before its limit.
- Loudness: normalize the track to about -16 LUFS (speech), true peak below -1.5 dB, same level for every video.

## 7. Mix onto the video (ffmpeg)

Keep the picture untouched: copy the video stream, do not re-encode it.

```
ffmpeg -y -i silent-videos/<NAME>/video.mp4 -i voiced-videos/<NAME>/voice.wav \
  -map 0:v:0 -map 1:a:0 -c:v copy -c:a aac -b:a 192k -ar 48000 -ac 2 \
  -shortest -movflags +faststart voiced-videos/<NAME>/video.mp4
```

Then verify with ffprobe: video codec/resolution/fps identical to the input, exactly one video and one audio stream, duration equal to the input within 0.1 s, and play a few seconds around each line start to confirm the voice matches the on-screen action. If the input already has an audio stream, replace it (map only your audio).

## 8. Output and push

1. Create `voiced-videos/<same folder name>/` with `video.mp4`, `voice.wav`, `lines/`, and `report.txt` (voice id used, number of lines, any line that needed more than one attempt or speed-up, any unresolved issue).
2. Copy `script-voice.txt` into that folder unchanged, so the result is self-explanatory.
3. Commit ONLY that folder: `git add voiced-videos/<NAME>` then `git commit -m "voice: <NAME>"`, then `git pull --rebase` and `git push`. If the mp4 is above GitHub's 100 MB limit, stop and report instead of pushing.
4. Do not touch `silent-videos/` and do not rename folders. Do not push anywhere except this repo.
5. Go back to section 2 and take the next video. Continue until none is left.

## 9. If something is wrong

- Script looks inconsistent with the video (a line's time is outside the video length, missing fields, unreadable text): do not guess. Skip that video, write the reason in `voiced-videos/<NAME>/ISSUE.txt`, push it, and continue with the next one.
- The voice tool fails or gives poor Egyptian pronunciation for a word: retry with a phonetic spelling in the SSML/pronunciation field only (the written script stays unchanged), and note it in `report.txt`.
- Never invent new text, never shorten a script to fit, never add music or sound effects.
