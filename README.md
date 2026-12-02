# PartyTalk

**Your Pokémon party talks to you.** PartyTalk is a mod for fan games made with
**Pokémon Essentials v21 or v20.1**. Each Pokémon in your party becomes a character
with its own personality, moods and memories. They react to battles, pick their own
moves, can refuse your orders, and chat with you (and your stream) in a Twitch-style
chat page.

▶ Watch the video to see it in action: [LINK](https://youtu.be/zE6MjYM4yKg)

## What you need

- A **Windows** PC.
- A fan game made with Pokémon Essentials v21 or v20.1 (the folder with `Game.exe`).
- An **AI key**. Claude is recommended; OpenAI, Google Gemini, OpenRouter or free
  Ollama also work. A few dollars of credit lasts many hours of play. No key yet?
  Setup has a free test mode with canned replies.
- Python (setup checks for it and opens the download page if it's missing).

## Install

1. Go to **[Releases](../../releases/latest)** and download the `PartyTalk-x.xx.zip` file.
2. Right-click the ZIP and choose **Extract All**.
3. Open the `PartyTalk` folder and double-click **`Setup PartyTalk.bat`**.
   If Windows says "Windows protected your PC", click **More info**, then **Run anyway**.
4. Follow the steps. The full guide is `README.md` inside the ZIP.

PartyTalk never changes your game's own files: it adds one folder to the game's
`Plugins` folder. Delete that folder to remove it.

## Keep your key safe

Your key is saved in a file called `.env` in the PartyTalk folder. Never share that
file, show it on stream, or upload it anywhere.

## Good to know

- AI calls cost a little money on your AI account. Turn auto-reload off on that
  account so it can never spend more than you put in.
- Optional voices are downloaded separately by `Install voices (optional).bat`
  (LibriSpeech readers, CC BY 4.0).

## Disclaimer

PartyTalk is an unofficial fan project. It is not affiliated with or endorsed by
Nintendo, Game Freak, Creatures Inc. or The Pokémon Company. Pokémon and all related
names are trademarks of their respective owners. PartyTalk contains no game files,
ROMs, sprites or music: you need your own Pokémon Essentials fan game.

Made by Sam, with Claude. MIT licence (see `LICENSE`).
