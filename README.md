# Sky Above

A tiny LED flight wall for your desktop. One HTML file plus a little local helper, no accounts, no build step.

Shows planes flying over home, live, updating every 10 seconds: callsign, route, aircraft type, altitude, speed, heading, and vertical rate, with the nearest plane big and others in range listed below. Quiet sky state when nothing is in range.

- Live: https://heycristobal.com/vault/sky-above/
- Default home: LaBelle, Quebec (46.29, -74.77), 50 km radius. Change home, radius, units, and data source in settings; saved in localStorage.
- Data: free public ADS-B from adsb.lol, airplanes.live, or adsb.fi (auto-rotates). No API key. The flight sites block direct browser reads (CORS), so live data goes through the local helper; without it, the widget shows demo planes.
- Run on Windows: put `sky-above.html` (rename `index.html`), `sky-above-helper.ps1`, and `Start_Sky_Above.bat` in the same folder, then double-click `Start_Sky_Above.bat`. It serves the widget at http://localhost:8787 and opens it as a small Edge app window.
- Tweak: the "EASY KNOBS" block at the top of the script in `index.html`.
