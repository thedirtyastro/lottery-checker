# Kaching Lottery Checker

A single page that looks up winning numbers for [Kaching](https://kaching.vip) lottery draws. Enter a pot ID and the number of draws, and it lists the results.

## Features

- Fetches draw results from the Kaching API
- Copies one draw, or all of them, as text
- Runs in the browser, with nothing to install

## Run it

```bash
git clone https://github.com/thedirtyastro/lottery-checker.git
cd lottery-checker
python3 -m http.server 8000
```

Then open http://localhost:8000. You need an internet connection to load the results.

## Deploy

A GitHub Actions workflow publishes the page to GitHub Pages on every push to `main`.

## Files

```
index.html                       The whole app: page, styles and script
.github/workflows/static.yml     GitHub Pages deployment
```
