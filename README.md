# NERD.aero Data MCP server

Remote MCP server for real aviation data from [NERD.aero](https://data.nerd.aero/): decoded worldwide NOTAMs, airports and runways, Flight Information Regions, METAR/TAF and forecasts, and flight-time estimates.

- **Endpoint:** `https://data.nerd.aero/mcp` (Streamable HTTP)
- **Sign-in:** OAuth 2.1 "Sign in with NERD.aero" (PKCE S256, Client ID Metadata Documents and Dynamic Client Registration), or an API key sent as `Authorization: Bearer <API key>` or `X-API-Key`
- **Documentation:** https://data.nerd.aero/docs/mcp
- **Plans:** https://data.nerd.aero/pricing
- **Support:** https://data.nerd.aero/support (hello@nerd.aero)
- **Privacy:** https://data.nerd.aero/legal/privacy
- **Terms:** https://data.nerd.aero/legal/terms

> Not for operational use; always check official NOTAMs, weather and charts before flight. NERD.aero Data is not an official aeronautical information source.

This repository holds documentation and the registry metadata (`server.json`) for the hosted server. The server itself runs at the endpoint above; there is nothing to install.

## What the tools do

- **NOTAMs:** list NOTAMs at an airport or in a FIR, search by number or text, read one NOTAM, explain it field by field, see today's changes, and get an airport briefing.
- **Airports and FIRs:** search airports, get airport details (including FAA facility data for US airports), resolve an airport from free text, find the FIRs at a point, get one FIR.
- **Weather:** decoded METAR and TAF with runway winds, airport forecasts, SIGMETs, G-AIRMETs, pilot reports, winds and temperature aloft, turbulence, icing, contrails, jet streams, route profiles, and weather data freshness.
- **Flight times:** estimated block and airborne times between two airports for several aircraft types, with ETOPS planning aids.
- **Also:** foreign-state airspace warnings, GNSS interference risk, and US Part 135 charter fleet information.

All tools are read-only. The full list with arguments and example calls is at https://data.nerd.aero/docs/mcp.

## Connect

**Claude Code**

```bash
claude mcp add --transport http nerd-aero-data https://data.nerd.aero/mcp
```

**Clients with a JSON config (Cursor, VS Code, and others)**

```json
{
  "mcpServers": {
    "nerd-aero-data": {
      "url": "https://data.nerd.aero/mcp"
    }
  }
}
```

Then sign in with your NERD.aero account when the client asks. You can review and disconnect connected AI apps at https://data.nerd.aero/account/connected-apps/.

Client-specific setup steps are on https://data.nerd.aero/docs/mcp.

## Registry

The official MCP Registry name is `aero.nerd/data` (see `server.json`).

## Licence and terms

Use of the server is governed by the [Terms of Use](https://data.nerd.aero/legal/terms). Data sources and credits are listed at https://data.nerd.aero/legal/attributions.
