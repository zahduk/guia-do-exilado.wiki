# Security and privacy

Guia do Exilado works like a program open next to the game and follows GGG's rules for third-party tools: **each key press or click of yours does at most one action in the game**, and nothing happens on its own.

## What the app never does

- Read or change the game's memory.
- Inject code into the game.
- Capture the screen or read what is on it.
- Do more than one action per key press, or any action without you pressing a key or clicking.
- Ask for your password.

## What the app reads

- **The game log** (`Client.txt`): so the campaign moves forward by itself and the area layout and character level show up.
- **The clipboard**: only when you copy an item in the game (omnikey, Ctrl+D, Ctrl+Shift+C or your own Ctrl+C).
- **Which window is in front**: so hotkeys only work with PoE2 focused.
- **Mouse position and clicks**: only with the passive tree open (Alt+T) and while F7 is held, so the drawing and prices follow the game.
- **Your item filter**: the filter the game downloaded, for the Loot filter tab.

## What the app sends to the game

Always from a key press or click of yours, only with PoE2 focused:

- copy the item (Ctrl+Alt+C);
- paste a search (Ctrl+F and Ctrl+V): F6 menu, build gems and Instill;
- one chat message: macros, hideout, whisper to the seller and the filter update;
- ESC: a quick tap reaches the game normally; held, it opens the Guide.

## Internet

The app gets prices from the official trade site and poe.ninja and checks GitHub for updates. It **does not collect or send personal data**: no telemetry and no ads. Signing in to the trade site is optional, done on the official page, and the app never sees your password. Your builds, notes and searches stay on your computer.

## More details

- [SEGURANCA.md](https://github.com/zahduk/guia-do-exilado/blob/main/docs/SEGURANCA.md) (English section at the end)
- [PRIVACIDADE.md](https://github.com/zahduk/guia-do-exilado/blob/main/docs/PRIVACIDADE.md)
- [GGG policies](https://github.com/zahduk/guia-do-exilado/blob/main/docs/POLITICAS_GGG.md)

No third-party tool is officially approved by GGG, and they may change the rules at any time.
