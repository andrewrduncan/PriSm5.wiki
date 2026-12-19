# Add-ons and owned content

## Add-on packages (DLC)

Put your own add-on packages in a folder named `Add-ons` in PriSm5's settings folder:

- Linux and macOS: `~/.local/share/PriSm5/Add-ons`
- Windows: `%APPDATA%\PriSm5\Add-ons`

Keep their original names, for example `EP9000-PPSA01341_00-DEMONSSOULSGIFT1.pkg`. The folders unpacked from them work too, under the same names. The game finds them when it starts, and its log says what it found. Restart the game after adding some.

**Demon's Souls:** the pre-order and Digital Deluxe items go to Stockpile Thomas's storage in the Nexus when a character loads. The pre-order weapon is under the weapons tab. The Digital Deluxe items go only to characters created while the add-ons are in place.

## "Do you own it?"

Some games check whether you own content that isn't in your dump: an add-on you bought, or the base game itself (Ghost of Yōtei doesn't start without it). PriSm5 never assumes you own anything. You tell it:

- **In the app (easiest):** the game's options have **I own this game** and **I own its add-on content** switches ([[The PriSm5 App#a-games-options]]).
- **In a file:** `owned.txt` in the settings folder, one line per game:
  ```
  PPSA26344 = game, all
  ```
  `game` is the base game, and `all` is every add-on. Instead of `all`, you can list the add-ons' labels; the game's log names each label it asks for.
- **For one run:** the `DS_OWNED_ADDONS` environment variable replaces the file.
