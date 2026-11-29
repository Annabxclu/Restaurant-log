# Restaurant Log

A small web app for keeping track of restaurants: the places you've been, and the places you want to try.

- **Been there**: date, an overall star rating, each dish you ordered with its own stars and note, your comments, and whether you'd go back.
- **Want to try**: why you want to go (who recommended it, what to order). When you go, tap **I went, log it** and the place moves to Been there with your notes.
- **Separate fields**: name, city, state, type of food, price and address, so you can filter by state.
- **Search** your list by name, city, dish or note. If a place isn't on your list yet, look it up from OpenStreetMap and its details fill in for you.
- **Nearest to me**: sort by distance from where you are, using your phone's location or a city you type.
- **Photos**: add up to 12 photos to any entry, from your camera or photo library. The first one shows at the top of the card, and you can tap to see them full size.
- **Map** opens any place in Google Maps.

It's one `index.html` file. There's no server and no account.

## Put it on your phone (free, with GitHub Pages)

1. On GitHub, open this repo and go to **Settings → Pages**.
2. Under **Build and deployment**, set **Source** to *Deploy from a branch*, choose **main** and **/ (root)**, then tap **Save**.
3. After a minute or so your link will be **https://annabxclu.github.io/Restaurant-log/** (it also appears at the top of the Pages screen).
4. Open the link on your phone and add it to your home screen:
   - iPhone (Safari): Share → **Add to Home Screen**
   - Android (Chrome): ⋮ menu → **Add to Home screen** / **Install app**

The app then opens full-screen with its own icon.

## Where your data lives

Your list and photos are saved **in your phone's browser, on that device only**. Nothing is uploaded anywhere. Photos are shrunk to about 1600 pixels on the longest side to save space.

- Tap **Download backup** at the bottom of the page every so often. You'll get a `.json` file. It includes your photos, so it grows as you add more (roughly 200–400 KB per photo).
- To move your list to another phone or browser, or to recover it, use **Restore from backup**.
- On iPhone, add the app to your Home Screen. Safari can clear site data for websites you haven't opened in a while, but apps on the Home Screen are kept.
- If your list gets to 5 or more places and you haven't backed it up in 30 days, the app reminds you.

## Privacy note

Looking up a restaurant or a city sends only the text you type to [OpenStreetMap's Nominatim service](https://nominatim.org/). Your ratings and notes never leave your device. If you tap **Use my current location**, your location is used only on your phone to work out distances.
