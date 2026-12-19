# Report a bug

Good reports get fixed. Reports that a game **works** are just as useful, especially from NVIDIA and Intel cards, which PriSm5 isn't tested on.

## 1. Check first

- [[Troubleshooting]] and the [known issues](https://github.com/andrewrduncan/PriSm5/blob/main/docs/known-issues.md).
- The game's entry in the [compatibility list](https://github.com/andrewrduncan/PriSm5/blob/main/docs/compatibility.md): your problem may already be listed there.

## 2. If the game is stuck but still drawing

On an endless loading screen, for example, press **Ctrl+F10** in the game's window and wait a few seconds before closing it. PriSm5 then records what each of the game's threads was waiting for (a `threads-N` folder beside the log).

## 3. Collect the logs

In PriSm5, **Settings > Open logs** opens the logs folder.

- Zip the newest session's folder.
- If the game didn't start from the PriSm5 app, also add its log from `os-logs`.
- For a problem with shader preparation, zip the whole logs folder.
- **Linux:** a game's own runs are in the cache folder's `linux-runs` directory. Keep `prism5.log`, and `crash.log` if there is one.

Logs leave out your user name, your computer's name and your profile folder. Thread and memory reports (Ctrl+F10) can contain paths and raw memory: look through them before posting them publicly.

## 4. Open an issue

- [Bug report](https://github.com/andrewrduncan/PriSm5/issues/new?template=bug_report.yml): what happened and where, what you expected, your computer (processor, graphics card, driver version, memory, operating system) and the zip.
- [Compatibility report](https://github.com/andrewrduncan/PriSm5/issues/new?template=compatibility_report.yml): how a game runs on your machine.
- [Feature request](https://github.com/andrewrduncan/PriSm5/issues/new?template=feature_request.yml).
- Questions and help: the [Discord](https://discord.gg/rSr5JhxxtZ).

Never attach or link game files, keys, decrypted files or saves you didn't make.

Pull requests aren't accepted for now. Issues are the way to help ([contributing](https://github.com/andrewrduncan/PriSm5/blob/main/CONTRIBUTING.md)).
