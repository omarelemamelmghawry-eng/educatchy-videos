# EduCatchy explainer videos

Two top-level folders: `silent-videos/` (input, one folder per silent video; new videos go here) and `voiced-videos/` (output, filled by the voice-over AI, same folder names; see `INSTRUCTIONS-FOR-VOICE-AI.md`).

Each folder in `silent-videos/` holds:
- `video.mp4` : the finished video (1920x1080, 30 fps, silent, on-screen captions without diacritics)
- `script.txt` : plain scene list (scene number, start - end, text) for review
- `script-voice.txt` : the voice-over script for the AI voice: fully diacritized Egyptian Arabic, numbers as words, with exact timing per line (start time, latest end time), tone, pace, emphasis and pauses

Rules for the voice: read the text exactly as written (no added or changed words), keep each line inside its time window, stay silent between lines, natural human delivery.

Folders are numbered by the video plan. Demo data only (test site), no real users.
