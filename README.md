# GAJA (가자) - Korea Travel & Measured Visits MCP Server

[![MCP Registry](https://img.shields.io/badge/MCP-Registry-blue.svg)](https://registry.modelcontextprotocol.io/v0/servers?search=io.github.rlrdus-qq/gaja-mcp)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)
[![Status: Live](https://img.shields.io/badge/Status-Live%20Remote%20MCP-emerald.svg)](https://gaja.mocean.kr/mcp)

GAJA is a production remote Model Context Protocol (MCP) server providing **verified travel destinations and optimized itineraries** across 264 administrative districts in South Korea, powered by official Korea Tourism Organization measured visit big data.

---

## Key Features

- **Real-World Measured Big Data**: Uses non-resident person-day visit statistics from the Korea Tourism Organization (`공공데이터포털 15101972`) and movement-based affinity (`TarRlteTar`), not ads or paid rankings.
- **Nationwide Regional Coverage**: 264 cities, counties, and districts (`시군구`) across South Korea (not limited to Seoul).
- **Multi-day Course Generator**: Generates 1-day to 8-day structured itineraries with morning/lunch/afternoon/dinner/lodging schedules and Korea Meteorological Administration forecasts.
- **Foreign Visitor Surge Detection**: Identifies Korean districts experiencing a rapid surge in inbound foreign visitors.
- **Production-Ready & Lightweight**: Deployed over Streamable-HTTP (`stateless_http=True`, `json_response=True`), with payload optimization under 16KB for compatibility across MCP clients (Claude, Cursor, Kakao PlayMCP).

---

## Live Remote MCP Endpoints

| Resource | URL | Description |
|---|---|---|
| **MCP Live Endpoint** | `https://gaja.mocean.kr/mcp` | Streamable-HTTP / JSON-RPC Transport (no auth required) |
| **RFC Standard Discovery** | `https://gaja.mocean.kr/.well-known/mcp.json` | Discovery manifest |
| **Server Metadata** | `https://gaja.mocean.kr/.well-known/mcp-server.json` | Schema & version descriptor |
| **AI Context Index** | `https://gaja.mocean.kr/llms.txt` | Context for LLMs & AI search engines |

---

## Provided Tools

All tools are read-only (`readOnlyHint: true`, no authentication required).

### 1. `gaja_recommend_trending_places`
- **Description**: Recommends Korean districts where measured visits are rising nationwide.
- **Parameters**:
  - `region` (string, optional): Filter by province or district name.
  - `limit` (integer, optional): Maximum number of destinations to return.
  - `lang` (string, optional): Response language (`ko`, `en`, `ja`, `zh`).

### 2. `gaja_recommend_places`
- **Description**: Generates an optimized, day-by-day travel itinerary with measured top attractions, restaurants, lodgings, and weather for a Korean district.
- **Parameters**:
  - `region` (string, **required**): District name or 5-digit region code (e.g., `인제군`, `강릉시`, `제주시`).
  - `days` (integer, optional): Trip duration in days (1 to 8, default: 2).
  - `lang` (string, optional): Response language (`ko`, `en`, `ja`, `zh`).

### 3. `gaja_get_foreign_surge`
- **Description**: Returns Korean districts experiencing a rapid surge in inbound foreign visitors compared to the baseline period.
- **Parameters**:
  - `limit` (integer, optional): Number of surging districts to return.
  - `sort` (string, optional): Sort criterion.
  - `lang` (string, optional): Response language (`ko`, `en`, `ja`, `zh`).

### 4. `gaja_get_data_freshness`
- **Description**: Returns the statistical baseline date (`data_through`), aggregation window (`covers`/`compares`), sample size (`sample_regions`), and data provenance.
- **Parameters**:
  - `lang` (string, optional): Response language (`ko`, `en`, `ja`, `zh`).

---

## Client Configuration

### Claude Desktop / Remote HTTP MCP Clients

```json
{
  "mcpServers": {
    "gaja": {
      "url": "https://gaja.mocean.kr/mcp"
    }
  }
}
```

### Cursor / Windsurf

Add a new MCP server in settings:
- **Type**: `streamable-http` (or `http`)
- **URL**: `https://gaja.mocean.kr/mcp`

### Kakao PlayMCP

GAJA is registered on Kakao PlayMCP (`gaja` identifier) with zero-authentication remote access:
- **Endpoint**: `https://gaja.mocean.kr/mcp`

---

## Data Reliability & Provenance

Every recommendation returned by GAJA includes a `provenance` block citing official public datasets (KOGL Type 1):
- **Korea Tourism Organization Big Data Regional Visitor Statistics** (`공공데이터포털 15101972` — non-resident person-days)
- **Korea Tourism Organization TourAPI 4.0** (place names, coordinates, categories)
- **Korea Tourism Organization Related Tourism Spots (`TarRlteTar`)** (actual movement-based affinity)
- **Korea Meteorological Administration** (short/mid-term weather forecast)

---

## License

This MCP server metadata and client integration specifications are licensed under the [MIT License](LICENSE).
Underlying public data sources comply with Korea Open Government License Type 1 (KOGL Type 1).
