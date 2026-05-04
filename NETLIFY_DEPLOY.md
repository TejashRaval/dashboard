# Deploy India Impact Terminal To Netlify

This project is now Netlify-ready.

## What Netlify Hosts

- Static dashboard from `market-dashboard/`
- Live API functions from `market-dashboard/netlify/functions/`
- A scheduled warmup function every 5 minutes

## Netlify Settings

If Netlify asks for settings, use:

```text
Publish directory: market-dashboard
Functions directory: market-dashboard/netlify/functions
Build command: leave blank
```

The same settings are already defined in `netlify.toml`.

## Live Refresh

On Netlify, the browser uses:

```text
/api/news-data
/api/technical-data
/api/index-data
```

The dashboard polls every 5 minutes. `refresh-cache` also runs every 5 minutes to warm those endpoints.

Every dashboard request appends a fresh `ts=` value, so Netlify and the browser do not keep showing a 5-minute-old cached response. After deploying, you can verify live news directly with:

```text
https://YOUR-SITE.netlify.app/api/news-data?limit=24&ts=123
```

If that URL changes but the page does not, the browser is still running an older deployed JavaScript bundle; redeploy and hard-refresh the page.

## Important Limits

Netlify scheduled/synchronous functions have a 30-second execution limit. The index model fetches many Yahoo Finance chart endpoints, so if Netlify times out during heavy market hours, reduce the constituent list or worker load in:

```text
market-dashboard/netlify/functions/index-data.mjs
```

## Deploy Options

Best path:

1. Push this workspace to GitHub.
2. In Netlify, choose **Add new site > Import an existing project**.
3. Select the GitHub repo.
4. Confirm the settings above.
5. Deploy.

Do not use a plain drag-and-drop upload for the production version if you need 5-minute refresh. The dashboard needs Netlify Functions and the scheduled function, so deploy from GitHub or Netlify CLI with the functions directory included.

Alternative with Netlify CLI:

```powershell
npm install -g netlify-cli
netlify login
netlify deploy --prod --dir market-dashboard --functions market-dashboard/netlify/functions
```

The hosted URL will refresh data every 5 minutes without your local machine staying on.
