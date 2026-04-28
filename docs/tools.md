# Tool Reference

All tools follow MCP JSON-RPC 2.0 protocol. Tool results are returned as `result.content[0].text` (a JSON string you must parse).

---

## `POST /register` — Get an API Key (Self-Service)

Before making any tool calls you need an API key. Registration is free, instant, and requires no email confirmation.

**Endpoint:** `POST https://mcp.canuckeats.com/register`  
**Auth required:** None

**Request body:**

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `agent_name` | string | Yes | Name of your agent or project (3–200 chars) |
| `email` | string | Yes | Your email — one key per address, disposable addresses rejected |
| `description` | string | Yes | What your agent does (10–500 chars) |
| `intended_use` | string | No | Optional additional context |

**Example request:**
```bash
curl -X POST https://mcp.canuckeats.com/register \
  -H "Content-Type: application/json" \
  -d '{
    "agent_name": "LunchBot",
    "email": "you@yourproject.com",
    "description": "Orders lunch for remote teams using AI"
  }'
```

**Response (201):**
```json
{
  "api_key": "your-api-key-shown-once",
  "key_id": "uuid",
  "scopes": ["catalog:read", "orders:write"],
  "medusa_customer_id": "cus_...",
  "mcp_endpoint": "https://mcp.canuckeats.com/mcp",
  "docs": "https://github.com/canuckeats/MCP",
  "message": "Registration successful. Keep your API key secure — it is shown only once and cannot be retrieved again."
}
```

**The API key is shown exactly once.** Save it immediately. If lost, register again with a different email address.

**Limits:**
- 5 registrations per IP per 24 hours
- 1 key per email address
- Disposable/temporary email addresses are rejected

**Error responses:**

| Status | Meaning |
|--------|---------|
| 400 | Validation failed — `details` array lists the specific errors |
| 429 | Rate limited (too many registrations from this IP, or email already registered) |
| 500 | Server error — contact hello@canuckeats.com |

---

## `list_cities`

List all Canadian cities with active restaurant coverage.

**Parameters:** none

**Returns:** `City[]`

```typescript
type City = {
  slug: string            // e.g. "calgary-ab"
  name: string            // e.g. "Calgary"
  region: string          // e.g. "Alberta"
  country: string         // "CA"
  restaurant_count: number
  open_count: number      // currently open (may be 0 if real-time status not cached)
}
```

**Example response:**
```json
[
  { "slug": "calgary-ab", "name": "Calgary", "region": "Alberta", "country": "CA", "restaurant_count": 413, "open_count": 0 },
  { "slug": "toronto-on", "name": "Toronto", "region": "Ontario", "country": "CA", "restaurant_count": 841, "open_count": 0 }
]
```

---

## `search_restaurants`

Search and filter restaurants within a city.

**Parameters:**

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `city_slug` | string | Yes | City slug from `list_cities` |
| `query` | string | No | Name search (case-insensitive) |
| `cuisine` | string | No | Cuisine tag filter (e.g. `"pizza"`, `"sushi"`, `"chinese"`) |
| `price_range` | string | No | `"$"` `"$$"` `"$$$"` `"$$$$"` |
| `include_closed` | boolean | No | Default `true` (open status not always current) |
| `limit` | integer | No | 1–50, default 20 |
| `offset` | integer | No | Default 0 |

**Returns:** `{ restaurants: Restaurant[], total: number }`

```typescript
type Restaurant = {
  id: number
  name: string
  slug: string
  source: "ubereats" | "doordash"
  city_slug: string
  city_name: string
  delivery_fee_cents: number | null
  delivery_time_min: number | null   // estimated delivery minutes (low)
  delivery_time_max: number | null   // estimated delivery minutes (high)
  is_open: boolean | null            // null = status not cached
  price_range: string | null         // "$" to "$$$$"
  cuisine_tags: string[] | null
  address: string | null
  rating: number | null
  rating_count: number | null
}
```

**Example:**
```json
{
  "restaurants": [
    {
      "id": 2071,
      "name": "McDonald's Stephens Ave Mall",
      "slug": "mcdonalds-stephens-ave-mall",
      "source": "ubereats",
      "city_slug": "calgary-ab",
      "city_name": "Calgary",
      "delivery_fee_cents": null,
      "delivery_time_min": 10,
      "delivery_time_max": 10,
      "is_open": null,
      "price_range": "$",
      "cuisine_tags": ["burgers", "fast food"],
      "address": "200 Stephen Ave Walk, Calgary, AB",
      "rating": 4.2,
      "rating_count": 1823
    }
  ],
  "total": 413
}
```

---

## `get_restaurant`

Get full details for a specific restaurant.

**Parameters:**

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `restaurant_id` | integer | Yes | From `search_restaurants` or `get_menu` |

**Returns:** `Restaurant` (same type as above, plus `hours_json` and `description`)

---

## `get_menu`

Get the complete menu for a restaurant, organized by section. **This is the call that provides `source_id` values needed for ordering.**

**Parameters:**

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `restaurant_id` | integer | Yes | From `search_restaurants` |

**Returns:** `MenuSection[]`

```typescript
type MenuSection = {
  id: number
  title: string
  sort_order: number
  items: MenuItem[]
}

type MenuItem = {
  id: number
  source_id: string          // Platform-native ID — used internally by create_order
  slug: string
  name: string
  description: string | null
  price_cents: number        // Base price in cents (e.g. 1299 = $12.99 CAD)
  is_available: boolean
  is_sold_out: boolean
  image_url: string | null
  dietary_tags: string[] | null    // e.g. ["vegetarian", "gluten-free"]
  modifier_groups: ModifierGroup[] | null
}

type ModifierGroup = {
  id: string
  name: string               // e.g. "Size", "Add-ons"
  min_selections: number
  max_selections: number
  options: ModifierOption[]
}

type ModifierOption = {
  id: string
  name: string               // e.g. "Large", "Extra cheese"
  price_delta_cents: number  // Additional cost (0 = free)
}
```

**Example (abbreviated):**
```json
[
  {
    "id": 441,
    "title": "Burgers",
    "sort_order": 1,
    "items": [
      {
        "id": 114954,
        "source_id": "cafb1e2d-8841-5a2d-b7f0-123456789abc",
        "slug": "mcdouble-mcvalue-meal",
        "name": "McDouble McValue Meal",
        "description": "Two all-beef patties with cheese",
        "price_cents": 680,
        "is_available": true,
        "is_sold_out": false,
        "dietary_tags": null,
        "modifier_groups": [
          {
            "id": "drink-size",
            "name": "Drink Size",
            "min_selections": 1,
            "max_selections": 1,
            "options": [
              { "id": "small", "name": "Small", "price_delta_cents": 0 },
              { "id": "medium", "name": "Medium", "price_delta_cents": 40 },
              { "id": "large", "name": "Large", "price_delta_cents": 80 }
            ]
          }
        ]
      }
    ]
  }
]
```

---

## `validate_order`

Preview order pricing with no side effects — no charge, no order created. Use this to confirm totals before committing.

**Parameters:**

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `restaurant_id` | integer | Yes | |
| `items` | `OrderItem[]` | Yes | 1–50 items |

```typescript
type OrderItem = {
  menu_item_id: number        // From get_menu item.id
  quantity: number            // 1–99
  modifiers?: Modifier[]
  special_instructions?: string
}

type Modifier = {
  name: string                // Modifier group name (e.g. "Size")
  choice: string              // Selected option name (e.g. "Large")
  price_delta_cents: number   // Price delta (from modifier_groups)
}
```

**Returns:**
```typescript
{
  restaurant: { id: number, name: string, city_slug: string }
  line_items: Array<{
    name: string
    quantity: number
    unit_price_cents: number
    line_total_cents: number
    modifiers: Modifier[]
  }>
  subtotal_cents: number
  delivery_fee_cents: number
  service_fee_cents: number           // ~5% of subtotal
  estimated_tax_cents: number         // Estimate — actual computed at create_order
  estimated_total_cents: number
  note: string
  warnings?: string[]                 // Items that were skipped
}
```

---

## `create_order`

Create an order and get back a Stripe PaymentIntent. **No charge occurs yet** — you must call `confirm_payment` to complete the purchase.

**Parameters:**

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `restaurant_id` | integer | Yes | |
| `items` | `OrderItem[]` | Yes | Same format as `validate_order` |
| `customer` | `Customer` | Yes | |
| `delivery_address` | `Address` | Yes | |
| `tip_cents` | integer | Yes | 0–10000 (tip in cents) |
| `dropoff_type` | string | No | `"LEAVE_AT_DOOR"` (default), `"MEET_AT_DOOR"`, `"MEET_OUTSIDE"`, `"MEET_IN_LOBBY"` |
| `fulfillment_mode` | string | No | `"delivery"` (default) or `"pickup"` |
| `scheduled_for` | string | No | ISO 8601 timestamp for future delivery |

```typescript
type Customer = {
  name: string    // Full name
  email: string   // For order confirmation email
  phone: string   // e.g. "+14035551234"
}

type Address = {
  line1: string
  line2?: string
  city: string
  province: string   // Two-letter code: "AB", "BC", "ON", "QC", etc.
  postal_code: string  // e.g. "T2P 1J9"
  notes?: string     // Buzzer code, unit number, etc.
}
```

**Returns:**
```typescript
{
  order_id: string                    // UUID — save this
  stripe_payment_intent_id: string    // "pi_..." — needed for confirm_payment
  client_secret: string               // Full PI client secret
  total_cents: number                 // Exact total charged
  subtotal_cents: number
  delivery_fee_cents: number
  service_fee_cents: number
  platform_fee_cents: number
  tip_cents: number
  tax_cents: number
  tax_breakdown: {
    gst_cents: number
    pst_cents?: number
    hst_cents?: number
    qst_cents?: number
  }
  next_step: string                   // Instructions for the agent
}
```

---

## `confirm_payment`

Confirm and capture the Stripe payment. This is the point of no return — the card is charged and the order is dispatched to the delivery platform.

**Parameters:**

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `order_id` | string (UUID) | Yes | From `create_order` |
| `stripe_payment_intent_id` | string | Yes | `pi_...` from `create_order` |
| `stripe_payment_method_id` | string | Yes | `pm_...` — a valid Stripe payment method |

**On success:**
```json
{
  "success": true,
  "order_id": "a1b2c3...",
  "charge_id": "ch_...",
  "status": "paid",
  "message": "Payment captured and order forwarded to the delivery platform. Use get_order_status to track progress."
}
```

**On failure:** Returns `isError: true` with details. The order is NOT charged if the tool returns an error.

---

## `get_order_status`

Get the live status of a placed order.

**Parameters:**

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `order_id` | string (UUID) | Yes | From `create_order` |

**Returns:**
```typescript
{
  id: string
  status: "pending" | "paid" | "forwarding" | "placed" | "delivering" | "delivered" | "failed" | "cancelled"
  payment_status: "pending" | "paid" | "failed" | "refunded"
  restaurant_name: string
  total_cents: number
  created_at: string          // ISO 8601
  fulfillment_mode: string
  scheduled_for: string | null
  ue_order_id: string | null         // UberEats / DoorDash internal order ID
  ue_tracking_url: string | null     // Live tracking link
  ue_eta_text: string | null         // e.g. "Arriving in 23 min"
  forwarding_attempts: number
  forwarding_error: string | null
}
```
