# Obsidian CSS snippets

Shared CSS snippets for Obsidian vaults. Each vault's `.obsidian/snippets` folder is a
directory junction pointing here, so a snippet edited in any vault lands in this repo.

## Snippets

| File | What it does |
|---|---|
| `adjust-line-limit.css` | Wraps text at 900px (`--file-line-width`), draws a dashed guide line at that width, and aligns the text column to the left. Needs Settings → Editor → Readable line length on. |
| `bookmark-highlight.css` | Adds a ⭐ before chosen files in the File Explorer (edit the paths in the file). |
| `dim-frontmatter.css` | Fades the properties / frontmatter block (opacity in `--frontmatter-dim-opacity`); full opacity on hover or while editing it. |
| `heading-color.css` | Coloured headings in the dark theme. |
| `heading-size.css` | Smaller headings in Live Preview and Reading view (sizes in `--h1-size` … `--h6-size`). |
| `source-mode-plain-headings.css` | In Source mode, shows headings at the same size as body text. |
| `task-status.css` | Custom task statuses: `[/]` partial, `[>]` carried forward, `[-]` dropped. |
| `underline-links.css` | Underlines internal links. |
| `unresolved-links.css` | Shows links to notes that don't exist yet in red with a dashed underline (colour in `--unresolved-link-color`). |

## Use in a vault (Windows)

```powershell
git clone <this-repo-url> C:\path\to\obsidian-snippets
```

```powershell
$vault = "C:\path\to\your-vault"
Rename-Item "$vault\.obsidian\snippets" "snippets.bak"   # skip if the folder doesn't exist
New-Item -ItemType Junction -Path "$vault\.obsidian\snippets" -Target "C:\path\to\obsidian-snippets"
```

Then turn on the snippets you want in Obsidian: Settings → Appearance → CSS snippets.
Which snippets are on is saved per vault, in `.obsidian/appearance.json`.

On macOS/Linux use `ln -s /path/to/obsidian-snippets /path/to/vault/.obsidian/snippets`.
Obsidian on mobile does not follow links; copy the files there instead.
