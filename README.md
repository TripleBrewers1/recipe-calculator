# Recipe calculator

Triple Point Brewing's brewery recipe calculator: set gravity, colour, bitterness and hop oil targets, build the grist, salts, mash and hop schedule, and see weights, checks and ingredient costs update live. Recipes export as a Breww YAML or BeerXML file.

## Files

- `index.html` – the calculator (one self-contained page).
- `lists.json` – ingredient lists and prices. Refreshed from Breww every Monday by a Claude scheduled task, which keeps every value entered by hand (extract, colour, gluten, descriptors, alpha, oil, salt guide rates).
- `recipes.json` – starter recipes.
- `saved-recipes.json` – the shared recipes from the Claude version (as brewed in Breww, plus saved recipes), shown in the website's recipe list.
- `template.json` – the Breww process template used for the YAML export.

## Website

Served by GitHub Pages from the `main` branch, so every push to `main` redeploys it. Recipes saved on the website stay in the browser they were saved in; the Claude version of the calculator keeps shared recipes and lets you edit and save the lists.
