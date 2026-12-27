# Fuel & Iron

A multi tracker app for your food and workouts. It installs on an iPhone as a home-screen app.

**Open the app:** https://onyx005.github.io/fuel.iron/

- Log meals with calories, protein, carbs and fat against daily goals.
- Log strength sets and cardio. New exercises start from last time's sets.
- Save routines, follow 14-day calorie and protein charts and per-exercise progress.
- Works offline. All data stays on the phone (browser storage); use **Goals → Backup** to save a copy.

## Food data

`foods-usda.json` is built from USDA FoodData Central (public domain): Foundation Foods (December 2025, lab analysed) and SR Legacy (April 2018, USDA reference data), about 7,800 foods with calories, protein, carbs, fat and fibre per 100 g plus household portion weights. `foods-dishes.json` adds about 2,350 prepared dishes from the USDA survey foods database (FNDDS 2021-2023, public domain), plus Filipino dishes worked out from USDA ingredients. Branded products and barcode lookups come from Open Food Facts (ODbL).

## Install on iPhone

Open the address above in Safari, tap **Share**, then **Add to Home Screen**.

## Updating

Edit the files and push. After changing app files, bump `VERSION` in `sw.js` so phones pick up the new version (it arrives the next time the app is opened).
