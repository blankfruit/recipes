# Recipes

Our home recipes: https://blankfruit.github.io/recipes/

The site runs from the `main` branch. A change on any other branch goes live once it is merged into `main`.

| File | What it is |
|---|---|
| `index.html` | Home page, one link per recipe |
| `<recipe>.html` | One page per recipe |
| `style.css` | Shared look |
| `*.woff2` | Fonts: Gabarito (titles) and Inter (body) |

## Change a recipe
1. Update every place the detail appears: the times at the top of the page, the ingredients, the method, and its line on `index.html`.
2. Add a line at the top of that page's Changelog: version, date, what changed.
3. On the muffin page, also update the version and date in the label at the top.
4. If you edit `style.css`, change the `?v=` value on the stylesheet link in every page, so browsers load the new look.

## Version numbers
- Whole number (v2.00): new main ingredient or new cooking method.
- .xx (v2.01): tweaks to amounts, times, layout or wording.

## Add a recipe
1. Copy `roasted-potatoes.html` and change the content. Start its changelog at v1.00.
2. Add its link to `index.html`.

## Style
- Method: one short line per step, as few words as possible while staying clear. No step titles.
- Ingredients: one plain list. Group them only when they go in at different stages, like the muffins and noodles.
- Use the amounts as given. Never guess one without saying so.
- Oil means avocado oil unless stated.
- No long dashes.
- Pages must fit a phone screen 375px wide with no sideways scroll.

## Commits
- One plain line saying what changed, such as "Potatoes: air fry 35 min". No trailers or sign-offs.
- Author: `blankfruit <165642238+blankfruit@users.noreply.github.com>`.
