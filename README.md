# AI tool prices

Prices, free plans and proven price changes of 80 AI tools (ChatGPT, Claude, Gemini, Cursor, GitHub Copilot, Midjourney, ElevenLabs and others), as plain files.

Every price is read on the vendor's own page once a day. A price change is listed only with a date, the old price, the new price and a page that proves it.

Browse the same data as pages: **[uragent.org](https://uragent.org/)** · [price changes](https://uragent.org/changes/) · [how a price is checked](https://uragent.org/how-we-check/)

## Files

| File | What it holds |
|---|---|
| [`data/tools.json`](data/tools.json) | Every tool with its plans: monthly and yearly price in US dollars, free plan, student and startup offers, the vendor page that was read, date of the last check |
| [`data/prices.csv`](data/prices.csv) | The same prices as a table, one row per plan |
| [`data/changes.json`](data/changes.json) | Proven changes: date, tool, plan, old price, new price, source page |
| [`data/changes.csv`](data/changes.csv) | The price changes as a table |
| [`data/api-prices.json`](data/api-prices.json) | Current models: dollars per one million tokens in and out, context size (read from [models.dev](https://models.dev), MIT licence) |

The files are also served over HTTPS without a key, open to browser scripts from any site:

```
curl https://uragent.org/data/changes.json
```

Details: [uragent.org/data/](https://uragent.org/data/)

## Good to know

- US list prices in dollars, before tax. Prices in other countries can differ.
- A plan sold on request has the price `-1`.
- `checked` is the last day the price was seen on the vendor's page. A page that could not be read keeps its old date.
- This repository copies the files from uragent.org once a day; the git history shows what changed on which day.

## Found a mistake?

Open an issue with the tool name and a link to the vendor's page, or write to hello@uragent.org.

## Licence

[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Use it for anything, also commercially. Name uragent.org as the source and link to it.
