# Maintaining this wiki

This wiki is kept in the style of an *LLM wiki*: a set of linked Markdown pages that a person or an AI agent keeps current from the project's sources, with an index ([[Home]]), a change log ([[Wiki Log]]) and these rules. They apply to everyone who edits it, people and agents alike.

## What goes where

- **The wiki:** how-to guides, troubleshooting, FAQ and other help for players: things that don't change with each commit.
- **The code's `docs/` folder:** reference that has to match the code: settings, compatibility results, GPU coverage, design documents. The wiki **links** to those pages and doesn't copy them, so nothing is kept in two places.
- When a fact belongs in `docs/`, link to it. Summarise in one line at most.

## Sources, and what not to write

- Every fact comes from the code, the `docs/` folder, the README, a release, or a test that was run. Name the source in the [[Wiki Log]].
- Don't write what wasn't checked. If something is untested, say so ("not tested", "should work").
- **Never** add game files, keys, decrypted files, download links, or instructions for dumping or decrypting games.
- No personal details: user names, home folder paths with names, machine names, email addresses.
- PriSm5 has no game-specific code beyond each game's profile. Don't describe per-game hacks as features.

## Format (GitHub wiki)

- One page per `.md` file. The file name is the page name, with `-` for spaces: `Install-on-Linux.md` is "Install on Linux".
- Folders are flattened: every file name must be unique.
- Links between pages: `[[Page Name]]`, or `[[Shown text|Page Name]]`. GitHub's order is **text first, page second**, the reverse of Obsidian's. Links to a section: `[[Page Name#section-anchor]]`.
- Links into the code: full URLs, `https://github.com/andrewrduncan/PriSm5/blob/main/...`. Relative paths don't work from the wiki.
- No YAML front matter. GitHub shows it as text.
- `Home.md` is the front page and index. `_Sidebar.md` and `_Footer.md` appear on every page.

## Style

- Plain English, short sentences, the reader as "you".
- Steps as numbered lists. Paths, commands and file names in `code`.
- One topic per page. Long pages get a contents line at the top.
- Dates in full (2026-12-19), never "today" or "last week".

## Making a change

1. `git clone git@github.com:andrewrduncan/PriSm5.wiki.git` (or pull it).
2. Edit or add pages. A new page gets a line on [[Home]] and in `_Sidebar.md`.
3. Add a row at the top of the [[Wiki Log]].
4. Check that every `[[link]]` names a page that exists.
5. Commit and push. Pushes go live at once: there's no review.

## Keeping it current

After a release, or a change to the README or `docs/`, check these pages against it:

| When this changes | Check |
|---|---|
| A release | [[Getting Started]], the install pages, [[Platform Status]] |
| `docs/compatibility.md` | [[Troubleshooting#specific-games]], [[FAQ]] |
| `docs/prism5-os.md` (the app) | the how-to guides, [[Files and Folders]] |
| `docs/linux.md` | [[Install on Linux]], [[Troubleshooting#linux]] |
| Game check messages (`crates/dsconfig/src/game.rs`) | [[Troubleshooting#a-game-is-greyed-out]] |
| New issues that repeat | [[Troubleshooting]], [[FAQ]] |
