# Installing EdgarStack in Cline

EdgarStack is a remote MCP server for SEC EDGAR financial data. Nothing needs to be installed or built: it runs at `https://edgarstack.com/mcp`.

## 1. Get an API key

Ask the user for their EdgarStack API key (it starts with `efm_live_`). If they don't have one, they can get a free key at https://edgarstack.com/beta, or recover a lost key at https://edgarstack.com/key/resend. Never invent a key.

## 2. Add the server to Cline

Add this entry to `cline_mcp_settings.json`, inside `mcpServers`, replacing `YOUR_EDGARSTACK_API_KEY` with the user's key:

```json
{
  "mcpServers": {
    "edgarstack": {
      "type": "streamableHttp",
      "url": "https://edgarstack.com/mcp",
      "headers": {
        "X-API-Key": "YOUR_EDGARSTACK_API_KEY"
      },
      "disabled": false
    }
  }
}
```

Keep any servers that are already in the file.

## 3. Check it works

Call the `get_financials` tool with `{"ticker": "MSFT", "metrics": ["revenue"]}`. The reply lists Microsoft's annual revenue with the accession number and a sec.gov link for each year.

## Optional: prices

Price-based tools (`get_market_multiples`, `get_price_history`) use the user's own Tiingo key. To enable them, add the header `"X-Tiingo-Key": "<their Tiingo key>"`. Without it, those tools return SEC data with a note.

## Help

Docs: https://edgarstack.com/docs · Setup guides: https://edgarstack.com/setup
