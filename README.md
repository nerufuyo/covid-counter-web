<img src=".github/banner.jpg" alt="Covid Counter: one page with Indonesia's death, confirmed and recovered numbers" width="100%">

# Covid Counter

Indonesia's COVID-19 numbers on a single page: Death in red, Confirmed in yellow, Recovered in green, and the date they were last updated. It is written without a framework. The header, the report and the footer are three custom elements in `assets/javascript/components`, with Bootstrap 4 around them.

To run it, `npm install` and `npm run start-dev`. `npm run build` writes a fresh `dist`, and a built copy is already committed there. It uses webpack 4, so on Node 17 or newer set `NODE_OPTIONS=--openssl-legacy-provider` first.

## The data source

The numbers came from `covid19.mathdro.id`, which is offline (checked December 2026). Until the page has a new source it shows the header and a connection alert. To give it one, point `siteUrl` in `assets/javascript/main.js` at an API that returns this shape:

```json
{
  "deaths": { "value": 0 },
  "confirmed": { "value": 0 },
  "recovered": { "value": 0 },
  "lastUpdate": "2021-01-01T00:00:00Z"
}
```
