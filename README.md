# minMaj UI mock

A clickable HTML mock-up of the in-game UI for **minMaj**, a 2D isometric kingdom-management game where heroes act on their own. It is a design study: every panel, tab and card is drawn here first, then built in Unity.

**Open it:** https://snedden.github.io/minmaj-ui-mock/

## What to try

- Click anyone on the map to show their board on the left; click any part of the board to pin its card.
- Hover anything to read the footer bar under the map.
- Open a hero's book to pause the game.
- The pickers above the game switch between design variations. The **Skills** and **Abilities** pickers include several alternative progression layouts. **Wizard is** changes how far she has progressed (4, 8 or 11 known abilities). Older visual studies sit under **Archive**.

## Progression layout comparisons

- [Folio + Codex](https://snedden.github.io/minmaj-ui-mock/?skills=folio&abilities=codex&wizard=seasoned#wizard-knowledge) — compact two-school overview, next mastery target, and a selected-ability detail with a scannable list.
- [Milestone path + Rune grid](https://snedden.github.io/minmaj-ui-mock/?skills=path&abilities=runes&wizard=master#wizard-knowledge) — all four mastery steps with their grants, plus a larger two-column ability index.
- [Cards + Medallions](https://snedden.github.io/minmaj-ui-mock/?skills=cards&abilities=medallions&wizard=fresh#wizard-knowledge) — comparison with the earlier card and icon-grid explorations.
- [Ladders + Skill ladders](https://snedden.github.io/minmaj-ui-mock/?skills=ladder&abilities=ladders&wizard=master#wizard-knowledge) — progression tracks shown together.

Other useful links: `#warrior-pack` (a board's tab), `#wizard-equipment` (a book's page), `?abilities=byuse&wizard=seasoned`.

## Run it locally

It is one static page (`index.html`) and its art (`art/`). Masked art needs a real origin, so serve the folder instead of opening the file:

```
python -m http.server 8731
```

Then open http://localhost:8731.

## The ChatGPT branch

This branch is for changes by ChatGPT. `main` is left untouched.
