# NIFTY Option Spike Bot

Python scaffold for automating this strategy:

- Scan selected in-the-money NIFTY CE/PE option contracts.
- Build 1-second candles from Zerodha ticks.
- Enter when a candle has `open == low` and its volume is at least `5x` the average volume of the previous 20 candles.
- Exit with 20% stoploss or 40% target from the executed entry price.

The default mode is paper trading. Do not enable live orders until you have tested market data, symbol selection, and order behavior with very small size.

## Setup

You need Python 3.11 or newer. In this Codex workspace I validated the code with the bundled Python runtime, but your normal terminal currently may need a modern Python install added to PATH before `python` works.

1. Create a Kite Connect app in Zerodha and get your API key and secret.
2. Install dependencies:

```powershell
pip install -r requirements.txt
```

3. Copy the environment template:

```powershell
Copy-Item .env.example .env
```

4. Fill `.env` with your Kite credentials and daily access token.

If you see `Insufficient permission` on the `quote()` call, your Kite app/token does not currently have permission for that market quote endpoint. Check the app permissions/subscription in the Kite developer console. As a temporary fallback, put the current NIFTY spot value in `.env`:

```text
SPOT_PRICE=22500
```

This lets the bot select nearby ITM option strikes without calling `quote()`. WebSocket streaming and live orders still need the correct Kite permissions.

## Login Flow

In the Kite developer app settings:

- Redirect URL can be your login callback URL. For a local personal setup, use `http://127.0.0.1:8000/kite/callback` if Zerodha accepts localhost for your app type.
- Postback URL is not needed for this bot's first version. Leave it blank if the dashboard allows it.
- If Zerodha requires a Postback URL, it must be an `https://` URL. Do not use `http://127.0.0.1` there. Use your own HTTPS server, or a temporary HTTPS tunnel only for testing.

Run:

```powershell
python -m src.main login-url
```

Open the printed URL, complete login, copy the `request_token`, then run:

```powershell
python -m src.main token --request-token YOUR_REQUEST_TOKEN
```

Put the printed `KITE_ACCESS_TOKEN` into `.env`.

## Run Paper Mode

```powershell
python -m src.main run --mode paper
```

## Backtest Past Data

Kite historical data is minute-or-higher interval data, so a true test of this exact strategy needs 1-second option candle data from TradingView export or another data vendor.

CSV format:

```csv
timestamp,symbol,option_type,open,high,low,close,volume
2026-04-30 09:15:00,NIFTY26MAY22500CE,CE,100,105,100,104,500
```

The `symbol` and `option_type` columns are optional if each file is for one option contract and the filename contains `CE` or `PE`.

Run:

```powershell
python -m src.main backtest --csv "data/*.csv" --out reports/trades.csv
```

The backtester enters on the next candle's open after a signal candle closes. If stoploss and target are both touched inside the same candle, it assumes stoploss first.

## Backtest Kite 1-Minute Data

For a practical Zerodha historical test, run the same logic on 1-minute candles:

```powershell
python -m src.main backtest-kite --from 2026-04-20 --to 2026-04-30 --spot 22500 --interval minute --out reports/kite_trades.csv
```

Use the approximate NIFTY spot for the period you are testing. The bot uses that spot to select nearby ITM CE/PE strikes from the nearest expiry in the NFO instrument list.

The 1-minute version means:

- Signal candle: `open == low` on a 1-minute option candle.
- Volume spike: candle volume is at least `5x` the previous 20 one-minute candles' average volume.
- Entry: next candle open.
- Stoploss/target: 20% and 40% from entry.
- Conservative same-candle assumption: if both stoploss and target are touched in one candle, stoploss is counted first.

## Run Live Mode

Live mode is intentionally gated:

1. Set `ALLOW_LIVE_TRADING=true` in `.env`.
2. Run:

```powershell
python -m src.main run --mode live
```

## Important Notes

- This is automation infrastructure, not financial advice.
- One-second option trading is sensitive to latency, spread, slippage, and partial fills.
- Zerodha APIs cannot place true bracket orders for every segment/order type. This bot manages exits itself by watching ticks after entry.
- `open == low` on live ticks can be fragile. The code uses exact candle values from ticks; you may later choose a small tolerance.
- TradingView is not required for this version. It scans through Zerodha WebSocket data directly, which is more suitable for "any ITM CE/PE" scanning.
