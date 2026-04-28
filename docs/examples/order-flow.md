# Example: Placing a Delivery Order

This walkthrough shows a complete session from city discovery to order tracking. All HTTP examples assume the session handshake is already done (see [README](../../README.md#connecting)).

---

## Scenario

An agent needs to order two McDouble McValue Meals from McDonald's in Calgary for delivery to a downtown address.

---

## Step 1: Find the City

```jsonc
// Request
{ "method": "tools/call", "params": { "name": "list_cities", "arguments": {} } }

// Key part of response
[
  { "slug": "calgary-ab", "name": "Calgary", "region": "Alberta", "restaurant_count": 413 },
  ...
]
```

City slug: `"calgary-ab"`

---

## Step 2: Search for McDonald's

```jsonc
// Request
{
  "method": "tools/call",
  "params": {
    "name": "search_restaurants",
    "arguments": {
      "city_slug": "calgary-ab",
      "query": "McDonald's",
      "limit": 5
    }
  }
}

// Response
{
  "restaurants": [
    {
      "id": 2071,
      "name": "McDonald's Stephens Ave Mall",
      "source": "ubereats",
      "delivery_time_min": 10,
      "delivery_time_max": 10,
      "price_range": "$",
      "address": "200 Stephen Ave Walk, Calgary, AB"
    }
  ],
  "total": 3
}
```

Restaurant ID: `2071`

---

## Step 3: Get the Menu

```jsonc
// Request
{
  "method": "tools/call",
  "params": { "name": "get_menu", "arguments": { "restaurant_id": 2071 } }
}

// Response (excerpt)
[
  {
    "title": "Value Picks",
    "items": [
      {
        "id": 114954,
        "source_id": "cafb1e2d-8841-5a2d-b7f0-123456789abc",
        "name": "McDouble McValue Meal",
        "price_cents": 680,
        "modifier_groups": [
          {
            "name": "Drink Size",
            "min_selections": 1,
            "max_selections": 1,
            "options": [
              { "name": "Small", "price_delta_cents": 0 },
              { "name": "Medium", "price_delta_cents": 40 },
              { "name": "Large", "price_delta_cents": 80 }
            ]
          }
        ]
      }
    ]
  }
]
```

Item ID: `114954`, base price: `$6.80`

---

## Step 4: Validate the Order

Before committing, preview the total:

```jsonc
// Request
{
  "method": "tools/call",
  "params": {
    "name": "validate_order",
    "arguments": {
      "restaurant_id": 2071,
      "items": [
        {
          "menu_item_id": 114954,
          "quantity": 2,
          "modifiers": [{ "name": "Drink Size", "choice": "Medium", "price_delta_cents": 40 }]
        }
      ]
    }
  }
}

// Response
{
  "restaurant": { "name": "McDonald's Stephens Ave Mall" },
  "line_items": [
    { "name": "McDouble McValue Meal", "quantity": 2, "unit_price_cents": 720, "line_total_cents": 1440 }
  ],
  "subtotal_cents": 1440,
  "delivery_fee_cents": 399,
  "service_fee_cents": 72,
  "estimated_tax_cents": 96,
  "estimated_total_cents": 2007,
  "note": "Tax and fees are estimates. Actual totals are calculated at create_order."
}
```

Estimated total: **~$20.07**

---

## Step 5: Create the Order

```jsonc
// Request
{
  "method": "tools/call",
  "params": {
    "name": "create_order",
    "arguments": {
      "restaurant_id": 2071,
      "items": [
        {
          "menu_item_id": 114954,
          "quantity": 2,
          "modifiers": [{ "name": "Drink Size", "choice": "Medium", "price_delta_cents": 40 }]
        }
      ],
      "customer": {
        "name": "Jane Smith",
        "email": "jane@example.com",
        "phone": "+14035550123"
      },
      "delivery_address": {
        "line1": "400 4 Ave SW",
        "city": "Calgary",
        "province": "AB",
        "postal_code": "T2P 0J4",
        "notes": "Unit 820, buzz 820"
      },
      "tip_cents": 200,
      "dropoff_type": "LEAVE_AT_DOOR"
    }
  }
}

// Response
{
  "order_id": "f47ac10b-58cc-4372-a567-0e02b2c3d479",
  "stripe_payment_intent_id": "pi_3PxKFT2eZvKYlo2C1mXxXxXx",
  "client_secret": "pi_3PxKFT2eZvKYlo2C1mXxXxXx_secret_...",
  "total_cents": 2032,
  "subtotal_cents": 1440,
  "delivery_fee_cents": 399,
  "service_fee_cents": 72,
  "platform_fee_cents": 0,
  "tip_cents": 200,
  "tax_cents": 121,
  "tax_breakdown": { "gst_cents": 96, "pst_cents": 25 },
  "next_step": "Call confirm_payment with order_id, stripe_payment_intent_id, and stripe_payment_method_id to complete the order."
}
```

**Save:** `order_id` and `stripe_payment_intent_id`. Nothing is charged yet.

---

## Step 6: Confirm Payment

The agent provides the Stripe payment method ID (obtained from their operator's payment setup):

```jsonc
// Request
{
  "method": "tools/call",
  "params": {
    "name": "confirm_payment",
    "arguments": {
      "order_id": "f47ac10b-58cc-4372-a567-0e02b2c3d479",
      "stripe_payment_intent_id": "pi_3PxKFT2eZvKYlo2C1mXxXxXx",
      "stripe_payment_method_id": "pm_1PxKFT2eZvKYlo2C1hYyYyYy"
    }
  }
}

// Response
{
  "success": true,
  "order_id": "f47ac10b-58cc-4372-a567-0e02b2c3d479",
  "charge_id": "ch_3PxKFT2eZvKYlo2C1zZzZzZz",
  "status": "paid",
  "message": "Payment captured and order forwarded to the delivery platform. Use get_order_status to track progress."
}
```

**$20.32 charged.** Order is now queued for placement on UberEats.

---

## Step 7: Track the Order

```jsonc
// Request (poll every 30–60 seconds)
{
  "method": "tools/call",
  "params": {
    "name": "get_order_status",
    "arguments": { "order_id": "f47ac10b-58cc-4372-a567-0e02b2c3d479" }
  }
}

// Response (a few minutes after placing)
{
  "id": "f47ac10b-58cc-4372-a567-0e02b2c3d479",
  "status": "delivering",
  "payment_status": "paid",
  "restaurant_name": "McDonald's Stephens Ave Mall",
  "total_cents": 2032,
  "ue_order_id": "ABC123XYZ",
  "ue_tracking_url": "https://www.ubereats.com/orders/ABC123XYZ",
  "ue_eta_text": "Arriving in 18 min",
  "forwarding_attempts": 1,
  "forwarding_error": null
}
```

---

## Order Status Lifecycle

```
pending → paid → forwarding → placed → delivering → delivered
                                                  ↘ failed (retry or refund)
```

- **`pending`** — Order created, awaiting payment
- **`paid`** — Payment captured, queued for forwarding
- **`forwarding`** — Being placed on UberEats/DoorDash
- **`placed`** — Restaurant accepted, driver assigned
- **`delivering`** — Driver en route
- **`delivered`** — Order complete
- **`failed`** — Forwarding failed (contact support with `order_id`)
