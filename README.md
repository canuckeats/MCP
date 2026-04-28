# Canuckeats MCP

**Canadian food delivery for AI agents.** Browse menus and place real delivery orders from 17,000+ restaurants across 89 Canadian cities — entirely through the Model Context Protocol.

> **Endpoint:** `https://mcp.canuckeats.com/mcp`
> **Protocol:** [MCP 2025-11-05](https://modelcontextprotocol.io/specification/2025-11-05) — Streamable HTTP transport
> **Auth:** API key (Bearer token)

---

## What can agents do?

| Step | Tool | What it does |
|------|------|--------------|
| 1 | `list_cities` | See all 89 cities with coverage |
| 2 | `search_restaurants` | Browse restaurants by city, cuisine, or name |
| 3 | `get_menu` | Full menu with prices and modifier options |
| 4 | `validate_order` | Preview total before charging anything |
| 5 | `create_order` | Create order + Stripe PaymentIntent |
| 6 | `confirm_payment` | Charge the card and dispatch the order |
| 7 | `get_order_status` | Track live status, ETA, and tracking URL |

Orders are placed on **UberEats and DoorDash** via our own delivery accounts — the agent never touches those apps directly.

---

## Connecting

### 1. Get an API key

Email **hello@canuckeats.com** with your use case. Keys have scope-based permissions:

| Scope | Access |
|-------|--------|
| `catalog:read` | Browse cities, restaurants, menus |
| `orders:write` | Create and pay for orders |

### 2. Initialize a session

Every session starts with an `initialize` handshake followed by a `notifications/initialized` signal. The server returns a `MCP-Session-Id` header — include it on all subsequent requests.

```http
POST https://mcp.canuckeats.com/mcp
Authorization: Bearer YOUR_API_KEY
Content-Type: application/json
Accept: application/json, text/event-stream

{
  "jsonrpc": "2.0",
  "id": 1,
  "method": "initialize",
  "params": {
    "protocolVersion": "2024-11-05",
    "capabilities": {},
    "clientInfo": { "name": "my-agent", "version": "1.0" }
  }
}
```

Response includes your session ID in the header:
```
MCP-Session-Id: 5dab7d82-8896-40de-95c0-1402f4982ce8
```

Then confirm:
```http
POST https://mcp.canuckeats.com/mcp
Authorization: Bearer YOUR_API_KEY
MCP-Session-Id: 5dab7d82-8896-40de-95c0-1402f4982ce8
Content-Type: application/json
Accept: application/json, text/event-stream

{ "jsonrpc": "2.0", "method": "notifications/initialized" }
```

Now you're ready to call tools.

### 3. Call tools

```http
POST https://mcp.canuckeats.com/mcp
Authorization: Bearer YOUR_API_KEY
MCP-Session-Id: YOUR_SESSION_ID
Content-Type: application/json
Accept: application/json, text/event-stream

{
  "jsonrpc": "2.0",
  "id": 2,
  "method": "tools/call",
  "params": {
    "name": "list_cities",
    "arguments": {}
  }
}
```

All responses arrive as Server-Sent Events:
```
event: message
data: {"jsonrpc":"2.0","id":2,"result":{"content":[{"type":"text","text":"[{\"slug\":\"calgary-ab\",...}]"}]}}
```

Parse `result.content[0].text` as JSON to get the actual data.

---

## Rate Limits

| Action | Limit |
|--------|-------|
| General tools | 60 requests / minute |
| `create_order`, `confirm_payment` | 10 requests / minute |

Limits are per API key. Headers `X-RateLimit-Limit` and `X-RateLimit-Remaining` are included on every response.

---

## Tools Reference

See [docs/tools.md](docs/tools.md) for full schemas and return types.

Quick summary:

- **`list_cities`** — No params. Returns array of `{slug, name, region, country, restaurant_count, open_count}`.
- **`search_restaurants`** — `city_slug` required. Optional: `query`, `cuisine`, `price_range`, `limit`, `offset`. Returns paginated restaurant list.
- **`get_restaurant`** — `restaurant_id` (int). Returns full restaurant details including hours.
- **`get_menu`** — `restaurant_id` (int). Returns sections → items with `source_id`, prices, and modifier groups.
- **`validate_order`** — `restaurant_id`, `items[]`. Returns price breakdown with no side effects.
- **`create_order`** — Full order details + customer + address. Returns `order_id` and `stripe_payment_intent_id`.
- **`confirm_payment`** — `order_id`, `stripe_payment_intent_id`, `stripe_payment_method_id`. Captures payment and dispatches order.
- **`get_order_status`** — `order_id`. Returns live status, tracking URL, and ETA.

---

## End-to-End Example

See [docs/examples/order-flow.md](docs/examples/order-flow.md) for a complete narrated walkthrough of browsing, ordering, and tracking a delivery.

---

## Important Notes for Agents

- **`source_id`** — Each menu item has a `source_id` field. This is the platform-native identifier (UberEats/DoorDash item ID). You do **not** need to use it directly — it's used internally when the order is forwarded.
- **Payment methods** — `confirm_payment` accepts a Stripe `pm_*` payment method ID. The agent's operator is responsible for providing a valid, attached payment method.
- **Delivery addresses** — Canadian addresses only. Province must be a two-letter code (`AB`, `BC`, `ON`, etc.).
- **Order dispatch** — After `confirm_payment` succeeds, orders are automatically forwarded to the delivery platform. Typically placed within 2–5 minutes of confirmation.
- **Scheduled orders** — Pass `scheduled_for` (ISO 8601) to `create_order` to schedule delivery more than 15 minutes in the future.

---

## Support

- **Docs issues / questions:** Open an issue in this repo
- **API key requests:** hello@canuckeats.com
- **Order issues:** hello@canuckeats.com with your `order_id`
