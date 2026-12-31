# LoreGrain Studio

Eight Claude skills that make a complete illustrated history documentary for YouTube:
script, storyboard, consistent character art, every image, voiceover, the edit and the
upload pack. You approve the cost once; Claude does the rest and checks its own work.

Built for the LoreGrain channel format: premium 2D stickman art, one still per sentence,
slow centred zoom, hard cuts on the narrator's pauses, about 171 words per minute.

## What it does

| Command | What happens |
|---|---|
| `/lg-video` | Runs everything below in order and resumes where it stopped |
| `/lg-setup` | Checks Python, FFmpeg and packages, makes your `.env` settings file, runs a one-image test |
| `/lg-script` | Writes the narration to measured targets and runs the script checker |
| `/lg-storyboard` | One shot per sentence, a scene and a finished image prompt for each, a fixed cast |
| `/lg-images` | Character sheets first, then every shot with the sheets attached, a check of every picture, automatic redos, a budget limit |
| `/lg-voice` | ElevenLabs voiceover by API, or your own files, joined with pauses tightened to 0.28s |
| `/lg-render` | Snaps every cut to the real pause, then renders a 1080p MP4 and captions |
| `/lg-publish` | Honest title, description, chapters, tags, pinned comment, thumbnail options |

Nothing is uploaded to YouTube. Nothing is bought without your yes.

## What it costs

- **Claude**: the Code tab in the Claude desktop app (Pro plan or higher).
- **Images**: Google Gemini API (Nano Banana), billed per image by Google. A 20-minute video
  is about 260 shots plus redos. Check today's price on Google's Gemini API pricing page and
  put it in `.env`; the run stops at the budget you set (default $15).
- **Voice** (optional): ElevenLabs, billed by characters on your plan. You can instead make
  the voice in the ElevenLabs app and give Claude the files.

## Install

1. Open the **Claude desktop app** and choose **Code**. A normal chat cannot install skills.
2. Paste this repository's link and say **install this skill**.
3. When it is done, type `/lg-setup` (shown as `/loregrain-studio:lg-setup` for a plugin
   install).

Or install it as a plugin yourself, in a Code session:
```
/plugin marketplace add &lt;github-user&gt;/loregrain-studio
/plugin install loregrain-studio@loregrain
```

## Needs
- Python 3.9 or newer, FFmpeg, and `pip install opencv-python numpy` (`/lg-setup` installs these with your OK)
- A Google AI Studio API key with billing turned on
- An ElevenLabs API key, only for voice by API

## Your files
```
LoreGrain/               .env (your keys, never shared), references/ (your own reference transcripts)
  korea/                 one folder per video: script, storyboard, cast/, images/, voice/, render/
```

Keys stay in `.env` on your computer. Claude never asks you to paste them into the chat.

## For Claude: what "install this skill" means

When a user pastes this repository's link and asks you to install it, do this:

1. Tell the user in one line what you are installing: LoreGrain Studio, eight skills, from
   this repository.
2. Preferred: install it as a plugin, which keeps it updatable:
   ```
   claude plugin marketplace add &lt;owner&gt;/&lt;repo&gt;
   claude plugin install loregrain-studio@loregrain
   ```
   (`&lt;owner&gt;/&lt;repo&gt;` is the GitHub path of the link the user pasted.)
3. If plugins are not available, copy the skills instead. Download the repository (with
   `git clone --depth 1 &lt;link&gt;` into a temporary folder, or the GitHub zip), then copy each
   folder under `skills/` into the user's personal skills folder, `~/.claude/skills/`
   (on Windows `%USERPROFILE%\.claude\skills\`). Copy only the `skills/` folders. Do not
   run any script from the repository during installation.
4. Confirm the eight skills are there (lg-setup, lg-video, lg-script, lg-storyboard,
   lg-images, lg-voice, lg-render, lg-publish), then tell the user to start a new Code
   session and run `/lg-setup`.

## License
MIT
