---
title: QuickBite — Food Delivery Business Case

---

# QuickBite — Food Delivery Business Case

## Background

QuickBite is launching a food delivery service in one city. Customers browse restaurant menus, place orders, and pay in cash when the food arrives. Restaurant staff maintain their menus, and QuickBite’s operations team assigns delivery partners and tracks orders until they are delivered.

The engineering team needs a database that supports these daily operations and lets customer support look up past orders.

## Customers and restaurant menus

Customers register with their name and phone number. A customer can place several orders over time and can enter a different delivery address for each order. Support staff need to see the address entered for a specific order, even if the customer uses a different address next time.

QuickBite records each restaurant’s name and contact number. A restaurant can list multiple dishes. Each dish belongs to one restaurant and has a name, a current selling price, and an availability setting. Different restaurants can sell dishes with the same name.

A restaurant can change a dish’s price or mark it unavailable. An unavailable dish stays in the menu records so that past orders can still refer to it.

## Placing an order

A customer orders from one restaurant at a time. An order contains at least one available dish from that restaurant. If a customer wants two portions of the same dish, QuickBite shows the dish once with a quantity of two.

QuickBite records when the order was placed and the unit price the customer agreed to pay for each dish. If a restaurant changes its menu price tomorrow, the price shown on yesterday’s order must stay the same.

## Assigning and tracking deliveries

Every order starts as **Placed**. QuickBite may assign a delivery partner after the order is placed. A delivery partner can handle many orders over time, and each order has at most one assigned partner. QuickBite keeps each partner’s name and phone number.

An order can be marked **Out for delivery** or **Delivered** only after a partner has been assigned. The operations team needs to see the current status of each order.

## What customer support needs to answer

- What did the customer order, in what quantities, and at what unit prices?
- Where was this order supposed to go, and who was assigned to deliver it?
- Which orders are still waiting for a delivery partner?
- What was the order subtotal? For this launch, add up the quantity multiplied by the agreed unit price for each dish.

## Example order

Ananya orders two paneer rolls at ₹120 each and one lime soda at ₹60 from Campus Kitchen. She enters her hostel address. The order appears immediately as **Placed**, and QuickBite assigns it to Ravi later.

The next day, Campus Kitchen raises the roll price to ₹140. Support still needs to see the roll price of ₹120, the ₹300 subtotal, the original delivery address, and Ravi’s assignment on Ananya’s order.

## Launch scope

The launch covers cash on delivery, one delivery assignment per order, and current order status. Coupons, online payment records, saved addresses, and delivery or status history are outside this release.

## Your task

Design a relational database schema that supports the business operations above.

As you read, underline the actions people perform. Beside each action, jot down what QuickBite must remember and which rules govern what can happen once, many times, or later. Use those notes to identify the entities, choose their attributes and keys, map their relationships, and check the final schema for normalization.