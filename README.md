# What Should I Eat?

A small web app that helps pick dinner. You answer 11 quick questions (hunger, light or heavy, flavors, heat, hot or cold, texture, base, protein, familiar or new, cooking or ordering, and any hard no's), and it prints a pick on a diner-style order ticket.

## What it does

- **Just me:** answer the questions and get one dish, plus three backups.
- **Two of us:** you each answer on the same phone, one after the other, without seeing each other's answers. The ticket shows the dish that works best for both of you, how close it is to each person's perfect pick, and what you agreed on.
- **The menu:** 122 built-in dishes. Add your own (home recipes, takeout orders, favorite places), edit or delete them, and take off any built-in dish you never want to see.
- **86 memory:** cross off a pick and the next best one comes up. The app remembers how often you've 86'd each dish, suggests repeat offenders less, and after three times offers to take the dish off the menu.

## Running it

It's a single file with no build step. Open `index.html` in a browser.

It's also published as a Claude artifact: https://claude.ai/artifact/DibZxyR4Bvjve1wHw9s66f

## How it works

Everything is in `index.html`.

- `RAW` is the built-in dish list. Each row has the dish's heaviness, portion size, flavors, spice level, temperature, textures, base, proteins, dairy and gluten flags, how adventurous it is, and how much effort it is to make at home.
- `score()` turns one person's answers into points per dish.
- `rankDishes()` sorts the menu. Hard no's remove a dish completely, and anything hotter than someone can handle goes to the bottom. For two people, each dish gets a fit from 0 to 100% per person, and the lower of the two counts for 70% of the ranking, so one person can't outvote the other.
- `penalty()` is the 86 memory. The first 86 costs nothing, since it might just be a mood. From the second on, a dish loses 8 points each time, up to 24. Choosing "That's the one" clears its record.

Your dishes, 86 counts and names are saved in the browser's `localStorage`, so they stay on that device. To move your dishes to another phone, open the menu and use the code under "Copy your dishes to another phone".

The dairy and gluten flags describe how a dish is usually made. Check with the restaurant or the recipe if you have an allergy.
