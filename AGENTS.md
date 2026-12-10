# AGENTS.md

Notes for anyone, person or coding agent, who changes Wander Map. Read them before you edit. When a rule here stops being true, fix this file in the same commit.

## What it is

- One file: `index.html` holds the CSS, the HTML and one script. No build step, no dependencies, no server. Keep it that way: don't split the file or add a library.
- Data stays in the browser (`localStorage`). Nothing is sent anywhere: no analytics, no web fonts, no scripts or styles from other sites. The only thing the app loads from the internet is a place picture given as a link, typed in or in an imported file.
- GitHub Pages serves the `main` branch at https://chowdri7.github.io/wander_map/. Whatever is pushed to `main` is live a minute later.
- `README.md` is for people who use the app. `TRIP_JSON.md` is handed to an AI as it is, to write a trip file for Import, so it holds no notes for developers: those go here.

## Finding your way in index.html

The file is about 9,400 lines. Search rather than scroll: each part starts with a marker like `/* ---------- graph ---------- */`.

- **CSS** comes first, in many blocks added over time. A rule wins by specificity and `!important` first, and only then by order. The comment "kept last so they win" is out of date: more blocks follow it. The colours that apply are set under `html[data-look="soft"]` (`data-look` is always `soft`), and the earlier `:root` colour blocks lose to them. Before changing a style, search for every rule on that selector.
- **HTML**: the top bar, the timeline, the plans panel, the details panel, and the Settings and Shortcuts dialogs. The timeline is three SVGs: `#graph` for the legs, `#pinSvg` for the place names and `#axisSvg` for the time header.
- **Script**: one function, `(() => { 'use strict'; ... })()`, so nothing in it can be reached from the browser console.

| Name | What it is |
|---|---|
| `S` | The open trip: places (`nodes`, `order`), `legs`, `plans`, budget, currency |
| `LIB` | Every trip and the saved places: what is saved, and what Export writes |
| `T`, `PL`, `PLBY`, `LEGPLANS` | Worked out from `S` by `compute()`: leg times, and plans with their totals and issues |
| `UI` | Settings kept per browser: theme, names on buttons, and so on |
| `legProblems()`, `placeProblems()`, `extraProblem()`, `planInfo()` | What makes a leg, a place, an extra cost or a plan incomplete or wrong. Duplicate legs and dates far from the rest of the trip are checked in `compute()` |
| `normalize()` | Reads one trip, saved or from a file, keeping only the fields it knows. It runs every time a trip opens |
| `readLib()`, `mergeLib()` | Read a whole library (the saved one, or an Export file) and merge one into yours |
| `renderAll()` | Works everything out again, redraws it all, and saves |

## Making a change

- An edit is `checkpoint()` (so Undo can take it back), then the change to `S`, then `renderAll()`. Moves in Arrange use its twin, `renderAllGlide()`, so a change to one belongs in the other. Changes to trips and saved places (`LIB`) keep their own undo, or none.
- `renderAll()` saves, even when the page first opens.
- **A new field must be kept on the way in.** `normalize()` copies only the fields it knows, every time a trip opens, so a field it doesn't copy is gone after a reload. Saved places are copied again by `cleanPlace()`, and "Add to mine" keeps only the trip settings `mergeLib()` names.
- **Old data must keep loading**, above all the Export files people keep. Nothing is migrated by version number: `normalize()` reads any shape it knows, and the library's `v: 5` only tells `poolLib()` whether a library predates saved places. If you change what is saved, make sure the old shape still reads. The keys are `wander-map.v2` (the library) and `wander-map.ui` (settings); the older `wander-map.v1` and `route-branch-planner.*` are read only when there is nothing newer.
- **Who may edit.** Phones (700px wide or less, `body.viewonly`) only show each plan's itinerary and slide show, and Import. View mode on a computer (`body.viewing`) can't edit either. A new control that edits must check `canEdit()` and be hidden in both.
- The guided tour swaps in a sample trip and saves nothing until it ends.
- "Names on buttons" (Settings, on by default) takes away a button's tooltip while its name is on screen. Anything in `KEEP_TIP`, or with `data-keeptip`, keeps it.
- On the timeline, while the hover card is up, the `<title>` tooltips in `#graph` are held back and the card shows their text (`quietTips()`). A `<title>` must be the direct child of what it names.

### Keep these in step, in the same commit

- **Trip files and `TRIP_JSON.md`.** A field `normalize()` keeps is a field a trip file can hold, and a rule a leg, place or plan must meet is a rule a trip file must meet. So update `TRIP_JSON.md` when you change `normalize()`, `cleanPlace()`, `cleanLinks()`, `LOCAL_DT`, `MODES`, `CURRENCIES`, a length limit, the checks in the table above, or the Import handler on `#importFile` (the `format` check, places matched by name, the trip named after the file). Each of these is marked in the code, so `grep -n TRIP_JSON index.html` lists them. Afterwards, import the example in `TRIP_JSON.md`: it must load with nothing to fix.
- **Ways to travel**: `MODES`, `LEG_NAME_EG`, `modeIco()`, `SHOW_ICO`, `SHOW_WORD`, the `[data-ico="m-…"]` icons in the CSS, `TRIP_JSON.md` and `README.md`. Their colours (`--s1` to `--s9`) are the plans' colours too.
- **Length limits** live in the form, in `normalize()` and in `TRIP_JSON.md`: a place or plan name 80, a leg's name 60 (`LEG_NAME_MAX`), a wait 60, remarks 4,000, a link's name 60 and address 2,000, a trip name 60.
- **Currencies**: `CURRENCIES`, the sample trip's `RATE` table and `TRIP_JSON.md`.
- **Shortcuts**: the key handlers, `shortcutGroups()`, `helpPanel()`, the key hints in the right-click menus, and button titles.
- **How something works**: the Help text (`helpPanel()`, `viewHelp()`), the tour (`TOUR_STEPS`), and `README.md` if people who use the app would notice.

## The app's own text

- Plain words in short sentences that say what happens: "Your plans are saved only in this browser." No jargon, no exclamation marks.
- British spelling: colour, travelling.
- Buttons and menu items say what they do: "Save plan", "Remove from this trip".

## Testing

There are no automated tests. Check each change in a browser.

- Serve the folder with `python3 -m http.server 8769 --bind 127.0.0.1` and open http://127.0.0.1:8769.
- `localStorage` belongs to the address: scheme, host and port together, so `localhost` and `127.0.0.1` are different. A browser you use yourself may hold real plans, and opening the app saves, so keep that address for testing only and clear its storage when you are done.
- To reach the script's insides, test a copy of the file with `window.__dbg = c => eval(c);` added just before the final `})();`. Never commit that line.
- Check the console for errors; light and dark mode; windows under 700px, 701 to 900px and wider; View mode; the slide show; and the keyboard.
- The guided tour (Settings › Help) gives you a sample trip without touching saved data.

## Commits

- The subject says what the app does now, as a plain sentence: "Phones show a plan's itinerary as the details panel does". The body says why.
- No `Co-Authored-By` lines or other AI attribution.
- No personal email addresses, tokens or secrets.

## Releasing

Versions are `MAJOR.MINOR.PATCH`. Raise the version only when you release, not with each commit: the last number for fixes and small touches, the middle one when a release brings something new that people would notice.

1. Change the version shown in Settings › Help: the `#appVersion` text in `index.html`.
2. Commit, push, and check the live site.
3. Tag it, for example `git tag -a v1.0.2 -m "Wander Map 1.0.2"`, and push the tag.
4. On GitHub, make a release from the tag, with short notes and `index.html` attached.
