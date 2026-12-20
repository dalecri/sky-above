# Sky Above

A tiny LED flight wall for your desktop. One HTML file, no accounts, no build step.

Shows planes flying over home, live, updating every 10 seconds: callsign, route, aircraft type, altitude, speed, heading, and vertical rate, with the nearest plane big and others in range listed below. Quiet sky state when nothing is in range.

- Live: https://heycristobal.com/vault/sky-above/
- Default home: LaBelle, Quebec (46.29, -74.77), 50 km radius. Change home, radius, units, and data source in settings; saved in localStorage.
- Data: free public ADS-B from adsb.lol, airplanes.live, or adsb.fi (auto-rotates). No API key. If live data is blocked, it falls back to demo planes.
- Run locally: open `index.html` in a browser, or serve the folder with `python3 -m http.server` and open http://localhost:8000/
- Tweak: the "EASY KNOBS" block at the top of the script in `index.html`.
