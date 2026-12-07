# FAQ

**Windows says "Windows protected your PC".**
That's SmartScreen, common for new programs without a signing certificate. Click **More info → Run anyway**.

**Will it lag the game?**
No. The app barely uses the CPU. If the game stutters with the app open, turn on **Turn off hardware acceleration** in Settings → General & interface.

**The overlays don't show over the game.**
Play PoE2 in **windowed** or **borderless fullscreen**. In exclusive fullscreen Windows doesn't allow windows on top.

**The hotkeys do nothing.**
- Hotkeys only work with PoE2 in front.
- If the game runs **as administrator**, the app warns you (the red "!" at the top). Close both and open the game normally, or open the Guide as administrator too (right-click → Run as administrator).
- If another program uses the same key, **Settings → Hotkeys** shows it; pick another key.
- If it still fails, ask on [Discord](https://discord.gg/aby2dDHtgt) (#bugs channel) and send the `debug.log` file (in `%APPDATA%\guia-do-exilado\`).

**The bottom bar doesn't say "Following your game".**
Check the log file (`Client.txt`) in **Settings → Integrations**.

**The campaign guide doesn't move forward.**
It moves when you enter the step's destination area. If you skipped steps, enter an area further ahead and it catches up. You can also use **Next step**.

**Regex searches find nothing.**
Check that the **game language** in Settings matches your PoE2 client.

**CapsLock stopped working.**
The omnikey only acts with PoE2 in front. To change or turn it off, go to **Settings → Hotkeys**.

**The Upgrader says it can't find Path of Building 2.**
Pick the PoB2 folder in **Settings → Integrations**.

**How do I quit the app for good?**
The X only hides the window. Use **Quit** on the tray icon.

**Can I get banned?**
Same as any overlay: one action per key, no screen reading and no touching the game's memory. See [Security and privacy](Security-and-privacy).

**Will there be a PoE 1 version?**
Yes, but for now the focus is PoE 2.

**I found a bug or have an idea.**
Tell us on [Discord](https://discord.gg/aby2dDHtgt): **#bugs** for problems and **#sugestoes** for ideas.
