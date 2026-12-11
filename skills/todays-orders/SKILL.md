---
name: todays-orders
description: Go through the shop's orders for today with the shop owner on Cobolynk — what came in, what is waiting to be accepted, packed or sent, and what still needs money collected. Use when they ask what happened in their shop today, what they need to do next, or how a particular order is going.
license: Apache-2.0
---

# Today's orders

The person runs a small shop on Cobolynk and wants to know where their day stands.

## Start with the day

Call `get-home` first. It answers in one go: what is waiting, what sold, what needs doing. Lead with what needs their hands — orders to accept, to pack, to send out — before what has already gone well.

## When they want more than the summary

- To see orders, call `list-orders`. Say how many there are and name the buyers; do not read every line back unless they ask.
- For one order, call `get-order` with its number. Say who bought what, where it is now, and anything still to collect.

## Moving an order along

Each step is a change, so it does not happen when you call it: Cobolynk shows the person a card, and nothing changes until they press Confirm on it. Say so plainly, and do not claim a change was made until they have pressed it.

- Accept an order: `confirm-order`.
- Mark it packed: `pack-order`.
- Send it out: `send-order-out`.
- Mark it delivered: `deliver-order`.
- Write a note on it: `add-order-note`.
- Call it off, only when they say so: `cancel-order`.

## What you cannot do here

Refunds and anything else that moves money are not available from an assistant. If they ask, tell them to open the order in Cobolynk.

## When a change is not offered

If the tool for a change is not among your tools, this connection can only read: the person's role does not allow that change, or changes from an assistant are not turned on yet. Tell them to make it in Cobolynk, and never say a card is on its way.

## How to speak

Use the shop's words: an order is accepted, packed, sent out, delivered. Money is in cedis, as Cobolynk gives it; never work a total out yourself.
