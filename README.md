<img src="logo-400.png" alt="DiamondPaintingWinkel.nl shop advisor logo" width="96" height="96">

# DiamondPaintingWinkel.nl shop advisor MCP server

**Search diamond painting kits, get size and price advice for your own photo, shop info. No login.**

Remote MCP server: `https://mcp.diamondpaintingwinkel.nl/mcp` (Streamable HTTP) · Website: [diamondpaintingwinkel.nl](https://diamondpaintingwinkel.nl/)

## What it does

The shop advisor of DiamondPaintingWinkel.nl lets an AI assistant search the live catalogue of diamond painting kits, advise on canvas size and price for a kit made from your own photo based on its resolution and aspect ratio, and return the shop's current delivery, returns, FAQ and contact information. Prices come live from the shop.

Read-only and without login. It cannot look up or change orders; ordering happens on diamondpaintingwinkel.nl.

## Connect

- **Server URL:** `https://mcp.diamondpaintingwinkel.nl/mcp`
- **Transport:** Streamable HTTP
- **Authentication:** No authentication. Public, read-only endpoint.

**Claude (claude.ai, Desktop):** Settings → Connectors → Add custom connector → paste the server URL.

**Claude Code:**

```bash
claude mcp add --transport http diamondpaintingwinkel https://mcp.diamondpaintingwinkel.nl/mcp
```

**Cursor, VS Code, Cline, Windsurf and other clients** (`mcp.json` / `cline_mcp_settings.json`):

```json
{
  "mcpServers": {
    "diamondpaintingwinkel": {
      "type": "http",
      "url": "https://mcp.diamondpaintingwinkel.nl/mcp"
    }
  }
}
```

Cline uses `"type": "streamableHttp"`; see [llms-install.md](llms-install.md).

## Tools

| Tool | What it does |
|---|---|
| `search_products` | Search kits by theme, size or price; live prices and links. |
| `photo_size_advice` | Size and price advice for a custom kit from a photo's resolution. |
| `shop_info` | Delivery, returns, FAQ and contact text. |

## Example prompts

- Find a diamond painting with cats, square drills.
- Which size works for a custom diamond painting of this 1200x1600 photo?
- What is the return policy?

## Links

- Website: https://diamondpaintingwinkel.nl/
- Documentation: https://diamondpaintingwinkel.nl/ai-assistent/
- Privacy policy: https://diamondpaintingwinkel.nl/privacy/
- Terms: https://diamondpaintingwinkel.nl/voorwaarden/

## Keywords

diamond painting kits, custom diamond painting from photo, diamond art, craft shop Netherlands.

Nederlands: diamond painting, diamond painting eigen foto, diamond painting kopen, diamond painting pakket, diamond painting winkel.

## More MCP servers by Samautomation

- [Scamchecker.nl](https://scamchecker.nl/): Check a suspicious email, SMS, WhatsApp message or link for scam signals (Netherlands, Belgium). ([listing](https://github.com/smrht/scamchecker-mcp))
- [Klussenbeheer](https://samdesk.nl/klussenbeheer/): Job management for Dutch service companies: jobs, customers, planning, quotes and invoices. ([listing](https://github.com/smrht/klussenbeheer-mcp))
- [Muziek maken met AI](https://muziekmakenmetai.nl/): Make an original song from a prompt or your own lyrics. Two versions per song, MP3 download. ([listing](https://github.com/smrht/muziekmakenmetai-mcp))
- [Beheer je WP](https://beheerjewp.nl/): Manage a WordPress site from your AI assistant: read, search, propose edits, Search Console data. ([listing](https://github.com/beheerjewp/beheerjewp-mcp))
- [UlazAI Media](https://ulazai.com/): Create private AI images with your UlazAI account: pick a model, confirm, generate, download. ([listing](https://github.com/ulazai/ulazai-mcp))
- [Backlinkswinkel](https://backlinkswinkel.nl/): Search Dutch websites for backlinks, check metrics and prices, order after confirmation, track. ([listing](https://github.com/backlinkswinkel/backlinkswinkel-mcp))
- [Backlinksbeheer](https://backlinksbeheer.nl/): Read your stored backlinks, link checks and lost-link alerts per domain. Read-only. ([listing](https://github.com/smrht/backlinksbeheer-mcp))
- [Samautomation Video](https://samautomation.work/): Render an MP4 from your own images, clips, voice-over and timed captions. JSON to video. ([listing](https://github.com/smrht/samautomation-video-mcp))
- [PDF Samenvoegen](https://pdfsamenvoegen.nl/): Merge your own PDFs in a confirmed order and get one downloadable PDF. ([listing](https://github.com/smrht/pdfsamenvoegen-mcp))
- [Diamond Painting Converter](https://diamondpaintingconverter.com/): Find your purchased diamond painting patterns and download the PDF with DMC colour legend. ([listing](https://github.com/smrht/diamondpaintingconverter-mcp))
- [Nummerschilderen.com shop advisor](https://nummerschilderen.com/): Search paint-by-number kits, get size and price advice for your own photo, shop info. No login. ([listing](https://github.com/smrht/nummerschilderen-mcp))
- [AI Rechtshulp](https://ai-rechtshulp.nl/): Search Dutch and EU case law with ECLI sources and verify quotes against the judgment. ([listing](https://github.com/smrht/ai-rechtshulp-mcp))
- [SamDesk Support](https://samdesk.nl/support/plugin/): Read your SamDesk support inbox, find customer agreements and draft replies. Read-only. ([listing](https://github.com/smrht/samdesk-support-mcp))
- [Vignettenoostenrijk.nl](https://vignettenoostenrijk.nl/): Vignettes, tolls and Crit'Air for European road trips, answers in Dutch, live prices. No login. ([listing](https://github.com/smrht/vignettenoostenrijk-mcp))
- [VignettaOnline.it](https://vignettaonline.it/): Vignettes, tolls and Crit'Air for European road trips, answers in Italian, live prices. No login. ([listing](https://github.com/smrht/vignettaonline-mcp))
- [Vignette-Europe.fr](https://vignette-europe.fr/): Vignettes, tolls and Crit'Air for European road trips, answers in French, live prices. No login. ([listing](https://github.com/smrht/vignette-europe-mcp))

## Publisher

Samautomation, Wognum, the Netherlands · https://samautomation.work

This repository holds the public listing (README, `server.json`, install notes). The server itself is hosted by the publisher; there is nothing to install or build.
