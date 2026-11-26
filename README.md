# Vaper Club Agent

Official AI Agent integration resources for [Vaper Club](https://vaper.club), providing MCP connectivity, Agent Skills, and public API documentation for **vape search**, **vape price compare**, and structured vape product, brand, model, shop, and review data.

Vaper Club helps AI agents and developers search vape products across online retailers, compare prices and stock for the same standardized model across shops, and explore vape brands, stores, reviews, and industry news.

## What is Vaper Club?

[Vaper Club](https://vaper.club) is a **vape search** and **vape price compare** platform focused on the global vaping industry.

Key capabilities and structured data include:

- **Vape Search** – Search vape products and shop offers by keyword, brand, model, category, country, or shop, with price, stock status, variants, and ratings.
- **Vape Price Compare** – Compare prices, variants, and stock availability of the same standardized vape model across different online retailers, sorted cheapest first.
- **Products & Models** – Normalized product model identification, specifications, categories, descriptions, and images.
- **Brands & Stores** – Brand profiles, official websites, product portfolios, and retailer information.
- **Reviews & Industry Posts** – User review summaries, latest reviews, news, and guides.

## Integration Options

### 1. MCP Server

Connect AI agents and MCP-compatible applications directly to Vaper Club.

| Property | Value |
|---|---|
| Service | Vaper Club MCP |
| Endpoint | `https://api.vaper.club/mcp` |
| Protocol | Model Context Protocol (MCP) |
| Transport | Streamable HTTP |
| Authentication | None (rate limited per IP) |
| Documentation | [MCP Documentation](https://vaper.club/developers/mcp.md) · [mcp/README.md](mcp/README.md) |

The server exposes read-only tools: `get_latest_posts`, `search_posts`, `search_brands`, `get_brand_details`, `search_shops`, `get_shop_details`, `search_products`, `compare_products` and `get_product_reviews`, plus reference resources under `vaper://site/*`.

A local STDIO adapter is also available as the npm package `vaper-club-mcp` (`npx -y vaper-club-mcp`); see [mcp-server/README.md](mcp-server/README.md).

### 2. Public API

Developers can integrate Vaper Club data into their own applications using the public API.

| Property | Value |
|---|---|
| API Base URL | `https://api.vaper.club/public-api/v1` |
| Documentation | [Public API Documentation](https://vaper.club/developers/api.md) · [docs/api.md](docs/api.md) |
| Format | JSON |
| Protocol | HTTPS |
| Authentication | None (rate limited per IP) |

Refer to the API documentation for endpoints, parameters, response schemas and error codes.

### 3. Agent Skills

This repository provides reusable Agent Skills to help AI agents understand Vaper Club's data structure and use its services correctly.

Skills are designed to work with compatible AI agent environments and can be extended independently. They are also published for discovery at `https://vaper.club/.well-known/agent-skills/index.json`.

## Available Skills

| Skill | Description |
|---|---|
| `vaper-club-product-research` | **Vape search** and **vape price compare**: find vape products, identify models, check prices and stock across shops, and compare offers of the same model. |
| `vaper-club-discovery` | Search vape industry posts (news, reviews, guides), brands and retail shops. |
| `vaper-club-brand-research` | Build a vape brand profile: background, website, company, aliases, categories and models. |
| `vaper-club-product-reviews` | Search and summarize user reviews, ratings, and common praise and complaints of a vape product. |

See [skills/index.json](skills/index.json) and the `skills/` directory for individual skill instructions.

## Getting Started

### Connect through MCP

Add the following MCP server configuration to an MCP-compatible client:

```json
{
  "mcpServers": {
    "vaper-club": {
      "url": "https://api.vaper.club/mcp"
    }
  }
}
```

No authentication is required.

### Use Agent Skills

Clone this repository:

```bash
git clone https://github.com/VaperClub/vaper-club-agent.git
```

Copy the required directories from `skills/` (for example `skills/vaper-club-product-research`) into the skill directory supported by your AI agent. The skills call the MCP server above, so connect it first.

### Use the Public API

```bash
# Vape search
curl "https://api.vaper.club/public-api/v1/products/search?q=disposable&pageSize=5"

# Vape price compare across shops (cheapest first)
curl "https://api.vaper.club/public-api/v1/products/compare?q=caliburn+g3&limit=5"
```

See [docs/api.md](docs/api.md) for all endpoints.

## Use Cases

Vaper Club integrations can help developers and AI agents with:

- **Vape search** across online vape shops with brand, model, category, country, and shop filters.
- **Vape price compare** to find the lowest prices and check stock of the same standardized model across retailers.
- Summarizing product ratings and the newest user reviews.
- Searching vape brands and retail shops, and reading their profiles.
- Reading the latest vape industry posts and searching articles.
- Building applications that consume structured vaping industry data.

Actual capabilities and data availability depend on the API and MCP tools currently exposed by Vaper Club. Vaper Club is intended for adults only and provides no guidance on circumventing age verification or legal restrictions.

## Documentation

- Website: https://vaper.club
- Public API: https://api.vaper.club/public-api/v1 ([docs/api.md](docs/api.md))
- MCP Server: https://api.vaper.club/mcp ([mcp/README.md](mcp/README.md))
- Skills index: https://vaper.club/.well-known/agent-skills/index.json
- GitHub Repository: https://github.com/VaperClub/vaper-club-agent

## Contributing

Contributions, suggestions, and improvements are welcome.

You can contribute by:

- Improving Agent Skills and documentation.
- Adding integration examples.
- Reporting incorrect instructions or technical issues.
- Suggesting additional AI agent use cases.

Please open an issue or submit a pull request.

## License

The source files, code examples, and original Agent Skills in this repository are licensed under the [MIT License](LICENSE).

This license does not grant rights to Vaper Club trademarks, third-party trademarks, product images, or data accessed through Vaper Club services.

Use of Vaper Club APIs and data is subject to the applicable Vaper Club terms and policies.

---

**Vaper Club**  
Website: https://vaper.club
