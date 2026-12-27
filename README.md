# Fuel & Iron

A multi tracker app for your food and workouts. It installs on an iPhone as a home-screen app.

**Open the app:** https://onyx005.github.io/fuel.iron/

- Log meals with calories, protein, carbs and fat against daily goals.
- Log strength sets and cardio. New exercises start from last time's sets.
- Save routines, follow 14-day calorie and protein charts and per-exercise progress.
- Works offline. All data stays on the phone (browser storage); use **Goals → Backup** to save a copy.

## Food data

`foods-usda.json` is built from USDA FoodData Central (public domain): Foundation Foods (December 2025, lab analysed) and SR Legacy (April 2018, USDA reference data), about 7,800 foods with calories, protein, carbs, fat and fibre per 100 g plus household portion weights. `foods-dishes.json` adds about 2,350 prepared dishes from the USDA survey foods database (FNDDS 2021-2023, public domain), plus Filipino dishes worked out from USDA ingredients. `foods-se.json` holds the 2,606 foods of Livsmedelsverkets livsmedelsdatabas (Swedish Food Agency, CC BY 4.0), with Swedish and English names. `products-se.txt` lists about 33,700 packaged products sold in Sweden with their barcodes, filtered and checked from the Open Food Facts bulk export of 27 December 2026; that file is made available under the Open Database License (ODbL). Branded products and barcode lookups come from Open Food Facts (ODbL).

## Install on iPhone

Open the address above in Safari, tap **Share**, then **Add to Home Screen**.

## Updating

Edit the files and push. After changing app files, bump `VERSION` in `sw.js` so phones pick up the new version (it arrives the next time the app is opened).

The figure (`idle.webp`, `curl.webp`, `squat.webp`, `parts.webp`, `body.json` and the app icon) is rendered from human-muscle-rig 1.2.0 © 2026 Robin Neubauer, licensed under CC BY 4.0 (https://creativecommons.org/licenses/by/4.0/), adapted from BodyParts3D, © The Database Center for Life Science licensed under CC Attribution 4.0 International (https://dbarchive.biosciencedbc.jp/en/bodyparts3d/). Changes: the muscles were enlarged and given fibre detail, a face was shaped into the smooth head, and armour plates, a mask and ink outlines were added, and the figure was posed, lit and rendered to pictures.

A figure picture chosen in Goals is stored on the phone only and is never part of this repository.
