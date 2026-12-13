# What Should I Eat?

A small web app for people who can't decide what to eat. It works the way people actually talk about dinner: first what kind of food, then which dish.

1. **The plan:** order in, eat out, or cook at home. If you're cooking, it also asks how complex the cooking can get.
2. **Eight mood questions:** hunger, light or heavy, flavors, textures, hot or cold, heat, familiar or new, and any hard no's.
3. **Cuisines:** it recommends the cuisines that fit best, such as Italian, Mexican, Korean or Thai. Keep the top one or hold on to several.
4. **Up to two more questions:** base and protein, using only the options those cuisines have.
5. **The dish:** a pick on a diner-style order ticket, plus up to four more to choose from.

Every question takes as many answers as you like, and you can leave any of them empty.

## What it does

- **Just me** or **Two of us:** two people settle the plan together, answer the mood questions separately on one phone, see which cuisines suit them both, then narrow down the dish together. The ticket shows how close the dish is to each person's perfect pick.
- **The menu:** 592 built-in dishes across 24 cuisines, from grilled cheese to a Sunday roast. Add your own (home recipes, takeout orders, favorite places), edit or delete them, and take off any built-in dish you never want to see.
- **86 it:** cross off a pick and the next best one comes up. Crossed-off dishes stay away for the rest of that visit, then everyone starts fresh. Nothing about them is saved.

## Running it

It's a single file with no build step. Open `index.html` in a browser.

It's also published as a Claude artifact: https://claude.ai/artifact/DibZxyR4Bvjve1wHw9s66f

## How it works

Everything is in `index.html`.

- `CUISINES` groups the dishes. To move a dish, change its cuisine label in `RAW` or the list under that cuisine.
- `PLAN`, `MOOD` and `NARROW` are the three sets of questions, in the order they're asked. A question with a `when` only shows up if an earlier answer calls for it.
- `RAW` is the built-in dish list. Each row has the dish's heaviness, portion size, flavors, spice level, temperature, textures, base, proteins, dairy and gluten flags, how adventurous it is, and how much effort it is to make at home.
- `score()` turns one person's answers into points per dish. With several answers to one question, a dish only has to match one of them. Picking every option counts as no preference.
- `rankDishes()` sorts the menu. Hard no's remove a dish completely, and anything hotter than someone can handle goes to the bottom. For two people, each dish gets a fit from 0 to 100% per person, and the lower of the two counts for 70% of the ranking, so one person can't outvote the other.
- `rankCuisines()` scores each cuisine by its three best dishes for tonight, and takes a little off cuisines with more than ten dishes, so a long list doesn't win by default. `LENGTH_COST` sets how much.
- `state.vetoed` holds the dishes crossed off this visit. It clears when the page reloads, or after four hours without crossing anything off.

Your dishes, the built-in dishes you've taken off the menu, and names are saved in the browser's `localStorage`, so they stay on that device. To move your dishes to another phone, open the menu and use the code under "Copy your dishes to another phone".

The dairy and gluten flags describe how a dish is usually made. Check with the restaurant or the recipe if you have an allergy.
