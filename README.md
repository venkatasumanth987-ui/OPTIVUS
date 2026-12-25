# OPTIVUS | Hospital inventory and procurement

OPTIVUS is a TECHLURA prototype for hospital inventory and procurement teams. It brings a department request, current stock and batch details into the same review.

[![Open the demo](https://img.shields.io/badge/Open_the_demo-26354F?style=for-the-badge&logo=googlechrome&logoColor=white)](https://optivus-techlura-2026.divinecoral5.chatgpt.site)
[![Inspect the product preview](https://img.shields.io/badge/Inspect_the_product_preview-57418B?style=for-the-badge&logo=html5&logoColor=white)](https://optivus-techlura-2026.divinecoral5.chatgpt.site#platform)

[![OPTIVUS hospital inventory and procurement homepage](https://github.com/user-attachments/assets/bff3a417-9bb8-4400-aa2f-e1e758d79c36)](https://optivus-techlura-2026.divinecoral5.chatgpt.site)

## The problem

A department asks for supplies while the central store is already below its reorder point. Should staff issue existing stock or review a purchase? The answer depends on reservations, expiry dates, expected demand and orders already in progress.

## How it works

### 1. Compare stock with the reorder point

In the sample inventory, Central Store holds **210 IV cannulas** against a reorder point of **250**. The 40-unit gap flags the item for review. The reorder point is a trigger, so the gap alone does not tell staff how many units to buy.

[![Inventory overview comparing four consumables with their reorder points](https://github.com/user-attachments/assets/1713da3a-fe93-4706-ba01-e5297698280a)](https://optivus-techlura-2026.divinecoral5.chatgpt.site#platform)

### 2. Review the ICU request

Intensive Care requests 40 cannulas. The quantity happens to match the gap, but it describes a separate need. Check how many units are reserved, when batch CV-108 expires and whether an open order covers the same demand. Record the evidence for the person authorized to decide.

[![Procurement review showing the ICU request, batch evidence and follow-up checks](https://github.com/user-attachments/assets/2a5be33d-1893-4889-a300-2629c4d21e39)](https://optivus-techlura-2026.divinecoral5.chatgpt.site#platform)

## Languages and tools

| Tool | Role |
| --- | --- |
| HTML and CSS | Present the inventory, request and procurement screens. |
| JavaScript | Handles browser interactions and the Node.js build script. |
| SQL and Cloudflare Workers | Support database migrations and server-side features. |

## Project structure

```text
OPTIVUS/
├── public/
│   ├── index.html       Application entry point
│   ├── app.js           Browser logic
│   ├── styles.css       Shared presentation
│   └── assets/          Images and view styles
├── drizzle/             SQL migrations
└── scripts/build.mjs    Static build script
```

## Run locally

Install Node.js and Python 3. Build the static files, then serve the generated `dist/` directory at [localhost:8000](http://localhost:8000).

```bash
git clone https://github.com/venkatasumanth987-ui/OPTIVUS.git
cd OPTIVUS
node scripts/build.mjs
python -m http.server 8000 --bind 127.0.0.1 --directory dist
```

## Notes and resources

The static preview covers the frontend. Backend features need a Cloudflare Worker runtime, a configured `DB` binding and the matching [migrations](./drizzle/). Keep integration secrets on the server.

The figures are illustrative. Hospital pilot validation is pending. Authorized hospital staff remain responsible for stock issues and purchase decisions.

## About the author

**[B Venkata Sumanth](https://github.com/venkatasumanth987-ui)**

I work on data analytics, machine learning and web applications. I enjoy turning a practical question into a project that others can run, explore and learn from.
