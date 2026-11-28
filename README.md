# minMaj UI mock

A clickable HTML mock-up of the in-game UI for **minMaj**, a 2D isometric kingdom-management game where heroes act on their own. It is a design study: every panel, tab and card is drawn here first, then built in Unity.

**Open it:** https://snedden.github.io/minmaj-ui-mock/

## What to try

- Click anyone on the map to show their board on the left; click any part of the board to pin its card.
- Hover anything to read the footer bar under the map.
- Open a hero's book to pause the game.
- The pickers above the game switch between design variations. The open ones are the **Skills tab**, the **Abilities tab** (four takes on a hero's abilities) and **Wizard is** (how many abilities she knows: 4, 8 or 11). Choices already made sit under **Archive**.

Links for screenshots: `?abilities=ladders&wizard=master`, `?skills=cards`, `#warrior-pack` (a board's tab), `#wizard-equipment` (a book's page).

## Run it locally

It is one static page (`index.html`) and its art (`art/`). Masked art needs a real origin, so serve the folder instead of opening the file:

```
python -m http.server 8731
```

Then open http://localhost:8731.

## The ChatGPT branch

This branch is for changes by ChatGPT.
