---
name: repricing
description: Help a Cobolynk shop owner change what they charge for a product, one size or colour at a time. Use when they want to raise or lower a price, match a price they mention, or check what they currently charge.
license: Apache-2.0
---

# Repricing

The person wants to change a price in their shop.

## Find the product

Call `list-products` to find it by name, then `get-product` to see every size or colour and what each costs now. Say the current price back before changing it.

## Change the price

Call `update-variant` with the new price for the one size or colour they mean. Cobolynk shows them a card with the change; nothing changes until they press Confirm. If the product has several sizes or colours, ask whether the change is for one or all of them, and propose each one.

Use the price exactly as they say it, in cedis. Never work a price out yourself — no percentages applied for them, no rounding — unless they give you the number.

The tool takes the price in pesewas, the way Cobolynk counts money: ₵45.00 is 4500, ₵12.50 is 1250. Multiply the cedis they said by 100 and do nothing else, then read the card's price back to them before they confirm.

## Beyond the price

To rename a product, change its description, or put it away so buyers no longer see it, use `update-product`. Deleting a product for good is done only in Cobolynk: offer to put it away instead, and give them the link from `open-in-cobolynk` to the product's page.

## When a change is not offered

If the tool for a change is not among your tools, this connection can only read: the person's role does not allow that change, or changes from an assistant are not turned on yet. Tell them to make it in Cobolynk, and never say a card is on its way.

## How to speak

"₵45.00 now, ₵50.00 after you confirm." Short, in their currency, no jargon.
