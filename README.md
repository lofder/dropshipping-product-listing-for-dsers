# Dropshipping Product Listing for DSers

Dropshipping product listing with DSers: turn AliExpress and other supplier products in your DSers Import List into store-ready listings, rewrite titles and descriptions, clean up variants, images, and prices, then push them to Shopify, Wix, and your other stores.

Supplier listings are written for wholesale buyers: titles stuffed with keywords, notes to resellers, variants named "Color A" and "Color B". Turning them into product pages your customers can trust, and publishing them with the right shipping and settings for each store, is slow work. This plugin does it in one Claude conversation, with your own DSers account:

- **Clean listings**: rewrite titles and descriptions, rename or remove variants and options, reorder images, and set SKUs, stock, and package weight, for one product or a batch.
- **Prices before publishing**: set each variant's price or one price for all variants, and compare-at prices only where they are real former prices.
- **Store details**: collections, product type, tags, vendor, category, and URL handle for each store.
- **Publish**: choose the stores, the shipping method for each product and store, live or draft, and the other publish settings, then see the result for every product and store.

The plugin starts from products already in your DSers Import List. Add them from the supplier search in DSers, or ask Claude to find and import them with the DSers tools.

Before Claude changes anything in DSers or in your store, it shows what will change and waits for you to agree in the chat.

This plugin is not an official DSers release: the official DSers listing in the Claude directory is the [DSers connector](https://claude.ai/directory/dsers). It connects to [DSers MCP](#dsers-mcp), the official MCP server from DSers, and its skills are based on the listing-editing and product-publishing skills of the [DSers plugin](https://github.com/dsers/claude-dsers-plugin), used under its MIT license.

## What's included

- **DSers MCP**: a connection to `https://ai.dsers.com/mcp`, the same server as the [DSers connector in the Claude directory](https://claude.ai/directory/dsers). You sign in to DSers with OAuth.
- **Skills**:

| Skill | What it helps with |
| --- | --- |
| listing-editing | Titles, descriptions, variants, images, SKUs, stock, and prices of Import List products; collections, tags, and category per store; clearing out the Import List |
| product-publishing | Readiness checks, Shopify shipping profiles, shipping per product and store, publish settings, publishing, and the result for every product and store |

The DSers connection also gives Claude the DSers tools for the rest of a dropship store's daily work, such as product research, pricing rules, supplier mapping, orders, and tracking. This plugin adds skills only for preparing and publishing listings.

## Try it

- "Prepare these listings for my selected stores. Show the category and shipping choices for each store before publishing, then check the job result."
- "Clean up the title, description, and variant names of the posture corrector in my Import List."
- "Set every variant of the LED desk lamp to $24.99 before I publish it."
- "Publish the three phone stands in my Import List to my Shopify store as drafts."

## Install

**Claude (web, desktop, and Cowork)**: once the plugin is listed in the Claude directory, open Customize → Plugins, search for Dropshipping Product Listing for DSers, and add it. Then connect DSers from the plugin's Connectors tab and sign in to DSers. On Team and Enterprise plans, an owner may need to add the plugin for the organization first.

**Claude Code**

```text
/plugin install dropshipping-product-listing-for-dsers --marketplace lofder/dropshipping-product-listing-for-dsers
```

On Claude Code versions before 2.1.275, add the marketplace first:

```text
/plugin marketplace add lofder/dropshipping-product-listing-for-dsers
/plugin install dropshipping-product-listing-for-dsers@dropshipping-product-listing-for-dsers
```

Then run `/mcp`, select the DSers server, and sign in to DSers in the browser window that opens.

You never paste a password or API key into Claude. Check the connection with a read-only request:

> Show my DSers plan and list my connected stores. Do not make any changes.

## Requirements

- A DSers account. [Sign up](https://accounts.dsers.com/accounts/register?utm_source=claude_plugin&utm_medium=ai_assistant&utm_campaign=dsers_product_listing&utm_content=readme)
- A DSers Advanced, Pro, or Enterprise plan. These plans include MCP Connection; Basic does not ([DSers MCP documentation](https://www.dsers.com/en/mcp-server), [DSers pricing page](https://www.dsers.com/pricing)).
- At least one Shopify or Wix store connected in DSers.

## Stores and suppliers

From the [DSers integrations page](https://www.dsers.com/en/integration):

- **Sales channels**: DSers supports Shopify, Wix, WooCommerce, eBay, TikTok Shop, Amazon, Walmart, Big Cartel, Jumpseller, Cartpanda, Square, Ecwid, BigCommerce, Squarespace, SHOPLINE, LPQV, Magento, Genstore.ai, and CSV workflows. Check the channel list inside DSers for the latest availability.
- **Sourcing**: DSers supports sourcing workflows for AliExpress, Alibaba.com, 1688, and the DSers Verified Agent Network.

DSers MCP needs at least one Shopify or Wix store connected in DSers ([DSers MCP documentation](https://www.dsers.com/en/mcp-server)).

## About DSers

From the [DSers listing in the Claude directory](https://claude.ai/directory/dsers):

DSers is an ecommerce platform founded in 2018 that helps sellers spend less time on repetitive operations and more time building their business — supporting dropshipping and wholesale through connected sourcing, automation, and fulfillment workflows. As an official Alibaba Group partner, DSers supports 10M+ dropshippers, with 100M+ SKUs in the product pool and 300M+ orders processed. DSers supports sourcing across AliExpress, 1688.com, Alibaba.com, and the DSers Agent Network, giving sellers transparent options as their sourcing needs evolve.

Technology should understand more, automate more, and stay dependable—so people can focus on judgment, creativity, relationships, and growth. [More about DSers](https://www.dsers.com/en/about-us)

## DSers MCP

From the same listing:

DSers MCP is the official MCP server from DSers for AI-powered dropshipping automation. Connect Claude to DSers and move from product discovery to listings, store operations, orders, fulfillment, and delivery tracking — all in one conversation.

What you can do with DSers MCP:

- **Discover products and logistics**: Search by keyword or image, inspect supplier products, compare logistics by country, and monitor supplier-product changes.
- **Build and optimize import drafts**: Create import-list products, then edit content, images, options, variants, prices, organization, and categories before launch.
- **Configure stores and publish**: Connect or reauthorize stores, create Shopify shipping profiles, resolve logistics choices, and publish through tracked jobs.
- **Operate catalogs and mappings**: Inspect live products, update price or stock, import store products, and manage Basic, Advanced, or AI-assisted supplier mappings.
- **Run orders and supplier fulfillment**: Validate addresses, update order details, and place or cancel supplier orders.
- **Control tracking and buyer updates**: Inspect package events, refresh supplier tracking, synchronize or replace store tracking numbers, and send buyer notifications.

DSers MCP works alongside the DSers dashboard. [DSers MCP documentation](https://www.dsers.com/en/mcp-server)

## Data, network, and approvals

- The plugin contains two skills and a connection to `https://ai.dsers.com/mcp`. It has no scripts, hooks, agents, or background processes.
- The plugin sends nothing to its publisher: it has no analytics, telemetry, or server of its own.
- When DSers is connected, Claude sends requests to DSers under your DSers sign-in, and DSers processes that data under its [privacy policy](https://www.dsers.com/en/privacy).
- Requests through this plugin's DSers connection carry one extra header, `X-Plugin-Source: dropshipping-product-listing-for-dsers@0.1.7`, so DSers can tell which plugin a connection came from. The value is fixed and does not change with later versions. The header contains nothing about you, your store, or your conversations.
- The DSers connection gives Claude all DSers tools, including write operations such as placing supplier orders, changing prices, and publishing listings. The skills in this plugin change Import List products, delete Import List products you choose, create a Shopify shipping profile when a store has none, and publish products to your stores. Claude shows each change first and makes it only after you agree in the chat. Published products can be visible to buyers at once. Claude's own tool permission prompts still apply.

## Troubleshooting

- **No DSers tools**: in Claude Code, run `/mcp` and check that the DSers server is connected; sign in if it asks. In the Claude apps, check that DSers is connected under Customize → Connectors.
- **Plan or permission errors**: Claude reports the message DSers returns. If it says your plan does not include MCP Connection, see the [DSers pricing page](https://www.dsers.com/pricing).
- **Wrong DSers account**: disconnect DSers, sign out of DSers in the browser, then connect again and sign in with the account you want.

## Remove

- **Claude Code**: `/plugin uninstall dropshipping-product-listing-for-dsers@dropshipping-product-listing-for-dsers`
- **Claude apps**: remove the plugin under Customize → Plugins and disconnect DSers under Customize → Connectors.

## Support

- DSers account, plan, and DSers MCP questions: [DSers Help Center](https://help.dsers.com/) or support@dserspro.com
- Plugin issues: [GitHub Issues](https://github.com/lofder/dropshipping-product-listing-for-dsers/issues)

## License

[MIT](LICENSE)
