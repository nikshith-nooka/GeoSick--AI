# Architecture

The component diagram and the list of services are in the [README](../README.md#how-it-works).

![Architecture: Cloudflare Workers serves a static site. In your browser, the React app calls the analysis services. Every text goes through the safety check, which uses written patterns and then a meaning model, before the written guidance. Photos go to the photo readers. History, the issue log and the water log stay in browser storage. Only the live features contact Open-Meteo, OpenStreetMap and the WHO.](architecture.svg)

## What happens to a symptom description

![Symptom check: the screen sends the full text to the service. The written rules look for red flags first. The meaning model then looks at each sentence; the app waits 1.5 seconds for it if the rules already say urgent, otherwise up to 20 seconds, and the rules decide alone if it is not available. The result names 112 or 108 for an emergency, 14416 for a crisis, or ordinary next steps. It is saved to this browser's history.](symptom-check.svg)

[Back to the README](../README.md)
