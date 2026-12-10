<p><img src="icon.svg" width="72" height="72" alt="Wander Map icon"></p>

# Wander Map

Plan a trip as a network of places and the legs between them, then build, compare and pick named plans on one timeline.

It is a single HTML file with no build step, no server and no dependencies. Open `index.html` in a browser, or host it anywhere that serves static files (GitHub Pages works out of the box).

## How it works

- **Places** are where you go or pass through: home, a station, an airport, a city. Each place is one row on the timeline, and every leg in or out of it meets there.
- **Legs** join two places. Each leg has how you travel (flight, train, bus, cab / van, ferry, other), when it leaves and arrives, an optional buffer for delays, and a fare. When you add a leg, you pick its ends from your places or create a new place.
- **Plans** are made in the plan maker. You click the leg you leave on in the timeline, then wherever the routes split you choose the way on, until you get there. Nothing is chosen for you. Then you name the plan and save it.
- **Costs**: each leg has one fare, shared by every plan that uses it. A second leg between the same two places at the same times is marked as a duplicate, so each journey has one fare. Each plan can add its own other costs, such as a hotel or food.

## Features

- Timeline with a day and night sky, start and end times on every leg, travel time on every line, and waiting times with labels you can edit (Transfer, Stay, Overnight stop, or your own).
- A view for each plan that shows only that plan. Legs you add while a plan is shown join it as soon as they connect to its route.
- Plan comparison: total per head, door-to-door time, waiting time and a budget check, sorted however you like. Star the plan you pick.
- A picture for each place, from a file or a link.
- Costs on the timeline, off by default, with a button to switch them on.
- Currency picker, starting in Indian rupees (₹).
- Light and dark mode, a hideable edit panel and a slide-up plans drawer.
- Several trips, each with its own legs, plans, budget and currency, sharing your saved places.
- A slide show for each plan, full screen, stop by stop.
- On phones, each plan's itinerary and slide show.
- Undo, keyboard shortcuts, a guided tour with a sample trip, plus Export and Import as a JSON file.

## Your data

Everything you enter is saved in your own browser (`localStorage`) on the device you use. Nothing is sent anywhere. Someone else opening the same hosted page sees only their own plans. Use **Export** to keep a copy or move your plans to another browser, and **Import** to load them back.

Browser storage is limited to a few megabytes. Place pictures are shrunk before they are saved, but many pictures can still fill it; the page tells you when it cannot save.

A picture added from a link is copied into your plans when the site allows it. Otherwise it is shown straight from the link, which needs the internet each time.

## Have an AI write your trip

[TRIP_JSON.md](TRIP_JSON.md) is a self-contained guide that teaches any AI to write a trip as JSON. To use it:

1. Give the AI that file and describe your trip.
2. Save its reply as a `.json` file named after the trip.
3. Load the file with **Import**: in Settings on a computer, or the Import button on a phone. The file's name becomes the trip's name.

## Use it

- **Online:** https://chowdri7.github.io/wander_map/
- **Offline:** download `index.html` and open it in any current browser.

## License

MIT. See [LICENSE](LICENSE).
