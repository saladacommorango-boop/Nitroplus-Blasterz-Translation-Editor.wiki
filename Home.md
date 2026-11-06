# Nitroplus Blasterz — Translation Editor

**Version 1.12 | Created by GK with AI assistance**

## About

A free, community-oriented manual translation editor for **Nitroplus Blasterz: Heroines Infinite Duel (PC)**.

This tool was developed primarily to review and improve the Brazilian Portuguese fan translation, allowing human translators to correct mistakes, compare the original Japanese and English texts, and modify existing translations.

It can also be used to create new translations, subject to the game's font and character limitations.

## Features

- Extract and edit game text.
- Compare Japanese (JP), English (EN), and Brazilian Portuguese (PT-BR).
- Edit dialogue in a visual novel-style text box.
- Limit S1/S2 dialogue to three lines to help prevent text overflow.
- Edit S3 menu text without the three-line restriction.
- Open installed translations or compatible installer ZIPs.
- Save and reopen translation projects.
- Generate modified game files.
- Install translations with automatic backup and restoration.
- Copy JP + EN + PT text for external human or AI-assisted review.

## Language limitations

**This editor was designed for Brazilian Portuguese.**

Support for accented characters and other special characters depends on the game's existing fonts and the mappings implemented in the editor.

Some other languages may work partially, but complete compatibility is not guaranteed. Spanish, French, German, and other languages requiring unsupported characters may need additional font modifications.

The editor does not automatically add missing glyphs.

## Getting started

Before installing a translation, create a folder named `Backup_Originais` containing copies of these four files from the original, unmodified game:

- `a0bhcc0t0ba0chgo0gtttbh0fih6tzbgvsc`
- `axmetear0r0zf00dzf0erz0geyraafkrzf2`
- `u00gShcmpphbia0v0iwiiuixdtsTtimwap`
- `nfumbyij0nyrn0gzrnXuyl0Duyuhumn0nxz`

The backup folder can be placed inside the game's main directory (outside `data`) or anywhere else.

Extract the editor ZIP and run `INICIAR_EDITOR.bat` on Windows. Python is required.

You can open a compatible installed translation or a translation installer ZIP, then select your original backup folder when prompted.

The editor uses these original files to compare and reconstruct the translation. The Japanese file provides the JP comparison text.

After editing, save your project and generate or install the modified files.

**Do not delete your original backup.**

## Important notes

- This is an unofficial fan-made tool.
- The game itself is not included.
- No original game assets are distributed with the editor.
- The three-line dialogue limit is based on visual testing and is an approximation, not a guarantee for every possible text.
- Always test modified translations in-game.
- Keep backups before modifying game files.

## AI disclosure

This tool was developed by **GK with assistance from artificial intelligence (ChatGPT)**.

AI was used to assist with programming, technical investigation, and development. Human review and in-game testing remain important, especially for translation accuracy and technical compatibility.

## Credits

**GK** — Project direction, testing and publication.

**ChatGPT (OpenAI)** — AI-assisted programming and development.

This project is not affiliated with or endorsed by the game's developers or publishers.