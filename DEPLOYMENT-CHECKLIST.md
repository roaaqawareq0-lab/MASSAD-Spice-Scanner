# Launch checklist — MASSAD Spice Scanner

## Before deployment
- [ ] Verify all 72 product-to-SKU mappings and final packaging availability with MASSAD.
- [ ] Complete the approved product-data CSV for all 72 products and all four sizes.
- [ ] Add authentic individual product-content photos; do not use colour swatches as a substitute for product photography.
- [ ] Approve ingredients, allergen/cross-contact statements, storage and any marketing claims with MASSAD.
- [ ] Approve final packaging label artwork and exact product-to-package mapping.
- [ ] Confirm the public domain and HTTPS hosting.
- [ ] Configure `SITE_URL` and `OPENAI_API_KEY` as hosting secrets.
- [ ] Test all 288 product/weight routes and generated QR codes after deployment.
- [ ] Review AI Chef responses and recipe claims before public launch.
- [ ] Add privacy policy, contact details, analytics consent if applicable, and operational monitoring.

## Current app behaviour
The product catalogue, search, filters, bilingual toggle, weight selection, product-specific colour identity, server QR generation, and AI Chef server endpoint are implemented. QR generation intentionally refuses to run without a real `SITE_URL`; AI Chef intentionally refuses requests until a server-side API key is configured.
