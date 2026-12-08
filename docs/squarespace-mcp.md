# Platform MCP surfaces - Squarespace

Verified against each vendor's documentation, December 2026. This repo uses **read-only** tool sets;
create, update, publish and delete are gated (and out of scope for an audit).

## Squarespace

| | |
|---|---|
| Server | `https://mcp.squarespace.com/mcp` (Streamable HTTP) |
| Auth | none for Domains tools; Squarespace sign-in for Commerce tools |
| Availability | Commerce tools are currently **only in Claude and ChatGPT**; other clients get Domains only |
| Read tools | `squarespace_query_products`, `squarespace_get_product`, `squarespace_query_orders`, `squarespace_get_order`, `squarespace_query_contacts`, `squarespace_get_contact`, `squarespace_list_store_pages` |
| Write tools | `squarespace_create_physical_product`, `squarespace_create_service_product`, `squarespace_create_gift_card_product`, `squarespace_update_product`, `squarespace_create_contact`, `squarespace_update_contact` |
| Limits | Orders are read-only. No payments, refunds, fulfilment or cancellation. Changes are saved to the live site. |
| Commerce APIs | Products, Orders, Inventory, Contacts, Discounts, Transactions, Analytics, Webhook Subscriptions - API key or OAuth, scoped per site |
| Docs | `https://developers.squarespace.com/mcp/overview` |

## How the audit uses them

| Source available | Behaviour |
|---|---|
| Platform MCP configured | Use the read tools listed above for live platform truth (pages, products, SEO fields, sitemap, AEO) |
| Not configured | Fall back to the public site (`dbuilder detect/pages`, `dseo audit/schema/robots`) and mark MCP-only fields `⚠️ NOT AVAILABLE` |
| Admin/analytics exports supplied | Read them via `dbuilder check`; tag them `third-party` |
| Nothing but the public site | Crawl-only audit - still useful, and the headline says what was not measured |

Tool IDs in the blueprint are logical (`doddle.tool.v1.shopify.searchCatalog` style is Shopify's;
this repo binds only the `doddle.tool.cli.*` entries). Map MCP tools at run time to whatever the host
exposes.
