# Lüftr

**Smart ventilation timing.** Lüftr tells you the single best window to open your windows, trapping the coldest air in summer and swapping stale air without bleeding heat in winter, based on the hourly temperature forecast for any location.

It's a single, dependency-free HTML file. No build step, no backend, no API keys.

## Try it

There's a public instance running at **[gr33ndev.github.io/Lueftr](https://gr33ndev.github.io/Lueftr)**. There's no need to self host unless you want to. Just open the link and type your city.

## Why

Opening windows at the wrong time is counterproductive. In summer you want to flush the apartment during the coldest part of the night and seal it before the heat returns. In winter you want a short, sharp cross-draft at the warmest point of the day so you exchange the air without cooling down your walls and furniture. Lüftr reads the forecast and picks that window for you.

## How it works

1. You type a city or address.
2. The location is geocoded via **OpenStreetMap Nominatim**.
3. The hourly temperature forecast is fetched from **Open-Meteo** (no key required).
4. Lüftr chooses **summer** or **winter** mode based on whether the next 24 hours stay below 18 °C.
5. It scans a horizon that never spans two nights (cutting off at 10:00 in summer or 18:00 in winter) and finds the coldest window (summer) or warmest window (winter), then stretches it out to the full comfortable range.
6. The result is shown as a target time window, plain-language advice, and a temperature curve colored by absolute temperature, with warm reds at the top and cool teals and blues toward the bottom.

## Running it yourself

You don't have to, but if you want a local copy, everything lives in one file so you can just open it:

```
open index.html
```

Or serve it locally if your browser is strict about `file://` requests:

```
python3 -m http.server 8000
# then visit http://localhost:8000
```

To deploy your own copy, drop `index.html` on any static host such as GitHub Pages, Netlify, an S3 bucket, or your own VPS. There is nothing to build.

## Tech

- Plain HTML, CSS, and vanilla JavaScript, no framework.
- [Chart.js](https://www.chartjs.org/) (via CDN) for the temperature curve.
- [Open-Meteo](https://open-meteo.com/) for the forecast.
- [OpenStreetMap Nominatim](https://nominatim.org/) for geocoding.

## Notes and limitations

- The ventilation logic is a heuristic tuned for temperate central-European conditions. It optimizes purely on air temperature and does not account for humidity, pollen, air quality, or outdoor noise.
- Forecasts are only as good as Open-Meteo's data, and accuracy drops the further out you look.
- Nominatim and Open-Meteo are free, community-run services. Please be considerate with request volume. This app makes one lookup per search.
- The 18 °C summer/winter threshold and the comfort ranges are opinionated defaults, not medical or building-science advice.

## License

MIT, see [`LICENSE`](LICENSE).

## Credits

Weather data by [Open-Meteo](https://open-meteo.com/), geocoding by [OpenStreetMap](https://www.openstreetmap.org/) contributors.
