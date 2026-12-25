# OPTIVUS | Hospital inventory and procurement

OPTIVUS helps hospital teams compare department requests with stock on hand, reorder points and batch expiry dates. The TECHLURA prototype uses illustrative data. Hospital pilot validation is pending.

[![Open the demo](https://img.shields.io/badge/Open_the_demo-26354F?style=for-the-badge&logo=openai&logoColor=white)](https://optivus-techlura-2026.divinecoral5.chatgpt.site)
[![Inspect the product preview](https://img.shields.io/badge/Inspect_the_product_preview-57418B?style=for-the-badge&logo=openai&logoColor=white)](https://optivus-techlura-2026.divinecoral5.chatgpt.site#platform)

[![OPTIVUS hospital inventory and procurement homepage](https://github.com/user-attachments/assets/bff3a417-9bb8-4400-aa2f-e1e758d79c36)](https://optivus-techlura-2026.divinecoral5.chatgpt.site)

## Should the hospital place another order?

**Check the stock level.** In the demo, Central Store holds 210 IV cannulas against a reorder point of 250. That difference prompts a review of incoming orders and expected demand.

[![Inventory overview comparing four consumables with their reorder points](https://github.com/user-attachments/assets/1713da3a-fe93-4706-ba01-e5297698280a)](https://optivus-techlura-2026.divinecoral5.chatgpt.site#platform)

**Review the request.** Intensive Care requests 40 cannulas. The team needs to check how many units are reserved, when batch CV-108 expires and whether another order is already open. The request alone cannot establish a duplicate purchase.

[![Procurement review showing the ICU request, batch evidence and follow-up checks](https://github.com/user-attachments/assets/2a5be33d-1893-4889-a300-2629c4d21e39)](https://optivus-techlura-2026.divinecoral5.chatgpt.site#platform)

## Decision workflow

```mermaid
flowchart TD
    A[Department request] --> B[Check available stock and expiry]
    B --> C[Review reservations and open orders]
    C --> D{Can usable stock cover demand?}
    D -->|Yes| E[Review stock issue]
    D -->|No| F[Review purchase requirement]
    E --> G[Record authorized decision]
    F --> G
```

Hospital staff retain responsibility for stock issues and purchases. The sample figures demonstrate the review process. They do not establish savings or clinical outcomes.

## Build the prototype

With Node.js installed, run the [build script](./scripts/build.mjs) from the repository root.

```sh
node scripts/build.mjs
```

The build writes to `dist/`. Backend features require a Cloudflare Worker runtime, a configured database with the `DB` binding and the appropriate migrations. Keep integration secrets server-side and use sample data for demonstrations.

[Detailed architecture, pilot plan and limitations](https://github.com/venkatasumanth987-ui/OPTIVUS/blob/8a249e0a40b396312ce7917f9f001e0a5de3419c/README.md) · [Photo credits](./public/photo-credits.html)
