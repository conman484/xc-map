# XC Map — Web

The map-first directory of cross country courses & tracks. "Snap Map meets Google reviews, for runners."

This is the **web** companion to the XC Map iOS app. It's a single static page that reads the
same Firebase backend (`coursepin-10846`) and plots every course/track on an interactive map
with ratings, surface intel, routes, and reviews.

## Stack
- Plain HTML/CSS/JS (no build step) — deploys straight to GitHub Pages.
- [Leaflet](https://leafletjs.com/) + CARTO/OpenStreetMap tiles (no API key).
- Firebase JS SDK (Firestore) — read-only; courses/reviews are public-read by security rules.

## Run locally
Just open `index.html`, or serve the folder:
```
python3 -m http.server 8000   # then visit http://localhost:8000
```

## Deploy
Pushed to GitHub Pages from the `main` branch root. Any push updates the live site.

## Notes
- The site is read-only (browse the map, courses, and reviews). Adding venues, reviews, and
  photos happens in the iOS app, which is authenticated.
- The Firebase web API key is a public client identifier; data access is governed by Firestore
  security rules (`courses`/`reviews` are public-read, writes require auth).
