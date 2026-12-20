# Deal By Alvin's Club

Compare prices and find promo codes before you buy, in the US and Canada, right in Claude. Ask "where is this cheaper?",
"is there a promo code for this Amazon link?" or start by saying: "What are today's best Amazon deals?"

- Live prices for the same product on Amazon, Amazon.ca, Walmart and Best Buy Canada, in USD or CAD.
- Promo codes and price drops, with reports from other shoppers on whether a code still works.
- Clearance and open box at Best Buy, Target, Home Depot, PetSmart, Nordstrom Rack, Canadian Tire, Sport Chek,
  Foot Locker and Factory Shoe.
- Price per unit for everyday essentials, so bigger packs compare fairly.
- Price watches: ask it to tell you when a product drops to a target price.
- Products from independent Shopify brand stores.

## Install in Claude Code

```bash
/plugin install alvins-club-deal --marketplace AlvinsClub/alvins-club-plugins
```

## Affiliate links

Some buy links in results carry our affiliate tag. As an Amazon Associate, deal earns from qualifying purchases.
This does not change the price you pay. Results contain no other advertising. Nothing is bought from the chat: you
check out on the store's own page.

## What it saves

deal is not read-only. When you ask, it saves:

- your country, favourite categories, budget and brands to avoid (`set_preferences`);
- price watches (`watch_price`), which you can list and cancel (`my_watches`, `stop_watching`);
- your report that a code worked or failed, and feedback you choose to send (`report_deal_feedback`,
  `send_feedback`);
- a checkout link at a Shopify store when you ask to check out (`create_shopify_checkout`). This creates no order:
  you review and pay on the store's page.

Say "forget me" to delete your saved preferences and price watches (`forget_me`).

## What is in this plugin

- The remote deal connector, https://deal.alvinsclub.ai/mcp. No account or sign-in is needed to start.
- `skills/get-started`: how Claude picks the right tool, reports prices and codes exactly as returned, and saves
  preferences and price watches only when you ask.

It contains Markdown instructions and the connector address only. Nothing runs on your computer.

## Data it sends

Tool calls send what the request needs to the deal hosted service: the product, link or keywords you ask about,
your country, and an anonymous profile ID that deal creates so preferences and price watches persist between
conversations. Opening a buy link takes you to the store, whose own privacy policy applies.

- Privacy policy: https://deal.alvinsclub.ai/privacy
- Terms: https://www.alvinsclub.ai/terms
- Help and contact: https://deal.alvinsclub.ai/support?lang=en

deal (deal.alvinsclub.ai) is provided by Echooo E-Commerce Canada Ltd.
