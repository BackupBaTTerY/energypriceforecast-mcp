# Energy Price Forecast EU – MCP server

[![Energy Price Forecast EU MCP connector](https://glama.ai/mcp/connectors/eu.energypriceforecast/electricity-price-forecast/badges/score.svg)](https://glama.ai/mcp/connectors/eu.energypriceforecast/electricity-price-forecast)

A remote [Model Context Protocol](https://modelcontextprotocol.io) server that gives AI assistants
(Claude, ChatGPT, Cursor, VS Code, Claude Code and any other MCP client) electricity price and
grid CO2 forecasts for **37 European bidding zones**.

Ask your assistant *"I need 30 kWh for my car. Should I charge tonight or wait until tomorrow night?"*
and it answers with real numbers: published day-ahead prices where they are licensed, our forecast
for the hours nobody has published yet, and the measured accuracy of that forecast.

```
https://api.energypriceforecast.eu/mcp
```

- Streamable HTTP, stateless, no account and no sign-in
- Free for private use: price forecast up to **48 hours**, CO2 up to **120 hours**
- With a [Private Pro](https://energypriceforecast.eu/en/private-pro/) key: price forecast up to **120 hours**
- Every value is labelled as published price (`day_ahead`) or `forecast`
- Listed in the official MCP Registry as `eu.energypriceforecast/electricity-price-forecast`

The server is hosted by Energy Price Forecast EU; there is nothing to install. This repository holds
the documentation and the registry entry ([`server.json`](server.json)).

## Set it up

**Claude (claude.ai and the desktop app):** Settings → Connectors → add a custom connector with the
address above. No authentication.

**ChatGPT:** open [chatgpt.com/plugins](https://chatgpt.com/plugins), select the plus button and
**Add custom MCP server**. Enter a name, the address above under Connection and no authentication,
confirm the warning and select **Create as a plugin**. In a new chat, type `@` and pick the plugin.
Whether you can add your own servers depends on your ChatGPT account and workspace settings.

**Claude Code:**

```bash
claude mcp add --transport http energypriceforecast https://api.energypriceforecast.eu/mcp
```

**Cursor, VS Code and other clients** (`mcp.json`):

```json
{
  "servers": {
    "energypriceforecast": {
      "type": "http",
      "url": "https://api.energypriceforecast.eu/mcp"
    }
  }
}
```

Menu names in the assistants change from time to time; the current steps are at [energypriceforecast.eu/en/mcp-server](https://energypriceforecast.eu/en/mcp-server/)
([Deutsch](https://energypriceforecast.eu/de/mcp-server/)).

### 120 hours with a Private Pro key

Send the key as a header on the connection, never inside a chat message:

```bash
claude mcp add --transport http energypriceforecast https://api.energypriceforecast.eu/mcp \
  --header "Authorization: Bearer YOUR_KEY"
```

`X-API-Key: YOUR_KEY` works as well. Clients that let you set headers (Claude Code, Cursor, VS Code)
support this; the custom connectors in claude.ai and ChatGPT currently use the free horizon.

## Tools

| Tool | What it returns |
| --- | --- |
| `list_zones` | The 37 zones with currency, whether published day-ahead prices are passed on (otherwise forecast only, for licence reasons) and CO2 availability. |
| `get_price_forecast` | Hourly or quarter-hourly prices, each marked `day_ahead` or `forecast`, with a hint where a price spike is possible. |
| `find_cheapest_window` | The cheapest block of N hours in the coming hours or before a deadline, plus the greenest and a combined price/CO2 block and the 30-day hit rate of this pick. With `energy_kwh` it adds the cost and the saving against charging straight away. |
| `compare_charging_days` | Charge now or wait? Compares the cheapest window of the next 24 hours with the following days and only advises waiting when the gap is larger than the measured forecast error. Also returns how often waiting a day actually paid off over the last 30 days. |
| `get_co2_forecast` | Grid CO2 intensity (gCO2e/kWh, consumption-based, life-cycle factors) hour by hour, up to 120 hours. |
| `get_forecast_quality` | How accurate the forecast for a zone was over the last 30 days, measured against the prices published afterwards. |

All tools are read-only.

Zones: DE, NL, BE, FR, AT, CH, CZ, PL, SK, HU, SI, HR, RO, BG, GR, ES, PT, FI, GB, DK1, DK2,
NO1–NO5, SE1–SE4 and the Italian zones ITN, IT_CNOR, IT_CSUD, IT_SUD, IT_CALA, IT_SICI, IT_SARD.

## Example questions

- "I need to charge 4 hours before 7 am tomorrow. When is it cheapest in Germany?"
- "When is the power in France greenest tomorrow?"
- "Is tomorrow or the day after cheaper for running the heat pump in SE3?"
- "How reliable is the forecast for NO2?"

## What the numbers mean

- Prices are wholesale base prices without grid fees, taxes or VAT, in the market currency per kWh.
  A cheap hour only saves money with a dynamic (hourly) electricity contract.
- Forecast hours can still change; published day-ahead hours are fixed.
- Forecast accuracy is measured openly for every zone, including where it is weak:
  [energypriceforecast.eu/en/forecast-quality](https://energypriceforecast.eu/en/forecast-quality/).

## Rules and limits

- Free use is private and non-commercial, also through an AI assistant. The assistant may repeat the
  values with the source "Energy Price Forecast EU (energypriceforecast.eu)".
- Published day-ahead prices come from licensed sources such as "Bundesnetzagentur | SMARD.de (CC BY 4.0)",
  OMIE or Energinet. Every price answer names them in `data_sources.published_prices`, and the server
  instructions ask the assistant to cite them.
- Building the server into your own products or assistants for others needs a separate agreement:
  [API for business](https://energypriceforecast.eu/en/api-for-business/).
- Without a key, requests are limited per minute and address. ChatGPT calls connectors for all of its
  users from the address ranges OpenAI publishes ([chatgpt-connectors.json](https://openai.com/chatgpt-connectors.json)),
  so those ranges get a higher limit. A key counts against its 500 calls per day.
- Full terms (German): [API-Nutzungsbedingungen](https://energypriceforecast.eu/de/api-nutzungsbedingungen/).
  Data sources and their licences: [energypriceforecast.eu/data-sources/en](https://energypriceforecast.eu/data-sources/en/).

The same data is available as a plain REST API ([OpenAPI](https://energypriceforecast.eu/openapi/integration-api.json)),
in the [Home Assistant integration](https://github.com/BackupBaTTerY/energypriceforecast-home-assistant) and
the [ioBroker adapter](https://github.com/BackupBaTTerY/ioBroker.energypriceforecast).

## Protocol details

- Transport: Streamable HTTP, JSON responses, no SSE stream, no session (`POST` only; a plain `GET`
  returns a short description).
- Protocol versions: 2025-11-25, 2025-06-18, 2025-03-26.
- Tool results carry `structuredContent` plus a text copy.

## Support

Questions, wrong values or a tool that does not answer: open an issue in this repository's
[issue tracker](../../issues) or write to contact@energypriceforecast.eu. Please include the zone, the
time of the question and, if possible, what the assistant answered.

The server receives only the tool arguments (zone, hours, window length), never the chat itself. Its
log keeps the time, the method and the tool name per request; the caller's address is held in memory
for one minute for the request limit. Details: [privacy policy](https://energypriceforecast.eu/legal/en/#privacy).

The documentation in this repository is MIT licensed. The forecast data is subject to the terms above.
