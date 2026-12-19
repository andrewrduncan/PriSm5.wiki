# Add a game to Steam

PriSm5 can put a game in your Steam library as a non-Steam game, with the game's own icon and background as its library art. That's also how you play in **SteamOS Gaming Mode** or **Big Picture**.

There are two ways to set it up:

- **One entry per game.** Each game gets its own Steam entry and starts straight into the game.
- **One entry for the whole app.** Add PriSm5 itself (`prism5-os`) to Steam as a non-Steam game, and choose games from its console-style home screen. Steam's own **Add a Non-Steam Game** does this.

## One entry per game

1. In PriSm5, select the game and open its options (**Triangle / Y**, or **Tab**).
2. Choose **Add to Steam**.
3. If Steam is open, PriSm5 asks first, then closes Steam, makes the change and opens Steam again. Steam rewrites its list of non-Steam games when it closes, so it has to be closed during the change.

What the entry starts:

- If the game is [[installed as an app|Install a Game as an App]], the installed app.
- Otherwise your copy, where it is (`prism5-os --play <game>`, without the home screen).

Uninstalling an installed game points its Steam entry back at your copy. **Remove from Steam** in the same menu removes the entry.

## Things to know

- **Add games from the desktop, not from Gaming Mode.** When Steam itself started PriSm5 (Gaming Mode, Big Picture), PriSm5 can't close Steam under itself. Switch to the desktop, add the games there, then go back.
- **Which Steam user:** the one who signed in last.
- **Safety:** PriSm5 keeps a backup of Steam's list, `shortcuts.vdf.prism5.bak`, before each change, and changes only the entries it made.
- **Controllers:** all connected controllers play as one pad, so Steam Input can stay on with its default layout. If you remapped buttons in Steam Input, turn that off for these games: the game reads the controller itself too, so the original buttons would also press ([[Controllers and Keyboard]]).
