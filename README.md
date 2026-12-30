# TAIYAN Electronic Components & BOM Sourcing MCP Server

[![MCP](https://img.shields.io/badge/MCP-Streamable%20HTTP-blue)](https://sztaiyan.com/mcp)
[![Catalog](https://img.shields.io/badge/Catalog-540%2C000%2B%20SKUs-green)](https://sztaiyan.com/)

Public Model Context Protocol (MCP) server for **TAIYAN Electronics (Shenzhen & Hong Kong)** — search 540,000+ electronic components, power modules, industrial automation parts, and enterprise server hardware, inspect specifications, and submit single-part RFQs or multi-line BOMs directly from Claude, Cursor, Windsurf, VS Code, or any MCP-compatible AI agent.

- **Remote Endpoint (Streamable HTTP, stateless):** `https://sztaiyan.com/mcp`
- **Auth:** None required (public read & rate-limited RFQ intake)
- **Website:** https://sztaiyan.com/ · [Hot Offers](https://sztaiyan.com/special-offers/) · [Component Offers](https://sztaiyan.com/component-offers/)

---

## Available Tools

| Tool | Type | Description |
|---|---|---|
| `search_parts` | Read-only | Search TAIYAN's 540,000+ electronic component & industrial hardware catalogue by MPN, manufacturer, or keyword. |
| `get_part` | Read-only | Retrieve structured specs, manufacturer details, and reference links for a specific part number. |
| `submit_component_rfq` | Action | Submit a single-line RFQ (part number, quantity, contact details, idempotent UUID `request_id`) to TAIYAN sales for human quote review. |
| `submit_bom` | Action | Submit a 1–200 line BOM as a CSV sourcing request to TAIYAN sales (`sales@sztaiyan.com`). |

> **Note:** RFQ and BOM submissions are reviewed by human procurement engineers in Shenzhen/Hong Kong. Stock and pricing are confirmed by email reply.

---

## Quick Connect

### Cursor / Windsurf / Antigravity (`mcp_config.json` or `.cursor/mcp.json`)

```json
{
  "mcpServers": {
    "taiyan-component-sourcing": {
      "url": "https://sztaiyan.com/mcp"
    }
  }
}
```

### Claude Desktop (via `mcp-remote`)

```json
{
  "mcpServers": {
    "taiyan-component-sourcing": {
      "command": "npx",
      "args": ["-y", "mcp-remote", "https://sztaiyan.com/mcp"]
    }
  }
}
```

### VS Code (`.vscode/mcp.json`)

```json
{
  "servers": {
    "taiyan-component-sourcing": {
      "type": "http",
      "url": "https://sztaiyan.com/mcp"
    }
  }
}
```

---

## Example Prompts

- *"Search TAIYAN for `STM32L452CEU6` and show specs and manufacturer details."*
- *"Check if TAIYAN has `TDK-Lambda CC30-2412SFH-E` or `Vicor` DC-DC modules in their catalogue."*
- *"Prepare a 5-line BOM for these part numbers and quantities, then submit it to TAIYAN after I confirm."*

---

## Supported Categories

- **Semiconductors & ICs:** TI, ADI, STMicroelectronics, Infineon, NXP, Microchip, Micron, Samsung, Renesas, GigaDevice
- **Power Modules & Supplies:** Vicor, TDK-Lambda, MEAN WELL, Cosel, RECOM
- **Industrial Automation:** Siemens, Omron, Yokogawa, Schneider, Advantech
- **Enterprise Hardware:** NVIDIA RTX Workstation GPUs, Supermicro, Samsung/HPE DDR5 RDIMM, Enterprise NVMe/HDD, Broadcom MegaRAID/HBA

## Contact

- Website: https://sztaiyan.com/
- Sales & Procurement: `sales@sztaiyan.com`
- Cross-Reference Workbench (EU/UK): https://jurk.co.uk/cross-reference/
