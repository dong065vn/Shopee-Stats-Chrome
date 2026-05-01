# Shopee Stats — Chrome Extension

Chrome extension for tracking Shopee spending statistics.

## Features

- Order history scanning & statistics
- Monthly spending trends with Chart.js
- Top shops, top items, most expensive purchases
- Budget tracking with widget overlay on Shopee
- Price watch for product price drops
- Review export (CSV/JSON)
- Share stats as image
- Vietnamese & English locales

## Install

1. Open `chrome://extensions/`
2. Enable **Developer mode**
3. Click **Load unpacked**
4. Select this folder

## Tech Stack

- **Framework:** WXT (Web Extension Toolkit) + Vite + Svelte 5
- **Manifest:** V3
- **Min Chrome:** 109
- **Storage:** IndexedDB (`shopee_ext`)
- **Auth:** Offscreen iframe + main world script with page cookies
