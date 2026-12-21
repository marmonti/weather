# Weather

A mobile-friendly weather page with current conditions, an hourly forecast for
the next 24 hours, and 7- and 14-day forecasts. Daily rows show maximum
sustained wind and open to show snow and rain totals and gusts. Forecast
times and the automatic seasonal palette follow the location shown.
Search by city or postal code, or allow your browser to use device location.
A first visit shows Nashua, NH, when location access has not already been
granted.

The app uses Open-Meteo for forecasts and GeoNames location results via
Open-Meteo's geocoding endpoint. Device location uses Photon and OpenStreetMap
to display the detected town or city. The browser sends coordinates rounded
to two decimal places directly to Open-Meteo and Photon. A forecast is still
available if the town or city lookup fails. Unit preferences and manually
selected places are saved in the browser. Device coordinates are not saved to
browser storage.

## Develop locally

Run `python3 -m http.server 8765 --directory public` and open
`http://localhost:8765`. No application dependencies or API keys are needed.
The production site is [weather.marmonti.net](https://weather.marmonti.net).

## Deploy

Cloudflare Workers serves the files in `public`. The production branch is
`main`. The deployment command is `npx --yes cf@1.2.0 deploy ./public`
with the Cloudflare CLI authenticated. The custom domain and HTTPS redirect
are managed in Cloudflare.
