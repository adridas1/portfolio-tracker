# Portfolio tracker: how it's built

A personal portfolio tracker for iPhone, built as an installable web app (PWA) with no build step and no backend. It is hosted on GitHub Pages and added to the Home Screen from Safari or Chrome.

## Ground rules

- **This repo is public. It holds code only.** Holdings, amounts, purchase costs, cash and API keys live on the phone and must never be committed: no seed data, no example portfolios with real tickers, no keys.
- **Change by targeted edits.** Keep the single-file structure and change only what a feature needs.
- **Every release bumps `CACHE` in `sw.js`** (`portfolio-vN`), so phones fetch the new version.

## Files

| File | Purpose |
|---|---|
| `index.html` | The whole app: HTML, CSS and one script block. |
| `manifest.webmanifest` | Name, colours, icons, `display: standalone`. |
| `sw.js` | Service worker. Network-first for the app's own files, falling back to cache offline. Never caches API calls. |
| `icon-180.png`, `icon-192.png`, `icon-512.png` | Home Screen icons (180 is the Apple touch icon). |

## Data (on the phone only)

Stored in `localStorage` under the key `portfolio.v1` as one JSON object:

```
{
  holdings: [{
    id,          // random string
    name,        // display name
    cur,         // quote currency: USD, EUR, DKK, GBP, SEK, NOK
    n,           // number of shares
    paid,        // total paid in DKK incl. fees, or null (needed for P/L)
    sym,         // price symbol, '' = priced by hand
    price,       // latest price in `cur`
    prev,        // previous close in `cur`, or null
    priceAt      // ISO time the price is from
  }],
  cash,          // DKK
  fx,            // DKK per 1 unit of currency, latest ECB fix, e.g. { DKK: 1, USD: 6.98 }
  fxPrev,        // same, previous ECB fix (for the day change)
  updated,       // ISO time of last refresh
  key,           // Finnhub API key
  avKey          // Alpha Vantage API key
}
```

Backup/import (Settings) copies this object as JSON **without** `key` and `avKey`. Import runs through `clean()`, which validates and normalises every field. If the shape changes, keep old backups importable: add fields with defaults in `blank()`/`clean()` and don't rename keys.

## Prices and exchange rates

`refresh(silent)` runs on the button, and by itself when the app opens or comes back to the foreground if the last refresh was more than 30 minutes ago. When running silently it shows a message only if something failed.

- **Exchange rates:** Frankfurter (ECB), no key. One time-series call over the last 10 days; the last fix goes to `fx`, the one before to `fxPrev`. Tries `api.frankfurter.dev/v1/` first, then `api.frankfurter.app/`.
- **US listings:** Finnhub `/api/v1/quote` (`c` = price, `pc` = previous close, `t` = time). The free plan covers US only.
- **European listings:** Alpha Vantage `GLOBAL_QUOTE`, chosen when the symbol ends in `.DEX`, `.FRK`, `.LON`, `.PAR`, `.AMS`, `.STO`, `.CPH`, `.HEL`, `.MIL` or `.SWX` (`isAV()`). Free plan: 25 requests a day and about 1 a second, so calls are spaced 1.5 s apart, a "slow down" reply is retried once, and the daily-limit message is shown as Alpha Vantage words it.
- **Sanity check:** a new price more than 3× or less than ⅓ of the stored one is rejected and reported, so a wrong symbol can't wreck the totals.

## Calculations

- Value = shares × price × `fx[cur]`.
- Day change = value − shares × `prev` × `fxPrev[cur]`, so currency moves count.
- P/L = value − `paid`; holdings without `paid` are left out of P/L totals and listed as missing.
- A price is **old** when more than 2 weekdays have passed since `priceAt` (`isOld()`), shown in orange.

## UI

- One column for phones, using the Ice and ink palette (`--bg`, `--ink`, `--pink` accent) in light and dark, with Space Grotesk for headings and Inter for text.
- Dialogs: `#hDlg` (add/edit holding), `#sDlg` (cash, keys, backup, import, erase). Delete and erase use tap-twice confirmation; delete also offers **Undo** in `#toast` for 8 seconds.
- Safe-area padding for the iPhone notch and home bar; the status bar is translucent in standalone mode.
- All values are written with `textContent`, never as HTML.

## Testing

No test suite. Before each release:

1. Check the script parses: `node --check` on the script.
2. Load it in a phone-sized headless Chrome (390×844) with made-up data in `localStorage` and the price APIs mocked (`page.route`). Check refresh, messages, totals and console errors.
3. Look at a screenshot.

## Ideas not built yet

Value over time (a snapshot per refresh plus a chart), a transactions log (average cost, realised gains, dividends), allocation and fund look-through, P/L split into stock vs currency, target weights and rebalancing, a weekly backup reminder.
