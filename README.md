# MASSAD Spice Scanner — Production handoff

## What is included
- Premium responsive trilingual product catalogue (Arabic/English/Dutch) with Arabic/English interface chrome.
- Product browser built from the saved MASSAD catalogue file. That source contains **70 product records (MSD-001 to MSD-070)**, not 72. The two missing records are deliberately not fabricated.
- Four selectable sizes per catalogue record: 100g, 110g, 200g, 250g.
- Original MASSAD logo and package reference assets preserved in `public/assets`. Product photos are not edited or relabelled.
- Product-specific colour swatches are visual colour identities only; they are not verified product photography or ingredient specifications.
- Server-side QR image generation, with production URLs derived from `SITE_URL`.
- Server-side AI Chef endpoint using the official OpenAI JavaScript SDK and Responses API. API key remains on the server.
- Basic security headers, JSON size limit and AI request rate limit.

## Run locally
1. Install Node.js 20+ (or a current LTS release).
2. In this folder run `npm install`.
3. Copy `.env.example` to `.env`.
4. Set `SITE_URL` to the final HTTPS domain when deployed. For local testing, QR creation stays disabled until a real public URL is set.
5. Set `OPENAI_API_KEY` on the server to enable AI Chef. Never put this key in browser JavaScript or commit `.env`.
6. Run `npm start`, then open `http://localhost:3000`.

## Required before public launch (not safe to guess)
1. Confirm the exact product-to-SKU mapping and packaging availability with MASSAD.
2. Import company-approved ingredients, allergens/cross-contact, storage, shelf-life, nutrition and claims for every SKU. The current source does not provide these fields.
3. Supply authentic individual spice-content photographs and final approved label artwork. Current package assets are reference photos; the cylindrical reference photo itself shows cumin on its printed front label, so it is not used as a false product-specific package image in the product cards.
4. Confirm all 4 weights are truly available for every product and provide the approved product/size SKU mapping.
5. Configure domain, HTTPS hosting, environment secrets, monitoring, backups and legal/privacy text.
6. Review AI Chef recipes and moderation/food-safety wording with MASSAD before release.

## QR behaviour
QR endpoints return an error until `SITE_URL` is configured. Once set, each product/weight QR points to `https://your-domain/?product=MSD-xxx&size=100`. The QR is not a local-file link.

## Product data integrity
The 72 product names and translations follow the user-provided canonical catalogue list and `chef-catalog.json` on GitHub main. Ingredients, allergens, certifications and recipe claims are not verified and are not invented. Nine non-culinary records are blocked from AI Chef.
