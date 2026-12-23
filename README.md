# 🌿 HarvestDirect

A farm-to-consumer eCommerce marketplace for South Africa, where shoppers browse fresh produce from local farmers. Built as an individual project for INF3014F at the University of Cape Town (2026).

**Live demo:** https://zlxbon023harvestdirect.netlify.app/

## Why

Small-scale farmers often earn little from their produce while urban households pay high prices for it. HarvestDirect explores a direct model that connects the two.

## Features

- Live search, category filters and sorting
- Product pages with related items
- Cart, wishlist and discount codes (`HARVEST10`, `FRESH20`, `FARM15`)
- **Bulk-split ordering:** start or join a shared order and take only your portion
- **Seasonal page:** detects the South African season and changes theme and produce, with a canvas animation
- Farmer directory, delivery, FAQ, contact and farmer sign-up pages
- Responsive layout

## Built with

HTML5, CSS3 and vanilla JavaScript, with no frameworks or build step. Cart, wishlist and split data are saved in the browser's `localStorage`.

## Run it locally

```bash
git clone https://github.com/Bongeka-Lebohang-Zulu/harvestdirect.git
cd harvestdirect
```

Then open `index.html` in a browser.

## Project structure

```
index.html    Home page
pages/        Other pages
css/main.css  Styles
js/           Product data, shared UI, cart and bulk-split logic
images/       Produce photos
```

## Limitations

This is a project prototype. There is no backend: checkout does not take real payments, and bulk splits are not shared between different people's devices. Farms, prices, reviews and statistics are sample data.

## Author

Bongeka Zulu
