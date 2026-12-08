# Apex What's New

The text of the "What's New" panel on the Apex Cobblemon modpack's title screen. The game reads these files straight from this repo when the title screen opens, so an edit here reaches players without a modpack update (GitHub can take about 5 minutes to serve the new copy).

| File | Tab |
|---|---|
| `news.md` | News |
| `events.md` | Events |
| `tips.md` | Tips |

`online.txt` must stay exactly `ok`. The title screen loads it first and hides the whole panel if it can't, so players who are offline or can't reach GitHub see no panel instead of an empty one.

## Formatting

FancyMenu markdown:

- `**bold**`
- a colored tag: `%#FF55FF%**BOSSES**%#%` (hex color, then the text, then `%#%`)
- `---` on its own line for a divider
- `- ` for a bullet

Avoid `§` color codes: they draw 1 px high and clip the first line.
