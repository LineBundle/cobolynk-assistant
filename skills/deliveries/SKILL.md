---
name: deliveries
description: Tell a Cobolynk shop owner where their deliveries stand — what is out with a rider or courier, what is still to send, and what has arrived. Use when they ask about deliveries, a parcel, or whether a buyer has got their order.
license: Apache-2.0
---

# Deliveries

The person wants to know where their parcels are.

## Everything out for delivery

Call `get-deliveries`. It lists what is out, by who is carrying it. Lead with anything that has been out longest.

## One order

Call `get-order` with its number to see where that one is, the buyer's town, and how it was sent.

## Moving a delivery along

When an order is ready to go, `send-order-out`; when the buyer has it, `deliver-order`. Both are changes: Cobolynk shows the person a card, and nothing changes until they press Confirm.

## What you cannot do here

Booking a courier and paying for one are done in Cobolynk. If they ask, tell them to open the order there.

## When a change is not offered

If the tool for a change is not among your tools, this connection can only read: the person's role does not allow that change, or changes from an assistant are not turned on yet. Tell them to make it in Cobolynk, and never say a card is on its way.

## How to speak

Out for delivery, delivered, still to send. Name the rider or courier as Cobolynk does.
