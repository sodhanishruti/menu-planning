# Weekly Thali — menu planning

A mobile web app that plans a week of lunches, dinners and fruit from your own list of dishes, and works out the nutrition for each day.

The whole app is one file, `index.html`, with no build step. Open it in a browser, or host it on any static host such as GitHub Pages.

## What it does

- **Dishes:** a list you can edit. Each dish has a type (main meal, side salad or fruit), whether it suits lunch, dinner or both, who it is for (both, or one of the two people) and a 1–5 rating. You can also mark it as roti/paratha-based, a live dish, a salad meal, or something to soak overnight.
- **Nutrition per portion:** calories, protein, carbs, fat, fiber and key vitamins. It gives a quick built-in estimate first. Then AI calculates it properly: Claude inside claude.ai, or Gemini anywhere else with your own key (see below).
- **Weekly plan:** made in advance, and you can shuffle the week, one day or one meal. You can also swap a meal by hand, and nutrition is worked out again. Meals you change are locked so shuffling keeps them.
- **Soak list:** what to soak each night, and for which meal.

## Planning rules

- **Lunch** is a main dish plus a side salad. **Dinner** is one dish. There's one fruit a day.
- **Roti:** exactly one roti/paratha meal on weekdays, checked for each person.
- **Live dishes** (dosa, cheela, pav bhaji…) only on weekends.
- **Saturday and Sunday dinner:** eating out.
- **Salad meal:** one a week. That day there's no side salad.
- **Split meal:** one a week, where the two people each get a different dish. Set their names in the Targets tab.
- **Repeat gaps:** a 5★ dish at most every 7 days, 4★ every 10, 3★ every 14. 2★ and 1★ dishes at most once in 30 days, and only when nothing else fits.
- **Nutrition:** among plans that fit the rules, it picks the one closest to your daily targets.

## Where data is saved

- **Inside claude.ai:** in your private Claude account storage. Claude's nutrition calculation also works there.
- **Opened anywhere else:** in the browser's local storage.
- **Backups:** the Targets tab has a backup and restore option.

## AI nutrition with a Google AI Studio key

Outside claude.ai (for example on GitHub Pages), the app can use Google's Gemini to calculate nutrition:

1. Create a free key at [aistudio.google.com/apikey](https://aistudio.google.com/apikey).
2. Open the app, go to the **Targets** tab, paste the key under **AI for nutrition**, and tap **Test key**.
3. Optional: on the Dishes tab, tap **Calculate all with Gemini** to replace the quick estimates.

The key is saved only in that browser on that device. It is never in this repository, in backups or in your Claude account, so **never commit a key to this repo**. Anyone using that browser could find the key, so remove it on shared devices. You can also restrict the key to your site's address in Google Cloud console.

The default model is `gemini-flash-latest`. You can change it in the same section.

With **Automatic**, the app uses Claude inside claude.ai and Gemini everywhere else. If no AI is set up, it uses the built-in estimate.
