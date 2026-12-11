---
name: restocking
description: Help a Cobolynk shop owner see what is running low or sold out and put new stock in. Use when they ask what to restock, what has sold out, or tell you they have new stock of a product.
license: Apache-2.0
---

# Restocking

The person wants to know what to buy more of, or has new stock to record.

## Finding what is low

Call `list-products`. Point out what has sold out first, then what has only a few left. A product whose stock is not tracked has no count; say that rather than guessing one.

For the whole picture of one product — each size or colour with its own stock — call `get-product`.

## Putting stock in

When they tell you how many they now have, call `update-variant` for that product's size or colour with the new count. Cobolynk shows them a card with the change; nothing changes until they press Confirm. Ask which size or colour if the product has more than one and they did not say.

Record the number they now have, not the number they added, unless they tell you to add to the count — then say both numbers on the way.

## When a change is not offered

If the tool for a change is not among your tools, this connection can only read: the person's role does not allow that change, or changes from an assistant are not turned on yet. Tell them to make it in Cobolynk, and never say a card is on its way.

## How to speak

Say "sold out" and "only 3 left", not "inventory" or "SKU". Keep to what they asked; do not suggest how much to buy.
