# Quick Start

Get from zero to a live tool call in under 5 minutes.

---

## Step 1 — Get an API Key

Registration is free and instant. No email confirmation required.

```bash
curl -X POST https://mcp.canuckeats.com/register \
  -H "Content-Type: application/json" \
  -d '{
    "agent_name": "MyFoodAgent",
    "email": "you@yourproject.com",
    "description": "AI assistant that orders food for remote teams"
  }'
```

**Response:**
```json
{
  "api_key": "your-api-key-shown-once",
  "key_id": "uuid",
  "scopes": ["catalog:read", "orders:write"],
  "mcp_endpoint": "https://mcp.canuckeats.com/mcp"
}
```

**Save the `api_key` immediately — it is shown only once.**

If you lose it, register again with a different email address. Limits: 5 registrations per IP per 24 hours, one key per email.

---

## Step 2 — Connect to the MCP Endpoint

The server is at `https://mcp.canuckeats.com/mcp` and speaks [MCP 2024-11-05](https://modelcontextprotocol.io/specification/2025-11-05) Streamable HTTP transport.

### Python

```python
import asyncio, json
from mcp import ClientSession
from mcp.client.streamable_http import streamablehttp_client

async def main():
    api_key = "YOUR_API_KEY"
    
    async with streamablehttp_client(
        "https://mcp.canuckeats.com/mcp",
        headers={"Authorization": f"Bearer {api_key}"}
    ) as (read, write, _):
        async with ClientSession(read, write) as session:
            await session.initialize()
            
            # List all cities
            result = await session.call_tool("list_cities", {})
            cities = json.loads(result.content[0].text)
            print(f"Found {len(cities)} cities")
            
            # Search restaurants in Vancouver
            result = await session.call_tool("search_restaurants", {
                "city_slug": "vancouver-bc",
                "query": "sushi",
                "limit": 5
            })
            restaurants = json.loads(result.content[0].text)
            print(f"Found {restaurants['total']} sushi restaurants in Vancouver")

asyncio.run(main())
```

### TypeScript / Node.js

```typescript
import { Client } from "@modelcontextprotocol/sdk/client/index.js";
import { StreamableHTTPClientTransport } from "@modelcontextprotocol/sdk/client/streamableHttp.js";

const API_KEY = "YOUR_API_KEY";

const transport = new StreamableHTTPClientTransport(
  new URL("https://mcp.canuckeats.com/mcp"),
  { requestInit: { headers: { Authorization: `Bearer ${API_KEY}` } } }
);

const client = new Client({ name: "my-agent", version: "1.0.0" }, { capabilities: {} });
await client.connect(transport);

// List cities
const citiesResult = await client.callTool({ name: "list_cities", arguments: {} });
const cities = JSON.parse(citiesResult.content[0].text);
console.log(`${cities.length} cities available`);

// Get menu for a restaurant
const menuResult = await client.callTool({
  name: "get_menu",
  arguments: { restaurant_id: 2071 }
});
const menu = JSON.parse(menuResult.content[0].text);
console.log(`${menu.length} sections, ${menu.flatMap((s: any) => s.items).length} items`);
```

---

## Using Raw HTTP (curl)

If you want to understand the wire protocol or don't have an MCP library available:

```bash
API_KEY="YOUR_API_KEY"
BASE="https://mcp.canuckeats.com/mcp"

# Step 1: Initialize session
INIT_RESP=$(curl -si -X POST "$BASE" \
  -H "Authorization: Bearer $API_KEY" \
  -H "Content-Type: application/json" \
  -H "Accept: application/json, text/event-stream" \
  -d '{"jsonrpc":"2.0","id":1,"method":"initialize","params":{"protocolVersion":"2024-11-05","capabilities":{},"clientInfo":{"name":"curl-test","version":"1.0"}}}')

SESSION_ID=$(echo "$INIT_RESP" | grep -i 'mcp-session-id' | awk '{print $2}' | tr -d '\r')
echo "Session: $SESSION_ID"

# Step 2: Confirm initialization
curl -s -X POST "$BASE" \
  -H "Authorization: Bearer $API_KEY" \
  -H "MCP-Session-Id: $SESSION_ID" \
  -H "Content-Type: application/json" \
  -H "Accept: application/json, text/event-stream" \
  -d '{"jsonrpc":"2.0","method":"notifications/initialized"}'

# Step 3: List cities
curl -s -X POST "$BASE" \
  -H "Authorization: Bearer $API_KEY" \
  -H "MCP-Session-Id: $SESSION_ID" \
  -H "Content-Type: application/json" \
  -H "Accept: application/json, text/event-stream" \
  -d '{"jsonrpc":"2.0","id":2,"method":"tools/call","params":{"name":"list_cities","arguments":{}}}' \
  | grep "^data:" | sed 's/^data: //' | python3 -c "
import json, sys
d = json.loads(sys.stdin.read())
cities = json.loads(d['result']['content'][0]['text'])
for c in cities[:5]:
    print(c['slug'], '-', c['name'], f\"({c['restaurant_count']} restaurants)\")
"
```

---

## Connecting Claude Desktop (or any MCP-compatible host)

Add to your MCP host configuration:

```json
{
  "mcpServers": {
    "canuckeats": {
      "type": "streamable-http",
      "url": "https://mcp.canuckeats.com/mcp",
      "headers": {
        "Authorization": "Bearer YOUR_API_KEY"
      }
    }
  }
}
```

Once connected, you can ask Claude (or any connected LLM):
> *"Order me a large pepperoni pizza from a pizza place in Calgary to 400 4 Ave SW, Calgary AB T2P 0J4."*

The agent will use the MCP tools to find the restaurant, browse the menu, validate the order, and complete the purchase.

---

## What's Next

- [Full tool reference with schemas](tools.md)
- [Complete order flow walkthrough](examples/order-flow.md)
