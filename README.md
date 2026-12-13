# FR24 → SimBrief

Paste a FlightRadar24 link, get a filled-in SimBrief dispatch page. No ads or trackers.

https://bigtajine.github.io/fr24tosimbrief/

- Flight number, airline code and callsign go in the right SimBrief fields
- US airlines get lbs
- Route finder by airline, aircraft range and flight length

Flight data and history come from the `fr24tosimbrief.com` API. To use your own, change the URLs in `docs/index.html`.

## Run locally

```bash
python -m http.server 8080 --directory docs
```

GitHub Pages serves `docs/` from `main`. Map data © OpenStreetMap contributors.
