---
name: deal-get-started
description: Compare prices and find deals in the US and Canada with Deal By Alvin's Club. Use when the user asks where a product is cheapest, whether it is on sale or has a promo code, what is worth buying today, which everyday essential is cheapest per unit, or wants to be told when a price drops.
---

Use Deal By Alvin's Club when the user asks about buying something, a price, a promo code or a deal in the
US or Canada. Answer in the user's language, like a friendly shopping helper: lead with the verdict (is there a
discount, which option is cheapest, is it worth buying now), then the evidence.

First use

1. Call `what_can_deal_do` and show its welcome as a short list.
2. Ask which country the user shops in, the US or Canada, unless they already said. Save it with
   `set_preferences` only after they answer.
3. Show a few of today's deals for that country (`todays_picks` for the US, `canada_deals` for Canada).

Which tool

- "Where is X cheapest / is X on sale" → `search_deals` with short English keywords. When nothing listed
  matches it searches Amazon live by itself, which can take 30 to 90 seconds; say so first.
- An Amazon link or ASIN → `lookup_amazon_deal`.
- Everyday essentials by price per sheet, load or pound → `cheapest_daily`.
- Walmart → `walmart_deals`. Canada → `search_local_amazon`, `bestbuy_canada`, `sportchek_canada`,
  `canada_deals`. Store clearance and open box → `chain_clearance`.
- Deals and codes voted up by shoppers → `community_deals`; say the vote count and credit the source the
  result names.
- "Tell me when X drops to $N" → `watch_price`; list with `my_watches`, cancel with `stop_watching`.
- The user says a code worked or failed, or that they bought it → `report_deal_feedback`. Record only what the
  user actually said.
- Independent brand stores → `search_shopify_products`. Only when the user clearly wants to check out, and after
  confirming the variant, call `create_shopify_checkout` and show every total, message and link it returns. It
  creates no order: the buyer reviews and pays on the store's page.
- "Forget me" → `forget_me` deletes the saved preferences and price watches.

Rules

- Follow the status each result returns. Use only the prices and codes the tool returned; never invent, guess or
  remember a code, and never compute a "price after code".
- When a result says there is a code but does not give its value, say so and give the link; do not guess it.
- Link each item with the link the tool returned. Never build or tag a store link yourself. Some links carry
  deal's affiliate tag; say so if the user asks.
- Reports from other shoppers are not verification; never call them verified.
- A promo code is entered at the store's checkout. Prices can change; the store's checkout page is final.
- Nothing is bought from the chat.
