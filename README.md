# Momentum Scanner, server based live

Live site: https://kasthurireddy2.github.io/momentum-scanner/

Open the live link in Chrome on phone or laptop. Layout auto adjusts:
phone layout on small screens, laptop layout on wide screens. No local
server, no Python, no install needed.

## Live data with Upstox token

1. Open the live site.
2. Paste your Upstox Analytics Token, read only, in the Upstox connect card.
3. Tap Connect. Live quotes load first, then 15 minute candles for charts.
4. Data auto refreshes every 2 minutes while connected. Refresh data
   button loads again any time.

Get the token at account.upstox.com/developer/apps, Analytics tab,
Generate Token. Read only by Upstox design, about 1 year validity, no
daily login, cannot place orders. Generating a new token revokes the old
one. Never send the token in chat.

Token stays on your device. It goes from your phone or laptop browser
directly to api.upstox.com, never to our server, never stored in this
repo. By default it lives in page memory only. The remember tick stores
it in that device browser localStorage. Disconnect clears it.

Without a token, the page shows embedded last session data and says so.
Outside market hours, Upstox data is last session data too.

## What is on the dashboard

Power BI style dashboard, own code. 50 liquid NSE stocks ranked into buy
pressure and sell pressure: day move, last hour momentum, volume, VWAP,
POC, Buy%, CVD proxy, imbalance proxy, setup score, order block zone,
volume at price ladder, support and resistance.

All stock lines in one combined chart, normalized percent from previous
close, green buy, red sell, All 50, Top 20, Top 10 filter. Heatmap, KPI
cards, buy vs sell chart, scatter, stock detail, sortable table, search
and slicers.

Concept inspired by Order Block Terminal by rohitprasad-code, MIT,
github.com/rohitprasad-code/tredye-noti. Own implementation here.

## Rules and limits

Paper trade only. No order buttons, no orders, no profit guarantee. A
high score is not a buy signal. Signals are estimates from candles, not
real order book data. Test on paper first.

## Connect problem?

Open the live link in Chrome, not inside WhatsApp browser. Paste the
full Analytics Token, not the API key. Red error message shows the exact
reason, share that message, never the token.
