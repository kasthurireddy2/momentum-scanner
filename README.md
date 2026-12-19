# Momentum Dashboard (paper trade only)

Power BI style dashboard, own code. It ranks 50 liquid NSE stocks into
buy pressure and sell pressure using free public data: day move, last
hour momentum, and volume versus its own average.

Real order book / order flow data is not available free, so this is not
the same as the paid ₹8,000 tool. Quotes can be delayed, and outside
market hours it shows the last session.

## Live dashboard (auto refresh)

    python3 scanner.py --serve

Then open http://localhost:8765

In market hours (Mon to Fri, 9:15 AM to 3:30 PM IST) the page refreshes
itself from the free data source every 2 minutes by default (60 sec,
2 min or 5 min selectable, Auto ON/OFF, Refresh now button, countdown
and last updated time shown). The server caches for 90 seconds and
keeps the last good data if the free source rate limits or fails, so
the dashboard never blanks. Outside market hours it serves the last
session without spending requests. Market holidays are not detected.

## Static page

    python3 scanner.py            # refresh index.html with free live data
    python3 scanner.py --use-cache  # rebuild from last good data
    python3 scanner.py --sample   # offline sample data, clearly labelled

Opened as a plain file, index.html shows the last saved data and says
so. Python 3 only, no installs, no keys.

## What is on the dashboard

- KPI cards: buy count, sell count, breadth, average day move,
  strongest buy, strongest sell.
- All stocks in ONE combined chart: every stock line in a single
  chart, normalized as percent move from previous close, 15 minute
  bars, green buy pressure, red sell pressure. Filter to All 50,
  Top 20 or Top 10 lines. Hover a line for its name and numbers,
  tap a legend chip to pick that stock.
- Pressure heatmap tiles, buy vs sell diverging bar chart, volume vs
  momentum scatter, stock detail chart with support, resistance and
  previous close, and a sortable table of all stocks.
- Slicers like Power BI: search, All/Buy/Sell side, minimum score.
  Picking a stock anywhere cross filters the detail visual.
- Charts are inline SVG, no CDN, works offline as a file.

## Rules

Paper trade only. No real trades, no profit guarantee. A high score is
not a buy signal. Test on paper for some days first, and if real money
is ever used, keep it small with a stop loss.

## Order-flow terminal features

Concept inspired by Order Block Terminal by rohitprasad-code (MIT),
github.com/rohitprasad-code/tredye-noti. Own implementation here:
5-signal flow agree (VWAP, POC, Buy%, CVD proxy, imbalance proxy),
setup score, rank modes (Max Gains, Setup Score, Strongest Flow),
order block zone with IN_ZONE/APPROACHING/UNTESTED status, and
volume-at-price ladder in stock detail. All estimated from free
15 minute candles, no Upstox token, not real order book data.
Demo/last-session data outside market hours. Paper trade only.

## Upstox local connect (read only)

Run serve mode on your own machine, open http://localhost:8765, and use
the "Upstox local connect" card. Never send key, secret or token in chat.

Option 1, recommended, Analytics Token: account.upstox.com/developer/apps,
Analytics tab, Generate Token, copy full token, paste in the card.
Read only by Upstox design, 1 year validity, no daily login, cannot
place orders. Generating a new token revokes the old one.

Option 2, API key and secret (OAuth): edit your existing Upstox app and
set Redirect URL to exactly
http://127.0.0.1:8765/auth/upstox/callback
(no trailing slash, must match character for character), then paste key
and secret in the card and press Connect. You log in on Upstox own page.
OAuth token expires about 3:30 AM IST next day.

Credentials go only to this local server (127.0.0.1) and api.upstox.com,
are kept in memory only, never written to any file, and are cleared on
Disconnect or server restart. Only GET market data endpoints are used,
15 minute candles for the same 50 stocks. There are no order endpoints
in this code. Data source selector: Auto uses Upstox when connected,
Free forces free data, Upstox only falls back to free with a note if
the Upstox fetch fails. Static file mode cannot connect, serve mode is
required. Keep the server on your own machine, do not expose the port.

## Upstox connect shows no response?
- Connect only works at http://localhost:8765 after
  `python3 scanner.py --serve` on your own machine. Opening index.html
  as a file, or a preview link, cannot connect; the page now says so.
- Paste token, page shows character count, then tap Connect. Status box
  under the data source row shows checking seconds, then green connected
  or red reason. 15 second timeout, no silent hang.
- HTTP 401/403 means wrong or old token, often API key pasted instead of
  Analytics Token. Generate fresh Analytics Token, copy full, paste again.

## Phone and laptop, same site (app.html)

Open `app.html` (same as `index.html` and `mobile.html`) in any phone or
laptop browser. Layout auto switches: phone layout under 900px, laptop
layout above. No localhost or Python needed.

Paste the Upstox Analytics Token in the page and tap Connect. The token
goes from that browser directly to api.upstox.com (CORS verified,
Access-Control-Allow-Origin returned for web and file origins). It is
never sent to or stored on any server of ours. By default it lives in
page memory only; the remember tick stores it in that device browser
localStorage. Disconnect clears it. Read only market data, no order
buttons, no orders.

Note: `python3 scanner.py` regenerates the older dashboard into
index.html. Use app.html for the phone/laptop token version.

## Fix 2026-12-19: "Data raledu, 0 stocks"
Root cause: app only fetched 50 candle requests and silently swallowed
every non-401/403 failure, so any failure showed as 0 stocks with no
reason. Now Connect first makes ONE LTP quote request for all 50
(/v3/market-quote/ltp, official V3, up to 500 keys), which validates
the token and supplies price/prev-close fallback rows. Candles
(/v3/historical-candle/{key}/minutes/15/{to}/{from}, IST dates, last
7 days) add charts/momentum; failures are counted and the first real
error (HTTP status + UDAPI code + message, token never shown) is
displayed. If candles fail but quotes work, dashboard still connects
with quote rows. Cloudflare 1010 and in-app-webview fetch failures get
a specific "open in Chrome" message. Mock-tested: 50 rows normal,
50 rows candle-fail, 401 UDAPI100050 and 403/1010 messages correct.
