# Tool Catalog Repository

This repository serves as a static asset repository for a tool catalog, designed to be consumed as a CDN via jsDelivr from Webflow.

## Purpose

- Hosts tool data in JSON format and logos as images.
- Completely static, no dependencies.
- Tool logos follow the convention: `logos/<tool_slug>.png`
- The single source of truth is `data/tools.json`

## Usage

Access via jsDelivr:

- Data: https://cdn.jsdelivr.net/gh/<org>/tool-catalog@v1/data/tools.json
- Logos: https://cdn.jsdelivr.net/gh/<org>/tool-catalog@v1/logos/<tool_slug>.png
