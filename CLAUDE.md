# CLAUDE.md

Guidance for Claude when working in this repository.

## Project overview

This repository holds the translations and presets for FxSound, mostly
contributed by the community:

- `Strings/` — one text file per language, built into the FxSound app.
- `Presets/Bonus/` — official bonus presets.
- `Presets/Community/` — presets from the community.

The app, `fxsound2/fxsound-app`, includes this repository as the `Resources`
submodule. A change here reaches users only after the submodule is updated there
and a new version is released.

## Strings

### File format

`Strings/FxSound.txt` is the English master. Every other file is
`FxSound.<code>.txt`, in UTF-8 without a byte order mark:

```
language: German
countries: de at ch

"English text" = "Translated text"
```

The app reads it with JUCE's `LocalisedStrings`, one entry per line:

- The English text on the left is the key. It must match the master exactly,
  including spaces, punctuation and `\r\n`. A key that differs is ignored, and
  users see English. Never translate or "correct" the left side.
- A quote inside the text must be written `\"`. An unescaped one cuts the key or
  the translation short. `'` and `\'` both work.
- Use straight quotes and three dots in keys, as in the master, not `’` or `…`.
  Editors that autocorrect are a common cause of broken keys.
- Write a line break as `\r\n`. An entry can't span two lines.

### Translation rules

- **`%s` is critical.** Texts with `%s` are used as C format strings. The translation
  must have exactly one `%s` and no other `%`. A wrong one can crash the app.
- Keep leading and trailing spaces where the English text has them, unless the
  language doesn't need them. Some texts are joined, such as `"Preset: "`.
- Keep product and technical names: FxSound, Windows, dB, Hz, key names.
- Keep texts about as long as the English ones. Buttons and settings labels have
  little room.
- Use the terms already used elsewhere in the same file.
- A translation that is the same as the English is fine for names and loan words.

### Adding or changing English texts

A new or changed text starts in the app's code as `TRANS("...")`. Then:

1. Add it to `FxSound.txt`, with the same text on both sides.
2. Add it to every language file. If you can't translate it well, say so in the
   PR so that a native speaker can check it.
3. If a key changes, change it in every file, or its translations are lost.

### Adding a language

1. Copy `FxSound.txt` to `FxSound.<code>.txt` and fill in the two header lines.
2. The app also needs changes, in fxsound-app: an entry in
   `fxsound/Source/GUI/FxLanguage.cpp`, the file in `FxSound.jucer` and
   `FxSoundWin7.jucer`, and a font if the default one lacks the characters.

The codes are FxSound's own and not always the standard ones: `ba` is Bosnian
and `ua` is Ukrainian. Don't rename existing files; `fxsound.hu.txt` is lowercase
and the app refers to it by that name.

## Presets

- Presets are `.fac` text files saved by FxSound. Don't edit the values by hand or
  reformat them. The name inside the file (third line) should match the file name.
- Names and contents must follow the community guidelines in README.md, which has
  no age restriction. When unsure about a name, leave the decision to the
  maintainer.
- Don't accept archives or executables; ask for the `.fac` files.
- The presets installed with the app are in fxsound-app
  (`Installer/Resources/Factsoft`), not here.

## Contribution conventions

- Translation PRs should target the `translation` branch, as README.md says. PRs
  to `main` are also accepted, so don't reject one only for that.
- Commits: conventional commits, one line, e.g. `fix: correct german hotkey text`.
  Don't insist on this with community contributors.

## PR review priorities

Contributors are often not developers. Be friendly, and explain how to fix
something in plain words.

1. **`%s` and other `%` signs** match the English text. Always check this first.
2. Every key matches the master: none missing, none changed, no duplicates.
3. Quotes are escaped, each line is complete, and the file is UTF-8.
4. Only the intended lines changed, not the whole file because of line endings or
   sorting.
5. Quality: meaning, tone, consistent terms, and text that is too long. Say how sure
   you are, and suggest a native speaker's check when you aren't.
6. No offensive text, advertising, links or unrelated content hidden in a
   translation. This matters most in languages the maintainer can't read; give a
   short back-translation of anything unusual.

For Arabic and Persian, how the text is shaped and ordered is being discussed in
open issues and PRs. Don't convert text to presentation forms or reverse it;
leave that decision to the maintainer.

## What not to do

- Don't merge, close or assign issues or PRs.
- Don't rewrite a contributor's translation because of style preference.
- Don't replace a human translation with a machine translation.
- Don't remove a language or a preset without being asked.
