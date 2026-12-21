# Weather

A mobile-friendly weather page with current conditions, an hourly forecast for
the next 24 hours, and 7- and 14-day forecasts. Search by city or postal code,
or allow your browser to use device location. A first visit shows Nashua, NH,
when location access has not already been granted.

The app uses Open-Meteo for forecasts and GeoNames location results via
Open-Meteo's geocoding endpoint. Requests go directly from the browser to
Open-Meteo. The app rounds device coordinates to two decimal places before
requesting a forecast. Unit preferences and manually selected places are
saved in the browser. Device coordinates are not saved.

## Develop locally

Run `python3 -m http.server 8765 --directory public` and open
`http://localhost:8765`. No application dependencies or API keys are needed.
The production site is [weather.marmonti.net](https://weather.marmonti.net).

## Deploy

Cloudflare Workers serves the files in `public`. The production branch is
`main`. The deployment command is `npx --yes cf@1.2.0 deploy ./public`
with the Cloudflare CLI authenticated. The custom domain and HTTPS redirect
are managed in Cloudflare.
