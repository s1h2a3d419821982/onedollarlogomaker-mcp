# One Dollar Logo Maker – MCP Server

[![One Dollar Logo Maker MCP connector](https://glama.ai/mcp/connectors/com.onedollarlogomaker/one-dollar-logo-maker/badges/score.svg)](https://glama.ai/mcp/connectors/com.onedollarlogomaker/one-dollar-logo-maker)

Search 50,000+ professional logo templates and preview them with your business name, inside Claude or any MCP client. Download for $1.99.

One Dollar Logo Maker brings a library of 50,000+ designer-made logo templates into your AI assistant. Describe your business and the assistant searches templates by industry or keyword, then shows a preview with your business name, slogan and colours. When you like one, open it on [onedollarlogomaker.com](https://onedollarlogomaker.com) to edit fonts and layout for free and download high-resolution SVG, PDF and JPG files for $1.99. Great for small businesses, startups, freelancers and online sellers who need a professional logo fast without agency prices.

- **Website:** https://onedollarlogomaker.com
- **Server URL (remote):** `https://onedollarlogomaker.com/mcp`
- **Transport:** Streamable HTTP
- **Authentication:** none (no account or API key needed)
- **Claude:** available as a Community connector in the Claude connectors directory
- **Glama:** [listing and score](https://glama.ai/mcp/connectors/com.onedollarlogomaker/one-dollar-logo-maker)

## Tools

All tools are read-only.

| Tool | What it does |
| --- | --- |
| `search_logos` | Search 50,000+ editable logo templates by business type, industry, style or symbol (e.g. "coffee shop", "real estate", "lion", "minimal tech"). Shows a gallery of matching templates. |
| `list_logo_categories` | List the 60+ logo categories (industries) with how many templates each has. |
| `customize_logo` | Preview one template with your business name, optional slogan and colour scheme, with a link to open it in the editor to finish and download. |
| `get_logo_svg` | Helper used by the interactive preview: returns a template's SVG artwork. |

In clients that support MCP Apps (interactive UI), search results and previews are shown as a visual gallery.

## Connect

**Claude:** add "One Dollar Logo Maker" from the connectors directory, or add a custom connector with the URL `https://onedollarlogomaker.com/mcp`.

**Any MCP client** that supports remote servers:

```json
{
  "mcpServers": {
    "onedollarlogomaker": {
      "type": "http",
      "url": "https://onedollarlogomaker.com/mcp"
    }
  }
}
```

**Clients that only support local (stdio) servers** can use [`mcp-remote`](https://www.npmjs.com/package/mcp-remote):

```json
{
  "mcpServers": {
    "onedollarlogomaker": {
      "command": "npx",
      "args": ["-y", "mcp-remote", "https://onedollarlogomaker.com/mcp"]
    }
  }
}
```

## Example prompts

- "Find me a logo for my bakery called Sweet Crumbs."
- "Show me minimal logo templates for a real estate agency."
- "Preview that logo with the name Summit Roofing and the slogan Repairs & Replacements."
- "What logo categories do you have for fitness businesses?"

## Pricing

Searching and previewing in your assistant is free. Editing on the website is free; downloading a finished logo (SVG, PDF, JPG) costs $1.99.

## About

Made by Shadman Karim, Founder & CEO of [OneDollarLogoMaker.com](https://onedollarlogomaker.com) (Mardan, Pakistan).
Contact: support@onedollarlogomaker.com

This repository contains documentation only; the server is hosted at the URL above.
