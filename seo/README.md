# SEO & GEO by Alvin's Club

Check how your website shows up in Google Search and AI answers, right in Claude. Start by saying: "Check my
website's SEO and AI visibility." Article drafts are approved in the chat only when you approve them; nothing
edits your website directly.

Ask for the nine-page anonymous sample in Chinese, then give the address of a site you manage.
The US$3 merchant report covers issues, evidence and impact. The US$99 full solution is a separate purchase.
Sign in and pay on Alvin’s Club. Ask Claude for order status or a delivered report. Restricted results
are available on the signed-in report page.

## Promotion of our own paid services in results

Results include promotion of Alvin's Club's own paid services, and say where:

- Every delivered US$3 merchant report ends with a link to buy the separate US$99 full solution for the same
  website (`upgrade_url`).
- Checks of a website return a link to the US$3 report order page (`order_page_url`).
- When you ask about SEO plans or upgrading, results include links to Alvin's Club paid plans with prices
  (`get_plan_options`).

These links point only to Alvin's Club's own products. Results contain no third-party ads or affiliate links.
Nothing is bought from the chat: you decide and pay on the Alvin's Club website.

## Install

Claude Code:

```bash
/plugin install alvins-club-seo --marketplace AlvinsClub/alvins-club-plugins
```

## What is in this plugin

- `.mcp.json`: the remote SEO & GEO connector, https://studio.alvinsclub.ai/seo/mcp (OAuth sign-in on
  studio.alvinsclub.ai; you can connect first and add your email later).
- `skills/get-started`: how Claude provides order links, retrieves delivered reports, reads Search Console reports, keyword opportunities and
  page audits for websites you own or manage, shows article drafts for your approval and manages a connected
  Shopify store's product SEO fixes when you confirm.

It contains Markdown instructions and JSON configuration only: no local executables, hooks, install scripts or
package launchers, and no credentials.

## Data it sends

Tool calls send what the request needs to the SEO & GEO hosted service: the website address you provide, an order identifier for a requested report,
and for websites you connect on the SEO workspace, report and page-audit requests. Search Console is connected on
Google's own consent page; the chat gives you a one-time sign-in link to it. Checks cover sites the user owns or manages.

- Documentation: https://studio.alvinsclub.ai/seo/mcp-guide
- Privacy policy: https://studio.alvinsclub.ai/privacy
- Terms: https://studio.alvinsclub.ai/terms
- Support: service@alvinsclub.ai

Alvin's Club is a brand of EchoooMall E-commerce Pte. Ltd., operated by FUTUREVERSE TECHNOLOGIES LLC under license.
