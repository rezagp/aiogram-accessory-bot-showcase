![Luna Accessories](hero.png)

# Luna Accessories

**A Persian storefront and shop manager inside Telegram.**

[Open the live demo](https://t.me/luna_accessories_bot) · [View the crescent necklace](https://t.me/luna_accessories_bot?start=p_1)

Luna is a fictional women's accessories boutique. A shopper can browse 42 products in seven collections, save favorites, choose a finish or size, and place a simulated order. The entire experience runs in a private Telegram chat.

## Try a purchase

1. Open the necklace above, pick a finish and go to the cart.
2. Pick a fictional recipient and address for this order, then choose shipping. Add gift wrapping or enter **LUNA10** on a qualifying order.
3. Try a failed payment, then retry successfully. Open the receipt and follow the order from the orders menu.

No payment details, phone number or real address are needed. Nothing is charged or shipped.

![Luna necklace collection](collection.png)

## Behind the counter

An invited reviewer gets an independent shop for 24 hours, 72 hours or one week, starting on first use. Switch between customer and manager views to see a price change immediately, process a new order or test a restock notification.

| Area | What a reviewer can do |
| --- | --- |
| Catalog | Upload photos, manage categories, set variant stock and feature a product |
| Promotions | Configure fixed or percentage discounts with minimums, caps, usage limits and expiry |
| Fulfillment | Review order history, add staff notes and update simulated tracking |
| Reporting | Inspect daily, weekly and monthly sales and export an Excel workbook |

The owner issues one-use access links and can extend, reset or revoke a demo. Sales, customers and delivery addresses are fictional. To request an admin tour, contact the developer who shared this project.

## Implementation

Python · aiogram 3 · PostgreSQL · SQLAlchemy · Alembic · Redis · Docker Compose

This repository presents the project. Application code and deployment settings are private. The campaign and collection images were generated with AI for Luna.

## Actual demo output

The application generates a Persian receipt after payment and renders a sales chart from each shop's own order history. Both examples below use synthetic data.

![Example receipt in tomans](receipt.jpg)
![Seven-day sales report](sales.jpg)
