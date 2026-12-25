# Development

Setup and test commands are in the [README](../README.md#run-it-locally).

## CI

`.github/workflows/ci.yml` runs the type check, the unit tests with coverage (services: 65.6% of lines) and the build, then the browser checks in the Playwright Linux image (axe on every screen in both themes, the live Content-Security-Policy, offline, voice typing, and screenshot comparison of five screens). JUnit reports are uploaded as artifacts. Screenshot baselines are Linux images; make new ones with `docker run --rm -v "$PWD:/src" -w /src mcr.microsoft.com/playwright:v1.66.0-noble npx playwright test e2e/visual.spec.ts --update-snapshots` (after `npm ci` in the container).

## Environment variables

None. There is no `.env`, key or secret; the deploy uses the owner's Cloudflare login.

## Addresses

Every screen has its own address (`/dashboard`, `/area-scan`, `/prescription`, `/symptoms`, `/mind-check`, `/briefing`, `/history`, `/water-log`, `/issues`, `/explore`, `/about`, `/privacy`, `/contact`, `/your-data`). The Worker answers any other address with a 404 status; the list is in `cloudflare/routes.js` and a test keeps it in step with `services/pages.ts`.

## Deploy

The live site is a Cloudflare Workers static site. `npm run deploy` publishes it and needs the owner's Cloudflare login; pushing to GitHub does not publish anything. Details: [cloudflare/README.md](../cloudflare/README.md). To look at that build locally without publishing:

```bash
npm run build && node cloudflare/prepare.mjs
npx wrangler@4 dev --config .cloudflare/wrangler.json
```

This build sends a Content-Security-Policy that only allows the site itself and the public data services listed under [Privacy](../README.md#privacy), plus HSTS, `nosniff`, `X-Frame-Options`, a referrer policy and a permissions policy. Missing files are answered with 404. `dist/` can also be served by any other static host, without those headers.

## Retrain the models (optional)

These steps were not re-run in the December 2026 check.

```bash
python3 -m venv ml/.venv && ml/.venv/bin/pip install -r ml/requirements.txt
ml/.venv/bin/python ml/download.py            # photos from Wikimedia Commons, about an hour
ml/.venv/bin/python ml/medicines.py
ml/.venv/bin/python ml/prepare.py
node scripts/extract_features.ts
ml/.venv/bin/python ml/train.py               # add --feedback geosick-scan-feedback.json to include your answers
npx tsx scripts/embed_safety.ts && ml/.venv/bin/python ml/train_safety.py
npx tsx scripts/eval_safety.ts
```

After an Area Scan, "Was this right?" saves your answer in the browser (photo features, never the photo). You can download the answers and use them for retraining.

[Back to the README](../README.md)
