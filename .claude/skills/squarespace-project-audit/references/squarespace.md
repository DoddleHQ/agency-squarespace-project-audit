# Squarespace

Verified against Squarespace developer documentation, December 2026.

## Detection

`dbuilder detect` looks for `static1.squarespace.com`, `squarespace-cdn.com`,
`static.squarespace.com`, `squarespace_context` or `sqs-block`. Custom domains are common.

## MCP

| Server | Endpoint | Transport |
|---|---|---|
| **Squarespace MCP** | `https://mcp.squarespace.com/mcp` | remote, Streamable HTTP |

Two tool groups:

| Group | Sign-in | Tools |
|---|---|---|
| **Domains** | none | brainstorm names, availability, pricing, purchase link |
| **Commerce** | Squarespace account; currently **only Claude and ChatGPT** | `squarespace_query_products`, `get_product`, `query_orders`, `get_order`, `query_contacts`, `get_contact`, `list_store_pages`, `create_physical_product`, `create_service_product`, `create_gift_card_product`, `update_product`, `create_contact`, `update_contact` |

Orders are **read-only**: the tools cannot take payments, refund, fulfill or cancel. Product and
contact changes are written to the live site.

## Commerce APIs (for a real export or a read-only integration)

Products, Orders, Inventory, Contacts, Discounts, Transactions, Analytics and Webhook
Subscriptions APIs; API key or OAuth, scoped per website. Prefer read-only keys.

## What to audit (read-only)

- **Pages** - navigation, page SEO title/description, URL slugs, hidden vs navigated pages,
  redirects, blog pagination, tags/categories.
- **Commerce** - product SEO fields (SEO title/description), variants, images, stock, store pages,
  collection structure, checkout settings (read the settings, never place an order).
- **Code injection** - header/footer code, third-party pixels, duplicate analytics tags.
- **Performance** - Squarespace templates vary a lot; measure the live page, don't assume.
- **Analytics** - Squarespace Analytics, GA4, Search Console.

## Rules

- Never create or update a product/contact in an audit.
- Keep client approval prompts on if a write tool is ever used for a separate task.
- The MCP returns customer names, emails and addresses - never paste them into the evidence record;
  cite counts, not people.
